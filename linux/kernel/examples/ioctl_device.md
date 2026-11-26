---
aliases:
- ioctl example
- character device ioctl module
- custom ioctl
tags:
  - linux
  - kernel
  - ioctl
  - char-device
  - uapi
  - example
---

# A character device with a custom ioctl
> a complete module and its userspace client: command encoding, argument copying, error codes, and 32-bit compat

## 1. What the example builds

A misc character device `/dev/iodemo` with five commands: reset, set a limit, add to a counter, read the limit, read statistics. The module is the smallest complete ioctl driver that is still correct: one lock, no per-file state, fixed-width UAPI types, and a `compat_ioctl` that actually works.

```bash
sudo insmod iodemo.ko
sudo ./iodemo_user
sudo rmmod iodemo
```

Expected output:

```
stats: limit=1000 counter=500 total=500
unknown ioctl: Inappropriate ioctl for device
read: limit=1000 counter=500 total=500
```

This is the ioctl companion to [[character_devices]]: that note covers `cdev`, `read()`/`write()`, and `poll()`; this one focuses on the control path.

## 2. The UAPI: one header, two sides

The command numbers and the argument layout are ABI. Put them in a header installed for userspace (here, a local file included by both the module and the client):

```c
/* iodemo.h */
#ifndef _IODEMO_H
#define _IODEMO_H

#include <linux/types.h>
#include <linux/ioctl.h>

/*
 * 0x7c is '|'. The registry reserves '|' 0x80-0x9f for samples and
 * example drivers; production drivers must claim their own block in
 * Documentation/userspace-api/ioctl/ioctl-number.rst.
 */
#define IODEMO_IOC_MAGIC	'|'

struct iodemo_stats {
	__u64 total;		/* bytes/units accepted since reset */
	__u32 limit;
	__u32 counter;
};

#define IODEMO_RESET		_IO  ( IODEMO_IOC_MAGIC, 0x80 )
#define IODEMO_SET_LIMIT	_IOW ( IODEMO_IOC_MAGIC, 0x81, __u32 )
#define IODEMO_ADD		_IOW ( IODEMO_IOC_MAGIC, 0x82, __u32 )
#define IODEMO_GET_LIMIT	_IOR ( IODEMO_IOC_MAGIC, 0x83, __u32 )
#define IODEMO_GET_STATS	_IOR ( IODEMO_IOC_MAGIC, 0x84, struct iodemo_stats )

#endif /* _IODEMO_H */
```

Encoding rules that matter:

- The direction in `_IOW`/`_IOR` is from the **userspace** point of view. `_IOW` means "userspace writes, the kernel reads it"; the driver calls `copy_from_user()` for it.
- The size field is 14 bits, so a single argument struct is limited to 16383 bytes.
- The macro encodes the size but **does not check it at runtime**. Passing a 4-byte pointer to a command declared with an 8-byte type is your bug, not the kernel's.
- `_IO` is for commands that take no argument. Passing a nonzero `arg` to such a command is allowed but meaningless.
- The numbers become part of the ABI the moment a program uses them; never renumber.

## 3. The module

```c
// SPDX-License-Identifier: GPL-2.0
#include <linux/fs.h>
#include <linux/miscdevice.h>
#include <linux/mutex.h>
#include <linux/module.h>
#include <linux/uaccess.h>

#include "iodemo.h"

struct iodemo_dev {
	struct mutex lock;
	u32 limit;
	u32 counter;
	u64 total;
};

static struct iodemo_dev iodemo;

static long iodemo_ioctl ( struct file *file, unsigned int cmd, unsigned long arg )
{
	void __user *uarg = (void __user *) arg;
	struct iodemo_stats st;
	u32 val;
	int ret = 0;

	switch ( cmd ) {
	case IODEMO_RESET:
		mutex_lock ( &iodemo.lock );
		iodemo.counter = 0;
		iodemo.total = 0;
		mutex_unlock ( &iodemo.lock );
		break;

	case IODEMO_SET_LIMIT:
		if ( copy_from_user ( &val, uarg, sizeof ( val ) ) )
			return -EFAULT;
		if ( val == 0 )
			return -EINVAL;
		mutex_lock ( &iodemo.lock );
		if ( val < iodemo.counter ) {
			mutex_unlock ( &iodemo.lock );
			return -EINVAL;
		}
		iodemo.limit = val;
		mutex_unlock ( &iodemo.lock );
		break;

	case IODEMO_ADD:
		if ( copy_from_user ( &val, uarg, sizeof ( val ) ) )
			return -EFAULT;
		mutex_lock ( &iodemo.lock );
		if ( val > iodemo.limit - iodemo.counter )
			ret = -EOVERFLOW;
		else {
			iodemo.counter += val;
			iodemo.total += val;
		}
		mutex_unlock ( &iodemo.lock );
		break;

	case IODEMO_GET_LIMIT:
		mutex_lock ( &iodemo.lock );
		val = iodemo.limit;
		mutex_unlock ( &iodemo.lock );
		if ( copy_to_user ( uarg, &val, sizeof ( val ) ) )
			return -EFAULT;
		break;

	case IODEMO_GET_STATS:
		mutex_lock ( &iodemo.lock );
		st.limit = iodemo.limit;
		st.counter = iodemo.counter;
		st.total = iodemo.total;
		mutex_unlock ( &iodemo.lock );
		if ( copy_to_user ( uarg, &st, sizeof ( st ) ) )
			return -EFAULT;
		break;

	default:
		/*
		 * ENOTTY, not EINVAL: it is the "this device does not know
		 * this command" errno, and libc/strace rely on it.
		 */
		return -ENOTTY;
	}

	return ret;
}
```

Three rules are visible here:

1. **Copy at the boundary, never dereference user pointers.** `copy_from_user()`/`copy_to_user()` validate the address and handle faults; a plain `*(u32 *)arg` can crash the kernel or leak memory.
2. **A positive return value is passed to userspace.** Returning `count` from an ioctl is legal but unusual; return `0` or a negative errno, and reserve positive values for commands whose contract says so.
3. **`.unlocked_ioctl` runs without the BKL.** Every shared field needs its own lock; here a mutex, because the handler can sleep in `copy_*_user()` and under contention.

The `read()` path is a convenience for eyeballing state:

```c
static ssize_t iodemo_read ( struct file *file, char __user *buf,
			     size_t count, loff_t *ppos )
{
	char tmp[128];
	int len;

	mutex_lock ( &iodemo.lock );
	len = scnprintf ( tmp, sizeof ( tmp ), "limit=%u counter=%u total=%llu\n",
			  iodemo.limit, iodemo.counter, iodemo.total );
	mutex_unlock ( &iodemo.lock );

	return simple_read_from_buffer ( buf, count, ppos, tmp, len );
}

static const struct file_operations iodemo_fops = {
	.owner		= THIS_MODULE,
	.read		= iodemo_read,
	.unlocked_ioctl	= iodemo_ioctl,
#ifdef CONFIG_COMPAT
	.compat_ioctl	= compat_ptr_ioctl,
#endif
	.llseek		= default_llseek,
};

static struct miscdevice iodemo_misc = {
	.minor	= MISC_DYNAMIC_MINOR,
	.name	= "iodemo",
	.fops	= &iodemo_fops,
	.mode	= 0600,
};

static int __init iodemo_init ( void )
{
	int ret;

	mutex_init ( &iodemo.lock );
	iodemo.limit = 100;

	ret = misc_register ( &iodemo_misc );
	if ( ret )
		return ret;

	pr_info ( "iodemo: /dev/%s ready\n", iodemo_misc.name );
	return 0;
}

static void __exit iodemo_exit ( void )
{
	misc_deregister ( &iodemo_misc );
}

module_init ( iodemo_init );
module_exit ( iodemo_exit );
MODULE_LICENSE ( "GPL" );
MODULE_DESCRIPTION ( "ioctl example: misc device with a typed command set" );
```

`misc_register()` gives a dynamically allocated minor, a `cdev`, and a `device_create()` in one call. For a driver that needs its own major/minor range, `alloc_chrdev_region()` + `cdev_add()` is the manual version — see [[character_devices]].

`THIS_MODULE` in `.owner` is not optional: it prevents `rmmod` while a file descriptor is open and a handler is executing.

## 4. The userspace client

```c
/* iodemo_user.c */
#include <errno.h>
#include <fcntl.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/ioctl.h>
#include <unistd.h>

#include "iodemo.h"

static void die ( const char *what )
{
	fprintf ( stderr, "%s: %s\n", what, strerror ( errno ) );
	exit ( 1 );
}

int main ( void )
{
	struct iodemo_stats st;
	uint32_t limit = 1000;
	uint32_t add = 500;
	char line[128];
	ssize_t n;
	int fd;

	fd = open ( "/dev/iodemo", O_RDWR );
	if ( fd < 0 )
		die ( "open" );

	if ( ioctl ( fd, IODEMO_SET_LIMIT, &limit ) < 0 )
		die ( "SET_LIMIT" );
	if ( ioctl ( fd, IODEMO_ADD, &add ) < 0 )
		die ( "ADD" );
	if ( ioctl ( fd, IODEMO_GET_STATS, &st ) < 0 )
		die ( "GET_STATS" );

	printf ( "stats: limit=%u counter=%u total=%llu\n",
		 st.limit, st.counter, (unsigned long long) st.total );

	/* An unknown command must fail with ENOTTY, not crash or succeed. */
	errno = 0;
	if ( ioctl ( fd, _IO ( IODEMO_IOC_MAGIC, 0x9f ), 0 ) == 0 ) {
		fprintf ( stderr, "unknown ioctl succeeded\n" );
		return 1;
	}
	printf ( "unknown ioctl: %s\n", strerror ( errno ) );

	n = read ( fd, line, sizeof ( line ) - 1 );
	if ( n < 0 )
		die ( "read" );
	line[n] = '\0';
	printf ( "read: %s", line );

	close ( fd );
	return 0;
}
```

`ioctl(2)` returns `-1` and sets `errno` on failure; the kernel's negative return becomes a positive `errno`. A returned `-ENOTTY` is what `strerror()` prints as "Inappropriate ioctl for device".

Add one more check to the client when the module enforces the limit: a second `ADD` of 501 must fail with `EOVERFLOW`, proving the driver validates state and not just pointers.

## 5. Build and run

```make
# Makefile
obj-m += iodemo.o
KDIR ?= /lib/modules/$(shell uname -r)/build

all:
	$(MAKE) -C $(KDIR) M=$(CURDIR) modules

clean:
	$(MAKE) -C $(KDIR) M=$(CURDIR) clean
```

```bash
make
sudo insmod iodemo.ko
cc -Wall -O2 iodemo_user.c -o iodemo_user
sudo ./iodemo_user
sudo dmesg | tail -n 2
sudo rmmod iodemo
```

If `open()` fails with `ENOENT`, the device node is missing — udev normally creates it from the misc device's `devtmpfs` entry; check `dmesg` for the registration error and `ls -l /dev/iodemo`.

## 6. What the ioctl layer checks, and what it does not

| Layer | Checks |
| --- | --- |
| `_IOW`/`_IOR` macros | nothing at runtime; they only pack dir/size/type/nr into an integer |
| `sys_ioctl` | the fd is valid, the file has an `unlocked_ioctl` handler |
| the driver | command number, argument contents, pointer validity (`copy_*_user`), object state |
| libc | nothing beyond the syscall |

Consequences:

- **Unknown commands are your responsibility.** Return `-ENOTTY` (or `-EINVAL` if the command is known but the argument is invalid).
- **Size mismatches are silent.** A client compiled against an old header can pass a shorter struct; the driver copies `sizeof(new_struct)` bytes and reads past it in userspace. Version the struct with a size field or a new command, never change an existing one.
- **Permissions are your responsibility.** If a command is privileged, check `capable ( CAP_SYS_ADMIN )` (or the narrowest capability) before acting. The file mode `0600` is not a substitute for a driver that is also reachable through another path.

## 7. 32-bit compat

A 32-bit client on a 64-bit kernel enters through `compat_sys_ioctl()`, which calls `file->f_op->compat_ioctl` if present and returns `-ENOTTY` otherwise. That is why the `#ifdef CONFIG_COMPAT` block above is not decoration.

`compat_ptr_ioctl` is the generic helper: it converts the 32-bit pointer with `compat_ptr()` and forwards to `unlocked_ioctl`. It is only correct when every command either ignores `arg` or passes a pointer to a **layout-compatible** type. Its kernel-doc states the rule; the two failure modes are:

- a command that passes a plain integer where the driver expects a pointer, or vice versa;
- a struct whose layout differs between 32-bit and 64-bit, e.g. `u64` followed by a single `u32` (12 bytes on i386, 16 with padding on x86_64), or any field of type `long` or a pointer.

`struct iodemo_stats` is `u64, u32, u32`: 16 bytes on both ABIs, so the helper works. If the layout differed, you would write a real `compat_ioctl` that copies a 32-bit struct, converts the fields, and calls the common implementation.

Test it:

```bash
sudo apt install gcc-multilib
cc -m32 -Wall -O2 iodemo_user.c -o iodemo_user32
sudo ./iodemo_user32
```

and confirm with `strace -e ioctl ./iodemo_user32` that the commands reach the driver with the expected numbers.

## Pitfalls

- **Dereferencing `arg` directly.** Works in tests, crashes or leaks kernel memory under `SMAP`, `KASAN`, or a malicious client.
- **Returning `-EINVAL` for unknown commands.** Userspace and `strace` expect `ENOTTY`; `EINVAL` means "known command, bad argument".
- **Forgetting `copy_from_user()` return checks.** A short copy leaves `val` partially initialized; always branch on the return value, never on `val`.
- **Doing the copy while holding a spinlock.** `copy_*_user()` can fault and sleep; a mutex is fine, a spinlock is a bug.
- **Missing `.compat_ioctl`.** 32-bit clients get `ENOTTY` for every command, which looks like a missing driver.
- **`compat_ptr_ioctl` with layout-dependent structs.** See above; add explicit padding or a compat conversion.
- **Renumbering commands.** The numbers are ABI; append new ones and never reuse a retired number.
- **No `.owner`.** `rmmod` can unload the handler while a caller is inside it.

## Related

- [[character_devices]] — `cdev`, `read()`/`write()`, `poll()`, the non-ioctl surface
- [[kernel_modules]] — building and loading the module
- [[args_dispatcher]] — parsing userspace arguments in a C program
- [[netlink_app]] — the other control-plane interface: typed attributes instead of packed commands
- [[debugging_kernel]] — reading an oops from a bad ioctl handler

## Sources

- [ioctl(2)](https://man7.org/linux/man-pages/man2/ioctl.2.html) — syscall contract and error codes
- [How to decode ioctl numbers](https://docs.kernel.org/userspace-api/ioctl/ioctl-decoding.html) — the dir/size/type/nr bit layout
- [ioctl number registry](https://docs.kernel.org/userspace-api/ioctl/ioctl-number.html) — the `'|'` 0x80-0x9f block reserved for examples
- [`include/uapi/asm-generic/ioctl.h`](https://elixir.bootlin.com/linux/v6.12/source/include/uapi/asm-generic/ioctl.h) — `_IO`, `_IOW`, `_IOR`, `_IOC_SIZE`
- [`fs/ioctl.c`](https://elixir.bootlin.com/linux/v6.12/source/fs/ioctl.c) — `compat_ptr_ioctl()` implementation and its kernel-doc contract
