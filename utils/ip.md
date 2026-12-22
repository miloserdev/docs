---
aliases:
- ip cheatsheet
- ip command
- iproute2
- ip addr ip route
tags:
  - linux
  - cli
  - ip
  - networking
  - routing
  - cheatsheet
---

# ip: links, addresses, routes, rules and namespaces

> `ip` is the iproute2 interface to the kernel networking stack: one command with objects for links, addresses, routes, neighbor tables, policy rules and network namespaces

## 1. Command shape

```text
ip [OPTIONS] OBJECT { COMMAND | help }
```

Examples of objects: `link`, `address` (`addr`), `route`, `rule`, `neighbor` (`neigh`), `netns`, `tunnel`, `monitor`, `maddress`, `nexthop`, `vrf`. Most objects support `show`, `add`, `del`, `replace`, `change` and `flush`, though not every object supports every command. Objects can often be abbreviated, but full names are clearer in scripts.

Useful global options:

| Option | Effect |
|---|---|
| `-br`, `-brief` | Compact one-line output per object |
| `-j`, `-json` | JSON output for scripts (`-p` pretty-prints) |
| `-s`, `-stats` | Include statistics; repeat for more detail |
| `-d`, `-details` | More detailed output |
| `-4`, `-6` | Restrict to IPv4 or IPv6 |
| `-o`, `-oneline` | One record per line |
| `-n NETNS` | Run in a named network namespace |
| `-N`, `-Numeric` | Do not resolve protocol/scope names |
| `-r`, `-resolve` | Resolve hostnames (can be slow) |
| `-t`, `-timestamp` | Timestamps for `monitor` |

`ip` changes are runtime state in the kernel. They disappear on reboot unless a network manager, `systemd-networkd`, `ifupdown` or another persistent configuration system re-applies them. Root/CAP_NET_ADMIN is required for changes.

## 2. Links

A link is a network interface: physical NIC, VLAN, bridge, bond, veth, dummy, tunnel, loopback.

```bash
ip link show                     # all links
ip -br link                      # compact view
ip -s link show dev eth0         # counters and errors
ip -d link show dev eth0         # driver/type details
ip link set dev eth0 up          # bring interface up
ip link set dev eth0 down        # bring interface down
ip link set dev eth0 mtu 9000    # change MTU
ip link set dev eth0 alias uplink
```

Creating virtual links (examples; driver/module support required):

```bash
# veth pair for namespaces or bridges
sudo ip link add veth0 type veth peer name veth1

# dummy interface
sudo ip link add dummy0 type dummy

# bridge and enslave a member
sudo ip link add br0 type bridge
sudo ip link set veth0 master br0

# VLAN on top of eth0
sudo ip link add link eth0 name eth0.100 type vlan id 100
```

`ip link` reports state such as `UP`, `DOWN`, `UNKNOWN`, plus operational state from the driver. `up` sets the administrative flag; the link may still have no carrier (cable unplugged). Counters with `-s` show RX/TX packets, bytes, dropped/overrun/errors; rising errors point to the link, driver or MTU rather than routing.

## 3. Addresses

```bash
ip addr show                      # all addresses
ip -br addr                       # compact
ip addr show dev eth0             # one interface
ip -4 addr show                   # IPv4 only
ip -6 addr show                   # IPv6 only

sudo ip addr add 192.0.2.10/24 dev eth0
sudo ip addr add 2001:db8::10/64 dev eth0
sudo ip addr del 192.0.2.10/24 dev eth0

# add without creating a connected prefix route
sudo ip addr add 192.0.2.10/24 dev eth0 noprefixroute

# flush all addresses on one interface (dangerous on a remote host)
sudo ip addr flush dev eth1
```

| Part | Meaning |
|---|---|
| `192.0.2.10/24` | Address plus prefix length; the prefix defines the on-link subnet |
| `dev eth0` | Interface that owns the address |
| `scope global/link/host` | Scope of the address (link scope for link-local) |
| `label eth0:1` | Legacy alias-style label; multiple addresses do not require labels |
| `valid_lft`, `preferred_lft` | IPv6 lifetimes (`forever` or seconds) |
| `noprefixroute` | Do not add the implied connected route |

Adding an address ordinarily installs a connected route for its prefix. Use `noprefixroute` when routing is managed separately (common with NetworkManager and policy routing). IPv6 addresses become `tentative` during duplicate address detection (DAD) and then `preferred`; a `/64` on-link prefix is the normal setup.

## 4. Routes

The routing table maps destination prefixes to nexthops or interfaces. The main table is what `ip route` shows by default.

```bash
ip route show                         # main table
ip route show table all               # all tables
ip route show default                 # default routes
ip route show dev eth0                # routes using eth0
ip -6 route show                      # IPv6 routes

# ask the kernel which route it would choose
ip route get 1.1.1.1
ip route get 2001:4860:4860::8888

# add a default route and a static route
sudo ip route add default via 192.0.2.1 dev eth0
sudo ip route add 10.0.0.0/8 via 192.0.2.2 dev eth0 metric 100

# replace an existing route atomically
sudo ip route replace 10.0.0.0/8 via 192.0.2.3 dev eth0

# delete a route
sudo ip route del 10.0.0.0/8

# blackhole traffic for a prefix without a nexthop
sudo ip route add blackhole 198.51.100.0/24
```

Important parts of a route:

| Field | Meaning |
|---|---|
| `default` | Prefix `0.0.0.0/0` or `::/0` |
| `via ADDRESS` | Next-hop gateway |
| `dev IFNAME` | Output interface |
| `metric N` | Preference; lower metric wins among routes of equal prefix |
| `table ID` | Routing table (`main`, `local`, `default` or numeric) |
| `proto static/kernel/...` | Origin of the route |
| `scope link/global` | Scope of the route |
| `onlink` | Gateway is reachable through the interface even if not in an on-link prefix |
| `blackhole`, `unreachable`, `prohibit` | Special route types with no forwarding |

Routes are chosen by longest-prefix match within a table; metrics break ties between routes to the same prefix. `ip route get` performs the full lookup, including policy rules, and shows the selected route, source address and interface — it is the first command to run when traffic takes the wrong path.

## 5. Policy rules and multiple tables

The routing policy database (RPDB) chooses which table to consult. Default rules at startup:

| Priority | Selector | Action |
|---:|---|---|
| 0 | match anything | lookup table `local` (host/broadcast addresses) |
| 32766 | match anything | lookup table `main` |
| 32767 | match anything | lookup table `default` (usually empty) |

Lower priority numbers are evaluated first. `ip rule` manages selectors such as source prefix, destination prefix, incoming interface, firewall mark, UID range, protocol and ports.

```bash
ip rule show

# route traffic from a source subnet through a separate table
sudo ip rule add from 10.0.0.0/8 lookup 100
sudo ip route add default via 192.0.2.1 dev eth0 table 100

# policy by firewall mark (for example, set by nftables)
sudo ip rule add fwmark 0x1 lookup 200
sudo ip route add default via 192.0.2.254 dev eth0 table 200

# remove a rule
sudo ip rule del priority 100

# inspect a custom table
ip route show table 100
```

```mermaid
flowchart TD
  pkt["packet needs forwarding decision"] --> rpd["ip rule scan<br/>lowest priority number first"]
  rpd -->|"priority 0 matches"| local["local table"]
  rpd -->|"priority 32766 matches"| main["main table"]
  rpd -->|"custom selector matches"| t100["table 100 / 200"]
  local --> lpm["longest-prefix match in selected table"]
  main --> lpm
  t100 --> lpm
  lpm -->|"route found"| neigh["neighbor/next-hop lookup"]
  lpm -->|"none"| err["unreachable or drop"]
  neigh --> send["send packet on link"]
```

Custom rules must be persistent if they are needed after reboot; `ip rule add` changes only the running kernel. A `throw` route stops a table lookup and continues to later rules, which is useful for fallback policies; `blackhole` silently drops; `unreachable` and `prohibit` may generate ICMP errors.

## 6. Neighbors (ARP and NDP)

```bash
ip neigh show                         # ARP/NDP cache
ip -s neigh show dev eth0             # neighbor stats
sudo ip neigh flush dev eth0          # clear neighbor entries
sudo ip neigh replace 192.0.2.5 lladdr 00:11:22:33:44:55 dev eth0 nud permanent
```

The neighbor table maps an on-link IPv4 address to a MAC address via ARP, or an IPv6 address via Neighbor Discovery. States include `REACHABLE`, `STALE`, `DELAY`, `PROBE`, `INCOMPLETE` and `FAILED`. A `FAILED` entry or incomplete resolution usually means L2 connectivity, VLAN, or link-local routing is wrong, not that the route itself is missing. `nud permanent` pins a static neighbor entry; use it sparingly and document it.

## 7. Network namespaces

A network namespace has its own links, addresses, routes, rules and neighbor table.

```bash
# create and inspect
sudo ip netns add lab
sudo ip netns list
sudo ip netns exec lab ip addr show
sudo ip netns exec lab ip link set lo up

# shortcut for `ip netns exec NAME ip ...`
sudo ip -n lab link show

# move a veth end into the namespace
sudo ip link add veth0 type veth peer name veth1
sudo ip link set veth1 netns lab
sudo ip -n lab link set lo up
sudo ip -n lab link set veth1 up
sudo ip addr add 192.0.2.1/24 dev veth0
sudo ip link set veth0 up
sudo ip -n lab addr add 192.0.2.2/24 dev veth1

# processes and deletion
sudo ip netns pids lab
sudo ip netns delete lab
```

A new namespace starts with `lo` down; bring it up before testing local services. `ip netns add` creates a persistent reference under `/run/netns` so commands can enter it later; deleting the namespace removes it. Namespaces are the basis of container networking, VRF-like isolation, and safe routing experiments.

## 8. Monitoring and JSON output

```bash
# watch link, address, route and neighbor events
ip monitor link address route neigh

# timestamped monitoring
ip -t monitor route

# machine-readable snapshot
ip -j -p addr show dev eth0
ip -j route show default

# compact address/route summaries
ip -br addr
ip -br route
```

`ip -j` is designed for scripts: parse JSON instead of localized text. `ip monitor` uses netlink event notifications and is useful when debugging route flaps, interface changes or neighbor churn; stop it with Ctrl-C. Older `ifconfig`, `route`, `arp` and `netstat` tools are deprecated in favor of `ip` and `ss`; mixed systems can still have both.

## 9. Pitfalls

- **Runtime-only changes:** `ip addr add` and `ip route add` vanish on reboot; use the host's persistent network configuration for production.
- **Wrong prefix length:** `/24` is not a netmask string; a typo creates a wrong on-link route and breaks routing.
- **`noprefixroute` forgotten:** adding an address automatically adds a connected route, which may conflict with policy routing or a network manager's routes.
- **Flushing on a remote host:** `ip addr flush dev ...` can remove the address carrying your SSH connection. Use `-4`/`-6`, a specific address, or a test harness first.
- **Route metric ties:** multiple default routes can exist; lower metric wins, but equal metrics may load-balance or pick unexpectedly.
- **Policy rule order:** lower priority numbers are evaluated first; adding a rule at the end may never be reached because a broad earlier rule matches.
- **Missing reverse route:** asymmetric routing often works for the request but drops replies; check both directions with `ip route get` from the relevant source.
- **Neighbor state failures:** `FAILED`/`INCOMPLETE` neighbors point to L2/VLAN/ARP/NDP issues, not a missing route.
- **Namespace loopback down:** services bound to `127.0.0.1` in a new netns are unreachable until `lo` is up.
- **Parsing human output:** column widths and localization vary; use `-j` or `-o` for stable output in scripts.
- **Deleting default routes:** a mistaken `ip route del default` can cut off remote management; keep a second session or a console available.

## Sources

- `man 8 ip` — iproute2 7.3.0: global options and object synopsis.
- `man 8 ip-link`, `man 8 ip-address`, `man 8 ip-route`, `man 8 ip-rule`, `man 8 ip-neigh`, `man 8 ip-netns` — object-specific syntax and semantics.
- `ip -V` — `ip utility, iproute2-7.3.0, libbpf 1.8.0`.
- `man 8 ss` — socket inspection companion to `ip`.

## Related

- [[ss]] — sockets and listeners on top of links and addresses
- [[ssh]] — remote access, tunneling and host-key security
- [[curl]] — application-level tests of connectivity and proxies
- [[netlink]] — kernel netlink interface used by `ip` and routing
- [[ebpf_datapath]] — XDP/BPF packet processing below the routing layer
- [[netfilter_conntrack_queue]] — firewall, NAT and connection tracking interactions
- [[systemctl]] — services such as network managers that apply persistent network state
