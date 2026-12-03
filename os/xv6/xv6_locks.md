---
aliases:
- xv6 locks
- xv6 spinlock
- xv6 sleep wakeup
- lost wakeup
tags:
  - os
  - xv6
  - locking
  - synchronization
  - kernel
  - cheatsheet
---

# xv6 locks: spinlocks, sleep-locks and the lost-wakeup rule
> xv6 has two primitives: a spinlock that disables interrupts while held, and sleep/wakeup that releases a lock while waiting

## 1. Why locking is explicit

xv6 runs on multiprocessors, so two CPUs can touch the same kernel data concurrently. The process table, the buffer cache, the inode cache and device queues are all shared. xv6 makes the lock visible: there is no implicit kernel lock around a system call, and a piece of data is protected only if every access takes the same lock.

The basic rule: identify the invariant, give it a lock, and acquire that lock on every path that reads or writes the protected data.

## 2. Spinlocks

A spinlock is a word that is zero when free and non-zero when held. Acquisition uses an atomic exchange:

```c
/* userspace analogue: C11 atomic test-and-set */
#include <pthread.h>
#include <stdatomic.h>
#include <stdio.h>

static atomic_flag lock = ATOMIC_FLAG_INIT;
static int counter;

static void acquire(void)
{
	while (atomic_flag_test_and_set_explicit(&lock, memory_order_acquire))
		; /* spin */
}

static void release(void)
{
	atomic_flag_clear_explicit(&lock, memory_order_release);
}

static void *worker(void *arg)
{
	(void)arg;
	for (int i = 0; i < 100000; i++) {
		acquire();
		counter++;
		release();
	}
	return NULL;
}

int main(void)
{
	pthread_t a, b;
	pthread_create(&a, NULL, worker, NULL);
	pthread_create(&b, NULL, worker, NULL);
	pthread_join(a, NULL);
	pthread_join(b, NULL);
	printf("counter=%d\n", counter);
	return 0;
}
```

xv6 uses the x86 `xchg` instruction for the same effect. After the exchange succeeds, `acquire` records the CPU and a stack trace for debugging; `release` clears them and the lock.

A spinlock is only safe when the critical section is short and cannot sleep. On a uniprocessor, a spinlock alone is not enough: if the holder is preempted, the other context spins forever. xv6 therefore disables interrupts while a spinlock is held.

`pushcli()` increments a per-CPU nesting count and disables interrupts on the first push; `popcli()` decrements it and re-enables interrupts when the count reaches zero. Every `acquire` calls `pushcli`, every `release` calls `popcli`. Nesting matters: a lock acquired inside another lock's critical section must not re-enable interrupts when released.

## 3. Lock order and deadlock

Two locks acquired in different orders can deadlock:

```text
CPU 0: acquire(A); acquire(B);
CPU 1: acquire(B); acquire(A);
```

xv6 documents a global order for its locks. The process-table lock is a common outer lock; code that needs several locks must take them in the documented order. A spinlock held while waiting for another lock is a red flag.

## 4. Sleep and wakeup

A spinlock cannot be held while waiting for I/O or a condition that another process must change; spinning would burn a CPU and could deadlock. xv6 uses **sleep-locks**:

- `sleep(chan, lk)` requires `lk` to be held by the caller;
- it atomically releases `lk`, marks the process `SLEEPING` on `chan`, and calls the scheduler;
- when `wakeup(chan)` runs, the process becomes `RUNNABLE`;
- `sleep` reacquires `lk` before returning.

The condition must be re-tested in a loop:

```c
/* xv6-style sketch */
acquire(&lk);
while (condition_is_false) {
	sleep(chan, &lk);
}
/* condition is true; lk is held */
release(&lk);
```

Without the lock protecting the condition, this sequence loses a wakeup:

1. the waiter checks the condition and finds it false;
2. the waker changes the condition and calls `wakeup(chan)` before the waiter sleeps;
3. the waiter then sleeps forever, because no one will wake it again.

Holding `lk` across the check and the `sleep` call closes that window. `wakeup` must also take the lock that protects the condition (or otherwise synchronize with the check) so the two sides cannot interleave incorrectly.

```mermaid
sequenceDiagram
  participant waiter
  participant waker
  waiter->>waiter: acquire(lk)
  waiter->>waiter: condition is false
  waker->>waker: acquire(lk), set condition, wakeup(chan)
  waiter->>waiter: sleep(chan, lk): release lk, SLEEPING
  Note over waiter: wakeup already happened -> lost
```

The correct order is: the waker cannot change the condition until the waiter has released `lk` inside `sleep`, and `wakeup` is called while holding the same lock.

`wakeup(chan)` scans the process table and moves every `SLEEPING` process with a matching `chan` to `RUNNABLE`. `wakeup1(chan)` is the same operation for a caller that already holds the process-table lock. Waking all waiters can produce a **thundering herd**; xv6 accepts this for simplicity. Condition variables and semaphores provide one-waiter or counted variants.

## 5. Sleep, kill and partial operations

A sleeping process may be killed while it waits. Some sleep loops check `p->killed` after waking and abandon the operation; others deliberately do not, because the operation is in the middle of a multi-step filesystem update and must finish to leave the disk consistent. The kill is then observed later, on the way back to user mode.

There is also a race between `kill` and `sleep`: the killer may set `p->killed` and call `wakeup` after the victim checked the flag but before it actually slept. The victim then sleeps until the condition changes for another reason. xv6's real-world section discusses stronger designs.

## 6. Pitfalls

- Holding a spinlock across a sleep, a disk wait or an allocation that can sleep.
- Disabling interrupts without matching `pushcli`/`popcli` nesting.
- Acquiring locks in different orders on different paths.
- Sleeping without re-testing the condition in a loop.
- Protecting the condition with one lock but calling `wakeup` without that lock.
- Forgetting that `sleep` releases the caller's lock and reacquires it.
- Using a spinlock when a sleep-lock or semaphore is the right tool.
- Assuming `wakeup` wakes only one process; xv6 wakes all waiters on the channel.

## Sources

- Russ Cox, Frans Kaashoek, Robert Morris, *xv6*, draft 4 Sep 2018: chapter 4 (locking: spinlocks, `acquire`/`release`, `pushcli`/`popcli`, sleep-locks, lost wakeups, deadlock, thundering herd, semaphores) and chapter 5 (sleep/wakeup interaction with the scheduler).
- xv6 source: `spinlock.c`, `proc.c`, `sleeplock.c`.
- The userspace spinlock example was compiled and run with GCC 16.2 and C11 atomics; xv6 uses the equivalent x86 `xchg` primitive.

## Related

- [[xv6_processes]] — the process states that `sleep` and `wakeup` manipulate
- [[xv6_scheduling]] — how a sleeping process yields and how it is resumed
- [[xv6_traps]] — interrupt context and the rule that handlers must not sleep
- [[kernel_synchronization]] — Linux spinlocks, mutexes, RCU and lock design
- [[processes_scheduling]] — the Linux equivalent of sleep/wakeup and runqueues
