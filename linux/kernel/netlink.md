---
aliases:
- generic netlink
- genetlink guide
- netlink attributes
tags:
  - linux
  - kernel
  - netlink
  - genetlink
  - uapi
  - c
  - cheatsheet
---

# Netlink: structured kernel/userspace messaging
> generic netlink families, message layout, attributes and the userspace handshake

## 1. What netlink is

Netlink is a socket family (`AF_NETLINK`) for passing datagrams between the kernel and userspace. Each message is a `nlmsghdr` followed by a payload; generic netlink payloads are a `genlmsghdr` plus a sequence of typed attributes. Unlike a proc file, a netlink message has boundaries, a command number, a sequence number, and an error reply.

|Protocol|Used for|
|---|---|
|`NETLINK_ROUTE` (rtnetlink)|links, addresses, routes, qdiscs — what `ip` uses|
|`NETLINK_GENERIC` (genetlink)|new subsystem protocols; families such as `devlink`, `nl80211`, `ethtool`|
|`NETLINK_NETFILTER`, `NETLINK_KOBJECT_UEVENT`, ...|specialized channels|

New code should use **generic netlink**: it multiplexes many families over one protocol, resolves family IDs by name, and gives you attribute policies. Raw netlink is for extending an existing protocol such as rtnetlink.

## 2. Message layout

```
+----------------+----------------+----------------+----------------+
| nlmsghdr       | genlmsghdr     | attr 1         | attr 2         |
| len type flags | cmd version    | nla_len/type   | nla_len/type   |
| seq pid        | reserved       | payload        | payload        |
+----------------+----------------+----------------+----------------+
```

- `struct nlmsghdr`: `nlmsg_len`, `nlmsg_type`, `nlmsg_flags`, `nlmsg_seq`, `nlmsg_pid`.
- `struct genlmsghdr`: `cmd`, `version`, reserved.
- `struct nlattr`: `nla_len`, `nla_type`; the payload starts at `NLA_HDRLEN` and is aligned to 4 bytes (`NLA_ALIGN`). Attributes can be nested (`NLA_F_NESTED`).
- Flags: `NLM_F_REQUEST` on every request, `NLM_F_ACK` to request an acknowledgement, `NLM_F_DUMP` for a dump, `NLM_F_MULTI` on each part of a multipart reply, `NLM_F_CREATE`/`NLM_F_EXCL` for object creation.

Helpers: `nlmsg_new(size, gfp)`, `nlmsg_put()`, `nlmsg_end()`, `nlmsg_free()` for raw messages; `genlmsg_new()`, `genlmsg_put()`, `genlmsg_end()` for generic netlink. `nla_put_u32()`, `nla_put_string()`, `nla_put()` append attributes; `nla_total_size(len)` computes the aligned size.

## 3. A generic netlink family

The UAPI header is shared with userspace and must stay stable:

```c
/* include/uapi/linux/mymod.h */
enum {
	MYA_UNSPEC,
	MYA_VALUE,
	__MYA_MAX,
};
#define MYA_MAX (__MYA_MAX - 1)

enum {
	MY_CMD_UNSPEC,
	MY_CMD_GET,
	__MY_CMD_MAX,
};
#define MY_CMD_MAX (__MY_CMD_MAX - 1)
```

Kernel side: a policy table validates attributes, an ops table maps command numbers to callbacks, and a family ties them together.

```c
#include <net/genetlink.h>

static const struct nla_policy my_policy[MYA_MAX + 1] = {
	[MYA_VALUE] = { .type = NLA_U32 },
};

static int my_doit (struct sk_buff *skb, struct genl_info *info)
{
	struct sk_buff *reply;
	void *hdr;
	u32 value = 42;

	if ( !info->attrs[MYA_VALUE] )
		return -EINVAL;

	reply = genlmsg_new ( nla_total_size ( sizeof ( value ) ), GFP_KERNEL );
	if ( !reply )
		return -ENOMEM;

	hdr = genlmsg_put ( reply, info->snd_portid, info->snd_seq,
			    info->family, 0, MY_CMD_GET );
	if ( !hdr ) {
		nlmsg_free ( reply );
		return -EMSGSIZE;
	}

	if ( nla_put_u32 ( reply, MYA_VALUE, value ) ) {
		nlmsg_free ( reply );
		return -EMSGSIZE;
	}

	genlmsg_end ( reply, hdr );
	return genlmsg_reply ( reply, info );   /* consumes reply */
}

static const struct genl_ops my_ops[] = {
	{
		.cmd    = MY_CMD_GET,
		.doit   = my_doit,
		.policy = my_policy,
	},
};

static struct genl_family my_family = {
	.name    = "mymod",
	.version = 1,
	.maxattr = MYA_MAX,
	.ops     = my_ops,
	.n_ops   = ARRAY_SIZE ( my_ops ),
	.module  = THIS_MODULE,
};
```

Register in `module_init` and unregister in `module_exit`:

```c
ret = genl_register_family ( &my_family );
...
genl_unregister_family ( &my_family );
```

`genl_register_family()` refuses a duplicate name. `.module` pins the module while the family is registered; without it, unload can race with a command in flight.

## 4. Request, reply, error

A `doit` callback returns `0` after sending a reply, or a negative errno. Any failing callback makes the core send an `NLMSG_ERROR` reply, so userspace sees the failure instead of waiting forever; a successful request only gets a confirmation when it set `NLM_F_ACK`.

Typical unicast flow:

1. userspace sends `NLM_F_REQUEST` with a command and attributes;
2. the core resolves the family and command, runs the policy, fills `info->attrs`;
3. `doit` builds a reply with `genlmsg_new()` / `genlmsg_put()` / `nla_put_*()` / `genlmsg_end()`;
4. `genlmsg_reply()` sends it to `info->snd_portid` and frees the skb.

For a privileged operation, set `.flags = GENL_ADMIN_PERM` on the op (the core checks `CAP_NET_ADMIN`) and/or call `netlink_capable(skb, CAP_NET_ADMIN)` explicitly. Do not rely on file permissions — netlink sockets are not files.

## 5. Dumps and multicast

A dump request (`NLM_F_DUMP`) calls `.dumpit` repeatedly. The callback fills one skb, returns its length, and stores progress in `cb->args[]`; returning `0` ends the dump. Each message carries `NLM_F_MULTI`, and the final `NLMSG_DONE` is generated by the core.

```c
static int my_dumpit (struct sk_buff *skb, struct netlink_callback *cb)
{
	void *hdr;

	if ( cb->args[0] >= MAX_ITEMS )     /* your collection's size */
		return 0;                         /* end of dump */

	hdr = genlmsg_put ( skb, NETLINK_CB ( cb->skb ).portid, cb->nlh->nlmsg_seq,
			    &my_family, NLM_F_MULTI, MY_CMD_GET );
	if ( !hdr )
		return -EMSGSIZE;

	if ( nla_put_u32 ( skb, MYA_VALUE, (u32) cb->args[0] ) ) {
		genlmsg_cancel ( skb, hdr );
		return -EMSGSIZE;
	}

	genlmsg_end ( skb, hdr );
	cb->args[0]++;
	return skb->len;
}
```

Notifications use multicast groups:

```c
static const struct genl_multicast_group my_groups[] = {
	{ .name = "events" },
};

static struct genl_family my_family = {
	/* ... */
	.mcgrps   = my_groups,
	.n_mcgrps = ARRAY_SIZE ( my_groups ),
};

genlmsg_multicast ( &my_family, skb, 0, 0, GFP_KERNEL );   /* group index 0 */
```

Userspace joins with `setsockopt(fd, SOL_NETLINK, NETLINK_ADD_MEMBERSHIP, &group_id, sizeof(group_id))`; the group ID is resolved through `CTRL_CMD_GETFAMILY` (libnl's `genl_ctrl_resolve_grp()` does this for you).

## 6. Userspace side

The raw handshake is: `socket(AF_NETLINK, SOCK_RAW, NETLINK_GENERIC)`, `bind()` with `nl_family = AF_NETLINK`, resolve the family ID through the `nlctrl` family, then send commands. Use a library rather than hand-rolling the parser:

- **libmnl** — minimal, callback-based (`mnl_socket_open`, `mnl_cb_run`, `mnl_attr_put_u32`).
- **libnl** — higher level, with `nl_socket_alloc()`, `genl_connect()`, `genl_ctrl_resolve()` and `nl_send_auto()`.

```c
int fd = socket ( AF_NETLINK, SOCK_RAW, NETLINK_GENERIC );
struct sockaddr_nl sa = { .nl_family = AF_NETLINK };

bind ( fd, (struct sockaddr *) &sa, sizeof ( sa ) );
```

Resolve the family name once through `CTRL_CMD_GETFAMILY`; the reply carries `CTRL_ATTR_FAMILY_ID`. Every later message uses that ID as `nlmsg_type`, while the command goes into `genlmsghdr.cmd`. The libraries above do this for you — `genl_ctrl_resolve()` in libnl, and the `nlctrl` examples in libmnl.

## 7. Pitfalls

- **Byte order** — netlink attributes are host-endian. `nla_put_u32()` writes host order; use `nla_put_be32()` only when the protocol explicitly specifies network order.
- **Message too small** — size the skb with `nla_total_size()` and handle `-EMSGSIZE`; `genlmsg_put()` returns `NULL` when there is no tailroom.
- **Missing `genlmsg_end()`** — the message length stays zero and the kernel drops it.
- **Missing `NLM_F_ACK`** — errors are reported anyway, but a successful request gets no confirmation, so userspace cannot tell success from a dropped message. Set the flag when you need the acknowledgement.
- **No policy** — the core may reject TLV attributes for new ops, and unvalidated attributes reach your parser. Set `.policy` and `.maxattr`.
- **Policy/`maxattr` mismatch** — an attribute index above `maxattr` is never parsed; the callback sees `NULL`.
- **Nested attributes parsed as flat** — use `nla_parse_nested()` and the nested policy; otherwise the inner TLVs are garbage.
- **Freeing after `genlmsg_reply()`** — the reply consumes the skb. Free only on the error paths before the reply.
- **Unregistering while a command runs** — `genl_unregister_family()` synchronizes with in-flight ops, but `.module` is what keeps the code mapped; do not drop it.
- **Changing the UAPI enum** — command and attribute numbers are ABI. Add new values at the end; never renumber.
- **Privilege check omitted** — an op that changes global state needs `GENL_ADMIN_PERM` or an explicit capability check.

## Related

- [[kernel_modules]] — module lifecycle and registration
- [[procfs]] — text interfaces for simple state
- [[sysfs]] — device-model attributes
- [[character_devices]] — `ioctl` for per-file control
- [[netlink_app]] — a full family and a libmnl client
- [[xdp_ringbuf_filter]] — a BPF program that consumes netlink-configured state
- [[ebpf_datapath]] — rtnetlink as the XDP attach path (`IFLA_XDP_*`)
- [[netfilter_conntrack_queue]] — nfnetlink: conntrack and NFQUEUE from userspace
