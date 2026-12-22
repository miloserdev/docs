---
aliases:
- kernel locking guide
- spinlock vs mutex
- RCU guide
tags:
  - linux
  - kernel
  - locking
  - spinlock
  - mutex
  - rcu
  - atomics
  - cheatsheet
---

# Kernel synchronization
> choosing between spinlocks, mutexes, atomics and RCU — and the context rules behind the choice

## 1. Context decides what is legal

The first question is never "which lock?", it is "who is calling me?". Sleeping is only allowed in process context:

|Context|Entered from|May sleep?|Typical primitives|
|---|---|---|---|
|process|syscall, `module_init/exit`, workqueue, kthread|yes|mutex, `GFP_KERNEL`, `copy_*_user`|
|softirq|timer callback, tasklet, network RX/TX|no|spinlock, `GFP_ATOMIC`|
|hardirq|interrupt handler|no|spinlock, `GFP_ATOMIC`|
|atomic|any code holding a spinlock or with preemption disabled|no|atomics, `spin_lock`|

Useful predicates: `in_interrupt()`, `in_softirq()`, `in_atomic()`, `preempt_count()`, and `might_sleep()` (a debug check that warns when a sleeping call happens in an atomic context). A workqueue callback is process context even though it was scheduled from an IRQ — that is why deferred work is the standard way to escape atomic context.

## 2. Spinlocks

A spinlock is a busy-wait lock: the holder must never sleep, and the critical section must be short. The variants differ only in what they disable on the **local CPU**:

|Pair|Disables|Use when|
|---|---|---|
|`spin_lock` / `spin_unlock`|preemption only|the lock is never taken from IRQ or softirq|
|`spin_lock_bh` / `spin_unlock_bh`|softirqs|shared with timers, tasklets, network RX|
|`spin_lock_irq` / `spin_unlock_irq`|local interrupts|shared with a hardirq, IRQ state already known enabled|
|`spin_lock_irqsave` / `spin_unlock_irqrestore`|local interrupts, saves flags|shared with a hardirq, caller does not know IRQ state|

```c
static DEFINE_SPINLOCK ( stats_lock );
static u64 rx_bytes;

static void account_rx (unsigned int len)
{
	unsigned long flags;

	spin_lock_irqsave ( &stats_lock, flags );
	rx_bytes += len;
	spin_unlock_irqrestore ( &stats_lock, flags );
}
```

`spin_lock_irqsave` is the safe default when the same lock can be taken from an interrupt handler. Plain `spin_lock` in a process-context path that an IRQ can interrupt is a deadlock: the IRQ spins forever on a lock its own CPU already holds.

Rules:

- Never sleep, allocate with `GFP_KERNEL`, call `copy_to_user()`, or take a mutex while holding a spinlock.
- Do not call `spin_lock` recursively on the same lock; it is not recursive.
- `spin_trylock()` returns immediately and is useful in paths that cannot wait; it is not a substitute for correct ordering.
- On `PREEMPT_RT`, `spinlock_t` becomes a sleeping lock and cannot be used in hardirq context; code that must run there uses `raw_spinlock_t`. The API names stay the same, but the context rules tighten.

## 3. Mutexes

A mutex is a sleeping lock for process context. It has an owner, so only the owner may unlock it, and it cannot be used from IRQ or softirq context:

```c
static DEFINE_MUTEX ( config_lock );
static struct config cfg;

static int set_threshold (unsigned int value)
{
	int ret = 0;

	if ( mutex_lock_interruptible ( &config_lock ) )
		return -ERESTARTSYS;

	if ( value > 100 )
		ret = -EINVAL;
	else
		cfg.threshold = value;

	mutex_unlock ( &config_lock );
	return ret;
}
```

- `mutex_lock()` is uninterruptible; `mutex_lock_interruptible()` returns `-EINTR` when a signal arrives and is the right choice for long waits driven by userspace — translate it to `-ERESTARTSYS`, as the example does, so the syscall restarts.
- Recursive locking deadlocks: a mutex is not a counting semaphore. If two objects of the same class need nested locking, use `mutex_lock_nested()` and a documented subclass.
- Mainline mutexes do not provide priority inheritance. On `PREEMPT_RT` they are implemented as priority-inheriting rt-mutexes; do not rely on PI in portable code.
- A mutex may be held across a sleeping call (that is the point), but not across a long userspace copy if another path needs the same data. Copy in/out first, then take the lock.

Use `rw_semaphore` when readers dominate and writers are rare: `down_read()`/`up_read()` allow concurrent readers, `down_write()`/`up_write()` excludes everyone. It sleeps, so it is process-context only.

## 4. Atomics and reference counts

`atomic_t` is for a single integer that must change indivisibly. It is not a lock and it does not make a multi-field invariant atomic:

```c
static atomic_t in_flight = ATOMIC_INIT ( 0 );

if ( atomic_inc_return ( &in_flight ) == 1 )
	/* first user */;

if ( atomic_dec_and_test ( &in_flight ) )
	/* last user */;
```

- `atomic_read()` / `atomic_set()` are single-access reads and writes (`READ_ONCE()` / `WRITE_ONCE()`); `atomic_inc`, `atomic_add_return`, `atomic_cmpxchg`, `atomic_xchg` are the read-modify-write operations.
- For object lifetimes use `refcount_t`, not `atomic_t`: it saturates instead of wrapping, warns on overflow, and refuses to resurrect a zero count.

```c
static refcount_t refs = REFCOUNT_INIT ( 1 );

refcount_inc ( &refs );
if ( refcount_dec_and_test ( &refs ) )
	free_object ();
```

A common race is "check then act": `if (atomic_read(&x) == 0) atomic_set(&x, 1);` is two operations and another CPU can interleave. Use `atomic_cmpxchg()` or a lock.

## 5. RCU: lock-free readers

RCU lets readers traverse a pointer or list without taking a lock, while writers replace the pointer and wait for existing readers to finish. It is ideal for read-mostly data: routing tables, device lists, configuration snapshots.

```c
static struct config __rcu *global_cfg;

/* reader */
rcu_read_lock ();
cfg = rcu_dereference ( global_cfg );
/* use cfg — no sleeping, no blocking */
rcu_read_unlock ();

/* writer: writers are serialized by cfg_mutex */
struct config *old, *new;

old = rcu_dereference_protected ( global_cfg,
				  lockdep_is_held ( &cfg_mutex ) );
new = kmalloc ( sizeof ( *new ), GFP_KERNEL );
if ( !new )
	return -ENOMEM;
*new = *old;                 /* copy and swap: readers never see a partial update */
rcu_assign_pointer ( global_cfg, new );
synchronize_rcu ();          /* wait for pre-existing readers */
kfree ( old );
```

- `rcu_read_lock()` is not a lock: it disables preemption (in the common flavor), does not block writers, and must not be held across a sleep. `might_sleep()` will complain.
- Readers may see either the old or the new object, but never a half-updated one. The writer must not free the old object until `synchronize_rcu()` (or `kfree_rcu()`) has passed.
- `synchronize_rcu()` can sleep; call it from process context. `call_rcu()` defers the callback and is usable from atomic context.
- Use `list_for_each_entry_rcu()` for lists and `rcu_dereference()` for pointer loads; `rcu_assign_pointer()` publishes a new pointer with the required ordering.
- `rcu_replace_pointer()` publishes the new pointer and returns the old one in a single step, so the writer does not have to read it separately.
- If readers need to sleep, use SRCU (`synchronize_srcu()`), not classic RCU.

## 6. Memory barriers and lockless code

On a weakly ordered CPU, two stores can become visible out of order, and a lockless reader can observe them in the wrong sequence. The kernel provides:

|Primitive|Meaning|
|---|---|
|`barrier()`|compiler barrier only; no CPU ordering|
|`READ_ONCE()` / `WRITE_ONCE()`|single access, no tearing, no compiler reordering of that access|
|`smp_mb()`, `smp_rmb()`, `smp_wmb()`|full/read/write memory barrier on SMP|
|`smp_load_acquire()`, `smp_store_release()`|acquire/release pairs for publishing data|

`WRITE_ONCE(data, value); smp_wmb(); WRITE_ONCE(flag, 1);` is the classic publish pattern. Prefer `smp_store_release(&flag, 1)` and `smp_load_acquire(&flag)` when the pairing is clear — they document the intent and work on every architecture. An `atomic_inc()` makes the increment itself indivisible, but do not build a publish protocol out of it: use acquire/release or a barrier so the data write is visible before the flag.

If the algorithm needs more than one barrier, stop and use a lock or RCU. Lockless code is justified only on hot paths with a measured cost.

## 7. Lock design

- **One lock per data structure, one documented order.** If `config_lock` is always taken before `stats_lock`, never take them in the opposite order. ABBA is the most common deadlock.
- **Keep critical sections small.** Copy data into a local buffer under the lock, release it, then format/print/copy to userspace.
- **Do not hold a lock across a call that can sleep** unless it is a mutex and the sleeping is intended. A spinlock plus `copy_to_user()` is a bug even if it "works" in testing.
- **Use lockdep.** `CONFIG_PROVE_LOCKING` catches inversion and context mistakes at runtime; `lockdep_assert_held(&lock)` documents and enforces assumptions. Lockdep overhead is why it is a debug-kernel feature.
- **Prefer per-CPU data over shared data.** `this_cpu_inc()` and `get_cpu()`/`put_cpu()` avoid the lock entirely when the counter is per-CPU.
- **Do not invent a lock hierarchy in a driver.** If a subsystem already serializes your callbacks (many do), adding another lock is how deadlocks are born.

## 8. Pitfalls

- **Plain `spin_lock` in code that an IRQ can interrupt** — the IRQ spins on a lock held by the interrupted context. Use `spin_lock_irqsave`.
- **`spin_lock_bh` when a hardirq also takes the lock** — disabling softirqs does not stop hardirqs. Use `irqsave`.
- **Sleeping under a spinlock** — `msleep`, `mutex_lock`, `kmalloc(GFP_KERNEL)`, and `copy_to_user` all can sleep; the kernel reports "scheduling while atomic".
- **Taking a mutex in a timer, tasklet, or IRQ** — mutexes sleep; those contexts cannot.
- **ABBA deadlock** — two paths acquire the same two locks in opposite order. Lockdep finds it; a documented order prevents it.
- **Recursive `mutex_lock`** — self-deadlock. A mutex is not recursive.
- **`atomic_read()` plus `atomic_set()` as a transaction** — another CPU interleaves. Use `cmpxchg` or a lock.
- **Assuming `atomic_t` orders other memory** — it does not; use acquire/release or a barrier.
- **Sleeping in an RCU read-side section** — classic RCU readers may be preempted but must not block; `synchronize_rcu()` in atomic context is also illegal.
- **Freeing an RCU-protected object immediately** — readers may still hold the old pointer; wait for a grace period or use `kfree_rcu()`.
- **Holding a lock across `copy_to_user()`** — a page fault can sleep and can also recurse into the same path; copy outside the critical section.
- **`spin_unlock` with the wrong variant** — `spin_lock_irqsave` must pair with `spin_unlock_irqrestore`, not `spin_unlock`.

## Related

- [[kernel_modules]] — execution contexts and kernel threads
- [[kernel_ring_buffers]] — the 1P/1C lock-free case
- [[kernel_timers]] — callbacks that run in softirq context
- [[interrupts]] — hardirq/threaded contexts and irqsave locking
- [[memory_management]] — what may allocate under a lock and what may sleep
- [[character_devices]] — locking around file operations
- [[procfs]] — locking around iterators
- [[lockdep_deadlock]] — reading a lockdep splat and fixing the order
- [[debugging_kernel]] — lockdep and KCSAN
- [[futex_abi]] — userspace futex locking, PI futexes and robust futexes
- [[livepatch]] — shadow variables, callbacks and synchronization during live patching
