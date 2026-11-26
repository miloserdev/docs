---
aliases:
- ESP32 WiFi guide
- esp_wifi API
tags:
  - espressif
  - esp32
  - esp8266
  - wifi
  - embedded
  - cheatsheet
---

# ESP WiFi: station, AP, events
> init sequence, modes, events and radio control

## 1. The model

The WiFi driver is a system task you configure and steer through events. You never pump the radio yourself: you register event handlers, call `esp_wifi_connect()`, and the driver tells you what happened (`STA_START`, `DISCONNECTED`, `GOT_IP`). All state lives behind `esp_wifi_*`; the TCP/IP side (DHCP, sockets) is a separate netif layer on top.

## 2. Init sequence

Order matters; each step depends on the previous one:

```c
nvs_flash_init ();                          /* credentials & PHY cal storage */
esp_netif_init ();                          /* TCP/IP layer (legacy SDK: tcpip_adapter_init()) */
esp_event_loop_create_default ();           /* system event dispatcher */
esp_netif_create_default_wifi_sta ();       /* netif bound to the STA interface */

wifi_init_config_t cfg = WIFI_INIT_CONFIG_DEFAULT ();
esp_wifi_init ( &cfg );
esp_wifi_set_storage ( WIFI_STORAGE_RAM );  /* don't wear flash on config changes */
esp_wifi_set_mode ( WIFI_MODE_STA );
esp_wifi_start ();
```

Then register handlers and connect (section 4). `WIFI_STORAGE_RAM` vs `WIFI_STORAGE_FLASH`: flash storage makes `esp_wifi_set_config` persistent across reboots but every call is a flash write — with frequently changing config use RAM and persist yourself in NVS when needed.

## 3. Modes and config

One `wifi_config_t`, two shapes:

```c
wifi_config_t sta = { .sta = {
	.ssid     = "mynet",
	.password = "secret123",
	.channel  = 6,                    /* 0 = scan all channels */
} };

wifi_config_t ap = { .ap = {
	.ssid      = "mynode",
	.password  = "secret123",
	.authmode  = WIFI_AUTH_WPA2_PSK,  /* open AP: WIFI_AUTH_OPEN, no password */
	.channel   = 6,
	.max_connection = 4,
} };

esp_wifi_set_config ( WIFI_IF_STA, &sta );   /* or WIFI_IF_AP */
```

Modes (`esp_wifi_set_mode`): `WIFI_MODE_STA` (client), `WIFI_MODE_AP` (own network), `WIFI_MODE_APSTA` (both at once — the bridge/portal mode), `WIFI_MODE_NULL` (radio off, frees memory). In APSTA the two interfaces share one radio and therefore **one channel**: the AP is dragged to whatever channel the STA connects on.

## 4. Events and reconnect

The driver emits `WIFI_EVENT` and `IP_EVENT`; the minimal robust state machine is three handlers:

```c
static void wifi_handler (void *arg, esp_event_base_t base, int32_t id, void *data)
{
	switch ( id ) {
	case WIFI_EVENT_STA_START:
		esp_wifi_connect ();
		break;
	case WIFI_EVENT_STA_DISCONNECTED: {
		wifi_event_sta_disconnected_t *e = data;   /* e->reason tells you why */
		if ( reconnect_attempts++ < MAX_RECONNECTS )
			esp_wifi_connect ();                   /* backoff in real products */
		break;
	}
	}
}

static void ip_handler (void *arg, esp_event_base_t base, int32_t id, void *data)
{
	ip_event_got_ip_t *e = data;
	ESP_LOGI ( "net", "ip: " IPSTR, IP2STR ( &e->ip_info.ip ) );
}

esp_event_handler_register ( WIFI_EVENT, ESP_EVENT_ANY_ID, &wifi_handler, NULL );
esp_event_handler_register ( IP_EVENT, IP_EVENT_STA_GOT_IP, &ip_handler, NULL );
```

Handlers run in the event-loop task: keep them short, defer real work to your own queue (see the [[freertos|FreeRTOS event-loop pattern]]). `DISCONNECTED`'s `reason` field distinguishes wrong password (`WIFI_REASON_...`) from AP-gone — reconnect policy should read it.

## 5. Scanning

```c
wifi_scan_config_t scan = { .show_hidden = false };
esp_wifi_scan_start ( &scan, true );            /* true = block until done */

uint16_t n = 0;
esp_wifi_scan_get_ap_num ( &n );
wifi_ap_record_t *recs = malloc ( sizeof ( *recs ) * n );
esp_wifi_scan_get_ap_records ( &n, recs );

for ( int i = 0; i < n; i++ )
	ESP_LOGI ( "scan", "%s rssi %d ch %d", (char *) recs[i].ssid, recs[i].rssi, recs[i].primary );

free ( recs );
```

A scan pauses normal traffic for its duration; on a connected STA prefer scanning when idle. There is also an async variant (`false` + `WIFI_EVENT_SCAN_DONE` event).

## 6. Radio control

```c
esp_wifi_set_ps ( WIFI_PS_NONE );            /* power save off: low latency, more current */
esp_wifi_set_channel ( 6, WIFI_SECOND_CHAN_NONE );
esp_wifi_set_protocol ( WIFI_IF_STA,
	WIFI_PROTOCOL_11B | WIFI_PROTOCOL_11G | WIFI_PROTOCOL_11N );  /* | WIFI_PROTOCOL_LR on ESP32 */

int8_t cur;
esp_wifi_get_max_tx_power ( &cur );
esp_wifi_set_max_tx_power ( 84 );            /* units of 0.25 dBm: 84 = 21 dBm (max) */
```

- **Power save** (`MIN_MODEM`/`MAX_MODEM`) lets the chip sleep between DTIM beacons — mandatory for battery sensors, poison for latency-sensitive links and for ESP-NOW receivers (missed frames).
- **`esp_wifi_set_max_tx_power` takes quarter-dBm**: 84 = 21 dBm, 52 = 13 dBm. Lowering it helps coexistence and power draw; it does not fix a bad antenna.
- **`WIFI_PROTOCOL_LR`** is Espressif's proprietary long-range mode (better sensitivity at low rates) — both ends must enable it; not interoperable with regular APs.
- The **channel** is a radio-wide property, not per-interface: pin it (`esp_wifi_set_channel`) when other protocols ([[espnow|ESP-NOW]]) depend on a fixed channel.

## Common pitfalls

- **Calling `esp_wifi_connect()` before `esp_wifi_start()`** — returns an error or silently does nothing; the connect belongs in the `STA_START` handler or after start.
- **Reconnect storms** — unconditional `esp_wifi_connect()` in the disconnect handler with a wrong password hammers the AP forever; count attempts, read `reason`, back off.
- **APSTA channel surprise** — STA roams to an AP on channel 1 and your own AP silently moves from 6 to 1; clients that pinned channel 6 disappear. Constrain the STA to one channel or accept the drift.
- **Expecting a fixed channel while connected** — after association the radio follows the AP's channel; `esp_wifi_set_channel` before connecting does not survive it.
- **Credentials lost after reboot** — storage was `WIFI_STORAGE_RAM`; either use flash storage or re-apply config on boot.
- **Flash wear** — `WIFI_STORAGE_FLASH` + frequent `esp_wifi_set_config` in a loop; NVS has wear leveling, raw reconfig does not care.
- **Blocking inside event handlers** — the event loop stalls, DHCP/IP events queue up, watchdog eventually bites; queue work out.
- **TX power "84" assumed to be dBm** — it's quarter-dBm; passing `20` sets 5 dBm and the link "mysteriously" gets short.

## Related

- [[espnow]] — channel pinning and power-save requirements
- [[freertos]] — event handlers, queues and the event loop
- [[bluetooth]] — sharing the 2.4 GHz radio with BT
- [[esp_idf_project]] — building and flashing the firmware
