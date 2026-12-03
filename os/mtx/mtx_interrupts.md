---
aliases:
- MTX interrupts
- MTX PIC and IDT
- MTX timer
tags:
  - os
  - mtx
  - interrupts
  - x86
  - drivers
  - cheatsheet
---

# MTX interrupts: the 8259 PIC, the vector table and the timer
> devices assert IRQ lines, the PIC picks the highest priority, the CPU vectors through the IDT, and the handler must acknowledge the controller

## 1. Two interrupt lines

On x86 the CPU has two external interrupt inputs:

- **NMI** — non-maskable; the CPU always accepts it;
- **INTR** — maskable; accepted only when the `IF` flag is set.

`CLI` clears `IF`, `STI` sets it. A masked INTR stays pending until `IF` becomes 1 again. This is the foundation of critical sections in an early kernel: disable interrupts around a short shared update.

## 2. The 8259 PIC

A PC has two cascaded 8259 programmable interrupt controllers:

- master: IRQ0–IRQ7;
- slave: IRQ8–IRQ15, cascaded into master IRQ2.

IRQ0 has the highest priority. The PIC is a priority encoder: it forwards the highest-priority pending IRQ to INTR and blocks the same or lower priorities until the handler acknowledges it. The mask register (`0x21` master, `0xA1` slave) enables individual lines: bit `n = 0` enables IRQn.

At the end of the handler the software must write **EOI** to the PIC control register (`0x20`/`0xA0`). Without EOI, no further interrupts of the same or lower priority are delivered.

```mermaid
flowchart LR
  dev["device asserts IRQ"] --> pic["8259 priority encoder"]
  pic -->|"INTR"| cpu["CPU (IF=1)"]
  cpu --> vec["vector from PIC"]
  vec --> idt["IDT entry"]
  idt --> h["handler: save regs, service device"]
  h --> eoi["write EOI"]
  eoi --> iret["iret"]
```

## 3. Vectors

In real mode the BIOS leaves the PIC vectors at:

- master IRQ0–7 → `0x08`–`0x0F`;
- slave IRQ8–15 → `0x70`–`0x77`.

The vector table lives at the bottom of memory: entry `n` is a `[PC, CS]` pair at `4*n`. The CPU saves `[flags, CS, PC]` on the current stack, clears `IF` (and the trap flag), loads the new `CS:PC`, and starts the handler.

In 32-bit protected mode the table is the **IDT**, and MTX remaps the PIC IRQs to vectors `0x20`–`0x2F` so they no longer collide with CPU exceptions. Each gate carries a handler address, a code selector and a DPL. Device IRQ gates use DPL 0; the syscall vector `0x80` uses DPL 3.

## 4. Handler flow

An MTX interrupt entry stub saves the CPU registers on the current kernel stack, calls the C handler, and returns through `iret`. The C side:

1. identifies the IRQ/vector;
2. services the device (read status, move data, wake a sleeper);
3. sends EOI to the PIC (and to the slave first when the IRQ came from the slave);
4. returns; the assembly stub restores registers and executes `iret`.

```c
/* MTX-style sketch */
void irq_handler(int irq)
{
	if (irq == IRQ_TIMER) {
		tick++;
		wakeup(&timer_queue);
	} else if (irq == IRQ_KEYBOARD) {
		int c = read_keyboard();
		wakeup(&kbd_queue);
	} else if (irq == IRQ_IDE) {
		ide_interrupt();
	}
	/* EOI is architecture-specific: slave first, then master */
}
```

An interrupt handler runs on the kernel stack of whatever process was interrupted. It must not sleep or block waiting for another process; it should do the minimum and use `wakeup` to hand work to process context.

## 5. The timer

The PC timer is an 8253 with three channels. Channel 0 is wired to IRQ0 (vector 8 in real mode). MTX programs it to about 60 ticks per second. Each tick:

- increments the system tick counter;
- decrements the running process's time slice;
- wakes any sleeper whose timeout expired;
- may set a "switch process" flag.

The tick is the heartbeat of both the scheduler and `sleep` timeouts. A timer handler that does too much work delays every other interrupt and every runnable process.

## 6. Device drivers

MTX's console, keyboard, printer, serial, floppy and IDE drivers all follow the same rule:

- the interrupt handler reads or writes the device registers and acknowledges the device;
- a process that needs to wait for I/O sleeps on a device channel;
- the handler wakes the channel when the transfer completes;
- a driver that needs more time defers work instead of sleeping in the handler.

The keyboard and IDE paths are the clearest examples: the interrupt says "a byte arrived" or "the disk transfer finished"; the sleeping reader is woken and continues in process context.

## 7. Pitfalls

- Forgetting EOI; the PIC stops delivering the same or lower-priority interrupts.
- Sending EOI in the wrong order for a slave IRQ (slave first, then master).
- Sleeping or blocking inside an interrupt handler.
- Re-enabling interrupts too early in a critical section.
- Using the real-mode vector table assumptions in protected mode; the IDT and GDT/TSS must be set up.
- Installing a device gate with DPL 3; user mode could invoke it.
- Letting the timer handler run long; it delays every other IRQ and the scheduler.
- Assuming IRQ numbers are the same before and after the protected-mode remap.

## Sources

- K.C. Wang, *Design and Implementation of the MTX Operating System*, Springer 2015: chapter 8 (interrupts, 8259 PIC, vectors, interrupt processing, timer and timer service), chapter 10 (device drivers), chapter 14.3 (protected-mode interrupt and exception processing).
- Intel 8259A and 8253/8254 datasheets; Intel 64 and IA-32 SDM for the interrupt/IDT model.
- The handler pseudocode is an original summary; it is not compiled here.

## Related

- [[mtx_scheduling]] — the timer tick that drives time slices and preemption
- [[mtx_processes]] — the kernel stack on which an interrupt handler runs
- [[mtx_syscalls]] — the `INT 0x80` gate and the protected-mode IDT
- [[interrupts]] — Linux genirq, threaded handlers and interrupt context rules
- [[xv6_traps]] — a different teaching kernel's IDT and trap path
