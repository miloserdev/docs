---
aliases:
- MTX scheduler
- MTX time slice
- MTX process priority
tags:
  - os
  - mtx
  - scheduling
  - priority
  - x86
  - cheatsheet
---

# MTX scheduling: time slices, fixed priority and dynamic priority
> the timer tick decrements a quantum, kernel mode is never preempted, and the kernel chooses the highest-priority ready process when returning to user mode

## 1. Goals

MTX orders its scheduling goals as:

1. fast response for interactive processes;
2. fairness for non-interactive processes;
3. resource utilization as a secondary objective.

The book demonstrates three schedulers, each a small variation on the same machinery:

- **MTX8.sch1** — equal time slice for every process;
- **MTX8.sch2** — fixed priority for kernel-mode wakeups plus a time slice;
- **MTX8.sch3** — dynamic priority derived from CPU usage plus a time slice.

## 2. The timer and the quantum

The 8253 timer raises IRQ0 at roughly 60 Hz. Each tick:

- increments the system tick counter;
- decrements the running process's remaining quantum;
- recomputes dynamic priorities at the configured interval;
- sets a switch flag when the running process should be replaced.

A time slice of 6–10 ticks is common in the book's examples; a longer quantum improves throughput but hurts interactive response.

## 3. Kernel mode is not preempted

A process runs in user mode (Umode) or kernel mode (Kmode). MTX deliberately does **not** preempt a process executing in Kmode. A system call or interrupt handler runs to a safe point, then the kernel decides whether to switch on the way back to Umode.

This simplifies the kernel: it does not need to make every internal data structure safe against arbitrary preemption. The cost is latency: a long kernel operation delays other processes until it returns to user mode.

```mermaid
flowchart TD
  tick["timer tick"] --> dec["decrement quantum / update CPU_time"]
  dec --> expired{"quantum expired or higher-priority ready?"}
  expired -->|yes| flag["set switch flag"]
  expired -->|no| ret["return"]
  flag --> exit["on exit from Kmode"]
  exit --> pick["pick highest-priority READY"]
  pick --> sw["tswitch"]
```

## 4. The three policies

### 4.1 Equal time slice

Every process has the same priority and a fixed slice of 6–10 ticks. When the slice expires, the process is marked ready and another runnable process is chosen. This is simple and fair, but a compute-bound process can delay an interactive one by a full quantum.

### 4.2 Fixed priority and time slice

All user-mode processes run at priority 128. When a blocked process is woken inside the kernel, it is temporarily assigned priority 256. On returning to user mode it drops back to 128, and the kernel switches if a 256-priority process is ready.

This is the key trick: a process woken by an interrupt — the shell waiting for keyboard input, for example — runs immediately when the current process next leaves kernel mode, rather than waiting for the full quantum. Kernel-mode work still has no time limit.

### 4.3 Dynamic priority and time slice

Each process has a `CPU_time` usage field. When selected, it gets a base priority of 128 and `CPU_time = 0`. Each tick increments `CPU_time` up to 127. Every 20 ticks (or a value no larger than the quantum), priorities are recomputed:

```text
Umode priority = 128 - CPU_time
Kmode wakeup priority = 256 - CPU_time
```

A process that has consumed a lot of CPU drops in priority; a process that has been sleeping keeps a high priority. This favors interactive and I/O-bound processes while still giving compute-bound processes a share.

The kernel only switches when the running process exits Kmode. A higher-priority woken process sets the switch flag; the actual `tswitch` happens at the Umode boundary.

## 5. Selecting the next process

The scheduler scans the ready queue for the highest priority. Ties can be broken by queue order; the book's examples use a simple ready queue and a priority comparison.

```c
/* MTX-style sketch */
PROC *pick_next(void)
{
	PROC *best = 0;
	for (PROC *p = ready_queue; p; p = p->next) {
		if (!best || p->priority > best->priority)
			best = p;
	}
	return best;
}

void on_timer_tick(void)
{
	running->quantum--;
	if (running->quantum <= 0) {
		running->quantum = QUANTUM;
		running->priority = recompute_priority(running);
		need_switch = 1;
	}
	/* wake sleepers whose timeout expired, then return */
}
```

The exact queue structure varies by chapter; the invariant is that a READY process with the highest effective priority is the one selected when a switch is allowed.

## 6. Comparison with Unix and Linux

The book contrasts MTX with Unix and Linux:

- **Unix** gives user-mode processes dynamic priorities and quanta, but kernel-mode execution has no time limit; woken kernel sleepers get a high fixed priority.
- **Linux** (at the time of the book) separates real-time and conventional processes and uses epochs and dynamic priorities; it does not mark kernel mode as unpreemptible in the same way.
- **MTX** keeps the kernel-mode/Umode distinction and demonstrates three simple policies rather than a production scheduler.

Modern Linux has moved further (EEVDF since 6.6); see [[processes_scheduling]].

## 7. Pitfalls

- Preempting a process inside Kmode without making the kernel re-entrant; MTX avoids this by switching only at the Umode boundary.
- Forgetting to reset the quantum when a process is selected; it would be preempted immediately.
- Recomputing dynamic priorities too often (overhead) or too rarely (stale priorities).
- Using a strict priority policy without aging; low-priority processes starve.
- Letting a process keep a high priority after consuming CPU; interactive response degrades.
- Waking a sleeper but not setting the switch flag; it waits until the next tick or the next voluntary yield.
- Assuming the timer frequency is exact; the 8253 divisor and the platform clock determine the real tick rate.

## Sources

- K.C. Wang, *Design and Implementation of the MTX Operating System*, Springer 2015: chapter 8.4–8.10 (timer, time slice, process switch, scheduling goals and the MTX8.sch1/sch2/sch3 policies), chapter 4 (priority-based process scheduling in the early kernel).
- MTX source discussed in the book: the `MTX8.sch*` sample kernels and their timer/scheduler modules.
- The pseudocode is an original summary; it is not compiled here.

## Related

- [[mtx_processes]] — the PROC status and ready queue the scheduler scans
- [[mtx_interrupts]] — the timer tick that drives quanta and preemption
- [[mtx_synchronization]] — sleep/wakeup and priority inversion
- [[processes_scheduling]] — Linux EEVDF, scheduler classes and per-CPU runqueues
- [[xv6_scheduling]] — a different teaching kernel's round-robin scheduler
