---
aliases:
- generic netlink example
- genetlink module
- netlink C client
tags:
  - linux
  - kernel
  - netlink
  - genetlink
  - libmnl
  - example
---

# Netlink between a module and a C application
> a generic netlink family with `doit` and `dumpit`, a multicast group, and a libmnl client that finds the family at runtime

## 1. What the example builds

A family named `myapp` with three commands:

| Command | Attributes in | Reply |
| --- | --- | --- |
| `MYAPP_CMD_ECHO` | `MYAPP_A_MSG` (string, optional) | the same string |
| `MYAPP_CMD_GET_COUNT` | none (dump) | `MYAPP_A_COUNT` |
| `MYAPP_CMD_SET_VALUE` | `MYAPP_A_VALUE` (u32) | multicast event with the new value |

The userspace client resolves the family id at runtime — generic netlink family ids are **not** stable across boots — subscribes to the `events` group, and uses one socket for requests and events.

```bash
make
sudo insmod myapp_genl.ko
cc -Wall -O2 myapp_user.c -o myapp_user $(pkg-config --cflags --libs libmnl)
sudo ./myapp_user
```

Expected output:

```
echo: hello from userspace
count: 1
event: value=4242
count: 1
```

The raw netlink socket and the attribute format are covered in [[netlink]]; this note is the end-to-end program.

## 2. The shared ABI header

```c
/* myapp_genl.h */
#ifndef _MYAPP_GENL_H
#define _MYAPP_GENL_H

#include <linux/types.h>

#define MYAPP_FAMILY_NAME	"myapp"
#define MYAPP_FAMILY_VERSION	1
#define MYAPP_MCGRP_NAME	"events"

enum myapp_attrs {
	MYAPP_A_UNSPEC,
	MYAPP_A_MSG,
	MYAPP_A_VALUE,
	MYAPP_A_COUNT,
	__MYAPP_A_MAX,
};
#define MYAPP_A_MAX (__MYAPP_A_MAX - 1)

enum myapp_commands {
	MYAPP_CMD_UNSPEC,
	MYAPP_CMD_ECHO,
	MYAPP_CMD_GET_COUNT,
	MYAPP_CMD_SET_VALUE,
	__MYAPP_CMD_MAX,
};
#define MYAPP_CMD_MAX (__MYAPP_CMD_MAX - 1)

#endif /* _MYAPP_GENL_H */
```

Two rules make this header safe:

- Attribute and command enums start with `UNSPEC` = 0. Zero is never a valid id, so a missing attribute is `NULL`, not "the first one".
- The `_MAX` values include the array size; `MYAPP_A_MAX` excludes the terminator and is what `maxattr` expects.

Unlike ioctl, netlink has no fixed struct layout: everything is a TLV (`type`, `length`, payload), so new attributes can be appended without breaking older clients.

## 3. The kernel module

```c
// SPDX-License-Identifier: GPL-2.0
#include <linux/module.h>
#include <linux/string.h>
#include <net/genetlink.h>
#include <net/netlink.h>

#include "myapp_genl.h"

/* defined below; the doit handlers reference the family */
static struct genl_family myapp_family;

static atomic_t echo_count = ATOMIC_INIT ( 0 );
static u32 current_value;

static const struct netlink_range_validation myapp_value_range = {
	.min = 1,
	.max = 1000000,
};

static const struct nla_policy myapp_policy[MYAPP_A_MAX + 1] = {
	[MYAPP_A_MSG]	= { .type = NLA_NUL_STRING, .len = 64 },
	/* NLA_POLICY_RANGE stores bounds in s16; beyond that use FULL_RANGE */
	[MYAPP_A_VALUE]	= NLA_POLICY_FULL_RANGE ( NLA_U32, &myapp_value_range ),
};

static int myapp_echo_doit ( struct sk_buff *skb, struct genl_info *info )
{
	struct sk_buff *reply;
	const char *msg = "hello";
	void *hdr;
	int ret;

	if ( info->attrs[MYAPP_A_MSG] )
		msg = nla_data ( info->attrs[MYAPP_A_MSG] );

	reply = genlmsg_new ( nla_total_size ( strlen ( msg ) + 1 ), GFP_KERNEL );
	if ( !reply )
		return -ENOMEM;

	hdr = genlmsg_put_reply ( reply, info, &myapp_family, 0, MYAPP_CMD_ECHO );
	if ( !hdr ) {
		nlmsg_free ( reply );
		return -EMSGSIZE;
	}

	ret = nla_put_string ( reply, MYAPP_A_MSG, msg );
	if ( ret ) {
		genlmsg_cancel ( reply, hdr );
		nlmsg_free ( reply );
		return ret;
	}

	genlmsg_end ( reply, hdr );
	atomic_inc ( &echo_count );
	return genlmsg_reply ( reply, info );
}

static int myapp_get_count_dumpit ( struct sk_buff *skb, struct netlink_callback *cb )
{
	void *hdr;
	int ret;

	hdr = genlmsg_put ( skb, NETLINK_CB ( cb->skb ).portid, cb->nlh->nlmsg_seq,
			    &myapp_family, NLM_F_MULTI, MYAPP_CMD_GET_COUNT );
	if ( !hdr )
		return -EMSGSIZE;

	ret = nla_put_u32 ( skb, MYAPP_A_COUNT, atomic_read ( &echo_count ) );
	if ( ret ) {
		genlmsg_cancel ( skb, hdr );
		return ret;
	}

	genlmsg_end ( skb, hdr );
	return 0;
}
```

The reply path has four steps and every one is mandatory: allocate with `genlmsg_new()` (it reserves the netlink and genetlink headers), put the genetlink header, append attributes, `genlmsg_end()`. A failure after `genlmsg_put*()` must go through `genlmsg_cancel()` before freeing, or the skb length accounting is wrong.

`myapp_get_count_dumpit()` follows the dump protocol:

- use `cb->nlh->nlmsg_seq` and `NETLINK_CB ( cb->skb ).portid` so the reply matches the request;
- set `NLM_F_MULTI` in the genetlink header;
- return `0` to end the dump. Return `-EMSGSIZE` to have the core call again with a fresh skb (that is how large dumps page).

The value setter and the notification:

```c
static void myapp_notify ( u32 value )
{
	struct sk_buff *skb;
	void *hdr;

	skb = genlmsg_new ( nla_total_size ( sizeof ( value ) ), GFP_KERNEL );
	if ( !skb )
		return;

	hdr = genlmsg_put ( skb, 0, 0, &myapp_family, 0, MYAPP_CMD_SET_VALUE );
	if ( !hdr )
		goto free;

	if ( nla_put_u32 ( skb, MYAPP_A_VALUE, value ) ) {
		genlmsg_cancel ( skb, hdr );
		goto free;
	}

	genlmsg_end ( skb, hdr );
	genlmsg_multicast ( &myapp_family, skb, 0, 0, GFP_KERNEL );
	return;

free:
	nlmsg_free ( skb );
}

static int myapp_set_value_doit ( struct sk_buff *skb, struct genl_info *info )
{
	u32 val;

	if ( !info->attrs[MYAPP_A_VALUE] ) {
		GENL_SET_ERR_MSG ( info, "MYAPP_A_VALUE is required" );
		return -EINVAL;
	}

	val = nla_get_u32 ( info->attrs[MYAPP_A_VALUE] );
	WRITE_ONCE ( current_value, val );
	myapp_notify ( val );
	return 0;
}
```

`genlmsg_multicast ( &family, skb, portid, group, flags )`: `portid = 0` means every listener, `group = 0` is the index of the first group in `family->mcgrps`. The skb is consumed even on failure. The notification carries `nlmsg_seq = 0`, which is the netlink convention for "event, not a reply".

The family definition ties it together:

```c
static const struct genl_ops myapp_ops[] = {
	{
		.cmd	= MYAPP_CMD_ECHO,
		.doit	= myapp_echo_doit,
	},
	{
		.cmd	= MYAPP_CMD_GET_COUNT,
		.dumpit	= myapp_get_count_dumpit,
	},
	{
		.cmd	= MYAPP_CMD_SET_VALUE,
		.doit	= myapp_set_value_doit,
		.flags	= GENL_ADMIN_PERM,
	},
};

static const struct genl_multicast_group myapp_mcgrps[] = {
	{ .name = MYAPP_MCGRP_NAME },
};

static struct genl_family myapp_family = {
	.name		= MYAPP_FAMILY_NAME,
	.version	= MYAPP_FAMILY_VERSION,
	.maxattr	= MYAPP_A_MAX,
	.policy		= myapp_policy,
	.ops		= myapp_ops,
	.n_ops		= ARRAY_SIZE ( myapp_ops ),
	.mcgrps		= myapp_mcgrps,
	.n_mcgrps	= ARRAY_SIZE ( myapp_mcgrps ),
	.module		= THIS_MODULE,
};

static int __init myapp_init ( void )
{
	int ret;

	ret = genl_register_family ( &myapp_family );
	if ( ret )
		return ret;

	pr_info ( "myapp: family %s registered with id %d\n",
		  MYAPP_FAMILY_NAME, myapp_family.id );
	return 0;
}

static void __exit myapp_exit ( void )
{
	genl_unregister_family ( &myapp_family );
}

module_init ( myapp_init );
module_exit ( myapp_exit );
MODULE_LICENSE ( "GPL" );
MODULE_DESCRIPTION ( "generic netlink family with doit, dumpit and multicast" );
```

`.policy` + `.maxattr` are inherited by every op that does not override them; `genl_family_rcv_msg_attrs_parse()` validates the attributes against this policy before `doit` is called. `GENL_ADMIN_PERM` makes `SET_VALUE` require `CAP_NET_ADMIN`; the client below must run as root, or drop the flag while experimenting.

`THIS_MODULE` in `.module` is what keeps `rmmod` from unloading the family while a request is in flight.

## 4. The userspace client

libmnl provides the socket, message, and attribute plumbing, but not generic-netlink helpers — the `genlmsghdr` is filled by hand, which is two lines of code.

```c
/* myapp_user.c */
#include <errno.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>

#include <libmnl/libmnl.h>
#include <linux/genetlink.h>

#include "myapp_genl.h"

static uint32_t seq = 1;
static uint32_t portid;

static void die ( const char *what )
{
	fprintf ( stderr, "%s: %s\n", what, strerror ( errno ) );
	exit ( 1 );
}

/*
 * Build nlmsghdr + genlmsghdr. mnl_nlmsg_put_header() sets nlmsg_len to
 * the header size; the extra header is appended right after it.
 */
static struct nlmsghdr *genl_hdr_put ( char *buf, uint16_t type, uint8_t cmd,
				       uint16_t flags )
{
	struct nlmsghdr *nlh;
	struct genlmsghdr *ghdr;

	nlh = mnl_nlmsg_put_header ( buf );
	nlh->nlmsg_type = type;
	nlh->nlmsg_flags = flags;
	nlh->nlmsg_seq = seq++;
	nlh->nlmsg_pid = 0;

	ghdr = mnl_nlmsg_put_extra_header ( nlh, sizeof ( *ghdr ) );
	ghdr->cmd = cmd;
	ghdr->version = MYAPP_FAMILY_VERSION;
	return nlh;
}
```

Family resolution: ask `nlctrl` for the family by name, then collect the id and the multicast group id from the reply.

```c
struct family_ctx {
	uint16_t family_id;
	uint32_t group_id;
};

static int group_cb ( const struct nlattr *nest, void *data )
{
	struct family_ctx *ctx = data;
	const char *name = NULL;
	uint32_t id = 0;
	struct nlattr *attr;

	mnl_attr_for_each_nested ( attr, nest ) {
		switch ( mnl_attr_get_type ( attr ) ) {
		case CTRL_ATTR_MCAST_GRP_NAME:
			name = mnl_attr_get_str ( attr );
			break;
		case CTRL_ATTR_MCAST_GRP_ID:
			id = mnl_attr_get_u32 ( attr );
			break;
		}
	}

	if ( name && !strcmp ( name, MYAPP_MCGRP_NAME ) )
		ctx->group_id = id;
	return MNL_CB_OK;
}

static int family_attr_cb ( const struct nlattr *attr, void *data )
{
	struct family_ctx *ctx = data;
	struct nlattr *nest;

	switch ( mnl_attr_get_type ( attr ) ) {
	case CTRL_ATTR_FAMILY_ID:
		ctx->family_id = mnl_attr_get_u16 ( attr );
		break;
	case CTRL_ATTR_MCAST_GROUPS:
		mnl_attr_for_each_nested ( nest, attr )
			group_cb ( nest, ctx );
		break;
	}
	return MNL_CB_OK;
}

static int family_cb ( const struct nlmsghdr *nlh, void *data )
{
	return mnl_attr_parse ( nlh, sizeof ( struct genlmsghdr ),
				family_attr_cb, data );
}

static void resolve_family ( struct mnl_socket *nl, char *buf,
			     struct family_ctx *ctx )
{
	struct nlmsghdr *nlh;
	uint32_t s;
	int ret;

	nlh = genl_hdr_put ( buf, GENL_ID_CTRL, CTRL_CMD_GETFAMILY, NLM_F_REQUEST );
	mnl_attr_put_strz ( nlh, CTRL_ATTR_FAMILY_NAME, MYAPP_FAMILY_NAME );
	s = nlh->nlmsg_seq;

	if ( mnl_socket_sendto ( nl, nlh, nlh->nlmsg_len ) < 0 )
		die ( "sendto" );
	ret = mnl_socket_recvfrom ( nl, buf, MNL_SOCKET_BUFFER_SIZE );
	if ( ret < 0 )
		die ( "recvfrom" );
	if ( mnl_cb_run ( buf, ret, s, portid, family_cb, ctx ) < 0 )
		die ( "GETFAMILY" );

	if ( !ctx->family_id ) {
		fprintf ( stderr, "family %s not found, is the module loaded?\n",
			  MYAPP_FAMILY_NAME );
		exit ( 1 );
	}
	if ( !ctx->group_id ) {
		fprintf ( stderr, "group %s not found in the family\n",
			  MYAPP_MCGRP_NAME );
		exit ( 1 );
	}
}
```

Note the `s = nlh->nlmsg_seq;` line before `recvfrom`: the receive overwrites the buffer that `nlh` points into, so the sequence number must be saved first. The same pattern repeats in every request below.

The three commands:

```c
static int echo_attr_cb ( const struct nlattr *attr, void *data )
{
	const char **msg = data;

	if ( mnl_attr_get_type ( attr ) != MYAPP_A_MSG )
		return MNL_CB_OK;
	if ( mnl_attr_validate ( attr, MNL_TYPE_NUL_STRING ) < 0 )
		return MNL_CB_ERROR;
	*msg = mnl_attr_get_str ( attr );
	return MNL_CB_OK;
}

static int echo_cb ( const struct nlmsghdr *nlh, void *data )
{
	return mnl_attr_parse ( nlh, sizeof ( struct genlmsghdr ),
				echo_attr_cb, data );
}

static void echo ( struct mnl_socket *nl, char *buf, uint16_t family_id,
		   const char *msg )
{
	const char *reply = NULL;
	struct nlmsghdr *nlh;
	uint32_t s;
	int ret;

	nlh = genl_hdr_put ( buf, family_id, MYAPP_CMD_ECHO, NLM_F_REQUEST );
	mnl_attr_put_strz ( nlh, MYAPP_A_MSG, msg );
	s = nlh->nlmsg_seq;

	if ( mnl_socket_sendto ( nl, nlh, nlh->nlmsg_len ) < 0 )
		die ( "sendto" );
	ret = mnl_socket_recvfrom ( nl, buf, MNL_SOCKET_BUFFER_SIZE );
	if ( ret < 0 )
		die ( "recvfrom" );
	if ( mnl_cb_run ( buf, ret, s, portid, echo_cb, &reply ) < 0 )
		die ( "ECHO" );

	printf ( "echo: %s\n", reply ? reply : "(no message)" );
}

static int count_cb ( const struct nlmsghdr *nlh, void *data )
{
	struct genlmsghdr *ghdr = mnl_nlmsg_get_payload ( nlh );
	struct nlattr *attr;

	mnl_attr_for_each ( attr, nlh, sizeof ( *ghdr ) )
		if ( mnl_attr_get_type ( attr ) == MYAPP_A_COUNT )
			printf ( "count: %u\n", mnl_attr_get_u32 ( attr ) );
	return MNL_CB_OK;
}

static void dump_count ( struct mnl_socket *nl, char *buf, uint16_t family_id )
{
	struct nlmsghdr *nlh;
	uint32_t s;
	int ret;

	nlh = genl_hdr_put ( buf, family_id, MYAPP_CMD_GET_COUNT,
			     NLM_F_REQUEST | NLM_F_DUMP );
	s = nlh->nlmsg_seq;

	if ( mnl_socket_sendto ( nl, nlh, nlh->nlmsg_len ) < 0 )
		die ( "sendto" );

	while ( ( ret = mnl_socket_recvfrom ( nl, buf, MNL_SOCKET_BUFFER_SIZE ) ) > 0 ) {
		ret = mnl_cb_run ( buf, ret, s, portid, count_cb, NULL );
		if ( ret <= MNL_CB_STOP )
			break;
	}
}

static int value_attr_cb ( const struct nlattr *attr, void *data )
{
	uint32_t *value = data;

	if ( mnl_attr_get_type ( attr ) != MYAPP_A_VALUE )
		return MNL_CB_OK;
	if ( mnl_attr_validate ( attr, MNL_TYPE_U32 ) < 0 )
		return MNL_CB_ERROR;
	*value = mnl_attr_get_u32 ( attr );
	return MNL_CB_OK;
}

static int value_cb ( const struct nlmsghdr *nlh, void *data )
{
	return mnl_attr_parse ( nlh, sizeof ( struct genlmsghdr ),
				value_attr_cb, data );
}

static void set_value ( struct mnl_socket *nl, char *buf, uint16_t family_id,
			uint32_t value )
{
	uint32_t got = 0;
	struct nlmsghdr *nlh;
	uint32_t s;
	int ret;

	nlh = genl_hdr_put ( buf, family_id, MYAPP_CMD_SET_VALUE, NLM_F_REQUEST );
	mnl_attr_put_u32 ( nlh, MYAPP_A_VALUE, value );
	s = nlh->nlmsg_seq;

	if ( mnl_socket_sendto ( nl, nlh, nlh->nlmsg_len ) < 0 )
		die ( "sendto" );

	/* the only reply is the multicast event; it carries seq 0 */
	ret = mnl_socket_recvfrom ( nl, buf, MNL_SOCKET_BUFFER_SIZE );
	if ( ret < 0 )
		die ( "recvfrom" );
	if ( mnl_cb_run ( buf, ret, s, portid, value_cb, &got ) < 0 )
		die ( "SET_VALUE" );

	printf ( "event: value=%u\n", got );
}

int main ( void )
{
	struct family_ctx ctx = { 0 };
	struct mnl_socket *nl;
	char buf[MNL_SOCKET_BUFFER_SIZE];

	nl = mnl_socket_open ( NETLINK_GENERIC );
	if ( !nl )
		die ( "mnl_socket_open" );
	if ( mnl_socket_bind ( nl, 0, MNL_SOCKET_AUTOPID ) < 0 )
		die ( "mnl_socket_bind" );
	portid = mnl_socket_get_portid ( nl );

	resolve_family ( nl, buf, &ctx );

	if ( mnl_socket_setsockopt ( nl, NETLINK_ADD_MEMBERSHIP,
				     &ctx.group_id, sizeof ( ctx.group_id ) ) < 0 )
		die ( "NETLINK_ADD_MEMBERSHIP" );

	echo ( nl, buf, ctx.family_id, "hello from userspace" );
	dump_count ( nl, buf, ctx.family_id );
	set_value ( nl, buf, ctx.family_id, 4242 );
	dump_count ( nl, buf, ctx.family_id );

	mnl_socket_close ( nl );
	return 0;
}
```

Why the event still passes `mnl_cb_run ( ..., s, portid, ... )` with a non-zero `s`: libmnl explicitly skips sequence and portid checks for messages whose `nlmsg_seq` or `nlmsg_pid` is zero, which is exactly how kernel-originated events are marked. If the request fails, the error reply carries our sequence number and `mnl_cb_run` turns it into `-1` plus `errno`.

## 5. Build and run

```make
# Makefile
obj-m += myapp_genl.o
KDIR ?= /lib/modules/$(shell uname -r)/build

all:
	$(MAKE) -C $(KDIR) M=$(CURDIR) modules

clean:
	$(MAKE) -C $(KDIR) M=$(CURDIR) clean
```

```bash
make
sudo insmod myapp_genl.ko
sudo dmesg | tail -n 1          # myapp: family myapp registered with id 31
cc -Wall -O2 myapp_user.c -o myapp_user $(pkg-config --cflags --libs libmnl)
sudo ./myapp_user
sudo rmmod myapp_genl
```

Without root, `SET_VALUE` fails with `EPERM` because of `GENL_ADMIN_PERM`; `ECHO` and the dump still work.

## 6. How the pieces fit

- **Family id.** `genl_register_family()` allocates an id at load time. `CTRL_CMD_GETFAMILY` (on `nlctrl`, id `GENL_ID_CTRL` = 16) maps the name to the current id. Never hardcode it.
- **Attributes.** The kernel validates the whole attribute set against `myapp_policy` *before* `doit` runs. A missing required attribute is `NULL` in `info->attrs`; the handler must check it and set an extack message for the client.
- **Replies.** A `doit` handler returns 0 for success and relies on either `genlmsg_reply()` (unicast reply) or the core's ACK (when the request sets `NLM_F_ACK`). An error return becomes an `NLMSG_ERROR` carrying the request's sequence number.
- **Dumps.** `NLM_F_DUMP` routes to `dumpit`; the core may call it repeatedly. State between calls lives in `cb->args[]`. `NLM_F_MULTI` marks every message of the dump and `NLMSG_DONE` terminates it.
- **Multicast.** A group is registered with the family; userspace joins it with `setsockopt ( SOL_NETLINK, NETLINK_ADD_MEMBERSHIP )` using the numeric id from `CTRL_ATTR_MCAST_GROUPS`. Group ids are also dynamic.
- **Namespaces.** This family has `.netnsok = false`, so it only exists in the initial network namespace. Setting `.netnsok = true` and using `genl_info_net ( info )` / `genlmsg_multicast_netns()` makes it per-netns; forgetting one of the two is a common bug.

## Pitfalls

- **Hardcoding the family id.** It changes across boots and module reloads; resolve it through `nlctrl` every time.
- **Forgetting `genlmsg_end()` or `genlmsg_cancel()`.** The message length is wrong and userspace sees truncated or malformed attributes.
- **Using the raw `nlmsg_*` helpers for a genetlink reply.** `genlmsg_put_reply()` sets the type, portid, and sequence from `genl_info`; doing it by hand is how replies end up on the wrong socket.
- **Replying to a dump with `genlmsg_reply()`.** Dumps must append to the dump skb with `NLM_F_MULTI`; a unicast reply breaks the dump loop.
- **Multicasting without a group index check.** `group` is an index into `family->mcgrps`, not the global group id; passing the userspace id sends nothing or the wrong group.
- **Assuming events have a sequence number.** They carry `nlmsg_seq = 0`; libraries rely on that to distinguish events from replies.
- **Sending from a softirq with `GFP_KERNEL`.** `genlmsg_new()` and `genlmsg_multicast()` may sleep; in atomic context use `GFP_ATOMIC` and a deferred workqueue.
- **Holding a lock across `genlmsg_reply()`.** Netlink transmission can sleep; copy the state, drop the lock, then reply.

## Related

- [[netlink]] — netlink sockets, message format, attribute TLV
- [[ioctl_device]] — the older control-plane interface, compared command for command
- [[kernel_modules]] — building and loading both modules
- [[sysfs]] — the simplest kernel-to-userspace interface when typed messages are overkill
- [[kfifo_threads]] — passing events between kernel contexts before exposing them over netlink

## Sources

- [Introduction to Netlink](https://docs.kernel.org/userspace-api/netlink/intro.html) — message format, generic netlink, family resolution
- [`include/net/genetlink.h`](https://elixir.bootlin.com/linux/v6.12/source/include/net/genetlink.h) — `genl_family`, `genl_ops`, `genlmsg_put()`, `genlmsg_multicast()`
- [`net/netlink/genetlink.c`](https://elixir.bootlin.com/linux/v6.12/source/net/netlink/genetlink.c) — family registration, policy validation, dump and multicast handling
- [`include/uapi/linux/genetlink.h`](https://elixir.bootlin.com/linux/v6.12/source/include/uapi/linux/genetlink.h) — `CTRL_ATTR_*` and `CTRL_CMD_GETFAMILY`
- [libmnl](https://www.netfilter.org/projects/libmnl/) — socket, message, and attribute helpers used by the client
- [`mnl_cb_run()` source](https://github.com/pevik/libmnl/blob/master/src/callback.c) — sequence and portid checks for replies versus events
