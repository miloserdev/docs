---
aliases:
- signal ABI
- rt_sigaction
- signal frame
- sigreturn
- ucontext
- sigaltstack
tags:
  - linux
  - kernel
  - signals
  - abi
  - syscalls
  - cheatsheet
---

# Signal ABI: handlers, signal frames and rt_sigreturn

> When a signal is delivered, the kernel builds an architecture-specific frame on the target thread's stack, points execution at the handler, and returns through a trampoline that calls rt_sigreturn() to restore the interrupted context

## 1. Delivery model

Signals are process-wide in disposition, but masks, pending signals and handlers run per thread:

- `sigaction()` sets a disposition for a signal number; dispositions are shared by all threads in the process;
- each thread has its own signal mask and pending set; a process-directed signal is delivered to one arbitrary thread that does not block it;
- `SIGKILL` and `SIGSTOP` cannot be caught, ignored or blocked;
- `execve()` resets caught signals to default; ignored signals remain ignored;
- a forked child inherits the parent's dispositions and mask;
- a handler runs on the selected thread's user stack (or an alternate signal stack with `SA_ONSTACK`).

The kernel does not call a C function directly. It constructs a **signal frame** containing the saved registers, signal mask, floating-point/vector state (architecture-dependent), optional `siginfo_t`, alternate-stack state and a return trampoline address. The handler returns to that trampoline, which invokes `rt_sigreturn(2)` to restore the frame.

## 2. `rt_sigaction()` and `struct sigaction`

The glibc `sigaction()` wrapper hides the kernel `rt_sigaction` syscall. The kernel call takes an extra signal-set size argument:

```text
rt_sigaction(signum, act, oldact, sigsetsize)
```

`sigsetsize` must match the kernel's expected size for `sigset_t`; a wrong size returns `EINVAL`. The glibc wrapper supplies the correct value and translates libc's larger signal-set representation; raw syscall users must use the kernel ABI size.

The `struct sigaction` fields visible to userspace are conceptually:

```c
struct sigaction {
    void (*sa_handler)(int);
    void (*sa_sigaction)(int, siginfo_t *, void *);
    sigset_t sa_mask;
    int sa_flags;
    void (*sa_restorer)(void);
};
```

- `sa_handler` is used when `SA_SIGINFO` is not set; it receives only the signal number.
- `sa_sigaction` is used with `SA_SIGINFO`; it receives `(signal, siginfo_t *, void *ucontext)`.
- `sa_mask` is added to the signal mask while the handler runs; the delivered signal itself is blocked too unless `SA_NODEFER` is set.
- `sa_restorer` is a libc/kernel signal-trampoline detail, not an application field; on architectures where the trampoline is in libc, glibc fills it and sets `SA_RESTORER`.
- `sa_flags` is a bit mask of behavior modifiers.

Important flags:

| Flag | Effect |
|---|---|
| `SA_SIGINFO` | Call the three-argument handler with `siginfo_t` and `ucontext_t` |
| `SA_ONSTACK` | Use the alternate signal stack installed with `sigaltstack()` |
| `SA_NODEFER` | Do not add the delivered signal to the mask during the handler |
| `SA_RESETHAND` | Reset disposition to default on handler entry |
| `SA_RESTART` | Restart certain interrupted syscalls instead of returning `EINTR` |
| `SA_RESTORER` | Kernel/libc flag indicating `sa_restorer` contains a trampoline |
| `SA_UNSUPPORTED` | Probe support for newer flag bits (Linux 5.11+) |
| `SA_NOCLDSTOP`, `SA_NOCLDWAIT` | `SIGCHLD` behavior controls |

`SA_RESTORER` is architecture/libc-specific: raw syscall users must not invent their own restorer without understanding the kernel and ABI requirements. Use libc's `sigaction()` unless implementing a C library or runtime.

## 3. `sigaltstack()` and alternate stacks

When the normal stack overflows or is corrupted (for example on `SIGSEGV`), the handler cannot run on it; an alternate signal stack is required.

```c
typedef struct {
    void  *ss_sp;     /* base address */
    int    ss_flags;  /* SS_DISABLE / SS_ONSTACK / SS_AUTODISARM */
    size_t ss_size;   /* bytes */
} stack_t;

int sigaltstack(const stack_t *ss, stack_t *old_ss);
```

- Set `ss.ss_sp` and `ss.ss_size` and use `SA_ONSTACK` when installing the handler.
- `SS_DISABLE` disables an existing alternate stack.
- `old_ss.ss_flags` can report `SS_ONSTACK` while the thread is executing on the alternate stack; you cannot change the stack while on it (`EPERM`).
- `SS_AUTODISARM` (Linux 4.7+) clears the alternate stack on handler entry and restores it on return, which makes `swapcontext()`/fibers safer.
- The size must be at least `MINSIGSTKSZ` (`ENOMEM` otherwise). `SIGSTKSZ` is a typical size; kernels expose the dynamic minimum via `AT_MINSIGSTKSZ` in the auxiliary vector (seen as `AT_MINSIGSTKSZ: 2032` on the authoring system).

An alternate stack is not extended automatically; exceeding its size is undefined behavior. The stack is removed by `execve`, inherited by `fork`, and cleared by a `clone` with `CLONE_VM` without `CLONE_VFORK`.

## 4. The signal frame, trampoline and `rt_sigreturn()`

```mermaid
sequenceDiagram
  participant U as interrupted thread (user)
  participant K as kernel
  participant H as signal handler
  participant R as restorer trampoline
  U->>K: signal/exception/syscall returns with pending signal
  K->>U: build signal frame on stack<br/>save regs, mask, FPU, siginfo, ucontext
  K->>H: set PC to handler, registers per ABI
  H->>H: run handler (async-signal-safe work)
  H->>R: return address lands in restorer
  R->>K: rt_sigreturn() syscall
  K->>K: validate frame, restore mask/regs/altstack
  K-->>U: resume at interrupted instruction
```

The frame is placed on the user stack (or the alternate stack) below the current stack pointer, with architecture-specific alignment and layout. It contains:

- the saved machine context (`sigcontext` / `ucontext_t`) needed to resume;
- the previous signal mask;
- floating-point, SIMD and other extended state required by the architecture;
- `siginfo_t` when `SA_SIGINFO` is used;
- a return address pointing to the **restorer trampoline**.

The restorer runs in userspace and invokes the `rt_sigreturn` syscall. The kernel validates the frame and restores the interrupted context. On some architectures the restorer is provided by libc (glibc sets `sa_restorer` and `SA_RESTORER` on those architectures); on others a vDSO symbol such as `__kernel_rt_sigreturn` (aarch64) or `__vdso_rt_sigreturn` (RISC-V) provides it.

Consequences:

- A handler cannot simply `return` to an arbitrary place: the compiler emits a normal return to the restorer, which performs the kernel ABI transition.
- Modifying the `ucontext_t` passed to an `SA_SIGINFO` handler changes the state restored by `rt_sigreturn` (registers, mask, stack); this is powerful and architecture-specific.
- Longjmp out of a signal handler can skip the restorer and leave signal masks/alternate stack state inconsistent unless the runtime handles it (`sigsetjmp`/`siglongjmp`).
- `SA_RESTORER` is not portable application API; the restorer must match the kernel's expectations for that architecture.

## 5. `siginfo_t` and `ucontext_t`

With `SA_SIGINFO`, the handler receives:

```c
void handler(int sig, siginfo_t *info, void *ucontext);
```

`struct siginfo_t` starts with fields present for all signals:

```c
int si_signo;   /* signal number */
int si_errno;   /* errno value, generally unused on Linux */
int si_code;    /* why the signal was sent */
```

The rest is a union whose valid fields depend on the signal and `si_code`:

- `kill()`/`sigqueue()`: `si_pid`, `si_uid`, payload in `si_value`;
- `SIGCHLD`: `si_pid`, `si_uid`, `si_status`, `si_utime`, `si_stime`;
- hardware faults (`SIGSEGV`, `SIGBUS`, `SIGILL`, `SIGFPE`, `SIGTRAP`): `si_addr` (and architecture/fault-specific fields such as `si_code`, `si_pkey`, `si_lower`, `si_upper`);
- `SIGIO`/`SIGPOLL`: `si_fd`, `si_band`;
- `SIGSYS` from seccomp: `si_call_addr`, `si_syscall`, `si_arch`, `si_code = SYS_SECCOMP`, `si_errno` containing `SECCOMP_RET_DATA`;
- ptrace events: `si_code = SIGTRAP | (PTRACE_EVENT_foo << 8)`.

`si_code` values include `SI_USER` (kill), `SI_KERNEL`, `SI_QUEUE`, `SI_TIMER`, `SI_TKILL`, `SEGV_MAPERR`, `SEGV_ACCERR`, and signal-specific constants. Read only the fields defined for that signal/`si_code`.

The third argument points to a `ucontext_t` (`void *` in the handler signature). It includes:

- `uc_mcontext` — architecture-specific saved general/FP/SIMD registers (`gregset_t`, `fpregset_t`);
- `uc_sigmask` — saved signal mask;
- `uc_stack` — the stack info at signal delivery;
- `uc_link` — context resumed when this context returns (for `getcontext`/`makecontext`).

The layout is architecture- and ABI-specific; never cast it to a custom struct expecting another architecture's layout. `getcontext(3)`/`setcontext(3)`/`swapcontext(3)` use the same context model.

## 6. Interrupted syscalls and `SA_RESTART`

If a signal arrives while a thread is blocked in a restartable system call:

1. the kernel may make the syscall return early;
2. the signal handler runs;
3. after the handler returns, the kernel decides whether to restart the syscall.

With `SA_RESTART`, many restartable calls are transparently restarted using the saved syscall state; otherwise the syscall returns `-1` with `errno = EINTR`. Internally, restartable calls return `-ERESTARTSYS` from the syscall implementation, and `restart_syscall(2)` can resume the operation after the handler. Some calls are never restarted, some are only restartable in certain phases, and ptrace can observe the restart as `ERESTARTNOINTR`/`ERESTART*` codes.

This behavior is part of the syscall ABI: a handler must be prepared for `EINTR` unless the call's `SA_RESTART` behavior is known to cover it, and blocking loops should retry on `EINTR`.

## 7. Verified example: `SA_SIGINFO` + alternate stack

```c
#define _GNU_SOURCE
#include <signal.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>

static volatile sig_atomic_t seen;

static void handler(int sig, siginfo_t *si, void *ctx)
{
    (void)ctx;
    seen = sig;
    printf("sig=%d code=%d addr=%p\n", sig, si->si_code, si->si_addr);
}

int main(void)
{
    stack_t ss = { .ss_sp = malloc(SIGSTKSZ), .ss_size = SIGSTKSZ, .ss_flags = 0 };
    if (!ss.ss_sp || sigaltstack(&ss, NULL)) return 1;
    struct sigaction sa;
    memset(&sa, 0, sizeof(sa));
    sa.sa_sigaction = handler;
    sa.sa_flags = SA_SIGINFO | SA_ONSTACK;
    sigemptyset(&sa.sa_mask);
    if (sigaction(SIGSEGV, &sa, NULL)) return 1;
    raise(SIGSEGV);
    printf("seen=%d\n", (int)seen);
    free(ss.ss_sp);
    return 0;
}
```

The authoring host compiled and ran this with GCC 16.2 (`-O2 -Wall -Wextra`); it printed `sig=11 code=-6 addr=...` and `seen=11`. `raise()` produces a thread-directed signal rather than a hardware fault, so `si_addr` is not a fault address in this case; real faults populate signal-specific fields.

Checking auxiliary values:

```bash
LD_SHOW_AUXV=1 /bin/true | grep -E 'AT_MINSIGSTKSZ|AT_SYSINFO_EHDR'
```

## 8. Pitfalls

- **Returning from a handler after modifying the stack/context:** normal return uses the restorer; longjmp or stack switching without restoring the frame breaks signal state.
- **Calling non-async-signal-safe functions:** `printf`, `malloc` and most libc functions are unsafe in handlers; see `signal-safety(7)`. Save/restore `errno` if the handler touches it.
- **Using the normal stack for stack-overflow recovery:** a `SIGSEGV` from stack exhaustion needs `sigaltstack()` + `SA_ONSTACK`; otherwise the handler cannot run.
- **Too-small alternate stack:** `sigaltstack()` rejects size below `MINSIGSTKSZ`; exceeding the configured stack is undefined.
- **Assuming a fixed signal-frame layout:** `ucontext_t`/`sigcontext` differ by architecture, ABI and kernel version; never serialize or hand-parse frames portably.
- **Setting `sa_restorer` in an application:** leave `SA_RESTORER`/trampoline management to libc; raw kernel users need architecture-specific restorers.
- **Wrong `sigsetsize` in a raw `rt_sigaction`:** the kernel rejects an unexpected size with `EINVAL`.
- **Ignoring `EINTR`:** without `SA_RESTART` (or for non-restartable calls), blocking syscalls can fail with `EINTR`; retry explicitly where appropriate.
- **`SA_NODEFER` surprises:** the same signal can re-enter the handler and recurse; block it in `sa_mask` unless recursion is intended.
- **Changing `ucontext` blindly:** modifying saved registers/PC can skip cleanup or corrupt the restored ABI; use only with architecture-aware intent.
- **Confusing process and thread signals:** `kill()` targets a process (arbitrary eligible thread); `tgkill()`/`pthread_kill()` targets a specific thread; masks and handlers are per-thread/per-process as described.
- **vDSO/restorer differences:** a signal restorer is not a normal exported syscall; do not call it directly or assume it exists at a fixed symbol on every architecture.

## Sources

- `sigaction(2)` / `rt_sigaction(2)` — Linux man-pages 6.20: <https://man7.org/linux/man-pages/man2/rt_sigaction.2.html>
- `sigaltstack(2)` — Linux man-pages 6.20: <https://man7.org/linux/man-pages/man2/sigaltstack.2.html>
- `sigreturn(2)` and `signal(7)` — Linux man-pages: <https://man7.org/linux/man-pages/man2/sigreturn.2.html>, <https://man7.org/linux/man-pages/man7/signal.7.html>
- `signal-safety(7)` — async-signal-safe functions: <https://man7.org/linux/man-pages/man7/signal-safety.7.html>
- Local headers: `/usr/include/asm-generic/signal-defs.h`, `/usr/include/asm-generic/signal.h`, `/usr/include/asm-generic/ucontext.h`, `/usr/include/linux/auxvec.h`; compiled/run `sigaction` + `sigaltstack` demo on Linux 7.2.9 with GCC 16.2.
- Kernel source paths: `arch/x86/kernel/signal.c`, `arch/arm64/kernel/signal.c`, `arch/riscv/kernel/signal.c`, `include/uapi/asm-generic/signal.h`; docs fetched 2026-12-22.

## Related

- [[elf_loader]] — exec resets caught signals and sets up the process stack and auxv
- [[vdso]] — `__kernel_rt_sigreturn` signal restorer on some architectures
- [[seccomp_ptrace_abi]] — SIGSYS, ptrace signal stops and syscall-stop interaction
- [[clone_tls_rseq]] — thread creation, signal masks and per-thread state
- [[processes_signals]] — user-space signal handling, fork/exec and lifetime
- [[syscalls]] — syscall entry/exit and restart semantics
- [[abi]] — calling convention and architecture-specific register/context layout
- [[uapi]] — kernel/userspace ABI evolution rules for signal interfaces
