---
aliases:
- MTX file system
- MTX EXT2
- MTX buffer cache
tags:
  - os
  - mtx
  - file-system
  - ext2
  - buffer-cache
  - cheatsheet
---

# MTX file system: EXT2, path lookup and the buffer cache
> MTX implements an EXT2-compatible on-disk format, walks directories by inode number, and caches disk blocks with a producer/consumer-style buffer manager

## 1. Layers

```mermaid
flowchart LR
  app["user read/write"] --> fd["per-process fd table"]
  fd --> inode["inode and offset"]
  inode --> path["directory / path lookup"]
  inode --> buf["buffer cache"]
  buf --> ide["IDE block driver"]
  ide --> disk["disk"]
```

- **File descriptor layer** — `open`, `read`, `write`, `close`, `lseek` over a per-process table.
- **Inode layer** — maps a file offset to a disk block and tracks size, mode and link count.
- **Directory/path layer** — resolves names to inode numbers.
- **Buffer cache** — keeps disk blocks in memory and coordinates concurrent access.
- **Block driver** — IDE (or another block device) moves sectors between the cache and the disk.

## 2. EXT2 on disk

EXT2 divides the disk into block groups to keep metadata close to its data. A simplified layout per group:

| Region | Contents |
|---|---|
| boot block | first 1024 bytes, not part of the file system |
| superblock | magic `0xEF53`, block size, inode count, group count, mount state |
| group descriptor table | where each group's bitmaps and inode table live |
| block bitmap | one bit per data block |
| inode bitmap | one bit per inode |
| inode table | fixed-size inode records |
| data blocks | file and directory contents |

An inode stores the file type, permissions, owner, size, timestamps, link count and block pointers. The block pointers are:

- **direct** blocks for the first small offsets;
- **single indirect** — a block of block numbers;
- **double indirect** — a block of pointers to indirect blocks;
- **triple indirect** — one more level.

A directory is a file whose data blocks contain `struct ext2_dir_entry`: inode number, record length, name length, file type and the name (the name is not NUL-terminated; `name_len` bounds it).

## 3. Mounting and path lookup

MTX keeps a mount table that maps a mount point to a device and a root inode. Path resolution starts at the root inode or the process's current directory:

1. split the path into components;
2. for each component, read the directory's data blocks;
3. scan the directory entries for a matching name;
4. load the inode with that number;
5. continue with the next component.

The inode cache avoids re-reading the same inode; the buffer cache avoids re-reading the same directory or data block. A path lookup can be slow on a cold cache because each component is a directory data read followed by an inode read.

`mkfs` writes the superblock, group descriptors, bitmaps, inode table and the root directory. MTX's mkfs is deliberately small; it demonstrates the format rather than implementing every EXT2 feature.

## 4. File descriptors

Each process has a file-descriptor table. An entry records:

- the inode (or pipe/device object);
- the current offset;
- open mode (read/write/append);
- reference count.

`open` resolves the path, checks permissions, allocates a descriptor and returns its index. `read`/`write` lock the inode, map the offset to a block (allocating blocks for a write), copy data through the buffer cache, and advance the offset. `close` drops the descriptor; the inode is freed when its last reference and link count are gone.

Pipes and devices reuse the same descriptor abstraction: a read from a pipe or the console blocks until data is available, and `read` returns the bytes rather than exposing the underlying block device.

## 5. The buffer cache

The buffer cache maps `(device, block)` to an in-memory buffer with:

- data and block size;
- a valid/dirty state;
- a lock or busy flag;
- a reference count;
- hash/queue links.

A typical `getblk`:

1. hash the device and block number;
2. if the buffer is already cached, wait for it to become free and return it;
3. otherwise take a free buffer from the free list;
4. if the victim is dirty, write it back before reuse;
5. insert the buffer into the hash queue and mark it busy;
6. on a miss, read the block from disk.

`brelse` releases the buffer; a delayed-write policy keeps dirty buffers in the cache and writes them later, while a synchronous policy writes before returning. MTX's chapter 12 compares the Unix buffer algorithm with simpler producer/consumer (PV) algorithms: the Unix design combines hashing, free lists and LRU-like replacement; the PV designs use semaphores to coordinate producers and consumers of buffers and are easier to reason about in a teaching kernel.

```c
/* MTX-style sketch */
Buf *bread(uint dev, uint block)
{
	Buf *b = getblk(dev, block);
	if (!b->valid) {
		ide_read(dev, block, b->data);
		b->valid = 1;
	}
	return b;
}
```

## 6. Block I/O and the IDE driver

The IDE driver turns a block request into one or more sector transfers:

- program the drive registers (LBA, sector count, command);
- wait for the controller to become ready;
- transfer data through the data port (PIO) or DMA;
- on completion, the IDE interrupt wakes the waiting request.

The buffer cache sits above the driver, so a file-system read of a 1 KiB block may become one or more 512-byte sector reads. The driver must serialize access to the controller and handle errors, retries and timeouts; the buffer layer must never hold its global lock while waiting for the disk.

## 7. Crash consistency

EXT2 is not a journaling file system. A crash between updating a bitmap, an inode and a directory block can leave inconsistencies; `fsck` repairs them by scanning the metadata. MTX demonstrates the format and the I/O path rather than a production crash-recovery design. A journaling file system (or a log-structured design) would make multi-block updates atomic; see [[xv6_file_system]] for a small write-ahead log.

## 8. Pitfalls

- Holding the buffer-cache lock while waiting for disk I/O or sleeping.
- Reusing a dirty buffer without writing it back.
- Forgetting to validate `name_len` when reading a directory entry; names are not NUL-terminated.
- Assuming a directory entry fills the block; `rec_len` may include free space to the next entry.
- Mishandling indirect blocks at the direct/indirect boundary; off-by-one errors corrupt the file.
- Forgetting to update the inode size or the block bitmap inside the same logical operation.
- Using a stale inode after a rename/unlink; the inode number can be reused.
- Treating a block device as byte-addressable; I/O is in sectors/blocks with alignment rules.
- Assuming EXT2 is crash-safe without fsck or a journal.

## Sources

- K.C. Wang, *Design and Implementation of the MTX Operating System*, Springer 2015: chapter 11 (file-operation levels, EXT2 specification, mkfs, EXT2 implementation, extensions) and chapter 12 (block I/O buffers, Unix buffer management, simple and optimal PV algorithms), chapter 10.8 (IDE hard disk driver).
- EXT2 file-system specification (superblock, group descriptors, inodes, directory entries, block mapping).
- The buffer and path pseudocode is an original summary; it is not compiled here.

## Related

- [[mtx_memory]] — the buffer cache and user pages share the same physical memory
- [[mtx_interrupts]] — the IDE interrupt that completes a block transfer
- [[vfs]] — the Linux superblock/inode/dentry/file model
- [[block_io]] — Linux bios and blk-mq beneath a file system
- [[xv6_file_system]] — a small file system with a write-ahead log
