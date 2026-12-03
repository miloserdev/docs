---
aliases:
- Linux block layer
- bio and blk-mq
- submit_bio
- block I/O
tags:
  - linux
  - kernel
  - block
  - bio
  - blk-mq
  - cheatsheet
---

# Block I/O: bio, blk-mq and request completion
> the VFS and page cache speak in pages; the block layer turns them into bios, blk-mq builds requests, and the driver completes them by tag

## 1. The layers

A buffered file read or write travels through:

```mermaid
flowchart LR
  app["user read/write"] --> vfs["VFS + page cache"]
  vfs --> bio["bio"]
  bio --> mq["blk-mq staging + hardware queues"]
  mq --> drv["driver queue_rq"]
  drv --> hw["device"]
  hw --> done["bio_endio / blk_mq_end_request"]
```

- **VFS/page cache** decides which pages are needed and when to write them back.
- **bio** describes one I/O operation over a set of pages: a sector, a size and a direction.
- **blk-mq** merges and queues bios, assigns tags and dispatches requests to hardware queues.
- The **driver** consumes requests (or bios) and completes them; completion may happen in interrupt context.

## 2. struct bio

A bio is the block layer's unit of I/O. The fields that matter:

| Field | Meaning |
|---|---|
| `bi_iter` | current sector, byte size and bvec position |
| `bi_opf` | operation (`REQ_OP_*`) and flags (`REQ_SYNC`, `REQ_FUA`, …) |
| `bi_bdev` | target block device |
| `bi_end_io` | completion callback |
| `bi_private` | caller's context for the callback |
| `bi_status` | `blk_status_t` result, set at completion |
| `bi_io_vec` / `bi_vcnt` | the page vector describing the payload |

The `bio_vec` array (`bi_io_vec`) holds `(page, offset, length)` segments. `bio_for_each_segment()` iterates them; drivers should not assume the bio has not been split before it reaches them.

## 3. Submitting a bio

```c
/* kernel-side sketch; not compiled here */
#include <linux/bio.h>
#include <linux/blkdev.h>

struct io_ctx {
	struct completion done;
	blk_status_t status;
};

static void bio_done(struct bio *bio)
{
	struct io_ctx *ctx = bio->bi_private;

	ctx->status = bio->bi_status;
	complete(&ctx->done);
	bio_put(bio);
}

static int issue_read(struct block_device *bdev, sector_t sector,
	              struct page *page, unsigned int len, struct io_ctx *ctx)
{
	struct bio *bio = bio_alloc(bdev, 1, REQ_OP_READ, GFP_NOIO);
	if (!bio)
		return -ENOMEM;

	bio->bi_iter.bi_sector = sector;
	bio->bi_end_io = bio_done;
	bio->bi_private = ctx;

	if (bio_add_page(bio, page, len, 0) != len) {
		bio_put(bio);
		return -EIO;
	}
	submit_bio(bio);
	return 0;
}
```

The current signature is `bio_alloc(bdev, nr_vecs, opf, gfp)`; `bio_add_page()` returns the number of bytes added, so check it. `submit_bio()` returns void: the result arrives through `bi_status` in `bi_end_io`. The completion callback must `bio_put()` the bio; the caller must keep the pages alive until completion.

For a synchronous caller, `submit_bio_wait(bio)` waits and returns a status; the caller still owns and puts the bio. `submit_bio_wait()` is convenient in process context, not in atomic context.

## 4. Operation flags

| Flag | Meaning |
|---|---|
| `REQ_OP_READ` / `REQ_OP_WRITE` | data direction |
| `REQ_OP_FLUSH` | flush the device cache |
| `REQ_OP_DISCARD` / `REQ_OP_WRITE_ZEROES` | discard or zero ranges |
| `REQ_SYNC` | synchronous/priority I/O hint |
| `REQ_META` | filesystem metadata |
| `REQ_PREFLUSH` | flush before the data |
| `REQ_FUA` | force unit access: data must reach stable storage |
| `REQ_NOWAIT` | do not block; may fail with `BLK_STS_AGAIN` |

Flush and FUA semantics depend on the device cache; filesystems use them to implement barriers and `fsync`. `REQ_NOWAIT` is used by polled/io_uring paths and callers that cannot sleep.

## 5. blk-mq

Modern block devices use the multi-queue mechanism:

- **software staging queues** (`struct blk_mq_ctx`) are per-CPU/per-node and can merge or schedule requests;
- **hardware dispatch queues** (`struct blk_mq_hw_ctx`) map to the device's submission queues;
- each request has a **tag**; the driver returns the tag on completion, so the block layer finds the request without a linear search;
- an I/O scheduler (`none`, `mq-deadline`, `kyber`, `bfq`) may reorder requests between the software and hardware stages.

A request-based driver implements `blk_mq_ops.queue_rq`, calls `blk_mq_start_request()` before handing the request to hardware, and completes it with `blk_mq_end_request()` or partially with `blk_update_request()`. A bio-based driver implements `block_device_operations.submit_bio` and consumes the bio directly.

`blk_mq_submit_bio()` is the internal bridge from a bio to a request; drivers normally do not call it. The block layer does not guarantee completion order, even for requests submitted in order; filesystems and upper layers handle dependencies.

## 6. Requests, disks and queues

- `struct gendisk` represents a disk; `struct block_device` represents an open block device.
- A `request_queue` holds the queue limits, elevator and tag set.
- Drivers allocate a tag set (`blk_mq_alloc_tag_set()`), a disk (`blk_mq_alloc_disk()`), and register with `add_disk()`; removal uses `del_gendisk()`.
- The queue's sysfs directory exposes the scheduler, queue depth, rotational flag and limits under `/sys/block/<dev>/queue/`.

Stacking drivers (dm, md, loop) clone or chain bios; `bio_chain()` ties completions, `bio_split()` splits a large bio, and the original bio must not complete before its clones.

## 7. Buffered, direct and polled I/O

- **Buffered I/O** goes through the page cache; writeback converts dirty folios into bios later. This is the default for ordinary file I/O.
- **Direct I/O** (`O_DIRECT`) bypasses the page cache and submits bios for the caller's pages; alignment and size constraints come from the device and filesystem. `iomap` is the common helper for filesystems.
- **Polled I/O** (`REQ_POLLED`, io_uring) lets the submitter poll for completion instead of taking an interrupt; the driver must implement `poll`.
- **`REQ_NOWAIT`** paths must handle `BLK_STS_AGAIN`; they cannot rely on blocking until a tag or memory is available.

## 8. Driver-side iteration

A driver that receives a bio/request can walk its payload:

```c
/* driver-side sketch */
struct bio_vec bv;
struct bvec_iter iter;

bio_for_each_segment(bv, bio, iter) {
	void *addr = page_address(bv.bv_page) + bv.bv_offset;
	/* program DMA or copy bv.bv_len bytes from addr */
}
```

The driver must not sleep in a completion callback that runs in interrupt/softirq context; defer work that needs process context. The pages belong to the submitter until the bio completes; do not release them early.

## 9. Pitfalls

- Calling `bio_put()` before completion, or calling `bio_endio()` twice.
- Forgetting `bio_put()` in the completion callback; the bio leaks.
- Assuming `submit_bio()` reports an error synchronously; errors arrive via `bi_status`.
- Using `GFP_KERNEL` for `bio_alloc()` in atomic context; use `GFP_NOIO`/`GFP_ATOMIC` and respect the context.
- Assuming the bio is not split or that its bvecs are physically contiguous.
- Releasing pages before the I/O completes.
- Sleeping in a completion callback that may run in interrupt context.
- Ignoring `BLK_STS_AGAIN` on `REQ_NOWAIT` submissions.
- Assuming completion order across queues or devices.
- Using the legacy single-queue request path for a new blk-mq driver.

## Sources

- Robert Love, *Linux Kernel Development*, 3rd ed., chapter 14 (the block I/O layer) — bios, requests, queues and submission.
- Linux kernel documentation, *Multi-Queue Block IO Queueing Mechanism (blk-mq)*: <https://docs.kernel.org/block/blk-mq.html>
- Linux kernel documentation, *Block layer*: <https://docs.kernel.org/block/index.html>
- Current kernel source: `include/linux/bio.h`, `include/linux/blk-mq.h`, `include/linux/blk_types.h`, `block/`.
- The bio signatures were checked against `include/linux/bio.h` in current mainline; the sketch is not compiled here because it needs a kernel build tree.

## Related

- [[vfs]] — the file and page-cache layer above the block layer
- [[memory_management]] — pages, folios and the allocator behind a bio
- [[interrupts]] — completion context and why callbacks must not sleep
- [[character_devices]] — another driver-facing interface with `file_operations`
- [[kernel_modules]] — driver/module lifetime and resource cleanup
