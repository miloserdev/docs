---
aliases:
- Linux system calls
- SYSCALL_DEFINE
- syscall entry
- syscall ABI
tags:
  - linux
  - kernel
  - syscalls
  - abi
  - userspace
  - cheatsheet
---

# System calls: the controlled boundary between user and kernel
> the instruction and registers are architecture-specific; the kernel side is a generated table entry, a checked argument copy, and a negative-errno return

## 1. The boundary

A system call is the only supported way for unprivileged code to ask the kernel to do something: open a file, map memory, create a task, send a signal. The CPU switches to a higher privilege level, the kernel saves the user context, dispatches by syscall number, runs the implementation, and returns to user mode.

The user/kernel interface is an ABI: syscall numbers, argument registers, structure layouts and error conventions are stable across kernel versions. That stability is why new interfaces add flags and size fields instead of changing old signatures.

## 2. Architecture calling conventions

| ABI | Instruction | Number | Arguments | Return |
|---|---|---|---|---|
| x86-64 | `syscall` | `rax` | `rdi`, `rsi`, `rdx`, `r10`, `r8`, `r9` | `rax` |
| arm64 | `svc #0` | `w8` | `x0`–`x5` | `x0` |
| RISC-V | `ecall` | `a7` | `a0`–`a5` | `a0` |

On x86-64 the `syscall` instruction clobbers `rcx` and `r11` (they hold the return RIP and RFLAGS), which is why the fourth argument uses `r10`, not `rcx`. The kernel returns a non-negative result on success and a **negative errno** value on failure in the return register.

The C library wrapper translates that convention: if the raw return is in the range −4095..−1, it stores `-ret` in `errno` and returns −1. Code that invokes a syscall directly with `syscall(2)` must do the same check; it must not assume the kernel sets `errno`.

## 3. What the kernel implements

The generic implementation is written with a macro that encodes the number of arguments:

```c
/* kernel-side sketch; not compiled here */
SYSCALL_DEFINE2(xyzzy, int, arg1, unsigned long, arg2)
{
	if (arg1 < 0)
		return -EINVAL;
	/* copy from user, validate, do the work */
	return 0;
}
```

The macro generates the `sys_xyzzy` entry point and metadata used by tracing and syscall-table generation. Supporting pieces:

- a prototype in `include/linux/syscalls.h`;
- an entry in the architecture's syscall table (`arch/x86/entry/syscalls/syscall_64.tbl`, `scripts/syscall.tbl` for the generic table);
- a fallback stub in `kernel/sys_ni.c` returning `-ENOSYS` when the feature is not configured;
- a `CONFIG_*` option if the functionality is optional;
- a compat entry (`COMPAT_SYSCALL_DEFINEn`) when 32-bit user space passes different pointer or `long` sizes.

Since 6.11, many architectures (including arm64 and RISC-V) generate their tables from `scripts/syscall.tbl`; x86 still has its own tables. Adding a syscall is an ABI commitment, so it also needs a selftest and a man page.

## 4. Entry and exit

The architecture entry code saves the user registers, then calls generic hooks:

```text
user -> syscall instruction
     -> arch entry (pt_regs)
     -> syscall_enter_from_user_mode()
          seccomp filter, ptrace, audit, tracing
     -> sys_xyzzy(...)
     -> syscall_exit_to_user_mode()
          pending signals, task_work, need_resched, tracing
     -> return to user mode
```

`seccomp` can reject, trap or stop a syscall before it runs (and user notification can emulate it); `ptrace` can stop a tracee at entry and exit; the audit subsystem can record calls. On exit, the kernel handles work that must happen before returning to user mode: delivering signals, running task_work callbacks, and scheduling if `TIF_NEED_RESCHED` is set.

Internal restart is a kernel convention: a blocking syscall can return `-ERESTARTSYS` to the entry code, which arranges a restart via the task's `restart_block` (or returns `-EINTR` to user space). A user-visible syscall implementation returns `-EINVAL`, `-EFAULT`, `-ENOSYS` and friends, never a positive errno.

## 5. User pointers and validation

Arguments that point into user space are marked `__user` and must be copied with the checked helpers:

```c
/* kernel-side sketch */
struct xyzzy_args args;
if (copy_from_user(&args, uargs, sizeof args))
	return -EFAULT;
```

Do not dereference a user pointer directly. `copy_from_user()`/`copy_to_user()` handle page faults, access checks and the architecture's user-access rules (on arm64, the PAN/uaccess machinery from [[memory_attributes]] and [[permissions_and_af]]). Validate lengths, flags and object identity before using the copied values.

## 6. A verified example: raw syscalls from user space

```c
#define _GNU_SOURCE
#include <stdio.h>
#include <sys/syscall.h>
#include <unistd.h>

#if defined(__x86_64__)
static long raw_getpid(void)
{
	long ret;
	__asm__ volatile("syscall"
	                 : "=a"(ret)
	                 : "a"((long)SYS_getpid)
	                 : "rcx", "r11", "memory");
	return ret;
}
#endif

int main(void)
{
	long pid = syscall(SYS_getpid);
	printf("syscall(getpid)=%ld\n", pid);

#if defined(__x86_64__)
	printf("raw getpid=%ld\n", raw_getpid());
#endif

	const char msg[] = "hello from a raw write\n";
	long n = syscall(SYS_write, 1, msg, sizeof msg - 1);
	printf("write returned %ld\n", n);
	return 0;
}
```

Compiled and run with GCC 16.2 on x86-64. The libc `syscall()` wrapper handles the register convention and `errno`; the inline-assembly version exercises the raw `syscall` instruction and must be adapted (`svc #0`/`ecall`) on other architectures.

## 7. Compat and restart

A 64-bit kernel can run 32-bit binaries. When a syscall argument is a pointer to a pointer, a varying-size integer (`long`, `off_t`, `time_t`) or a structure containing one, the kernel needs a compat implementation. The compat entry receives 32-bit values and converts them; it is selected by the architecture table, not by the syscall number the application sees.

`clone3`, `openat2`, `futex_waitv` and `sched_setattr` are examples of newer extensible interfaces: a structure with a size field allows adding fields while keeping old binaries working. A syscall that returns a file descriptor should offer an `O_CLOEXEC`-equivalent flag to close the fork/exec race.

## 8. Adding a syscall: the short version

1. Decide that a syscall is the right interface (a filesystem, `ioctl`, `sysfs`, `fcntl` or `prctl` may fit better).
2. Design for extension: flags with unknown-bit checks, or a size-prefixed structure.
3. Implement with `SYSCALL_DEFINEn`, a prototype, a table entry, a `-ENOSYS` stub and a `CONFIG` option.
4. Add a compat entry if 32-bit layouts differ.
5. Add a selftest and a man page; the ABI must be supported indefinitely.

## 9. Pitfalls

- Returning `-1` from a syscall implementation; that encodes `EPERM`, not a generic failure. Return the specific `-errno`.
- Returning a positive error code; user space will treat it as success.
- Dereferencing a `__user` pointer instead of copying it.
- Forgetting `copy_from_user()` can fail; check the return value.
- Sleeping, taking a mutex or calling a blocking allocation in atomic context.
- Calling `sys_*` functions from elsewhere in the kernel; use a `ksys_*` helper.
- Changing a syscall's number or argument layout after it ships.
- Ignoring 32-bit compat layouts and pointer sizes.
- Assuming `syscall(2)` sets `errno` on a negative raw return; it does for the libc wrapper, but raw assembly does not.

## Sources

- Robert Love, *Linux Kernel Development*, 3rd ed., chapter 5 (system calls) — handlers, arguments, context and the syscall table.
- Linux kernel documentation, *Adding a New System Call*: <https://docs.kernel.org/process/adding-syscalls.html>
- `syscall(2)` man page, architecture calling-convention tables: <https://man7.org/linux/man-pages/man2/syscall.2.html>
- Current kernel source: `include/linux/syscalls.h`, `kernel/sys_ni.c`, `scripts/syscall.tbl`, `arch/x86/entry/syscalls/`.
- Verified with GCC 16.2 on x86-64; the raw `syscall`/`syscall(2)` example was compiled and run.

## Related

- [[abi]] — syscall ABI, calling conventions, struct layout and symbol versions
- [[arch_psabi]] — process-level calling conventions for x86-64, AArch64 and RISC-V contrasted with the syscall boundary
- [[uapi]] — UAPI headers, userspace ABI evolution rules and `headers_install`
- [[elf_loader]] — `execve`, binfmt handlers, ELF mapping and auxiliary vector
- [[vdso]] — userspace fast-path kernel code and vvar data
- [[processes_scheduling]] — `clone`/`clone3` create the tasks the scheduler manages
- [[character_devices]] — `ioctl` as the alternative interface for device-specific operations
- [[kernel_modules]] — where kernel-side syscall helpers and context rules apply
- [[signal_abi]] — `rt_sigaction`, signal frames and `rt_sigreturn`
- [[clone_tls_rseq]] — `clone`/`clone3`, TLS and restartable sequences
- [[seccomp_ptrace_abi]] — syscall filtering, tracing and syscall-stop ABI
- [[io_uring]] — shared-ring asynchronous syscall interface
