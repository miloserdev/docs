---
aliases:
- netfilter conntrack queue
- libnetfilter_conntrack vs libnetfilter_queue
- NFQUEUE verdicts
- ctnetlink
tags:
  - linux
  - netfilter
  - netlink
  - conntrack
  - nfqueue
  - c
  - library
  - network
  - cheatsheet
---

# Netfilter from userspace: conntrack and NFQUEUE
> two subsystems on one bus — one hands you connection state, the other hands you packets

## 1. Two different questions

Userspace can ask netfilter two unrelated things:

```
                   ┌────────────── nfnetlink ──────────────┐
libnetfilter_conntrack ──▶ ctnetlink ──▶ nf_conntrack        │  "what connections exist?"
libnetfilter_queue     ──▶ nfqueue  ──▶ netfilter hooks      │  "give me this packet, I'll judge it"
                   └───────────────────────────────────────┘
```

- **conntrack** is a *reader and editor of state*: the kernel's connection table (5-tuple, TCP state, counters, timeout, mark). Requests are short; the answer is data.
- **NFQUEUE** is a *packet hand-off*: a netfilter rule sends a packet to a userspace queue, the application inspects it and returns a verdict. The packet is blocked until the verdict arrives.

Both ride on **nfnetlink**, both need `CAP_NET_ADMIN`, and both are libraries over the same socket family. Everything else differs.

## 2. nfnetlink: the bus under both

nfnetlink is a netlink family (`NETLINK_NETFILTER`) that multiplexes subsystems in the message type field:

```
nlmsghdr.nlmsg_type = (NFNL_SUBSYS_ID << 8) | NFNL_MSG_TYPE
```

| Subsystem | ID | Message types |
|---|---|---|
| `NFNL_SUBSYS_CTNETLINK` | 1 | `IPCTNL_MSG_CT_NEW/GET/DELETE/GET_CTRZERO/…` |
| `NFNL_SUBSYS_CTNETLINK_EXP` | 2 | expectations |
| `NFNL_SUBSYS_QUEUE` | 3 | `NFQNL_MSG_PACKET/VERDICT/CONFIG/VERDICT_BATCH` |

Every payload starts with `struct nfgenmsg`:

```c
struct nfgenmsg {
	__u8  nfgen_family;   /* AF_INET, AF_INET6, AF_UNSPEC */
	__u8  version;        /* NFNETLINK_V0 */
	__be16 res_id;        /* subsystem-specific: queue number, etc. */
};
```

Multicast groups carry the events: `NFNLGRP_CONNTRACK_NEW`, `_UPDATE`, `_DESTROY` (1, 2, 3). The older bitmask names `NF_NETLINK_CONNTRACK_NEW/UPDATE/DESTROY` (0x1/0x2/0x4) are what you pass as the *subscription mask* when opening a conntrack handle.

## 3. conntrack: what the kernel keeps

`nf_conntrack` tracks every flow netfilter saw: original and reply tuples, layer-3/4 protocol, TCP state, timeout, mark, use count, and per-direction packet/byte counters. The attributes you actually use:

| Attribute | Contents |
|---|---|
| `CTA_TUPLE_ORIG` / `CTA_TUPLE_REPLY` | nested: `CTA_TUPLE_IP` (`CTA_IP_V4_SRC/DST`), `CTA_TUPLE_PROTO` (`CTA_PROTO_NUM/SRC_PORT/DST_PORT`) |
| `CTA_STATUS` | `IPS_SEEN_REPLY`, `IPS_ASSURED`, `IPS_CONFIRMED`, … |
| `CTA_PROTOINFO_TCP_STATE` | `TCP_CONNTRACK_ESTABLISHED`, `_FIN_WAIT`, `_TIME_WAIT`, … |
| `CTA_TIMEOUT` / `CTA_MARK` / `CTA_USE` | lifetime, fwmark, refcount |
| `CTA_COUNTERS_ORIG` / `CTA_COUNTERS_REPLY` | packets, bytes |

A quick look without any library — root only:

```bash
sudo cat /proc/net/nf_conntrack | head
```

The supported way is the netlink interface, through `libnetfilter_conntrack`.

## 4. libnetfilter_conntrack

The handle API is small: open a handle, register a callback, run a query, optionally block for events.

```c
/* ctdump.c - dump the conntrack table, optionally follow its events */
#include <arpa/inet.h>
#include <stdio.h>
#include <string.h>
#include <unistd.h>

#include <linux/netfilter/nfnetlink.h>          /* NFNL_SUBSYS_CTNETLINK */
#include <libnetfilter_conntrack/libnetfilter_conntrack.h>

static const char *type_name(enum nf_conntrack_msg_type type)
{
	switch (type) {
	case NFCT_T_NEW:     return "NEW";
	case NFCT_T_UPDATE:  return "UPDATE";
	case NFCT_T_DESTROY: return "DESTROY";
	default:             return "?";
	}
}

static int cb(enum nf_conntrack_msg_type type, struct nf_conntrack *ct,
	      void *data)
{
	char buf[1024];

	(void)data;
	nfct_snprintf(buf, sizeof(buf), ct, type, NFCT_O_DEFAULT,
		      NFCT_OF_TIMESTAMP);
	printf("%-8s %s\n", type_name(type), buf);
	return NFCT_CB_CONTINUE;
}

int main(int argc, char **argv)
{
	uint8_t family = AF_INET;
	unsigned groups = 0;
	struct nfct_handle *h;
	int follow = argc > 1 && strcmp(argv[1], "-f") == 0;

	if (follow)
		groups = NF_NETLINK_CONNTRACK_NEW |
			 NF_NETLINK_CONNTRACK_UPDATE |
			 NF_NETLINK_CONNTRACK_DESTROY;

	h = nfct_open(NFNL_SUBSYS_CTNETLINK, groups);
	if (!h) {
		perror("nfct_open");
		return 1;
	}

	if (nfct_callback_register(h, NFCT_T_ALL, cb, NULL) < 0) {
		perror("nfct_callback_register");
		nfct_close(h);
		return 1;
	}

	/* one request; the kernel streams the whole table as a dump */
	if (nfct_query(h, NFCT_Q_DUMP, &family) < 0) {
		perror("NFCT_Q_DUMP");
		nfct_close(h);
		return 1;
	}

	if (follow)
		nfct_catch(h);          /* block: events land in the same cb */

	nfct_close(h);
	return 0;
}
```

Build and run:

```bash
gcc -O2 -Wall -o ctdump ctdump.c $(pkg-config --cflags --libs libnetfilter_conntrack)
sudo ./ctdump          # one dump of IPv4 connections
sudo ./ctdump -f       # dump, then stream NEW/UPDATE/DESTROY events
```

Mechanics:

- `nfct_open(NFNL_SUBSYS_CTNETLINK, groups)` opens the ctnetlink subsystem; `groups` is the multicast mask for events. Without root it fails at the first query with `EPERM`.
- `nfct_query()` is the whole API surface: `NFCT_Q_DUMP` (whole table), `NFCT_Q_GET`, `NFCT_Q_CREATE`, `NFCT_Q_UPDATE`, `NFCT_Q_DESTROY`, `NFCT_Q_FLUSH`, and the `_FILTER`/`_RESET` variants. The result is delivered through the registered callback, one call per entry.
- `nfct_catch()` blocks and dispatches events to the same callback. `NFCT_CB_CONTINUE` keeps iterating; `NFCT_CB_STOP` aborts the dump.
- `nfct_snprintf()` renders an entry the same way `conntrack -L` does; `NFCT_OF_TIMESTAMP` adds timestamps.
- There is no `nfct_dump_conntrack_table()` in 1.1.x — if you remember such a function, it was a helper in conntrack-tools, not in the library. The dump path is `nfct_query(NFCT_Q_DUMP, &family)`.

libnetfilter_conntrack 1.1.x also ships `nfct_build_conntrack()` / `nfct_nlmsg_parse()`, which let you build and parse the netlink messages yourself with libmnl (the examples in the source tree do exactly that). Use the handle API unless you are already holding a libmnl socket.

## 5. NFQUEUE: a packet in your process

A netfilter rule decides *which* packets go to *which* queue:

```bash
# nftables
nft add rule ip filter input tcp dport 80 queue num 0

# iptables
iptables -I INPUT -p tcp --dport 80 -j NFQUEUE --queue-num 0
```

From that moment, a matching packet stops in the hook and is copied to the socket bound to queue 0. The application has to answer with a verdict, and until it does, the packet is neither forwarded nor dropped.

The library API mirrors that flow:

```c
/* nfqaccept.c - receive packets from NFQUEUE and return verdicts */
#include <arpa/inet.h>
#include <linux/ip.h>
#include <linux/tcp.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>

#include <linux/netfilter.h>            /* NF_ACCEPT, NF_DROP */

#include <libnetfilter_queue/libnetfilter_queue.h>

#define QUEUE_NUM	0
#define PAYLOAD_CAP	0xffff          /* copy the whole packet */

static int cb(struct nfq_q_handle *qh, struct nfgenmsg *nfmsg,
	      struct nfq_data *nfa, void *data)
{
	struct nfqnl_msg_packet_hdr *ph;
	unsigned char *pkt = NULL;
	uint32_t id;
	int len;

	(void)nfmsg;
	(void)data;

	ph = nfq_get_msg_packet_hdr(nfa);
	id = ph ? ntohl(ph->packet_id) : 0;
	len = nfq_get_payload(nfa, &pkt);

	if (len >= (int)(sizeof(struct iphdr) + sizeof(struct tcphdr))) {
		struct iphdr *ip = (struct iphdr *)pkt;

		if (ip->protocol == IPPROTO_TCP) {
			struct tcphdr *tcp = (struct tcphdr *)(pkt + ip->ihl * 4);
			char src[INET_ADDRSTRLEN], dst[INET_ADDRSTRLEN];

			inet_ntop(AF_INET, &ip->saddr, src, sizeof(src));
			inet_ntop(AF_INET, &ip->daddr, dst, sizeof(dst));
			printf("id=%u %s:%u -> %s:%u len=%d\n", id,
			       src, ntohs(tcp->source),
			       dst, ntohs(tcp->dest), len);
		}
	}

	/* the verdict decides what the kernel does with the packet */
	return nfq_set_verdict(qh, id, NF_ACCEPT, 0, NULL);
}

int main(void)
{
	struct nfq_handle *h;
	struct nfq_q_handle *qh;
	char buf[65536] __attribute__((aligned(8)));
	int fd, rv;

	h = nfq_open();
	if (!h) {
		perror("nfq_open");
		return 1;
	}

	/* nfq_bind_pf() is a no-op on kernels >= 3.8, kept for old tools */
	qh = nfq_create_queue(h, QUEUE_NUM, &cb, NULL);
	if (!qh) {
		perror("nfq_create_queue");
		nfq_close(h);
		return 1;
	}

	if (nfq_set_mode(qh, NFQNL_COPY_PACKET, PAYLOAD_CAP) < 0) {
		perror("nfq_set_mode");
		nfq_destroy_queue(qh);
		nfq_close(h);
		return 1;
	}
	nfq_set_queue_maxlen(qh, 4096);

	fd = nfq_fd(h);
	while ((rv = (int)recv(fd, buf, sizeof(buf), 0)) >= 0)
		nfq_handle_packet(h, buf, rv);

	perror("recv");
	nfq_destroy_queue(qh);
	nfq_close(h);
	return 0;
}
```

```bash
gcc -O2 -Wall -o nfqaccept nfqaccept.c $(pkg-config --cflags --libs libnetfilter_queue)
sudo ./nfqaccept                    # terminal 1
curl -s http://127.0.0.1/ >/dev/null # terminal 2: triggers the rule
# id=1 127.0.0.1:54321 -> 127.0.0.1:80 len=60
```

The flow inside `nfq_handle_packet()`:

1. the message is `NFQNL_MSG_PACKET` with a `struct nfqnl_msg_packet_hdr { __be32 packet_id; __be16 hw_protocol; __u8 hook; }`;
2. `nfq_get_payload()` returns the L3 payload — at `NF_INET_LOCAL_IN`/`PRE_ROUTING` that is the IP header (the link header never arrives); `nfq_get_nfmark()`, `nfq_get_indev()`, `nfq_get_uid()/gid()` (needs a config flag) expose the metadata;
3. the callback returns the result of `nfq_set_verdict()`, which sends `NFQNL_MSG_VERDICT` back with `struct nfqnl_msg_verdict_hdr { __be32 verdict; __be32 id; }`.

Verdicts:

| Verdict | Value | Effect |
|---|---|---|
| `NF_DROP` | 0 | free the packet |
| `NF_ACCEPT` | 1 | continue traversal from the same hook |
| `NF_STOLEN` | 2 | the hook takes ownership; no further traversal |
| `NF_QUEUE` | 3 | queue again (another queue number) |
| `NF_REPEAT` | 4 | re-enter the *same* hook — an unconditional repeat loops |
| `NF_STOP` | 5 | deprecated, accepted for compatibility |

`nfq_set_verdict(qh, id, verdict, data_len, buf)` with non-zero `data_len` replaces the packet payload — that is how userspace mangles packets, and recomputing checksums is your job. `nfq_set_verdict2()` additionally sets the packet mark. Payload copy mode is chosen once per queue:

| Mode | Bytes copied |
|---|---|
| `NFQNL_COPY_NONE` | nothing, verdict only (drop or accept, no inspection) |
| `NFQNL_COPY_META` | metadata only |
| `NFQNL_COPY_PACKET` | up to the configured length (`0xffff` = whole packet) |

## 6. What happens when nobody listens

Two failure modes matter operationally, and the kernel decides them per queue:

- **Queue full** (`queue_maxlen`, default 1024): new packets are **dropped** and `queue_dropped` is incremented unless `NFQA_CFG_F_FAIL_OPEN` is set, in which case they are accepted.
- **No listener / socket gone**: `nfnetlink_unicast` fails, packets are **dropped** (`queue_user_dropped`) unless the fail-open flag is set.

So an NFQUEUE rule plus a crashed daemon is an outage, not a degradation. Set fail-open on queues where availability beats inspection:

```c
nfq_set_queue_flags(qh,
		    NFQA_CFG_F_FAIL_OPEN | NFQA_CFG_F_CONNTRACK,
		    NFQA_CFG_F_FAIL_OPEN | NFQA_CFG_F_CONNTRACK);
```

`NFQA_CFG_F_CONNTRACK` attaches the conntrack entry (`nfq_get_ct_info()`) to every queued packet; `NFQA_CFG_F_GSO` hands over unsegmented GSO packets instead of pre-segmented ones; `NFQA_CFG_F_UID_GID` enables `nfq_get_uid()/nfq_get_gid()`.

## 7. conntrack vs NFQUEUE

|  | libnetfilter_conntrack | libnetfilter_queue |
|---|---|---|
| Purpose | read and edit connection state | inspect and judge packets |
| Kernel subsystem | `nf_conntrack` (ctnetlink) | `nfnetlink_queue` + netfilter hooks |
| Transport | netlink | netlink |
| Data | connection metadata (tuples, state, counters) | packet payload + metadata |
| Direction | request/reply, events | kernel → userspace → kernel |
| Application answer | data, or a create/update/delete request | verdict (`NF_ACCEPT`/`NF_DROP`/…) |
| Blocks the datapath | no | yes, until the verdict |
| Typical use | firewalls, NAT state views, monitoring | IPS/IDS, L7 filtering, packet mangling |

The two compose: an NFQUEUE application can ask conntrack for the flow a packet belongs to (`NFQA_CFG_F_CONNTRACK`, then `nfq_get_ct_info()`) and make a verdict based on connection state, not just the packet.

## 8. Performance and safety

- **Every NFQUEUE packet is a copy plus a context switch.** Budget microseconds, not nanoseconds: the packet crosses netlink twice (to userspace, verdict back). For 10 Gbit/s line-rate filtering this is the wrong tool — XDP or TC BPF is ([[ebpf_datapath]]).
- **The datapath waits.** A slow verdict stalls the hook; the queue fills; then packets are dropped. Keep the callback O(1), never block in it, and consider verdict batching (`nfq_set_verdict_batch()`) for scanning.
- **`NFQNL_COPY_META`** costs the payload copy but nothing else — enough for allow/deny by tuple.
- **Conntrack dump is a stream, not an array.** For a large table the callback runs thousands of times; don't allocate per call, and stop early with `NFCT_CB_STOP` when you have what you need.
- **Delete while iterating** conntrack has the same hazard as any keyed iteration; the dump gives a consistent snapshot, but a create/delete loop from the same process needs sequencing.

## Pitfalls

- **Expecting conntrack events without subscribing** — events are multicast; pass the group mask to `nfct_open()` or the socket receives nothing.
- **Using `nfct_query(NFCT_Q_GET)` with a half-filled tuple** — the kernel matches on what you set; an empty tuple returns `ENOENT`.
- **Forgetting that NFQUEUE needs root** — `nfq_create_queue()` fails with `EPERM` without `CAP_NET_ADMIN`.
- **Running the queue without fail-open** — a crashed daemon silently blackholes the matched traffic.
- **Returning anything but `nfq_set_verdict()`'s result from the callback** — a negative return is an error path; the packet stays queued until the queue is destroyed.
- **Assuming `NF_REPEAT` re-runs the whole stack** — it re-enters the same hook; with the same rule matching again, the packet loops.
- **Parsing the payload as Ethernet** — the queue delivers the L3 payload; the L2 header is not there.
- **Mangling data without fixing checksums** — `nfq_set_verdict(..., data_len, buf)` replaces bytes, the kernel does not recompute TCP/UDP checksums for you.

## Related

- [[netlink]] — generic netlink families, attributes and libmnl, the same bus at a lower level
- [[ebpf_datapath]] — XDP/TC: in-kernel filtering without the copy and the context switch
- [[abi]] — why the netlink TLV format survives changes that would break a fixed struct
- [[kernel_modules]] — where the netfilter hooks live if you need them in-kernel

## Sources

- Netfilter conntrack (ctnetlink): https://docs.kernel.org/networking/conntrack.html
- netfilter UAPI headers: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/include/uapi/linux/netfilter/nfnetlink_queue.h?h=v6.12
- nfnetlink subsystem framing: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/include/uapi/linux/netfilter/nfnetlink.h?h=v6.12
- Verdict values: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/include/uapi/linux/netfilter.h?h=v6.12
- libnetfilter_conntrack API: https://netfilter.org/projects/libnetfilter_conntrack/
- libnetfilter_queue API: https://netfilter.org/projects/libnetfilter_queue/
- NFQUEUE queue-full and fail-open behaviour: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nfnetlink_queue.c?h=v6.12
- nftables `queue` statement: https://docs.netfilter.org/manual.html
