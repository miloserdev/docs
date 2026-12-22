---
aliases:
- ss cheatsheet
- ss command
- socket statistics
- netstat replacement
tags:
  - linux
  - cli
  - ss
  - sockets
  - networking
  - cheatsheet
---

# ss: inspect sockets, listeners and TCP state

> `ss` dumps kernel socket tables with richer TCP state than `netstat`: who listens, who is connected, which process owns the socket and how the queues are filling

## 1. What `ss` shows

```text
ss [options] [FILTER]
```

With no options, `ss` prints open non-listening sockets (for TCP, established connections). Listeners are omitted unless you add `-l`; `-a` includes both listening and non-listening sockets. Socket families are selected with `-t` (TCP), `-u` (UDP), `-x` (UNIX), `-w` (raw), `-S` (SCTP), plus `-4`/`-6` for address family.

The common production shorthand is `ss -tulpn`:

| Flag | Meaning |
|---|---|
| `-t` | TCP |
| `-u` | UDP |
| `-l` | Listening sockets only |
| `-p` | Show process (PID and fd) owning each socket |
| `-n` | Do not resolve service names; keep numeric ports |

Show process information requires permission to inspect another user's processes; as a normal user you may see listeners without `users:((...))` for other users. `sudo ss -ltnp` shows all owners. On systems with SELinux, `-Z` adds security contexts; `-e` adds uid/inode/socket cookie.

## 2. Options reference

| Option | Effect |
|---|---|
| `-a`, `--all` | Show listening and non-listening sockets |
| `-l`, `--listening` | Show only listening sockets |
| `-t`, `-u`, `-x`, `-w` | TCP, UDP, UNIX, raw sockets |
| `-4`, `-6` | IPv4 or IPv6 only |
| `-n`, `--numeric` | Numeric ports/service names not resolved |
| `-r`, `--resolve` | Resolve numeric addresses/ports |
| `-p`, `--processes` | Show process using the socket |
| `-T`, `--threads` | Show threads; implies `-p` |
| `-i`, `--info` | Internal TCP information (rtt, cwnd, retransmits, bytes) |
| `-e`, `--extended` | uid, inode, socket cookie |
| `-m`, `--memory` | Socket memory usage |
| `-o`, `--options` | Timers (keepalive, retransmit, timewait) |
| `-s`, `--summary` | Summary statistics |
| `-H`, `--no-header` | Suppress the header line |
| `-O`, `--oneline` | One line per socket |
| `-K`, `--kill` | Attempt to forcibly close matching sockets (root, IPv4/IPv6) |
| `-N NSNAME`, `--net=NSNAME` | Switch to a network namespace |
| `-A QUERY`, `--query=QUERY` | Select socket tables (for example `all,!tcp`) |
| `-Z`, `--context` | Show SELinux context (with `-p`) |

`-K` is a sharp tool: it asks the kernel to close matching sockets and prints sockets it managed to close; it does not support every family and may close connections without application cooperation. Use a narrow filter and confirm twice before killing sockets on a busy host.

## 3. Reading the columns

Typical output:

```text
State   Recv-Q Send-Q Local Address:Port  Peer Address:Port Process
LISTEN  0      4096   0.0.0.0:8080        0.0.0.0:*         users:(("app",pid=1234,fd=7))
ESTAB   0      0      192.0.2.10:22       192.0.2.5:51234   users:(("sshd",pid=900,fd=4))
```

| Column | Meaning |
|---|---|
| `State` | Socket state (`LISTEN`, `ESTAB`, `TIME-WAIT`, `CLOSE-WAIT`, ...) |
| `Recv-Q` | Bytes queued for the application to read; for a listener, current accept backlog |
| `Send-Q` | Bytes queued to send; for a listener, configured backlog limit |
| `Local Address:Port` | Local bind address and port; `*` or `0.0.0.0` means wildcard |
| `Peer Address:Port` | Remote endpoint for connected sockets |
| `Process` | Process name, PID and file descriptor when `-p` is used and permitted |

A growing `Recv-Q` on an established socket means the application is not reading fast enough; a growing `Send-Q` means the peer is not acknowledging or the network is slow. For a listener, a `Recv-Q` that stays near `Send-Q` suggests the application is not calling `accept()` fast enough and new connections will be dropped. `-o` adds timers; `-i` adds TCP internals.

## 4. Filters

The filter grammar is `[ state STATE-FILTER ] [ EXPRESSION ]`. State filters use TCP state names and combinators: `all`, `connected` (connected, not listening/closed), `synchronized` (connected except syn-sent), `bucket` (time-wait and syn-recv), `big` (opposite), plus standard names such as `established`, `listening`, `time-wait`, `close-wait`, `fin-wait-1`, `fin-wait-2`, `last-ack`, `closing`, `syn-sent`, `syn-recv`, `closed`, `bound-inactive`.

Expression predicates include:

| Predicate | Example |
|---|---|
| `src`, `dst` | `src 192.0.2.0/24`, `dst 203.0.113.10` |
| `sport`, `dport` | `sport = :443`, `dport >= :1024` |
| `dev` | `dev eth0` |
| `fwmark` | `fwmark = 0x1/0x3` |
| `cgroup` | `cgroup /system.slice/app.service` |
| `autobound` | `autobound` |
| boolean operators | `and`, `or`, `not`, parentheses |

Operators include `=`, `==`, `eq`, `!=`, `ne`, `>`, `<`, `>=`, `<=`; no operator means `=`. Parentheses and spaces must be passed as one shell argument (quote them) so the shell does not parse them.

```bash
# listeners with owners
sudo ss -ltnp

# established TCP connections and their processes
sudo ss -tnp

# connections to or from SSH
ss -tnp state established '( sport = :ssh or dport = :ssh )'

# connections from an interface or subnet
ss -tn dev eth0
ss -tn src 192.0.2.0/24

# sockets in TIME-WAIT or CLOSE-WAIT
ss -tn state time-wait
ss -tn state close-wait

# listening Unix sockets with processes
ss -xlpn

# summary
ss -s
```

## 5. TCP diagnostics

`ss -ti` is the fast path for transport-level troubleshooting:

```bash
ss -tin state established '( dport = :443 or sport = :443 )'
ss -tino state established 'dport = :443'
```

Fields shown under `-i` include:

| Field | Meaning |
|---|---|
| `rtt:<rtt>/<rttvar>` | Smoothed round-trip time and variation in milliseconds |
| `rto:<ms>` | Retransmission timeout |
| `cwnd:<pkts>` | Congestion window |
| `ssthresh:<pkts>` | Slow-start threshold |
| `mss:<bytes>` | Maximum segment size |
| `pmtu:<bytes>` | Path MTU |
| `bytes_acked`, `bytes_received` | Bytes acknowledged/received |
| `segs_out`, `segs_in` | Segments sent/received |
| `wscale:<send>:<recv>` | Window scaling factors |
| `sack`, `ecn`, `ecnseen` | Negotiated/observed options |
| `cong_alg` | Congestion control algorithm |
| `send <bps>`, `pacing_rate` | Current send rate / pacing |
| `lastsnd`, `lastrcv`, `lastack` | Milliseconds since last send/receive/ack |

High `rtt` with low `cwnd` and retransmit timers suggests loss or congestion; growing queue columns with zero-window conditions suggest a slow application or receiver. Compare `send`/`recv` rates and `bytes_acked` between snapshots rather than relying on one sample.

`-o` shows timers, for example `timer:(keepalive,1min20sec,0)` or `timer:(timewait,20sec,0)`; `-m` shows socket memory broken into receive/send buffers and queues; `-e` adds uid and inode so you can match a socket to `/proc/<pid>/fd`.

## 6. TCP state reference

```mermaid
stateDiagram-v2
  [*] --> LISTEN: bind + listen
  LISTEN --> SYN_RECV: SYN received
  SYN_RECV --> ESTABLISHED: ACK completes handshake
  ESTABLISHED --> CLOSE_WAIT: peer closes
  CLOSE_WAIT --> LAST_ACK: local close
  ESTABLISHED --> FIN_WAIT_1: local close
  FIN_WAIT_1 --> FIN_WAIT_2: ACK
  FIN_WAIT_2 --> TIME_WAIT: peer FIN
  LAST_ACK --> CLOSED: ACK
  TIME_WAIT --> CLOSED: 2MSL timeout
  CLOSED --> [*]
```

State filters map to this lifecycle:

- `LISTEN`: a service is waiting for connections; check `Local Address:Port` for wildcard vs loopback binding.
- `SYN-RECV` / `SYN-SENT`: handshake in progress; many stuck states can indicate SYN floods, dropped packets or reachability issues.
- `ESTABLISHED`: connected; inspect queues and `-i` for performance.
- `CLOSE-WAIT`: the peer closed, local application has not closed its side; a large count points to an application bug (missing `close()`), not a network issue.
- `FIN-WAIT-1`/`FIN-WAIT-2`: local side closed and waits for peer FIN; `TIME-WAIT`: normal active-close lingering for 2MSL; large numbers of `TIME-WAIT` can accumulate under high connection churn.
- `LAST-ACK`: waiting for the final ACK after local close.

## 7. Common workflows

```bash
# which process listens on port 8080?
sudo ss -ltnp 'sport = :8080'

# all listening TCP/UDP ports, numeric, with process
sudo ss -tulpn

# who is connected to port 443?
sudo ss -tnp 'dport = :443 or sport = :443'

# inspect a namespace's sockets
sudo ip netns exec lab ss -ltnp
sudo ss -N lab -ltnp

# check for lots of CLOSE-WAIT sockets on one service
sudo ss -tnp state close-wait '( sport = :8080 or dport = :8080 )' | head

# show timers and TCP details for one peer
sudo ss -tino state established 'dst 203.0.113.10'

# script-friendly output without headers
ss -H -ltn

# JSON? ss has no JSON mode; use -H/-O and parse columns carefully
ss -H -tn state established
```

`ss` has no JSON output; for scripts, prefer `-H` (no header), numeric `-n`, `-O` or stable filters, or use `/proc/net/*` and netlink directly. `ip -j` is JSON-capable, `ss` is not.

## 8. Pitfalls

- **Forgetting `-l`:** without `-l`, listeners are omitted; `ss -tln` is the usual check for what is listening.
- **`-p` needs privilege:** as a normal user, sockets owned by other users may show no process; use `sudo` when diagnosing system services.
- **Wildcard binds:** `0.0.0.0:8080` or `[::]:8080` accepts external connections; `127.0.0.1:8080` is loopback-only. Check the actual bind address, not only the port.
- **Queue confusion:** `Recv-Q` on a listener is not "received data"; it is the accept backlog. High `CLOSE-WAIT` counts are an application fd/lifecycle bug, not packet loss.
- **TIME-WAIT is normal:** accumulation is expected under connection churn; killing sockets with `-K` is disruptive and should be a last resort.
- **Filters are not shell syntax:** parentheses, `;`, `>` and `|` inside ss expressions must be quoted.
- **`-K` scope:** it only handles supported families (IPv4/IPv6 TCP/UDP) and may silently skip others; it can drop live production connections.
- **Namespace visibility:** sockets inside a netns are only visible with `-N`/`ip netns exec`; the host view does not show containerized listeners.
- **Resolution noise:** default numeric/hostname resolution differs by options; use `-n` for stable output and `-r` only when names help.
- **No JSON mode:** do not parse the human table with brittle field offsets; filter with ss expressions and use `-H`.

## Sources

- `man 8 ss` — iproute2 7.3.0: options, `STATE-FILTER`, `EXPRESSION`, `USAGE EXAMPLES`.
- `ss --version` — `ss utility, iproute2-7.3.0`.
- `man 8 ip` — companion tool for links, addresses, routes and namespaces.
- `man 7 tcp` — TCP state machine and socket options behind `-i`/`-o`.

## Related

- [[ip]] — links, addresses, routes and namespaces behind the sockets
- [[ssh]] — forwarded and remote sockets to inspect with `ss`
- [[curl]] — generate traffic and test listeners from the application side
- [[netlink]] — kernel netlink interface used by socket diagnostics
- [[ebpf_datapath]] — XDP/BPF filtering that can drop packets before sockets
- [[netfilter_conntrack_queue]] — firewall/NAT state for connections shown by `ss`
- [[systemctl]] — service unit associated with a listening process
