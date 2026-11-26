---
aliases:
- procfs guide
- /proc interface
- seq_file
tags:
  - linux
  - kernel
  - procfs
  - seq_file
  - c
  - cheatsheet
---

# procfs: kernel state as files
> `/proc` entries from a module: callbacks, `seq_file`, and the rules that keep reads correct

## 1. When to use procfs

procfs is a RAM filesystem mounted at `/proc`. It carries process information (`/proc/<pid>/...`) and a long tail of global kernel state (`/proc/meminfo`, `/proc/cpuinfo`). A module adds a file when the data is **small, textual, and human-readable**:

|Use procfs for|Use something else for|
|---|---|
|one-line status or counters|device attributes → [[sysfs]]|
|simple text configuration (`echo 1 > ...`)|binary/structured commands → [[character_devices]] or [[netlink]]|
|debugging views during development|developer-only dumps → debugfs|

Two constraints shape everything below. First, existing `/proc` files are effectively ABI: userspace scripts parse them, so do not change the format silently. Second, a proc file is just a set of callbacks — there is no framing, no packet boundaries, and no automatic locking.

## 2. Creating and removing entries

```c
#include <linux/proc_fs.h>

static struct proc_dir_entry *mymod_dir;
static struct proc_dir_entry *mymod_entry;
static struct mymod         *mymod_dev;   /* set before creating the file */

static int __init mymod_proc_init (void)
{
	mymod_dir = proc_mkdir ( "mymod", NULL );        /* /proc/mymod */
	if ( !mymod_dir )
		return -ENOMEM;

	mymod_entry = proc_create_data ( "ram", 0644, mymod_dir,
					 &mymod_ops, mymod_dev );
	if ( !mymod_entry ) {
		proc_remove ( mymod_dir );
		return -ENOMEM;
	}
	return 0;
}

static void __exit mymod_proc_exit (void)
{
	proc_remove ( mymod_dir );                       /* whole subtree */
}
```

- The mode is ordinary Unix permission bits: `0444` read-only, `0644` writable by root. A world-writable kernel interface is almost always a bug.
- `proc_create()` returns `NULL` on failure; `proc_remove()` removes a file or a directory with its whole subtree. `remove_proc_entry(name, parent)` still exists, but its second argument is the **parent**, not the entry — a classic source of "File exists" on the next load.
- Shortcuts exist for seq_file-backed files: `proc_create_single(name, mode, parent, show)` for one record, `proc_create_seq(name, mode, parent, seq_ops)` for iterators.
- `proc_create_data(..., data)` attaches a cookie retrievable with `pde_data(inode)`; `proc_create()` is the same with `NULL`. The example above passes the device pointer this way, which is why the read callback can use `m->private`. (The old `PDE_DATA()` macro is gone — `pde_data()` is the current inline in `include/linux/proc_fs.h`.)

## 3. Read and write callbacks

`struct proc_ops` is the callback table (since 5.6; older code used `file_operations`):

```c
static const struct proc_ops mymod_ops = {
	.proc_open    = mymod_open,
	.proc_read    = mymod_read,
	.proc_write   = mymod_write,
	.proc_lseek   = seq_lseek,
	.proc_release = mymod_release,
};
```

The read callback runs **in the context of the reading process** — when someone does `cat /proc/mymod/ram`, your function executes on that `cat`'s stack, so you may sleep, allocate with `GFP_KERNEL`, and `current` is the reader:

```c
#include <linux/uaccess.h>

static ssize_t mymod_read (struct file *file, char __user *user_buffer,
			   size_t count, loff_t *offset)
{
	struct sysinfo i;
	char           tmp[128];
	int            len;

	si_meminfo ( &i );
	len = scnprintf ( tmp, sizeof ( tmp ), "total: %lu\nfree:  %lu\n",
		i.totalram * i.mem_unit, i.freeram * i.mem_unit );

	return simple_read_from_buffer ( user_buffer, count, offset, tmp, len );
}
```

Three rules make a read handler correct:

- **Never dereference `__user` pointers.** Data crosses the boundary only through `copy_to_user()` / `copy_from_user()`, which fault safely and return the number of bytes *not* copied.
- **Respect `count` and `*offset`.** Userspace may read in small chunks; the return value is how many bytes you delivered this call, 0 means EOF. `simple_read_from_buffer()` implements the whole protocol for you; done manually it is: first call fills the buffer and sets `*offset`, subsequent calls see `*offset > 0` and return 0.
- **Bound everything.** `scnprintf` into a fixed buffer, never trust `count`.

The write side is how userspace sends commands in:

```c
#include <linux/string.h>

static ssize_t mymod_write (struct file *file, const char __user *user_buffer,
			    size_t count, loff_t *offset)
{
	char tmp[64];
	unsigned int value;
	int ret;

	if ( count >= sizeof ( tmp ) )
		return -EINVAL;
	if ( copy_from_user ( tmp, user_buffer, count ) )
		return -EFAULT;
	tmp[count] = '\0';

	ret = kstrtouint ( strim ( tmp ), 0, &value );
	if ( ret )
		return ret;

	/* apply value */

	return count;                 /* bytes consumed; less than count is a short write */
}
```

So `echo 90 > /proc/mymod/threshold` lands in your handler as bytes, including the newline. `strim()` (or `kstrtouint` after stripping) handles it. For anything structured beyond one-line commands, switch to ioctl or netlink rather than inventing a text protocol.

## 4. seq_file: more than one page

Hand-rolled buffers break as soon as output exceeds one page or is read in pieces. `seq_file` solves both: it owns the buffer, tracks the read position, and calls your iterator to produce records.

For a single record, `single_open()` is enough:

```c
static int mymod_show (struct seq_file *m, void *v)
{
	struct mymod *d = m->private;

	seq_printf ( m, "count: %u\n", atomic_read ( &d->count ) );
	return 0;
}

static int mymod_open (struct inode *inode, struct file *file)
{
	return single_open ( file, mymod_show, pde_data ( inode ) );
}

static const struct proc_ops mymod_seq_ops = {
	.proc_open    = mymod_open,
	.proc_read    = seq_read,
	.proc_lseek   = seq_lseek,
	.proc_release = single_release,
};
```

For a list, provide `struct seq_operations` (`start`, `next`, `stop`, `show`) and use `seq_open()` / `seq_read()` / `seq_release()`, or let `proc_create_seq()` wire it for you. `seq_printf()`, `seq_puts()`, `seq_putc()`, and `seq_escape()` are the output primitives; they never overflow the internal buffer.

The iterator must tolerate concurrent modification: take a lock or an RCU read section around the walk, and do not sleep inside it if the underlying list requires an atomic lock.

## 5. Module refcounting

`struct proc_ops` has no `.owner` field, so an open proc file does **not** pin your module. Without protection, `rmmod` can pull the code out from under a reader and the next callback jumps into freed memory. Pin it manually:

```c
static int mymod_open (struct inode *inode, struct file *file)
{
	int ret;

	if ( !try_module_get ( THIS_MODULE ) )
		return -ENODEV;

	ret = single_open ( file, mymod_show, pde_data ( inode ) );
	if ( ret )
		module_put ( THIS_MODULE );

	return ret;
}

static int mymod_release (struct inode *inode, struct file *file)
{
	int ret = single_release ( inode, file );

	module_put ( THIS_MODULE );
	return ret;
}
```

Char devices get this for free with `.owner = THIS_MODULE` in `file_operations` — see [[character_devices]].

## 6. Pitfalls

- **`remove_proc_entry(name, entry)`** — the second argument is the parent directory, so the removal misses and the next `insmod` fails with "File exists". Keep the parent pointer, or call `proc_remove(entry)`.
- **Returning the buffer size instead of the actual length** — userspace gets pages of zero padding. Return `len` and honor `count`; `simple_read_from_buffer()` gets the protocol right.
- **A global static output buffer** — two concurrent readers corrupt each other. Use `seq_file` or per-open state allocated in `open` and freed in `release`.
- **`copy_from_user()` return value ignored** — a partial copy leaves uninitialized stack bytes in your parser. Always check it.
- **`tmp[count]` without the `count < sizeof(tmp)` check** — one-byte stack overflow from userspace input.
- **`single_open()` without `single_release()`** — the seq_file state leaks on every open.
- **`pde_data()` on an entry created without data** — returns garbage or crashes; use `proc_create_data()`.
- **Sleeping in the wrong context** — read/write/open callbacks are process context and may sleep; a timer or softirq that calls into the same code may not. See [[kernel_synchronization]].

## Related

- [[kernel_modules]] — module lifecycle, kbuild, parameters
- [[sysfs]] — the device-model alternative to procfs
- [[character_devices]] — `/dev` nodes for binary protocols and ioctl
- [[netlink]] — structured messages instead of text files
- [[kernel_synchronization]] — locking around iterators and shared state
- [[debugging_kernel]] — debugfs and tracing interfaces
