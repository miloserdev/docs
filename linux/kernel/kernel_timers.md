---
aliases:
- kernel timers
- hrtimer guide
- workqueue guide
tags:
  - linux
  - kernel
  - timers
  - hrtimer
  - workqueue
  - deferred-work
  - cheatsheet
---

# Kernel timers and deferred work
> `timer_list`, hrtimers, workqueues, tasklets and threaded IRQs — and which context each one runs in

## 1. Time units and wrap

The kernel measures coarse time in **jiffies**, a counter incremented by the timer tick. `HZ` is the tick rate (100, 250, or 1000 depending on configuration), so one jiffy is 1/HZ seconds.

```c
unsigned long deadline = jiffies + msecs_to_jiffies ( 500 );

if ( time_after ( jiffies, deadline ) )
	/* deadline passed */
```

- `msecs_to_jiffies()` / `usecs_to_jiffies()` convert to ticks; `jiffies_to_msecs()` converts back.
- Never compare jiffies with `<` or `>` directly: the counter wraps (after about 49 days at HZ=1000 on 32-bit; much later on 64-bit). Use `time_after()`, `time_before()`, `time_after_eq()`.
- For nanosecond precision and timestamps, use `ktime_t`: `ktime_get()`, `ktime_get_boottime()`, `ms_to_ktime()`, `ktime_add_ms()`.

## 2. `timer_list`: the softirq timer

A `timer_list` fires once after a delay. Its callback runs in **softirq (BH) context**: it cannot sleep, cannot take a mutex, and must finish quickly.

```c
struct mydev {
	struct timer_list timer;
	struct work_struct work;
	unsigned int      period_ms;
};

static void my_timer_cb (struct timer_list *t)
{
	struct mydev *d = from_timer ( d, t, timer );

	schedule_work ( &d->work );      /* escape to process context */
}

/* init */
timer_setup ( &d->timer, my_timer_cb, 0 );
mod_timer ( &d->timer, jiffies + msecs_to_jiffies ( d->period_ms ) );

/* teardown */
del_timer_sync ( &d->timer );        /* waits for a running callback */
```

- `timer_setup()` initializes the callback and flags; `add_timer()` arms it, `mod_timer()` arms or re-arms it (and is the normal choice).
- `del_timer()` only dequeues; if the callback is already running on another CPU, it continues. `del_timer_sync()` waits for it to finish — use it before freeing the containing struct.
- A callback that re-arms itself must be stopped with `timer_shutdown_sync()` (6.2+) during teardown; it deactivates the timer and prevents re-arming, closing the race that plain `del_timer_sync()` leaves open.
- Do not call `del_timer_sync()` from the callback itself: it would wait for the callback that is currently executing.

## 3. hrtimers: precision below a jiffy

An hrtimer is driven by a high-resolution clock and fires at a `ktime_t` deadline. The callback runs in **hardirq context by default** — even stricter than a timer:

```c
static enum hrtimer_restart my_hrtimer_cb (struct hrtimer *t)
{
	struct mydev *d = from_timer ( d, t, hrtimer );

	/* do minimal work, or schedule_work() */

	return HRTIMER_NORESTART;
}

/* init */
hrtimer_init ( &d->hrtimer, CLOCK_MONOTONIC, HRTIMER_MODE_REL );
d->hrtimer.function = my_hrtimer_cb;
hrtimer_start ( &d->hrtimer, ms_to_ktime ( 10 ), HRTIMER_MODE_REL );

/* teardown */
hrtimer_cancel ( &d->hrtimer );
```

- Return `HRTIMER_NORESTART` for a one-shot timer. To repeat, return `HRTIMER_RESTART` **and** re-arm the deadline with `hrtimer_forward_now(t, interval)`; returning `RESTART` without forwarding does not move the deadline.
- `HRTIMER_MODE_SOFT` moves the callback to softirq context. It is still atomic; it only relaxes the hardirq constraint.
- `hrtimer_cancel()` waits for a running callback (busy-waiting); do not call it from the callback itself.
- Since 6.13, `hrtimer_setup(&d->hrtimer, my_hrtimer_cb, CLOCK_MONOTONIC, HRTIMER_MODE_REL)` initializes the timer and its callback in one call; older code used `hrtimer_init()` plus a manual `.function =` assignment.
- Use hrtimers for sub-jiffy delays, timeouts, and precise periodic work. For coarse periodic work, a `timer_list` or delayed workqueue is simpler.

## 4. Workqueues: process context, may sleep

A workqueue runs a function in **process context** on a kernel worker thread. This is the standard way to move work out of an IRQ or timer callback:

```c
struct mydev {
	struct work_struct         work;
	struct delayed_work        dwork;
	/* ... device state, plus the timer fields from above ... */
};

static void my_work_fn (struct work_struct *work)
{
	struct mydev *d = container_of ( work, struct mydev, work );

	mutex_lock ( &d->lock );         /* legal: process context */
	/* ... */
	mutex_unlock ( &d->lock );
}

static void my_dwork_fn (struct work_struct *work)
{
	struct mydev *d = container_of ( work, struct mydev, dwork.work );

	/* delayed variant; same process context */
}

/* init */
INIT_WORK ( &d->work, my_work_fn );
schedule_work ( &d->work );          /* queue on the system workqueue */

/* delayed variant */
INIT_DELAYED_WORK ( &d->dwork, my_dwork_fn );
schedule_delayed_work ( &d->dwork, msecs_to_jiffies ( 100 ) );

/* teardown */
cancel_work_sync ( &d->work );
cancel_delayed_work_sync ( &d->dwork );
```

- `schedule_work()` uses the per-CPU `system_wq`; `queue_work(wq, work)` targets a queue you created.
- `schedule_work()` returns `false` if the work was already queued. A work item cannot be queued twice; design for coalescing or use a separate item.
- `cancel_work_sync()` and `cancel_delayed_work_sync()` wait for a running callback and may sleep. The non-`_sync` variants only dequeue and can race with a callback that has already started.
- `flush_work()` waits for completion without cancelling; calling it from the work item itself deadlocks.
- `alloc_workqueue("mymod", WQ_UNBOUND | WQ_MEM_RECLAIM, 0)` creates a private queue. `WQ_MEM_RECLAIM` is required if the work can be queued from the memory-reclaim path; `WQ_UNBOUND` avoids pinning long-running work to one CPU. Destroy it with `destroy_workqueue()`.
- Workqueue callbacks may sleep, but they still block a worker: do not block forever, and do not assume ordering between items unless the queue is ordered.

## 5. Tasklets, softirqs and BH workqueues

A tasklet is a deferred function that runs in softirq context, serialized per tasklet:

```c
static void my_tasklet_fn (unsigned long data)
{
	/* atomic context: no sleeping */
}

static DECLARE_TASKLET ( my_tasklet, my_tasklet_fn, 0 );

tasklet_schedule ( &my_tasklet );
tasklet_kill ( &my_tasklet );
```

Tasklets are legacy. New code should use a workqueue when it can sleep, a threaded IRQ when the work belongs to a device interrupt, and a **BH workqueue** when it genuinely needs softirq-like serialized execution. Adding a new softirq (`open_softirq()`) is reserved for core subsystems.

## 6. Threaded interrupts

A threaded IRQ splits the handler in two: a tiny hardirq that acknowledges the device and a kernel thread that does the rest and may sleep.

```c
static irqreturn_t my_hardirq (int irq, void *dev_id)
{
	if ( !my_device_pending ( dev_id ) )
		return IRQ_NONE;

	return IRQ_WAKE_THREAD;
}

static irqreturn_t my_thread (int irq, void *dev_id)
{
	/* process context: may sleep, take mutexes, copy to userspace */
	return IRQ_HANDLED;
}

request_threaded_irq ( irq, my_hardirq, my_thread,
		       IRQF_ONESHOT, "mymod", dev );
```

`IRQF_ONESHOT` keeps the interrupt line masked until the thread finishes, which is what level-triggered devices usually need. `my_device_pending()` stands for the device's interrupt-status check — return `IRQ_NONE` when the interrupt was not yours. For managed devices, `devm_request_threaded_irq()` ties the handler to the device lifetime.

## 7. Choosing the mechanism

|Need|Use|Context|
|---|---|---|
|coarse one-shot or periodic timer|`timer_list`|softirq|
|precise/short deadline|hrtimer|hardirq (or softirq with `HRTIMER_MODE_SOFT`)|
|work that may sleep|workqueue|process|
|periodic work that may sleep|delayed workqueue|process|
|serialized softirq-like work|tasklet / BH workqueue|softirq|
|device interrupt with slow handling|threaded IRQ|hardirq + kthread|
|long-lived periodic loop|kthread|process|

A timer or hardirq callback should do the minimum and defer the rest. "Minimum" means acknowledging the hardware, capturing a timestamp, and calling `schedule_work()` — not parsing, allocating, or locking a mutex.

## 8. Pitfalls

- **Calling `del_timer_sync()` from the timer callback** — it waits for the callback to finish, which is itself. Deadlock.
- **Freeing the containing struct while a timer is pending** — `del_timer_sync()` first, or `timer_shutdown_sync()` if the callback can re-arm.
- **Sleeping in a timer or hrtimer callback** — both are atomic contexts; `mutex_lock`, `msleep`, and `GFP_KERNEL` allocations are illegal.
- **Returning `HRTIMER_RESTART` without `hrtimer_forward_now()`** — the deadline does not move; the timer fires immediately again.
- **Re-`INIT_WORK()` on a queued work item** — it corrupts the queue's list. Initialize once, before the first queue.
- **`cancel_work_sync()` in atomic context** — it sleeps while waiting for the callback.
- **`flush_work()` from the work item itself** — self-deadlock.
- **Assuming `schedule_work()` always queues** — it returns `false` when the item is already pending; handle that.
- **Passing milliseconds to `schedule_delayed_work()`** — the delay is in jiffies. Use `msecs_to_jiffies()`.
- **Comparing jiffies directly** — wrap breaks `<`/`>`; use `time_after()`.
- **`tasklet_kill()` from atomic context** — it may sleep; call it from process context.
- **Forgetting `destroy_workqueue()`** — the queue and its workers leak, and the module cannot unload cleanly.

## Related

- [[kernel_modules]] — module lifecycle and kernel threads
- [[kernel_synchronization]] — locking from timer and work contexts
- [[interrupts]] — threaded IRQ handlers and deferred work
- [[processes_scheduling]] — the kernel threads that run workqueue/IRQ threads
- [[kernel_ring_buffers]] — SPSC queues between IRQ and workqueue
- [[tty_subsystem]] — RX flip buffers and threaded handling
- [[debugging_kernel]] — tracing timer and workqueue latency
