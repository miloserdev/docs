---
aliases:
- io_uring
- io_uring ABI
- io_uring_setup
- io_uring_enter
- io_uring_register
- liburing
tags:
  - linux
  - kernel
  - io_uring
  - async
  - syscalls
  - abi
  - cheatsheet
---

# io_uring: shared rings for asynchronous system calls

> io_uring puts submission and completion queues in shared memory mapped from a ring file descriptor: userspace fills SQEs, the kernel executes operations asynchronously and posts CQEs, with syscalls needed mainly to submit, wait or register resources

## 1. The model

An io_uring instance is a kernel context represented by a file descriptor, with two lockless ring buffers shared between userspace and kernel:

- **Submission Queue (SQ)** — userspace writes fixed-size **SQEs** (`struct io_uring_sqe`) describing operations (`IORING_OP_*`), publishes the SQ tail;
- **Completion Queue (CQ)** — kernel posts fixed-size **CQEs** (`struct io_uring_cqe`) with the original `user_data`, result code and flags, publishes the CQ tail;
- userspace advances the CQ head after consuming completions; the kernel advances the SQ head after consuming submissions.

Because the rings are in memory shared with the kernel, submitting a batch costs one `io_uring_enter()` call (or none with `IORING_SETUP_SQPOLL`), rather than one syscall per operation. Registered files and buffers (`io_uring_register`) avoid repeated file lookup and page pinning costs.

```mermaid
flowchart TD
  setup["io_uring_setup(entries, params)"] --> fd["ring fd and returned offsets/features"]
  fd --> mmap["mmap SQ ring, CQ ring and SQE array"]
  mmap --> fill["fill SQEs, set user_data, publish SQ tail"]
  fill --> enter["io_uring_enter(fd, to_submit, min_complete, GETEVENTS)"]
  enter --> execute["kernel consumes SQEs and executes operations"]
  execute --> cqe["kernel posts CQEs and advances CQ tail"]
  cqe --> reap["userspace reads CQEs and advances CQ head"]
  reap -->|more work| fill
  reap -->|done| close["close ring fd, resources freed asynchronously"]
```

## 2. `io_uring_setup()` and ring mapping

```c
#include <linux/io_uring.h>
int io_uring_setup(unsigned int entries, struct io_uring_params *params);
```

`entries` is a hint for the queue size; the kernel fills the actual `params->sq_entries` and `params->cq_entries` (they can be rounded up and need not be equal). `params` is both input and output:

```c
struct io_uring_params {
    __u32 sq_entries;
    __u32 cq_entries;
    __u32 flags;          /* IORING_SETUP_* input */
    __u32 sq_thread_cpu;  /* for SQPOLL + SQ_AFF */
    __u32 sq_thread_idle; /* SQPOLL idle wakeup threshold, ms */
    __u32 features;       /* IORING_FEAT_* output */
    __u32 wq_fd;
    __u32 resv[3];        /* must be zero */
    struct io_sqring_offsets sq_off;
    struct io_cqring_offsets cq_off;
};
```

`sq_off` and `cq_off` give byte offsets of fields inside the mapped ring regions:

| Structure | Offsets |
|---|---|
| `io_sqring_offsets` | `head`, `tail`, `ring_mask`, `ring_entries`, `flags`, `dropped`, `array`, `user_addr` |
| `io_cqring_offsets` | `head`, `tail`, `ring_mask`, `ring_entries`, `overflow`, `cqes`, `flags`, `user_addr` |

Always compute ring addresses as `mapped_base + offset`, not by casting the mapped page to a fixed struct. The SQ ring mapping size is `sq_off.array + sq_entries * sizeof(__u32)`; the CQ ring mapping size is `cq_off.cqes + cq_entries * sizeof(struct io_uring_cqe)`; the SQE array is `sq_entries * sizeof(struct io_uring_sqe)`. The magic mmap offsets (from `<linux/io_uring.h>`) are:

| Offset | Region |
|---|---|
| `IORING_OFF_SQ_RING` (`0`) | SQ ring fields + index array |
| `IORING_OFF_CQ_RING` (`0x08000000`) | CQ ring fields + CQE array |
| `IORING_OFF_SQES` (`0x10000000`) | SQE array |

If `params.features` has `IORING_FEAT_SINGLE_MMAP`, SQ and CQ rings can be mapped with one `mmap` (at `IORING_OFF_SQ_RING`), reducing three mappings to two; the SQE array still needs its own mapping. `IORING_OFF_PBUF_RING` is used for provided-buffer rings.

The index into a ring is `index = tail & *ring_mask`; `*ring_entries` is the ring size. `sq_off.array` maps an SQ ring slot to an SQE array index (indirection), unless the ring was created with `IORING_SETUP_NO_SQARRAY`, in which case SQEs are addressed directly in order.

A verified local setup call (only setup and close) on Linux 7.2.9:

```text
fd=3 sq=8 cq=16 feat=0x3ffff off_sq=0 off_cq=0x8000000 off_sqes=0x10000000
```

This confirms the returned ring descriptor, rounded entries, feature bitmask and mmap offsets. Closing the ring fd releases the context, possibly asynchronously in the kernel.

### Setup flags

`params.flags` selects ring behavior. Common flags:

| Flag | Meaning |
|---|---|
| `IORING_SETUP_IOPOLL` | Busy-poll completions instead of IRQ; requires polled filesystems/devices (often `O_DIRECT`); many non-polled ops forbidden |
| `IORING_SETUP_SQPOLL` | Kernel thread polls the SQ; userspace can submit without entering the kernel |
| `IORING_SETUP_SQ_AFF` | Bind SQPOLL thread to `sq_thread_cpu` |
| `IORING_SETUP_CQSIZE` | Use explicit `params.cq_entries` |
| `IORING_SETUP_CLAMP` | Clamp oversized entries to kernel limits |
| `IORING_SETUP_ATTACH_WQ` | Share worker/SQPOLL thread pool with an existing ring (`wq_fd`) |
| `IORING_SETUP_R_DISABLED` | Start disabled; register restrictions then enable with `IORING_REGISTER_ENABLE_RINGS` |
| `IORING_SETUP_SUBMIT_ALL` | Continue submitting after a submission error (5.18+) |
| `IORING_SETUP_COOP_TASKRUN` | Avoid forceful task interrupts for completions; process at kernel/user transitions (5.19+) |
| `IORING_SETUP_TASKRUN_FLAG` | Advertise `IORING_SQ_TASKRUN` in SQ flags |
| `IORING_SETUP_SQE128` / `IORING_SETUP_CQE32` | Use 128-byte SQEs / 32-byte CQEs for ops such as `IORING_OP_URING_CMD` |
| `IORING_SETUP_SINGLE_ISSUER` | Hint that one task submits; enforced |
| `IORING_SETUP_DEFER_TASKRUN` | Defer task work until `IORING_ENTER_GETEVENTS` (requires single issuer) |
| `IORING_SETUP_NO_MMAP` | Caller supplies ring/SQE memory via `sq_off.user_addr`/`cq_off.user_addr` (6.5+) |
| `IORING_SETUP_REGISTERED_FD_ONLY` | Return only a registered ring index (with NO_MMAP) |
| `IORING_SETUP_NO_SQARRAY` | Direct SQE indexing, no SQ array (6.6+) |
| `IORING_SETUP_HYBRID_IOPOLL`, `CQE_MIXED`, `SQE_MIXED`, `SQ_REWIND` | Newer/high-performance modes in current headers; probe by kernel support |

`params.features` reports kernel capabilities (`IORING_FEAT_SINGLE_MMAP`, `NODROP`, `SUBMIT_STABLE`, `RW_CUR_POS`, `CUR_PERSONALITY`, `FAST_POLL`, `POLL_32BITS`, `SQPOLL_NONFIXED`, `EXT_ARG`, `NATIVE_WORKERS`, `RSRC_TAGS`, `CQE_SKIP`, `LINKED_FILE`, `REG_REG_RING`, `MIN_TIMEOUT`, `NO_IOWAIT`, ...). Features are asynchronous with kernel versions; check the bits you rely on instead of assuming.

For SQPOLL, the kernel thread sets `IORING_SQ_NEED_WAKEUP` in the SQ flags if it goes idle past `sq_thread_idle`; userspace must check with acquire semantics and call `io_uring_enter(fd, 0, 0, IORING_ENTER_SQ_WAKEUP)` if needed. Since SQPOLL uses a kernel thread, older kernels required fixed files or privileges; modern kernels allow unprivileged use but a seccomp filter or `io_uring_disabled` sysctl may still block it.

## 3. SQE and CQE layout

`struct io_uring_sqe` is 64 bytes normally (128 with `IORING_SETUP_SQE128`). Key fields:

| Field | Meaning |
|---|---|
| `opcode` | `IORING_OP_*` operation |
| `flags` | `IOSQE_*` per-request flags |
| `ioprio` | I/O priority, or operation-specific modifier bits |
| `fd` | File descriptor / operation-specific handle |
| `off` / `addr2` | File offset or second address/argument |
| `addr` | Buffer/iovec pointer or operation-specific address |
| `len` | Buffer length or operation-specific length |
| union (`rw_flags`, `open_flags`, `msg_flags`, ...) | Operation-specific flags |
| `user_data` | Opaque 64-bit value returned unchanged in the CQE |
| `buf_index` / `buf_group` | Fixed buffer index or provided-buffer group |
| `personality` | Registered credential personality |
| `file_index` / `splice_fd_in` | Direct descriptor index or second fd |
| tail unions (`addr3`, `optval`, `cmd[]`) | Extra arguments / 80-byte SQE128 command area |

Common `IOSQE_*` flags:

| Flag | Meaning |
|---|---|
| `IOSQE_FIXED_FILE` | `fd` is an index in the registered file table |
| `IOSQE_IO_DRAIN` | Issue after all previous requests complete |
| `IOSQE_IO_LINK` | Link to next SQE; stop chain on failure |
| `IOSQE_IO_HARDLINK` | Link to next SQE regardless of failure |
| `IOSQE_ASYNC` | Force async worker execution |
| `IOSQE_BUFFER_SELECT` | Select buffer from provided buffer group |
| `IOSQE_CQE_SKIP_SUCCESS` | Suppress CQE on success (error still posts CQE) |

```c
struct io_uring_cqe {
    __u64 user_data;  /* copied from SQE */
    __s32 res;        /* bytes/result or negative errno */
    __u32 flags;      /* IORING_CQE_F_* */
};
```

`res` carries the operation result or a **negative errno** (for example `-EIO`, `-EAGAIN`, `-ECANCELED`); it is not a user-space `-1`/`errno` pair. CQE flags include `IORING_CQE_F_BUFFER` (upper 16 bits carry buffer ID), `IORING_CQE_F_MORE` (multishot request will post more completions), `IORING_CQE_F_SOCK_NONEMPTY`, `IORING_CQE_F_NOTIF` (zerocopy notification), `IORING_CQE_F_BUF_MORE`, `IORING_CQE_F_SKIP` and `IORING_CQE_F_32` (mixed-size rings).

`IORING_OP_*` is a growing enum in UAPI: NOP, READ/WRITE/READV/WRITEV, READ_FIXED/WRITE_FIXED, FSYNC, POLL_ADD/REMOVE, TIMEOUT/TIMEOUT_REMOVE/LINK_TIMEOUT, ACCEPT, CONNECT, OPENAT/OPENAT2, CLOSE, STATX, FALLOCATE/FADVISE/MADVISE, SEND/RECV/SENDMSG/RECVMSG, SPLICE/TEE, FILES_UPDATE, PROVIDE_BUFFERS/REMOVE_BUFFERS, RENAMEAT/UNLINKAT/MKDIRAT/SYMLINKAT/LINKAT, MSG_RING, SOCKET, URING_CMD, SEND_ZC/SENDMSG_ZC, READ_MULTISHOT, WAITID, FUTEX_WAIT/WAKE/WAITV, and others. The enum values and struct layouts are fixed UAPI; new values are appended, so use the installed header/liburing and check `IORING_FEAT_*` for behavior changes.

## 4. `io_uring_enter()` and memory ordering

```c
int io_uring_enter(unsigned int fd, unsigned int to_submit,
                   unsigned int min_complete, unsigned int flags, sigset_t *sig);
int io_uring_enter2(unsigned int fd, unsigned int to_submit,
                    unsigned int min_complete, unsigned int flags,
                    void *arg, size_t argsz);
```

- `to_submit` is the number of SQEs in the submission queue to consume;
- `min_complete` with `IORING_ENTER_GETEVENTS` waits until at least that many completions are available;
- `flags`:
  - `IORING_ENTER_GETEVENTS` — wait for completions;
  - `IORING_ENTER_SQ_WAKEUP` — wake an idle SQPOLL thread;
  - `IORING_ENTER_SQ_WAIT` — wait for at least one free SQ entry (SQPOLL);
  - `IORING_ENTER_EXT_ARG` — `arg` points to `struct io_uring_getevents_arg` with `sigmask`, `sigmask_sz`, `ts` (timeout) (5.11+);
  - `IORING_ENTER_REGISTERED_RING` — `fd` is a registered ring index;
  - `IORING_ENTER_ABS_TIMER` — timeout is absolute for registered clock (6.12+);
  - `IORING_ENTER_NO_IOWAIT` — do not account waiting as iowait.
- `sig` (or `sigmask` in ext arg) temporarily replaces the signal mask while waiting, like `pselect`.

The return value is the number of submitted SQEs on success (or `-1` with `errno` for the raw syscall; liburing wrappers return negative errno). A return smaller than `to_submit` means only part of the batch was submitted; check the remaining ring state/errors. Once `io_uring_enter` reports SQEs consumed, the kernel has copied or taken ownership of the relevant SQE data and the ring slots can be reused.

**Memory ordering is the caller's responsibility.** A typical submission sequence is:

1. write the SQE fields (including `user_data`);
2. store the new SQ tail with **release** semantics;
3. call `io_uring_enter` (or let SQPOLL see the tail);
4. for completions, load the CQ tail/head with **acquire** semantics, read CQEs up to CQ tail, then store the new CQ head with release semantics.

Do not rely on plain compiler writes or assume the kernel sees the tail before the SQE fields. Libraries such as liburing provide these barriers and ring helpers (`io_uring_submit()`, `io_uring_wait_cqe()`, `io_uring_cqe_seen()`).

If `IORING_SETUP_IOPOLL` is used, `min_complete == 0` means "return completed events without blocking"; a non-zero value polls for completions (or until the scheduler timeslice expires) because completions are not interrupt-driven. With normal interrupt-driven rings, CQEs can be checked without entering the kernel at all.

## 5. `io_uring_register()` and resource ABI

```c
int io_uring_register(unsigned int fd, unsigned int opcode,
                      const void *arg, unsigned int nr_args);
```

Registration attaches long-lived resources or policy to the ring:

| Opcode | Purpose |
|---|---|
| `IORING_REGISTER_BUFFERS` / `UNREGISTER_BUFFERS` | Register fixed buffers for `READ_FIXED`/`WRITE_FIXED` and zero-copy I/O |
| `IORING_REGISTER_FILES` / `FILES_UPDATE` / `UNREGISTER_FILES` | Register fixed file descriptors; `IOSQE_FIXED_FILE` uses indexes |
| `IORING_REGISTER_EVENTFD` / `EVENTFD_ASYNC` | Deliver completion eventfd notifications |
| `IORING_REGISTER_PERSONALITY` | Capture credentials for SQE `personality` |
| `IORING_REGISTER_RESTRICTIONS` | Restrict allowed opcodes, flags and file types (security sandbox) |
| `IORING_REGISTER_ENABLE_RINGS` | Enable a ring created with `IORING_SETUP_R_DISABLED` |
| `IORING_REGISTER_FILES2` / `BUFFERS2` / `BUFFERS_UPDATE` | Extended registration with sparse/tagged entries |
| `IORING_REGISTER_IOWQ_AFF` / `IOWQ_MAX_WORKERS` | Async worker affinity and limits |
| `IORING_REGISTER_PBUF_RING` | Provided buffer ring |
| `IORING_REGISTER_RING_FDS` | Register the ring fd for `REGISTERED_RING` |
| `IORING_REGISTER_MEM_REGION`, `REGISTER_QUERY`, `REGISTER_BPF_FILTER` | Newer advanced features in current headers |

Fixed files/buffers reduce per-request overhead and enable direct descriptors (`file_index` in SQE/CQE, `IORING_FILE_INDEX_ALLOC` to let the kernel choose). Their lifetimes must outlive the requests using them; unregistering or closing an in-flight resource can fail or affect pending operations. `IORING_REGISTER_RESTRICTIONS` is a security feature: register allowed operations/flags before enabling a disabled ring to constrain what a sandboxed process can submit.

## 6. Compatibility, probing and security

- **Kernel version:** io_uring added many flags/opcodes over releases. Use `params.features`, `io_uring_register(..., IORING_REGISTER_PROBE, ...)`, or liburing's `io_uring_queue_init_params()` and opcode probes; do not hardcode ring layout or assume a new flag is accepted (`EINVAL` if unsupported).
- **`/proc/sys/kernel/io_uring_disabled`:** `0` = enabled; `1` = disabled except for processes with `CAP_SYS_ADMIN` or in `/proc/sys/kernel/io_uring_group`; `2` = disabled for everyone. Containers and hardened hosts often disable io_uring entirely.
- **Seccomp/container policy:** `io_uring_setup`, `io_uring_enter`, `io_uring_register` are syscalls and can be blocked or restricted; an application should support a fallback to synchronous I/O.
- **Additional attack surface:** io_uring's shared ring and broad operation set have been a source of kernel vulnerabilities; use `IORING_REGISTER_RESTRICTIONS`, keep the kernel updated, and prefer liburing's tested helpers.
- **SQPOLL privileges:** older kernels required privileges/fixed files for SQPOLL; newer kernels may allow unprivileged use, but policies and `CAP_SYS_NICE`/seccomp still affect it.
- **`R_DISABLED`:** a ring created disabled accepts registration/restrictions but not submissions until `IORING_REGISTER_ENABLE_RINGS`.
- **Memory:** with `NO_MMAP`, caller-provided ring/SQE memory must remain valid for the ring lifetime and be aligned/contiguous as required; with default setup, let the kernel allocate and map it.

## 7. Pitfalls

- **Missing release/acquire ordering:** writing SQEs then updating tail without release (or reading CQEs before seeing tail with acquire) causes missed or corrupted submissions/completions.
- **Assuming `sq_entries == cq_entries`:** the kernel may choose different sizes (CQ is often larger by default); always use `params` fields and the `ring_mask`/offsets.
- **Treating `res` as `-1`+errno:** `cqe->res` is a result or negative errno directly; `res == -EAGAIN` is different from syscall `-1` with `errno = EAGAIN`.
- **Reusing SQEs too early:** only reuse a slot after the kernel has consumed it (SQ head advanced / submission reported); with `SUBMIT_STABLE`, async offload data is consumed when the SQE is consumed, but normal requests may copy later.
- **Ignoring partial submission:** `io_uring_enter` may return fewer submitted SQEs than requested; retry or handle errors.
- **SQPOLL without wakeup handling:** ignoring `IORING_SQ_NEED_WAKEUP` leaves submissions stuck after an idle SQ thread sleeps.
- **CQ overflow:** on older kernels without `NODROP`, a full CQ can require reaping and retrying; check `overflow`/`IORING_SQ_CQ_OVERFLOW` and feature flags.
- **Lifetime of fixed buffers/files:** unregistering or freeing buffers while requests are in flight can corrupt data or fail operations.
- **Hardcoding operation support:** `IORING_OP_*` and flags are version-dependent; probe or use liburing, and handle `-EINVAL`/`-EOPNOTSUPP`.
- **Using io_uring where it is blocked:** containers/seccomp frequently deny io_uring; provide a synchronous fallback.
- **Ignoring `user_data` ownership:** it is opaque to the kernel; your completion handler must map it safely back to request state (including timeout/cancel paths).
- **Multishot/link semantics:** `IOSQE_IO_LINK` chains stop on errors unless `IOSQE_IO_HARDLINK`; `CQE_F_MORE` multishot requests keep posting completions until terminated/canceled.

## Sources

- `io_uring_setup(2)` — liburing man-pages: <https://man7.org/linux/man-pages/man2/io_uring_setup.2.html>
- `io_uring_enter(2)` / `io_uring_enter2(2)` — liburing man-pages: <https://man7.org/linux/man-pages/man2/io_uring_enter.2.html>
- `io_uring_register(2)` — liburing man-pages: <https://man7.org/linux/man-pages/man2/io_uring_register.2.html>
- Local UAPI header: `/usr/include/linux/io_uring.h` (`struct io_uring_params`, `io_uring_sqe`, `io_uring_cqe`, `IORING_OFF_*`, `IORING_SETUP_*`, `IORING_FEAT_*`, `IORING_ENTER_*`, `IORING_REGISTER_*`); verified `io_uring_setup` on Linux 7.2.9 returning `sq=8 cq=16 feat=0x3ffff`.
- `/proc/sys/kernel/io_uring_disabled` read on the authoring host; docs fetched 2026-12-22.

## Related

- [[uapi]] — append-only structs, flags/size probing and stable kernel interfaces
- [[syscalls]] — syscall entry, `io_uring_*` dispatch and error conventions
- [[fd_and_poll]] — fd tables, non-blocking event loops and `poll()` integration
- [[character_devices]] — ioctl/read/write interfaces that io_uring operations mirror
- [[block_io]] — block layer and asynchronous I/O underneath file operations
- [[seccomp_ptrace_abi]] — syscall filtering and tracing of io_uring entry points
- [[futex_abi]] — `IORING_OP_FUTEX_WAIT/WAKE/WAITV` and shared-memory synchronization
- [[memory_management]] — pinned buffers, pages and reclaim interactions
