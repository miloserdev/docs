---
aliases:
- MTX processes
- MTX PROC structure
- MTX kfork kexit kwait
tags:
  - os
  - mtx
  - processes
  - kernel
  - x86
  - cheatsheet
---

# MTX processes: the PROC structure and the process family tree
> a teaching x86 kernel represents each process with a PROC block, saves its context on its kernel stack, and grows the process model chapter by chapter

## 1. What MTX is

MTX is the operating system built incrementally in K.C. Wang's *Design and Implementation of the MTX Operating System*. The early chapters run in 16-bit real mode; later chapters move to 32-bit protected mode with segmentation and paging. The process model grows with the kernel: the first `PROC` contains only a link, a saved stack pointer and a kernel stack, and later versions add status, priority, pid/ppid, user image, page directory, file descriptors and signals.

The useful way to read the book is as an evolution: each chapter adds one mechanism and shows the whole kernel again.

## 2. The process is the execution of an image

An execution image has code, data and stack. A process is a running instance of such an image; the kernel represents it by a **PROC** (a process control block / PCB):

| Field (as the kernel grows) | Role |
|---|---|
| `next` | link for ready/sleep queues |
| `ksp` | saved kernel stack pointer while not running |
| `kstack` | kernel-mode stack (context saved here) |
| `status` | `FREE`, `READY`, `RUNNING`, `SLEEPING`, `STOP`, `DEAD` |
| `priority` | scheduling priority |
| `pid`, `ppid` | identity and parent |
| `usp`, `pgdir`, `cwd`, `fd[]` | user stack, address space and resources in later versions |

In kernel mode all processes share the kernel code and data, but each has its own kernel stack. In user mode each process has its own user image (code, data and stack). The kernel stack is what makes it safe to enter the kernel even when the user stack is corrupted.

## 3. States

```mermaid
stateDiagram-v2
  [*] --> FREE
  FREE --> READY: kfork
  READY --> RUNNING: scheduler
  RUNNING --> READY: tswitch / time slice
  RUNNING --> SLEEPING: sleep
  SLEEPING --> READY: wakeup
  RUNNING --> STOP: stop
  STOP --> READY: continue
  RUNNING --> DEAD: kexit
  DEAD --> FREE: kwait reaps
```

The exact status encoding changes across MTX versions, but the meanings are stable:

- **FREE** — the PROC slot is unused;
- **READY** — runnable, waiting for the CPU;
- **RUNNING** — currently on the CPU (one per CPU);
- **SLEEPING** — waiting for an event; `wakeup` makes it READY;
- **STOP** — stopped by an external request; `continue` resumes it;
- **DEAD** — exited, waiting for the parent to collect the status.

A global `running` (or `current`) pointer identifies the executing PROC. On a multiprocessor version this becomes per-CPU.

## 4. Context switching

MTX's `tswitch()` is the context-switch relay:

1. the current process calls `tswitch()`;
2. the SAVE part pushes the callee-saved registers onto the current kernel stack and stores the resulting stack pointer in `p->ksp`;
3. the scheduler selects the next PROC;
4. the RESUME part loads `next->ksp` into the CPU stack pointer and pops the saved registers;
5. the process resumes after its own `tswitch()` call.

Saving the context on the process stack (rather than in fixed PROC fields) means the saved frame is naturally nested and the PROC only needs the stack pointer. A new process is started by fabricating a frame that looks as if the process had called `tswitch()` and is now being resumed at the desired entry point.

## 5. Creation: kfork

`kfork()` allocates a free PROC, assigns a pid and parent, and prepares the child to run:

- copy or share the user image according to the kernel version;
- set up the child's kernel stack and saved context;
- set the priority and parent/child links;
- make the child `READY`;
- return the child pid to the parent and 0 to the child.

```c
/* MTX-style pseudocode, not compiled */
PROC *kfork(int func)
{
	PROC *p = alloc_proc();
	if (!p) return 0;

	p->ppid = running->pid;
	p->status = READY;
	p->priority = 1;
	p->ksp = setup_stack(p, func);   /* resume at func */
	enqueue(&ready_queue, p);
	return p;
}
```

The Unix `fork`/`exec` model arrives in chapter 5: a user process enters the kernel through a system call, the kernel creates a child, and the child returns to user mode with its own image. `exec` replaces the image without changing the pid; `vfork` is discussed as a variant that shares the address space until `exec`.

## 6. Termination and waiting

`kexit(value)` runs in kernel mode:

1. records the exit value in the PROC;
2. closes open files and releases the current directory and other resources;
3. reparents children to the initial process (P0/init) so they are not orphaned;
4. wakes the parent if it is waiting;
5. changes the status to `DEAD`/zombie and calls `tswitch()` for the last time.

`kwait(&status)` scans the caller's children:

- if a child is already dead, collect its status, free its resources, and return its pid;
- if children exist but none is dead, sleep on the parent's wait channel until a child exits;
- if there are no children, return an error.

The process family tree (`ppid`, child/sibling links) is what makes `kwait` and orphan reparenting possible.

## 7. Priority and scheduling hooks

The PROC carries a priority; later MTX versions change it at creation or through a system call. The scheduler uses the priority when selecting a READY process. The scheduling policy itself is covered in the MTX scheduling note; here it is enough to know that the process state and priority are the inputs.

`sleep(event)` and `wakeup(event)` are process-level primitives: they change `status` between `SLEEPING` and `READY` and let the scheduler run something else. The lost-wakeup rules are the same as in any kernel: protect the condition with a lock (or disable interrupts) and re-test it after waking.

## 8. Pitfalls

- Treating the PROC as the process's memory; it is the kernel's control block, not the user image.
- Forgetting that the kernel stack belongs to the process and must be switched with the context.
- Saving the context in a fixed structure but restoring it from a stack (or vice versa); SAVE and RESUME must be exact mirrors.
- Letting a child exit without a parent that waits; the DEAD slot is not reusable until reaped.
- Reparenting orphans to the wrong process; init must eventually reap them.
- Changing the state or ready queue without disabling interrupts or taking the scheduler lock.
- Assuming priority alone prevents starvation; a strict priority scheduler can starve low-priority processes.
- Using the 16-bit real-mode segment assumptions in a 32-bit protected-mode kernel (or the reverse).

## Sources

- K.C. Wang, *Design and Implementation of the MTX Operating System*, Springer 2015: chapter 4 (process concept, PROC structure, dynamic creation, `tswitch`, sleep/wakeup, `kexit`, `kwait`, priority) and chapter 5 (user-mode images, fork/exec/vfork).
- MTX source discussed in the book: `t.c`/`ts.s` for the early kernel, later `proc.c`-style modules in the protected-mode versions.
- The pseudocode is an original summary of the book's algorithms; it is not compiled here.

## Related

- [[mtx_syscalls]] — how a user process enters the kernel to call `kfork`/`kexit`/`kwait`
- [[mtx_synchronization]] — sleep/wakeup, semaphores and the lost-wakeup rules
- [[xv6_processes]] — a different teaching kernel's process table and lifecycle
- [[processes_scheduling]] — Linux's `task_struct` and scheduler classes
- [[interrupts]] — the timer and device events that make a running process yield
