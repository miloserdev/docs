---
aliases:
- lockdep example
- deadlock detection
- ABBA deadlock
tags:
  - linux
  - kernel
  - lockdep
  - locking
  - deadlock
  - example
---

# Finding a deadlock with lockdep
> a module that builds an ABBA cycle on purpose, the report it produces, and the three ways to fix the ordering

## 1. What the example builds

A module `abba_demo` that acquires two mutexes in one order, releases them, then acquires them in the opposite order. Nothing deadlocks — it is a single thread and the locks are never held at the same time on two CPUs — but lockdep records the dependency `lock_a -> lock_b`, then sees `lock_b -> lock_a` and reports a **possible** circular locking dependency.

```bash
sudo insmod abba_demo.ko
sudo dmesg | tail -n 45
sudo rmmod abba_demo
```

The module loads successfully and can be unloaded; the report is the whole point. This is the practical companion to [[kernel_synchronization]], which covers the primitives and the memory-ordering rules.

## 2. The module

```c
// SPDX-License-Identifier: GPL-2.0
#include <linux/module.h>
#include <linux/mutex.h>

static DEFINE_MUTEX ( lock_a );
static DEFINE_MUTEX ( lock_b );

static int __init abba_init ( void )
{
	pr_info ( "abba: establishing lock_a -> lock_b\n" );
	mutex_lock ( &lock_a );
	mutex_lock ( &lock_b );
	mutex_unlock ( &lock_b );
	mutex_unlock ( &lock_a );

	pr_info ( "abba: establishing lock_b -> lock_a, expect a splat\n" );
	mutex_lock ( &lock_b );
	mutex_lock ( &lock_a );	/* lockdep reports here */
	mutex_unlock ( &lock_a );
	mutex_unlock ( &lock_b );

	pr_info ( "abba: survived, no runtime deadlock occurred\n" );
	return 0;
}

static void __exit abba_exit ( void )
{
}

module_init ( abba_init );
module_exit ( abba_exit );
MODULE_LICENSE ( "GPL" );
MODULE_DESCRIPTION ( "lockdep ABBA demo" );
```

Why this is enough: lockdep does not watch for a hang. It maintains a graph of lock **classes** and the order in which they were ever acquired while held. A task that takes `b` while holding `a` adds the edge `a -> b`. The second block adds `b -> a`; the graph now has a cycle, and the validator prints a report at the moment the second edge is created.

The `mutex_lock ( &lock_a )` in the second block succeeds: `lock_a` is free, so there is no deadlock and no hang. That is exactly the property that makes this example safe to run — and the property that confuses people reading their first lockdep report.

## 3. The report

The shape of the output (addresses, PIDs, and line numbers differ on every boot; the field names are stable, the exact layout varies with the kernel version):

```
=====================================================
WARNING: possible circular locking dependency detected
6.12.0 #1 Not tainted
-----------------------------------------------------
insmod/4831 is trying to acquire lock:
ffffffff8a2b1c40 (&lock_a){+.+.}-{3:3}, at: abba_init+0x3e/0x90 [abba_demo]

but task is already holding lock:
ffffffff8a2b1c80 (&lock_b){+.+.}-{3:3}, at: abba_init+0x2c/0x90 [abba_demo]

which lock already depends on the new lock.

the existing dependency chain (in reverse order) is:

-> #1 (&lock_b){+.+.}-{3:3}:
       __mutex_lock+0x7c/0x8b0
       abba_init+0x1e/0x90 [abba_demo]
       do_one_initcall+0x58/0x2b0
       do_init_module+0x60/0x240

-> #0 (&lock_a){+.+.}-{3:3}:
       __mutex_lock+0x7c/0x8b0
       abba_init+0x3e/0x90 [abba_demo]
       do_one_initcall+0x58/0x2b0

other info that might help us debug this:

 Possible unsafe locking scenario:

       CPU0
       ----
  lock(&lock_a);
  lock(&lock_b);

 *** DEADLOCK ***

1 lock held by insmod/4831:
 #0: ffffffff8a2b1c80 (&lock_b){+.+.}-{3:3}, at: abba_init+0x2c/0x90 [abba_demo]

stack backtrace:
CPU: 0 UID: 0 PID: 4831 Comm: insmod Not tainted 6.12.0 #1
Call Trace:
 <TASK>
 dump_stack_lvl+0x5d/0x80
 print_circular_bug+0x2a1/0x3a0
 ...
```

Reading it from the top:

| Fragment | Meaning |
| --- | --- |
| `is trying to acquire lock` | the acquisition that closes the cycle |
| `but task is already holding lock` | the lock held at that moment |
| `which lock already depends on the new lock` | the graph already contains the reverse edge |
| `the existing dependency chain (in reverse order)` | `#1` is the older edge `lock_a -> lock_b`, `#0` is the new acquisition |
| `Possible unsafe locking scenario` | the minimal interleaving that would deadlock, synthesized from the chain; with a single-task cycle it may show one column or two depending on the version |
| `1 lock held by` | the current held-lock stack, useful to see the exact call path |
| `stack backtrace` | where the report was triggered |

`*** DEADLOCK ***` means "this cycle is reachable", not "a deadlock happened".

The `{+.+.}` string is lockdep's usage state for the class: four characters for hardirq usage, hardirq read, softirq usage, softirq read. `+` means "acquired with interrupts enabled and never in that interrupt context"; `.` means "acquired with interrupts disabled, not in that context"; `-` means "ever acquired in that context"; `?` means "in that context with interrupts enabled". The full table is in the design document.

The last block matters more than it looks: the current task holds only `lock_b` and the dependency chain is what makes the acquisition unsafe. If you fix the code and the scenario disappears, the report goes away; if you only make the second acquisition a trylock, the scenario may remain.

## 4. Reproducing it after a fix

Lockdep disables itself after the first report: `debug_locks` goes to 0, and later suspicious acquisitions are not validated until reboot. This is by design — the first report is the one with the least noise — but it means the test loop is "fix, reboot, load the module again".

Check that the validator is compiled in and active:

```bash
grep PROVE_LOCKING /boot/config-$(uname -r)
grep "lock-classes" /proc/lockdep_stats
```

`CONFIG_PROVE_LOCKING=y` is the switch; it selects `CONFIG_LOCKDEP` and `CONFIG_DEBUG_LOCK_ALLOC`. `CONFIG_LOCK_STAT` adds contention statistics but is not needed for this report. Debug kernels from distributions usually enable all of it; a production config usually has none of it.

The cost is real: every `mutex_lock()`, `spin_lock()`, and `rcu_read_lock()` goes through the validator, and the kernel keeps a graph of every class and every observed ordering. That is why it is a debug feature, not a deployment option.

## 5. Fix 1: a global lock order

The normal fix is a rule: `lock_a` is always taken before `lock_b`. Make the rule explicit in the code and enforce it with an assertion:

```c
/*
 * Lock ordering: lock_a -> lock_b. Never take lock_a while holding lock_b.
 */
static void update_both ( void )
{
	mutex_lock ( &lock_a );
	lockdep_assert_held ( &lock_a );

	mutex_lock ( &lock_b );
	lockdep_assert_held ( &lock_b );

	/* ... */
	mutex_unlock ( &lock_b );
	mutex_unlock ( &lock_a );
}
```

`lockdep_assert_held()` compiles to nothing without lockdep and to a splat with it, so the rule is checked in every debug build, not just in the function where it was written.

The hard part is not the fix, it is the audit: every site that takes either lock, including error paths and workqueue callbacks, must follow the same order. Lockdep helps here too: after the first splat is fixed, reboot and rerun the workload; a second ordering violation produces a new report.

## 6. Fix 2: nested subclasses for legitimate nesting

Sometimes the same lock class is legitimately taken at two different levels. The classic case is a tree or a stack of objects: a directory lock, then the parent directory lock; both are `struct inode` locks, so to lockdep they are the same class, and `child -> parent` looks like a self-deadlock.

The answer is a subclass:

```c
mutex_lock ( &child->lock );
mutex_lock_nested ( &parent->lock, SINGLE_DEPTH_NESTING );
```

`mutex_lock_nested()` tells lockdep "this is a different level of the same class". Use it only when the nesting is genuinely acyclic. The same mechanism exists for `spin_lock_nested()`, `down_read_nested()`, and friends, with `SINGLE_DEPTH_NESTING` / `DOUBLE_DEPTH_NESTING` or a driver-defined subclass.

A related problem: two **different** objects of the same type share one lock class, so locking `obj1->lock` while holding `obj2->lock` is flagged even though the objects are unrelated. Give each instance its own class:

```c
struct my_obj {
	struct mutex lock;
	struct lock_class_key lock_key;
};

static void my_obj_init ( struct my_obj *obj )
{
	mutex_init ( &obj->lock );
	lockdep_set_class ( &obj->lock, &obj->lock_key );
}
```

Now `obj1` and `obj2` are separate classes and the false dependency disappears. If the key is dynamically allocated, `lockdep_register_key()` / `lockdep_unregister_key()` manage its lifetime; a key embedded in the object follows the object.

## 7. Fix 3: trylock, carefully

`mutex_trylock()` avoids the deadlock in the specific interleaving where the other side holds the lock, but it is not a universal fix:

```c
mutex_lock ( &lock_a );
if ( !mutex_trylock ( &lock_b ) ) {
	mutex_unlock ( &lock_a );
	/* back off and retry the whole operation */
	return -EAGAIN;
}
```

Two things to check before using it:

- The caller must be able to unwind cleanly when the trylock fails; if it cannot, the trylock only converts a deadlock into a livelock or a lost request.
- Lockdep still records the dependency edge. If the reverse order exists elsewhere without a trylock, the cycle remains and so does the report. A trylock on one side is a safe *runtime* strategy for the specific interleaving, not a license to ignore the ordering graph.

In the demo module, replacing the second `mutex_lock ( &lock_a )` with `mutex_trylock ( &lock_a )` still produces a report in most kernels: the trylock succeeds (`lock_a` is free), and a successful trylock creates the same graph edge. A *failed* trylock creates no edge and no deadlock in that interleaving — but the reverse ordering elsewhere in the driver is still a bug.

## 8. What lockdep does not see

- **Paths that never ran.** Lockdep only knows about acquisitions that happened since boot. A code path behind a rare error or an unplugged device is invisible until it runs.
- **Lock-free code.** Atomics, RCU, and `smp_load_acquire()` are outside its model. A data race is not a lock-order problem.
- **Hardware and firmware.** A DMA engine or a firmware mailbox can violate mutual exclusion without any kernel lock.
- **Sleeping in atomic context.** That is reported by `CONFIG_DEBUG_ATOMIC_SLEEP`, not lockdep.
- **The first report only.** After `debug_locks` is off, everything else is silent until reboot.

## Pitfalls

- **Reading `*** DEADLOCK ***` as "it happened".** The report is about a cycle in the class graph; the demo proves that the cycle can exist with no hang at all.
- **Fixing the symptom at one call site.** The reverse edge is somewhere else; `grep` for both lock names and audit every path, including `->release`, workqueues, and notifiers.
- **Using `mutex_lock_nested()` to silence a real bug.** Subclasses are for provably acyclic nesting, not for making a report go away.
- **Assuming two instances share the order.** They share the class; `lockdep_set_class()` is how you tell lockdep they are independent.
- **Expecting a second report without a reboot.** `debug_locks` is global and stays off after the first splat.
- **Enabling `CONFIG_PROVE_LOCKING` in production.** The graph and the per-acquisition checks cost CPU and memory; keep it in debug kernels and CI.
- **Leaking a dynamic lock key.** A key allocated with `kmalloc()` must be unregistered before the memory is freed, or the class points at freed memory.

## Related

- [[kernel_synchronization]] — mutexes, spinlocks, memory barriers, and when lockdep is the right tool
- [[kfifo_threads]] — a producer/consumer module whose locks can be checked with the same technique
- [[debugging_kernel]] — reading the backtrace part of the report and going from address to source line
- [[panic_diagnosis]] — what to do when the deadlock is real and the machine hangs or panics
- [[kernel_modules]] — building and loading the demo module

## Sources

- [Lock dependency validator design](https://docs.kernel.org/locking/lockdep-design.html) — the class/dependency model, the `{+.+.}` usage bits, `/proc/lockdep` and `/proc/lockdep_stats`
- [`kernel/locking/lockdep.c`](https://elixir.bootlin.com/linux/v6.12/source/kernel/locking/lockdep.c) — `print_circular_bug()`, the report format, and `debug_locks_off()`
- [`include/linux/lockdep.h`](https://elixir.bootlin.com/linux/v6.12/source/include/linux/lockdep.h) — `lockdep_assert_held()`, `lockdep_set_class()`, `lockdep_register_key()`
- [`Documentation/locking/lockstat.rst`](https://docs.kernel.org/locking/lockstat.html) — contention statistics, the other half of lock debugging
