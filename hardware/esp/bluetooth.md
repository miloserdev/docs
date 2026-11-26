---
aliases:
- ESP32 Bluetooth guide
- BLE on ESP32
tags:
  - espressif
  - esp32
  - bluetooth
  - ble
  - gatt
  - embedded
  - cheatsheet
---

# Bluetooth on ESP32: classic BT and BLE
> controller + host stack, GAP advertising, GATT services

## 1. What the chips have

|Chip|Classic BT (BR/EDR)|BLE|
|---|---|---|
|ESP32|yes (4.2)|yes (4.2)|
|ESP32-S3 / C2 / C3 / C6|no|yes (5.x)|
|ESP32-S2|no|no|
|ESP8266|no|no|

Everything in this file is ESP32-family only. On chips with BLE-only radios, classic BT APIs don't exist — plan the protocol around the target chip, not around what the dev board on your desk has.

## 2. Architecture

Two layers, both configurable in menuconfig:

- **Controller** — the radio firmware (`esp_bt_controller_*`), always present when BT is on.
- **Host stack** — pick one: **Bluedroid** (Espressif's default: classic BT + BLE, feature-complete, heavier) or **NimBLE** (BLE only, noticeably smaller RAM/flash footprint — the right choice for sensor-class BLE devices).

Menuconfig: `Component config → Bluetooth → Controller enabled`, host = Bluedroid/NimBLE, and for BLE-only chips/modes disable classic to save memory.

## 3. Init and memory

Bluedroid BLE init sequence:

```c
nvs_flash_init ();                                  /* BT calibration data lives in NVS too */
esp_bt_controller_mem_release ( ESP_BT_MODE_CLASSIC_BT );  /* BLE-only: reclaim classic BT RAM */
esp_bt_controller_init ( &cfg );                    /* cfg = BT_CONTROLLER_INIT_CONFIG_DEFAULT() */
esp_bt_controller_enable ( ESP_BT_MODE_BLE );
esp_bluedroid_init ();
esp_bluedroid_enable ();
```

The memory point is not optional on ESP32: controller + host together cost tens of KB of RAM. If you use BLE only, `esp_bt_controller_mem_release(ESP_BT_MODE_CLASSIC_BT)` *before* controller init returns the classic-BT allocation; if you use no BT at all, release both modes and give the RAM to your application.

NimBLE replaces the Bluedroid calls with `nimble_port_init()` plus its own config (`ble_hs_cfg`), then runs its host task via `nimble_port_freertos_init()`.

## 4. BLE: GAP — being seen

GAP controls advertising and scanning. Minimal advertiser (Bluedroid): set a name, configure advertisement data, start advertising; each config call completes asynchronously with an event:

```c
static esp_ble_adv_params_t adv_params = {
	.adv_int_min        = 0x20,          /* 0.625 ms units: 20 ms */
	.adv_int_max        = 0x40,
	.adv_type           = ADV_TYPE_IND,  /* connectable, scannable */
	.own_addr_type      = BLE_ADDR_TYPE_PUBLIC,
	.channel_map        = ADV_CHNL_ALL,
	.adv_filter_policy  = ADV_FILTER_ALLOW_SCAN_ANY_CON_ANY,
};

esp_ble_gap_set_device_name ( "mynode" );
esp_ble_gap_config_adv_data ( &adv_data );            /* → ADV_DATA_SET_COMPLETE_EVT */
/* in that event: */ esp_ble_gap_start_advertising ( &adv_params );
```

Advertisement payload is 31 bytes total in legacy advertising — the mode every phone and every example uses. BLE 5 chips can switch to extended advertising for larger payloads, but legacy remains the interoperable default. Put the payload you *change* (sensor value, state) into **manufacturer specific data**; phones can read it without connecting. After a client disconnects, advertising does not restart by itself — restart it in the disconnect event.

## 5. BLE: GATT — being useful

GATT is the data model: a server exposes **services**, each holding **characteristics** (value + properties: read/write/notify) and optional descriptors (CCCD for enabling notifications). The client (phone, gateway) connects and interacts.

Server skeleton (Bluedroid), everything event-driven:

```c
esp_ble_gatts_app_register ( ESP_APP_ID );           /* → REG_EVT: gives gatts_if */
esp_ble_gatts_create_service ( gatts_if, &svc_uuid, 4 );  /* → CREATE_EVT: service_handle */
esp_ble_gatts_add_char ( service_handle, &char_uuid,
	ESP_GATT_PERM_READ | ESP_GATT_PERM_WRITE,
	ESP_GATT_CHAR_PROP_BIT_READ | ESP_GATT_CHAR_PROP_BIT_NOTIFY,
	&attr_value, NULL );
esp_ble_gatts_start_service ( service_handle );
```

From then on the application lives in the GATTS event handler: `ESP_GATTS_CONNECT_EVT`, `ESP_GATTS_READ_EVT` (fill the response), `ESP_GATTS_WRITE_EVT` (parse `param->write.value/len` — this is how commands arrive), `ESP_GATTS_WRITE_EVT` on the CCCD tells you a client subscribed. Push data to subscribers with `esp_ble_gatts_send_indicate(..., need_confirm=false)` (notification).

Rules that keep GATT servers sane:

- **Small values.** Default ATT MTU is 23 bytes (20 usable); larger values need MTU negotiation (`esp_ble_gattc_send_mtu_req` on the client side) or chunking.
- **The write handler is your command channel** — validate length and content before acting; a phone app can write anything.
- **UUIDs**: 16-bit for standard SIG services, full 128-bit for yours. Generate once, hardcode, document.
- NimBLE expresses the same model as static tables (`ble_gatt_svc_def[]`) with per-characteristic access callbacks — less event plumbing, same concepts.

Client side (reading a sensor from ESP): `esp_ble_gap_start_scanning` → pick device from scan events → `esp_ble_gattc_open` → discover services → read/write/register-for-notify. Same event-driven shape, mirrored.

## 6. Classic BT

For ESP32 only, and mostly for two jobs:

- **SPP** (serial port profile): a raw byte pipe — the fastest way to talk to legacy tools that expect a serial line. `esp_spp` APIs, client connects, bytes flow both ways.
- **A2DP** (audio sink/source): speaker/headset audio; needs the I2S peripheral behind it.

Both drag in the full classic-BT host — megabytes of flash and tens of KB of RAM. If the other end can do BLE, do BLE.

## 7. Coexistence with WiFi

WiFi and BT share one 2.4 GHz radio; the coexistence scheduler time-slices it. Practical consequences:

- Both work simultaneously, with reduced throughput on each — fine for BLE config + WiFi data, painful for A2DP + heavy WiFi traffic.
- Prefer BLE advertising intervals that are not pathologically fast (< 20 ms starves WiFi).
- [[espnow|ESP-NOW]] + BLE + [[wifi|WiFi STA]] all on one radio: pin the WiFi channel (ESP-NOW needs it) and keep BLE intervals moderate; test the actual combination you ship, not each protocol alone.

## Common pitfalls

- **RAM exhaustion after enabling BT** — tens of KB gone to controller+host; release unused modes (`esp_bt_controller_mem_release`) before `esp_bt_controller_init`, choose NimBLE for BLE-only, or disable BT in menuconfig on products that don't need it.
- **Advertising not restarted after disconnect** — the node is invisible until reboot; restart advertising in `ESP_GATTS_DISCONNECT_EVT` / the NimBLE disconnect handler.
- **31-byte advertisement overflow (legacy)** — name + 128-bit UUID + manufacturer data doesn't fit; move data to the scan response (`esp_ble_gap_config_scan_rsp_data_raw()` vs `esp_ble_gap_config_adv_data_raw()`), shorten the name, or use extended advertising on a BLE 5 chip.
- **Writing > 20 bytes to a characteristic "does nothing"** — ATT MTU; negotiate a larger one or chunk the value.
- **Notifications never arrive** — the client must write the CCCD (0x2902) descriptor; servers see it as a write event and must remember per-connection subscription state.
- **Blocking in GATT/advertising callbacks** — same rule as WiFi/ESP-NOW callbacks: event handlers run in the host stack's task; queue the work out.
- **Classic BT APIs on a BLE-only chip** — compiles in some configs, fails at runtime; check the chip table in section 1 before designing around SPP.
- **Forgetting NVS** — the BT controller stores calibration there; `nvs_flash_init()` before controller init, and a wiped NVS partition is a normal thing to recover from.

## Related

- [[esp_idf_project]] — toolchain, menuconfig and flashing
- [[wifi]] — station/AP modes, scanning and radio control
- [[espnow]] — connectionless frames on the same 2.4 GHz radio
- [[freertos]] — callbacks, queues and the event loop
