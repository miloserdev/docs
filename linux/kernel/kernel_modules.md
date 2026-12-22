---
aliases:
- Linux kernel module guide
- out-of-tree kernel module
tags:
  - linux
  - kernel
  - kmod
  - kbuild
  - c
  - embedded
  - cheatsheet
---

# Linux kernel modules: build and lifecycle
> out-of-tree modules with kbuild, module parameters and the rules of kernel space

## 1. Anatomy of a module

A module is two functions plus metadata. `module_init` runs when the module is loaded (in the context of the `insmod`/`modprobe` process — you may sleep there), `module_exit` runs on unload:

```c
/* mymod.c */
#include <linux/init.h>
#include <linux/module.h>

static int mymod_setup (void)
{
	/* register everything here */
	return 0;
}

static void mymod_teardown (void)
{
	/* undo the registrations, in reverse order */
}

static int __init mymod_init (void)
{
	int ret;

	ret = mymod_setup();          /* register everything here */
	if ( ret )
		return ret;
	pr_info ( "mymod: loaded\n" );
	return 0;                     /* < 0 aborts the load */
}

static void __exit mymod_exit (void)
{
	mymod_teardown();             /* undo init, in reverse order */
	pr_info ( "mymod: unloaded\n" );
}

module_init ( mymod_init );
module_exit ( mymod_exit );

MODULE_AUTHOR ( "you" );
MODULE_DESCRIPTION ( "my module" );
MODULE_LICENSE ( "GPL" );
```

- `__init` / `__exit` let the kernel drop that code from memory once it is no longer needed.
- `MODULE_LICENSE("GPL")` is not decoration: without it the kernel is marked tainted and every symbol exported with `EXPORT_SYMBOL_GPL` (a large part of the kernel API) is unavailable to you.
- Everything a module offers to the rest of the kernel or to userspace is done by *registration*: you fill a struct of callbacks and hand it to a subsystem. Unload works only if every registration is undone.

## 2. Building with kbuild

Modules are not built with a plain `gcc` call — they are built by the kernel's own build system (kbuild) against the headers of one specific kernel. The Makefile is a two-line shim that delegates to it:

```make
obj-m += mymod.o

KDIR := /lib/modules/$(shell uname -r)/build

all:
	$(MAKE) -C $(KDIR) M=$(CURDIR) modules

clean:
	$(MAKE) -C $(KDIR) M=$(CURDIR) clean
```

- `obj-m` lists modules to build; `m` = loadable module (as opposed to `obj-y`, built into the kernel image).
- `-C /lib/modules/$(uname -r)/build` enters the kernel build tree; that path is a symlink installed by the headers package (`linux-headers-$(uname -r)` on Debian, `linux-headers` on Arch).
- `M=$(CURDIR)` tells kbuild where your sources are, so objects land in your directory, not in the kernel tree.

What appears after `make`:

|artifact|what it is|
|---|---|
|`mymod.ko`|the loadable module — this is the deliverable|
|`mymod.o`|your code, linked|
|`mymod.mod.c`|generated glue (vermagic, module info section)|
|`Module.symvers`|symbols this module exports, for other modules to link against|
|`modules.order`, `.*.cmd`|build bookkeeping|

**Multi-file modules.** Two ways, pick one:

```make
# proper kbuild way: several objects linked into one module
obj-m += mymod.o
mymod-y := main.o interfaces.o
```

The alternative is having the top file literally `#include "interfaces.c"` — everything compiles as a single translation unit. That works and keeps `static` functions private across files, but never mix the two: listing the same files in `mymod-y` while also including them gives duplicate symbols.

**Version lock.** The module is bound to the kernel it was built against: `modinfo mymod.ko` shows a `vermagic` string that must match `uname -r`. There is no stable module ABI — internal structs change between versions — so an out-of-tree module is recompiled per kernel, which is exactly what DKMS automates. Cross-building for another architecture adds `ARCH`/`CROSS_COMPILE` to the same rule — see [[cross_platform_build]].

## 3. Loading, unloading, inspecting

```bash
sudo insmod mymod.ko           # load from file
lsmod | grep mymod             # loaded?
modinfo mymod.ko               # license, vermagic, params, depends
sudo rmmod mymod               # unload (fails with EBUSY while in use)
dmesg | tail                   # printk output of init/exit
```

For a permanent install use the kernel's machinery instead of insmod paths: `$(MAKE) -C $(KDIR) M=$(CURDIR) modules_install` drops the `.ko` into `/lib/modules/$(uname -r)/extra/`, `depmod -a` rebuilds the dependency index, after which plain `modprobe mymod` resolves it. When the rootfs is built by a build system rather than on the target, the same install step is packaged into the image — see [[buildroot_custom_board]]. Module parameters declared with `module_param(count, int, 0)` are passed as `insmod mymod.ko count=4` and appear under `/sys/module/mymod/parameters/`.

A development reload loop: `rmmod mymod; insmod mymod.ko` — keep `dmesg -w` running in a second terminal while you do this.

## 4. Module types

"Type" is really "which subsystem you register with". The registration struct defines what the module is:

|Type|You register|Appears as|See|
|---|---|---|---|
|Introspection / monitoring|procfs/sysfs files, kthreads, notifiers|`/proc/...`, `/sys/...`|[[procfs]], [[sysfs]], [[netlink]]|
|Character driver|`cdev` + device node|`/dev/yourdev`|[[character_devices]]|
|TTY / serial driver|`tty_driver` / `uart_driver`|`/dev/tty*`|[[tty_subsystem]]|
|Network driver|`net_device` + `rtnl_link_ops`|an interface in `ip link`|—|
|USB / PCI driver|`usb_driver` / `pci_driver` with `probe()`|bound to hardware on plug/scan|—|
|Filesystem|`file_system_type`|`mount -t yourfs`|—|
|Block driver|`gendisk` + request queue|`/dev/nvme0n1`-style nodes|—|
|Crypto|`crypto_alg`|listed in `/proc/crypto`|—|
|Security module|LSM hooks|—|—|

Two extremes to calibrate against. A pure introspection module never touches hardware — it only reads kernel state and exposes it through files (the safest kind to start with). At the other end, the kernel's own `dummy` net driver shows the smallest hardware-shaped interface — a network device whose transmit function just counts and frees packets:

```c
/* the smallest possible netdevice (see drivers/net/dummy.c) */
static netdev_tx_t dummy_xmit (struct sk_buff *skb, struct net_device *dev)
{
	dev_lstats_add (dev, skb->len);
	skb_tx_timestamp (skb);
	dev_kfree_skb (skb);           /* "send" = count and drop */
	return NETDEV_TX_OK;
}

static const struct net_device_ops dummy_netdev_ops = {
	.ndo_start_xmit = dummy_xmit,
	/* ... */
};
```

Registering `rtnl_link_ops` on top makes it creatable with `ip link add type dummy` — the same mechanism real drivers use.

## 5. Exposing handles to userspace

A module that talks to userspace registers one of these. The shape of the data decides which:

|Interface|Path|Best for|Note|
|---|---|---|---|
|procfs|`/proc/name`|simple text status/config, debugging|[[procfs]]|
|sysfs|`/sys/...`|device-model attributes, one value per file|[[sysfs]]|
|char / misc device|`/dev/name`|streams, `ioctl`, `poll`, `mmap`|[[character_devices]]|
|netlink|socket|structured config and events|[[netlink]]|
|debugfs|`/sys/kernel/debug/...`|developer-only introspection|no stable ABI|

The first four have dedicated notes. The short version: procfs and sysfs are text files, a char device is a file descriptor with ioctl semantics, netlink is a message protocol. Do not invent a binary format in a proc file — pick the interface that matches the shape.

## 6. Rules of kernel space

Kernel code runs without the C library and without memory protection. The practical consequences:

**No libc — kernel equivalents:**

|userspace|kernel|
|---|---|
|`printf`|`printk` / `pr_info` / `pr_err` (loglevels, goes to dmesg)|
|`malloc` / `free`|`kmalloc(GFP_...) / kfree`, `kzalloc`, `vmalloc` for large buffers|
|`snprintf`|`scnprintf` (returns the real length)|
|`strtoul`|`kstrtoul` / `kstrtouint` / `kstrtoint`|
|`errno` as positive|negative return values: `return -EINVAL;`|
|`sleep` / `usleep`|`msleep` / `usleep_range` — process context only|
|`time()`|`ktime_get_boottime()`, `jiffies`|

**Memory.** `kmalloc` with `GFP_KERNEL` may sleep to satisfy the allocation — legal only in process context; in atomic context use `GFP_ATOMIC`. The stack is ~16 KB total, shared with the syscall that got you here: no large locals, no recursion. Kernel pointers are not validated for you: dereference NULL and you get an oops, which may take the whole machine down, not just your process.

**Concurrency.** Your code runs concurrently with itself on other CPUs (two processes reading your proc file, an interrupt during your init). Protect shared state with `mutex` (sleeps, process context), `spinlock` (never sleeps, usable anywhere), or RCU (lock-free reads of lists) — see [[kernel_synchronization]]. A global static buffer shared by handlers with no lock is a data race the moment two readers overlap.

**What is forbidden or traps people:**

- dereferencing `__user` pointers directly — only `copy_to/from_user`;
- sleeping anywhere atomic: inside spinlock, inside `rcu_read_lock()`, in interrupt handlers;
- floating point — the kernel does not save FPU state per se; integer math only;
- unbounded loops with no preemption point — you stall the CPU (`cond_resched()` in long iterations);
- keeping pointers to things you don't own a reference to — task structs, net devices can vanish; hold the appropriate lock or refcount while you look.

## 7. Execution contexts and kernel threads

Who calls your code decides what it may do:

|Context|Your code runs here when|May sleep?|
|---|---|---|
|process (syscall)|`module_init/exit`, your file ops (`read`/`write`/`ioctl`) — as the *calling* process|yes|
|kernel thread|your `kthread`|yes|
|softirq|timers, network RX/TX callbacks|no|
|hardirq|interrupt handlers|no|
|atomic (any context holding a spinlock / in RCU read-side)|your code, borrowed|no|

A kernel thread is the way to run periodic work:

```c
static int main_thread (void *data)
{
	while ( !kthread_should_stop () ) {
		/* periodic work */
		msleep ( 1000 );            /* legal: this is process context */
	}
	return 0;
}

/* init: */  thread = kthread_run ( main_thread, NULL, "mymod_main" );
/* exit: */  kthread_stop ( thread );
```

`kthread_should_stop()` is the only shutdown protocol: `kthread_stop()` on unload waits until the thread function returns, so a thread that ignores the flag hangs the unload. For less than a dedicated thread, prefer a workqueue or a timer — see [[kernel_timers]].

## 8. Reading kernel state

The subsystems a monitoring or introspection module typically reads, and the API surface of each. All of these are "read kernel state" subsystems — the safe end of kernel programming.

**Processes / scheduler** (`linux/sched.h`, `linux/sched/signal.h`). Every task is a `task_struct`; `for_each_process(task)` walks the global list — hold `rcu_read_lock()` (or `tasklist_lock`) while iterating, because tasks are born and die concurrently. Useful fields: `pid`, `comm`, state (`task_state_to_char`), `mm` for memory.

**Memory management** (`linux/mm.h`, `linux/vmstat.h`, `linux/sysinfo.h`). `si_meminfo(&i)` gives machine-wide totals (`totalram`, `freeram`, times `mem_unit`). Finer granularity: zones (`ZONE_DMA`, `ZONE_DMA32`, `ZONE_NORMAL`, `ZONE_MOVABLE`) and per-zone page counters. Per-process memory: `task->mm` (`get_task_mm` to take a reference).

**Network** (`linux/netdevice.h`, `net/net_namespace.h`). Interfaces are `struct net_device`, per network namespace (`init_net` is the root one). Iterate under RCU, snapshot stats with `dev_get_stats`:

```c
rcu_read_lock ();
for_each_netdev ( &init_net, dev ) {
	dev_get_stats ( dev, &stats );
	/* dev->name, stats.rx_bytes, stats.tx_bytes */
}
rcu_read_unlock ();
```

The write side of this subsystem is device registration — `alloc_netdev` + `register_netdevice` + `net_device_ops`, as in the `dummy` driver above.

**Bus enumeration.** PCI: `for_each_pci_dev(pdev)` with `pci_domain_nr(pdev->bus)`, `PCI_SLOT/PCI_FUNC(pdev->devfn)`. USB: `usb_for_each_dev(data, callback)` with `usb_string()` for product strings and `udev->descriptor` for VID:PID. Both iterate live buses — the callback model on the USB side exists precisely because devices can disconnect mid-walk.

**Time** (`linux/ktime.h`). `ktime_get_boottime()` — nanoseconds since boot, monotonic; `jiffies` for coarse timeouts. Timers and deferred work are covered in [[kernel_timers]].

One warning for all of the above: these are internal APIs. Scheduler and mm fields (`task->vtime`, `task->recent_used_cpu`, ...) move or vanish between kernel releases — code that touches them must be ready to be fixed per kernel version, guarded with `LINUX_VERSION_CODE` if it must span several.

## 9. Common pitfalls

- **`return EFAULT;` instead of `return -EFAULT;`** — errno values are positive constants; kernel convention is negative returns. A positive "error" return from a write handler is read by userspace as "that many bytes written".
- **Global static buffers without locking** — two concurrent readers corrupt each other's output. Use per-open state or `seq_file`, and see [[kernel_synchronization]].
- **Iterating tasks or net devices without `rcu_read_lock()`** — works in testing, corrupts under load, when something is created or destroyed mid-walk.
- **`msleep` under a spinlock or `rcu_read_lock`** — "scheduling while atomic" BUG; plan locking so sleeping calls happen outside critical sections.
- **Hardcoded kernel paths in the Makefile** — pinning a versioned path like `/usr/lib/modules/6.14.6-arch1-1/...` breaks on the next kernel update. `/lib/modules/$(uname -r)/build` only.
- **`Invalid module format` on insmod** — vermagic mismatch: built against different headers than the running kernel. Compare `modinfo mymod.ko | grep vermagic` with `uname -r`.
- **Unload while the interface is open** — without refcounting (`try_module_get` for procfs, `.owner` for file_operations) `rmmod` yanks code out from under an open file. Details in [[procfs]] and [[character_devices]].
- **Exit path not mirroring init** — everything registered in init (proc entries, chrdev, threads, timers, workqueues) must be unregistered in exit, in reverse order, and *before* the state those callbacks touch is freed.
- **Touching version-fragile struct internals** — scheduler fields, mm internals change between releases; there is no stable ABI for modules. Prefer exported accessor functions over direct field access.
- **printk floods** — a kthread printing every second fills dmesg and slows the console; ratelimit or gate behind a module parameter. See [[debugging_kernel]].

## Related

- [[cross_platform_build]] — compiling the kernel and modules for arm64
- [[device_tree]] — how the hardware a driver binds to is described
- [[drivers]] — the platform bus, `probe()` and devres-managed resources
- [[procfs]] — text status and config files in `/proc`
- [[sysfs]] — device-model attributes in `/sys`
- [[character_devices]] — `/dev` nodes, ioctl, poll, mmap
- [[netlink]] — structured messages between kernel and userspace
- [[kernel_synchronization]] — spinlocks, mutexes, atomics, RCU
- [[memory_management]] — allocation contexts and GFP flags inside a module
- [[vfs]] — `file_operations` and pseudo-file modules
- [[kernel_timers]] — timers, hrtimers, workqueues
- [[kernel_ring_buffers]] — `kfifo` queues
- [[tty_subsystem]] — TTY and UART drivers
- [[debugging_kernel]] — ftrace, dynamic debug, KASAN, lockdep
- [[abi]] — vermagic, symbol CRCs and why a module is tied to one kernel
- [[kabi]] — exported symbols, namespaces, module versioning and vendor kABI stablelists
- [[module_loader]] — kernel-side module loading, signature checks, params and unload rules
- [[buildroot_custom_board]] — out-of-tree modules in a board image
