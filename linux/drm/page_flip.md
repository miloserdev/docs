---
aliases:
- DRM page flipping
- drmModePageFlip
- vblank synchronized flip
- double buffering DRM
tags:
  - linux
  - drm
  - kms
  - graphics
  - cheatsheet
---

# DRM page flipping: swapping buffers without tearing
> two framebuffers, one event, and a timeout path that must never wedge the event loop

## 1. Why page flips

`drmModeSetCrtc()` changes scanout immediately. Changing the framebuffer while the display is scanning produces tearing: the top of the screen shows the old frame and the bottom the new one. Page flipping hands the kernel a new framebuffer and lets it switch at the next vertical blanking interval.

The pattern is double buffering:

- the **front** buffer is being scanned out;
- the **back** buffer is rendered by the CPU or GPU;
- a flip makes the back buffer the new front buffer;
- the old front buffer is recycled after the flip completes.

## 2. The flip ioctl

```c
int drmModePageFlip(int fd, uint32_t crtc_id, uint32_t fb_id,
                    uint32_t flags, void *user_data);
```

- `crtc_id` — the CRTC currently driving the output.
- `fb_id` — the framebuffer to scan out next, with the same dimensions and format as the current one.
- `flags`:
  - `DRM_MODE_PAGE_FLIP_EVENT` — enqueue a completion event on the DRM fd;
  - `DRM_MODE_PAGE_FLIP_ASYNC` — flip as soon as possible without waiting for vblank (tearing possible; event delivery is driver-dependent);
  - `DRM_MODE_PAGE_FLIP_ALLOW_MODESET` — allow a modeset as part of the flip (rarely needed).
- `user_data` — passed back to the event handler unchanged.

Only one flip per CRTC may be pending. `drmModePageFlip()` returns `EBUSY` if a previous flip has not completed yet.

## 3. Completion events

A flip with `DRM_MODE_PAGE_FLIP_EVENT` completes asynchronously. The event is read from the DRM file descriptor, normally through the same `poll()` that drives the rest of the application. `drmHandleEvent()` decodes queued events and calls the configured handler:

```c
static void on_page_flip(int fd, unsigned int sequence,
                         unsigned int tv_sec, unsigned int tv_usec,
                         void *user_data)
{
	(void)fd; (void)sequence; (void)tv_sec; (void)tv_usec;
	int *pending = user_data;
	*pending = 0;
}

static void dispatch_drm_events(int fd, int *pending)
{
	drmEventContext ev = {
		.version = DRM_EVENT_CONTEXT_VERSION,
		.page_flip_handler = on_page_flip,
	};
	drmHandleEvent(fd, &ev);
}
```

The handler runs on the thread that calls `drmHandleEvent()`. It must not block: mark the buffer free, clear the pending flag, and return. If the application has a main-thread render loop, dispatch DRM events on that thread so buffer recycling and rendering see a consistent state.

## 4. Wiring flips into the event loop

The DRM fd is pollable. A minimal present path:

```c
int flip_pending = 0;
int timeout_ms = 16;

struct pollfd pfd = { .fd = drm_fd, .events = POLLIN };
int n = poll(&pfd, 1, timeout_ms);
if (n > 0 && (pfd.revents & POLLIN))
	drmHandleEvent(drm_fd, &(drmEventContext){
		.version = DRM_EVENT_CONTEXT_VERSION,
		.page_flip_handler = on_page_flip,
	});

if (!flip_pending && frame_ready)
	flip_pending = drmModePageFlip(drm_fd, crtc_id, back_fb,
	                               DRM_MODE_PAGE_FLIP_EVENT,
	                               &flip_pending) == 0;
```

Two rules make this robust:

1. **Never wait synchronously for the flip inside the present function.** A blocking wait of even 16 ms starves input handling, timers and other panes.
2. **Handle a missed event.** A flip can be lost on driver bugs, VT switches or device removal. Keep a deadline per pending flip; if it expires, log it, clear the pending flag and recover (re-arm the flip or fall back to `drmModeSetCrtc()`).

```mermaid
stateDiagram-v2
  [*] --> idle
  idle --> pending: drmModePageFlip(EVENT)
  pending --> idle: flip complete event
  pending --> recovering: deadline expired
  recovering --> idle: re-arm flip or SetCrtc fallback
```

## 5. Buffer lifetime

A framebuffer that was just scanned out must not be modified until its flip completes. With two buffers the sequence is:

- render into **back**;
- flip **back**;
- on completion, the old **front** is free; swap the roles;
- render into the new back while scanout uses the new front.

With three or more buffers, more rendering can overlap, but the rule is the same: a buffer is writable only after the event that retired it. Tracking this with a `flip_pending` flag plus a free-list is enough for a console renderer.

## 6. Failure modes

- **`EBUSY` from `drmModePageFlip`** — another flip is still pending. Drop the frame or queue it; do not retry in a busy loop.
- **Input lag and dropped keys** — the present path blocks waiting for the flip event. Move the wait into `poll()` and process input while the flip is in flight.
- **Frozen output after a missed event** — `flip_pending` stays set forever. Add a deadline and a recovery path.
- **Garbage on screen** — the new framebuffer has a different size, pitch or format than the CRTC mode. Recreate the framebuffer when the mode changes.
- **Tearing despite events** — `DRM_MODE_PAGE_FLIP_ASYNC` was used, or the buffer was modified before its flip completed.
- **VT switch hangs the app** — the DRM master is lost when another VT becomes active. Watch for `drmHandleEvent()` errors and re-acquire master on return.

## 7. Full present loop

```c
/* simplified: one CRTC, two dumb buffers, event-driven present */
static int flip_pending;
static uint32_t fb[2];
static uint32_t *map[2];
static drmModeModeInfo mode;
static int back;

static int64_t now_ms(void)
{
	struct timespec ts;
	clock_gettime(CLOCK_MONOTONIC, &ts);
	return (int64_t)ts.tv_sec * 1000 + ts.tv_nsec / 1000000;
}

static void render_into(uint32_t *pixels);

static void on_flip(int fd, unsigned seq, unsigned ts, unsigned tus, void *data)
{
	(void)fd; (void)seq; (void)ts; (void)tus;
	*(int *)data = 0;
}

static void present(int fd, uint32_t crtc, uint32_t connector)
{
	static int64_t deadline_ms;

	if (!flip_pending) {
		if (drmModePageFlip(fd, crtc, fb[back], DRM_MODE_PAGE_FLIP_EVENT,
		                    &flip_pending) == 0) {
			flip_pending = 1;
			deadline_ms = now_ms() + 100;
		}
	}

	struct pollfd pfd = { .fd = fd, .events = POLLIN };
	if (poll(&pfd, 1, 16) > 0 && (pfd.revents & POLLIN)) {
		drmEventContext ev = { .version = DRM_EVENT_CONTEXT_VERSION, .page_flip_handler = on_flip };
		drmHandleEvent(fd, &ev);
	}

	if (flip_pending && now_ms() > deadline_ms) {
		/* lost event: recover instead of wedging the loop */
		flip_pending = 0;
		drmModeSetCrtc(fd, crtc, fb[back], 0, 0, &connector, 1, &mode);
	}

	if (!flip_pending) {
		back ^= 1;
		render_into(map[back]);
	}
}
```

The deadline and the `SetCrtc` fallback are deliberate: a page-flip event that never arrives must degrade to a visible frame, not to a dead event loop.

## Related

- [[kms]] — CRTC/encoder/connector setup and the restore path
- [[framebuffer]] — the fbdev alternative without page-flip events
- [[libinput]] — input must keep flowing while a flip is pending
- [[background_blur]] — compositor-managed presentation when a Wayland session owns the display
