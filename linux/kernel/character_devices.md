---
aliases:
- character device driver
- cdev guide
- misc device
tags:
  - linux
  - kernel
  - chardev
  - ioctl
  - c
  - cheatsheet
---

# Character devices: `/dev` nodes from a module
> cdev registration, `file_operations`, ioctl encoding, poll and mmap

## 1. When a char device is the right interface

A character device gives userspace a file descriptor with byte-stream semantics plus the full `file_operations` surface: `read`, `write`, `ioctl`, `poll`, `mmap`, `llseek`. Reach for it when the data does not fit a text file:

|Interface|Shape of the interface|
|---|---|
|procfs / sysfs|text, one value or one line per read — see [[procfs]], [[sysfs]]|
|char device|stream + control commands (`ioctl`), readiness (`poll`), shared memory (`mmap`)|
|netlink|structured messages with attributes — see [[netlink]]|

A sensor, an FPGA bridge, a custom IPC endpoint, or anything that needs `ioctl` is a char device. A single device with no major-number bookkeeping is usually a **misc device** (section 6).

## 2. Registration

A char device needs a device number (`major:minor`), a `cdev` that binds `file_operations` to that number, and a `device` in the driver model so udev creates the node:

```c
#include <linux/cdev.h>
#include <linux/device.h>
#include <linux/fs.h>

static dev_t          xdev;
static struct cdev    xcdev;
static struct class  *xclass;
static struct device *xdevice;

static int __init x_init (void)
{
	int ret;

	ret = alloc_chrdev_region ( &xdev, 0, 1, "xmisc" );   /* dynamic major */
	if ( ret )
		return ret;

	cdev_init ( &xcdev, &x_fops );
	xcdev.owner = THIS_MODULE;

	ret = cdev_add ( &xcdev, xdev, 1 );
	if ( ret )
		goto err_region;

	xclass = class_create ( "xmisc" );                    /* one arg since 6.4 */
	if ( IS_ERR ( xclass ) ) {
		ret = PTR_ERR ( xclass );
		goto err_cdev;
	}

	xdevice = device_create ( xclass, NULL, xdev, NULL, "xmisc" );
	if ( IS_ERR ( xdevice ) ) {
		ret = PTR_ERR ( xdevice );
		goto err_class;
	}

	return 0;

err_class:
	class_destroy ( xclass );
err_cdev:
	cdev_del ( &xcdev );
err_region:
	unregister_chrdev_region ( xdev, 1 );
	return ret;
}
```

Teardown is the reverse order:

```c
static void __exit x_exit (void)
{
	device_destroy ( xclass, xdev );
	class_destroy ( xclass );
	cdev_del ( &xcdev );
	unregister_chrdev_region ( xdev, 1 );
}
```

- `alloc_chrdev_region()` picks a free major; `register_chrdev_region()` is the variant for a fixed one.
- `device_create()` makes udev create `/dev/xmisc` (on a bare system, `mknod /dev/xmisc c $(MAJOR) 0` by hand). It returns an ERR_PTR on failure.
- `.owner = THIS_MODULE` in `file_operations` gives automatic refcounting — `rmmod` fails with `EBUSY` while anyone holds the node open.

## 3. `file_operations`: open, read, write

```c
static int x_open (struct inode *inode, struct file *file)
{
	struct mydev *d = container_of ( inode->i_cdev, struct mydev, cdev );

	file->private_data = d;
	return stream_open ( inode, file );    /* non-seekable stream */
}

static int x_release (struct inode *inode, struct file *file)
{
	return 0;
}

static ssize_t x_read (struct file *file, char __user *buf,
		       size_t count, loff_t *ppos)
{
	struct mydev *d = file->private_data;

	return simple_read_from_buffer ( buf, count, ppos,
					 d->rx_buf, d->rx_len );
}
```

- `container_of(inode->i_cdev, ...)` recovers your per-device state if the `cdev` is embedded in it. `file->private_data` is the standard way to carry that state to the other callbacks.
- `stream_open()` sets `FMODE_STREAM` and prevents `llseek` surprises; otherwise set `.llseek = no_llseek`.
- `simple_read_from_buffer()` implements the `count`/`*ppos` protocol. Manual code must use `copy_to_user()` and return `-EFAULT` when it fails; a partial copy returns the bytes **not** copied.
- `read` may block. If you return `-EAGAIN` for `O_NONBLOCK`, implement `poll` so callers know when to retry.

Writes use `copy_from_user()` and must bound the input before touching a fixed buffer:

```c
static ssize_t x_write (struct file *file, const char __user *buf,
			size_t count, loff_t *ppos)
{
	struct mydev *d = file->private_data;

	if ( count > sizeof ( d->cmd ) )
		return -EINVAL;
	if ( copy_from_user ( d->cmd, buf, count ) )
		return -EFAULT;

	return count;
}
```

## 4. ioctl: typed control commands

`ioctl` is the control channel for anything that is not a byte stream. Commands are encoded with `_IO` / `_IOR` / `_IOW` / `_IOWR` so direction and payload size are part of the command word:

```c
#define XIOC_MAGIC   'x'
#define XIOC_RESET   _IO  ( XIOC_MAGIC, 0 )
#define XIOC_SETVAL  _IOW ( XIOC_MAGIC, 1, __u32 )
#define XIOC_GETVAL  _IOR ( XIOC_MAGIC, 2, __u32 )

static long x_ioctl (struct file *file, unsigned int cmd, unsigned long arg)
{
	struct mydev *d = file->private_data;
	__u32 value;

	switch ( cmd ) {
	case XIOC_RESET:
		atomic_set ( &d->counter, 0 );
		return 0;

	case XIOC_SETVAL:
		if ( copy_from_user ( &value, (void __user *) arg, sizeof ( value ) ) )
			return -EFAULT;
		d->limit = value;
		return 0;

	case XIOC_GETVAL:
		value = d->limit;
		if ( copy_to_user ( (void __user *) arg, &value, sizeof ( value ) ) )
			return -EFAULT;
		return 0;

	default:
		return -ENOTTY;          /* "not a command for this device" */
	}
}
```

Rules that prevent most ioctl bugs:

- **Use fixed-width types** (`__u32`, `__u64`) in the command payload. `long` changes size between 32- and 64-bit userspace.
- **Validate the command number, not just the payload.** `_IOC_TYPE(cmd)` should match your magic; unknown commands return `-ENOTTY`.
- **A 32-bit process on a 64-bit kernel** goes through `.compat_ioctl`. If every payload is fixed-width and pointers only need widening, `compat_ptr_ioctl` handles the common case; otherwise write a compat handler using `compat_ptr(arg)`.
- **`unlocked_ioctl` returns `long`**, not `int`, and must not sleep while holding a spinlock. Copying to/from userspace may fault and sleep.
- **Do not encode pointers in the command number.** The command describes the operation; `arg` carries the address.

## 5. poll and mmap

`poll` lets a caller wait for readiness without busy-looping. The callback registers a wait queue and reports the current state:

```c
static __poll_t x_poll (struct file *file, poll_table *wait)
{
	struct mydev *d = file->private_data;
	__poll_t mask = 0;

	poll_wait ( file, &d->wq, wait );
	if ( d->rx_len )
		mask |= EPOLLIN;
	if ( d->tx_len < sizeof ( d->tx_buf ) )
		mask |= EPOLLOUT;
	return mask;
}
```

The wait queue must be initialized with `init_waitqueue_head(&d->wq)` and woken with `wake_up_interruptible(&d->wq)` when state changes. `poll_wait()` only registers; it does not sleep.

`mmap` maps device memory or a kernel buffer into userspace:

```c
static int x_mmap (struct file *file, struct vm_area_struct *vma)
{
	struct mydev *d = file->private_data;
	unsigned long size = vma->vm_end - vma->vm_start;

	if ( vma->vm_pgoff || size > d->buf_size )
		return -EINVAL;

	return remap_pfn_range ( vma, vma->vm_start,
				 virt_to_phys ( d->buf ) >> PAGE_SHIFT,
				 size, vma->vm_page_prot );
}
```

- `virt_to_phys()` works for `kmalloc` memory; for `vmalloc` use `vmalloc_to_pfn()`, and for DMA buffers use `dma_mmap_coherent()` so cache attributes match.
- Validate `vma->vm_pgoff` and the length; never map beyond the allocation.
- Device MMIO usually needs `pgprot_noncached()` (or the bus-specific attribute) in `vm_page_prot`.

## 6. Misc devices: no major number bookkeeping

A misc device is a char device with a dynamically allocated minor, registered in one call. The misc core creates the class and the `/dev` node for you:

```c
#include <linux/miscdevice.h>

static struct miscdevice x_misc = {
	.minor = MISC_DYNAMIC_MINOR,
	.name  = "xmisc",
	.fops  = &x_fops,
	.mode  = 0600,               /* optional; default 0600, root-only */
};

static int __init x_init (void)
{
	return misc_register ( &x_misc );
}

static void __exit x_exit (void)
{
	misc_deregister ( &x_misc );
}
```

For a single device this is less code and fewer failure paths than `alloc_chrdev_region` + `cdev` + `class_create` + `device_create`. The `file_operations` are the same, including `.owner = THIS_MODULE`.

`.mode` sets the node permissions at creation. Keep it `0600` (the default) unless a known non-root group needs access — a world-writable control node lets any local user drive your hardware. If a group needs it, ship a udev rule instead of widening the mode.

## 7. Pitfalls

- **`class_create` signature** — one argument (`class_create("name")`) since 6.4, two before (`class_create(THIS_MODULE, "name")`). Out-of-tree code must pick per target kernel.
- **Ignoring return values in init** — every step can fail; unwind in reverse order and do not leave a half-registered device.
- **Cleanup in the wrong order** — destroy the device before the class, and the `cdev` before the device number. Freeing state that a callback can still reach is a use-after-free.
- **Missing `.owner`** — without it, `rmmod` can unload the module while a file descriptor is open.
- **`copy_to_user()` result ignored** — return `-EFAULT`; do not report a successful read of bytes that never arrived.
- **Unbounded `copy_from_user()` into a fixed buffer** — a userspace write longer than the buffer is a kernel memory corruption.
- **ioctl command/payload mismatch** — `_IOW(magic, nr, struct)` with a different struct in the handler, or a `long` payload, breaks 32-bit compat. Check `_IOC_SIZE(cmd)` when in doubt.
- **Polling without a wait queue** — `poll_wait()` on an uninitialized queue crashes; `poll` without `poll_wait()` busy-loops.
- **`mmap` without offset/length validation** — userspace can map beyond the buffer or alias the wrong physical page.
- **`unlocked_ioctl` returning `int`** — the prototype is `long`; truncation on 64-bit is subtle.

## Related

- [[kernel_modules]] — module lifecycle, kbuild, parameters
- [[procfs]] — text interfaces and `seq_file`
- [[sysfs]] — device attributes for the same driver model
- [[kernel_synchronization]] — locking around shared device state
- [[tty_subsystem]] — a specialized char-device stack
- [[vfs]] — the file and inode objects behind `file_operations`
- [[block_io]] — the other device class, with bios and blk-mq
- [[ioctl_device]] — a complete ioctl device with a userspace client
- [[debugging_kernel]] — tracing driver callbacks
