---
aliases:
- eBPF datapath
- XDP to userspace
- BPF maps ringbuf perf buffer
- bpf syscall and bpf_link
tags:
  - linux
  - ebpf
  - xdp
  - bpf
  - ringbuf
  - perf
  - libbpf
  - netlink
  - kernel
  - network
  - cheatsheet
---

# eBPF datapath: XDP, maps and the road back to userspace
> every mechanism that moves packets, state and events across the kernel boundary — and what each one costs

## 1. Two planes, one contract

A BPF program is not a daemon and not a module. It is a verified function that the kernel calls at a fixed point in its own code, with a fixed context, for as long as it stays attached. Everything else is arrangement around that fact:

```
        data plane (per packet, no syscalls)             control plane (rare syscalls)
        ────────────────────────────────────             ─────────────────────────────
 NIC ──▶ XDP prog ──▶ verdict (PASS/DROP/TX/REDIRECT)     bpf(BPF_MAP_UPDATE_ELEM)  ──▶ map ──▶ next packet
            │
            ├──▶ map lookup/update (shared state)        bpf(BPF_PROG_LOAD) / LINK_CREATE
            │
            └──▶ ringbuf / perf buffer ──▶ mmap'd pages ──▶ userspace poll()
```

Per packet the kernel does not enter userspace, does not take a syscall, and does not allocate an skb (at XDP). Userspace participates by *changing state* and by *draining buffers*: a map update on the control plane is visible to every subsequent packet on the data plane.

The six mechanisms, and what each one is actually for:

| Mechanism | Purpose | Transport |
|---|---|---|
| BPF maps | shared state, both directions | kernel memory, fd-addressed |
| Ring buffer (`BPF_MAP_TYPE_RINGBUF`) | events kernel → userspace, one global order | mmap'd ring + epoll |
| Perf buffer (`BPF_MAP_TYPE_PERF_EVENT_ARRAY`) | events kernel → userspace, per-CPU | one perf ring per CPU |
| `bpf()` syscall | load programs, create/read/write maps, create links | a real syscall, control plane only |
| `bpf_link` | attachment as an object with a lifetime | fd; close = detach |
| Netlink (`RTM_SETLINK`) | XDP attach/detach as interface state | rtnetlink, `IFLA_XDP_*` |

The rest of this note takes them one by one, then builds a complete blocklist filter that uses all of them.

## 2. Where a program can run

The hook decides the context struct, what the program may do, and what its return value means:

| Hook | Section / attach | Context | Return value |
|---|---|---|---|
| XDP | `SEC("xdp")`, netlink or link | `struct xdp_md` | `XDP_PASS/DROP/TX/REDIRECT/ABORTED` |
| TC ingress/egress | `SEC("tc")`, netlink (`tc filter`) | `struct __sk_buff` | `TC_ACT_OK/SHOT/DROP/REDIRECT` |
| Socket filter | `SEC("socket")`, `SO_ATTACH_BPF` | `struct __sk_buff` | bytes to keep |
| cgroup/skb, cgroup/sock | link on a cgroup fd | `struct __sk_buff` | 0/1 allow-deny |
| kprobe / tracepoint | perf event or link | registers / tracepoint args | ignored |
| perf_event | `SEC("perf_event")` | `struct bpf_perf_event_data` | ignored |
| struct_ops | link on a kernel subsystem | subsystem-specific | subsystem-specific |

XDP is the only hook that runs *before* the skb exists, inside the driver's RX path (`XDP_FLAGS_DRV_MODE`) or in the generic path just above the stack (`XDP_FLAGS_SKB_MODE`). The earlier it runs, the cheaper the drop and the smaller the API surface: no `skb`, no `bpf_skb_store_bytes()`, no kernel helpers that sleep.

## 3. The `bpf()` syscall: every object is a file descriptor

One syscall multiplexes the entire control plane:

```c
int bpf (int cmd, union bpf_attr *attr, unsigned int size);
```

`cmd` selects the operation, `attr` carries its arguments, `size` is `sizeof(union bpf_attr)` as known to *your* userspace — that is the forward/backward compatibility mechanism: the kernel zero-checks the tail it does not know.

The commands a datapath program needs:

| Command | Effect |
|---|---|
| `BPF_MAP_CREATE` | create a map, returns a map fd |
| `BPF_MAP_LOOKUP_ELEM` / `UPDATE_ELEM` / `DELETE_ELEM` | element access from userspace |
| `BPF_MAP_GET_NEXT_KEY` | iterate keys |
| `BPF_MAP_*_BATCH` | lookup/update/delete in batches (one syscall for N elements) |
| `BPF_PROG_LOAD` | verify and load a program, returns a prog fd |
| `BPF_LINK_CREATE` / `LINK_DETACH` | attach as an object (section 6) |
| `BPF_PROG_ATTACH` / `PROG_DETACH` | classic cgroup attach |
| `BPF_OBJ_PIN` / `OBJ_GET` | publish/fetch a map, prog or link under `/sys/fs/bpf` |
| `BPF_PROG_TEST_RUN` | run a program on a supplied packet, in-kernel |
| `BPF_BTF_LOAD` | upload BTF metadata |

Creating a map with the raw syscall — no libbpf — is this short:

```c
/* map_create.c - create a BPF map with the raw bpf() syscall */
#include <errno.h>
#include <linux/bpf.h>
#include <stdio.h>
#include <string.h>
#include <sys/syscall.h>
#include <unistd.h>

static int bpf (int cmd, union bpf_attr *attr)
{
	return syscall ( __NR_bpf, cmd, attr, sizeof (*attr) );
}

int main (void)
{
	union bpf_attr attr;
	int fd;

	memset ( &attr, 0, sizeof (attr) );
	attr.map_type    = BPF_MAP_TYPE_HASH;
	attr.key_size    = sizeof (__u32);
	attr.value_size  = sizeof (__u64);
	attr.max_entries = 1024;
	strcpy ( attr.map_name, "demo_hash" );   /* BPF_OBJ_NAME_LEN = 16 */

	fd = bpf ( BPF_MAP_CREATE, &attr );
	if (fd < 0) {
		fprintf ( stderr, "BPF_MAP_CREATE: %s\n", strerror (errno) );
		return 1;
	}
	printf ( "map fd = %d\n", fd );
	close ( fd );        /* destroyed when the last fd is closed */
	return 0;
}
```

The fd *is* the object. There is no name, no path, no global namespace: a map lives while at least one fd references it, and dies on the last `close()`. Pinning (`BPF_OBJ_PIN`) is what turns an fd into a path under `/sys/fs/bpf` so an unrelated process can `BPF_OBJ_GET` it later. Valid `map_name` characters are `A-Z a-z 0-9 _ .`.

Unprivileged users cannot do any of this: since `kernel.unprivileged_bpf_disabled = 2` (the default on most distributions since 2021) `BPF_MAP_CREATE` and `BPF_PROG_LOAD` return `EPERM` without `CAP_BPF`/`CAP_NET_ADMIN`. The program above prints `Operation not permitted` for uid 1000 — that is the expected result, not a bug.

## 4. Maps: the shared state

A map is a typed key/value store that both sides address by fd. The BPF program uses helpers that compile to direct memory access; userspace uses the syscall. Common types:

| Type | Shape | Use |
|---|---|---|
| `BPF_MAP_TYPE_HASH` | key → value, preallocated by default | lookups by 5-tuple, blocklists |
| `BPF_MAP_TYPE_LRU_HASH` | hash with eviction | per-source state under spoofed floods |
| `BPF_MAP_TYPE_ARRAY` | index → value, fixed size | config slots, counter arrays |
| `BPF_MAP_TYPE_PERCPU_ARRAY` / `PERCPU_HASH` | one value per CPU | counters without atomics |
| `BPF_MAP_TYPE_PROG_ARRAY` | index → program fd | tail calls |
| `BPF_MAP_TYPE_HASH_OF_MAPS` / `ARRAY_OF_MAPS` | map-in-map | per-tenant or per-interface state |
| `BPF_MAP_TYPE_LPM_TRIE` | longest-prefix match | routing-style prefix tables |
| `BPF_MAP_TYPE_DEVMAP` / `CPUMAP` / `XSKMAP` | redirect targets | `XDP_REDIRECT` |
| `BPF_MAP_TYPE_RINGBUF` | record ring | events to userspace (section 5) |
| `BPF_MAP_TYPE_PERF_EVENT_ARRAY` | perf ring per CPU | events, legacy path |
| `BPF_MAP_TYPE_ARENA` | shared memory arena | large objects, `bpf_arena` |

Creation flags worth knowing:

| Flag | Effect |
|---|---|
| `BPF_F_NO_PREALLOC` | allocate elements on demand (hash): saves memory, update can fail with `ENOMEM` |
| `BPF_F_MMAPABLE` | map memory is mmap'able from userspace |
| `BPF_F_RDONLY_PROG` / `BPF_F_WRONLY_PROG` | restrict the BPF side to read/write only |
| `BPF_F_LOCK` | use the `bpf_spin_lock` inside the value for updates |
| `BPF_F_ZERO_SEED` | deterministic hash seed (testing) |

Update flags on the syscall and the helper: `BPF_ANY` (create or update), `BPF_NOEXIST` (create only), `BPF_EXIST` (update only).

**Sync semantics — the part that bites.** `bpf_map_update_elem()` "replaces existing elements atomically" (kernel doc, `map_hash.rst`): an existing element's value is copied in place, so a concurrent reader can observe part of the new value with part of the old one if the value is wider than the machine word and nobody synchronizes. The tools available:

- **Per-CPU maps** — the cheapest answer for counters. No cross-CPU sharing, no atomics, no cache-line bouncing. A userspace lookup returns the whole per-CPU block: `round_up(value_size, 8) * libbpf_num_possible_cpus()` bytes; a userspace update writes *every* CPU's copy (`onallcpus=true` in the kernel path), which is why one update costs O(ncpus).
- **Atomic read-modify-write in the program** — `__sync_fetch_and_add(&value->packets, 1)` on a value returned by `bpf_map_lookup_elem()`. For a hash entry this is a real atomic instruction on shared cache lines; correct but not free.
- **`struct bpf_spin_lock` inside the value** (kernel ≥ 5.1) with `bpf_spin_lock()`/`bpf_spin_unlock()` in the program and `BPF_F_LOCK` on userspace updates. This is the only way to update a multi-field value consistently.
- **Last-writer-wins** — acceptable when the fields are independent flags, which is exactly the blocklist case: a `u8` value has no torn state.

Iterating a hash from userspace has an edge case the doc states directly: if `cur_key` is deleted between `get_next_key` calls, the call returns the *first* key instead of `ENOENT`. Snapshot the keys first (what the example below does), or use the batch API.

## 5. Getting events out: ring buffer vs perf buffer

Both are mmap'd circular buffers written by the program and read by userspace. They differ in one structural decision: **per-CPU or shared**.

| | Ring buffer | Perf buffer |
|---|---|---|
| Map type | `BPF_MAP_TYPE_RINGBUF` | `BPF_MAP_TYPE_PERF_EVENT_ARRAY` |
| Buffers | one, shared by all CPUs | one per CPU |
| Ordering | global, reservation order | per-CPU only |
| Memory | `max_entries` total, power of two | `page_cnt` pages × possible CPUs |
| BPF API | `reserve`/`submit`/`discard`, or `output` | `bpf_perf_event_output()` only |
| Event size | constant at reserve, arbitrary with `output` | arbitrary |
| Userspace | `ring_buffer__new/poll/consume` | `perf_buffer__new/poll` |
| Lost events | reservation returns `NULL` | lost counter in the perf ring |
| Minimum kernel | 5.8 | 4.4 |

**Ring buffer internals.** One MPSC ring. Reservation advances the producer counter under a spinlock; commits are lockless. Each record has an 8-byte header with a busy bit and a discard bit, so a consumer only sees records in reservation order, and only after all earlier reservations commit. The data area is mapped twice back-to-back in virtual memory, so records that wrap around the end are still contiguous — neither side implements wraparound.

Three-step handshake in the program:

```c
	struct drop_event *ev = bpf_ringbuf_reserve ( &events, sizeof (*ev), 0 );
	if (!ev)
		return XDP_PASS;          /* ring full: lose the event, not the packet */

	ev->saddr = ip->saddr;
	ev->len   = data_end - data;
	bpf_ringbuf_submit ( ev, 0 );     /* or bpf_ringbuf_discard(ev, 0) */
```

- `reserve` needs a **compile-time constant** size: the verifier checks that the program cannot write outside the record. Use `bpf_ringbuf_output()` instead when the size is only known at runtime — it copies, but accepts any `size`.
- The verifier tracks every reservation as a reference; forgetting `submit`/`discard` is a load-time error, not a leak.
- `BPF_RB_NO_WAKEUP` and `BPF_RB_FORCE_WAKEUP` override the default adaptive notification: `commit` wakes a waiting consumer only if the consumer had already caught up to the previous record, which is what keeps throughput high without per-event wakeups.
- `bpf_ringbuf_query()` returns `BPF_RB_AVAIL_DATA`, `BPF_RB_RING_SIZE`, `BPF_RB_CONS_POS`, `BPF_RB_PROD_POS` — snapshots for heuristics and debugging only.

**Userspace side.** `ring_buffer__new(map_fd, cb, ctx, NULL)` mmaps producer page, consumer page and the double-mapped data area, then `ring_buffer__poll(rb, timeout_ms)` epoll-waits on the map fd and invokes the callback once per record. There is no copy per event and no syscall per event: a syscall happens only when the consumer actually has to sleep or wake. `ring_buffer__consume()` drains without waiting; `ring_buffer__epoll_fd()` lets you integrate the ring into an existing event loop.

**Perf buffer, for comparison.** The program calls `bpf_perf_event_output(ctx, &perf_map, flags, data, size)`; the low 32 bits of `flags` are the target CPU, or `BPF_F_CURRENT_CPU`. Userspace must first create one perf event per CPU (`PERF_TYPE_SOFTWARE`, `PERF_COUNT_SW_BPF_OUTPUT`, `PERF_SAMPLE_RAW`) and store the fds in the array map — which is what `perf_buffer__new()` does. Consequence: N rings, N× memory, no global order, and events can be lost; the perf path also has a hard per-sample header cost. Use it only when you need its extra metadata or support kernels older than 5.8. Everything new should use the ring buffer.

## 6. `bpf_link`: attachment with a lifetime

Classic attaches (`BPF_PROG_ATTACH`, tc netlink, kprobe perf events) leave the program attached when the loading process exits — the attachment belongs to the target, not to your process. A **link** inverts that: `BPF_LINK_CREATE` returns an fd that represents the attachment itself.

- close the link fd, or exit the process → **detach**;
- `BPF_OBJ_PIN` the link under `/sys/fs/bpf` → the attachment survives, and any process can `BPF_OBJ_GET` it;
- `BPF_LINK_DETACH` → explicit detach, fd stays valid;
- some link types support `bpf_link_update()` — replace the program without re-attaching. XDP links do (`.update_prog` in `bpf_xdp_link_lops`).

Link types (`enum bpf_link_type`): `RAW_TRACEPOINT`, `TRACING`, `CGROUP`, `ITER`, `NETNS`, `XDP` (6), `PERF_EVENT` (7), `KPROBE_MULTI`, `STRUCT_OPS`, `NETFILTER`, `TCX`, `UPROBE_MULTI`, `NETKIT`, `SOCKMAP`.

For XDP there are **two** attach paths, and they are not equivalent:

| | `bpf_xdp_attach()` / `bpf_xdp_detach()` | `bpf_program__attach_xdp()` |
|---|---|---|
| Mechanism | netlink `RTM_SETLINK` | `BPF_LINK_CREATE` with `BPF_XDP` |
| Kernel object | interface state | `bpf_link` (type XDP) |
| Lifetime | survives process exit | dies with the fd |
| Replace program | re-attach with `XDP_FLAGS_REPLACE` | `bpf_link_update()` |
| Flags | `XDP_FLAGS_*` | same values in `link_create.flags` |

libbpf's `bpf_xdp_attach()` is implemented on rtnetlink (`__bpf_set_link_xdp_fd_replace`); `bpf_program__attach_xdp()` goes through `BPF_LINK_CREATE` with `target_ifindex`. Both are supported by kernel 6.12.

## 7. Netlink: how XDP is attached to an interface

XDP predates `bpf_link`, and the original channel is rtnetlink: an `RTM_SETLINK` for the interface with an `IFLA_XDP` nested attribute:

```
RTM_SETLINK  (struct ifinfomsg { ifi_index = if_nametoindex("eth0") })
  └─ IFLA_XDP
       ├─ IFLA_XDP_FD          prog fd (or -1 to detach)
       ├─ IFLA_XDP_FLAGS       XDP_FLAGS_*
       └─ IFLA_XDP_EXPECTED_FD replace only if this program is attached
```

Flags:

| Flag | Meaning |
|---|---|
| `XDP_FLAGS_SKB_MODE` | generic XDP, any driver, after skb allocation |
| `XDP_FLAGS_DRV_MODE` | native XDP, driver must support it |
| `XDP_FLAGS_HW_MODE` | offload to the NIC |
| `XDP_FLAGS_UPDATE_IF_NOEXIST` | fail if a program is already attached |
| `XDP_FLAGS_REPLACE` | replace only the program given in `EXPECTED_FD` |

`XDP_FLAGS_MODES` is the mask of the three mode bits; exactly one mode may be set. The same request is what `ip link` sends:

```bash
ip link set dev lo xdpgeneric obj blocker.bpf.o sec xdp
ip link show dev lo                     # ... prog/xdp id N
ip link set dev lo xdpgeneric off       # detach
```

`bpftool net attach xdp generic id <N> dev lo` and `bpftool net detach xdp dev lo` wrap the same netlink request.

## 8. The complete example: a userspace-driven blocklist

Two files. The program sees every IPv4 packet, looks the source up in a hash, drops matches, counts everything in per-CPU counters, and ships one record per drop through a ring buffer. The loader loads it, fills the map in batches, attaches with netlink, drains the ring, prints counters, and detaches on Ctrl-C.

### 8.1 The BPF program

```c
// SPDX-License-Identifier: GPL-2.0
/* blocker.bpf.c - XDP filter with a userspace-controlled blocklist */
#include <linux/bpf.h>
#include <linux/if_ether.h>
#include <linux/ip.h>

#include <bpf/bpf_helpers.h>

#define MAX_RULES 4096

/* key: IPv4 address in network byte order, exactly as in ip->saddr */
struct {
	__uint(type, BPF_MAP_TYPE_HASH);
	__uint(max_entries, MAX_RULES);
	__type(key, __u32);
	__type(value, __u8);
} blocklist SEC(".maps");

/* one record per dropped packet, consumed in userspace */
struct drop_event {
	__u32 saddr;
	__u32 daddr;
	__u32 len;
};

struct {
	__uint(type, BPF_MAP_TYPE_RINGBUF);
	__uint(max_entries, 1 << 20);          /* 1 MiB */
} events SEC(".maps");

/* per-CPU counters: no atomics, no cache-line bouncing */
enum { STAT_PACKETS, STAT_DROPPED, STAT_BYTES };

struct {
	__uint(type, BPF_MAP_TYPE_PERCPU_ARRAY);
	__uint(max_entries, 3);
	__type(key, __u32);
	__type(value, __u64);
} stats SEC(".maps");

static __always_inline void stat_add(__u32 key, __u64 delta)
{
	__u64 *slot = bpf_map_lookup_elem(&stats, &key);

	if (slot)
		*slot += delta;
}

SEC("xdp")
int xdp_blocker(struct xdp_md *ctx)
{
	void *data = (void *)(long)ctx->data;
	void *data_end = (void *)(long)ctx->data_end;
	struct ethhdr *eth = data;
	struct iphdr *ip;
	__u32 src;

	if ((void *)(eth + 1) > data_end)
		return XDP_PASS;
	if (eth->h_proto != __builtin_bswap16(ETH_P_IP))
		return XDP_PASS;

	ip = (void *)(eth + 1);
	if ((void *)(ip + 1) > data_end)
		return XDP_PASS;

	stat_add(STAT_PACKETS, 1);
	stat_add(STAT_BYTES, data_end - data);

	src = ip->saddr;
	if (bpf_map_lookup_elem(&blocklist, &src)) {
		struct drop_event *ev;

		stat_add(STAT_DROPPED, 1);

		ev = bpf_ringbuf_reserve(&events, sizeof(*ev), 0);
		if (ev) {                       /* NULL: ring full, skip event */
			ev->saddr = ip->saddr;
			ev->daddr = ip->daddr;
			ev->len = data_end - data;
			bpf_ringbuf_submit(ev, 0);
		}
		return XDP_DROP;
	}

	return XDP_PASS;
}

char _license[] SEC("license") = "GPL";
```

Every dereference is preceded by a `data_end` check — that is not defensive style, it is the only way the verifier accepts the access. `__builtin_bswap16()` converts the little-endian constant `ETH_P_IP` for comparison with the on-wire big-endian field.

### 8.2 The loader

```c
// SPDX-License-Identifier: GPL-2.0
/* blocker.c - load, configure and monitor blocker.bpf.c */
#include <arpa/inet.h>
#include <linux/if_link.h>
#include <bpf/bpf.h>
#include <bpf/libbpf.h>
#include <errno.h>
#include <net/if.h>
#include <signal.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>

#define BATCH 64
#define MAX_RULES 4096

static volatile sig_atomic_t stop;

static void on_signal(int sig)
{
	(void)sig;
	stop = 1;
}

/* Snapshot the keys first: deleting while iterating can skip entries. */
static int clear_map(int fd)
{
	static __u32 keys[MAX_RULES];
	__u32 cur, next;
	int n = 0, i;

	if (bpf_map_get_next_key(fd, NULL, &cur) < 0)
		return -errno;                  /* empty map: -ENOENT */

	while (n < MAX_RULES) {
		keys[n++] = cur;
		if (bpf_map_get_next_key(fd, &cur, &next) < 0)
			break;
		cur = next;
	}

	for (i = 0; i < n; i++)
		if (bpf_map_delete_elem(fd, &keys[i]) < 0 && errno != ENOENT)
			return -errno;
	return 0;
}

static int load_rules(const char *path, int fd)
{
	static __u32 keys[BATCH];
	static __u8 values[BATCH];
	char line[128];
	FILE *f;
	int ret;

	ret = clear_map(fd);
	if (ret && ret != -ENOENT) {
		fprintf(stderr, "clear_map: %s\n", strerror(-ret));
		return ret;
	}

	f = fopen(path, "r");
	if (!f) {
		perror(path);
		return -errno;
	}

	unsigned int n = 0, total = 0;

	while (fgets(line, sizeof(line), f)) {
		char *s = line, *end;
		__u32 ip;

		if (strchr(s, '#'))
			*strchr(s, '#') = '\0';
		while (*s == ' ' || *s == '\t')
			s++;
		end = s + strcspn(s, " \t\r\n");
		*end = '\0';
		if (!*s)
			continue;
		if (inet_pton(AF_INET, s, &ip) != 1) {
			fprintf(stderr, "skip: <%s>\n", s);
			continue;
		}

		keys[n] = ip;                   /* already network byte order */
		values[n] = 1;
		if (++n == BATCH) {
			__u32 cnt = n;

			if (bpf_map_update_batch(fd, keys, values, &cnt, NULL) < 0) {
				perror("bpf_map_update_batch");
				fclose(f);
				return -errno;
			}
			total += cnt;
			n = 0;
		}
	}
	fclose(f);

	if (n) {
		__u32 cnt = n;

		if (bpf_map_update_batch(fd, keys, values, &cnt, NULL) < 0) {
			perror("bpf_map_update_batch");
			return -errno;
		}
		total += cnt;
	}

	printf("blocklist: %u rules\n", total);
	return 0;
}

struct drop_event {
	__u32 saddr;
	__u32 daddr;
	__u32 len;
};

static int on_event(void *ctx, void *data, size_t len)
{
	const struct drop_event *ev = data;
	char src[INET_ADDRSTRLEN], dst[INET_ADDRSTRLEN];

	(void)ctx;
	if (len != sizeof(*ev))
		return 0;

	inet_ntop(AF_INET, &ev->saddr, src, sizeof(src));
	inet_ntop(AF_INET, &ev->daddr, dst, sizeof(dst));
	printf("drop %s -> %s (%u bytes)\n", src, dst, ev->len);
	return 0;
}

static void print_stats(int fd)
{
	__u64 sum[3] = { 0 };
	int ncpus = libbpf_num_possible_cpus();
	size_t vlen = (sizeof(__u64) + 7) & ~7UL;
	__u64 *percpu;
	int i, cpu;

	if (ncpus <= 0)
		return;
	percpu = calloc(ncpus, vlen);
	if (!percpu)
		return;

	for (i = 0; i < 3; i++) {
		__u32 key = i;

		if (bpf_map_lookup_elem(fd, &key, percpu) < 0)
			continue;
		for (cpu = 0; cpu < ncpus; cpu++)
			sum[i] += percpu[cpu * (vlen / sizeof(__u64))];
	}

	printf("packets %llu  dropped %llu  bytes %llu\n",
	       (unsigned long long)sum[0], (unsigned long long)sum[1],
	       (unsigned long long)sum[2]);

	free(percpu);
}

int main(int argc, char **argv)
{
	struct bpf_object *obj;
	struct bpf_program *prog;
	struct ring_buffer *rb;
	__u32 flags = XDP_FLAGS_UPDATE_IF_NOEXIST | XDP_FLAGS_SKB_MODE;
	int ifindex, err, blocklist_fd, stats_fd, events_fd;

	if (argc != 3) {
		fprintf(stderr, "usage: %s <iface> <rules-file>\n", argv[0]);
		return 1;
	}

	ifindex = if_nametoindex(argv[1]);
	if (!ifindex) {
		fprintf(stderr, "%s: %s\n", argv[1], strerror(errno));
		return 1;
	}

	obj = bpf_object__open_file("blocker.bpf.o", NULL);
	if (!obj) {
		fprintf(stderr, "open: %s\n", strerror(errno));
		return 1;
	}

	err = bpf_object__load(obj);
	if (err) {
		fprintf(stderr, "load: %s (root or CAP_BPF required)\n", strerror(-err));
		return 1;
	}

	prog = bpf_object__find_program_by_name(obj, "xdp_blocker");
	blocklist_fd = bpf_map__fd(bpf_object__find_map_by_name(obj, "blocklist"));
	stats_fd = bpf_map__fd(bpf_object__find_map_by_name(obj, "stats"));
	events_fd = bpf_map__fd(bpf_object__find_map_by_name(obj, "events"));

	rb = ring_buffer__new(events_fd, on_event, NULL, NULL);
	if (!rb) {
		fprintf(stderr, "ring_buffer__new: %s\n", strerror(errno));
		return 1;
	}

	err = load_rules(argv[2], blocklist_fd);
	if (err)
		return 1;

	err = bpf_xdp_attach(ifindex, bpf_program__fd(prog), flags, NULL);
	if (err) {
		fprintf(stderr, "bpf_xdp_attach: %s\n", strerror(-err));
		return 1;
	}

	signal(SIGINT, on_signal);
	signal(SIGTERM, on_signal);

	printf("attached to %s (generic XDP), Ctrl-C to detach\n", argv[1]);
	while (!stop) {
		err = ring_buffer__poll(rb, 1000 /* ms */);
		if (err == -EINTR)
			break;
		if (err < 0 && err != -EAGAIN) {
			fprintf(stderr, "ring_buffer__poll: %s\n", strerror(-err));
			break;
		}
		print_stats(stats_fd);
	}

	ring_buffer__free(rb);
	bpf_xdp_detach(ifindex, XDP_FLAGS_SKB_MODE, NULL);
	bpf_object__close(obj);
	return 0;
}
```

Notes on the loader:

- `bpf_object__open_file()` parses the ELF, `bpf_object__load()` creates the maps and loads every program in it. After that, maps are ordinary fds — `bpf_map__fd()` — and the program is `bpf_program__fd()`.
- `load_rules()` uses `bpf_map_update_batch()`: 64 rules per syscall instead of 64 syscalls. Replace the file contents and call it again and the kernel sees the new list atomically per batch, packet by packet.
- `clear_map()` snapshots keys before deleting. Deleting during `get_next_key` iteration is exactly the case the kernel doc warns about (it silently restarts from the first key).
- `print_stats()` reads the per-CPU block and sums it. `libbpf_num_possible_cpus()` is the CPU count the map was sized for, not `nproc` online.
- Attach uses `XDP_FLAGS_SKB_MODE` so the example works on any driver, including `lo`; switch to `XDP_FLAGS_DRV_MODE` for production.

### 8.3 Build and run

```bash
clang -O2 -g -target bpf -c blocker.bpf.c -o blocker.bpf.o
gcc -O2 -g -Wall -Wextra -o blocker blocker.c -lbpf

printf '8.8.8.8\n203.0.113.10  # comment\n' > rules.txt
sudo ./blocker lo rules.txt
```

Expected output:

```
blocklist: 2 rules
attached to lo (generic XDP), Ctrl-C to detach
packets 0  dropped 0  bytes 0
```

Then generate traffic (`ping 8.8.8.8`): every reply from that address is dropped before the stack sees it, and each drop produces one line:

```
drop 8.8.8.8 -> 192.0.2.15 (84 bytes)
packets 12  dropped 12  bytes 1008
```

`Ctrl-C` detaches and exits. Failure to load as a normal user prints `load: Operation not permitted (root or CAP_BPF required)`.

## 9. What happens per packet, and what it costs

For one packet that matches nothing:

1. driver (or generic path) calls the program — one indirect call, no skb;
2. two bounds checks, two header reads;
3. two per-CPU array lookups and two increments — each is a pointer add and a store into this CPU's cache line;
4. one hash lookup — hash the 4-byte key, walk a bucket, compare;
5. return `XDP_PASS`.

No syscall, no lock, no allocation, no copy. The per-packet cost is tens of nanoseconds when the working set is in cache; the hash lookup dominates and a cache miss on the map bucket can cost more than everything else together. Two consequences drive the design:

- **Counters must be per-CPU.** A shared `u64` incremented by every CPU turns one hot cache line into a ping-pong; `BPF_MAP_TYPE_PERCPU_ARRAY` gives each CPU its own line and userspace sums on read.
- **Batch the control plane.** A rule list is loaded with 64-entry batch syscalls and then costs nothing per packet. Whether userspace updates the map once a second or once a minute is invisible to the datapath; whether it updates per packet would be catastrophic.

The ring buffer adds cost only for packets that produce events, and only a `reserve` (pointer bump under a per-CPU-serialized spinlock) unless the consumer is behind, in which case the commit wakes it. A consumer that keeps up costs the producer almost nothing; that adaptive notification is the difference between a ring buffer and a wakeup storm.

Where a syscall *does* appear: `bpf_map_update_elem()` from userspace is roughly a microsecond-scale operation (syscall entry, copy, hash insert); an XDP pass is two orders of magnitude cheaper. That ratio is the whole argument for the split: policy is expensive but rare, the datapath is trivial but must run at line rate.

## 10. What the verifier will not let you do

Every program passes the verifier before it runs. The checks that shape real code:

- **Memory safety** — every pointer is typed, and every packet access must be provably within `[data, data_end]`. That is why the code above checks `(void *)(eth + 1) > data_end` *before* touching `eth->h_proto`.
- **Bounded stack** — 512 bytes (`MAX_BPF_STACK`), no VLAs, no alloca. Large scratch buffers do not exist; use a per-CPU array map as a heap or `bpf_ringbuf_reserve()`.
- **Bounded loops** — loops are allowed (since 5.3) but must provably terminate; the verifier explores states until the bound. `for (i = 0; i < 64; i++)` is fine, `while (x)` over a packet field is not.
- **Helper whitelist** — a program can call only the helpers listed for its program type. There is no `open()`, no `malloc()`, no way to call into userspace: the only exits from the sandbox are map operations, ring/perf writes, redirects and return codes.
- **No sleeping** — no helper that can block is available to XDP; the program runs in softirq/NMI-adjacent context.
- **License gate** — helpers marked GPL-only are rejected unless `char _license[] SEC("license") = "GPL";` is present.
- **Reference tracking** — a reserved ring-buffer record must be submitted or discarded on every path; map pointers must not escape.

Consequences worth stating plainly: an XDP program cannot send a packet "to userspace and wait". It can only drop/pass/redirect now, leave state in a map, or enqueue an event. Any decision that needs userspace is therefore *asynchronous* — it affects the next packet, not this one.

## 11. Hooks beyond XDP

| Need | Hook | Why not XDP |
|---|---|---|
| Drop before skb allocation | XDP | — |
| Inspect/modify after routing, per-cgroup policy | TC (`cls_bpf`) | XDP has no routing info, no egress |
| Per-process socket policy | cgroup/skb, `SO_ATTACH_BPF` | XDP sees packets, not sockets |
| Per-packet verdict with userspace analysis | NFQUEUE / AF_XDP | XDP cannot block on userspace |
| Kernel function tracing | kprobe/fentry, tracepoint | not a packet path |

XDP handles **ingress only**. Egress filtering, NAT, connection tracking and anything that needs the socket layer belong to TC or netfilter; a common design is XDP for the cheap early drop and TC for the rest.

## Pitfalls

- **Assuming map updates are atomic for multi-field values** — element replacement is atomic, but a reader can observe a partially updated struct; use per-CPU maps, `bpf_spin_lock` + `BPF_F_LOCK`, or independent scalar fields.
- **Measuring per-CPU stats with `nproc`** — the map is sized by *possible* CPUs; a lookup must return `round_up(value_size, 8) * possible_cpus` bytes or the copy fails with `EINVAL`.
- **Byte order at the map boundary** — `ip->saddr` is network order; a key inserted in host order never matches. Pick one order and convert once.
- **`bpf_map_get_next_key()` plus deletion** — deleting the current key makes the next call return the first key again; snapshot keys or use batch ops.
- **Forgetting `bpf_ringbuf_submit()`** — the verifier rejects the program; on the userspace side an un-drained ring fills and `reserve` starts returning `NULL`.
- **Attaching native XDP to a driver that does not support it** — `bpf_xdp_attach` returns `EOPNOTSUPP`; fall back to `XDP_FLAGS_SKB_MODE` or check `ip link help`.
- **Expecting detach on exit** — `bpf_xdp_attach()` leaves the program on the interface; only the link API ties the attachment to a process lifetime.
- **Treating `XDP_DROP` as policy for TCP** — dropping a SYN silently is a blackhole; for anything smarter you need TC/NFQUEUE or an XDP program that also answers (XDP_TX), which is what XDP-based load balancers do.
- **`BPF_LINK_CREATE` on an old kernel** — XDP links need a modern kernel; the netlink path works everywhere.

## Related

- [[xdp_ringbuf_filter]] — the same mechanisms assembled into an IDS-style control loop, with the shared-header trick
- [[netlink]] — generic netlink families, attributes and libmnl clients
- [[kernel_modules]] — the other way to run code in the kernel, and why BPF is different
- [[kernel_ring_buffers]] — kfifo, the in-kernel ring buffer that predates BPF ringbuf
- [[abi]] — syscall ABI, struct layout and what `union bpf_attr` compatibility means
- [[bpf_uapi]] — BPF syscall/attr versioning, BTF/CO-RE and helper vs kfunc stability contracts
- [[netfilter_conntrack_queue]] — the synchronous alternative: hand a packet to userspace and wait for a verdict

## Sources

- BPF ring buffer design and API: https://docs.kernel.org/bpf/ringbuf.html
- BPF maps and the `bpf()` syscall: https://docs.kernel.org/bpf/maps.html
- Hash map semantics and concurrency: https://docs.kernel.org/bpf/map_hash.html
- eBPF syscall reference: https://docs.kernel.org/userspace-api/ebpf/syscall.html
- `union bpf_attr`, map/program/link types (v6.12): https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/include/uapi/linux/bpf.h?h=v6.12
- XDP flags and `IFLA_XDP`: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/include/uapi/linux/if_link.h?h=v6.12
- XDP link implementation: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/core/dev.c?h=v6.12
- libbpf API: https://libbpf.readthedocs.io/en/latest/api.html
- Verifier: https://docs.kernel.org/bpf/verifier.html
