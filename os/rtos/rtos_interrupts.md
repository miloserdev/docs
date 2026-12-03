---
aliases:
- RTOS interrupts
- Cortex-M NVIC
- embedded interrupt handling
tags:
  - os
  - rtos
  - interrupts
  - cortex-m
  - nvic
  - cheatsheet
---

# RTOS interrupts: NVIC, priorities and ISR rules
> the NVIC turns device events into exceptions; handlers must be short, must not block, and must hand work to tasks through queues or semaphores

## 1. The Cortex-M exception model

Cortex-M cores use a **Nested Vectored Interrupt Controller (NVIC)**:

- every interrupt has a vector in the vector table;
- a priority register controls its preemption level;
- a pending register records requests that arrived while masked;
- the CPU enters **handler mode** on an exception and returns to **thread mode** on exception return.

Lower numeric priority values are more urgent. The NVIC can nest a higher-priority interrupt inside a lower-priority handler, which is why an ISR must not assume it runs to completion without being preempted by a more urgent source.

```mermaid
flowchart LR
  dev["peripheral event"] --> nvic["NVIC pending/priority"]
  nvic --> cpu["CPU exception entry"]
  cpu --> isr["ISR (handler mode)"]
  isr --> signal["signal task/queue"]
  signal --> ret["exception return"]
  ret --> task["scheduler resumes a task"]
```

## 2. Enabling and prioritizing an interrupt

CMSIS exposes the NVIC operations:

```c
/* CMSIS-style sketch, not compiled here */
NVIC_SetPriority(IRQn, 2);      /* lower number = higher urgency */
NVIC_EnableIRQ(IRQn);

void IRQn_Handler(void)
{
	/* read/clear the peripheral source */
	/* post an event to a task */
}
```

The handler name must match the vector table entry; a missing or misnamed handler jumps to the default handler and the device appears dead.

## 3. What an ISR may do

An ISR runs with interrupts possibly masked at its priority level and on the active stack (MSP in handler mode, or a task stack depending on the RTOS configuration). It should:

- read/clear the device source so the interrupt does not fire again;
- do a small amount of time-critical work;
- signal a task through a semaphore, queue or mailbox;
- return.

It must **not**:

- block on a semaphore or sleep;
- call a non-reentrant function shared with a task without protection;
- run a long computation;
- assume it cannot be preempted by a higher-priority interrupt.

The usual split is "top half in the ISR, bottom half in a task": the ISR captures the event, the task does the slow processing.

## 4. Critical sections

A critical section protects shared data against both tasks and interrupts. On a single-core Cortex-M the cheapest tool is `PRIMASK`:

```c
uint32_t primask = __get_PRIMASK();
__disable_irq();
/* short shared update */
__set_PRIMASK(primask);
```

`BASEPRI` masks only interrupts below a chosen priority, which can keep a high-priority real-time source enabled while protecting against lower-priority ones. The choice depends on the latency budget:

- `PRIMASK` — simplest, blocks all maskable interrupts;
- `BASEPRI` — blocks only lower-priority interrupts, preserves high-priority latency;
- a scheduler lock — protects RTOS queues without masking unrelated interrupts.

Keep every critical section bounded; measure the worst-case latency it adds.

## 5. SysTick and the scheduler

The SysTick timer is a common RTOS tick source. On each tick the handler:

- increments the system time;
- decrements the running task's slice and sleep counters;
- wakes tasks whose timeout expired;
- sets a switch-pending flag or performs the context switch.

The tick handler itself must be short. If the RTOS switches context in the tick handler, the switch must be atomic with respect to the scheduler queues; many Cortex-M RTOSes defer the actual switch to a lower-priority exception (PendSV) so a high-priority interrupt can still preempt.

## 6. Interrupt priority versus task priority

Two different priority spaces coexist:

- **NVIC priority** decides which ISR preempts which;
- **RTOS task priority** decides which task the scheduler runs.

A high-priority task does not preempt an ISR; the ISR runs first. The RTOS must therefore bound ISR execution time and hand work to tasks. Conversely, an ISR that signals a high-priority task causes a switch only when the interrupt returns to thread mode and the scheduler runs.

## 7. Pitfalls

- Blocking or sleeping inside an ISR; the handler never returns or the scheduler deadlocks.
- Forgetting to clear the peripheral interrupt source; the ISR re-enters forever.
- A long ISR delaying every lower-priority interrupt and the tick.
- Using a task-only semaphore API from an ISR; it may block or corrupt the queue.
- Assuming a critical section masks all interrupts; `BASEPRI` deliberately does not mask higher priorities.
- Mishandling priority grouping or vector table relocation; the wrong handler runs.
- A stack overflow in handler mode; the MSP must have enough room for nested exceptions.
- Relying on interrupt order rather than priority; the NVIC decides.

## Sources

- Jonathan W. Valvano, *Embedded Systems: Real-Time Operating Systems for ARM Cortex-M Microcontrollers*, 4th ed. (2017): chapter 2.2 (NVIC, SysTick, periodic interrupts, critical sections, software interrupts).
- K.C. Wang, *Embedded and Real-Time Operating Systems*, Springer 2017: chapter 3 (ARM exceptions, interrupt processing, timer/keyboard/UART drivers, vectored and nested interrupts).
- Arm Cortex-M NVIC documentation for priority grouping, pending/enable registers and exception entry/return.
- The CMSIS snippet is a sketch; it is not compiled here.

## Related

- [[rtos_tasks]] — the thread/handler modes and stacks an ISR interacts with
- [[rtos_scheduling]] — the tick and the switch decision after an interrupt
- [[rtos_synchronization]] — ISR-to-task signaling and critical sections
- [[interrupts]] — Linux genirq and threaded interrupt handlers
- [[xv6_traps]] — a different teaching kernel's interrupt/trap path
- [[freertos]] — `FromISR` calls, `portYIELD_FROM_ISR` and the task watchdog
