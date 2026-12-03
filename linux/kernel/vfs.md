---
aliases:
- Linux VFS
- virtual filesystem
- dentry and inode
- file_operations
tags:
  - linux
  - kernel
  - vfs
  - filesystems
  - dcache
  - cheatsheet
---

# VFS: superblocks, inodes, dentries and files
> user space sees paths and file descriptors; the VFS turns them into superblock, inode, dentry and file objects and calls the filesystem's methods

## 1. The four objects

The Virtual File System is the kernel layer that makes `open`, `read`, `write`, `stat`, `rename` and the rest work the same on every filesystem. Its core objects are:

| Object | Represents |
|---|---|
| `struct super_block` | one mounted filesystem instance |
| `struct inode` | one filesystem object (file, directory, symlink, device, FIFO) |
| `struct dentry` | one name in one directory; the dentry cache (dcache) lives in RAM |
| `struct file` | one open file description, usually behind a file descriptor |

A dentry points to an inode; many dentries can point to one inode (hard links). A directory inode has at most one dentry for a given name, and a file object holds a reference to its dentry while open, which keeps the inode alive.

## 2. Registration and mounting

A filesystem registers a `struct file_system_type` with `register_filesystem()`. The type names the filesystem, declares its mount parameters and provides `get_tree()` (through the mount API) to create a superblock. `unregister_filesystem()` removes it. `/proc/filesystems` lists the registered types.

The VFS calls the filesystem's `super_operations` to allocate and destroy inodes, write them back, sync or freeze the filesystem, report statistics and reclaim cached objects. Inode lifetime is usually: `alloc_inode()` → cached → `evict_inode()` → `destroy_inode()`/`free_inode()`.

## 3. Inodes, dentries and path lookup

Path lookup starts at a root or a file-descriptor directory and walks component by component through the dcache. A cache miss calls the parent inode's `lookup()` method; the filesystem returns a positive or negative dentry and instantiates the inode.

Key rules:

- dentries are **not** written to disk; they are a cache and can be reclaimed;
- a **negative dentry** says "this name does not exist" and is useful to cache that fact;
- `dentry_operations.d_revalidate()` can invalidate a cached dentry when the backing store changed (network filesystems);
- `lookup()` is called with the directory inode's semaphore held and must call `d_add()`/`d_splice_alias()` appropriately;
- path lookup can run in RCU-walk mode; methods that cannot work without blocking return `-ECHILD` so the VFS retries in ref-walk mode.

An inode's `i_op` points to `struct inode_operations`: `lookup`, `create`, `link`, `unlink`, `mkdir`, `rmdir`, `rename`, `get_link`, `permission`, `getattr`, `setattr`, `atomic_open` and friends. These are the filesystem-specific implementations the VFS dispatches to.

## 4. The file object

`open()` creates a `struct file`, points it at the dentry and the inode's `file_operations`, then calls the filesystem's `open` method. A file descriptor is an index into the process's file table that refers to this file object.

The important `file_operations` methods in current kernels are:

| Method | Called for |
|---|---|
| `open`, `release` | first open and final close |
| `read_iter`, `write_iter` | buffered or direct I/O with `struct iov_iter` |
| `read`, `write` | legacy single-buffer interfaces; new code should prefer `read_iter`/`write_iter` |
| `poll` | `poll`/`epoll` readiness |
| `unlocked_ioctl`, `compat_ioctl` | device/FS-specific commands |
| `mmap` | mapping file or device pages into user space |
| `fsync` | flushing file data and metadata |
| `llseek`, `fallocate`, `fsync`, `splice_*` | the corresponding system calls |

`read_iter`/`write_iter` receive a `struct kiocb` (offset, flags, file) and a `struct iov_iter` (the user or kernel buffer); use `copy_to_iter()`/`copy_from_iter()` rather than touching user pointers directly.

## 5. Address space and page cache

Each inode with cached data has an `address_space` (usually `inode->i_data`). The page cache stores file contents in **folios** (one or more pages, introduced to make large-page handling efficient). The modern `address_space_operations` methods are folio-based:

| Method | Role |
|---|---|
| `read_folio` | read one folio from storage and mark it uptodate |
| `readahead` | start asynchronous readahead |
| `writepages` | write dirty folios back |
| `dirty_folio` | mark a folio dirty (for example after a write to a mapped page) |
| `write_begin` / `write_end` | prepare and finish a buffered write |
| `invalidate_folio` | discard private data when a folio is truncated |
| `direct_IO` | bypass the page cache for `O_DIRECT` |
| `migrate_folio` | move a folio during compaction |

Dirty means "changed in memory, not yet on storage"; writeback clears dirty and sets writeback until the device acknowledges the write. `fsync`/`fdatasync` report writeback errors; the address space tracks them with `mapping_set_error()` and the file's error cursor.

## 6. Locking

- The inode semaphore (`i_rwsem`) serializes operations that change the inode or its namespace position.
- The dentry lock protects dentry state; the dcache is designed for concurrent lookups.
- A filesystem that supports freezing must take `sb_start_write()` around writes and cooperate with `freeze_super`/`thaw_super`.
- Page-cache removal requires the inode's `i_rwsem` exclusively; adding pages takes `invalidate_lock`.
- Superblock and inode operations are generally called without VFS locks held (unless documented otherwise) and may sleep; they are process-context operations.

## 7. Writing a small filesystem or pseudo-file

For a simple character or pseudo-file, the pattern is:

1. define `file_operations` (and, if needed, `inode_operations`);
2. register a device or create a file through `procfs`, `sysfs`, `debugfs` or a filesystem;
3. use helpers such as `simple_read_from_buffer()`, `simple_write_to_buffer()`, `simple_open()` and `seq_file` instead of reimplementing them;
4. release the inode and any private data in `evict_inode`/`destroy_inode`.

A read-only proc file that returns a constant string needs only `read_iter` (or `read`), `open` and `release`; a writable one must validate and bound every write.

```c
/* kernel-side sketch; not compiled here */
#include <linux/fs.h>
#include <linux/module.h>
#include <linux/uaccess.h>
#include <linux/uio.h>

static ssize_t demo_read(struct kiocb *iocb, struct iov_iter *to)
{
	static const char text[] = "hello from the VFS\n";
	return copy_to_iter(text, sizeof text - 1, to);
}

static ssize_t demo_write(struct kiocb *iocb, struct iov_iter *from)
{
	char buf[32];
	size_t n = min(iov_iter_count(from), sizeof buf);

	if (copy_from_iter(buf, n, from) != n)
		return -EFAULT;
	return (ssize_t)n;             /* accept and discard for this demo */
}

static int demo_open(struct inode *inode, struct file *file) { return 0; }
static int demo_release(struct inode *inode, struct file *file) { return 0; }

static const struct file_operations demo_fops = {
	.owner     = THIS_MODULE,
	.open      = demo_open,
	.release   = demo_release,
	.read_iter = demo_read,
	.write_iter = demo_write,
	.llseek    = no_llseek,
};
```

Registering the `file_operations` with a character device or a pseudo-filesystem is covered in [[character_devices]], [[procfs]] and [[sysfs]].

## 8. Pitfalls

- Treating a dentry as persistent storage; dentries and inodes are caches and can be reclaimed.
- Returning `-ENOENT` from `lookup()` for a missing name; return a negative dentry instead.
- Forgetting `d_add()`/`d_splice_alias()` or the inode reference in `lookup()`.
- Calling `file->f_op->read()` directly without the VFS's locking and range checks.
- Using legacy `read`/`write` for new code instead of `read_iter`/`write_iter`.
- Mixing page-based and folio-based address-space methods in new filesystems.
- Marking a folio uptodate on a failed read, or forgetting to unlock it.
- Allocating in `evict_inode()` while holding locks that reclaim may need.
- Assuming request completion order is preserved; the block layer and devices do not guarantee it.

## Sources

- Robert Love, *Linux Kernel Development*, 3rd ed., chapter 13 (the virtual filesystem) — objects, dentries, inodes, files and the page cache.
- Linux kernel documentation, *Overview of the Linux Virtual File System*: <https://docs.kernel.org/filesystems/vfs.html>
- Linux kernel documentation, *Filesystem Mount API*: <https://docs.kernel.org/filesystems/mount_api.html>
- Current kernel source: `include/linux/fs.h`, `include/linux/dcache.h`, `include/linux/pagemap.h`, `fs/`.
- The `file_operations` sketch was checked against the current VFS documentation; it is not compiled here because it needs a kernel build tree.

## Related

- [[character_devices]] — registering `file_operations` through a character device
- [[procfs]] — `/proc` files as a pseudo-filesystem
- [[sysfs]] — device-model attributes through kernfs
- [[kernel_modules]] — module lifetime and devres cleanup
- [[block_io]] — the block layer beneath the page cache
- [[memory_management]] — the page allocator and page cache interaction
