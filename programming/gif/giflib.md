---
aliases:
- giflib
- GIF decoding and animation
- DGifSlurp
- GIF disposal methods
tags:
  - gif
  - images
  - giflib
  - animation
  - decoding
  - cheatsheet
---

# giflib: frames, transparency, disposal and delays
> a GIF is a stack of sub-rectangles on a shared canvas; the decoder supplies indices, the host supplies composition

## 1. The model

A GIF is not a video. It is a logical screen with a palette, plus a sequence of frames, each of which is a rectangle of palette indices placed at an offset, optionally carrying its own palette and a graphics control block. Nothing in the format says how two frames combine — that is a convention the viewer implements:

- each frame draws only into its rectangle;
- an index equal to the frame's transparent index leaves the canvas untouched;
- the disposal method of the *previous* frame decides what happens to the canvas before the next one is drawn;
- the delay before the next frame is expressed in hundredths of a second, in the frame's control block.

giflib (`gif_lib.h`, `-lgif`) provides the container parsing, LZW decoding and a convenience call that decodes every frame at once. It does not composite, and it does not time anything.

## 2. Opening and slurping

```c
#include <gif_lib.h>

/* sketch: read every frame into memory */
GifFileType *gif;
int err = 0;

gif = DGifOpenFileName(path, &err);
if (!gif)
	return -1;                       /* err holds a GIF_ERROR code */

if (DGifSlurp(gif) != GIF_OK) {
	DGifCloseFile(gif, &err);
	return -1;
}
```

`DGifSlurp` fills `gif->SavedImages` (an array of `SavedImage`) and `gif->ImageCount`. After it returns, the file handle is no longer needed for decoding, but it is still required for `DGifCloseFile` — which needs the error pointer argument in giflib 5 and later. Freeing with `GifFreeSavedImages(gif)` is done by `DGifCloseFile`; do not free the raster buffers yourself.

Two properties of the call shape the rest of the design:

- it decodes and allocates *all* frames before returning, so the whole animation sits in memory;
- it de-interlaces frames while storing them, so `RasterBits` is always in sequential row order even when the file marked the frame interlaced.

For a large animation the streaming API (`DGifGetRecordType`, `DGifGetImageDesc`, `DGifGetLine`) decodes one frame at a time, at the cost of implementing composition yourself anyway.

## 3. Frames and color tables

Indices are resolved through two levels of palette:

- **global** — `gif->SColorMap`, the screen palette, present in almost every file;
- **local** — `saved->ImageDesc.ColorMap`, optional per frame; when present it wins.

```c
const ColorMapObject *cmap = saved->ImageDesc.ColorMap
                           ? saved->ImageDesc.ColorMap
                           : gif->SColorMap;
GifColorType c = cmap->Colors[index];   /* Red, Green, Blue, 0-255 */
```

- the file's color table may be smaller than 256 entries; `ColorMap->ColorCount` is the real bound, and an index past it is corrupt data, not black;
- `ImageDesc.Left`/`Top` place the frame on the logical screen `SWidth`/`SHeight`; frames may extend past the screen edge, and clipping is the compositor's job;
- `ImageDesc.Width`/`Height` are the frame's own dimensions; index its raster as `y * Width + x`, never by the canvas width;
- `SBackGroundColor` is an index into the global palette and matters for disposal to background. Many files set it to a color that no viewer actually shows; browsers generally clear to transparent instead.

## 4. The graphics control block

The transparent index and the delay are not fields of `SavedImage`; they live in a `0x21 0xF9` extension preceding the frame. giflib exposes them through a conversion:

```c
GraphicsControlBlock gcb;
if (DGifSavedExtensionToGCB(gif, i, &gcb) != GIF_OK)
	memset(&gcb, 0, sizeof gcb);     /* no control block: defaults */
```

| Field | Meaning |
|---|---|
| `DisposalMode` | how to treat this frame's area before the next frame |
| `DelayTime` | delay in hundredths of a second |
| `TransparentColor` | palette index treated as transparent, `NO_TRANSPARENT_COLOR` if none |
| `UserInputFlag` | "wait for input"; ignored by almost every viewer |

Disposal values:

| Value | Macro | Action before the next frame |
|---|---|---|
| 0 | `DISPOSAL_UNSPECIFIED` | treat as "do not dispose" |
| 1 | `DISPOSE_DO_NOT` | leave the canvas as is |
| 2 | `DISPOSE_BACKGROUND` | clear this frame's rectangle (to background or transparency) |
| 3 | `DISPOSE_PREVIOUS` | restore the canvas as it was before this frame was drawn |

## 5. Composition

The canvas is a single RGBA buffer of the logical screen size, cleared once to transparent. Per frame, in this order:

1. snapshot the frame rectangle if the *previous* frame's disposal was `DISPOSE_PREVIOUS` — or snapshot lazily and swap, which is the same thing with one buffer;
2. draw the frame's non-transparent indices into its rectangle;
3. present the canvas;
4. apply this frame's disposal to the canvas.

```c
/* sketch: draw one frame onto an RGBA canvas */
for (int y = 0; y < img->ImageDesc.Height; y++) {
	int cy = img->ImageDesc.Top + y;
	if (cy < 0 || cy >= canvas_h)
		continue;
	for (int x = 0; x < img->ImageDesc.Width; x++) {
		int cx = img->ImageDesc.Left + x;
		if (cx < 0 || cx >= canvas_w)
			continue;

		int idx = img->RasterBits[y * img->ImageDesc.Width + x];
		if (idx == gcb.TransparentColor)
			continue;                /* leave what is underneath */
		if (idx >= cmap->ColorCount)
			continue;                /* corrupt index */

		GifColorType c = cmap->Colors[idx];
		uint8_t *p = canvas + (cy * canvas_w + cx) * 4;
		p[0] = c.Red; p[1] = c.Green; p[2] = c.Blue; p[3] = 255;
	}
}
```

Disposal is applied to the rectangle of the frame that just finished, not to the whole canvas:

```c
/* sketch: disposal for the frame that was just shown */
switch (gcb.DisposalMode) {
case DISPOSE_BACKGROUND:
	clear_rect(canvas, img->ImageDesc, 0, 0, 0, 0);   /* transparent */
	break;
case DISPOSE_PREVIOUS:
	restore_rect(canvas, saved_rect, img->ImageDesc);
	break;
case DISPOSE_DO_NOT:
case DISPOSAL_UNSPECIFIED:
default:
	break;
}
```

Only `DISPOSE_BACKGROUND` requires choosing a fill: transparent is what browsers do, `SBackGroundColor` from the global palette is what the format literally says. Either is defensible; blending the two produces flicker.

## 6. Timing

`DelayTime` is in hundredths of a second: `100` means one second, `10` means 100 ms, `4` means 40 ms. Monitors are not the reference clock here, so the player keeps a schedule of absolute deadlines rather than sleeping for each delay:

```c
/* sketch: schedule on a monotonic clock, skip frames when late */
deadline_ms += (long)gcb.DelayTime * 10;
long now = monotonic_ms();
if (now > deadline_ms + 50)
	deadline_ms = now;                /* collapse a burst of late frames */
```

- a delay of `0` or `1` is treated by browsers as 100 ms (10 frames per second); take the same clamp or the animation runs as fast as the loop allows;
- the delay belongs to the frame being displayed; read it before advancing;
- a pane that is not visible should not be timed at all — pause the schedule and reset the deadline on show, otherwise the animation resumes with a jump;
- one timer for all animated panes, not one timer per pane.

## 7. Text screens: luminance ramps and ordered dithering

A converter that renders frames as characters trades color for resolution. Per cell, average the frame's pixels (or sample a block), compute luminance, and index a ramp:

```c
/* sketch: luminance to ramp index with a 4x4 ordered dither */
static const char ramp[] = " .:-=+*#%@";
enum { RAMP_N = sizeof(ramp) - 1 };

static const int bayer4[4][4] = {
	{  0,  8,  2, 10 },
	{ 12,  4, 14,  6 },
	{  3, 11,  1,  9 },
	{ 15,  7, 13,  5 },
};

float lum = 0.2126f * r + 0.7152f * g + 0.0722f * b;
int t = bayer4[cy & 3][cx & 3];                       /* 0..15 */
float biased = lum + (t / 16.0f - 0.5f) * (255.0f / (RAMP_N - 1));
int i = (int)(biased * (RAMP_N - 1) / 255.0f + 0.5f);
putc(ramp[i < 0 ? 0 : i >= RAMP_N ? RAMP_N - 1 : i], out);
```

- the coefficients are the sRGB luminance weights; applying them to gamma-encoded values is an approximation, and a perceptually better result comes from linearizing first — at the cost of a table lookup per pixel;
- ordered dithering offsets the threshold by cell position within a 4x4 tile, which turns banding in gradients into a regular texture instead of flat contours;
- the ramp is configurable, and it must be sorted from darkest to lightest; a two-character ramp (`" ."`) is a threshold, a ten-character ramp is a grayscale;
- aspect ratio matters: a terminal cell is taller than wide, so sample a taller block vertically (a 2:1 block for a typical font) or the picture stretches ([[freetype_fontconfig]] measures the cell, [[pty_vt]] consumes the cells).

## 8. Building when pkg-config is missing

giflib ships a `.pc` file on some distributions and not on others — the Arch package, for instance, installs headers and `libgif` with no pkg-config metadata, so a build that only calls `pkg_check_modules` silently disables the feature.

```cmake
# sketch: pkg-config first, filesystem search as the fallback
find_package(PkgConfig QUIET)
if(PkgConfig_FOUND)
  pkg_check_modules(GIFLIB QUIET giflib)
endif()

if(NOT GIFLIB_FOUND)
  find_path(GIFLIB_INCLUDE_DIR gif_lib.h)
  find_library(GIFLIB_LIBRARY NAMES gif libgif)
  if(GIFLIB_INCLUDE_DIR AND GIFLIB_LIBRARY)
    add_library(giflib::gif UNKNOWN IMPORTED)
    set_target_properties(giflib::gif PROPERTIES
      IMPORTED_LOCATION "${GIFLIB_LIBRARY}"
      INTERFACE_INCLUDE_DIRECTORIES "${GIFLIB_INCLUDE_DIR}")
    set(GIFLIB_FOUND TRUE)
  endif()
endif()
```

Report the result in the configure summary; a feature disappearing because a `.pc` file was absent is the kind of silent regression that surfaces as "the animation worked on my machine" ([[cmake]]).

## 9. Decode caps

`DGifSlurp` allocates by the numbers in the file. A GIF is trivially able to declare a 65535 x 65535 logical screen, and each frame costs canvas-sized reprocessing after decode. Enforce limits before trusting the header:

- `SWidth` and `SHeight` at most a fixed side limit (4096 is a reasonable pane ceiling);
- total decoded bytes — `SWidth * SHeight * 4 * ImageCount` — at most a fixed budget (256 MB);
- frames at most a fixed count, since each carries allocation and parse cost;
- reject, do not truncate: a partially loaded animation is a corrupt animation.

```c
/* sketch: check the screen before slurp, the frame count after */
if (gif->SWidth <= 0 || gif->SHeight <= 0 ||
    gif->SWidth > GIF_MAX_SIDE || gif->SHeight > GIF_MAX_SIDE)
	return -1;
```

The frame count is only known after `DGifSlurp` has already allocated every frame, so the strict form of this budget needs either the streaming API with a running total or a pre-scan of the block structure. For a viewer that accepts user files, do the streaming path or accept that the memory budget is enforced after the allocation — and cap the file size on disk as the outer bound.

## 10. Legacy fallback

A deprecated text animation format is sometimes still present on disk: frames of characters with no palette, no transparency and no disposal, just a sequence of text screens and a delay. It loads through a separate parser and exists only as a fallback when a GIF cannot be decoded, because the format predates the GIF support and old data has to keep working.

The constraints for such a fallback are the same as for the primary path: validate dimensions and frame count before use, treat unknown tokens as skippable but a broken length as fatal, and mark the format deprecated in the UI rather than pretending it is supported. The fallback must not be reachable for new content — nothing should write `.aascii` any more.

## 11. Flow

```mermaid
flowchart LR
  open["DGifOpenFileName"] --> slurp["DGifSlurp: all frames"]
  slurp --> gcb["GCB per frame: delay, transparency, disposal"]
  gcb --> comp["draw frame rect onto canvas"]
  comp --> show["show canvas"]
  show --> disp["apply disposal"]
  disp --> wait["wait frame delay"]
  wait --> comp
  comp --> text["optional: luminance ramp and dither"]
  text --> cells["terminal cells"]
```

The loop is the whole player: compose, show, dispose, wait. Everything above is data extraction; everything that can go wrong is either a malformed header or a misunderstanding of disposal.

## 12. Failure modes

- **Animation flickers** — the canvas is cleared every frame instead of using disposal; `DISPOSE_DO_NOT` frames must accumulate.
- **Transparent areas show as black** — the transparent index is compared as a color rather than as an index, or the index was skipped and the RGB written anyway.
- **All frames appear at the top-left** — `ImageDesc.Left`/`Top` ignored; frames are sub-rectangles, not full screens.
- **Colors from the wrong palette** — local color table ignored in favor of the global one.
- **Animation runs at double speed** — the delay is treated as milliseconds, or a hundredth was multiplied by 100.
- **Player stalls on one frame** — delay 0 handled by sleeping zero and spinning, or a frame with `UserInputFlag` waiting for input that never comes.
- **OOM on a malformed file** — logical screen dimensions trusted; cap them before `DGifSlurp`.
- **Build without animation support** — no pkg-config file on the distribution and no fallback search.
- **Crash on the last frame** — `DisposalMode` of the final frame applied to a canvas that was already freed, or the frame rectangle clipped without bounds checks.

## Related

- [[decode]] — the still-image path that shares the RGBA canvas and texture-tag rules
- [[freetype_fontconfig]] — cell metrics for the character renderer
- [[pty_vt]] — the terminal grid that receives text frames
- [[cmake]] — dependency discovery when pkg-config metadata is absent
- [[rendering]] — texture upload and presentation for GUI panes
