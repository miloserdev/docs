---
aliases:
- Linux interrupts
- request_threaded_irq
- IRQ top half bottom half
- genirq
tags:
  - linux
  - kernel
  - interrupts
  - irq
  - drivers
  - cheatsheet
---

# Interrupts: hardirq, threaded handlers and the genirq layer

> the hardirq handler must be short and cannot sleep; a threaded handler runs in process context, and genirq owns the descriptor, flow and chip abstraction

## 1. The path of an interrupt

When a device raises an interrupt:

1. the CPU traps to the architecture entry code;
2. the interrupt controller identifies the line;
3. genirq looks up the `irq_desc` and runs its flow handler;
4. the flow handler calls the registered action (`struct irqaction`);
5. the driver's handler services the device and returns `irqreturn_t`.

The driver-facing API is small; the flow handler and `irq_chip` hide whether the controller is level, edge, MSI or per-CPU.

```mermaid
flowchart LR
  dev["device raises IRQ"] --> ctrl["interrupt controller"]
  ctrl --> flow["genirq flow handler"]
  flow --> primary["primary handler (hardirq)"]
  primary -->|IRQ_WAKE_THREAD| thread["threaded handler (process context)"]
  primary -->|IRQ_HANDLED| done["done"]
  thread --> done
```

## 2. Descriptors, chips and domains

- **`irq_desc`** — one per Linux IRQ number: state, lock, flow handler, action list.
- **`irq_chip`** — low-level controller operations: mask, unmask, ack, EOI, set type, set affinity.
- **`irq_domain`** — maps a hardware IRQ number (`hwirq`) to a Linux IRQ number (`virq`); device tree and ACPI describe the wiring through domains.
- **`irqaction`** — one registered handler: function, thread function, flags, name, `dev_id`.

A driver normally never touches `irq_chip` or `irq_domain` directly; it gets an IRQ number from the bus/device tree and calls `request_irq()` or `request_threaded_irq()`.

## 3. Registering a handler

```c
/* kernel-side sketch; not compiled here */
#include <linux/interrupt.h>
#include <linux/platform_device.h>

struct demo {
	void __iomem *base;
};

static irqreturn_t demo_hardirq(int irq, void *dev_id)
{
	struct demo *d = dev_id;

	/* read/clear the device source; no sleeping, no blocking locks */
	if (!demo_pending(d))
		return IRQ_NONE;          /* not ours (shared IRQ) */
	demo_ack(d);
	return IRQ_WAKE_THREAD;           /* run demo_thread() */
}

static irqreturn_t demo_thread(int irq, void *dev_id)
{
	struct demo *d = dev_id;

	/* process context: may sleep, take mutexes, do I2C/SPI transfers */
	demo_process(d);
	return IRQ_HANDLED;
}

static int demo_probe(struct platform_device *pdev)
{
	struct demo *d = platform_get_drvdata(pdev);
	int irq = platform_get_irq(pdev, 0);
	if (irq < 0)
		return irq;

	return devm_request_threaded_irq(&pdev->dev, irq,
	                                 demo_hardirq, demo_thread,
	                                 IRQF_TRIGGER_RISING | IRQF_ONESHOT,
	                                 "demo", d);
}
```

`request_irq(irq, handler, flags, name, dev_id)` registers a single handler that runs in hardirq context. `request_threaded_irq(irq, handler, thread_fn, flags, name, dev_id)` registers a primary handler and a threaded handler:

- the primary handler runs in hardirq context and should be short;
- returning `IRQ_WAKE_THREAD` schedules `thread_fn` in a kernel thread;
- returning `IRQ_HANDLED` without waking the thread is valid when the primary did all the work;
- a `NULL` primary handler installs the default primary that only wakes the thread.

`devm_request_threaded_irq()` ties the registration to the device lifetime, so `remove()` does not need an explicit `free_irq()`.

## 4. Top half and bottom half

| Context | Can sleep? | Typical work |
|---|---|---|
| hardirq (primary handler) | no | read/clear the device, capture a timestamp, queue work |
| threaded IRQ | yes | bus transfers, mutexes, allocations with `GFP_KERNEL` |
| softirq | no | deferred networking/block work, per-CPU processing |
| tasklet | no | legacy deferred work; prefer threaded IRQs or workqueues |
| workqueue | yes | general deferred work in process context |

A hardirq handler cannot call `kmalloc(GFP_KERNEL)`, take a mutex, or wait for I/O. Use `GFP_ATOMIC`/`GFP_NOWAIT` for small emergency allocations, or defer the work to a threaded handler or workqueue.

`IRQF_ONESHOT` keeps the interrupt line masked until the threaded handler finishes, which is what most level-triggered devices need when the thread re-enables the source. Without it, the line can fire again before the thread has cleared the device.

## 5. Flags that matter

| Flag | Effect |
|---|---|
| `IRQF_SHARED` | multiple actions share one line; every handler must return `IRQ_NONE` when the interrupt is not its own, and each `dev_id` must be unique |
| `IRQF_ONESHOT` | keep the line masked until the threaded handler completes |
| `IRQF_TRIGGER_RISING` / `FALLING` / `HIGH` / `LOW` | set the trigger type when firmware does not describe it |
| `IRQF_NO_AUTOEN` | do not enable the IRQ automatically at request time |
| `IRQF_NO_THREAD` | prevent forced threading (relevant on `PREEMPT_RT`) |
| `IRQF_NO_SUSPEND` | keep the IRQ enabled across system suspend |

Trigger flags are normally taken from device tree or ACPI. Setting them by hand on a shared or firmware-described line can conflict with the controller configuration.

## 6. Context and locking

- Use `spin_lock_irqsave()` / `spin_unlock_irqrestore()` when the same data is touched by a hardirq handler and process context.
- `local_irq_save()`/`local_irq_restore()` disable interrupts on the local CPU; they do not protect against other CPUs.
- `disable_irq()` waits for a running handler and may sleep; `disable_irq_nosync()` does not wait.
- `synchronize_irq()` waits for handlers on other CPUs and may sleep.
- `free_irq()` may sleep; call it from process context (or rely on devres).
- `in_interrupt()`, `in_hardirq()` and `in_serving_softirq()` tell you which context you are in; use them for assertions, not as a locking strategy.

A common bug is taking a mutex in a hardirq handler or calling a function that may sleep because it allocates with `GFP_KERNEL`.

## 7. Affinity and observability

On SMP, an interrupt has an affinity mask. Managed interrupts (MSI/MSI-X allocated by the kernel) are spread automatically; drivers can provide a hint with `irq_set_affinity_hint()`, which does not change the mask. `irq_set_affinity_and_hint()` sets both.

Useful user-space views:

```bash
cat /proc/interrupts
cat /proc/irq/42/smp_affinity_list
```

`/proc/interrupts` shows per-CPU counts and the registered action names. A line that stops incrementing can indicate a masked source, a wrong trigger type, or a handler that never returns `IRQ_HANDLED`.

```c
/* user-space sketch: print the first lines of /proc/interrupts */
#include <stdio.h>

int main(void)
{
	FILE *f = fopen("/proc/interrupts", "r");
	if (!f)
		return 1;
	char line[256];
	for (int i = 0; i < 10 && fgets(line, sizeof line, f); i++)
		fputs(line, stdout);
	fclose(f);
	return 0;
}
```

The user-space program is compiled and run; the kernel module above is a sketch because building it requires kernel headers and a target tree.

## 8. Pitfalls

- Sleeping in a hardirq handler: mutex, `GFP_KERNEL` allocation, `copy_to_user`, or a blocking bus transfer.
- Forgetting to clear the device's interrupt source; the line fires forever.
- Returning `IRQ_HANDLED` from a shared handler that did not actually handle the interrupt.
- Sharing an IRQ without a unique `dev_id` or without checking ownership.
- Missing `IRQF_ONESHOT` on a level-triggered threaded IRQ, causing an interrupt storm.
- Calling `disable_irq()` from atomic context; it may sleep.
- Freeing the device before `free_irq()`/devres has synchronized the handler.
- Assuming the primary handler always needs to do the work; a threaded handler is often the safer default.
- Using tasklets for new code; they are legacy compared with threaded IRQs and workqueues.

## Sources

- Robert Love, *Linux Kernel Development*, 3rd ed., chapter 7 (interrupts and interrupt handlers) — top/bottom halves, handler registration and context rules.
- Linux kernel documentation, *Linux generic IRQ handling*: <https://docs.kernel.org/core-api/genericirq.html>
- Linux kernel documentation, *IRQ domain*: <https://docs.kernel.org/core-api/irq/irq-domain.html>
- Current kernel source: `include/linux/interrupt.h`, `kernel/irq/`, `include/linux/irqdesc.h`.
- User-space `/proc/interrupts` example compiled and run with GCC 16.2; the kernel module is a verified API sketch, not built here.

## Related

- [[kernel_timers]] — threaded IRQs, hrtimers and workqueues as deferred work
- [[kernel_synchronization]] — spinlocks and irqsave variants for handler/process sharing
- [[processes_scheduling]] — the kernel threads that run threaded interrupt handlers
- [[kernel_modules]] — probe/remove lifetime and devres registration
