---
aliases:
- DRM/KMS modesetting
- kernel mode setting
- direct rendering manager
- drmSetCrtc
tags:
  - linux
  - drm
  - kms
  - graphics
  - console
  - cheatsheet
---

# DRM/KMS modesetting: taking over a display from userspace
> open the card, become DRM master on an active VT, program a CRTC from a dumb buffer, and restore the console on exit

## 1. What DRM and KMS are

DRM (Direct Rendering Manager) is the kernel subsystem that owns display controllers and GPUs. KMS (Kernel Mode Setting) is its display half: it describes connectors, encoders, CRTCs, planes and framebuffers, and programs the hardware timing that drives a monitor.

A process that wants to draw directly to a display opens `/dev/dri/cardN`, becomes the DRM master, allocates a framebuffer, and asks a CRTC to scan it out. The render node `/dev/dri/renderD*` is separate: it allows GPU work without display ownership.

Two APIs exist:

- **Legacy** — `drmModeSetCrtc()`, `drmModePageFlip()` and friends. Simple, stable, enough for a console or a single full-screen surface. This note uses it.
- **Atomic** — `drmModeAtomicCommit()` with properties. Required for planes, scaling, color management, and tearing-free multi-plane updates. Same object model, different commit path.

## 2. The object model

- **Connector** — a physical output (HDMI, DisplayPort, eDP). It carries the EDID and the list of modes the display accepts, plus a `connection` status.
- **Encoder** — converts a CRTC's pixel stream into the signal a connector expects.
- **CRTC** — the scanout engine and timing generator. It reads a framebuffer and drives one encoder at a time (some hardware can drive two).
- **Plane** — a layer that feeds a CRTC (primary, cursor, overlay). The legacy API exposes only the primary plane through `drmModeSetCrtc()`.
- **Framebuffer** — a buffer object plus pixel format and dimensions that a CRTC can scan out.
- **Dumb buffer** — a linear, CPU-mappable buffer allocated by the DRM core, no GPU tiling.

```mermaid
flowchart LR
  fb["framebuffer (dumb buffer)"] --> plane["primary plane"]
  plane --> crtc["CRTC (timing)"]
  crtc --> enc["encoder"]
  enc --> con["connector"]
  con --> disp["display"]
  mode["mode: clock, h/v timings"] --> crtc
```

A connector is bound to at most one encoder, and an encoder to one CRTC; the same CRTC can be reached through different encoders depending on the hardware routing.

## 3. Becoming DRM master

Master is an exclusive role per DRM device. Without it, modesetting ioctls fail; with it, another process cannot modeset until you drop it. Two conditions decide whether you can take it:

1. Your process must be on the **active virtual terminal**. A background VT or a terminal emulator does not own the display.
2. **No compositor must hold the device.** A running Wayland or X session already has master; attempting to take it from inside that session fails with a permission/master error.

The console sequence is: open the console, activate the VT, switch it to graphics mode, open the card, set master.

```c
int con = open("/dev/tty", O_RDWR | O_CLOEXEC);
ioctl(con, VT_ACTIVATE, vt);          /* vt is the current VT number */
ioctl(con, VT_WAITACTIVE, vt);
ioctl(con, KDSETMODE, KD_GRAPHICS);

int fd = open("/dev/dri/card0", O_RDWR | O_CLOEXEC);
if (drmSetMaster(fd) != 0) {          /* EBUSY / EPERM if someone else owns it */
	/* fall back to a windowed backend or report that a TTY is required */
}
```

`/dev/tty` refers to the controlling terminal; `VT_ACTIVATE` and `VT_WAITACTIVE` come from `<linux/vt.h>`, `KDSETMODE`/`KD_GRAPHICS` from `<linux/kd.h>`.

## 4. Modeset sequence

1. `drmModeGetResources()` — list connectors, encoders and CRTCs.
2. Pick a **connected** connector. Prefer one with an encoder already bound, otherwise find a free encoder compatible with the connector and a free CRTC.
3. Choose a mode:
   - the connector's **preferred** mode (usually the native panel mode),
   - the **largest** mode by pixel area,
   - or an explicit `WxH[@R]` request validated against `connector->modes`.
4. Save the current CRTC state with `drmModeGetCrtc()` — this is what restores the console later.
5. Allocate a dumb buffer, map it, fill it.
6. `drmModeAddFB()` — turn the buffer into a framebuffer object.
7. `drmModeSetCrtc(fd, crtc_id, fb_id, 0, 0, &connector_id, 1, &mode)`.
8. On exit: restore the saved CRTC, remove the framebuffer, destroy the buffer, drop master, return the VT to text mode.

```mermaid
sequenceDiagram
  participant app
  participant libdrm
  participant kernel
  app->>kernel: open /dev/dri/card0
  app->>kernel: drmSetMaster
  app->>kernel: drmModeGetResources
  app->>kernel: drmModeGetConnector / GetEncoder / GetCrtc
  app->>kernel: CREATE_DUMB + MAP_DUMB
  app->>kernel: drmModeAddFB
  app->>kernel: drmModeSetCrtc
  kernel-->>app: scanout active
```

## 5. Dumb buffers and pitch

A dumb buffer is the simplest scanout memory: linear, mappable, no GPU compression. Its **pitch** (stride) is not guaranteed to equal `width * bytes_per_pixel`; the kernel may align each row. Every write must use `pitch`, or the image shears.

```c
struct drm_mode_create_dumb creq = {0};
creq.width  = width;
creq.height = height;
creq.bpp    = 32;
ioctl(fd, DRM_IOCTL_MODE_CREATE_DUMB, &creq);

uint32_t fb_id;
drmModeAddFB(fd, width, height, 24, 32, creq.pitch, creq.handle, &fb_id);

struct drm_mode_map_dumb mreq = {0};
mreq.handle = creq.handle;
ioctl(fd, DRM_IOCTL_MODE_MAP_DUMB, &mreq);

uint8_t *map = mmap(NULL, creq.size, PROT_READ | PROT_WRITE,
                    MAP_SHARED, fd, mreq.offset);
```

`drmModeAddFB(fd, width, height, depth, bpp, pitch, handle, &id)` takes the **depth** (color bits, typically 24) and the **bpp** (storage bits, typically 32). Mismatching them produces wrong colors or an `EINVAL`.

## 6. Choosing a mode

A `drmModeModeInfo` carries the pixel clock, horizontal and vertical timings, refresh rate, flags and a name. The connector's `modes` array comes from EDID; the `preferred` mode is the display's first choice. An explicit request must be matched by exact width, height and refresh; do not invent a mode the connector did not report unless you are prepared to build a custom modeline and validate it.

On multi-head systems, iterate connectors and modeset each CRTC independently; one connector can be disconnected while another is active.

## 7. Restoring the console

A console backend must leave the machine usable after it exits, crashes on SIGINT, or is killed. Restore in this order:

1. `drmModeSetCrtc(fd, saved_crtc->crtc_id, saved_crtc->buffer_id, saved_crtc->x, saved_crtc->y, &connector_id, 1, &saved_crtc->mode)` — or disable the CRTC with a `NULL` framebuffer if there was no previous one.
2. `drmModeRmFB()` and `DRM_IOCTL_MODE_DESTROY_DUMB` for your own buffers.
3. `drmDropMaster(fd)`.
4. `ioctl(con, KDSETMODE, KD_TEXT)`.

Skipping step 4 is a classic failure: the last frame stays frozen on screen with no cursor and no console, which is indistinguishable from a hang until the VT is switched.

## 8. Failure modes

- **`EBUSY` or `EPERM` on `drmSetMaster`** — a compositor owns the device, or the process is not on the active VT. Document the backend as TTY-only and fail with a clear message.
- **Sheared or skewed output** — a copy ignored `pitch`. Use the value returned by `CREATE_DUMB`, not `width * 4`.
- **Frozen screen after exit** — `KD_TEXT` was not restored, or the saved CRTC was never re-applied.
- **Blank output with a valid mode** — the connector is disconnected, or the encoder/CRTC pairing is invalid.
- **Leaked descriptors into children** — the DRM fd is inherited by `exec`'d processes unless opened with `O_CLOEXEC`.
- **Tearing** — `drmModeSetCrtc()` is immediate and not synchronized to vblank; double buffering needs page flips.

## 9. Minimal modeset program

```c
/* modeset.c — cc modeset.c -o modeset $(pkg-config --cflags --libs libdrm) */
#include <fcntl.h>
#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include <sys/ioctl.h>
#include <sys/mman.h>
#include <xf86drm.h>
#include <xf86drmMode.h>

int main(void)
{
	int fd = open("/dev/dri/card0", O_RDWR | O_CLOEXEC);
	if (fd < 0 || drmSetMaster(fd) != 0) {
		perror("open/setmaster");
		return 1;
	}

	drmModeRes *res = drmModeGetResources(fd);
	drmModeConnector *con = NULL;
	for (int i = 0; i < res->count_connectors; i++) {
		drmModeConnector *c = drmModeGetConnector(fd, res->connectors[i]);
		if (c && c->connection == DRM_MODE_CONNECTED && c->count_modes > 0) {
			con = c;
			break;
		}
		drmModeFreeConnector(c);
	}
	if (!con) {
		fprintf(stderr, "no connected connector\n");
		return 1;
	}

	drmModeEncoder *enc = drmModeGetEncoder(fd, con->encoder_id);
	uint32_t crtc_id = enc->crtc_id;
	drmModeCrtc *saved = drmModeGetCrtc(fd, crtc_id);
	drmModeModeInfo mode = con->modes[0];          /* preferred */

	struct drm_mode_create_dumb creq = {0};
	creq.width = mode.hdisplay;
	creq.height = mode.vdisplay;
	creq.bpp = 32;
	ioctl(fd, DRM_IOCTL_MODE_CREATE_DUMB, &creq);

	uint32_t fb;
	drmModeAddFB(fd, creq.width, creq.height, 24, 32, creq.pitch, creq.handle, &fb);

	struct drm_mode_map_dumb mreq = {0};
	mreq.handle = creq.handle;
	ioctl(fd, DRM_IOCTL_MODE_MAP_DUMB, &mreq);
	uint32_t *map = mmap(NULL, creq.size, PROT_READ | PROT_WRITE,
	                     MAP_SHARED, fd, mreq.offset);
	for (uint32_t y = 0; y < creq.height; y++)
		for (uint32_t x = 0; x < creq.width; x++)
			map[y * (creq.pitch / 4) + x] = 0x00204060;

	drmModeSetCrtc(fd, crtc_id, fb, 0, 0, &con->connector_id, 1, &mode);
	sleep(3);

	drmModeSetCrtc(fd, saved->crtc_id, saved->buffer_id, saved->x, saved->y,
	               &con->connector_id, 1, &saved->mode);
	drmModeRmFB(fd, fb);
	struct drm_mode_destroy_dumb dreq = {0};
	dreq.handle = creq.handle;
	ioctl(fd, DRM_IOCTL_MODE_DESTROY_DUMB, &dreq);
	munmap(map, creq.size);
	drmDropMaster(fd);
	close(fd);
	return 0;
}
```

The example deliberately omits the VT switch (`VT_ACTIVATE`, `KDSETMODE`): run it from a text console, or add those calls before `drmSetMaster()` and restore `KD_TEXT` after `drmDropMaster()`. The restore path restores the previous CRTC; on a console that had no framebuffer, disable the CRTC instead.

## Related

- [[page_flip]] — double buffering and vblank-synchronized updates on the same CRTC
- [[framebuffer]] — the simpler `/dev/fb0` interface for console output
- [[libinput]] — reading the input devices that accompany a console backend
- [[background_blur]] — compositor-side effects when the display is owned by Wayland
- [[pty_vt]] — virtual terminals and the pty side of a terminal application
