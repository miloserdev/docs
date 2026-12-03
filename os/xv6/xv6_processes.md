---
aliases:
- xv6 processes
- xv6 fork exec exit wait
- xv6 process lifecycle
tags:
  - os
  - xv6
  - processes
  - kernel
  - x86
  - cheatsheet
---

# xv6 processes: fork, exec, exit and wait
> a fixed process table, one kernel stack per process, and a lifecycle built from the Unix primitives

## 1. The process object

xv6 keeps a fixed-size process table. Each slot is a `struct proc`; the important fields are:

| Field | Role |
|---|---|
| `state` | `UNUSED`, `EMBRYO`, `SLEEPING`, `RUNNABLE`, `RUNNING`, `ZOMBIE` |
| `pgdir` | the process's page directory (its user address space) |
| `kstack` | the kernel stack used while the process is in the kernel |
| `pid`, `parent` | identity and parent link |
| `chan` | the sleep channel when `SLEEPING` |
| `killed` | a pending kill flag checked at safe points |
| `ofile[]` | the open-file table |
| `cwd` | current directory |
| `name` | a short diagnostic name |
| `context` | saved kernel-thread registers for `swtch()` |
| `tf` | the trap frame with saved user registers |

A process has two stacks: the user stack used by user code, and the kernel stack used while the process is inside the kernel (system call, trap or interrupt). The kernel stack is separate so kernel execution does not depend on a valid user stack.

## 2. States and allocation

`allocproc()` scans the table for an `UNUSED` slot, marks it `EMBRYO`, allocates a kernel stack and trap frame, and initializes the saved context so the first `swtch()` enters `forkret()`. On any failure the slot returns to `UNUSED`.

The run states are deliberately small:

```mermaid
stateDiagram-v2
  [*] --> EMBRYO: allocproc
  EMBRYO --> RUNNABLE: ready
  RUNNABLE --> RUNNING: scheduler picks
  RUNNING --> RUNNABLE: yield / preempt
  RUNNING --> SLEEPING: sleep(chan)
  SLEEPING --> RUNNABLE: wakeup(chan)
  RUNNING --> ZOMBIE: exit
  ZOMBIE --> [*]: wait reaps
```

`SLEEPING` is always associated with a channel pointer; `wakeup(chan)` moves every process waiting on that channel back to `RUNNABLE`. A process in `ZOMBIE` has released its address space and open files but its exit status still waits for the parent.

## 3. fork

`fork()` creates a new process from the current one:

1. allocate a new `proc` slot and a kernel stack;
2. copy the user address space with `copyuvm()` (xv6 copies the pages; it does not implement copy-on-write);
3. copy the open-file table, current directory and trap frame;
4. assign a new pid and link the child to the parent;
5. mark the child `RUNNABLE`;
6. return the child's pid in the parent and 0 in the child.

The child starts execution at the instruction after `fork()` in user space because its trap frame contains the same user PC. The kernel contexts differ: the child's `context` is set up so the scheduler resumes it through `forkret()`.

Because xv6 copies the address space eagerly, `fork()` cost grows with the process size. The kernel also copies the file descriptor table; the file objects themselves are shared through their reference counts.

```c
/* user-side sketch: the same lifecycle as xv6, shown with POSIX calls */
#include <stdio.h>
#include <stdlib.h>
#include <sys/wait.h>
#include <unistd.h>

int main(void)
{
	pid_t pid = fork();
	if (pid < 0) {
		perror("fork");
		return 1;
	}
	if (pid == 0) {
		printf("child pid=%d\n", (int)getpid());
		fflush(stdout);
		_exit(0);                 /* child never returns from main */
	}

	int status;
	if (waitpid(pid, &status, 0) < 0) {
		perror("waitpid");
		return 1;
	}
	printf("parent reaped %d, exited=%d\n", (int)pid, WIFEXITED(status));
	return 0;
}
```

xv6's `wait()` is simpler than `waitpid()`: it waits for any direct child and returns the child pid (or -1); the exit status is passed to the parent.

## 4. exec

`exec(path, argv)` replaces the calling process's user image:

- it opens the file, reads the ELF header, and loads the program segments into a **new** page table;
- it builds a user stack with the argument strings and the `argv` array;
- on success it switches to the new page table and returns to user mode at the entry point — `exec` does not return to the caller;
- on failure it returns -1 and the old image remains intact.

The process id, open file descriptors and current directory are preserved; the code, data, heap and user stack are replaced. This is why a shell forks before `exec`: the shell keeps running, while the child becomes the command.

## 5. exit and wait

`exit(status)`:

1. closes open files;
2. releases the current directory;
3. reparents children to the initial process (`init`), which will reap them;
4. wakes the parent if it is sleeping in `wait`;
5. changes the state to `ZOMBIE` and switches away for the last time.

`wait()` scans the process table for direct children in `ZOMBIE`. If it finds one, it copies out the exit status, frees the zombie's kernel stack and page table, clears the slot, and returns the child pid. If there are children but none has exited, the parent sleeps on its own channel and is woken by `exit()`.

A process that exits is not freed immediately: it remains a zombie until the parent waits. `init` exists partly to ensure that orphaned processes are eventually reaped.

## 6. Process-table invariants

The process table is protected by `ptable.lock`. Two invariants matter:

- a process in `RUNNABLE` must be visible to a scheduler; an idle CPU must be able to find it;
- a process changing state must hold the table lock until the state change is safe to observe.

The scheduler and `sleep`/`wakeup` rely on these invariants; they are covered in the scheduling and locking notes.

## 7. Pitfalls

- Forgetting to wait for a child: the child remains a zombie until the parent exits or waits.
- Assuming `wait()` observes grandchildren; it only reaps direct children.
- Treating `exec()` as a normal returning call on success; it replaces the image and does not return.
- Forgetting that file descriptors survive `exec`; close-on-exec is not automatic in xv6.
- Assuming `fork()` is copy-on-write; xv6 copies user pages eagerly.
- Returning from `main` in the child after `fork`; use `exit` to avoid running the parent path twice.
- Ignoring the fixed process-table limit (`NPROC`): a fork storm can exhaust the table.
- Using user memory from the kernel without checking the process's page table and the user/supervisor PTE bits.

## Sources

- Russ Cox, Frans Kaashoek, Robert Morris, *xv6: a simple, Unix-like teaching operating system*, draft 4 Sep 2018: chapter 0 (operating system interfaces), chapter 1 (operating system organization: process state, kernel stack, first process), chapter 5 (scheduling, sleep/wakeup, exit and wait).
- xv6 source layout: `proc.h`, `proc.c` (`allocproc`, `fork`, `exec`, `exit`, `wait`), `vm.c`, `trapasm.S`.
- The POSIX example was compiled and run with GCC 16.2; xv6 exposes the same fork/exec/exit/wait shape with a smaller `wait()` interface.

## Related

- [[xv6_page_tables]] — the per-process address space that `fork` and `exec` create
- [[xv6_traps]] — how a user process enters the kernel and returns
- [[processes_scheduling]] — the Linux task model and how it differs from a fixed proc table
- [[memory_management]] — page allocation and address-space management
- [[abi]] — the user/kernel calling convention behind a system call
