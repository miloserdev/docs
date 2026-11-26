---
aliases:
- platform driver
- platform device
- driver model
- probe
- devres
- devm
- driver binding
tags:
  - linux
  - embedded
  - drivers
  - platform
  - devres
---

# Writing a platform driver
> how a device tree node becomes a probed driver, and how to tear it down without leaking a clock, an IRQ or a mapping

## 1. Device, driver, bus

The driver model is a triple, and every subsystem is a variation of it:

| Piece | Structure | What it is |
| --- | --- | --- |
| device | `struct device` | an instance that exists in the system, with its resources resolved |
| driver | `struct device_driver` | code that knows how to drive a class of devices |
| bus | `struct bus_type` | the matching rules and the sysfs topology that tie the two together |

`platform` is the bus for devices that cannot describe themselves: there is no enumeration protocol as on PCI or USB, so the description comes from the device tree, ACPI, or board code. A `struct platform_device` is a `struct device` plus what the firmware said about it (simplified — the real structure also carries DMA and id-table fields):

```c
struct platform_device {
	const char		*name;
	int			id;
	struct resource		*resource;	/* reg = <...>, one entry per reg range */
	int			num_resources;
	struct device		dev;		/* dev.of_node points at the DT node */
};
```

Who creates these devices:

- `of_platform_default_populate()` at `arch_initcall_sync` walks the live tree and creates a device for every available node with a `compatible`, recursing under `simple-bus` and friends — see [[device_tree]].
- Bus drivers create their own children at probe time: an I2C controller registers an `i2c_client` per child node, an SPI controller an `spi_device`.
- MFD drivers split one chip into `platform_device`s with `mfd_add_devices()`.
- Old board files call `platform_device_register()` by hand.

The lifecycle is the same everywhere:

```text
register driver ──▶ match ──▶ probe() ──▶ device in use ──▶ remove() ──▶ devres_release_all()
```

A driver registers once and may bind to several devices; a device may wait forever for a driver. Nothing requires a particular order, because matching runs both when a driver is registered and when a device is added.

## 2. A driver in one file

The device tree node:

```dts
timer@10040000 {
	compatible = "acme,ax1-timer";
	reg = <0x10040000 0x1000>;
	interrupt-parent = <&intc>;
	interrupts = <7>;
	clocks = <&apb_clk>;
	clock-names = "apb";
};
```

The driver:

```c
// SPDX-License-Identifier: GPL-2.0
#include <linux/bitops.h>
#include <linux/clk.h>
#include <linux/interrupt.h>
#include <linux/io.h>
#include <linux/mod_devicetable.h>
#include <linux/module.h>
#include <linux/platform_device.h>
#include <linux/pm.h>

#define AX1_TIMER_CTRL		0x00
#define AX1_TIMER_CTRL_EN	BIT(0)
#define AX1_TIMER_CTRL_IRQ_EN	BIT(1)
#define AX1_TIMER_STATUS	0x08
#define AX1_TIMER_STATUS_IRQ	BIT(0)

struct ax1_timer {
	struct device	*dev;
	void __iomem	*base;
	u32		ctrl;
};

static irqreturn_t ax1_timer_irq ( int irq, void *data )
{
	struct ax1_timer *priv = data;
	u32 status = readl ( priv->base + AX1_TIMER_STATUS );

	if (!(status & AX1_TIMER_STATUS_IRQ))
		return IRQ_NONE;

	writel ( AX1_TIMER_STATUS_IRQ, priv->base + AX1_TIMER_STATUS );
	return IRQ_HANDLED;
}

static int ax1_timer_probe ( struct platform_device *pdev )
{
	struct device *dev = &pdev->dev;
	struct ax1_timer *priv;
	struct clk *clk;
	int irq, ret;

	priv = devm_kzalloc ( dev, sizeof(*priv), GFP_KERNEL );
	if (!priv)
		return -ENOMEM;
	priv->dev = dev;

	/* reg = <0x10040000 0x1000>: claim the region and map it */
	priv->base = devm_platform_ioremap_resource ( pdev, 0 );
	if (IS_ERR ( priv->base ))
		return dev_err_probe ( dev, PTR_ERR ( priv->base ),
				       "cannot map registers\n" );

	/* clocks = <&apb_clk>; clock-names = "apb" */
	clk = devm_clk_get_enabled ( dev, "apb" );
	if (IS_ERR ( clk ))
		return dev_err_probe ( dev, PTR_ERR ( clk ), "no apb clock\n" );

	/* interrupts = <7>; platform_get_irq() already logs its own failures */
	irq = platform_get_irq ( pdev, 0 );
	if (irq < 0)
		return irq;

	platform_set_drvdata ( pdev, priv );

	ret = devm_request_threaded_irq ( dev, irq, NULL, ax1_timer_irq,
					  IRQF_ONESHOT, dev_name ( dev ), priv );
	if (ret)
		return dev_err_probe ( dev, ret, "cannot request IRQ %d\n", irq );

	/*
	 * The hardware is configured last: every resource it needs is in
	 * place, and every call that can fail has already succeeded.
	 */
	priv->ctrl = AX1_TIMER_CTRL_EN | AX1_TIMER_CTRL_IRQ_EN;
	writel ( priv->ctrl, priv->base + AX1_TIMER_CTRL );

	return 0;
}

static void ax1_timer_stop ( struct ax1_timer *priv )
{
	writel ( 0, priv->base + AX1_TIMER_CTRL );
}

static void ax1_timer_remove ( struct platform_device *pdev )
{
	struct ax1_timer *priv = platform_get_drvdata ( pdev );

	/*
	 * Quiesce the device here: .remove() runs first, then devres
	 * disables the clock and unmaps the registers.
	 */
	ax1_timer_stop ( priv );
}

static void ax1_timer_shutdown ( struct platform_device *pdev )
{
	/* reboot or kexec: no unbind happens, leave the device silent */
	ax1_timer_stop ( platform_get_drvdata ( pdev ) );
}

static int ax1_timer_suspend ( struct device *dev )
{
	struct ax1_timer *priv = dev_get_drvdata ( dev );

	priv->ctrl = readl ( priv->base + AX1_TIMER_CTRL );
	ax1_timer_stop ( priv );
	return 0;
}

static int ax1_timer_resume ( struct device *dev )
{
	struct ax1_timer *priv = dev_get_drvdata ( dev );

	writel ( priv->ctrl, priv->base + AX1_TIMER_CTRL );
	return 0;
}

static DEFINE_SIMPLE_DEV_PM_OPS ( ax1_timer_pm_ops,
				  ax1_timer_suspend, ax1_timer_resume );

static const struct of_device_id ax1_timer_of_match[] = {
	{ .compatible = "acme,ax1-timer" },
	{ }
};
MODULE_DEVICE_TABLE ( of, ax1_timer_of_match );

static struct platform_driver ax1_timer_driver = {
	.probe		= ax1_timer_probe,
	.remove		= ax1_timer_remove,
	.shutdown	= ax1_timer_shutdown,
	.driver		= {
		.name		= "ax1-timer",
		.of_match_table	= ax1_timer_of_match,
		.pm		= pm_ptr ( &ax1_timer_pm_ops ),
	},
};
module_platform_driver ( ax1_timer_driver );

MODULE_DESCRIPTION ( "Acme AX1 timer" );
MODULE_LICENSE ( "GPL" );
```

The Kbuild line, in-tree or out-of-tree:

```makefile
obj-m += ax1_timer.o
```

```bash
make -C /lib/modules/$(uname -r)/build M=$PWD modules
sudo insmod ax1_timer.ko
ls -l /sys/bus/platform/drivers/ax1-timer/
```

Three details worth stopping on:

- **`.remove` returns `void`.** Up to v6.10 it returned `int` (and the core ignored it); v6.11 made it `void`, and `.remove_new` is now a deprecated alias for the same signature. Code written for a 6.1 vendor kernel will not compile unchanged on 6.12.
- **`module_platform_driver()` is `module_init` + `module_exit`.** It cannot be used if the module does something else at load time; call `platform_driver_register()` yourself then.
- **The driver structure must not be `const`.** The core writes to it (`prevent_deferred_probe`, `driver.suppress_bind_attrs`).

## 3. Matching and probe order

`platform_match()` tries five things, in this order:

```c
static int platform_match ( struct device *dev, const struct device_driver *drv )
{
	/* 1. a forced override wins over everything */
	if (pdev->driver_override)
		return !strcmp ( pdev->driver_override, drv->name );

	/* 2. device tree compatible */
	if (of_driver_match_device ( dev, drv ))
		return 1;

	/* 3. ACPI */
	if (acpi_driver_match_device ( dev, drv ))
		return 1;

	/* 4. the driver's id_table */
	if (pdrv->id_table)
		return platform_match_id ( pdrv->id_table, pdev ) != NULL;

	/* 5. last resort: the device and the driver have the same name */
	return strcmp ( pdev->name, drv->name ) == 0;
}
```

Rule 5 compares `pdev->name` (the name the device was registered with, without an instance suffix), not the sysfs name. Separately from matching, a DT device gets its sysfs name from the translated `reg` address and the node name: `timer@10040000` becomes `10040000.timer`. That is the name in `/sys/bus/platform/devices/` and in the `bind`/`unbind` files; the driver matches on the compatible string, never on this name.

Per-compatible data saves a chain of `of_device_is_compatible()` calls:

```c
static const struct of_device_id ax1_timer_of_match[] = {
	{ .compatible = "acme,ax1-timer",    .data = &ax1_v1 },
	{ .compatible = "acme,ax1-timer-v2", .data = &ax1_v2 },
	{ }
};

/* in probe() */
const struct ax1_variant *var = device_get_match_data ( dev );

if (!var)
	return -EINVAL;
```

`device_get_match_data()` lives in `<linux/property.h>` and works for both OF and ACPI; `.data` is `const void *`, so never put a mutable structure there.

What the platform bus does around your `probe()`:

1. `of_clk_set_defaults ( dev->of_node, false )` applies `assigned-clocks`, `assigned-clock-rates` and `assigned-clock-parents` before the driver runs.
2. `dev_pm_domain_attach ( dev, true )` attaches the PM domain, so the device is powered when `probe()` starts.
3. `drv->probe ( pdev )` runs.
4. If it returns an error, the PM domain is detached and the device stays unbound.

The probe return value is interpreted, not just printed:

| Return | Meaning | Log level |
| --- | --- | --- |
| `0` | bound | — |
| `-EPROBE_DEFER` | a provider is not ready, try later | `dev_dbg` |
| `-ENODEV`, `-ENXIO` | this driver is not for this device | `dev_dbg` |
| anything else | real failure | `dev_err` |

## 4. devres: ownership that unwinds itself

Every `devm_*` allocation is attached to the device, not to the module. When the device is unbound — by `rmmod`, by `unbind`, or because `probe()` failed halfway — the core walks that list and releases everything.

The order is **LIFO**, and that is a feature:

```c
/* drivers/base/devres.c */
static void release_nodes ( struct device *dev, struct list_head *todo )
{
	list_for_each_entry_safe_reverse ( dr, tmp, todo, node.entry ) {
		dr->node.release ( dev, dr->data );
		kfree ( dr );
	}
}
```

So if you map registers, enable a clock, then request the IRQ, the release order is IRQ → clock → mapping. `free_irq()` synchronises with the handler thread, so by the time the mapping disappears no handler can touch it. Reverse the registration order and the same LIFO rule turns into a use-after-unmap bug — **request the IRQ last**.

The helpers that cover most of a platform driver:

| Call | What it manages |
| --- | --- |
| `devm_kzalloc ( dev, size, GFP_KERNEL )` | zeroed memory, freed on detach |
| `devm_kcalloc ( dev, n, size, flags )` | an array, with the multiplication overflow-checked |
| `devm_platform_ioremap_resource ( pdev, 0 )` | claims the memory region and maps it |
| `devm_clk_get_enabled ( dev, "apb" )` | `clk_get` + `clk_prepare_enable` |
| `devm_regulator_get_enable ( dev, "vdd" )` | regulator get + enable |
| `devm_gpiod_get ( dev, "reset", GPIOD_OUT_LOW )` | GPIO descriptor |
| `devm_request_threaded_irq ( ... )` | the IRQ line and its handler |
| `devm_add_action_or_reset ( dev, fn, data )` | any callback you write |

`devm_clk_get_enabled()` is documented as "the clock will automatically be disabled, unprepared and freed when the device is unbound" — the reason to prefer it over `devm_clk_get()` plus a manual `clk_prepare_enable()` that you must mirror in `.remove()`.

For things without a `devm_` wrapper, register the cleanup yourself:

```c
static void ax1_timer_power_off ( void *data )
{
	struct ax1_timer *priv = data;

	writel ( 0, priv->base + AX1_TIMER_CTRL );
}

/* in probe(), after the mapping exists */
ret = devm_add_action_or_reset ( dev, ax1_timer_power_off, priv );
if (ret)
	return ret;
```

`_or_reset` means the action is called immediately if the registration itself fails, so there is no window where the cleanup is neither registered nor run.

The rule that keeps this consistent: **never mix managed and manual ownership of the same object.** `devm_kzalloc()` + `kfree()`, or `devm_clk_get_enabled()` + `clk_disable_unprepare()`, is a double release on the next unbind.

The release happens **after** `.remove()`:

```c
/* drivers/base/dd.c, __device_release_driver() */
device_remove ( dev );		/* → platform_remove() → drv->remove() */
...
device_unbind_cleanup ( dev );	/* → devres_release_all() */
```

So during `.remove()` the clock is still on, the registers are still mapped and the IRQ is still registered. That is exactly the window in which the driver must stop the hardware.

## 5. Registers and interrupts

Use `readl()`/`writel()` on the mapped region. The `_relaxed` variants drop the implicit barrier and are only correct when the ordering is guaranteed by something else; a status register read followed by a write to the same device usually wants the barrier.

For multi-region devices, `platform_get_resource()` returns the `struct resource` (base, size, flags) for `reg` index *n*, and `devm_platform_get_and_ioremap_resource()` maps it while handing the resource back:

```c
struct resource *res;
void __iomem *base;

base = devm_platform_get_and_ioremap_resource ( pdev, 1, &res );
if (IS_ERR ( base ))
	return PTR_ERR ( base );
```

IRQ numbers come from the firmware, not from a header:

```c
int irq = platform_get_irq ( pdev, 0 );

if (irq < 0)
	return irq;		/* -EPROBE_DEFER, -ENXIO, -EINVAL, ... */
```

`platform_get_irq()` is `platform_get_irq_optional()` plus a `dev_err_probe()` on failure, so it prints the reason for you — do not print it twice. Do not pass a negative value to `devm_request_irq()`: it becomes a huge unsigned IRQ number.

Two interrupt models:

| Style | Registration | Context |
| --- | --- | --- |
| all in the top half | `devm_request_irq ( dev, irq, fn, 0, name, priv )` | hardirq, cannot sleep |
| split | `devm_request_threaded_irq ( dev, irq, hardirq, thread, IRQF_ONESHOT, name, priv )` | hardirq checks, thread does the work |

With `handler == NULL` the core installs the default primary handler and the thread is woken unconditionally — and it **rejects** the request with `-EINVAL` if `IRQF_ONESHOT` is missing, because the line would be re-enabled before the thread has run. `IRQF_ONESHOT` is what the flag comment calls "run `thread_fn` with the interrupt line masked".

A threaded handler can sleep, take mutexes and call `regmap` over a slow bus. It also gets the device as `dev_id`, so `dev_get_drvdata()` works inside it.

Shared lines are the exception: a thread woken for another device's interrupt cannot tell whether the interrupt was its own, so a shared IRQ needs a real primary handler that inspects the status register:

```c
static irqreturn_t ax1_timer_hardirq ( int irq, void *data )
{
	struct ax1_timer *priv = data;

	if (!(readl ( priv->base + AX1_TIMER_STATUS ) & AX1_TIMER_STATUS_IRQ))
		return IRQ_NONE;

	return IRQ_WAKE_THREAD;
}
```

With `IRQF_SHARED` the `dev_id` must be non-NULL and globally unique — the address of your private structure is the usual choice; the core uses it to find the handler at `free_irq()` time.

## 6. Deferred probe

`-EPROBE_DEFER` means "the device is fine, but something it depends on is not registered yet". The device goes on a pending list and is retried when a driver registers; the typical causes are a clock, regulator, GPIO controller, PHY or IOMMU provider that has not probed yet.

Return it rather than failing:

```c
struct clk *clk;

clk = devm_clk_get_enabled ( dev, "apb" );
if (IS_ERR ( clk ))
	return dev_err_probe ( dev, PTR_ERR ( clk ), "no apb clock\n" );
```

`dev_err_probe()` is deliberately quiet for `-EPROBE_DEFER`: no error line in `dmesg`, but the reason is recorded and shown later if the device never probes:

```bash
cat /sys/kernel/debug/devices_deferred
# 10040000.timer	ax1-timer: no apb clock
```

At `late_initcall` the core flushes the deferred list. With modules enabled the default timeout is 10 seconds (`deferred_probe_timeout=` on the command line), after which remaining devices are reported with `dev_warn ( ... "deferred probe pending: %s" )`. The timeout exists so that a device which depends on a module loaded much later still gets its chance.

Rules that avoid the usual trap:

- Do not return `-EPROBE_DEFER` for a permanent error (wrong compatible, missing property). The device will be retried forever and never bind.
- Do not assume another device has probed first. Order between unrelated devices is not guaranteed; use `-EPROBE_DEFER` or a device link, not `msleep()` and hope.
- `prevent_deferred_probe` exists only for `platform_driver_probe()`, whose `probe` lives in `__init` memory; a deferral there is converted to `-ENXIO` with a warning.

## 7. Bind, unbind and power management

Every driver gets two writable files, unless it was registered with `suppress_bind_attrs`:

```bash
ls -l /sys/bus/platform/drivers/ax1-timer/
# 10040000.timer -> ../../../devices/platform/soc/10040000.timer

echo 10040000.timer | sudo tee /sys/bus/platform/drivers/ax1-timer/unbind
echo 10040000.timer | sudo tee /sys/bus/platform/drivers/ax1-timer/bind
```

This is the cheapest way to test teardown: unbind and bind a hundred times and watch for leaks (`CONFIG_DEBUG_KMEMLEAK`), warnings, or a device that stops working on the second probe. `rmmod` exercises the same path.

`driver_override` forces a device to one driver even when several match:

```bash
echo ax1-timer > /sys/bus/platform/devices/10040000.timer/driver_override
echo 10040000.timer > /sys/bus/platform/drivers/ax1-timer/bind
echo > /sys/bus/platform/devices/10040000.timer/driver_override	# clear
```

Power management is optional and small:

- `DEFINE_SIMPLE_DEV_PM_OPS ( name, suspend, resume )` builds a `struct dev_pm_ops` whose callbacks are compiled out when `CONFIG_PM_SLEEP` is off.
- `.pm = pm_ptr ( &name )` removes the pointer entirely when `CONFIG_PM` is off.
- `DEFINE_RUNTIME_DEV_PM_OPS ( name, suspend, resume, idle )` (in `<linux/pm_runtime.h>`) is the runtime-PM equivalent: it wires your runtime callbacks and uses `pm_runtime_force_suspend()` / `pm_runtime_force_resume()` for system sleep.

A driver that saves and restores one register does not need more than the two callbacks above. `shutdown` is separate from PM: it runs on reboot and kexec, where no unbind happens, and is the last chance to stop DMA or silence an interrupt.

## 8. When nothing binds

Check the chain in order; the first three commands answer most questions:

```bash
# 1. did the node become a device at all?
ls -l /sys/bus/platform/devices/ | grep 10040000

# 2. is a driver bound to it?
readlink /sys/bus/platform/devices/10040000.timer/driver

# 3. what does the device advertise?
cat /sys/bus/platform/devices/10040000.timer/modalias
cat /sys/bus/platform/devices/10040000.timer/uevent

# 4. is it waiting for a provider?
cat /sys/kernel/debug/devices_deferred

# 5. did probe run and fail?
dmesg | grep -i -E 'ax1|10040000'
```

How to read the result:

- **No device** — the node is missing, `status = "disabled"`, has no `compatible`, or its parent bus did not populate children (see [[device_tree]]).
- **Device without a `driver` symlink** — no driver matched, or `probe()` returned an error. `modalias` shows the `of:` string the driver must match.
- **In `devices_deferred`** — a provider is missing; the reason after the tab is the string passed to `dev_err_probe()`.
- **Bound, then unbound** — `probe()` returned a non-zero value after the driver had already registered resources; devres released them and the device is back to unbound.

`drivers_probe` re-runs matching for one device without unbinding anything:

```bash
echo 10040000.timer | sudo tee /sys/bus/platform/drivers_probe
```

## Pitfalls

- **`.remove` signature mismatch.** `void` since v6.11, `int` before; either direction fails to compile against the other kernel, so a vendor 6.1 tree and a 6.12 tree need different prototypes.
- **Configuring the hardware too early in `probe()`.** A later failure unwinds devres but does not power the device down; do the first `writel()` last, or register a `devm_add_action_or_reset()` cleanup before it.
- **Requesting the IRQ before the mapping or the clock.** LIFO then frees the mapping first, and a still-running handler touches unmapped registers.
- **Mixing devm and manual ownership.** `kfree()` on `devm_kzalloc()` memory, or `clk_disable_unprepare()` on a clock from `devm_clk_get_enabled()`, is a double release.
- **Leaving the device's interrupt enabled in `.remove()`.** The handler is still registered until devres runs; mask the interrupt at the source before returning.
- **Returning `-EPROBE_DEFER` for a permanent error.** The device stays in the deferred list and never binds.
- **Passing `platform_get_irq()`'s negative result to `request_irq()`.** It is an `int`; the IRQ parameter is `unsigned int`.
- **Assuming probe order.** Independent devices probe in no defined order; synchronise with `-EPROBE_DEFER` or device links.
- **Using `devm_kzalloc()` for something shared beyond the device's lifetime.** Devres is per-device: the memory goes away at unbind, even if another device still points at it.

## Related

- [[device_tree]] — `compatible`, `reg`, `interrupts`, and how nodes become platform devices
- [[kernel_modules]] — module init/exit, `MODULE_DEVICE_TABLE`, parameters
- [[kernel_timers]] — the IRQ → workqueue pattern, threaded handlers from the timer side
- [[kernel_synchronization]] — what a threaded handler may take and what it may not
- [[sysfs]] — `dev_groups`, attributes, and the sysfs side of the device model
- [[debugging_kernel]] — dynamic debug and printk for a failing probe
- [[cross_platform_build]] — building a module out of tree against a cross-compiled kernel

## Sources

- [Driver binding](https://docs.kernel.org/driver-api/driver-model/binding.html) — device/driver registration, matching, probe, removal, `driver_override`
- [Device resource management](https://docs.kernel.org/driver-api/driver-model/devres.html) — devres lifetime and the managed helpers
- [Driver infrastructure API](https://docs.kernel.org/driver-api/infrastructure.html) — `dev_err_probe()` semantics
- [`include/linux/platform_device.h`](https://elixir.bootlin.com/linux/v6.12/source/include/linux/platform_device.h) — `struct platform_driver`, `module_platform_driver()`, `devm_platform_ioremap_resource()`
- [`drivers/base/platform.c`](https://elixir.bootlin.com/linux/v6.12/source/drivers/base/platform.c) — `platform_match()`, `platform_probe()`, `platform_get_irq()`
- [`drivers/base/dd.c`](https://elixir.bootlin.com/linux/v6.12/source/drivers/base/dd.c) — probe/remove order, `device_unbind_cleanup()`, deferred probe lists
- [`drivers/base/bus.c`](https://elixir.bootlin.com/linux/v6.12/source/drivers/base/bus.c) — `bind`/`unbind` files, `suppress_bind_attrs`
- [`drivers/base/devres.c`](https://elixir.bootlin.com/linux/v6.12/source/drivers/base/devres.c) — LIFO release, `devres_release_all()`
- [`include/linux/device.h`](https://elixir.bootlin.com/linux/v6.12/source/include/linux/device.h) — `devm_kzalloc()`, `devm_add_action_or_reset()`
- [`include/linux/interrupt.h`](https://elixir.bootlin.com/linux/v6.12/source/include/linux/interrupt.h) — `IRQF_ONESHOT`, `IRQF_SHARED`, `devm_request_irq()`
- [`kernel/irq/devres.c`](https://elixir.bootlin.com/linux/v6.12/source/kernel/irq/devres.c) — `devm_request_threaded_irq()` releases the line on detach
- [`kernel/irq/manage.c`](https://elixir.bootlin.com/linux/v6.12/source/kernel/irq/manage.c) — `request_threaded_irq()` contract, shared-interrupt rules
- [`include/linux/clk.h`](https://elixir.bootlin.com/linux/v6.12/source/include/linux/clk.h) — `devm_clk_get_enabled()` and its automatic disable
- [`include/linux/pm.h`](https://elixir.bootlin.com/linux/v6.12/source/include/linux/pm.h) — `pm_ptr()`, `DEFINE_SIMPLE_DEV_PM_OPS`
- [`include/linux/pm_runtime.h`](https://elixir.bootlin.com/linux/v6.12/source/include/linux/pm_runtime.h) — `DEFINE_RUNTIME_DEV_PM_OPS`, runtime-PM force callbacks
- [`include/linux/property.h`](https://elixir.bootlin.com/linux/v6.12/source/include/linux/property.h) — `device_get_match_data()`, `device_property_read_u32()`
- [`drivers/of/device.c`](https://elixir.bootlin.com/linux/v6.12/source/drivers/of/device.c) — `of_device_make_bus_id()`, the `<address>.<node>` device name
