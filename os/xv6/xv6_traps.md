---
aliases:
- xv6 traps
- xv6 interrupts
- xv6 system calls
- x86 IDT
tags:
  - os
  - xv6
  - traps
  - interrupts
  - syscalls
  - cheatsheet
---

# xv6 traps: exceptions, interrupts and the system-call gate
> one IDT, 256 vectors, a trap frame built by assembly, and a C dispatcher that decides whether the event is a fault, an IRQ or a syscall

## 1. Three kinds of trap

On x86, the same hardware mechanism delivers three different events:

- **exceptions** — synchronous faults raised by an instruction (page fault, divide error, breakpoint);
- **interrupts** — asynchronous device events (timer, keyboard, disk);
- **system calls** — a deliberate `int` from user mode.

xv6 assigns vectors as follows:

| Vector range | Use |
|---|---|
| 0–31 | x86 exceptions |
| 32–63 | hardware interrupts (IRQs remapped) |
| 64 (`T_SYSCALL`) | system call from user mode |

The IDT has 256 gates. Each gate names a handler address, a code segment and a privilege level (DPL). A user program may execute `int 64` only because that gate has `DPL_USER`; device gates keep a lower DPL so user mode cannot invoke them directly.

## 2. From `int` to the C handler

```mermaid
flowchart LR
  u["user code"] -->|"int $0x40"| idt["IDT gate"]
  idt --> stub["vectors.S stub"]
  stub --> alltraps["alltraps: build trap frame"]
  alltraps --> c["trap(tf)"]
  c -->|"T_SYSCALL"| sys["syscall dispatch"]
  c -->|"IRQ / fault"| dev["device handler / fault"]
  sys --> ret["trapret"]
  dev --> ret
  ret -->|"iret"| u
```

The hardware pushes `ss`, `esp`, `eflags`, `cs` and `eip` on a privilege change. The assembly stub pushes the trap number and the remaining registers, producing a `struct trapframe`. `alltraps` saves the segment registers, loads the kernel data segment, and calls `trap(tf)`.

`trap()` is ordinary C. It reads `tf->trapno` and either:

- handles the system call (`T_SYSCALL`), storing the result back in `tf->eax`;
- handles a device interrupt and acknowledges the interrupt controller;
- handles a fault, often by killing the process;
- yields the CPU when appropriate.

`trapret` restores the registers and executes `iret`, which pops the hardware frame and returns to user mode at the saved `cs:eip`.

## 3. Interrupt versus trap gates

The gate type controls the interrupt flag:

- an **interrupt gate** clears `IF` on entry, so other interrupts are blocked until the handler returns;
- a **trap gate** leaves `IF` set, so higher-priority interrupts can still arrive.

The system-call gate is a trap gate: a syscall handler may run for a while and should not disable interrupts for its whole duration. Device gates are normally interrupt gates. Getting this wrong either loses interrupts or allows re-entrancy that the handler is not written for.

## 4. The system-call path

The user-side library places the syscall number in `%eax`, arguments in the usual registers, and executes `int T_SYSCALL`:

```asm
/* user-side x86 sketch, not built here */
	movl	$SYS_write, %eax
	movl	$1, %ebx
	movl	$buffer, %ecx
	movl	$length, %edx
	int	$0x40
	/* result is in %eax */
```

In the kernel, `syscall()` reads the number from `tf->eax`, bounds-checks it against the `syscalls[]` table, and calls the corresponding `sys_*` function. Arguments come from the trap frame (or from user memory through the process page table). The return value goes back into `tf->eax`; a negative value is the error convention.

`exec`, `fork`, `exit` and `wait` are ordinary entries in that table. Their semantics are covered in [[xv6_processes]].

## 5. Device interrupts

A device raises an IRQ; the interrupt controller maps it to a vector in 32–63. The handler:

1. reads the device status to find out why it interrupted;
2. services the device or queues work;
3. acknowledges the device and sends EOI to the interrupt controller;
4. wakes any process sleeping on the device's channel.

xv6's disk driver is the clearest example: a process calls `iderw()`, which sleeps on the buffer's channel; the disk interrupt handler completes the transfer, marks the buffer, and wakes the sleeper. The timer interrupt updates the tick counter and may cause a scheduling decision.

An interrupt handler must not sleep arbitrarily: it runs on the kernel stack of whatever process was interrupted and cannot block waiting for another process. xv6 keeps handlers short and uses `wakeup()` to hand work back to process context.

## 6. The trap frame and the kernel stack

`struct trapframe` is the saved user context: general registers, trap number, and the hardware frame. It lives at the top of the process's kernel stack. `switchuvm()` programs the TSS with that stack pointer, so the CPU knows where to build the frame on a privilege change.

Two invariants matter:

- the kernel stack must be valid before any trap can occur;
- the trap frame layout must match the assembly code that pushes and pops it.

The kernel stack is per-process and separate from the user stack, so a corrupted user stack cannot break the kernel's ability to handle the trap.

## 7. Pitfalls

- Setting `DPL_USER` on a device gate; user mode could invoke a device handler.
- Using an interrupt gate for the syscall and disabling interrupts for a long handler.
- Forgetting to acknowledge the interrupt controller; no further IRQs arrive.
- Returning through `iret` with a malformed frame; the CPU returns to the wrong address or privilege level.
- Reading user pointers directly in a trap handler without validating them against the process page table.
- Sleeping in an interrupt context or while holding a spinlock.
- Ignoring nested interrupts and re-entering a handler that assumes exclusive access.
- Forgetting that the syscall return value lives in `tf->eax`, not in a C return value from the assembly stub.

## Sources

- Russ Cox, Frans Kaashoek, Robert Morris, *xv6*, draft 4 Sep 2018: chapter 3 (traps, interrupts and drivers: IDT, trap gates, `int`, `iret`, trap frame, system-call path, device interrupt handling).
- xv6 source: `trap.c`, `trapasm.S`, `vectors.S`, `syscall.c`, `proc.c`.
- Intel 64 and IA-32 Architectures Software Developer's Manual, volume 3A, chapter 6 (interrupt and exception handling) and the IDT/gate descriptor definitions.
- The user-side `int $0x40` stub is an x86 sketch; xv6's actual stubs are generated in `usys.S`.

## Related

- [[xv6_processes]] — the process whose kernel stack holds the trap frame
- [[xv6_page_tables]] — the address space used when the handler touches user memory
- [[interrupts]] — Linux genirq, threading and interrupt context rules
- [[syscalls]] — the Linux syscall ABI and entry/exit hooks
- [[abi]] — calling conventions and the user/kernel register contract
