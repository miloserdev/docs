---
aliases:
- futex
- futex ABI
- FUTEX_WAIT
- robust futex
- PI futex
tags:
  - linux
  - kernel
  - futex
  - syscalls
  - abi
  - locking
  - cheatsheet
---

# Futex ABI: fast userspace locking and kernel wait queues

> A futex is a 32-bit word in shared memory: user code does the uncontended locking with atomics, and calls the futex syscall only to atomically check-and-sleep or to wake waiters

## 1. The contract in one page

```c
#include <linux/futex.h>
#include <sys/syscall.h>
#include <unistd.h>

long syscall(SYS_futex, uint32_t *uaddr, int op, uint32_t val,
             const struct timespec *timeout,
             uint32_t *uaddr2, uint32_t val3);
```

- The futex word is **32 bits on every architecture**, including 64-bit, and must be **4-byte aligned**.
- There is no futex object initialization, destruction or file descriptor: the kernel creates internal state only while a task is actually blocked on a word.
- For processes to share a futex, the word must live in shared memory (`mmap(MAP_SHARED)`, `shmat`, etc.); threads within one process already share their address space.
- The kernel is not told about lock state during uncontended operations. User space performs atomic loads/CAS/store on the word; the kernel participates only when blocking/waking.
- `FUTEX_WAIT` is an atomic **compare-and-block**: it checks that `*uaddr == val`, and only then queues the task. If the value changed, it returns `EAGAIN` immediately.
- The `FUTEX_PRIVATE_FLAG` (or the `*_PRIVATE` constants) tells the kernel the futex is used only within one process, allowing cheaper hashing/lookup. Shared futexes in shared memory must **not** use the private flag.

Because futex is a raw Linux syscall (no glibc wrapper), portable programs should use `pthread_mutex_*`, `pthread_cond_*`, C11 atomics or another library. Direct futex code is for runtime/language libraries, Wine-like compatibility layers and kernel-ABI work.

## 2. Operations and flags

The `op` argument is a command number OR-ed with option bits. Constants from `/usr/include/linux/futex.h`:

| Op | Value | Purpose |
|---|---:|---|
| `FUTEX_WAIT` | 0 | Wait while `*uaddr == val`; relative timeout |
| `FUTEX_WAKE` | 1 | Wake up to `val` waiters |
| `FUTEX_FD` | 2 | Obsolete; do not use in new code |
| `FUTEX_REQUEUE` | 3 | Move waiters from `uaddr` to `uaddr2` |
| `FUTEX_CMP_REQUEUE` | 4 | Requeue conditionally after comparing `*uaddr` |
| `FUTEX_WAKE_OP` | 5 | Atomically modify a second word and wake conditionally |
| `FUTEX_LOCK_PI` | 6 | Acquire a priority-inheritance futex |
| `FUTEX_UNLOCK_PI` | 7 | Release a priority-inheritance futex |
| `FUTEX_TRYLOCK_PI` | 8 | Non-blocking PI acquire |
| `FUTEX_WAIT_BITSET` | 9 | Wait with a 32-bit waiter bitset; absolute timeout |
| `FUTEX_WAKE_BITSET` | 10 | Wake waiters matching a bitset |
| `FUTEX_WAIT_REQUEUE_PI` | 11 | Wait on a normal futex and requeue to a PI futex |
| `FUTEX_CMP_REQUEUE_PI` | 12 | PI requeue pair for condvars |
| `FUTEX_LOCK_PI2` | 13 | PI lock with selectable realtime/monotonic clock |
| `futex_waitv(2)` | separate syscall | Wait on a vector of futexes (not an op in `futex(2)`) |

Option bits:

| Flag | Value | Meaning |
|---|---:|---|
| `FUTEX_PRIVATE_FLAG` | 128 | Process-private futex (no shared-memory lookup) |
| `FUTEX_CLOCK_REALTIME` | 256 | Measure timeout against `CLOCK_REALTIME` (otherwise `CLOCK_MONOTONIC`) |
| `FUTEX_ROBUST_UNLOCK` | 512 | Combine unlock + robust-list pending cleanup + wake (newer kernels) |
| `FUTEX_ROBUST_LIST32` | 1024 | Select 32-bit pointer layout for robust-list operations in compat mode |

`FUTEX_CLOCK_REALTIME` is accepted only with operations that support it: `FUTEX_WAIT_BITSET`, `FUTEX_WAIT_REQUEUE_PI`, `FUTEX_WAIT` (since Linux 4.5) and `FUTEX_LOCK_PI2` (since Linux 5.14).

Timeout forms:

- `FUTEX_WAIT` timeout is **relative**; `NULL` means wait indefinitely.
- `FUTEX_WAIT_BITSET` timeout is **absolute**; `NULL` means indefinite. `FUTEX_WAIT` with an absolute timeout is emulated by `FUTEX_WAIT_BITSET` with `val3 = FUTEX_BITSET_MATCH_ANY`.
- `ETIMEDOUT` reports expiry; `EINTR` reports a signal interruption.

## 3. The wait/wake protocol

```mermaid
sequenceDiagram
  participant W as waiter
  participant K as kernel futex hash
  participant S as waker
  S->>S: atomic store *uaddr = 1 (released)
  W->>W: atomic load sees 0, plans to sleep
  W->>K: FUTEX_WAIT(uaddr, 0)
  K->>K: atomically check *uaddr == 0 and enqueue W
  Note over K: if *uaddr != 0, return EAGAIN instead of sleeping
  S->>K: FUTEX_WAKE(uaddr, 1)
  K-->>W: wake, FUTEX_WAIT returns 0
  W->>W: re-check *uaddr and continue
```

Key rules:

- **Recheck the state in a loop.** `FUTEX_WAIT` returning `0` does not prove that your condition is true; another wait/wake pair on the same memory can wake you spuriously. Re-read the futex word (or the lock state) and wait again if needed.
- **Handle `EAGAIN` as normal.** It means the value changed between your check and the syscall; re-evaluate.
- **Wake after publishing the new state.** With C11 atomics, store the state with release semantics and make the wait check acquire; `FUTEX_WAKE` returns the number of waiters woken (usually 1 for a mutex, `INT_MAX` to wake all).
- **Never use `FUTEX_PRIVATE` on a mapping shared between processes**, and never omit it for a pure thread lock if you want the private fast path.

A minimal verified wait/wake example (compiled on the authoring host with `cc -O2 -Wall -Wextra -pthread`):

```c
#define _GNU_SOURCE
#include <errno.h>
#include <linux/futex.h>
#include <pthread.h>
#include <stdatomic.h>
#include <stdint.h>
#include <stdio.h>
#include <sys/syscall.h>
#include <unistd.h>

static _Atomic uint32_t word = 0;

static long futex_wait_wake(uint32_t *uaddr, int op, uint32_t val)
{
	return syscall(SYS_futex, uaddr, op, val, NULL, NULL, 0);
}

static void *waiter(void *arg)
{
	(void)arg;
	while (atomic_load(&word) == 0) {
		if (futex_wait_wake((uint32_t *)&word, FUTEX_WAIT_PRIVATE, 0) == -1 &&
		    errno != EAGAIN)
			perror("futex wait");
	}
	printf("waiter saw %u\n", atomic_load(&word));
	return NULL;
}

int main(void)
{
	pthread_t t;
	pthread_create(&t, NULL, waiter, NULL);
	usleep(100000);
	atomic_store(&word, 1);
	futex_wait_wake((uint32_t *)&word, FUTEX_WAKE_PRIVATE, 1);
	pthread_join(t, NULL);
	return 0;
}
```

The loop structure is the important part: the waiter checks the condition before waiting and checks it again after every return; the waker updates the word before issuing `FUTEX_WAKE`.

## 4. Requeue, bitsets, WAKE_OP and futex_waitv

- **`FUTEX_REQUEUE`**: `val` is the number of waiters to wake on `uaddr`; the `timeout` argument is reinterpreted as an `unsigned long` giving the number of waiters to move to `uaddr2` without waking. Useful for condition variables and mutex handoff.
- **`FUTEX_CMP_REQUEUE`**: same as `FUTEX_REQUEUE`, but only if `*uaddr == val3`; the comparison prevents a lost-wakeup race when the state changed before the requeue.
- **`FUTEX_WAKE_OP`**: atomically performs an operation on a second futex word (`SET`, `ADD`, `OR`, `ANDN`, `XOR`, optional shift) and wakes waiters based on a comparison result. Encoding macros (`FUTEX_OP`, `FUTEX_OP_CMP_*`) are in `<linux/futex.h>`.
- **`FUTEX_WAIT_BITSET` / `FUTEX_WAKE_BITSET`**: each waiter has a non-zero 32-bit wait mask (`val3`); wakers pass a mask and wake waiters whose masks AND non-zero. `FUTEX_BITSET_MATCH_ANY` (`0xffffffff`) means "any waker". Useful for multiple condition kinds on one futex word; can be slower than separate futexes because the kernel scans all waiters.
- **`futex_waitv(2)`**: waits for a `FUTEX_WAKE` on any of up to `FUTEX_WAITV_MAX` (128) futexes in a vector. Each `struct futex_waitv` has `u64 val, u64 uaddr, u32 flags, u32 __reserved`; `flags` must select exactly one size flag (`FUTEX2_SIZE_U32` is supported; other sizes are defined but currently `EINVAL`) and may include `FUTEX2_PRIVATE` / `FUTEX2_NUMA`. Returns the index of a woken waiter; timeout is a deadline against `CLOCK_MONOTONIC` or `CLOCK_REALTIME`.

These operations power pthread mutexes and condition variables; application code should normally let libc choose the exact futex op sequence.

## 5. Priority-inheritance futexes

PI futexes solve priority inversion by giving the futex word a strict policy:

| Word value | State |
|---|---|
| `0` | Unlocked |
| `TID` | Owned by the thread with that TID |
| `TID \| FUTEX_WAITERS` | Owned and contended (`FUTEX_WAITERS = 0x80000000`) |
| `TID \| FUTEX_OWNER_DIED` | Previous owner died (`FUTEX_OWNER_DIED = 0x40000000`) |

`FUTEX_TID_MASK` is `0x3fffffff`. The kernel updates the word before returning from a PI operation so it cannot end in an invalid state.

PI operations:

- `FUTEX_LOCK_PI` / `FUTEX_TRYLOCK_PI` acquire; `FUTEX_UNLOCK_PI` releases only if the calling thread owns the futex (otherwise `EPERM`);
- `FUTEX_LOCK_PI2` (Linux 5.14+) selects the timeout clock with `FUTEX_CLOCK_REALTIME`;
- `FUTEX_WAIT_REQUEUE_PI` pairs with `FUTEX_CMP_REQUEUE_PI`: wait on a normal futex, then requeue to a distinct PI futex; the number of waiters to wake must be 1, otherwise `EINVAL`;
- if the owner dies, the kernel cleans up the associated RT-mutex, transfers ownership to the next waiter and sets `FUTEX_OWNER_DIED`; userspace must detect the bit and clean stale state.

PI futexes are intended for specific IPC/RT-mutex users (for example PI-aware pthread condition variables), not as a general replacement for every futex.

## 6. Robust futexes: cleanup on thread exit

A normal futex lock owned by a thread that dies stays locked forever unless user code handles it. Robust futexes let the kernel walk a per-thread list of held locks on thread exit and mark/wake them.

```c
/* from /usr/include/linux/futex.h - part of the syscall ABI */
struct robust_list {
	struct robust_list *next;
};

struct robust_list_head {
	struct robust_list list;                 /* head; points to itself if empty */
	long futex_offset;                       /* offset from list entry to lock word */
	struct robust_list *list_op_pending;     /* lock entry in flight during add/remove */
};
```

Each thread that uses robust futexes registers its own head once:

```c
syscall(SYS_set_robust_list, &head, sizeof(head));
syscall(SYS_get_robust_list, pid, &head_ptr, &len_ptr);
```

When a task exits, the kernel:

- walks the robust list from `head` and also considers `list_op_pending`;
- for each 32-bit lock word whose lower 30 bits equal the exiting thread's TID:
  - if `FUTEX_WAITERS` (bit 31) is set, attempts a futex wake on that word;
  - atomically sets `FUTEX_OWNER_DIED` (bit 30);
- stops silently on invalid user addresses or a list that is too long (to guard against circular lists).

Insertion/removal protocol (user space must follow it so exit in the middle of an update is still safe):

- **Insert:** set `list_op_pending` to the lock entry; acquire the lock; link the entry with the thread TID in the low 30 bits; clear `list_op_pending`.
- **Remove:** set `list_op_pending` to the entry; unlink it; release the lock; clear `list_op_pending`.

Robust release is racy when done purely in userspace: unlocking and clearing `list_op_pending` are separate operations, and a task exiting in between can leave the kernel following a stale `list_op_pending` pointer (a use-after-free if the object was unmapped). Recent kernels address this with kernel participation:

- `FUTEX_ROBUST_UNLOCK` combined with `FUTEX_WAKE`, `FUTEX_WAKE_BITSET` or `FUTEX_UNLOCK_PI` releases the lock, clears `list_op_pending` and wakes waiters atomically;
- for the uncontended path, the vDSO provides `__vdso_futex_robust_listXX_try_unlock()` (XX is 32 or 64 for pointer width); if it fails because there are waiters, call `futex()` with `FUTEX_ROBUST_UNLOCK`.

Older code and kernels may not have these extensions; use the glibc/POSIX robust-mutex implementation where possible rather than hand-rolling the list protocol.

## 7. Compatibility and error behavior

- Futex words are always 32-bit; robust-list pointers and `futex_offset` are pointer-sized. A 64-bit kernel running a 32-bit process can maintain both a 32-bit and a 64-bit robust list per task; the compat ABI uses 32-bit words and the `FUTEX_ROBUST_LIST32` flag.
- `EAGAIN` (or `EWOULDBLOCK`) from a wait is a normal value-mismatch result, not a bug.
- `EFAULT` means the futex word or timeout is not accessible; `EACCES` means no read access; `EINVAL` covers misalignment or bad arguments; `ENOSYS` covers unsupported operations/flags.
- `FUTEX_WAKE` returns the number of woken waiters; zero is a valid result.
- `FUTEX_WAIT` returning 0 may be a wake caused by unrelated code reusing the same memory as a futex; always re-check the condition.
- `FUTEX_LOCK_PI`/`FUTEX_UNLOCK_PI` enforce ownership policy; calling unlock on a futex not owned by the caller gives `EPERM`; a `FUTEX_WAKE` on a word with PI waiters can report `EINVAL` due to state inconsistency.

## 8. Pitfalls

- **Not re-checking in a loop:** treating a wake-up as proof of the condition causes lost-wakeup and spurious-wakeup bugs.
- **Wrong private/shared choice:** `FUTEX_PRIVATE` on memory shared across processes (or vice versa) breaks address-based keying; use the same flags in every participant.
- **Assuming futex initialization:** there is no kernel futex object to initialize/destroy; the 32-bit word and user-space protocol are the whole state when uncontended.
- **Misaligned futex word or wrong size:** futexes are 4-byte aligned 32-bit words on all architectures; a 64-bit futex word is not the classic ABI.
- **Forgetting memory ordering:** user-space state transitions must use appropriate atomic release/acquire semantics around the futex word and other shared data.
- **Wrong timeout clock/format:** `FUTEX_WAIT` takes a relative timeout; `FUTEX_WAIT_BITSET` takes an absolute one; `FUTEX_CLOCK_REALTIME` is only valid with supported operations.
- **PI word policy mismatch:** the futex word must follow the 0/TID/`FUTEX_WAITERS`/`FUTEX_OWNER_DIED` convention; mixing it with normal futex protocols corrupts ownership.
- **Robust-list race:** removing a robust lock purely in userspace is racy on thread death; use libc or the kernel/vDSO robust unlock mechanism and follow the `list_op_pending` protocol exactly.
- **Assuming a wake wakes a specific waiter:** `FUTEX_WAKE` wakes up to `val` waiters without a priority/order guarantee; `val = INT_MAX` wakes all.
- **Using `FUTEX_FD`:** it is obsolete; new code must use the futex syscall operations directly.
- **Calling racy futex code from normal applications:** prefer pthread/C11 primitives; raw futex ABI is for runtimes and low-level compatibility layers.

## Sources

- `futex(2)` — Linux man-pages 6.20: <https://man7.org/linux/man-pages/man2/futex.2.html>
- `FUTEX_WAIT(2const)`, `FUTEX_WAKE(2const)`, `FUTEX_WAIT_BITSET(2const)` — Linux man-pages 6.20: <https://man7.org/linux/man-pages/man2/FUTEX_WAIT.2const.html>, <https://man7.org/linux/man-pages/man2/FUTEX_WAKE.2const.html>, <https://man7.org/linux/man-pages/man2/FUTEX_WAIT_BITSET.2const.html>
- `futex_waitv(2)` — Linux man-pages: <https://man7.org/linux/man-pages/man2/futex_waitv.2.html>
- Linux kernel documentation, *The robust futex ABI*: <https://docs.kernel.org/locking/robust-futex-ABI.html>
- Kernel references listed by `futex(2)`: `Documentation/locking/pi-futex.rst`, `Documentation/locking/futex-requeue-pi.rst`, `Documentation/locking/rt-mutex.rst`.
- Local verification: `/usr/include/linux/futex.h` constants/structs; a compiled FUTEX_WAIT_PRIVATE/FUTEX_WAKE_PRIVATE pthread demo; headers and docs fetched on 2026-12-22.

## Related

- [[kernel_synchronization]] — kernel-side spinlocks, mutexes, RT-mutexes and lock ordering
- [[processes_scheduling]] — priority inheritance, RT scheduling and sleeping/waking tasks
- [[processes_signals]] — signal interruption (`EINTR`), thread exit and robust cleanup timing
- [[abi]] — syscall calling convention, raw `syscall()` and errno conventions
- [[uapi]] — futex header and userspace ABI evolution rules
- [[syscalls]] — syscall entry/exit and compat handling
- [[vdso]] — `__vdso_futex_robust_listXX_try_unlock()` fast path
- [[kernel_timers]] — timeout expiry and high-resolution timers behind futex waits
