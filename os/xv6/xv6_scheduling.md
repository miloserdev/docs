---
aliases:
- xv6 scheduler
- xv6 context switch
- xv6 round robin
tags:
  - os
  - xv6
  - scheduling
  - context-switch
  - kernel
  - cheatsheet
---

# xv6 scheduling: round robin across a fixed process table
> each CPU runs a scheduler loop; `swtch` saves a kernel context, and the timer turns long-running processes back into `RUNNABLE`

## 1. Two kinds of context

xv6 has a scheduler context per CPU and a kernel-thread context per process:

- `cpu->scheduler` — the context of the per-CPU scheduler loop;
- `p->context` — the saved callee-saved registers of the process's kernel thread.

`swtch(&old, &new)` saves the current callee-saved registers into `old` and restores them from `new`. It does not save the user registers; those live in the process's trap frame and are restored by `trapret`/`iret` when the process returns to user mode.

```mermaid
flowchart LR
  timer["timer interrupt"] --> trap["trap()"]
  trap --> yield["yield()"]
  yield --> sched["sched(): state RUNNABLE"]
  sched --> swtch["swtch(process, scheduler)"]
  swtch --> loop["scheduler loop"]
  loop --> pick["pick a RUNNABLE process"]
  pick --> swtch2["swtch(scheduler, process)"]
  swtch2 --> ret["forkret / trapret"]
  ret --> user["user mode"]
```

## 2. The scheduler loop

Each CPU runs a loop that scans the process table for a `RUNNABLE` process:

```c
/* xv6-style pseudocode */
for (;;) {
	acquire(&ptable.lock);
	for (p = ptable.proc; p < &ptable.proc[NPROC]; p++) {
		if (p->state != RUNNABLE)
			continue;

		proc = p;               /* this CPU's current process */
		switchuvm(p);           /* CR3 + TSS for the kernel stack */
		p->state = RUNNING;
		swtch(&cpu->scheduler, &p->context);
		switchkvm();            /* back to the kernel page table */

		proc = 0;
	}
	release(&ptable.lock);
	/* idle until an interrupt or wakeup arrives */
}
```

The lock protects the state transitions and the process table scan. The scheduler releases the lock around the idle wait; otherwise no other CPU could make a process `RUNNABLE` and the idle CPU could never be woken.

The first time a process is scheduled, its saved context points at `forkret()`. `forkret` releases the process-table lock that `scheduler()` acquired and returns through `trapret`, restoring the user context.

## 3. Giving up the CPU

A process calls `yield()` when it has run long enough or when the timer interrupt decides it is time to preempt:

```c
/* xv6-style pseudocode */
void yield(void)
{
	acquire(&ptable.lock);
	myproc()->state = RUNNABLE;
	sched();
	release(&ptable.lock);
}
```

`sched()` checks two invariants before switching:

- the process-table lock is held;
- the current process is not `RUNNING`.

It then calls `swtch(&p->context, &cpu->scheduler)`. The scheduler thread resumes, picks another runnable process, and eventually this process is chosen again. When it resumes, it continues inside `sched()` and returns to `yield()`.

The timer interrupt enters through the trap path and calls `yield()` when the current process has used its slice. xv6's policy is simple round robin: there are no priorities, nice values or deadlines.

## 4. Sleep, wakeup and the scheduler

`sleep(chan, lk)` marks the process `SLEEPING`, releases `lk`, and calls `sched()`. The scheduler will not pick a `SLEEPING` process. `wakeup(chan)` changes matching processes to `RUNNABLE`; the next scheduler pass on any CPU can pick them up.

The interaction is covered in [[xv6_locks]]: the condition must be protected by `lk`, and `wakeup` must be called with the same lock or otherwise synchronized. A wakeup that happens before the process actually sleeps is lost.

## 5. Exit and wait

`exit()` sets the process to `ZOMBIE` and calls `sched()` for the last time; it never returns. `wait()` scans for a `ZOMBIE` child, reaps it, and sleeps on its own channel if there is no zombie yet. The parent is woken by the child's `exit()`. The scheduler is what makes the sleeping parent and the exiting child run on different CPUs at the right times.

## 6. What xv6 does not schedule

- **No priorities.** All `RUNNABLE` processes compete equally.
- **No deadline or real-time class.** There is no admission control or bandwidth reservation.
- **No per-CPU load balancing.** Each CPU scans the shared table; there is no migration policy beyond picking any runnable process.
- **No fair-share groups.** Every process gets the same round-robin opportunity.

These omissions are deliberate for a teaching kernel. A production scheduler (Linux EEVDF, for example) adds weights, eligibility, virtual deadlines and per-CPU runqueues; see [[processes_scheduling]].

## 7. Pitfalls

- Calling `swtch()` while holding a lock that the next process also needs; the scheduler lock is released in `sched()`/`forkret` deliberately.
- Marking a process `RUNNABLE` without holding `ptable.lock`.
- Forgetting `switchuvm()`/`switchkvm()` around a context switch; the CPU would use the wrong page table.
- Assuming a process resumes immediately after `yield()`; it resumes only when the scheduler picks it again.
- Holding a spinlock across a sleep; sleep needs a sleep-lock, not a spinlock.
- Relying on a process being scheduled in a particular order; round robin provides no such guarantee.
- Treating `sched()` as a normal function call; it does not return until the process is scheduled again.

## Sources

- Russ Cox, Frans Kaashoek, Robert Morris, *xv6*, draft 4 Sep 2018: chapter 5 (scheduling: scheduler loop, `swtch`, `yield`, `sched`, round robin, sleep/wakeup, exit/wait interaction).
- xv6 source: `proc.c` (`scheduler`, `yield`, `sched`, `forkret`), `swtch.S`, `trap.c`.
- Linux scheduler documentation for the production comparison: <https://docs.kernel.org/scheduler/sched-eevdf.html>
- The pseudocode follows xv6's structure; it is not a compiled kernel module.

## Related

- [[xv6_processes]] — the states and lifecycle the scheduler moves between
- [[xv6_locks]] — the process-table lock and sleep/wakeup rules
- [[xv6_traps]] — the timer interrupt that triggers preemption
- [[processes_scheduling]] — Linux EEVDF, scheduler classes and per-CPU runqueues
- [[kernel_timers]] — how the kernel implements periodic and high-resolution timers
