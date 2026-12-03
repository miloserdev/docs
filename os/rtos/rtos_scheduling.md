---
aliases:
- RTOS scheduling
- cooperative and preemptive RTOS
- priority scheduler RTOS
tags:
  - os
  - rtos
  - scheduling
  - priority
  - embedded
  - cheatsheet
---

# RTOS scheduling: cooperative, preemptive and priority policies
> a tick or an explicit yield decides when to switch; the policy decides which READY task runs next and how much time it gets

## 1. Cooperative scheduling

A cooperative RTOS switches only when the running task calls a yield/suspend primitive. The advantages:

- the scheduler is simple and the task sees a stable context between yields;
- no preemption means fewer locks and fewer race windows;
- context switches happen at known points.

The cost is latency: a task that computes for a long time delays every other task. Cooperative scheduling works when every task is written to yield regularly (after each unit of work or around long loops).

A typical loop:

```c
for (;;) {
	do_one_unit_of_work();
	OS_Suspend();          /* give the CPU to the next ready task */
}
```

## 2. Preemptive scheduling

A periodic timer interrupt (SysTick on Cortex-M) gives the RTOS a chance to switch without cooperation. The scheduler:

1. saves the interrupted task's context;
2. decrements its time slice;
3. if the slice expired or a higher-priority task became ready, selects another task;
4. restores the selected context.

Preemption improves response time but requires synchronization: any data shared with an interrupt or another task must be protected, and the scheduler's own queues must be updated atomically.

## 3. Round robin

Round robin treats READY tasks equally:

- a fixed time slice per task (often a small number of ticks);
- the running task goes to the back of the ready queue when its slice expires;
- every task eventually runs.

It is fair and simple, but a compute-bound task and an interactive task get the same share; latency-sensitive work may need a shorter slice or a priority class.

## 4. Priority scheduling

Each task has a priority. The scheduler always runs the highest-priority READY task. This gives deterministic response for critical work, but introduces:

- **starvation** — a continuous stream of high-priority work can prevent low-priority tasks from running;
- **priority inversion** — a low-priority task holds a resource needed by a high-priority task while a medium-priority task runs;
- **unbounded blocking** — a high-priority task may wait behind a long critical section.

Fixes include priority inheritance (the holder temporarily inherits the waiter's priority), priority ceilings, and aging (gradually raising the priority of waiting tasks).

## 5. Multi-level feedback queue

A multi-level feedback queue (MLFQ) uses several ready queues with different priorities and time slices:

- new or interactive tasks start in a high-priority queue with a short slice;
- a task that uses its full slice is demoted to a lower queue with a longer slice;
- a task that blocks and wakes may be promoted back to a high queue.

This approximates "favor interactive, still run compute-bound" without requiring the application to declare a priority. It is more complex to reason about and can be gamed by a task that sleeps just before its slice ends.

```mermaid
flowchart TD
  tick["tick / yield"] --> save["save context, decrement slice"]
  save --> expired{"slice expired?"}
  expired -->|no| ret["return to task"]
  expired -->|yes| demote["demote / rotate in queue"]
  demote --> pick["pick highest-priority READY"]
  pick --> restore["restore context"]
  restore --> ret
```

## 6. A scheduler skeleton

```c
/* RTOS-style sketch */
tcb *pick_next(void)
{
	for (int q = 0; q < NQUEUES; q++) {
		if (ready[q].head)
			return dequeue(&ready[q]);
	}
	return idle_task;
}

void schedule(void)
{
	tcb *next = pick_next();
	if (next == current)
		return;
	tcb *prev = current;
	current = next;
	next->state = TASK_RUNNING;
	context_switch(&prev->sp, next->sp);
}
```

The real implementation must run with the scheduler protected (interrupts disabled or a scheduler lock) and must not switch while a task is inside a critical section that the next task also needs.

## 7. Choosing a policy

| Workload | Reasonable policy |
|---|---|
| small control loop, tasks yield often | cooperative round robin |
| mixed periodic and background work | preemptive priority |
| interactive + compute-bound without explicit priorities | multi-level feedback queue |
| hard deadlines | priority/deadline analysis, not just an RTOS scheduler |

An RTOS scheduler provides the mechanism; the application must still assign priorities and bound critical sections to meet deadlines.

## 8. Pitfalls

- A cooperative task that never yields; the system appears hung.
- A preemptive task that shares data without a critical section; intermittent corruption.
- A high-priority task that blocks on a mutex held by a low-priority task; priority inversion.
- A tick that is too slow for the required response time, or a handler that runs too long.
- Using a scheduler lock while blocking; deadlock.
- Assuming a time slice equals a deadline; the scheduler is not a real-time guarantee by itself.
- Letting a task sleep just before its slice ends to game an MLFQ.
- Forgetting to account for interrupt latency in the deadline budget.

## Sources

- Jonathan W. Valvano, *Embedded Systems: Real-Time Operating Systems for ARM Cortex-M Microcontrollers*, 4th ed. (2017): chapter 4.1 (cooperative scheduler), chapter 4.2 (blocking semaphores and scheduling), chapter 5.2 (priority scheduler, multi-level feedback queue).
- K.C. Wang, *Embedded and Real-Time Operating Systems*, Springer 2017: chapter 5.5 (process scheduling) and chapter 8.10 (EOS process scheduling).
- The scheduler pseudocode is an original summary; it is not compiled here.

## Related

- [[rtos_tasks]] — the TCB and states the scheduler manipulates
- [[rtos_synchronization]] — blocking, semaphores and priority inversion
- [[rtos_interrupts]] — the tick and NVIC priorities that trigger preemption
- [[processes_scheduling]] — Linux EEVDF and scheduler classes
- [[mtx_scheduling]] — a teaching desktop OS's time-slice and priority policies
- [[freertos]] — the 100 Hz tick, priorities and watchdog on ESP-IDF
