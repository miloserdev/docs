---
aliases:
- file descriptors
- poll event loop
- fd multiplexing
tags:
  - posix
  - c
  - file-descriptors
  - poll
  - event-loop
  - cheatsheet
---

# File descriptors and poll(): one loop for every event source
> a descriptor is an index into a per-process table; poll() is how all of them take turns

## 1. Descriptor, open file description, descriptor flag

A file descriptor is a small integer indexing the **per-process descriptor table**. Each entry points to an **open file description**, which holds the file offset, the status flags and the file itself.

Three consequences follow:

- `dup()`, `dup2()` and `fork()` copy the table entry, not the description: parent, child and duplicates share one offset and one set of status flags.
- `FD_CLOEXEC` is a **descriptor flag** on the table entry. It is per-process and cleared by `dup2()`.
- `O_NONBLOCK` is a **status flag** on the description. Setting it through `fcntl(fd, F_SETFL, ...)` changes it for every duplicate and every forked process holding the same description.

That last point is the reason to set non-blocking mode at creation time (`pipe2(p, O_CLOEXEC | O_NONBLOCK)`) rather than later: a shared description cannot have mixed behaviour.

The fd number is recycled. The kernel hands out the lowest free number, so a closed descriptor can be reassigned by the next `open()`. A poll set that keeps a stale number silently watches an unrelated file.

## 2. Creating descriptors for an event loop

Most creation calls take close-on-exec and non-blocking flags in one atomic step:

| Call | Flags |
|---|---|
| `pipe2(p, O_CLOEXEC \| O_NONBLOCK)` | both ends CLOEXEC and non-blocking |
| `open(path, O_RDWR \| O_CLOEXEC \| O_NONBLOCK)` | file |
| `socket(domain, type \| SOCK_CLOEXEC \| SOCK_NONBLOCK, proto)` | sockets |
| `accept4(fd, ..., SOCK_CLOEXEC \| SOCK_NONBLOCK)` | accepted connection |
| `eventfd(n, EFD_CLOEXEC \| EFD_NONBLOCK)` | counter that becomes readable |
| `timerfd_create(CLOCK_MONOTONIC, TFD_CLOEXEC \| TFD_NONBLOCK)` | timer as an fd |
| `signalfd(-1, &mask, SFD_CLOEXEC \| SFD_NONBLOCK)` | signals as an fd |
| `inotify_init1(IN_CLOEXEC \| IN_NONBLOCK)` | filesystem events |

Not every device supports `O_NONBLOCK`; a DRM card, for example, is polled with `POLLIN` and drained with `drmHandleEvent()`. A descriptor inherited from a library or from stdio gets `fcntl(fd, F_SETFD, FD_CLOEXEC)` and, where legal, `F_SETFL` with `O_NONBLOCK`. Non-blocking is a status flag, not a guarantee: a device that does not implement it can still block the caller.

The DRM side of the loop below is checked against libdrm 2.4.134, where `DRM_EVENT_CONTEXT_VERSION` is 4.

## 3. poll() mechanics

```c
struct pollfd {
	int   fd;       /* negative: entry ignored */
	short events;   /* requested: POLLIN, POLLOUT */
	short revents;  /* returned: requested bits | POLLERR | POLLHUP | POLLNVAL */
};
```

`poll(fds, nfds, timeout)` returns the number of entries with a non-zero `revents`, 0 on timeout, -1 on error. The timeout is in milliseconds: `-1` waits forever, `0` only reports the current state.

Rules that matter:

- `POLLERR`, `POLLHUP` and `POLLNVAL` are reported even when not requested. `POLLHUP` means the peer closed; `POLLNVAL` means the number is not an open descriptor right now.
- `poll()` is **never restarted** after a signal, regardless of `SA_RESTART` (Linux `signal(7)`), so it returns `EINTR` and the loop must continue.
- Readiness is **level-triggered**: as long as data remains, the next `poll()` reports the fd again. Partial reads are therefore safe — nothing is lost — but a source that always has data can starve the others.
- `ppoll()` takes a `timespec` and an atomic signal mask; it is the correct primitive when signals must not be missed between installing a handler and blocking.

## 4. Draining without starving

Two failure modes pull in opposite directions:

- reading too little per wakeup adds latency and leaves data for the next iteration;
- draining without a bound lets one busy source (a pty producing command output, a flood of input events) consume the loop while the rest wait.

The practical rule is a **bounded drain per source per iteration**: read until `EAGAIN`, end-of-file, or a cap (for example 64 KiB per pty, a few dozen input events), then move on. Remaining data is picked up on the next pass because poll is level-triggered. End-of-file is a `read()` returning 0, not a `POLLIN` state: close the descriptor and remove it from the set.

## 5. One loop, every source

A backend that owns a display, input devices and terminal panes typically has four to six descriptors. Each has one owner and one handler:

| Source | Descriptor | On readiness |
|---|---|---|
| signals | self-pipe or `signalfd` | set a shutdown/reload flag |
| input library | `libinput_get_fd()` | `libinput_dispatch()`, drain events |
| KMS output | `/dev/dri/cardN` | `drmHandleEvent()` for page-flip completion |
| terminal panes | pty master per pane | read output, parse, feed input |
| frame cadence | `timerfd` or computed timeout | render a frame, advance animations |
| config watch | inotify or a stat timer | reload theme/keymap |

The loop builds the `pollfd` array from the same table that holds the handlers, so adding a source is adding a row:

```c
/* sketch: four sources, one loop */
static void run_loop(struct libinput *li)
{
	struct pollfd pfd[] = {
		{ .fd = libinput_get_fd(li), .events = POLLIN },
		{ .fd = drm_fd,              .events = POLLIN },
		{ .fd = pty_master,          .events = POLLIN },
		{ .fd = sig_pipe[0],         .events = POLLIN },
	};
	nfds_t nfds = sizeof pfd / sizeof pfd[0];
	drmEventContext ev_ctx = { .version = DRM_EVENT_CONTEXT_VERSION };

	for (;;) {
		int timeout = next_deadline_ms();
		int n = poll(pfd, nfds, timeout);

		if (n < 0) {
			if (errno == EINTR)
				continue;
			break;
		}
		if (pfd[3].revents & POLLIN)
			handle_signals();
		if (pfd[0].revents & POLLIN) {
			libinput_dispatch(li);
			drain_input(li);            /* bounded */
		}
		if (pfd[1].revents & POLLIN)
			drmHandleEvent(drm_fd, &ev_ctx);
		if (pfd[2].revents & POLLIN)
			drain_pty(pty_master, 64 * 1024);

		if (dirty)
			render_frame();
	}
}
```

Page-flip completion arriving on the same fd as input is a design requirement, not a convenience: waiting for a flip inside the present path blocks the loop for a whole refresh interval and delays key releases past it. Deliver the event, mark the buffer reusable, and keep the timeout path so a missed event cannot wedge the loop (see [[page_flip]]).

## 6. Writes that must not block

A pipe or pty can refuse a write when its buffer is full. With `O_NONBLOCK` the call returns `EAGAIN`; a partial write returns a short count.

- Buffer the remainder and register `POLLOUT` for that descriptor.
- Writes up to `PIPE_BUF` bytes (at least 4096 on Linux) are atomic: use them for small control messages, not for large terminal pastes.
- Never clear the output buffer on a short write; advance by the returned count.
- A write to a pipe whose reader is gone returns `EPIPE` and raises `SIGPIPE` unless it is ignored; treat the peer as gone and drop the buffer.

Input into a pty is the common case: keystrokes are small and fit the buffer, but a paste or a recorded macro is not.

## 7. Coalescing

The loop rarely needs every event, only the final state, and that distinction decides what may be merged:

| Event | Policy |
|---|---|
| pointer motion | keep the latest absolute position per frame; drop intermediate deltas |
| wheel | sum deltas within a frame |
| resize / configure | keep the latest geometry |
| window expose | one dirty flag |
| key and button events | never coalesce or drop; order matters |
| page-flip completion | one pending flag per buffer |

Coalescing preserves the final state; dropping does not. A motion event consumed by a viewport that no longer exists is fine to skip; a key release skipped under pressure leaves a key logically held down in the application. This is the same invariant [[libinput]] states for its own event queue.

## 8. Deadlines

A single loop usually has several timers: the next frame, key repeat, a page-flip timeout, a caret blink, animation steps. Keep them as absolute monotonic deadlines and compute the poll timeout each iteration:

```c
/* sketch: absolute monotonic deadlines */
static int next_deadline_ms(void)
{
	uint64_t now = now_ms();
	uint64_t next = MIN(next_frame, MIN(repeat_deadline, flip_deadline));
	if (next <= now)
		return 0;
	return (int)(next - now);
}
```

Sleeping anywhere else (a fixed `usleep` per frame, a blocking wait inside a handler) breaks the invariant that one call waits for all sources. When a deadline has already passed the timeout is 0 and the loop does not block at all.

## 9. Failure modes

- **A descriptor silently stops delivering** — it was closed but left in the poll array; the number was reused by another `open()`.
- **The loop spins at 100% CPU** — an fd stays readable because it is never drained, or the timeout is always 0.
- **Input lags while output is busy** — one source is drained without a bound; cap per-source work.
- **Stuck key or button** — releases were dropped while coalescing; only motion and wheel may be merged.
- **`poll()` returns -1 repeatedly** — `EINTR` not handled.
- **Partial output** — short writes treated as complete, or `POLLOUT` never registered.
- **Hangup misread as data** — `POLLHUP` checked after reading; on a pty the remaining bytes must be read before closing.
- **Descriptor leak into children** — missing `O_CLOEXEC`, so an exec'd child keeps the pipe open and EOF never arrives ([[processes_signals]]).

```mermaid
flowchart TD
  sig["signalfd / self-pipe"] --> poll["poll(fds, nfds, timeout)"]
  drm["DRM fd: flip events"] --> poll
  li["libinput fd"] --> poll
  pty["pty masters"] --> poll
  timer["timerfd / deadline"] --> poll
  poll --> dispatch["dispatch ready sources"]
  dispatch --> queue["application event queue"]
  queue --> coalesce["coalesce motion and wheel"]
  coalesce --> render["render if dirty"]
  render --> deadline["recompute next deadline"]
  deadline --> poll
```

## Related

- [[processes_signals]] — the pipes, children and signals these descriptors belong to
- [[libinput]] — a library designed around one pollable descriptor
- [[page_flip]] — flip completion delivered through this loop
- [[kms]] — the DRM fd and its event context
- [[pty_vt]] — pty masters as terminal panes in the set
- [[rendering]] — the frame cadence the loop drives
- [[io_uring]] — shared submission/completion rings as an alternative async model
