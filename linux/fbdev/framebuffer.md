---
aliases:
- fbdev
- framebuffer device
- /dev/fb0
- FBIOGET_VSCREENINFO
tags:
  - linux
  - framebuffer
  - graphics
  - console
  - cheatsheet
---

# fbdev: drawing to `/dev/fb0`
> map the framebuffer, convert pixels into the format the device actually stores, and accept that every frame is a CPU copy

## 1. What fbdev is

fbdev is the legacy Linux framebuffer interface: a character device, usually `/dev/fb0`, that exposes the display's memory as a mappable buffer. It is much simpler than DRM/KMS — no master, no CRTCs, no events — and much less capable: no page flips, no vsync, no planes, no GPU.

Typical uses:

- a minimal console backend that must work before or without DRM;
- embedded boards with a simple LCD controller;
- a fallback when the DRM backend cannot start.

## 2. Querying the device

Two ioctls describe the hardware:

```c
int fd = open("/dev/fb0", O_RDWR | O_CLOEXEC);

struct fb_var_screeninfo vinfo;
struct fb_fix_screeninfo finfo;
ioctl(fd, FBIOGET_VSCREENINFO, &vinfo);
ioctl(fd, FBIOGET_FSCREENINFO, &finfo);
```

- `vinfo` — visible resolution (`xres`, `yres`), virtual resolution (`xres_virtual`, `yres_virtual`), bits per pixel (`bits_per_pixel`), and per-channel `offset`/`length`/`msb_right` descriptors.
- `finfo` — `line_length` (stride), `smem_len`, memory model and visual.

`line_length` is the authoritative row stride. It is frequently larger than `xres * bytes_per_pixel` because the hardware aligns rows. `yres_virtual` may be taller than `yres`, which allows double buffering by panning.

## 3. Mapping

```c
size_t len = finfo.line_length * vinfo.yres_virtual;
uint8_t *fb = mmap(NULL, len, PROT_READ | PROT_WRITE, MAP_SHARED, fd, 0);
```

Use `line_length * yres_virtual`, not `xres * yres * bpp / 8`: the virtual height is what the mapping covers. Writes beyond the visible area are allowed but not scanned out.

## 4. Pixel formats

A framebuffer stores pixels in the format described by `vinfo`, not in a fixed RGBA layout. Common cases:

| `bits_per_pixel` | Typical layout | Bytes per pixel |
|---|---|---|
| 16 | RGB565 | 2 |
| 24 | BGR or RGB, channel order varies | 3 |
| 32 | XRGB8888 / ARGB8888 | 4 |

Build the conversion from the `red`, `green`, `blue` and `transp` fields instead of hard-coding a channel order:

```c
static uint32_t pack(const struct fb_var_screeninfo *v, uint8_t r, uint8_t g, uint8_t b)
{
	uint32_t rv = (uint32_t)r * ((1u << v->red.length) - 1) / 255;
	uint32_t gv = (uint32_t)g * ((1u << v->green.length) - 1) / 255;
	uint32_t bv = (uint32_t)b * ((1u << v->blue.length) - 1) / 255;
	return (rv << v->red.offset) | (gv << v->green.offset) | (bv << v->blue.offset);
}
```

For 24 bpp, write three bytes per pixel in the order the device expects. This is the classic red/blue swap: two 24 bpp devices can disagree about memory order while reporting the same channel lengths, so the conversion table must be explicit and tested on the target.

## 5. Drawing and presentation

There is no page flip. The model is a full-canvas software render into an off-screen buffer, then a copy into the mapped framebuffer:

```c
static void present(uint8_t *fb, const uint32_t *canvas,
                    const struct fb_var_screeninfo *v,
                    const struct fb_fix_screeninfo *f)
{
	for (uint32_t y = 0; y < v->yres; y++) {
		uint8_t *row = fb + (size_t)y * f->line_length;
		for (uint32_t x = 0; x < v->xres; x++) {
			uint32_t px = canvas[y * v->xres + x];
			uint8_t r = px >> 16, g = px >> 8, b = px;
			uint32_t out = pack(v, r, g, b);
			memcpy(row + x * (v->bits_per_pixel / 8), &out, v->bits_per_pixel / 8);
		}
	}
}
```

The software cursor is drawn into the same canvas before the copy; fbdev has no cursor plane. A dirty-rectangle optimization helps, but the final copy is still a CPU memory bandwidth cost proportional to the screen size.

```mermaid
flowchart LR
  canvas["off-screen canvas"] --> convert["pack per device format"]
  convert --> row["row writes respecting line_length"]
  row --> fb["mapped /dev/fb0"]
  fb --> panel["display"]
```

## 6. No vsync, no events

fbdev has no vertical blanking event. A frame cadence must come from a timer or from application activity. Rendering on every timer tick burns CPU bandwidth; rendering only when something changed keeps an idle screen cheap.

Double buffering is possible only if the driver supports panning:

```c
vinfo.yoffset = back ? vinfo.yres : 0;
ioctl(fd, FBIOPAN_DISPLAY, &vinfo);
```

`FBIOPAN_DISPLAY` is optional and may return `EINVAL`. Do not assume it exists; fall back to direct copies. Panning still does not provide a completion event, so it is not equivalent to a DRM page flip.

## 7. Input and the console

fbdev covers output only. A console backend pairs it with input from evdev/libinput on `seat0`, bridged into the application's event queue. The same access rules apply: the user needs the `input` group or logind uaccess ACLs, otherwise no devices are visible.

fbdev and the kernel console (`fbcon`) share the device. If fbcon is bound, the kernel may repaint over your output after a VT switch or a console message. Treat the device as TTY-owned and restore text mode on exit.

## 8. Failure modes

- **Red and blue swapped** — the 24 bpp channel order differs from the assumption. Use an explicit conversion table and test on the target.
- **Skewed image** — writes ignored `finfo.line_length`. Every row starts at `y * line_length`.
- **Sluggish UI** — every present copies the whole canvas; on a large display this is the bottleneck. Render only on change and consider dirty rectangles.
- **Torn or stuttering animation** — no vsync; the frame cadence is a timer. There is no way to synchronize to scanout through fbdev.
- **Input lag or stuck keys** — the input bridge and render cadence disagree, or the app skips dispatching input while a frame is being copied. Poll input independently of rendering.
- **Blank console after exit** — fbcon was unbound or the VT was left in graphics mode.
- **Permission denied** — the device belongs to `video`/`graphics` or an ACL; running as an ordinary user in a graphical session may not grant access.

## 9. When to choose fbdev

Choose fbdev when DRM is unavailable, when the board exposes only a simple framebuffer, or for a last-resort console backend. Choose [[kms]] when you need modes, multiple outputs, page flips, planes or GPU integration.

## Related

- [[kms]] — DRM/KMS, the modern display path with modes and page flips
- [[page_flip]] — vblank-synchronized presentation that fbdev cannot provide
- [[libinput]] — input devices for a console backend on `seat0`
- [[freetype_fontconfig]] — rasterizing the text that gets blitted into the framebuffer
