---
aliases:
- TTY subsystem
- tty driver guide
- UART driver
tags:
  - linux
  - kernel
  - tty
  - uart
  - serial
  - c
  - cheatsheet
---

# TTY subsystem: terminals, line disciplines and UARTs
> how a byte reaches `/dev/ttyS0`, and which layer a driver should plug into

## 1. The stack

A TTY is not a single driver; it is a stack of layers between a file descriptor and the hardware:

```
userspace  read()/write()/ioctl()/termios
   |
tty core          /dev/tty*, tty_struct, tty_driver
   |
line discipline   N_TTY (canonical mode, echo, line editing) or a custom one
   |
tty driver        tty_operations: open, close, write, write_room, ...
   |
UART / hardware   uart_port + uart_ops, or a custom byte transport
```

Most drivers plug in at the **UART layer** (`uart_driver` + `uart_port` + `uart_ops`), which gives them a ready `tty_driver`, termios handling and a console. Writing a `tty_driver` directly is for virtual terminals, pseudo-terminals, or transports that are not UART-like.

## 2. Data flow

**Transmit.** `write()` on a TTY goes through the tty core and the line discipline, which calls `tty->ops->write()` with a buffer of bytes. The driver accepts as many as its hardware/FIFO can take and returns that count; the core retries the rest. `write_room()` reports how much space is available so the core does not call `write()` blindly.

**Receive.** The hardware interrupt handler reads bytes and pushes them into the flip buffer:

```c
tty_insert_flip_char ( port, byte, TTY_NORMAL );
...
tty_flip_buffer_push ( port );
```

`tty_insert_flip_char()` copies one byte into the port's flip buffer and returns the number of bytes queued: `1` on success, `0` when it cannot grow the buffer (allocation failure). `tty_flip_buffer_push()` schedules the line discipline to consume the buffer; batch a whole interrupt's worth of bytes into one push instead of one push per byte. From there `N_TTY` handles canonical mode, echo, and signals, and `read()` returns data to userspace.

The flip buffer is the boundary between hardirq context and the sleeping world: fill it from the RX path, push once, and let the line discipline do the rest.

## 3. `tty_driver` and `tty_operations`

A minimal TTY driver allocates a driver, fills in the identity, installs the ops table, registers, and creates a device node:

```c
#include <linux/tty.h>
#include <linux/tty_driver.h>

static struct tty_driver *mytty_driver;

static int mytty_open (struct tty_struct *tty, struct file *filp)
{
	/* enable the hardware, allocate per-port buffers */
	return 0;
}

static void mytty_close (struct tty_struct *tty, struct file *filp)
{
	/* disable the hardware, free per-port buffers */
}

static int mytty_write (struct tty_struct *tty, const unsigned char *buf,
			int count)
{
	/* accept bytes into the hardware FIFO; return the accepted count */
	return count;
}

static unsigned int mytty_write_room (struct tty_struct *tty)
{
	return 4096;                  /* bytes the hardware can accept now */
}

static const struct tty_operations mytty_ops = {
	.open       = mytty_open,
	.close      = mytty_close,
	.write      = mytty_write,
	.write_room = mytty_write_room,
};

static int __init mytty_init (void)
{
	int ret;

	mytty_driver = tty_alloc_driver ( 1,
					TTY_DRIVER_REAL_RAW | TTY_DRIVER_DYNAMIC_DEV );
	if ( IS_ERR ( mytty_driver ) )
		return PTR_ERR ( mytty_driver );

	mytty_driver->driver_name   = "mytty";
	mytty_driver->name          = "mytty";
	mytty_driver->major         = 0;                 /* dynamic major */
	mytty_driver->type          = TTY_DRIVER_TYPE_SERIAL;
	mytty_driver->subtype       = SERIAL_TYPE_NORMAL;
	mytty_driver->init_termios  = tty_std_termios;

	tty_set_operations ( mytty_driver, &mytty_ops );

	ret = tty_register_driver ( mytty_driver );
	if ( ret ) {
		tty_driver_kref_put ( mytty_driver );
		return ret;
	}

	tty_register_device ( mytty_driver, 0, NULL );     /* /dev/mytty0 */
	return 0;
}
```

Teardown order matters: unregister the device, unregister the driver, then drop the driver reference.

```c
tty_unregister_device ( mytty_driver, 0 );
tty_unregister_driver ( mytty_driver );
tty_driver_kref_put ( mytty_driver );
```

Useful `tty_operations` callbacks beyond the minimum:

|Callback|Purpose|
|---|---|
|`install`|attach a `tty_port` to a newly created `tty_struct`|
|`open` / `close`|hardware and per-port state lifetime|
|`write` / `write_room` / `chars_in_buffer`|transmit path|
|`set_termios`|apply baud rate, data bits, parity, flow control|
|`ioctl`|driver-specific control (TIOCMGET, TIOCMSET, ...)|
|`throttle` / `unthrottle`|flow control from the line discipline|
|`stop` / `start`|pause and resume transmission|
|`hangup`|carrier loss / remote hangup cleanup|

`tty_alloc_driver()` returns an `ERR_PTR`, not `NULL`. `TTY_DRIVER_REAL_RAW` tells the core the driver fills the per-character flag buffer itself (parity, break, overrun status); without it the core assumes `TTY_NORMAL` for every byte. `TTY_DRIVER_DYNAMIC_DEV` means devices are registered on demand with `tty_register_device()` rather than all `num` of them at driver registration.

## 4. `tty_port`: lifetime and refcounts

`struct tty_port` is the per-port state holder that the tty core uses for open/close/hangup serialization. It is the recommended base for a real driver:

```c
static struct tty_port my_port;

/* init */
tty_port_init ( &my_port );
tty_port_register_device ( &my_port, mytty_driver, 0, NULL );

/* open/close */
int mytty_open (struct tty_struct *tty, struct file *filp)
{
	return tty_port_open ( tty->port, tty, filp );
}

void mytty_close (struct tty_struct *tty, struct file *filp)
{
	tty_port_close ( tty->port, tty, filp );
}

/* exit */
tty_port_unregister_device ( &my_port, mytty_driver, 0 );
tty_port_destroy ( &my_port );
```

The port must be attached to the `tty_struct` in the `install` callback; if `tty->port` is `NULL`, `tty_port_open()` cannot work. `tty_port_tty_get()` returns the current `tty_struct` with a reference — release it with `tty_kref_put()`. `tty_port_put()` drops the port's own reference; missing puts are a common leak on unload.

The port also owns the flip buffer and the hangup state, which is why RX code pushes bytes into the port rather than into the tty directly.

## 5. UART drivers

For real serial hardware, implement `uart_ops` and let the serial core provide the TTY:

```c
static struct uart_driver my_uart_driver = {
	.owner       = THIS_MODULE,
	.driver_name = "myuart",
	.dev_name    = "ttyMY",
	.major       = 0,
	.minor       = 0,
	.nr          = 1,
};

static struct uart_port my_uart_port = {
	.iotype = UPIO_MEM,
	.irq    = 0,                 /* filled from platform data/DT */
	.ops    = &my_uart_ops,
};

/* init */
uart_register_driver ( &my_uart_driver );
uart_add_one_port ( &my_uart_driver, &my_uart_port );

/* exit */
uart_remove_one_port ( &my_uart_driver, &my_uart_port );
uart_unregister_driver ( &my_uart_driver );
```

`struct uart_ops` is the hardware contract: `startup`, `shutdown`, `set_termios`, `start_tx`, `stop_tx`, `tx_empty`, `set_mctrl`, `get_mctrl`, `enable_ms`, `break_ctl`, `request_port`, `release_port`, `config_port`, `verify_port`, `type`, and power management. The serial core handles the `tty_driver`, the flip buffer, termios translation, and console registration.

For a platform device, get the register base and IRQ from `platform_get_resource()` or device tree, map with `devm_ioremap_resource()`, and request the IRQ with `devm_request_irq()`. The UART core only needs a filled `uart_port`; it does not map registers for you.

## 6. Line disciplines

A line discipline sits between the tty core and the driver. `N_TTY` is the default: canonical mode, echo, line editing, `SIGINT`/`SIGTSTP` generation. A custom line discipline is for protocols such as PPP, SLIP, or a framing layer:

```c
static struct tty_ldisc_ops my_ldisc = {
	.owner       = THIS_MODULE,
	.name        = "myldisc",
	.num         = N_MY_LDISC,
	.open        = my_ldisc_open,
	.close       = my_ldisc_close,
	.receive_buf = my_ldisc_receive,
	.write       = my_ldisc_write,
};

tty_register_ldisc ( &my_ldisc );       /* .num selects the discipline */
tty_unregister_ldisc ( &my_ldisc );
```

Line discipline numbers are a global namespace; adding one is a UAPI change, and most drivers never need it. Userspace attaches a discipline with `ldattach`, and only one discipline can be active on a tty at a time.

## 7. Console is not a TTY

A `struct console` is the path for `printk` output, not for userspace I/O:

```c
static void my_console_write (struct console *con, const char *s, unsigned int count)
{
	/* poll the UART and write bytes; no sleeping, no locks that sleep */
}

static struct console my_console = {
	.name  = "mytty",
	.write = my_console_write,
	.flags = CON_PRINTBUFFER,
	.index = -1,
};

register_console ( &my_console );
```

The console write callback can run from panic, NMI, or early boot, so it must not sleep or depend on interrupts. Register the console only after the hardware is usable; `CON_PRINTBUFFER` replays the existing printk buffer into it. `console=ttyS0,115200` on the kernel command line selects a console by name.

## 8. Pitfalls

- **`tty_alloc_driver()` checked with `!driver`** — it returns `ERR_PTR`; use `IS_ERR()` and `PTR_ERR()`.
- **Forgetting `tty_set_operations()` before `tty_register_driver()`** — registration succeeds but the first open calls a NULL callback.
- **Wrong teardown order** — unregister the device before the driver, and drop the driver reference last.
- **`tty->port` is `NULL`** — the port was not attached in `install`; `tty_port_open()`/`tty_port_close()` will fail or crash.
- **Leaking `tty_port_tty_get()` references** — every successful get needs a `tty_kref_put()`.
- **Ignoring a failed `tty_insert_flip_char()`** — it returns 0 when the buffer cannot grow; count the drop as a receive overrun instead of silently losing bytes.
- **One `tty_flip_buffer_push()` per byte** — batching is both faster and less lock contention.
- **`write()` returning `count` without accepting the bytes** — userspace believes the data was sent. Return only what the hardware took, and report readiness through `write_room()`.
- **Sleeping in the RX path** — the flip buffer is designed for atomic producers; do not call functions that sleep from the IRQ handler.
- **Ignoring `set_termios`** — the port keeps the old baud rate or framing, and userspace sees corrupted data.
- **Console callback doing too much** — it can run in panic context; no sleeping, no waiting for interrupts, no `printk` recursion.

## Related

- [[kernel_modules]] — module lifecycle and execution contexts
- [[character_devices]] — the generic char-device layer beneath TTY
- [[kernel_synchronization]] — port locks and IRQ-safe locking
- [[kernel_timers]] — deferred RX work and threaded handlers
- [[debugging_kernel]] — tracing the RX/TX path
