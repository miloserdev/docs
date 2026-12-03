---
aliases:
- MTX synchronization
- MTX semaphore
- MTX sleep wakeup
tags:
  - os
  - mtx
  - synchronization
  - semaphore
  - kernel
  - cheatsheet
---

# MTX synchronization: sleep/wakeup, semaphores and deadlock
> concurrent processes meet in critical sections; MTX starts with sleep/wakeup and builds semaphores, mutexes and deadlock analysis on top

## 1. The problem

Two processes that share data can interleave:

```text
P1: read counter
P2: read counter
P1: counter = counter + 1; write
P2: counter = counter + 1; write
```

Both read the same value and one increment is lost. The shared update must be a **critical section**, and every process must enter it under the same synchronization rule.

MTX uses two levels of mechanism:

- **sleep/wakeup** on an event channel;
- **semaphores** (and semaphore-based mutexes) built on top of sleep/wakeup.

## 2. Sleep and wakeup

The primitive operations are:

- `sleep(event)` — set the current process `SLEEPING` on `event`, call the scheduler;
- `wakeup(event)` — move every process sleeping on `event` to `READY`.

A correct wait loop re-tests the condition:

```c
/* MTX-style pseudocode */
while (condition_is_false) {
	sleep(event);
}
```

The condition must be protected by a lock or by disabling interrupts around the check and the sleep. Otherwise a wakeup can happen between the test and the sleep and be lost. MTX's early uniprocessor kernel can disable interrupts; its multiprocessor version needs an explicit lock or a semaphore.

`sleep` is a scheduling operation, not a busy wait. A sleeping process does not consume the CPU; the scheduler runs something else.

## 3. Semaphores

A semaphore has an integer count and a queue of waiters:

- `P(s)` (wait/down): decrement the count; if it would go negative, sleep on the semaphore queue;
- `V(s)` (signal/up): increment the count; if there are waiters, wake one.

```c
/* MTX-style pseudocode */
void P(Semaphore *s)
{
	disable_interrupts();
	s->value--;
	if (s->value < 0)
		sleep_on(&s->queue);
	enable_interrupts();
}

void V(Semaphore *s)
{
	disable_interrupts();
	s->value++;
	if (s->value <= 0)
		wakeup_one(&s->queue);
	enable_interrupts();
}
```

The decrement and the sleep must be atomic with respect to `V`; otherwise the lost-wakeup problem returns. On a multiprocessor MTX, interrupt disabling alone is not enough across CPUs, so the semaphore operations need a lock or an atomic primitive.

A **binary semaphore** is a mutex: `P` locks, `V` unlocks. A counting semaphore can represent a pool of resources (free buffers, slots in a pipe, available devices).

## 4. Producer and consumer

A bounded buffer is the canonical application:

- `empty` counts free slots; `full` counts filled slots; `mutex` protects the buffer indices;
- the producer does `P(empty); P(mutex); insert; V(mutex); V(full);`
- the consumer does `P(full); P(mutex); remove; V(mutex); V(empty);`

The order matters: take the resource semaphore before the mutex. Reversing them can deadlock when the producer holds the mutex and waits for a free slot while the consumer holds a slot and waits for the mutex.

```mermaid
flowchart LR
  prod["producer"] -->|"P(empty)"| slot["free slot"]
  slot -->|"P(mutex)"| insert["insert item"]
  insert -->|"V(mutex)"| full["V(full)"]
  cons["consumer"] -->|"P(full)"| item["item available"]
  item -->|"P(mutex)"| remove["remove item"]
  remove -->|"V(mutex)"| empty["V(empty)"]
```

## 5. Deadlock

A deadlock needs four conditions:

1. **mutual exclusion** — a resource is held exclusively;
2. **hold and wait** — a process holds one resource and waits for another;
3. **no preemption** — resources are released only voluntarily;
4. **circular wait** — a cycle of processes each waiting for the next.

MTX's chapter 6 discusses prevention (break one condition, for example a global lock order), avoidance (banker's algorithm and safe states), detection and recovery (wait-for graph, abort a victim). Prevention by lock ordering is the common kernel approach; cycle detection is expensive and recovery is hard.

A strict priority scheduler adds **priority inversion**: a low-priority process holds a lock needed by a high-priority process while a medium-priority process runs. Priority inheritance or a priority ceiling is the usual fix; MTX discusses the problem and the trade-offs.

**Livelock** is different: processes keep changing state in response to each other but make no progress. A retry loop that never wins is a livelock; backoff or a queue is a remedy.

## 6. What MTX uses where

- process management uses sleep/wakeup on process events (parent/child, wait channels);
- device drivers use sleep/wakeup or semaphores to wait for I/O completion;
- the shell and user programs use pipes, which are bounded buffers synchronized by sleep/wakeup;
- the SMP chapters replace some uniprocessor assumptions with locks and atomic operations.

The exact primitive changes as the kernel grows; the invariants do not: protect the condition, re-test after waking, and never hold a resource while sleeping unless the protocol requires it.

## 7. Pitfalls

- Sleeping without re-testing the condition; a spurious wakeup or an unrelated event resumes the process early.
- Checking the condition without the lock that `wakeup` uses; the wakeup can be lost.
- Calling `P`/`V` with interrupts enabled on a uniprocessor; another process can interleave the count update.
- Using interrupt disabling as a multiprocessor lock; it does not stop another CPU.
- Acquiring semaphores in different orders on different paths; circular wait.
- Taking the mutex before the resource semaphore in producer/consumer; deadlock under pressure.
- Holding a spinlock while sleeping; the sleeping process may hold a lock the waker needs.
- Forgetting that `V` on a semaphore with waiters should wake one, not all (unless the protocol requires broadcast).
- Treating a livelock as a deadlock and killing the wrong process.

## Sources

- K.C. Wang, *Design and Implementation of the MTX Operating System*, Springer 2015: chapter 6 (concurrent processes, critical sections, sleep/wakeup, semaphores, semaphore locks and mutexes, producer/consumer, deadlock conditions, prevention/avoidance/detection, livelock) and chapter 4 (sleep/wakeup implementation).
- MTX source discussed in the book: process/semaphore modules in the chapter 4-6 kernel versions.
- The pseudocode is an original summary; it is not compiled here.

## Related

- [[mtx_processes]] — the process states and scheduler that sleep/wakeup manipulate
- [[mtx_syscalls]] — how user programs reach synchronization primitives
- [[xv6_locks]] — another teaching kernel's spinlocks, sleep-locks and lost-wakeup rule
- [[kernel_synchronization]] — Linux spinlocks, mutexes, RCU and lock design
- [[processes_scheduling]] — priority inversion and scheduler interactions
