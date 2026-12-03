---
aliases:
- Linux process management
- Linux scheduler
- EEVDF scheduler
- task_struct
tags:
  - linux
  - kernel
  - scheduler
  - processes
  - cfs
  - cheatsheet
---

# Processes and scheduling: from `task_struct` to EEVDF
> a task is a `task_struct` plus a kernel stack; the scheduler picks the next one from a per-CPU runqueue, and since 6.6 the fair class uses EEVDF rather than classic CFS

## 1. What a task is

Each task is represented by a `struct task_struct` and a kernel stack. With `CONFIG_THREAD_INFO_IN_TASK`, `thread_info` is the first member of `task_struct`; it carries the low-level flags and CPU/status bits. `current` points at the running task.

The fields that matter for scheduling and lifetime are grouped:

- **state** — `__state` for runnability, `exit_state` for the exiting task;
- **identity** — `pid`, `tgid` (thread-group id), `group_leader`, `comm`;
- **lineage** — `real_parent`, `parent`, `children`, `sibling`;
- **resources** — `mm`/`active_mm`, `files`, `fs`, `signal`, `sighand`, `cred`, `nsproxy`;
- **CPU placement** — `cpus_mask`, `nr_cpus_allowed`, `migration_disabled`;
- **scheduling** — `sched_class`, `policy`, `prio`/`static_prio`/`normal_prio`, `rt_priority`, `se` (fair), `rt`, `dl`;
- **context** — `thread` (architecture-specific register state), `stack`, `flags`.

User-space `pid` values are namespace-relative. The kernel keeps a global numeric id in `task_struct.pid` and the namespace mappings in `struct pid`; `task_pid_nr_ns()` resolves the id visible in a given namespace.

## 2. Task states

`__state` is a bitmask; the common states are:

| State | Meaning |
|---|---|
| `TASK_RUNNING` | runnable (on a runqueue) or currently running |
| `TASK_INTERRUPTIBLE` | sleeping; a signal can wake it |
| `TASK_UNINTERRUPTIBLE` | sleeping; signals do not wake it |
| `TASK_KILLABLE` | uninterruptible plus fatal-signal wakeup |
| `TASK_STOPPED` / `TASK_TRACED` | stopped by a signal / traced by ptrace |
| `TASK_IDLE` | uninterruptible sleep that does not count as load |
| `EXIT_ZOMBIE` / `EXIT_DEAD` | exiting, waiting for the parent / final release |

`TASK_RUNNING` is the only state in which the task can be picked by the scheduler. `exit_state` is a separate field so a dying task's exit status cannot be confused with its runnability.

A wait loop must set the state and test the condition under a barrier; otherwise a wakeup can be lost between the test and `schedule()`:

```c
/* kernel pattern; normally wrapped by wait_event*() */
for (;;) {
	set_current_state(TASK_UNINTERRUPTIBLE);
	if (condition)
		break;
	schedule();
}
__set_current_state(TASK_RUNNING);
```

`set_current_state()` includes the store barrier; `__set_current_state()` is the cheaper version for callers that already hold the condition's lock.

```mermaid
stateDiagram-v2
  [*] --> TASK_RUNNING
  TASK_RUNNING --> TASK_INTERRUPTIBLE: wait
  TASK_RUNNING --> TASK_UNINTERRUPTIBLE: wait (no signal)
  TASK_INTERRUPTIBLE --> TASK_RUNNING: wakeup or signal
  TASK_UNINTERRUPTIBLE --> TASK_RUNNING: wakeup
  TASK_RUNNING --> EXIT_ZOMBIE: exit
  EXIT_ZOMBIE --> EXIT_DEAD: parent reaps
```

## 3. Creating a task

`fork()`, `vfork()`, `clone()` and `clone3()` all reach the same kernel path: `kernel_clone()` (historically `do_fork()`) calls `copy_process()`, then `sched_fork()` and `wake_up_new_task()`.

`copy_process()` duplicates the `task_struct`, the kernel stack and the architecture thread state, then decides what to share based on `CLONE_*` flags:

| Flag | Shared resource |
|---|---|
| `CLONE_VM` | address space (`mm`) |
| `CLONE_FILES` | file descriptor table |
| `CLONE_FS` | filesystem root/cwd/umask |
| `CLONE_SIGHAND` | signal handlers |
| `CLONE_THREAD` | thread group (`tgid`) |
| `CLONE_NEW*` | namespaces |
| `CLONE_VFORK` | parent blocks until the child execs or exits |

`fork()` is `clone(SIGCHLD, ...)` with no sharing: a new process. A thread is `clone(CLONE_VM | CLONE_FS | CLONE_FILES | CLONE_SIGHAND | CLONE_THREAD, ...)`: shared address space and resources, separate scheduling entity. Copy-on-write makes the initial address-space copy cheap; a write in either task triggers a page fault and a private copy.

`clone3()` takes a `struct clone_args` with a size field, which makes the interface extensible without adding a new syscall for each flag.

## 4. The scheduler core

Each CPU has a runqueue (`struct rq`) and a pointer to the currently running task. The scheduler is a chain of `sched_class` implementations:

| Class | Policies | Role |
|---|---|---|
| stop | — | highest priority, used for CPU hotplug and migration |
| deadline | `SCHED_DEADLINE` | runtime/deadline/period with admission control |
| real-time | `SCHED_FIFO`, `SCHED_RR` | fixed priorities 1–99 |
| fair | `SCHED_NORMAL`, `SCHED_BATCH`, `SCHED_IDLE` | proportional share (EEVDF) |
| idle | — | runs only when nothing else is runnable |

`sched_ext` adds a BPF-programmable class in recent kernels. The classes implement hooks such as `enqueue_task`, `dequeue_task`, `pick_next_task`, `task_tick`, `wakeup_preempt`, `set_next_task` and `balance`.

The central path is:

```text
schedule() -> __schedule() -> pick_next_task() -> context_switch() -> switch_to()
```

`need_resched` (backed by `TIF_NEED_RESCHED`) tells the kernel to call the scheduler at the next safe point: return from interrupt, syscall exit, or an explicit `cond_resched()`. Kernel preemption models decide how many of those points exist.

## 5. The fair class: CFS and EEVDF

The fair class distributes CPU time proportionally to task weight (derived from nice). Classic CFS tracked `vruntime` and picked the smallest; it was the default from 2.6.23 and is now being replaced.

Since Linux 6.6 the fair class uses **EEVDF** (Earliest Eligible Virtual Deadline First):

- each task has a **lag**: the difference between the service it should have received and the service it actually received;
- a task is **eligible** when its lag is non-negative (it is owed CPU time);
- among eligible tasks, the scheduler computes a **virtual deadline** from the task's slice and picks the earliest;
- a sleeping task's lag decays over virtual runtime instead of being reset instantly, which prevents short sleeps from gaming the scheduler;
- `sched_setattr()` can request a specific slice for a latency-sensitive task.

The per-task fair entity (`sched_entity`) still carries `vruntime`, but also `deadline`, `slice`, `vlag` and related fields. Nice values map to weights; a lower nice value means a larger weight and a larger share.

## 6. Policies and priorities

| Policy | Class | Selection |
|---|---|---|
| `SCHED_NORMAL` / `SCHED_OTHER` | fair | proportional share, EEVDF |
| `SCHED_BATCH` | fair | less preemption, better cache use |
| `SCHED_IDLE` | fair | weaker than nice 19 |
| `SCHED_FIFO` | RT | runs until it blocks or is preempted by a higher RT priority |
| `SCHED_RR` | RT | FIFO with a time slice |
| `SCHED_DEADLINE` | deadline | earliest deadline among admitted tasks |

RT priorities are 1–99 (higher wins); nice is −20..19 (lower wins). RT bandwidth (`sched_rt_runtime_us`) prevents an RT task from starving the system. Deadline tasks must pass admission control based on runtime/period.

## 7. SMP, affinity and NUMA

Each CPU has its own runqueue; load balancing moves tasks between them. `cpus_mask`/`nr_cpus_allowed` implement affinity (`sched_setaffinity`, `taskset`). NUMA balancing samples faults and migrates tasks or pages toward the node where they run. `uclamp` lets user space set a minimum/maximum performance point without changing nice; cgroup CPU controllers partition bandwidth and weight.

## 8. Interfaces worth knowing

- `nice()`, `setpriority()` — adjust nice.
- `sched_setscheduler()`, `sched_getscheduler()` — policy and RT priority.
- `sched_setattr()`, `sched_getattr()` — extensible attributes including nice, RT priority, deadline parameters and EEVDF slice.
- `sched_yield()` — move to the end of the runqueue (a hint, not a guarantee).
- `/proc/<pid>/sched`, `/proc/<pid>/stat` — runtime, waits, migrations, policy.
- `chrt`, `taskset`, `perf sched` — inspection and experiments.

## 9. A verified example: read and set scheduling attributes

```c
#define _GNU_SOURCE
#include <errno.h>
#include <linux/sched/types.h>
#include <sched.h>
#include <stdio.h>
#include <string.h>
#include <sys/syscall.h>
#include <unistd.h>

int main(void)
{
	struct sched_attr set = {0};
	set.size = sizeof set;
	set.sched_policy = SCHED_BATCH;
	set.sched_nice = 10;

	long ret = syscall(SYS_sched_setattr, 0, &set, 0);
	if (ret != 0)
		fprintf(stderr, "sched_setattr: %s\n", strerror(errno));

	struct sched_attr got = {0};
	got.size = sizeof got;
	ret = syscall(SYS_sched_getattr, 0, &got, sizeof got, 0);
	if (ret == 0)
		printf("policy=%u nice=%d priority=%u slice=%llu ns\n",
		       got.sched_policy, got.sched_nice, got.sched_priority,
		       (unsigned long long)got.sched_runtime);
	return ret == 0 ? 0 : 1;
}
```

Compiled and run with GCC 16.2; as an unprivileged user the `SCHED_BATCH` jump succeeds, and `sched_getattr()` reports policy 3 (`SCHED_BATCH`), nice 10 and the default slice. Lowering nice or entering an RT/deadline class requires the appropriate capability.

## 10. Pitfalls

- Treating `TASK_RUNNING` as "currently on a CPU"; it also means runnable and waiting on a runqueue.
- Setting the task state after testing the condition without a barrier; the wakeup can be lost.
- Assuming `fork()` copies memory eagerly; it uses copy-on-write, and the first write faults.
- Sharing `mm` without sharing the rest of the thread state (or vice versa) when hand-writing `clone()` flags.
- Assuming CFS `vruntime` is still the only fair-scheduling state; current kernels use EEVDF lag and virtual deadlines.
- Using `sched_yield()` as a synchronization primitive; it does not guarantee the other task runs.
- Setting RT priorities without RT bandwidth or a clear latency budget; a busy RT task can starve the machine.
- Ignoring affinity and NUMA placement when measuring scheduler behaviour.

## Sources

- Robert Love, *Linux Kernel Development*, 3rd ed., chapter 3 (process management) and chapter 4 (process scheduling) — concepts and the CFS-era design.
- Linux kernel documentation: *CFS Scheduler* and *EEVDF Scheduler*: <https://docs.kernel.org/scheduler/sched-design-CFS.html>, <https://docs.kernel.org/scheduler/sched-eevdf.html>
- `include/linux/sched.h` in current mainline — task states, `sched_entity`, `sched_class`, `task_struct`: <https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/include/linux/sched.h>
- `sched_setattr(2)` and `sched(7)` man pages for the user-space interface.
- Verified with GCC 16.2 on Linux; the `sched_setattr`/`sched_getattr` example was compiled and run.

## Related

- [[syscalls]] — how user space reaches `sched_setattr` and the rest of the kernel
- [[kernel_synchronization]] — why `set_current_state()` needs a barrier
- [[kernel_timers]] — the timers and workqueues behind sleeping and wakeups
- [[kernel_modules]] — kernel code that runs in process, interrupt and worker contexts
