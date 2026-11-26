---
aliases:
- kfifo guide
- kernel FIFO
- kernel ring buffer
tags:
  - linux
  - kernel
  - kfifo
  - ring-buffer
  - spsc
  - c
  - cheatsheet
---

# Kernel ring buffers: `kfifo`
> lock-free single-producer/single-consumer queues, the API, and where the guarantees end

## 1. What `kfifo` is

`kfifo` is the kernel's generic FIFO implementation (`#include <linux/kfifo.h>`). It stores fixed-size elements in a circular buffer and maintains two indices: `in` (producer) and `out` (consumer). It is the right tool for passing events, bytes, or small records between contexts:

- hardirq → workqueue (network RX, GPIO events);
- producer kthread → consumer kthread;
- driver → userspace via `read()`, using `kfifo_to_user()`.

It is **not** a lock-free queue for arbitrary concurrency. The zero-lock guarantee applies to exactly one producer and one consumer. Everything else needs external locking.

`kfifo` is also not the BPF ring buffer (`bpf_ringbuf_*`) or the ftrace `ring_buffer`: those are separate subsystems with different maps and wakeup models. See [[xdp_ringbuf_filter]] for the BPF side.

## 2. Allocation and sizing

Three ways to create a FIFO:

```c
/* static: buffer lives in .bss, size must be a power of two */
DECLARE_KFIFO ( rx_fifo, u8, 1024 );

/* dynamic: kfifo_alloc() rounds the requested size UP to a power of two */
struct kfifo tx_fifo;
int ret = kfifo_alloc ( &tx_fifo, 4096, GFP_KERNEL );
if ( ret )
	return ret;
...
kfifo_free ( &tx_fifo );

/* caller-provided buffer: kfifo_init() rounds DOWN to a power of two */
u8 *buf = kmalloc ( 4096, GFP_KERNEL );
kfifo_init ( &tx_fifo, buf, 4096 );
```

The power-of-two requirement comes from the index arithmetic: the wrap is a mask, not a modulo. `kfifo_alloc()` hides the rounding; `kfifo_init()` silently shrinks a non-power-of-two buffer, which is a common source of "my FIFO holds less than I asked for". Pass a power of two.

`kfifo_free()` only pairs with `kfifo_alloc()`; do not call it on a static `DECLARE_KFIFO` or a caller-provided buffer.

## 3. The core API

For a FIFO declared as `DECLARE_KFIFO(fifo, u8, 1024)`, `n` is a number of **elements** (bytes here), not bytes in general. For `type = u32`, one element is four bytes.

|Call|Effect|
|---|---|
|`kfifo_in ( &fifo, buf, n )`|copy up to `n` elements in; returns elements copied|
|`kfifo_out ( &fifo, buf, n )`|copy up to `n` elements out; returns elements copied|
|`kfifo_out_peek ( &fifo, buf, n )`|copy up to `n` elements without consuming|
|`kfifo_peek ( &fifo, &val )`|read the next single element without consuming|
|`kfifo_len ( &fifo )`|elements currently queued|
|`kfifo_avail ( &fifo )`|free space in elements|
|`kfifo_is_empty ( &fifo )` / `kfifo_is_full ( &fifo )`|state predicates|
|`kfifo_reset ( &fifo )`|drop everything; not safe against concurrent access|
|`kfifo_size ( &fifo )`|capacity in elements|

`kfifo_in()` and `kfifo_out()` copy as much as fits and return a short count. A producer that must not lose data checks the return value or `kfifo_avail()` first. There is no overwrite mode: when the FIFO is full, new data is dropped.

## 4. Locking: where the guarantee ends

`kfifo` is safe **without locks for one concurrent producer and one concurrent consumer**. The implementation uses the necessary compiler and memory barriers so that a producer in hardirq context and a consumer in a workqueue cannot observe a torn element or a stale index.

|Producers|Consumers|Locking|
|---|---|---|
|1|1|none — the intended use|
|N|1|external lock around every `kfifo_in()`|
|1|N|external lock around every `kfifo_out()`|
|N|N|external lock|

For the multi-producer/consumer cases, use a spinlock. If the lock can also be taken from interrupt context, disable interrupts:

```c
static DEFINE_SPINLOCK ( fifo_lock );

/* producer, possibly in IRQ */
kfifo_in_spinlocked ( &fifo, &event, 1, &fifo_lock );

/* consumer */
kfifo_out_spinlocked ( &fifo, &event, 1, &fifo_lock );
```

The `_spinlocked` helpers take `spin_lock_irqsave()` internally. Do not mix them with your own locking of the same FIFO — that is double locking, not extra safety.

## 5. Variable-length records

Plain `kfifo_in()` preserves element boundaries only if every element is the same size. For messages of different lengths, declare a **record FIFO**: every record carries its own 1- or 2-byte length header, and the ordinary `kfifo_in()` / `kfifo_out()` macros switch to record semantics based on the fifo's type:

```c
struct event {
	u32 type;
	u32 value;
} ev;

/* dynamic record FIFO with a 1-byte length header; kfifo_rec_ptr_2 for 2 bytes */
struct kfifo_rec_ptr_1 ev_fifo;

if ( kfifo_alloc ( &ev_fifo, 1024, GFP_KERNEL ) )
	return -ENOMEM;

/* producer: the length header is written for you */
if ( kfifo_in ( &ev_fifo, &ev, sizeof ( ev ) ) != sizeof ( ev ) )
	/* FIFO full: the record did not fit and nothing was added */

/* consumer: check emptiness, peek the length, then take the record */
if ( !kfifo_is_empty ( &ev_fifo ) ) {
	unsigned int len = kfifo_peek_len ( &ev_fifo );

	if ( len > sizeof ( ev ) )
		kfifo_skip ( &ev_fifo );          /* drop an oversized record */
	else
		kfifo_out ( &ev_fifo, &ev, sizeof ( ev ) );
}
```

What changes in record mode:

- **`kfifo_in()` is all-or-nothing** — it writes the header and either stores the whole record or returns 0. No partial records.
- **`kfifo_out()` consumes the whole record** even when the destination buffer is smaller: it copies `min(len, n)` bytes and returns that count, but advances past the entire record. Peek the length first when truncation must not happen.
- **`kfifo_peek_len()` returns the next record's payload length**, not the queued byte count. It does not handle the empty case — check `kfifo_is_empty()` first, or the length comes from a stale header.
- **`kfifo_skip()` drops the next record** in record mode (one element in a plain FIFO).
- **`kfifo_avail()` subtracts the header**, so it is the largest record payload that still fits.
- In-place buffers use `static STRUCT_KFIFO_REC_1(1024) ev_fifo;` plus `INIT_KFIFO(ev_fifo);` — the header defines `STRUCT_KFIFO_REC_*` types, not `DECLARE_KFIFO_REC_*` macros.
- `kfifo_from_user()` / `kfifo_to_user()` also work in record mode: one record per call.

## 6. Crossing the userspace boundary

`kfifo_to_user()` and `kfifo_from_user()` copy between the FIFO and a `__user` buffer in one call:

```c
unsigned int copied;

if ( kfifo_to_user ( &rx_fifo, user_buffer, count, &copied ) )
	return -EFAULT;

return copied;
```

Both return `0` on success and report the number of bytes actually copied through the `copied` argument; a non-zero return means a userspace fault. They may sleep (page faults), so they belong in process context — a `read()`/`write()` callback, not an IRQ handler.

## 7. Example: IRQ to workqueue

```c
static void rx_work_fn (struct work_struct *work);

static DECLARE_KFIFO ( rx_fifo, u8, 1024 );
static DECLARE_WORK ( rx_work, rx_work_fn );

static irqreturn_t my_irq (int irq, void *data)
{
	u8 byte;

	while ( read_hw_byte ( &byte ) )
		kfifo_in ( &rx_fifo, &byte, 1 );   /* single producer */

	schedule_work ( &rx_work );
	return IRQ_HANDLED;
}

static void rx_work_fn (struct work_struct *work)
{
	u8 byte;

	while ( kfifo_out ( &rx_fifo, &byte, 1 ) )   /* single consumer */
		process_byte ( byte );
}
```

This is the canonical SPSC pattern: the IRQ is the only producer, the workqueue is the only consumer, so no lock is needed. `read_hw_byte()` and `process_byte()` are the device-specific ends of the pipe — a register read that returns 0 when the FIFO is empty, and your protocol handler; everything between them is the pattern. If a second IRQ source or a second worker can touch the FIFO, add a spinlock and switch to the `_spinlocked` helpers.

## 8. Pitfalls

- **Assuming `kfifo` is multi-producer safe** — two producers without a lock corrupt the indices and lose elements. The lock-free guarantee is 1P/1C only.
- **Expecting the requested size** — `kfifo_alloc()` rounds up, `kfifo_init()` rounds down. Query `kfifo_size()` if the exact capacity matters.
- **Treating `n` as bytes for non-`u8` FIFOs** — `kfifo_in()`/`kfifo_out()` count elements of the declared type.
- **Ignoring a short `kfifo_in()`** — in plain mode a full FIFO takes a prefix, in record mode it takes nothing; both drop data silently. Check the return value on loss-sensitive paths.
- **Calling `kfifo_peek_len()` or `kfifo_skip()` on an empty record FIFO** — neither checks emptiness: the length comes from a stale header, and `kfifo_skip()` consumes a record that does not exist, desynchronizing the queue. Test `kfifo_is_empty()` first.
- **`kfifo_to_user()` in atomic context** — it can fault and sleep; only call it from `read()`/`write()`.
- **Freeing the FIFO while a producer still runs** — stop the producer (disable the IRQ, cancel the work) before `kfifo_free()` or module unload.
- **Putting pointers in the FIFO** — the pointer may outlive the object it references. Copy the data, or manage the object's lifetime explicitly.
- **Using `kfifo_reset()` concurrently** — it is not synchronized with producers or consumers; quiesce them first.
- **Confusing `kfifo` with a zero-copy DMA ring** — `kfifo` copies. For DMA descriptors use the DMA API or `kfifo_dma_*` helpers.

## Related

- [[kernel_modules]] — module lifecycle and contexts
- [[kernel_synchronization]] — spinlocks and memory barriers when the 1P/1C guarantee does not apply
- [[kernel_timers]] — workqueues that consume the FIFO
- [[xdp_ringbuf_filter]] — the BPF ring buffer, a different mechanism
- [[character_devices]] — exposing a FIFO through `read()`/`write()`
- [[kfifo_threads]] — a runnable producer/consumer module and its integrity test
