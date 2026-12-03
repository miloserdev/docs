---
aliases:
- MTX system calls
- MTX INT 0x80
- MTX user mode
tags:
  - os
  - mtx
  - syscalls
  - x86
  - kernel
  - cheatsheet
---

# MTX system calls: INT 0x80 and the user/kernel boundary
> a user image runs in its own segment; `INT 0x80` switches to the kernel stack, `kcinth` dispatches by syscall number, and `goUmode` returns

## 1. Two modes, two address spaces

MTX starts processes in kernel mode and later adds user mode. In user mode the CPU executes the process's own image (code, data and stack); in kernel mode all processes share the kernel code and data but each has its own kernel stack.

A user process enters the kernel only through a controlled event:

- an **exception** (invalid instruction, fault);
- an **interrupt** (timer, device);
- a **system call** (`INT n`).

This note follows the syscall path. The user image cannot call kernel functions directly: it must cross the privilege boundary through the IDT.

## 2. The vector

MTX uses `INT 0x80` for system calls, the same vector convention as Linux and xv6. The IDT gate for vector `0x80` is installed with DPL 3 so user mode is allowed to execute it; device IRQ gates keep a lower DPL. In protected mode the gate is an interrupt gate (interrupts disabled on entry) or a trap gate (interrupts enabled), depending on how much the kernel wants to allow nesting.

The entry point `int80h()` is architecture-specific assembly. It:

1. receives the hardware frame the CPU pushed on the kernel stack;
2. saves the remaining general-purpose and segment registers;
3. calls the C dispatcher `kcinth()`;
4. restores the user frame and returns with `iret`/`goUmode`.

```mermaid
sequenceDiagram
  participant u as user process
  participant idt as IDT 0x80
  participant asm as int80h
  participant c as kcinth
  participant k as kernel function
  u->>idt: INT 0x80 (number + args)
  idt->>asm: kernel stack frame
  asm->>c: saved trap frame
  c->>k: dispatch by number
  k-->>c: result / -errno
  c-->>asm: write return value
  asm-->>u: iret / goUmode
```

## 3. Passing arguments

In the early real-mode MTX the syscall stub pushes the arguments and the syscall number on the user stack; `int80h` saves the CPU registers into the same frame, and the C handler reads the number and arguments from known frame offsets. In protected mode the frame is built on the process's kernel stack instead, but the idea is the same: the syscall number and arguments are a structured frame that both the assembly stub and the C dispatcher agree on.

A user-side stub looks like this conceptually:

```c
/* user-side sketch, not compiled */
static int syscall3(int num, int a, int b, int c)
{
	int ret;
	__asm__ volatile("int $0x80"
	                 : "=a"(ret)
	                 : "a"(num), "b"(a), "c"(b), "d"(c)
	                 : "memory");
	return ret;
}

int getpid(void) { return syscall3(SYS_getpid, 0, 0, 0); }
```

The exact register assignment is part of the MTX ABI; the kernel reads the frame rather than trusting a C calling convention, because the user and kernel may use different stacks and segment registers.

## 4. Dispatch

`kcinth()` reads the syscall number from the frame, bounds-checks it against the syscall table, and calls the corresponding kernel function:

```c
/* kernel-side sketch */
int kcinth(void)
{
	int num = get_syscall_number();
	if (num < 0 || num >= NSYSCALL)
		return -1;
	return syscall_table[num]();
}
```

MTX exposes process-management calls such as `getpid`, `kfork`, `kexit`, `kwait`, `exec`, `ps` and priority changes. Later chapters add file and device calls. The return value is written back into the saved user register slot so the user stub can return it.

Arguments that are user pointers must be validated against the user image before the kernel follows them. A syscall that copies a string or a structure must check the range and the user/supervisor boundary; a bad pointer returns an error instead of faulting the kernel.

## 5. fork, exec and wait

The syscall layer is what turns the kernel primitives from [[mtx_processes]] into a Unix-like interface:

- `fork` creates a child and returns twice: child pid in the parent, 0 in the child;
- `exec` replaces the caller's image with a flat binary or ELF file; on success it does not return to the old image;
- `wait` waits for a dead child, collects its status and releases the zombie;
- `exit` terminates the caller and hands its status to the parent.

The user-side `fork`/`exec`/`wait` functions are thin stubs over `INT 0x80`. The kernel side must preserve the file descriptor table, current directory and other resources according to the chosen semantics.

## 6. Returning to user mode

`goUmode` (or the protected-mode equivalent) restores the user segment registers, stack pointer and flags from the saved frame and executes `iret`. The process resumes at the instruction after `INT 0x80` with the return value in the saved register.

A process that has never run in user mode is started by fabricating the same kind of frame: a saved user context plus a kernel resume frame. This is why the kernel stack layout must be defined precisely; starting a process and resuming one after a syscall use the same mechanism.

## 7. Protected mode differences

In 32-bit protected mode the CPU switches to the kernel stack using the TSS, the kernel runs with its own segment/paging state, and the syscall gate must have DPL 3. MTX's protected-mode versions add GDT/IDT setup, IRQ remapping and paging; the syscall concept stays the same, but the frame contains the protected-mode selectors and the kernel stack pointer is no longer a user-stack address.

The final PMTX version supports flat binaries and ELF images, sets page protections for code/data, and uses the same `INT 0x80` entry.

## 8. Pitfalls

- Installing the syscall gate with DPL 0; user mode cannot execute it.
- Trusting user pointers without checking the user address range.
- Forgetting to save/restore all registers the user expects to survive a syscall.
- Returning through the wrong stack frame (user vs kernel) or with a corrupted `iret` frame.
- Treating a syscall as a normal C call across the user/kernel boundary; the calling convention and stack are different.
- Forgetting that `exec` does not return on success, or that `fork` returns twice.
- Allowing interrupts in a critical syscall path without protecting the data it touches.
- Assuming a syscall number is stable across MTX versions; the table grows as chapters add functionality.

## Sources

- K.C. Wang, *Design and Implementation of the MTX Operating System*, Springer 2015: chapter 5 (user mode, system calls, `int80h`/`kcinth`, fork/exec/vfork, threads) and chapter 14 (protected-mode IDT/TSS and syscall gates).
- MTX source discussed in the book: `ts.s`/`int80h`, `t.c` (`kcinth`), `syscall` table and the protected-mode kernel tree.
- The user and kernel stubs are original sketches based on the book's mechanism; they are not compiled here.

## Related

- [[mtx_processes]] — the PROC state and fork/exit/wait primitives the syscalls expose
- [[syscalls]] — the Linux syscall ABI, entry/exit hooks and negative-errno convention
- [[abi]] — calling conventions and why user/kernel frames differ
- [[xv6_traps]] — a different teaching kernel's `int`-based syscall path
