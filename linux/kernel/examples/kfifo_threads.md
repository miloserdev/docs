---
aliases:
- kfifo threads example
- kfifo producer consumer module
- kfifo test module
tags:
  - linux
  - kernel
  - kfifo
  - kthread
  - concurrency
  - example
---

# kfifo between execution contexts
> a runnable module: SPSC without locks, MPSC with a spinlock, wait queues, and an integrity check

## 1. What the example builds

A module `kfifo_test` that starts N producer kthreads and one consumer kthread. Every producer pushes a fixed stream of `struct item` into a shared `kfifo`; the consumer checks that, per producer, the sequence numbers arrive in order and the payload is intact. The test finishes at load time, prints one line, and can be unloaded.

```bash
sudo insmod kfifo_test.ko producers=2 iterations=100000
sudo dmesg | tail -n 5
sudo rmmod kfifo_test
```

Expected output:

```
kfifo_test: 2 producer(s) x 100000 items, fifo 1024 elements
kfifo_test: consumed 200000 items, per-producer order intact
```

This note is the companion to [[kernel_ring_buffers]]: that one covers the API and the data structures, this one is the complete, runnable program.

## 2. The contract, stated precisely

`kfifo` is lock-free only in the SPSC configuration: **one** context calls `kfifo_in()`, **one** (possibly different) context calls `kfifo_out()`. The kernel-doc comment on every macro repeats that sentence, and it is the whole guarantee.

| Producers | Consumers | Required locking |
| --- | --- | --- |
| 1 | 1 | none |
| N | 1 | serialize producers (`kfifo_in_spinlocked()`) |
| 1 | N | serialize consumers (`kfifo_out_spinlocked()`) |
| N | M | serialize both sides |

The reason is the index update, not the data copy. `__kfifo_in()` ends with `fifo->in += len`, a non-atomic read-modify-write. Two producers that both read `in = 100` will both write `in = 101`, and one item is silently lost — no crash, no warning, just a gap that shows up much later as a corrupted stream. The same applies to `fifo->out` with two consumers.

Between one writer and one reader the barriers inside `kfifo` are sufficient: `kfifo_copy_in()` copies the payload and only then executes `smp_wmb()`, after which `in` is advanced. A consumer that observes the new `in` therefore observes the payload. See the circular-buffers document in Sources for the full argument.

## 3. The FIFO and the item

```c
#include <linux/kfifo.h>
#include <linux/kthread.h>
#include <linux/module.h>
#include <linux/spinlock.h>
#include <linux/completion.h>
#include <linux/wait.h>
#include <linux/delay.h>

#define MAX_PRODUCERS 4
#define ITEM_MAGIC    0x4b464946u	/* "KFIF" */

struct item {
	u32 magic;
	u32 producer;
	u32 seq;
	u32 sum;
};

static STRUCT_KFIFO_PTR ( struct item ) fifo;
static spinlock_t fifo_lock;
static wait_queue_head_t fifo_wq;
static struct completion test_done;
static atomic_t producers_done = ATOMIC_INIT ( 0 );

static struct task_struct *prod_task[MAX_PRODUCERS];
static struct task_struct *cons_task;

static unsigned int producers = 2;
static unsigned int iterations = 100000;
static unsigned int fifo_elems = 1024;
module_param ( producers, uint, 0444 );
module_param ( iterations, uint, 0444 );
module_param ( fifo_elems, uint, 0444 );
```

The FIFO must carry the element type. `STRUCT_KFIFO_PTR ( struct item )` declares a dynamically allocated FIFO whose `esize` is `sizeof(struct item)`; the plain `struct kfifo` is byte-typed (`esize = 1`), so pushing a struct through it copies one byte and silently truncates. For a static buffer the form is `DECLARE_KFIFO ( name, struct item, 1024 )`.

`kfifo_alloc ( &fifo, fifo_elems, GFP_KERNEL )` counts **elements** of the declared type and rounds the count up to a power of two. One `struct item` is one element, and `kfifo_in ( &fifo, &it, 1 )` copies 16 bytes.

`kfifo_alloc()` and `kfifo_init()` differ in units, which is a classic bug:

- `kfifo_alloc ( &fifo, n, gfp )` — `n` elements, rounded **up** to a power of two;
- `kfifo_init ( &fifo, buf, bytes )` — `bytes` of a caller-provided buffer, the element count is rounded **down**.

## 4. Single producer, single consumer: no locks

For one producer the whole synchronization is inside `kfifo`:

```c
/* producer context */
struct item it = { .magic = ITEM_MAGIC, .producer = 0, .seq = ++seq };
it.sum = it.producer * 2654435761u + it.seq;

if ( kfifo_in ( &fifo, &it, 1 ) != 1 )
	/* full: drop, retry later, or overwrite the oldest */;

/* consumer context */
struct item out;

if ( kfifo_out ( &fifo, &out, 1 ) == 1 )
	handle ( &out );
```

Both calls return the number of elements actually copied, `0` when the FIFO is full (in) or empty (out). They never sleep and never block, so this pair is legal from a hardirq handler on one side and a workqueue on the other.

The two calls must still be in different contexts to be lock-free — a single thread that calls both is fine, of course, but then there is no concurrency to worry about at all.

## 5. Multiple producers: one spinlock, one lockless reader

Two producers increment `in` concurrently, so the push must be serialized. `kfifo_in_spinlocked()` is a macro around `spin_lock_irqsave()` + `kfifo_in()` + `spin_unlock_irqrestore()`:

```c
static struct item make_item ( u32 producer, u32 seq )
{
	struct item it = {
		.magic = ITEM_MAGIC,
		.producer = producer,
		.seq = seq,
	};

	it.sum = producer * 2654435761u + seq;
	return it;
}

static int producer_fn ( void *arg )
{
	unsigned int id = (unsigned long) arg;
	unsigned int seq;

	for ( seq = 1; seq <= iterations; seq++ ) {
		struct item it = make_item ( id, seq );

		if ( kthread_should_stop() )
			break;

		while ( !kfifo_in_spinlocked ( &fifo, &it, 1, &fifo_lock ) ) {
			if ( kthread_should_stop() )
				goto done;
			/* full: back off instead of spinning on the lock */
			usleep_range ( 50, 100 );
		}
		wake_up_interruptible ( &fifo_wq );
	}

done:
	atomic_inc ( &producers_done );
	wake_up_interruptible ( &fifo_wq );
	return 0;
}
```

Notes on the locking choice:

- `kfifo_in_spinlocked()` uses `spin_lock_irqsave()`, so the same code works if one producer is a hardirq handler. If the caller already disabled interrupts, use `kfifo_in_spinlocked_noirqsave()` to avoid the double save/restore.
- The lock protects the **index update**, not the payload. The consumer still calls plain `kfifo_out()` without taking it: the lock turns N producers into one logical writer, and the FIFO remains SPSC from its point of view.
- For N consumers instead, `kfifo_out_spinlocked()` is the mirror image.
- The wait queue is woken after every successful push. In a real driver, wake only when the FIFO transitions from empty to non-empty.

## 6. The consumer and the wait queue

Polling `kfifo_out()` in a loop burns CPU; a kthread should sleep on a wait queue and be woken by the producer:

```c
static int consumer_fn ( void *arg )
{
	u32 expected[MAX_PRODUCERS] = { 0 };
	unsigned int total = 0;
	unsigned int target = producers * iterations;
	int ret = 0;

	while ( total < target ) {
		struct item it;

		if ( kthread_should_stop() )
			break;

		if ( !kfifo_out ( &fifo, &it, 1 ) ) {
			if ( atomic_read ( &producers_done ) == producers &&
			     kfifo_is_empty ( &fifo ) )
				break;
			wait_event_interruptible_timeout ( fifo_wq,
				!kfifo_is_empty ( &fifo ) ||
				atomic_read ( &producers_done ) == producers,
				msecs_to_jiffies ( 100 ) );
			continue;
		}

		if ( it.magic != ITEM_MAGIC || it.producer >= producers ||
		     it.seq != expected[it.producer] + 1 ||
		     it.sum != it.producer * 2654435761u + it.seq ) {
			pr_err ( "kfifo_test: corrupt item: producer=%u seq=%u expected=%u\n",
				 it.producer, it.seq, expected[it.producer] + 1 );
			ret = -EIO;
			break;
		}

		expected[it.producer] = it.seq;
		total++;
	}

	if ( ret )
		pr_err ( "kfifo_test: stopped after %u of %u items\n", total, target );
	else
		pr_info ( "kfifo_test: consumed %u items, per-producer order intact\n", total );

	complete ( &test_done );
	return ret;
}
```

Why `wait_event_interruptible_timeout()` and not plain `wait_event_interruptible()`: the condition involves an atomic counter, and a timeout turns any missed wakeup into a 100 ms delay instead of a hung module load. The timeout is not the correctness mechanism — `wait_event` re-checks the condition after enqueueing the waiter, so the normal path cannot lose a wakeup — it is a safety net while experimenting.

The consumer is lock-free with respect to the producers: it is the only reader, and the producers' spinlock is not its lock. Taking `fifo_lock` in the consumer would also work but would serialize it against pushes for no reason.

## 7. Load, wait, tear down

```c
static void stop_threads ( void )
{
	int i;

	if ( cons_task ) {
		kthread_stop ( cons_task );
		cons_task = NULL;
	}
	for ( i = 0; i < MAX_PRODUCERS; i++ ) {
		if ( prod_task[i] ) {
			kthread_stop ( prod_task[i] );
			prod_task[i] = NULL;
		}
	}
}

static int __init kfifo_test_init ( void )
{
	unsigned long timeout;
	int i, ret;

	/* the allocator would round up anyway; reject instead of printing
	 * a capacity that differs from the one the user asked for
	 */
	if ( !producers || producers > MAX_PRODUCERS ||
	     !is_power_of_2 ( fifo_elems ) )
		return -EINVAL;

	spin_lock_init ( &fifo_lock );
	init_waitqueue_head ( &fifo_wq );
	init_completion ( &test_done );
	atomic_set ( &producers_done, 0 );

	ret = kfifo_alloc ( &fifo, fifo_elems, GFP_KERNEL );
	if ( ret )
		return ret;

	for ( i = 0; i < producers; i++ ) {
		prod_task[i] = kthread_run ( producer_fn, (void *) (unsigned long) i,
					     "kfifo-prod/%d", i );
		if ( IS_ERR ( prod_task[i] ) ) {
			ret = PTR_ERR ( prod_task[i] );
			prod_task[i] = NULL;
			stop_threads ();
			kfifo_free ( &fifo );
			return ret;
		}
	}

	cons_task = kthread_run ( consumer_fn, NULL, "kfifo-cons" );
	if ( IS_ERR ( cons_task ) ) {
		ret = PTR_ERR ( cons_task );
		cons_task = NULL;
		stop_threads ();
		kfifo_free ( &fifo );
		return ret;
	}

	pr_info ( "kfifo_test: %u producer(s) x %u items, fifo %u elements\n",
		  producers, iterations, fifo_elems );

	timeout = wait_for_completion_timeout ( &test_done, msecs_to_jiffies ( 10000 ) );
	if ( !timeout ) {
		pr_err ( "kfifo_test: timed out\n" );
		ret = -ETIMEDOUT;
	}

	/* kthread_stop() also reaps the thread and returns its exit code */
	if ( cons_task ) {
		int cret = kthread_stop ( cons_task );

		cons_task = NULL;
		if ( timeout && cret )
			ret = cret;
	}

	stop_threads ();
	kfifo_free ( &fifo );
	return ret;
}

static void __exit kfifo_test_exit ( void ) { }

module_init ( kfifo_test_init );
module_exit ( kfifo_test_exit );
MODULE_LICENSE ( "GPL" );
MODULE_DESCRIPTION ( "kfifo SPSC/MPSC test with kthreads" );
```

Kernel threads created by `kthread_run()` are reaped only by `kthread_stop()`; a thread that returns on its own still owns a `task_struct` until someone calls it. That is why every pointer is stopped in one place, and set to `NULL` afterwards.

If the consumer fails early, the producers may be blocked on a full FIFO. `kthread_stop()` sets `KTHREAD_SHOULD_STOP` and wakes the task, the retry loop sees it and exits, then `kthread_stop()` returns. Always check `kthread_should_stop()` inside every retry/sleep loop, or unload hangs.

## 8. What the test actually proves

The per-producer sequence check catches:

- **lost items** — `seq` jumps, which is what a missing lock produces;
- **reordered items from one producer** — would require the barrier to be broken;
- **torn or overwritten payload** — `magic`/`sum` mismatch, which is what a reader that ignores `in` ordering would see;
- **cross-producer interleaving** — allowed and expected, which is why `expected[]` is per producer and not a single counter.

Run it with `producers=1` (lock-free SPSC) and `producers=2` (locked MPSC) and compare: both pass, but the single-producer run does not take the spinlock at all if you compile the push as plain `kfifo_in()`. To measure the cost of the lock, keep the same module and change only that line — the difference is the price of serializing the index update.

## 9. Sizing, backpressure, and the other API corners

- `kfifo_avail ( &fifo )` returns free **elements**; `kfifo_len()` returns queued elements; `kfifo_is_empty()`/`kfifo_is_full()` are the boolean forms.
- A full FIFO returns `0` from `kfifo_in()`. The primitive never blocks and never drops silently — the caller decides: drop the newest (return an error), drop the oldest (`kfifo_out()` one element, then retry), or apply backpressure.
- Backpressure from a kthread is a wait queue, as above. Backpressure from a hardirq is not possible: drop and count, or size the FIFO so it cannot overflow between drains.
- `kfifo_out_peek()` reads without advancing `out`; `kfifo_skip()` drops one element. Use them when the consumer needs to inspect a header before committing.
- Record FIFOs (`DECLARE_KFIFO_REC_1`, `kfifo_in()` with a byte count) store variable-length records with a length prefix. `kfifo_in()` then takes **bytes**, not elements — the element size of a record FIFO is 1. The push fails atomically if the record does not fit; it never splits a record.
- `kfifo_to_user()`/`kfifo_from_user()` copy directly to userspace for character devices; the `copied` out-parameter reports bytes transferred. See [[character_devices]].

## Pitfalls

- **Two producers without a lock.** No warning, no crash: one item per race disappears. The test above catches it only because the consumer validates sequences.
- **Locking only the producer while two consumers read.** `out` has the same read-modify-write race; use `kfifo_out_spinlocked()`.
- **Mixed element sizes.** `kfifo_alloc()` counts elements of the declared type, `kfifo_init()` counts bytes. Passing a byte count to `kfifo_alloc()` on a struct FIFO gives a FIFO `sizeof(struct)` times too large.
- **`kfifo_free()` on a static or caller-provided FIFO.** It calls `kfree()` on a buffer it does not own.
- **Unload with threads still running.** `rmmod` then touches freed memory. Stop every thread with `kthread_stop()` before `kfifo_free()`.
- **Spinning on a full FIFO in a kthread.** The consumer may be lower priority on the same CPU; sleep or wait, do not `cpu_relax()` in a loop.
- **Assuming the FIFO wakes anyone.** `kfifo` has no wait queue of its own; the wakeup is the caller's job, and it must happen after the push.

## Related

- [[kernel_ring_buffers]] — the `kfifo` API, record mode, DMA helpers
- [[kernel_synchronization]] — spinlocks, memory barriers, lockdep
- [[character_devices]] — `kfifo_to_user()` in a `read()` path
- [[lockdep_deadlock]] — proving the locking order in a module like this one
- [[debugging_kernel]] — when the test hangs instead of printing

## Sources

- [`include/linux/kfifo.h`](https://elixir.bootlin.com/linux/v6.12/source/include/linux/kfifo.h) — typed macros, return values, the "one concurrent reader and one concurrent writer" kernel-doc comments, `kfifo_in_spinlocked()`
- [`lib/kfifo.c`](https://elixir.bootlin.com/linux/v6.12/source/lib/kfifo.c) — `smp_wmb()` placement, power-of-two rounding, record mode
- [Circular buffers](https://docs.kernel.org/core-api/circular-buffers.html) — the memory-ordering argument for a single reader and a single writer
- [Kernel API documentation](https://docs.kernel.org/core-api/kernel-api.html) — generated reference for the FIFO functions
