---
aliases:
- clone3
- clone ABI
- TLS ABI
- rseq
- restartable sequences
- set_tid_address
tags:
  - linux
  - kernel
  - clone
  - tls
  - rseq
  - syscalls
  - abi
  - cheatsheet
---

# clone, TLS and rseq: the thread-startup ABI

> `clone`/`clone3` decide what a new task shares, `CLONE_SETTLS` sets its TLS base, `set_tid_address` arranges exit wakeups, and `rseq` gives userspace a per-thread kernel-maintained area for restartable per-CPU operations

## 1. `clone()` vs `clone3()`

Linux creates processes and threads with `clone`/`clone3`. `fork()` is a high-level wrapper around process creation with copy-on-write memory; `pthread_create()` is a library layer over clone/clone3 plus TLS and synchronization.

```c
/* glibc wrapper */
int clone(int (*fn)(void *), void *stack, int flags, void *arg, ...);

/* raw clone3 syscall, no glibc wrapper */
long syscall(SYS_clone3, struct clone_args *cl_args, size_t size);
```

The older raw `clone` syscall takes a stack pointer and flag bits where the low byte is the child exit signal; glibc's wrapper invokes `fn(arg)` in the child and handles the architecture-specific stack alignment. `clone3` packages the arguments in an extensible structure:

```c
struct clone_args {
    __u64 flags;        /* CLONE_* flags */
    __u64 pidfd;        /* where to store PID fd (CLONE_PIDFD) */
    __u64 child_tid;    /* where to store child TID (CLONE_CHILD_SETTID) */
    __u64 parent_tid;   /* where to store child TID in parent */
    __u64 exit_signal;  /* signal sent to parent on child exit */
    __u64 stack;        /* lowest byte of child stack */
    __u64 stack_size;   /* stack size in bytes */
    __u64 tls;          /* new TLS base (CLONE_SETTLS) */
    __u64 set_tid;      /* PID namespace PID selection (since 5.5) */
    __u64 set_tid_size; /* number of entries in set_tid */
    __u64 cgroup;       /* target cgroup v2 fd (CLONE_INTO_CGROUP) */
};
```

`size` must be initialized to the size of the structure the caller uses. The kernel accepts smaller sizes when the extra fields are absent and rejects an unsupported size/layout with `E2BIG`; this size-tagged struct is the same append-only ABI pattern as `perf_event_open` and `bpf_attr`.

Key differences:

- `clone3` returns 0 in the child and PID in the parent, like `fork` (the glibc `clone` wrapper calls `fn` instead);
- `clone3` has explicit `stack` + `stack_size`; when `CLONE_VM` is set, a stack must be supplied; otherwise NULL/0 lets the child use the parent's stack in its own address space;
- `clone3` supports selecting PIDs per PID namespace through `set_tid` (requires `CAP_SYS_ADMIN` or `CAP_CHECKPOINT_RESTORE` and an existing init process in that namespace);
- `CLONE_PIDFD` can return a PID file descriptor; combined with `CLONE_THREAD` since Linux 6.9 it refers to a specific thread;
- `exit_signal` is a separate field; with `CLONE_THREAD` or `CLONE_PARENT` it must be zero.

## 2. What clone shares: the flag ABI

The `CLONE_*` flags define the execution context of the new task. Most are shared/private switches for kernel data structures:

| Flag | Shared or copied |
|---|---|
| `CLONE_VM` | Same virtual address space; without it, copy-on-write memory like fork |
| `CLONE_FILES` | Same file descriptor table; without it, copied fd table |
| `CLONE_FS` | Same root/cwd/umask; without it, copied filesystem context |
| `CLONE_SIGHAND` | Same signal dispositions; requires `CLONE_VM` since 2.6.0 |
| `CLONE_THREAD` | Same thread group (same TGID); requires `CLONE_SIGHAND` (and thus `CLONE_VM`) |
| `CLONE_SETTLS` | Set the child's TLS base from `tls` |
| `CLONE_CHILD_SETTID` | Write child TID into child memory at `child_tid` |
| `CLONE_PARENT_SETTID` | Write child TID into parent memory at `parent_tid` |
| `CLONE_CHILD_CLEARTID` | Clear `child_tid` and futex-wake on child exit |
| `CLONE_PIDFD` | Store a pidfd for the child |
| `CLONE_VFORK` | Parent blocks until child execs or exits |
| `CLONE_PTRACE` | Trace the child if the caller is traced |
| `CLONE_PARENT` | Child's parent is the caller's parent |
| `CLONE_CLEAR_SIGHAND` | Reset handled signals to default in child (Linux 5.5+) |
| `CLONE_NEW*` | New namespaces (USER, PID, NET, NS, UTS, IPC, CGROUP) |
| `CLONE_INTO_CGROUP` | Spawn directly into a cgroup v2 fd (Linux 5.7+) |

Important invariants and errors:

- `CLONE_THREAD` requires `CLONE_SIGHAND`, and `CLONE_SIGHAND` requires `CLONE_VM` (otherwise `EINVAL`).
- Threads in one thread group share a TGID (`getpid()`), have distinct TIDs (`gettid()`), share signal dispositions but keep per-thread signal masks/pending sets; the thread that creates a thread is not sent `SIGCHLD` when it exits.
- `CLONE_THREAD` cannot be combined with `CLONE_NEWUSER` or `CLONE_NEWPID`.
- `CLONE_NEWUSER` cannot combine with `CLONE_FS`; `CLONE_NEWNS` cannot combine with `CLONE_FS`; `CLONE_NEWIPC` cannot combine with `CLONE_SYSVSEM`.
- `CLONE_NEWUSER` allows unprivileged user namespaces (since 3.8); other namespace flags typically require `CAP_SYS_ADMIN`.
- `exit_signal` is the low byte of old `clone` flags; if it is anything other than `SIGCHLD`, `wait` needs `__WALL`/`__WCLONE` for the child.
- `clone` stack must be aligned for the architecture (for example 16 bytes on aarch64); glibc's wrapper sets up the stack frame and calls `fn`; raw syscall users must arrange the stack/entry themselves.

For threads, libraries set `CLONE_VM | CLONE_FS | CLONE_FILES | CLONE_SIGHAND | CLONE_THREAD | CLONE_SYSVSEM | CLONE_SETTLS | CLONE_PARENT_SETTID | CLONE_CHILD_CLEARTID` (plus architecture-specific TLS flags where needed). This is why a pthread is a kernel task with shared VM/files/sighand but its own TLS and TID.

## 3. TLS: the thread-local storage base

`CLONE_SETTLS` sets the architecture's TLS base register/value for the child. The interpretation is architecture-specific:

- **x86-64:** `tls` becomes the new `%fs` base (`arch_prctl(ARCH_SET_FS, addr)` can set it for the current thread; `wrfsbase` exists when enabled). glibc stores the TCB (thread control block) there, and accesses `errno`, stack canary and pthread metadata via `%fs`-relative addressing.
- **x86 (32-bit):** TLS uses a GDT entry via `set_thread_area()`; `CLONE_SETTLS` takes a `struct user_desc *` in the old `clone` interface.
- **aarch64:** TLS base is in `TPIDR_EL0`; the `tls` value is loaded into it.
- **RISC-V:** the thread pointer lives in the `tp` register (x4), and `CLONE_SETTLS` supplies the new value.

The linker lays out TLS in the executable/shared-object image using `PT_TLS` and a TLS segment; the runtime (`ld.so`) chooses a thread's TLS block and passes its address to `clone`. There are several ABI models for TLS access (TLS variants, for example general-dynamic, local-dynamic, initial-exec, local-exec); x86-64 uses `%fs`-relative variants, while other architectures use their TLS register and code models.

`arch_prctl(2)` also supports `ARCH_GET_FS`/`ARCH_SET_FS` on x86-64 for the current thread; changing TLS while libraries hold pointers into the old TLS block is unsafe. `PT_TLS` is the ELF description of the TLS template—each thread gets its own copy initialized from it, not a shared global.

## 4. `set_tid_address()` and child-exit wakeups

```c
pid_t set_tid_address(int *tidptr);
```

A thread can register a `clear_child_tid` pointer with `set_tid_address` (or via `CLONE_CHILD_CLEARTID`/`clone3.child_tid`). When the thread exits, the kernel:

1. writes 0 to `*tidptr` in the thread's memory;
2. performs a futex wake (`FUTEX_WAKE`) at that address.

glibc uses this for `pthread_join()`: the joiner waits on the TID word with a futex; exit clears and wakes it. The pointer is part of the kernel's task state and is inherited/updated according to clone flags. Passing a user pointer that is unmapped before exit is invalid; keep it in valid mapped memory until the thread is reaped.

`CLONE_PARENT_SETTID` similarly writes the child TID into the parent's memory before returning to userspace; `CLONE_CHILD_SETTID` writes it in the child before the child returns to userspace. These stores plus `CLONE_CHILD_CLEARTID`/`set_tid_address` are the low-level primitives behind thread libraries and wait-for-thread protocols.

## 5. rseq: restartable sequences and per-thread kernel data

`rseq` (restartable sequences) registers a per-thread userspace memory area with the kernel. It serves three ABI purposes:

1. **Restartable per-CPU operations** — userspace modifies per-CPU data without heavier atomics; if preempted/migrated/signaled before commit, the kernel aborts the sequence and resumes at an abort handler to retry.
2. **Fast CPU/node reads** — kernel-updated `cpu_id_start`, `cpu_id`, `node_id` and `mm_cid` fields.
3. **Scheduler time-slice extensions** — optional feature using the `slice_ctrl` area and `rseq_slice_yield()` (newer kernels).

```c
/* syscall; glibc has no wrapper for direct use */
syscall(SYS_rseq, struct rseq *rseq, uint32_t rseq_len,
        int flags, uint32_t sig);
```

- `RSEQ_FLAG_UNREGISTER` unregisters the thread's rseq area.
- A thread may have only one active registration.
- Registration size should be at least `max(getauxval(AT_RSEQ_FEATURE_SIZE), 32)` and alignment at least `max(getauxval(AT_RSEQ_ALIGN), 32)`; existing binaries may use the original 32-byte size/alignment for compatibility.
- On the authoring host `LD_SHOW_AUXV=1` reported `AT_RSEQ_FEATURE_SIZE: 33` and `AT_RSEQ_ALIGN: 64` (values are kernel/architecture-dependent).

The main UAPI fields from `/usr/include/linux/rseq.h`:

```c
struct rseq {
    __u32 cpu_id_start;  /* possible CPU range; updated by kernel */
    __u32 cpu_id;        /* current CPU; special negative values on init failure */
    __u64 rseq_cs;       /* NULL or pointer to active struct rseq_cs */
    __u32 flags;         /* kernel feature/status bits */
    __u32 node_id;       /* current NUMA node */
    __u32 mm_cid;        /* concurrency ID within mm */
    struct rseq_slice_ctrl slice_ctrl;
    __u8 __reserved;
    /* flexible array member follows for future fields */
} __attribute__((aligned(32)));
```

`struct rseq_cs` describes a critical section and is aligned to 32 bytes:

```c
struct rseq_cs {
    __u32 version;
    __u32 flags;
    __u64 start_ip;           /* start of critical section */
    __u64 post_commit_offset; /* offset from start_ip to commit instruction */
    __u64 abort_ip;           /* where to resume on abort */
} __attribute__((aligned(4 * sizeof(__u64))));
```

### How a restartable sequence commits

```mermaid
flowchart TD
  start["read cpu_id_start and cpu_id"] --> match{"equal?"}
  match -->|no| retry["skip or retry"]
  match -->|yes| active["set rseq_cs to active section"]
  active --> update["update per-CPU data"]
  update --> commit["execute commit instruction"]
  commit --> clear["clear rseq_cs"]
  preempt["preemption, migration or signal before commit"] --> abort["kernel clears rseq_cs and resumes at abort_ip"]
```

The critical sequence is assembly code with a commit instruction (for example a per-CPU store) inside the range described by `rseq_cs`. On preemption, migration, or signal delivery at a point that can abort the sequence, the kernel clears `rseq_cs` and redirects execution to `abort_ip`, where userspace retries or falls back. `cpu_id_start` and `cpu_id` are read with single-copy atomicity and must be compared before/after reading per-CPU data to detect a migration.

The kernel documentation distinguishes legacy mode (unconditional updates/checks for old binaries) and optimized V2 mode (only update fields when they change; strict read-only field enforcement; time-slice extensions). Modifying fields documented as read-only can terminate the process with `SIGSEGV` in V2 mode; libraries sharing the same application must not overwrite each other's fields.

`rseq` is mostly consumed by glibc and language runtimes; normal applications should not register it by hand. Time-slice extensions are enabled with `prctl(PR_RSEQ_SLICE_EXTENSION, ...)` and used via `slice_ctrl`/`rseq_slice_yield()` on kernels supporting the feature.

## 6. Observing the ABI

```bash
# rseq feature size/alignment advertised to userspace
LD_SHOW_AUXV=1 /bin/true | grep -E 'AT_RSEQ|AT_SYSINFO_EHDR'

# thread IDs and thread-group IDs
ps -eLf
cat /proc/self/status | grep -E 'Pid|Tgid|Threads'

# pthreads' TLS base on x86-64 (for a running process, via gdb)
# (gdb) info registers fs_base
```

A small `getauxval()` probe:

```c
#include <stdio.h>
#include <sys/auxv.h>
int main(void) {
    printf("rseq_size=%lu rseq_align=%lu\n",
           getauxval(AT_RSEQ_FEATURE_SIZE), getauxval(AT_RSEQ_ALIGN));
    return 0;
}
```

Do not rely on `clone3` being available: older kernels return `ENOSYS`, and seccomp/container policies may block it. Libraries probe and fall back to `clone`.

## 7. Pitfalls

- **Invalid clone flag combinations:** `CLONE_THREAD` needs `CLONE_SIGHAND`, which needs `CLONE_VM`; namespace combinations have restrictions (`CLONE_NEWUSER` cannot combine with `CLONE_FS`, etc.).
- **Stack setup with raw clone:** the old `clone` syscall expects a properly aligned stack pointer and an assembly entry path; glibc's wrapper handles the frame and calls `fn`. `clone3` requires explicit stack/size when `CLONE_VM` is set.
- **TLS base mismatch:** `CLONE_SETTLS` is architecture-specific (x86-64 `%fs`, x86 GDT `user_desc`, arm64 `TPIDR_EL0`, RISC-V `tp`); libraries that change it casually break `errno`, stack canary and TLS variables.
- **Forgetting `CLONE_CHILD_CLEARTID`/`set_tid_address`:** a joiner waiting on the thread TID word may never be woken; keep the clear_tid pointer valid until exit.
- **Thread vs process confusion:** `CLONE_THREAD` tasks share TGID and signal dispositions; they are not separate processes for `waitpid` and get no per-thread `SIGCHLD`.
- **`clone3` size errors:** pass `sizeof(struct clone_args)` for the fields you use and expect `E2BIG` when the kernel sees unsupported trailing fields; older kernels return `ENOSYS`.
- **rseq registration size/alignment:** using the original 32-byte area can force legacy mode; using a larger size requires the kernel-supported `AT_RSEQ_FEATURE_SIZE`; alignment must meet `AT_RSEQ_ALIGN`.
- **Mutating rseq read-only fields:** optimized V2 enforces read-only fields and can kill the process with `SIGSEGV`; multiple libraries in one process must share the registered area correctly.
- **Unmapping active rseq memory:** clear `rseq_cs` and unregister before freeing/reusing the memory; otherwise the kernel can follow a stale pointer.
- **Assuming rseq is available:** registration can fail (disabled/unsupported); runtime libraries fall back to mutexes/atomics.
- **Seccomp blocking clone3/io_uring/rseq:** filters or container policies may reject newer syscalls; fallback paths are required in runtimes.
- **Architecture dependence:** TLS models, syscall numbers, stack alignment and register sets differ; do not share raw clone/TLS code across architectures without an ABI abstraction.

## Sources

- `clone(2)` / `clone3(2)` — Linux man-pages 6.20: <https://man7.org/linux/man-pages/man2/clone.2.html>
- `set_tid_address(2)` — Linux man-pages: <https://man7.org/linux/man-pages/man2/set_tid_address.2.html>
- `arch_prctl(2)` — Linux man-pages: <https://man7.org/linux/man-pages/man2/arch_prctl.2.html>
- Linux kernel documentation, *Restartable Sequences*: <https://docs.kernel.org/userspace-api/rseq.html>
- Local UAPI headers: `/usr/include/linux/rseq.h`, `/usr/include/linux/auxvec.h`, `/usr/include/linux/sched.h` / `clone_args`; `LD_SHOW_AUXV=1` on Linux 7.2.9 reported `AT_RSEQ_FEATURE_SIZE: 33`, `AT_RSEQ_ALIGN: 64`.
- Kernel source paths: `kernel/fork.c`, `kernel/rseq.c`, `arch/x86/kernel/process*.c`, `arch/arm64/kernel/process.c`, `arch/riscv/kernel/process.c`.

## Related

- [[elf_loader]] — `execve`, `PT_INTERP`, process startup and auxv
- [[futex_abi]] — `CLONE_CHILD_CLEARTID` uses futex wakeups; `set_tid_address` underpins thread joins
- [[signal_abi]] — per-thread signal masks and `rt_sigaction`/signal frame ABI
- [[processes_scheduling]] — task_struct, thread groups, scheduling and context switch
- [[processes_signals]] — user-space fork/threads/signal lifetime
- [[syscalls]] — syscall entry, clone wiring and compat handling
- [[abi]] — calling conventions, register ABI and ELF layout
- [[uapi]] — append-only structs and size/feature probing (`clone_args`, `rseq`)
