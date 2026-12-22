---
aliases:
- seccomp ABI
- ptrace ABI
- seccomp filter
- ptrace syscall tracing
- PTRACE_EVENT_SECCOMP
tags:
  - linux
  - kernel
  - seccomp
  - ptrace
  - syscalls
  - security
  - abi
  - cheatsheet
---

# seccomp and ptrace ABI: filtering and tracing system calls

> seccomp evaluates classic-BPF filters inside the kernel at syscall entry; ptrace stops a tracee and lets another process inspect or change its registers, memory and syscall path — both are syscall-level ABI surfaces with sharp edge cases

## 1. Two mechanisms, one boundary

| Mechanism | Where the decision happens | Who sees what |
|---|---|---|
| **seccomp** | Kernel evaluates the filter chain before executing a syscall | Filter sees `struct seccomp_data`; process gets errno/trap/kill/log or a user-space notification |
| **ptrace** | Tracer stops a tracee; kernel exposes registers, memory, signals and syscall events | Tracer controls the tracee's execution and can modify registers/memory |

They interact at `SECCOMP_RET_TRACE`: a seccomp filter can request that a `ptrace`-based tracer be notified before the syscall executes. A tracer can also trace syscall entry/exit independently with `PTRACE_SYSCALL`. Calls served entirely in the vDSO do not enter the kernel and are invisible to both seccomp and ptrace syscall stops.

## 2. seccomp syscall operations

```c
#include <linux/seccomp.h>
#include <linux/filter.h>
int syscall(SYS_seccomp, unsigned int operation, unsigned int flags, void *args);
```

| Operation | Purpose |
|---|---|
| `SECCOMP_SET_MODE_STRICT` | Only `read`, `write`, `_exit` and `sigreturn` allowed; others kill the thread/process. `flags = 0`, `args = NULL` |
| `SECCOMP_SET_MODE_FILTER` | Install a classic-BPF filter pointed to by `args` (`struct sock_fprog *`) |
| `SECCOMP_GET_ACTION_AVAIL` | Probe whether a filter return action is supported (unknown actions otherwise behave as kill) |
| `SECCOMP_GET_NOTIF_SIZES` | Query `seccomp_notif` / `seccomp_notif_resp` / `seccomp_data` sizes for user notifications (Linux 5.0+) |

`SECCOMP_SET_MODE_FILTER` requires either `CAP_SYS_ADMIN` in the caller's user namespace or the thread's `no_new_privs` bit already set. Without it, the call fails with `EACCES`; normally a program calls:

```c
prctl(PR_SET_NO_NEW_PRIVS, 1, 0, 0, 0);
```

before installing a filter. `no_new_privs` is inherited by children and preserved across `execve`, ensuring an unprivileged process cannot install a filter and then execute a setuid binary with altered syscall semantics.

Filters are inherited by children and survive `execve` (if allowed). They can also be installed with `prctl(PR_SET_SECCOMP, ...)`; `seccomp(2)` is the superset with flags.

## 3. Filter ABI: sock_fprog, BPF and seccomp_data

```c
struct sock_filter {
    __u16 code; /* BPF instruction */
    __u8  jt;   /* jump true offset */
    __u8  jf;   /* jump false offset */
    __u32 k;    /* immediate/offset */
};

struct sock_fprog {
    unsigned short len;
    struct sock_filter *filter;
};

struct seccomp_data {
    int   nr;                   /* syscall number */
    __u32 arch;                 /* AUDIT_ARCH_* */
    __u64 instruction_pointer;  /* user PC that issued the syscall */
    __u64 args[6];              /* raw argument registers */
};
```

Rules from `seccomp(2)`:

- The filter is classic BPF, not eBPF; only 32-bit word loads/stores (`BPF_W`) are supported; `BPF_H`/`BPF_B` are rejected.
- Read `seccomp_data` using `BPF_ABS`; `BPF_LEN` yields `sizeof(struct seccomp_data)`.
- `len` must be non-zero and at most `BPF_MAXINSNS` (4096); total instructions across all filters per thread are capped (`MAX_INSNS_PER_PATH`, 32768, with a 4-instruction overhead per existing filter), otherwise `ENOMEM`.
- Invalid filters return `EINVAL`.

### Architecture and syscall number checks

- `nr` and `arch` are the actual syscall number and architecture, not a libc function name. glibc wrappers can use different syscalls (`fork`/`clone`, `exit`/`exit_group`, `open`/`openat`), and the mapping varies by architecture and glibc version.
- Check `arch` against the expected `AUDIT_ARCH_*` value; otherwise a 32-bit compat process or a different ABI can bypass number-based rules.
- x86-64 and x32 share `AUDIT_ARCH_X86_64`; x32 syscalls have `__X32_SYSCALL_BIT` (`0x40000000`) set in `nr`. A policy that denies only non-x32 numbers can be bypassed unless it rejects x32 numbers or the bit.
- Arguments are compared as raw 64-bit register values; a syscall may later truncate an `int` argument. Check both halves or use the kernel's expected width where this matters.
- Prefer an allow-list over a deny-list: deny-lists miss future syscalls and alternate encodings.

## 4. Return values and filter stacking

A filter returns a 32-bit value:

```text
bits 31..16: action
bits 15..0 : data (errno, trace data, ...)
```

Constants from `<linux/seccomp.h>`:

| Action | Value | Effect |
|---|---:|---|
| `SECCOMP_RET_KILL_PROCESS` | `0x80000000` | Kill the whole process (`SIGSYS`), no syscall; handler cannot catch it |
| `SECCOMP_RET_KILL_THREAD` (`KILL`) | `0x00000000` | Kill the calling thread only (dangerous in multithreaded processes) |
| `SECCOMP_RET_TRAP` | `0x00030000` | Deliver `SIGSYS` with `siginfo` (`si_call_addr`, `si_syscall`, `si_arch`, `si_code = SYS_SECCOMP`, `si_errno = data`) |
| `SECCOMP_RET_ERRNO` | `0x00050000` | Return `-errno` where `errno = data` without executing the syscall |
| `SECCOMP_RET_USER_NOTIF` | `0x7fc00000` | Forward to a user-space supervisor (`seccomp_unotify`) |
| `SECCOMP_RET_TRACE` | `0x7ff00000` | Notify a ptrace tracer (`PTRACE_EVENT_SECCOMP`) or return `ENOSYS` if none |
| `SECCOMP_RET_LOG` | `0x7ffc0000` | Allow the syscall after logging/auditing |
| `SECCOMP_RET_ALLOW` | `0x7fff0000` | Execute the syscall |

The masks are `SECCOMP_RET_ACTION_FULL` (`0xffff0000`), `SECCOMP_RET_ACTION` (`0x7fff0000`) and `SECCOMP_RET_DATA` (`0x0000ffff`).

Stacking rules:

- Multiple filters are all executed in **reverse order of addition** (newest first).
- The result is the **highest-precedence** action returned by any filter, along with its data; `KILL_PROCESS` is highest, then `KILL_THREAD`, `TRAP`, `ERRNO`, `USER_NOTIF`, `TRACE`, `LOG`, `ALLOW`.
- Unknown action values are treated as kill-process (since Linux 4.14; kill-thread earlier).
- Even if an earlier filter returns a strong action, all filters still run (for kernel simplicity), but the winning action is what applies.
- A filter cannot be removed; adding filters only tightens or transforms behavior.

`SECCOMP_FILTER_FLAG_TSYNC` synchronizes a new filter to all threads in the thread group; failure returns the offending TID (or `ESRCH` with `TSYNC_ESRCH`). `SECCOMP_FILTER_FLAG_NEW_LISTENER` returns a notification fd for `SECCOMP_RET_USER_NOTIF`; at most one such filter per thread. `SECCOMP_FILTER_FLAG_LOG` requests logging of non-ALLOW actions; `SPEC_ALLOW` disables speculative store bypass mitigation for the filter.

## 5. ptrace ABI basics

```c
#include <sys/ptrace.h>
long ptrace(enum __ptrace_request request, pid_t pid, void *addr, void *data);
```

Ptrace is **per-thread**: `pid` is a thread ID, not just a process ID. A tracer can attach to one thread independently of others. The tracee stops on signals and ptrace events, reporting through `waitpid()`/`wait()` with `WIFSTOPPED(status)`; the tracer must use `__WALL` to receive clone/fork children events.

Attach methods:

- `PTRACE_TRACEME` in the child, followed by `execve` (classic debugger startup);
- `PTRACE_ATTACH` from the tracer (stops like `SIGSTOP`; requires waiting);
- `PTRACE_SEIZE` (does not stop immediately; supports `PTRACE_INTERRUPT`/`PTRACE_LISTEN` and `PTRACE_EVENT_STOP` for group stops);
- `PTRACE_DETACH` to release the tracee.

Stop status decoding:

```text
if WIFSTOPPED(status):
    stop_signal = status >> 8                  # event high byte + signal low byte
    standard signal = WSTOPSIG(status)         # status >> 8 & 0xff
    ptrace event = status >> 16                # PTRACE_EVENT_* or 0
    syscall stop = (status >> 8) == (SIGTRAP | 0x80) when O_TRACESYSGOOD
```

### Requests used by tracers

| Request | Purpose |
|---|---|
| `PTRACE_PEEKDATA` / `PTRACE_POKEDATA` | Read/write a word in tracee memory (use `process_vm_readv` for bulk) |
| `PTRACE_PEEKTEXT` / `PTRACE_POKETEXT` | Same address space on Linux |
| `PTRACE_GETREGSET` / `PTRACE_SETREGSET` | Read/write register sets; `addr` selects the set (`NT_PRSTATUS` for general registers), `data` is `struct iovec` |
| `PTRACE_GETREGS` / `PTRACE_SETREGS` | Arch-specific convenience; layout varies (`user_regs_struct` on x86-64) |
| `PTRACE_GETSIGINFO` / `PTRACE_SETSIGINFO` | Inspect/modify `siginfo_t` for the stop |
| `PTRACE_GETSIGMASK` / `PTRACE_SETSIGMASK` | Read/write blocked signal mask |
| `PTRACE_SETOPTIONS` | Enable `PTRACE_O_*` options |
| `PTRACE_GETEVENTMSG` | Get event message (new PID, exit status, seccomp data) |
| `PTRACE_CONT`, `PTRACE_SYSCALL`, `PTRACE_SINGLESTEP` | Resume execution; `SYSCALL` stops on next syscall entry/exit |
| `PTRACE_SYSEMU`, `PTRACE_SYSEMU_SINGLESTEP` | x86: stop on syscall entry without executing it (emulation) |
| `PTRACE_LISTEN` | With `SEIZE`: let tracee sit in group-stop until `SIGCONT` |
| `PTRACE_INTERRUPT` | With `SEIZE`: stop a running tracee |
| `PTRACE_GET_SYSCALL_INFO` | Structured syscall-enter/exit/seccomp info (Linux 5.3+) |
| `PTRACE_SECCOMP_GET_FILTER` | Dump a tracee's classic-BPF seccomp filter (requires `CONFIG_SECCOMP_FILTER` + `CONFIG_CHECKPOINT_RESTORE`, `CAP_SYS_ADMIN`, caller not filtered) |

`struct ptrace_syscall_info` (Linux 5.3+) is the portable way to inspect the current syscall without parsing architecture-specific `user_regs_struct` fields. It starts with:

```c
struct ptrace_syscall_info {
    __u8 op;                 /* PTRACE_SYSCALL_INFO_ENTRY/EXIT/SECCOMP/NONE */
    __u8 reserved;
    __u16 flags;
    __u32 arch;              /* AUDIT_ARCH_* */
    __u64 instruction_pointer;
    __u64 stack_pointer;
    union {
        struct { __u64 nr; __u64 args[6]; } entry;
        struct { __s64 rval; __u8 is_error; } exit;
        struct { __u64 nr; __u64 args[6]; __u32 ret_data; } seccomp;
    };
};
```

`PTRACE_GET_SYSCALL_INFO` reports `NONE` unless `PTRACE_O_TRACESYSGOOD` was set before the syscall stop.

### Options and events

| `PTRACE_O_*` option | Event / effect |
|---|---|
| `PTRACE_O_TRACESYSGOOD` | Syscall stops arrive as `SIGTRAP | 0x80` instead of plain `SIGTRAP` |
| `PTRACE_O_TRACEFORK` / `TRACEVFORK` / `TRACECLONE` | Stop at fork/vfork/clone and auto-trace the child; `PTRACE_GETEVENTMSG` gives child PID |
| `PTRACE_O_TRACEEXEC` | Stop at successful `execve` (`PTRACE_EVENT_EXEC`); without it exec delivers `SIGTRAP` |
| `PTRACE_O_TRACEEXIT` | Stop early during exit (`PTRACE_EVENT_EXIT`, get exit status) |
| `PTRACE_O_TRACESECCOMP` | Stop at `SECCOMP_RET_TRACE` (`PTRACE_EVENT_SECCOMP`); data via `PTRACE_GETEVENTMSG` |
| `PTRACE_O_EXITKILL` | Kill tracee if tracer exits |
| `PTRACE_O_SUSPEND_SECCOMP` | Temporarily suspend tracee seccomp (requires `CAP_SYS_ADMIN` in tracer, tracer not seccomp-filtered) |

Events are encoded in the stop status high byte, for example:

```text
status >> 8 == SIGTRAP | (PTRACE_EVENT_EXEC << 8)
```

`PTRACE_EVENT_FORK`, `VFORK`, `CLONE`, `EXEC`, `VFORK_DONE`, `EXIT`, `SECCOMP` and `STOP` (for seized tracees) are the event kinds. `PTRACE_GETEVENTMSG` returns the event-specific value.

## 6. How seccomp and ptrace interact

```mermaid
flowchart TD
  syscall["syscall instruction in tracee"] --> seccomp["seccomp filter chain<br/>all filters evaluated"]
  seccomp -->|"ALLOW / LOG"| exec["kernel executes syscall"]
  seccomp -->|"ERRNO / TRAP / KILL"| deny["deny or signal/kill"]
  seccomp -->|"USER_NOTIF"| notify["supervisor via listener fd<br/>or ENOSYS if none"]
  seccomp -->|"TRACE"| tracer?{"tracer with<br/>PTRACE_O_TRACESECCOMP?"}
  tracer? -->|no| enosys["ENOSYS"]
  tracer? -->|yes| event["PTRACE_EVENT_SECCOMP<br/>data via PTRACE_GETEVENTMSG"]
  event --> resume["tracer may change syscall nr/args,<br/>skip with nr=-1, or continue"]
  resume --> recheck["kernel resumes syscall path<br/>(filters re-checked since 4.8)"]
  recheck --> exec
  exec --> stops["optional ptrace syscall-enter/exit stops<br/>when PTRACE_SYSCALL is used"]
  deny --> stops
```

Important details:

- `SECCOMP_RET_TRACE` requires a tracer using `PTRACE_O_TRACESECCOMP`; otherwise the syscall is not executed and fails with `ENOSYS`.
- When the tracer is notified, the filter's `SECCOMP_RET_DATA` is available through `PTRACE_GETEVENTMSG`. The tracer can change the syscall number/arguments (architecture-specific registers or `PTRACE_SETREGSET`), skip the syscall by setting the number to -1, or let it proceed.
- Since Linux 4.8, seccomp is re-evaluated after the tracer resumes, preventing a tracer from escaping a seccomp sandbox by modifying the syscall. Before 4.8, allowing `ptrace` in a seccomp sandbox was dangerous.
- `SECCOMP_RET_USER_NOTIF` is a separate mechanism: a listener fd installed with `NEW_LISTENER` receives `seccomp_notif` structures; a supervisor responds with `seccomp_notif_resp` and can continue, return an error, or emulate. Without a listener the action returns `ENOSYS`. Higher-precedence actions suppress notification.
- `PTRACE_SYSCALL` stops at syscall entry and exit independent of seccomp; with `PTRACE_O_TRACESYSGOOD` the stop is distinguishable as `SIGTRAP | 0x80`.
- vDSO-served calls (for example `clock_gettime`, `gettimeofday`, `time` on many architectures) never enter the kernel and thus do not trigger seccomp filters or ptrace syscall stops, unless a fallback syscall is made.
- `PTRACE_EVENT_EXEC` interacts with seccomp: filters survive `execve`; a stopped exec can be observed before the new program runs.

## 7. Observing and debugging

```bash
# seccomp mode of a process (0 disabled, 1 strict, 2 filter)
grep -i seccomp /proc/<pid>/status

# supported and loggable actions
cat /proc/sys/kernel/seccomp/actions_avail
cat /proc/sys/kernel/seccomp/actions_logged

# ptrace scope (Yama), e.g. 1 = restricted ptrace
cat /proc/sys/kernel/yama/ptrace_scope

# trace syscalls from a shell (uses ptrace)
strace -f -o /tmp/trace.log ./program

# inspect syscall stops/arguments in a debugger/tracer via ptrace
```

`/proc/<pid>/status` exposes the `Seccomp` field; `actions_avail` lists the action names supported by the kernel in priority order. `seccomp-tools` (third-party) can dump filters; `PTRACE_SECCOMP_GET_FILTER` provides the same via ptrace when permitted.

## 8. Pitfalls

- **Filtering libc function names instead of syscalls:** `fork` often becomes `clone`, `open` becomes `openat`, `exit` becomes `exit_group`; architecture and glibc version vary.
- **Forgetting the architecture check:** syscall numbers are per architecture; check `arch` (and x32's `__X32_SYSCALL_BIT` on x86-64) or policies can be bypassed.
- **Deny-list fragility:** new syscalls and alternate argument forms bypass deny-lists; use allow-lists where possible.
- **Assuming `SECCOMP_RET_TRACE` works without a tracer:** it returns `ENOSYS`; install `PTRACE_O_TRACESECCOMP` on the tracer and remember seccomp re-check after tracer modification.
- **Wrong syscall-stop status decoding:** use `PTRACE_O_TRACESYSGOOD` and check `status >> 8`; plain `SIGTRAP` is ambiguous.
- **Using `PTRACE_GETREGS` portably:** `user_regs_struct` is architecture-specific; prefer `PTRACE_GETREGSET` with `NT_PRSTATUS` or `PTRACE_GET_SYSCALL_INFO`.
- **Ignoring stopped-tracee states:** a tracee can die between stops; handle `ESRCH` and `waitpid` races (`__WALL`, event stops, group-stop).
- **Assuming `ptrace` can always attach:** Yama `ptrace_scope`, missing `CAP_SYS_PTRACE`, non-dumpable processes and already-traced processes restrict attachment.
- **Forgetting `no_new_privs`:** installing a seccomp filter without `CAP_SYS_ADMIN` requires it and returns `EACCES` otherwise.
- **Seccomp filter limits:** at most 4096 instructions per filter and 32768 across the thread's filter path; invalid BPF instructions or width modifiers fail with `EINVAL`.
- **`SECCOMP_RET_USER_NOTIF` without listener:** returns `ENOSYS`; closing the listener changes behavior; a higher-precedence action suppresses notifications.
- **vDSO blind spot:** seccomp and ptrace syscall tracing cannot see vDSO-only calls; time/getcpu restrictions need a different approach.
- **Filtering `ptrace` in sandboxes:** on kernels before 4.8 a tracer could escape seccomp; on modern kernels re-checking closes that hole, but allowing ptrace still expands the attack surface.

## Sources

- `seccomp(2)` — Linux man-pages 6.20: <https://man7.org/linux/man-pages/man2/seccomp.2.html>
- `ptrace(2)` — Linux man-pages 6.20: <https://man7.org/linux/man-pages/man2/ptrace.2.html>
- Linux kernel documentation, *Seccomp BPF*: <https://docs.kernel.org/userspace-api/seccomp_filter.html>
- `vdso(7)` — vDSO calls bypassing syscall entry: <https://man7.org/linux/man-pages/man7/vdso.7.html>
- Local headers: `/usr/include/linux/seccomp.h`, `/usr/include/linux/filter.h`, `/usr/include/sys/ptrace.h`, `/usr/include/linux/ptrace.h`; `/proc/sys/kernel/seccomp/*` read on Linux 7.2.9; documentation fetched 2026-12-22.

## Related

- [[signal_abi]] — `SIGSYS`, `siginfo_t` fields and signal delivery for `SECCOMP_RET_TRAP`
- [[syscalls]] — syscall entry/exit and seccomp/ptrace hooks
- [[vdso]] — vDSO fast paths invisible to seccomp and ptrace
- [[futex_abi]] — syscalls commonly filtered/traced and used for synchronization
- [[clone_tls_rseq]] — thread creation, `no_new_privs`, and tracing across clone
- [[uapi]] — userspace ABI evolution and kernel/user boundary rules
- [[abi]] — register calling convention behind ptrace register sets
- [[debugging_kernel]] — kernel-side debugging and tracing counterparts
