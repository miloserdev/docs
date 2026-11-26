---
aliases:
- XDP ring buffer control loop
- eBPF packet filter guide
tags:
  - linux
  - ebpf
  - xdp
  - bpf
  - ringbuf
  - libbpf
  - kernel
  - network
  - cheatsheet
---

# XDP filter with a ring buffer control loop
> capture packets in the kernel, decide in userspace

## 1. Architecture

The system has three parts:

- **Kernel program** (`filter.c`, compiled to BPF): attached to the XDP hook of a network interface, sees every incoming packet before the kernel allocates an skb. Parses headers, keeps per-source state in a map, ships suspicious payloads to userspace, enforces verdicts.
- **Shared header** (`maps.h`): event and state structures plus map definitions. Included by both the BPF program and every userspace tool, so layouts never diverge.
- **Userspace daemon** (`daemon.c`, plain C + libbpf): reads events from the ring buffer, applies policy (signatures, rate limits, external intel), and writes verdicts back into the map that the kernel program consults.

Two channels connect them:

```
                 ┌────────────────────────── kernel ──────────────────────────┐
 NIC ──▶ XDP program ──▶ bpf_ringbuf_submit ──▶ ringbuf_map ─┐                │
            ▲   │                                            │                │
            │   └── XDP_PASS / XDP_DROP  (per-packet verdict)│                │
            │                                                ▼                │
            │                                    ┌── userspace ──────────────┐ │
            └──── bpf_map_update_elem ◀──────────│ daemon: poll → decide     │ │
                  (ban / pardon / ignore)        └───────────────────────────┘ │
                 └─────────────────────────────────────────────────────────────┘
```

The design is asynchronous by nature: the verdict for packet N is computed after packet N was already forwarded. Userspace does not touch packets; it edits the state that the kernel consults on the next packet. This is the right model for rate limiting and attack mitigation, not for per-packet IPS. For synchronous per-packet decisions you would need AF_XDP or NFQUEUE instead. Unlike a loadable module ([[kernel_modules]]), an XDP program is verified at load time, cannot sleep, and is attached to an interface rather than a device node — a different kernel-side contract.

## 2. Dependencies (Debian/Ubuntu)

```bash
sudo apt install clang llvm gcc make libbpf-dev bpftool iproute2
```

- Kernel >= 5.8 for `BPF_MAP_TYPE_RINGBUF`.
- On Ubuntu `bpftool` may live in `linux-tools-generic`.
- For the test lab: `hping3`, `tcpdump`.

## 3. The shared header

One header defines the contract between kernel and userspace: the event record, the per-IP state, and the maps. Struct layouts must match byte for byte on both sides, so they live in exactly one place. Only fixed-width types, no pointers.

```c
/* maps.h */
#ifndef X_MAPS_H
#define X_MAPS_H

#include <stdbool.h>
#include <linux/types.h>

#define DATA_RAW_SIZE        64    /* payload bytes shipped per event */
#define THRESHOLD            100   /* packets before an IP looks suspicious */
#define SUSPECT_THRESHOLD    10    /* bad verdicts before ban */
#define PARDON_INTERVAL_US   (10 * 60000000)  /* ban lifetime, microseconds */

struct ip_info {
	__u32 counter;   /* packets seen */
	__u32 suspect;   /* bad verdicts from userspace */
	__u64 ns;        /* timestamp of last packet */
	_Bool ignore;    /* userspace: never touch this IP */
	_Bool ban;       /* userspace: drop this IP */
};

struct data_t {
	__u32 ip;
	__u32 size;                    /* real payload length (may exceed 64) */
	__u8  data[DATA_RAW_SIZE];     /* truncated payload copy */
};

#ifdef __BPF__
/* compiled only into the kernel program */
struct {
	__uint(type, BPF_MAP_TYPE_RINGBUF);
	__uint(max_entries, 1 << 24);          /* 16 MiB ring, power of two */
} ringbuf_map SEC(".maps");

struct {
	__uint(type, BPF_MAP_TYPE_LRU_HASH);
	__uint(max_entries, 1024);
	__type(key, __u32);                    /* source IP, host byte order */
	__type(value, struct ip_info);
} ip_counter SEC(".maps");
#endif

#endif
```

The `#ifdef __BPF__` guard is the trick that lets one file serve two compilers: the BPF side defines `__BPF__` before including and gets the map definitions; userspace tools get only the structs.

The LRU hash matters: under a spoofed flood the map would fill with garbage entries. `BPF_MAP_TYPE_LRU_HASH` evicts the least recently used entry when full, so the kernel program never runs out of slots.

## 4. Capturing packets with XDP

XDP (eXpress Data Path) runs inside the driver's RX path, before skb allocation — this is why it is fast. The program receives `struct xdp_md` with two pointers, `data` and `data_end`; the packet is a flat byte buffer between them. Every dereference must be validated against `data_end` or the verifier rejects the program.

The return code is the per-packet verdict:

|Return|Effect|
|---|---|
|`XDP_PASS`|packet continues up the network stack|
|`XDP_DROP`|packet is freed silently|
|`XDP_TX`|transmit back out the same interface|
|`XDP_REDIRECT`|forward to another interface, CPU or AF_XDP socket|
|`XDP_ABORTED`|error path, drop (for bugs, not policy)|

Header parsing is a chain of bounds checks. Each layer is validated before the next one is touched:

```c
/* filter.c */
#include <stdbool.h>
#include <linux/bpf.h>          /* struct xdp_md, XDP_PASS, XDP_DROP */
#include <linux/if_ether.h>
#include <linux/in.h>
#include <linux/ip.h>
#include <linux/tcp.h>

#include <bpf/bpf_helpers.h>    /* SEC(), the __uint/__type map macros */

#define __BPF__ 1
#include "maps.h"

SEC("xdp")
int xdp_filter(struct xdp_md *ctx) {
	void *data     = (void *)(long) ctx->data;
	void *data_end = (void *)(long) ctx->data_end;

	struct ethhdr *eth = data;
	if ((void *)(eth + 1) > data_end
	    || eth->h_proto != __builtin_bswap16(ETH_P_IP))
		goto pass;

	struct iphdr *ip = (void *)(eth + 1);
	if ((void *)(ip + 1) > data_end || ip->protocol != IPPROTO_TCP)
		goto pass;

	struct tcphdr *tcp = (void *) ip + ip->ihl * 4;
	if ((void *)(tcp + 1) > data_end)
		goto pass;

	void *payload = (void *) tcp + tcp->doff * 4;
	if (payload > data_end)
		goto pass;

	/* ... state lookup, event shipping: sections 5 and 6 ... */

pass:
	return XDP_PASS;
drop:
	return XDP_DROP;
}

char _license[] SEC("license") = "GPL";
```

Notes:

- `data_end - data` is the captured frame length; there is no `skb->len` here.
- `ip->ihl * 4` and `tcp->doff * 4` convert header-length fields (in 32-bit words) to bytes. Options make headers variable-length, never hardcode 20.
- `SEC("xdp")` names the ELF section; the loader selects the program by it (`sec xdp`).
- `<linux/bpf.h>` is the UAPI header (program/map types, `struct xdp_md`, verdict codes). `<bpf/bpf.h>` is the *userspace* libbpf API and must not be included here: it declares `bpf_map_lookup_elem()` as a function, while `bpf_helpers.h` declares it as a function pointer for the BPF side, and the two collide at compile time.
- The GPL license string is mandatory for GPL-only BPF helpers.

## 5. Per-source state in a map

Maps are the only memory shared between the kernel program and userspace, and the only way to keep state across packets. The program looks up the source IP on every packet, enforces flags set by userspace, and updates counters in place (map values are returned by pointer, writable directly):

```c
	__u32 key = __builtin_bswap32(ip->saddr);   /* network -> host order, once */
	__u64 now = bpf_ktime_get_ns();

	struct ip_info *entry = bpf_map_lookup_elem(&ip_counter, &key);
	if (entry) {
		if (entry->ignore)
			goto pass;            /* trusted, set by the configure tool */
		if (entry->ban)
			goto drop;            /* banned by the daemon */

		entry->counter++;
		entry->ns = now;
	} else {
		struct ip_info val = { .counter = 1, .ns = now };
		bpf_map_update_elem(&ip_counter, &key, &val, BPF_ANY);
	}
```

This is the enforcement point of the whole design: `ignore` and `ban` are just bits in a map value, but the kernel program reads them synchronously on every packet. Userspace flips the bits asynchronously (section 8) — that is the entire "userspace tells the kernel what to do" mechanism.

Pick one byte order for map keys and never mix: `ip->saddr` arrives in network byte order, the code above converts to host order once, at the boundary. A key byteswapped on one side and not the other makes lookups silently miss.

## 6. Shipping events: the ring buffer

`BPF_MAP_TYPE_RINGBUF` is a single circular buffer in kernel memory, shared by all CPUs (a perf buffer is per-CPU instead — ring buffer events arrive in one global order). Transfer is a three-step handshake:

1. **Reserve**: `bpf_ringbuf_reserve(&map, size, 0)` returns a pointer to a slot *inside* the ring. Non-blocking: returns NULL when the ring is full.
2. **Write**: fill the event in place. Zero-copy on the kernel side.
3. **Submit**: `bpf_ringbuf_submit(event, 0)` publishes the slot. Until submit, userspace cannot see it. `bpf_ringbuf_discard()` returns the slot without publishing.

Every reserved slot must be submitted or discarded — an abandoned reservation blocks the ring. Nothing may touch the pointer after submit.

```c
	struct data_t *event = bpf_ringbuf_reserve(&ringbuf_map, sizeof(*event), 0);
	if (!event)
		goto pass;      /* ring full: lose the event, not the packet */

	event->ip   = key;
	event->size = (__u32)(data_end - payload);

	for (int i = 0; i < DATA_RAW_SIZE; i++)
		event->data[i] = 0;
	for (int i = 0; i < DATA_RAW_SIZE; i++) {
		if (payload + i + 1 > data_end)
			break;
		event->data[i] = *(__u8 *)(payload + i);
	}

	bpf_ringbuf_submit(event, 0);
	goto pass;
```

Why the loops look like that: the verifier requires provably bounded loops, so the copy is capped by the constant `DATA_RAW_SIZE` with an explicit `data_end` check per byte. Events have fixed size (the ring needs the size at reserve time), so long payloads are truncated to 64 bytes and the true length is kept in `size`.

Note the failure policy: when the ring is full, the example drops the *event* but still passes the packet. Losing telemetry under load is acceptable; stalling the fast path is not. An XDP program can never sleep or wait.

## 7. Userspace consumer

The daemon finds the maps by their pinned paths, wraps the ring fd in a libbpf `ring_buffer`, and polls it. `ring_buffer__poll()` is an epoll wait with a timeout that invokes your callback for every new record:

```c
/* daemon.c */
#include <bpf/bpf.h>
#include <bpf/libbpf.h>
#include <pthread.h>
#include <signal.h>
#include <stdbool.h>
#include <stdio.h>
#include <string.h>
#include <unistd.h>

#include "maps.h"

static volatile bool exiting = false;
static int ringbuf_map_fd, ip_info_map_fd;

static void handle_signal(int sig) { exiting = true; }

static int handle_event(void *ctx, void *data, size_t data_sz) {
	const struct data_t *event = data;

	if (data_sz != sizeof(*event))
		return 0;

	printf("[%3u.%3u.%3u.%3u] size=%-4u\n",
	       (event->ip >> 24) & 0xFF, (event->ip >> 16) & 0xFF,
	       (event->ip >> 8) & 0xFF,  event->ip & 0xFF,
	       event->size);

	/* decision and enforcement: section 8 */

	return 0;
}

int main(void) {
	signal(SIGINT, handle_signal);
	signal(SIGTERM, handle_signal);

	ringbuf_map_fd = bpf_obj_get("/sys/fs/bpf/ringbuf_map");
	if (ringbuf_map_fd < 0) { perror("bpf_obj_get"); return 1; }

	ip_info_map_fd = bpf_obj_get("/sys/fs/bpf/ip_counter");
	if (ip_info_map_fd < 0) { perror("bpf_obj_get"); return 1; }

	struct ring_buffer *rb = ring_buffer__new(ringbuf_map_fd, handle_event, NULL, NULL);
	if (!rb) { fprintf(stderr, "ring_buffer__new failed\n"); return 1; }

	while (!exiting) {
		int err = ring_buffer__poll(rb, 100 /* ms */);
		if (err < 0)
			break;
	}

	ring_buffer__free(rb);
	return 0;
}
```

Mechanics worth knowing:

- `bpf_obj_get()` opens a map by its pinned path under `/sys/fs/bpf` — no loader, no skeleton, any process can attach to the same maps.
- libbpf mmaps the ring into the process; polling does not copy events through a syscall per record.
- The `data` pointer is only valid inside the callback. Copy the event if you need it later.
- The poll loop runs well on a dedicated thread; the rest of the daemon (timers, API, iteration) runs on others.

The same loop with the decision part removed is a standalone traffic recorder — dump `event->data` to a file and you have a payload dataset collector. That is the smallest useful consumer.

## 8. The decision and the control channel

The callback is where policy lives. Anything works here: byte signatures, rate windows, reputation lists, an external service. Example — a signature scan, no machine learning:

```c
static bool looks_malicious(const __u8 *data, __u32 size) {
	static const __u8 sig[] = { 'e', 'z', 'i', 'p', ':' };

	if (size < sizeof(sig))
		return false;
	for (__u32 i = 0; i + sizeof(sig) <= size; i++)
		if (memcmp(data + i, sig, sizeof(sig)) == 0)
			return true;
	return false;
}
```

The verdict is applied by editing the kernel-side state. A lookup-modify-update on the map increments the suspect counter and bans past the threshold:

```c
static void ip_suspect_plus(__u32 key) {
	struct ip_info value;

	if (bpf_map_lookup_elem(ip_info_map_fd, &key, &value) < 0)
		return;

	value.suspect++;
	if ((int) value.suspect > SUSPECT_THRESHOLD)
		value.ban = true;      /* from here the kernel drops this IP */

	bpf_map_update_elem(ip_info_map_fd, &key, &value, BPF_ANY);
}
```

Called from the callback:

```c
	if (looks_malicious(event->data, event->size))
		ip_suspect_plus(event->ip);
```

Two more tools complete the control channel.

**Ban is temporary.** A second thread walks the whole map with `bpf_map_get_next_key()` + `bpf_map_lookup_elem()` and pardons banned entries on a timer:

```c
static void *pardon_thread(void *arg) {
	__u32 key, next_key;
	struct ip_info value;

	while (!exiting) {
		key = 0;
		while (bpf_map_get_next_key(ip_info_map_fd, &key, &next_key) == 0) {
			if (bpf_map_lookup_elem(ip_info_map_fd, &next_key, &value) == 0
			    && value.ban) {
				value.counter = 80;   /* grace headroom, not zero */
				value.suspect = 0;
				value.ban     = false;
				bpf_map_update_elem(ip_info_map_fd, &next_key, &value, BPF_ANY);
			}
			key = next_key;
		}
		usleep(PARDON_INTERVAL_US);
	}
	return NULL;
}

pthread_t pt;
pthread_create(&pt, NULL, pardon_thread, NULL);
```

**Static configuration.** A tiny one-shot tool pre-loads trusted IPs so the daemon and operator can share the same map:

```c
/* configure.c */
#include <bpf/bpf.h>
#include <stdio.h>
#include <unistd.h>

#include "maps.h"

#define IP4_ADDR(a, b, c, d) ((__u32)(((a) << 24) | ((b) << 16) | ((c) << 8) | (d)))

static __u32 ignore_list[] = {
	IP4_ADDR(127, 0, 0, 1),
	IP4_ADDR(192, 168, 0, 1),
};

int main(void) {
	int fd = bpf_obj_get("/sys/fs/bpf/ip_counter");
	if (fd < 0) { perror("bpf_obj_get"); return 1; }

	for (unsigned i = 0; i < sizeof(ignore_list) / sizeof(__u32); i++) {
		struct ip_info value = { .counter = 555, .ignore = true };

		if (bpf_map_update_elem(fd, &ignore_list[i], &value, BPF_ANY) < 0)
			perror("bpf_map_update_elem");
	}

	close(fd);
	return 0;
}
```

## 9. Build, attach, pin

The kernel program is compiled with clang's BPF target, userspace with gcc. Attaching is one `ip` command; pinning publishes the maps at stable paths so the daemon can find them:

```make
CLANG ?= clang
GCC   ?= gcc

IFACE ?= xdp-local
# eth0 / eno1 / wlan0 ...

all: filter.o daemon configure

filter.o: filter.c maps.h
	$(CLANG) -target bpf -D__TARGET_ARCH_x86 -O2 -g -Wall -c -o $@ $<

daemon configure: %: %.c maps.h
	$(GCC) -O2 -Wall -o $@ $< -lbpf

install: all
	ip link set dev $(IFACE) xdp obj filter.o sec xdp
	bpftool map pin name ip_counter  /sys/fs/bpf/ip_counter
	bpftool map pin name ringbuf_map /sys/fs/bpf/ringbuf_map

delete:
	ip link set dev $(IFACE) xdp off
	rm -f /sys/fs/bpf/ip_counter /sys/fs/bpf/ringbuf_map

clean:
	rm -f filter.o daemon receiver configure
```

- Attach modes: plain `xdp` selects native (driver) mode; use `xdpgeneric` for NICs without XDP support — it runs later in the stack and is slower, but works everywhere (veth supports native mode).
- Pin **after** attach: the maps exist in the kernel only while the program holds them.
- The attachment does not survive reboot or link re-creation; re-run `install` from a service unit.
- `-D__TARGET_ARCH_x86` selects the arch-specific BPF helpers; use `arm64` etc. on other hosts.

## 10. Test lab

A veth pair with one end in a network namespace gives an isolated two-host setup on one machine:

```bash
ip link add xdp-remote type veth peer name xdp-local
ip netns add xdp-test
ip link set dev xdp-remote netns xdp-test
ip netns exec xdp-test ip address add 192.0.2.2/24 dev xdp-remote
ip netns exec xdp-test ip link set xdp-remote up
ip address add 192.0.2.1/24 dev xdp-local
ip link set xdp-local up
```

Attach XDP to `xdp-local`, then send crafted payloads from the namespace. `hping3 --file` puts arbitrary bytes into the packet payload:

```bash
# payload matching the signature from section 8
printf "%b" '\x65\x7a\x69\x70\x3a\x2f\x2f\x62\x6c\x61' > attack.bin

ip netns exec xdp-test hping3 -S -p 80 -i u50000 192.0.2.1 -c 20 --data 32 --file attack.bin
```

After `SUSPECT_THRESHOLD` bad verdicts the source IP is banned and the kernel starts dropping its packets without any userspace involvement.

## 11. Debugging

`bpf_printk()` from the kernel program lands in the ftrace ring:

```bash
echo 1 | sudo tee /sys/kernel/debug/tracing/options/trace_printk
sudo cat /sys/kernel/debug/tracing/trace_pipe
```

Inspect state without any of your own code:

```bash
ip -d link show dev xdp-local          # is a program attached, which mode
bpftool prog list                      # loaded BPF programs
bpftool map dump name ip_counter -p    # live map contents
bpftool map dump name ip_counter -p | jq 'del(.[] | .formatted)' > raw.json
```

## Common pitfalls

- **Verifier: `invalid access to packet`** — a pointer was dereferenced without a `data_end` check, or a loop has no constant bound. Every layer: check `(void *)(hdr + 1) > data_end` before use.
- **Writing to the event after `bpf_ringbuf_submit`** — the slot belongs to userspace from that point; the verifier rejects it and the data races anyway.
- **Ring wedged, no new events** — a reserved slot was neither submitted nor discarded, or the ring is full and reserve returns NULL. Always handle the NULL case; it is normal under load, not an error.
- **Userspace lookups silently miss** — byte order mismatch on the key. `ip->saddr` is network order; byteswap once at the boundary and store keys in host order everywhere, kernel and userspace alike.
- **Garbage fields in events** — struct layout mismatch between the two compilers. Include one shared header in both, fixed-width types only, no pointers; remember the reserved slot is uninitialized, zero it before partial copies.
- **`bpftool map pin` fails with `File exists`** — stale pins from a previous run survive unload. `rm` the pin files in the delete target before re-pinning.
- **Pin fails with `no such map`** — pinning was attempted before the program was attached, or the map name does not match `SEC(".maps")` variable name.
- **tcpdump does not see dropped packets** — native XDP runs before AF_PACKET taps, so `XDP_DROP` traffic is invisible to tcpdump. Verify drops with `bpf_printk` or map counters instead.
- **Program gone after reboot or interface flap** — `ip link ... xdp obj` is not persistent; re-attach from a systemd unit or a loader.
- **Attach fails on a physical NIC** — the driver lacks native XDP; retry with `xdpgeneric`. Also check for an already-attached program (`ip link set dev X xdp off` first).
- **Map fills up under spoofed flood** — use `BPF_MAP_TYPE_LRU_HASH`, not plain HASH, for per-source state, or the update starts failing exactly during the attack you are trying to survive.
- **Daemon burns a CPU core** — a bare `while (1);` in main. The poll thread does the work; park main with `pause()` and exit from the signal handler.

## Related

- [[kernel_modules]] — the loadable-module model, for contrast with verified BPF programs
- [[ebpf_datapath]] — every mechanism behind this example: maps, ringbuffer internals, `bpf()` and `bpf_link`
- [[netfilter_conntrack_queue]] — the opposite trade-off: copy packets to userspace for a verdict
