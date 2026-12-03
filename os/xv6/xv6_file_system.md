---
aliases:
- xv6 file system
- xv6 buffer cache logging inode
- xv6 crash consistency
tags:
  - os
  - xv6
  - file-system
  - logging
  - inode
  - cheatsheet
---

# xv6 file system: buffer cache, logging and inodes
> a 512-byte-block Unix-like file system built from a buffer cache, a write-ahead log, inodes, directories and a file-descriptor table

## 1. Layers

```mermaid
flowchart LR
  sys["system calls"] --> fd["file descriptor table"]
  fd --> inode["inode layer"]
  inode --> log["logging layer"]
  log --> cache["buffer cache"]
  cache --> disk["disk blocks"]
  dir["directories / path lookup"] --> inode
  pipe["pipes"] --> fd
```

- **Buffer cache** keeps recently used disk blocks in memory and serializes access to each block.
- **Logging** groups multi-block updates into a transaction so a crash cannot leave a half-updated file system.
- **Inode layer** maps file offsets to disk blocks.
- **Directory layer** implements names and path lookup.
- **File descriptor layer** gives user processes `read`/`write`/`close` and pipes.

## 2. Disk layout

The file system uses fixed-size blocks (xv6 uses 512-byte blocks, the same as the disk sector size). A simplified layout is:

| Region | Contents |
|---|---|
| boot block | not used by the file system |
| superblock | size, inode count, log location |
| log | header plus a fixed number of log blocks |
| inode blocks | on-disk `struct dinode` array |
| bitmap blocks | one bit per data block |
| data blocks | file and directory contents |

The superblock is created by `mkfs`; the kernel reads it at mount time. `balloc`/`bfree` manage the data-block bitmap, taking the bitmap block's lock so two CPUs cannot allocate the same block.

## 3. Buffer cache

The buffer cache maps block numbers to `struct buf` objects with a valid/dirty state and a reference count:

- `bread(dev, block)` returns a locked, valid buffer, reading it from disk if needed;
- `bwrite(b)` writes a dirty buffer to disk;
- `brelse(b)` releases the buffer;
- `bpin`/`bunpin` keep a buffer from being evicted while a log transaction references it.

The cache is a fixed array with an LRU replacement policy. A buffer is locked while a caller uses it; the cache lock protects the LRU list, not the buffer contents.

## 4. Logging

A single file operation may update many blocks: an inode, bitmap blocks and data blocks. If the machine crashes after some writes, the file system would be inconsistent. xv6 uses a **write-ahead log**:

1. `begin_op()` starts a transaction and reserves log space;
2. the file system modifies cached buffers;
3. `log_write(b)` records that a buffer is part of the transaction and pins it;
4. `end_op()` commits: the log blocks are written to disk first, then the log header marks the transaction committed, then the home locations are updated;
5. on recovery, the kernel replays a committed log or discards an incomplete one.

```c
/* xv6-style sketch */
begin_op();
bp = bread(dev, block);
/* modify bp->data */
log_write(bp);
brelse(bp);
end_op();
```

The log is limited in size, so a single transaction cannot touch an unbounded number of blocks; xv6 splits large operations accordingly. `log_write` also coalesces repeated writes to the same block within a transaction.

## 5. Inodes

An inode describes one file, directory or device. The on-disk `struct dinode` holds the type, link count, size and block addresses. xv6 uses:

- **direct blocks** — the first `NDIRECT` data block addresses in the inode;
- **one indirect block** — a data block containing further block addresses;
- no double or triple indirection.

The in-memory `struct inode` adds a reference count, a lock and a validity flag. The operations are:

| Operation | Role |
|---|---|
| `ialloc` | allocate a free on-disk inode and initialize its type |
| `iget` | return an in-memory inode for a disk inode, without locking it |
| `ilock` / `iunlock` | load the inode from disk and protect its fields |
| `readi` / `writei` | copy data between user memory and the inode's blocks |
| `itrunc` | free all data blocks of an inode |
| `iput` | drop a reference; free the inode when the last reference and link count are gone |

`readi` and `writei` walk direct and indirect blocks, allocate blocks through `balloc`, and update the inode size. `writei` must be wrapped in a log transaction because it can modify the inode, bitmap and data blocks.

## 6. Directories and path lookup

A directory is a file whose data is an array of `struct dirent` records: an inode number and a name. `dirlookup` searches a directory for a name; `dirlink` adds a new name. Every directory contains `.` and `..`.

`namei(path)` resolves a path by starting at the root or the current directory and calling `namex`/`skipelem` for each component. For each component it:

1. locks the parent directory inode;
2. calls `dirlookup`;
3. returns a locked inode and the remaining path.

Relative paths start at `p->cwd`; absolute paths start at the root inode. Path traversal is serialized by the inode locks; a concurrent rename or unlink can change what a name means.

## 7. File descriptors and pipes

The per-process `ofile[]` table points to `struct file` objects. A file object records its type (`FD_NONE`, `FD_PIPE`, `FD_INODE`), reference count, readable/writable flags and offset.

- `filealloc` finds a free file object;
- `filedup` increments the reference count (used by `fork` and `dup`);
- `fileclose` decrements it and frees the object when it reaches zero;
- `fileread`/`filewrite` dispatch to the pipe or inode implementation;
- `filestat` fills a `struct stat`.

A pipe is a small ring buffer with a read end and a write end. A reader sleeps when the buffer is empty and writers exist; it sees end-of-file when all write ends are closed. A writer sleeps when the buffer is full. The pipe code must wake the opposite side on every state change.

## 8. Crash consistency boundaries

The log makes a group of updates atomic, but only if every path uses it:

- a multi-block file write must be inside `begin_op`/`end_op`;
- `writei` must call `log_write` for the inode, bitmap and data blocks it changes;
- a directory update and the inode link count must be in the same transaction when they must agree;
- block allocation and the bitmap update must be logged together.

A write that bypasses the log can leave a block marked used but unreferenced, or an inode pointing at freed data after a crash.

## 9. Pitfalls

- Writing a data block without logging the inode/bitmap update; a crash leaves an inconsistent size or allocation.
- Forgetting to pin a buffer that is part of a transaction.
- Holding the buffer cache lock while doing disk I/O or sleeping.
- Locking the inode in the wrong order relative to the directory lock.
- Forgetting to update link counts on create/unlink/rename.
- Treating a directory as a stream of bytes instead of an array of `dirent` records.
- Ignoring the limited transaction size and overflowing the log.
- Forgetting that a pipe reader must see EOF only after every write end is closed.

## Sources

- Russ Cox, Frans Kaashoek, Robert Morris, *xv6*, draft 4 Sep 2018: chapter 6 (file system: buffer cache, logging, inodes, directories, path names, file descriptors and pipes).
- xv6 source: `bio.c`, `log.c`, `fs.c`, `file.c`, `pipe.c`, `sysfile.c`.
- The log and inode pseudocode follows xv6's structure; it is a sketch, not a compiled kernel module.

## Related

- [[xv6_processes]] — the file-descriptor table that `fork` copies
- [[xv6_locks]] — buffer and inode locks, sleep/wakeup in pipes and disk I/O
- [[vfs]] — the Linux superblock/inode/dentry/file model
- [[block_io]] — Linux bios and blk-mq beneath the file system
- [[memory_management]] — buffer cache and page allocation in a production kernel
