---
aliases:
- RTOS IPC
- RTOS queue mailbox pipe
- embedded inter-task communication
tags:
  - os
  - rtos
  - ipc
  - queue
  - mailbox
  - cheatsheet
---

# RTOS inter-task communication: queues, mailboxes and pipes
> tasks exchange data through bounded buffers; the RTOS supplies the blocking and the semaphores that make the buffer safe

## 1. Why not shared variables

A shared global variable is not an IPC mechanism: the reader can see a half-updated value, the writer can overwrite unread data, and there is no way to wait for "new data" without busy polling. RTOS IPC adds:

- a **bounded buffer** with head/tail indices;
- **blocking** when the buffer is empty or full;
- **atomic** put/get operations safe against tasks and ISRs.

## 2. FIFO queue

A FIFO queue is a ring buffer of fixed-size items:

```c
/* RTOS-style sketch */
typedef struct {
	item buf[N];
	unsigned head, tail, count;
	sem empty;     /* free slots */
	sem full;      /* queued items */
	sem mutex;     /* protects head/tail */
} queue;
```

- `put(item)` → `wait(empty); wait(mutex); buf[tail] = item; tail = (tail+1)%N; count++; signal(mutex); signal(full);`
- `get(&item)` → `wait(full); wait(mutex); item = buf[head]; head = (head+1)%N; count--; signal(mutex); signal(empty);`

The queue is bounded: `empty` starts at N, `full` starts at 0. The semaphores make a producer block when the buffer is full and a consumer block when it is empty.

MTX and the RTOS books discuss one-, two- and three-semaphore implementations. One semaphore can carry the item count; two separate the "space available" and "item available" conditions; three add a mutex for the indices. The right choice depends on whether a single producer/consumer or multiple tasks share the queue.

```mermaid
flowchart LR
  prod["producer task/ISR"] -->|"put"| q["bounded FIFO"]
  q -->|"get"| cons["consumer task"]
  prod -->|"wait(empty)"| space["free-slot semaphore"]
  cons -->|"signal(empty)"| space
  cons -->|"wait(full)"| item["item semaphore"]
  prod -->|"signal(full)"| item
```

## 3. ISR-safe put

An ISR cannot block. The ISR variant of `put` must:

- check whether space is available;
- copy the item and update the indices under a short critical section;
- signal `full` without blocking;
- drop the item or set an overflow flag if the queue is full.

Many RTOS APIs provide `queue_send_from_isr` and `sem_signal_from_isr` for exactly this reason. Calling the task variant in an ISR can deadlock the system.

## 4. Mailbox

A mailbox is a queue of depth one (or a small fixed depth) optimized for passing a pointer or a 32-bit value. It is common for:

- an ISR passing a received byte or packet pointer to a task;
- one task handing a buffer to another;
- a "latest value" channel where old data may be overwritten.

A mailbox still needs a semaphore or a flag to tell the consumer that data is present; a bare shared variable has the same race as any other shared state.

## 5. Pipe and stream

A pipe is a byte stream rather than a message queue:

- the writer appends bytes; the reader consumes them in order;
- a read may return fewer bytes than requested;
- the reader blocks when empty, and sees EOF when all writers close;
- the buffer is bounded, so a writer blocks when it is full.

Pipes are useful for shell pipelines and character streams; queues are better when message boundaries matter.

## 6. Shared memory

Shared memory is the fastest IPC if both tasks can access the same region, but it provides no synchronization. The tasks must agree on a protocol:

- a lock or semaphore around the shared region;
- a sequence number or double buffer to avoid torn reads;
- cache maintenance on cores with non-coherent caches;
- memory barriers if the compiler/CPU can reorder.

On a Cortex-M without caches the ordering is simpler; on a multicore Cortex-A with caches, coherency and barriers become part of the protocol.

## 7. Choosing a mechanism

| Need | Mechanism |
|---|---|
| fixed-size messages, backpressure | FIFO queue |
| one latest value / pointer | mailbox |
| byte stream | pipe |
| large data, no copy | shared memory + semaphore |
| event without data | binary semaphore |

The queue is usually the default: it preserves messages, bounds memory and gives blocking semantics without busy waiting.

## 8. Pitfalls

- Using a queue with no bound; the producer eventually exhausts memory.
- Calling a blocking queue API from an ISR.
- Reversing the empty/mutex acquisition order; deadlock under pressure.
- Copying a pointer to a buffer whose lifetime ends before the consumer reads it.
- Forgetting to signal the opposite semaphore after put/get; a task sleeps forever.
- Assuming a pipe preserves message boundaries; it does not.
- Sharing memory without a lock or barrier; torn reads and reordering.
- Ignoring cache maintenance on a non-coherent multicore system.

## Sources

- Jonathan W. Valvano, *Embedded Systems: Real-Time Operating Systems for ARM Cortex-M Microcontrollers*, 4th ed. (2017): chapter 2.3 (FIFO queues), chapter 3.1.6 (producer/consumer mailbox), chapter 4.3 (FIFO implementations with one, two and three semaphores).
- K.C. Wang, *Embedded and Real-Time Operating Systems*, Springer 2017: chapter 5.13 (process communication: shared memory, pipes and message passing).
- The queue pseudocode is an original summary; it is not compiled here.

## Related

- [[rtos_synchronization]] — semaphores, critical sections and producer/consumer ordering
- [[rtos_tasks]] — the tasks that block on a queue
- [[rtos_scheduling]] — blocking and priority interactions
- [[mtx_synchronization]] — a desktop teaching kernel's process communication primitives
- [[kernel_synchronization]] — Linux futexes, wait queues and ring buffers
- [[freertos]] — queue ownership and the one-queue event-loop pattern
