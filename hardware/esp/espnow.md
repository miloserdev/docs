---
aliases:
- ESP-NOW guide
- esp_now API
tags:
  - espressif
  - esp32
  - esp8266
  - esp-now
  - wireless
  - embedded
  - cheatsheet
---

# ESP-NOW: connectionless 2.4 GHz messaging
> peer-to-peer frames without association, 250 bytes at a time

## 1. What it is

ESP-NOW is Espressif's proprietary protocol on top of 802.11 vendor action frames: nodes exchange small datagrams addressed by MAC, with no association, no DHCP, no sockets. A frame goes out and (for unicast) gets a MAC-level ACK — that's the whole stack. This makes it useful for remote controls, sensor meshes, pairing/bootstrap channels, and anything where bringing up WiFi-per-node is too heavy.

Hard limits:

- **250-byte payload** per frame (`ESP_NOW_MAX_DATA_LEN`, v1; ESP-IDF ≥ 5.1 has a v2 with larger frames, but v1 is the portable one).
- **20 peers** max per node by default (`ESP_NOW_MAX_TOTAL_PEER_NUM`), of which **6 can be encrypted** by default (`ESP_NOW_MAX_ENCRYPT_PEER_NUM`); both are compile-time limits.
- 2.4 GHz, the radio's current channel only — there is one radio and it sits on one channel.
- Works alongside (or without) regular WiFi; broadcast frames are never encrypted.

## 2. Init and callbacks

```c
static void send_cb (const uint8_t *mac, esp_now_send_status_t status);
static void recv_cb (const esp_now_recv_info_t *info, const uint8_t *data, int len);

esp_now_init ();
esp_now_register_send_cb ( send_cb );
esp_now_register_recv_cb ( recv_cb );
esp_now_set_pmk ( (uint8_t *) "pmk1234567890123" );      /* 16 bytes */

static void send_cb (const uint8_t *mac, esp_now_send_status_t status)
{
	/* status: ESP_NOW_SEND_SUCCESS / FAIL — for unicast this is the MAC ACK */
}

static void recv_cb (const esp_now_recv_info_t *info, const uint8_t *data, int len)
{
	/* info->src_addr is the sender; copy what you need, raise an event, return fast */
}
```

WiFi must be initialized and started first (`esp_wifi_init` + `esp_wifi_start`); ESP-NOW rides on it. Both callbacks run **in the WiFi task's context**: no blocking, no heavy parsing, no printf storms — copy the payload into a queue/event and process it in your own task (the [[freertos|FreeRTOS event-loop pattern]] exists exactly for this). On ESP-IDF < 5.0 the recv callback took `(const uint8_t *mac, const uint8_t *data, int len)` directly; since 5.0 it receives a `const esp_now_recv_info_t *` and the sender MAC lives in `info->src_addr`. The block above is the current form.

## 3. Peers

Sending requires the destination to be registered (except broadcast, which you still register once):

```c
static const uint8_t bcast[6] = { 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF };

esp_now_peer_info_t peer = {
	.channel = 6,                    /* 0 = current radio channel */
	.ifidx   = WIFI_IF_STA,          /* which interface transmits */
	.encrypt = false,
};
memcpy ( peer.peer_addr, mac, 6 );
/* memcpy ( peer.lmk, lmk16, 16 ); encrypt = true for encrypted unicast */

esp_now_add_peer ( &peer );
esp_now_del_peer ( mac );
esp_now_is_peer_exist ( mac );
```

Iterate the peer table with `esp_now_fetch_peer(true, &peer)` then `esp_now_fetch_peer(false, &peer)` until it returns non-OK — this is how you implement multicast (send to every known peer) and how you dump the table for diagnostics.

Send:

```c
esp_now_send ( mac, buf, len );          /* or bcast for everyone */
```

`esp_now_send` returning `ESP_OK` means *queued*, not delivered; delivery status arrives asynchronously in the send callback (unicast only).

## 4. Encryption

Two 16-byte keys, two roles:

- **PMK** (primary master key, one per node, `esp_now_set_pmk`): encrypts the key-exchange layer — it protects LMks in transit.
- **LMK** (local master key, per peer, in `peer.lmk` with `encrypt = true`): actually encrypts that peer's frames (CCMP).

Unencrypted links skip both — fine on a trusted bench, visible to anyone with a sniffer in the field. Broadcast can't be encrypted (there is no shared per-peer key), so pairing/handshake traffic is typically plaintext and everything after pairing goes encrypted unicast.

## 5. Channel and WiFi coexistence

The frame goes out on the radio's current channel. Consequences:

- Both peers must sit on the **same channel**: pin it on both (`esp_wifi_set_channel(6, ...)`), or set the peer's `.channel` to match what the radio actually uses.
- If a node is also a [[wifi|WiFi STA]] connected to an AP, the AP dictates the channel — ESP-NOW follows it. Fix the AP's channel or the whole scheme drifts.
- Power save (`esp_wifi_set_ps` other than `NONE`) makes receivers drop frames between beacons; disable PS on ESP-NOW nodes.
- In APSTA mode the STA side roaming between channels breaks reception for the AP side — if ESP-NOW matters, constrain the STA to a single channel.

## 6. Patterns

**Pairing over broadcast.** A node that knows nobody sends a small PAIR packet to the broadcast MAC; everyone who receives it registers the sender as a peer (with the shared LMK, if encryption is on):

```c
static void recv_cb (const esp_now_recv_info_t *info, const uint8_t *data, int len)
{
	pkt_t *p = (pkt_t *) data;
	if ( p->type == PKT_PAIR && !esp_now_is_peer_exist ( info->src_addr ) )
		add_peer ( info->src_addr, lmk, CHANNEL, WIFI_IF_STA, true );
	...
}
```

This is the standard bootstrap: pairing frames in the clear, data frames encrypted after. Guard it (token, time window, button press) if strangers shouldn't join.

**Duplicate suppression.** Broadcast + retransmitters means duplicates. Give every packet a random `magic` (or counter) at the origin and keep a small ring of recently-seen magics; drop repeats before processing. Cheap and sufficient at 250-byte scale.

**Multicast.** ESP-NOW has no real multicast — implement it as "send to every peer in the table" (fetch_peer loop). Broadcast reaches strangers too; peer-multicast only reaches the paired.

**Framing.** 250 bytes is small: put a type byte, a magic, and a length in front of your payload in a packed struct, and validate `len` against the struct before trusting any field. The frame is datagram-atomic — no reassembly needed, ever.

## Common pitfalls

- **Callback does the work** — parsing JSON or blocking in `recv_cb` stalls the WiFi task; frames get dropped system-wide. Copy → queue → return.
- **Peer channel mismatch** — send "succeeds" (queued) but nothing arrives; both ends must be on one channel, and STA association can silently move it.
- **Power save left on** — receiver misses most frames; `esp_wifi_set_ps(WIFI_PS_NONE)` on ESP-NOW nodes.
- **Treating `ESP_OK` from `esp_now_send` as delivery** — it's "accepted for TX"; only the unicast send callback tells you about the ACK. Broadcast has no delivery signal at all.
- **Encrypting broadcast** — not possible; peers with `encrypt=true` need a valid LMK, and the PMK must be set before adding encrypted peers.
- **Peer table full** (20/6) — `esp_now_add_peer` starts failing at scale; delete stale peers or cap your pairing logic.
- **Assuming >250 bytes** — larger payloads need application-level fragmentation or ESP-NOW v2 (IDF ≥ 5.1, ESP32 family); a naive `send(1500)` just errors.
- **Old/new recv callback signature mixups** — code from ESP8266 SDK / IDF v4 examples won't compile against IDF ≥ 5.0's `esp_now_recv_info_t` form; adapt, don't force-cast.
- **`ifidx` set to an interface that's down** — e.g. peer bound to `WIFI_IF_AP` while running STA-only: frames never leave. Match `ifidx` to the interface that actually carries the channel.

## Related

- [[wifi]] — channels, power save and STA behaviour that ESP-NOW inherits
- [[freertos]] — why callbacks must copy, queue and return
- [[bluetooth]] — sharing the 2.4 GHz radio with BLE
- [[esp_idf_project]] — build, flash and menuconfig
