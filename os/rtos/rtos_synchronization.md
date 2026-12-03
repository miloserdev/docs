---
aliases:
- RTOS synchronization
- RTOS semaphore
- RTOS mutex priority inversion
tags:
  - os
  - rtos
  - synchronization
  - semaphore
  - embedded
  - cheatsheet
---

# RTOS synchronization: critical sections, semaphores and priority inversion
> interrupts are the cheapest critical section, semaphores are the blocking primitive, and priority inversion is the price of a preemptive priority scheduler

## 1. Critical sections

A critical section is code that must not interleave with another execution context. On a single-core Cortex-M the cheapest protection is to mask interrupts:

```c
/* Cortex-M-style sketch */
uint32_t primask = __get_PRIMASK();
__disable_irq();

/* short, bounded update of shared state */

__set_PRIMASK(primask);
```

Rules:

- keep the section **short**; interrupt latency is the cost;
- do not call a function that may block inside it;
- save and restore the previous mask, not a hard-coded "enable";
- do not use interrupt masking as a lock across tasks that can block; use a semaphore for that.

On a multiprocessor Cortex-A/MPCore system, masking interrupts on one CPU is not enough; the kernel needs spinlocks or atomics as well.

## 2. Semaphores

A counting semaphore has a count and a wait queue:

- `wait`/`P` — decrement; if the result is negative, block the task on the semaphore queue;
- `signal`/`V` — increment; if waiters exist, wake one (or all, for a broadcast).

A **binary semaphore** is a mutex: count 1, wait locks, signal unlocks. A counting semaphore represents a pool of resources (buffers, slots, events).

```c
/* RTOS-style sketch */
void sem_wait(sem *s)
{
	disable_interrupts();
	if (--s->count < 0)
		block_current(s);
	enable_interrupts();
}

void sem_signal(sem *s)
{
	disable_interrupts();
	if (++s->count <= 0)
		wake_one(s);
	enable_interrupts();
}
```

The decrement and the block must be atomic with respect to signal; otherwise a signal between the decrement and the block is lost. The RTOS typically disables interrupts or takes a short scheduler lock around the count/queue update.

## 3. Producer and consumer

A bounded FIFO queue is the canonical RTOS synchronization problem:

- `empty` counts free slots;
- `full` counts queued items;
- `mutex` protects the head/tail indices.

Producer: `wait(empty); wait(mutex); put(); signal(mutex); signal(full);`
Consumer: `wait(full); wait(mutex); get(); signal(mutex); signal(empty);`

The order matters: take the resource semaphore before the mutex. Reversing it can deadlock when the producer holds the mutex and waits for a free slot while the consumer holds a slot and waits for the mutex.

```mermaid
flowchart LR
  p["producer"] -->|"wait(empty)"| e["free slot"]
  e -->|"wait(mutex)"| put["put item"]
  put -->|"signal(mutex)"| f["signal(full)"]
  c["consumer"] -->|"wait(full)"| i["item"]
  i -->|"wait(mutex)"| get["get item"]
  get -->|"signal(mutex)"| s["signal(empty)"]
```

## 4. Mailboxes and rendezvous

A mailbox is a one-slot queue with a semaphore: a producer writes a value and signals; a consumer waits and reads. It is a lightweight way to pass an event or a pointer between tasks or from an ISR to a task.

A **rendezvous** makes two tasks meet at a point: each signals the other and waits for the peer's signal. It is useful for phase-locked producer/consumer pairs, but a missing partner blocks forever unless a timeout is used.

## 5. Priority inversion

With a preemptive priority scheduler, a high-priority task can wait for a mutex held by a low-priority task while a medium-priority task runs. The high-priority task is effectively running at the low task's priority.

Fixes:

- **priority inheritance** — the holder temporarily inherits the highest waiter's priority until it releases the mutex;
- **priority ceiling** — the holder runs at the ceiling of all tasks that may use the mutex;
- **disable preemption around the critical section** — simple but hurts latency for unrelated tasks.

An RTOS mutex is not just a binary semaphore when priority inheritance is required; the implementation must track the owner and the waiters.

## 6. Interrupt-to-task signaling

An ISR should not block. The usual pattern is:

1. the ISR captures the event (a byte, a pointer, a counter);
2. it signals a semaphore or posts to a queue;
3. a task waits on the primitive and does the slow work in task context.

Some RTOS APIs distinguish "signal from ISR" from "signal from task" because the ISR variant must not block and may need a different critical-section strategy.

## 7. Pitfalls

- Holding interrupts disabled while waiting for a resource; the system deadlocks or loses interrupts.
- Using a binary semaphore as a mutex without owner tracking; priority inheritance is impossible.
- Reversing the resource/mutex acquisition order in producer/consumer.
- Signaling a semaphore from an ISR with a task-only API that may block.
- Forgetting to re-test the condition after a wakeup (spurious or unrelated wakeups).
- Calling a blocking function inside a critical section.
- Assuming a mutex prevents all races; data shared with an ISR still needs interrupt protection.
- Ignoring priority inversion in a system with mixed priorities; the deadline failure appears intermittent.

## Sources

- Jonathan W. Valvano, *Embedded Systems: Real-Time Operating Systems for ARM Cortex-M Microcontrollers*, 4th ed. (2017): chapter 3.4–3.5 (semaphores, thread synchronization, mailbox), chapter 4.2–4.4 (blocking semaphores, producer/consumer, rendezvous, sleeping), chapter 2.2 (critical sections and NVIC).
- K.C. Wang, *Embedded and Real-Time Operating Systems*, Springer 2017: chapter 5.6–5.12 (process synchronization, semaphores, high-level constructs, process communication).
- The semaphore/queue pseudocode is an original summary; it is not compiled here.

## Related

- [[rtos_tasks]] — the task states and TCB queues used by blocking
- [[rtos_scheduling]] — preemption and the priority inversion problem
- [[rtos_interrupts]] — critical sections, NVIC priorities and ISR rules
- [[mtx_synchronization]] — a desktop teaching kernel's semaphores and deadlock analysis
- [[kernel_synchronization]] — Linux spinlocks, mutexes, RCU and priority inheritance
- [[freertos]] — mutex priority inheritance and ISR signaling in practice
