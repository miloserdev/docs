---
aliases:
- RTOS tasks
- RTOS threads and TCB
- Cortex-M task context
tags:
  - os
  - rtos
  - tasks
  - cortex-m
  - embedded
  - cheatsheet
---

# RTOS tasks: TCBs, stacks and context switches
> a task is a stack plus a saved context; the RTOS keeps a TCB per task and switches contexts from a timer or exception handler

## 1. Threads and tasks

An RTOS multiplexes a CPU among **tasks** (also called threads). Each task has:

- its own stack;
- a saved register context;
- a state (running, ready, blocked, sleeping);
- a priority or scheduling class;
- a Task Control Block (TCB) holding the above plus links for ready/blocked queues.

On Cortex-M the CPU distinguishes **thread mode** from **handler mode**. Exceptions and interrupts execute in handler mode with the main stack pointer; tasks normally run in thread mode with their own stack pointer (PSP on parts that implement it). The hardware stacks part of the context on exception entry; the RTOS saves the rest and switches the stack pointer.

## 2. The TCB

A minimal TCB looks like this:

```c
/* RTOS-style sketch */
typedef enum { TASK_READY, TASK_RUNNING, TASK_BLOCKED, TASK_SLEEPING } task_state;

typedef struct tcb {
	void *sp;              /* saved stack pointer / context */
	task_state state;
	unsigned priority;
	unsigned sleep_ticks;
	struct tcb *next;      /* ready or blocked queue link */
} tcb;
```

Real RTOS TCBs add a task id, a name, an event/mailbox pointer, a time-slice counter, stack bounds and sometimes an MPU region descriptor. The important invariant is that the saved stack pointer points at a complete context: when the scheduler restores it, the task continues exactly where it was suspended.

## 3. States

```mermaid
stateDiagram-v2
  [*] --> READY: create
  READY --> RUNNING: scheduler
  RUNNING --> READY: yield / preempt
  RUNNING --> BLOCKED: wait on semaphore/queue
  BLOCKED --> READY: signal / event
  RUNNING --> SLEEPING: sleep(ticks)
  SLEEPING --> READY: timeout
  RUNNING --> [*]: delete
```

- **READY** — runnable, waiting for the CPU;
- **RUNNING** — on the CPU (one per core);
- **BLOCKED** — waiting for a semaphore, queue, mailbox or event;
- **SLEEPING** — waiting for a timeout; the tick handler decrements the counter.

A task that blocks must not be scheduled until the event it waits for occurs. The scheduler scans or pops from the ready structure; the blocked/sleeping lists are scanned on the corresponding event or tick.

## 4. Creating a task

Static creation reserves a TCB and a stack at compile time; dynamic creation allocates them at run time. Either way the RTOS must:

1. initialize the stack with a synthetic context (entry point, argument, initial status register);
2. set the TCB state to READY and link it into the ready queue;
3. let the scheduler pick it on the next switch.

A common bug is a stack that is too small: the synthetic context plus the task's call depth and interrupt frames must fit. Cortex-M interrupt frames are pushed on the active stack, so an RTOS that runs tasks on PSP must ensure the handler stack (MSP) is separate and large enough.

## 5. Context switching

A context switch saves the running task's callee-saved registers and stack pointer, then restores another task's. On Cortex-M the sequence is usually:

1. a timer or software exception fires;
2. the hardware stacks the caller-saved context on the current task stack;
3. the handler saves the remaining registers and the stack pointer in the TCB;
4. the scheduler selects the next task;
5. the handler loads the next stack pointer, restores registers, and returns from the exception;
6. the hardware unstacks the caller-saved context and resumes the task.

Many Cortex-M RTOSes perform the switch in a dedicated **PendSV** handler so that a higher-priority interrupt can preempt the switch itself. The exact vector is implementation detail; the invariant is that the switch happens in handler mode and is atomic with respect to the scheduler's ready/blocked queues.

## 6. Main thread and event threads

Valvano distinguishes a **main thread** (the background loop) from **event threads** (short tasks triggered by events). Event threads can run at higher priority than the main thread, which gives a simple way to meet latency requirements without a full priority scheduler.

The design trade-off:

- a main thread plus interrupts is simple, but long main-loop work delays events;
- event threads with priorities improve response, but add preemption and synchronization complexity;
- a full RTOS adds blocking primitives and a scheduler, at the cost of RAM, flash and analysis effort.

## 7. Pitfalls

- Stack overflow: the TCB context, call frames and interrupt frames must fit.
- Forgetting to save/restore a register that the ABI expects to survive; the task resumes with corrupted state.
- Switching contexts with interrupts enabled in a way that lets a higher-priority handler corrupt the scheduler queues.
- Blocking in an interrupt handler; handlers should signal a task, not sleep.
- Using a task's stack for handler mode when the hardware expects the main stack (or the reverse).
- Creating a task with a priority that starves lower-priority work.
- Freeing a TCB or stack while the task is still linked in a queue.
- Assuming a context switch is free; it costs cycles and cache/TLB effects.

## Sources

- Jonathan W. Valvano, *Embedded Systems: Real-Time Operating Systems for ARM Cortex-M Microcontrollers*, 4th ed. (2017): chapter 1.3 (Cortex-M registers, stack, modes), chapter 3.1/3.3 (RTOS introduction, thread states, TCB, creation, switching).
- K.C. Wang, *Embedded and Real-Time Operating Systems*, Springer 2017: chapter 5.1–5.4 (multitasking, process concept, context switch, dynamic processes).
- The TCB and state pseudocode is an original summary; it is not compiled here.

## Related

- [[rtos_scheduling]] — how the RTOS chooses among READY tasks
- [[rtos_synchronization]] — blocking, semaphores and priority inversion
- [[rtos_interrupts]] — the exception entry that performs the switch
- [[mtx_processes]] — a desktop-style process model for comparison
- [[processes_scheduling]] — Linux task_struct and scheduler classes
- [[freertos]] — ESP-IDF tasks: stacks in bytes, priorities and core pinning
