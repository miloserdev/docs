---
aliases:
- SDL3 renderer
- glyph atlas rendering
- SDL3 frame loop
tags:
  - sdl3
  - graphics
  - rendering
  - wayland
  - c
  - cheatsheet
---

# SDL3 rendering: glyph quads, a frame loop and capture
> a window, a renderer, one texture atlas, and a screenshot path that works where external grabbers do not

## 1. The video path

SDL3's video subsystem owns the connection to the display server. On Linux it abstracts three backends: Wayland, X11 and KMS/DRM. The first two are composited window systems; the third takes the display directly and requires console access.

```c
/* sketch: initialize once, on the main thread */
#include <SDL3/SDL.h>

SDL_SetHint(SDL_HINT_VIDEO_DRIVER, "wayland");  /* optional: force a backend */
if (!SDL_Init(SDL_INIT_VIDEO)) {
	SDL_Log("video init failed: %s", SDL_GetError());
	return 1;
}
```

`SDL_HINT_VIDEO_DRIVER` (environment variable `SDL_VIDEO_DRIVER`) names the backend; values such as `wayland`, `x11` and `kmsdrm` select it, and leaving it unset lets SDL try the available drivers in order. Backend names are aliases for a driver plus a set of behaviours, not a promise about the surface type — code that needs protocol-level access must query the window properties instead of assuming Wayland.

All API names in this note are checked against SDL3 3.4.20.

Video initialization, window creation, event pumping and rendering all happen on one thread: the one that called `SDL_Init`. SDL documents the event and rendering functions as main-thread-only, and a renderer created on another thread is undefined behaviour.

## 2. Window and renderer

```c
/* sketch: window and renderer */
SDL_Window *win = SDL_CreateWindow("terminal", 1280, 720,
                                   SDL_WINDOW_RESIZABLE |
                                   SDL_WINDOW_HIGH_PIXEL_DENSITY);
SDL_Renderer *ren = SDL_CreateRenderer(win, NULL);   /* first working driver */
SDL_SetRenderVSync(ren, 1);
```

The renderer is a 2D drawing context: it owns a backbuffer, a clip rectangle, a blend state and a texture format. Passing `NULL` as the driver name lets SDL pick one (`opengl`, `gpu`, `software` are the usual choices); a named driver is a debugging aid, not a portability contract.

Two pixel spaces exist and must not be confused:

- window coordinates (`SDL_GetWindowSize`) are what the compositor and input use;
- render output coordinates (`SDL_GetCurrentRenderOutputSize`) are the actual pixels, which differ on a high-DPI display.

Layout code that uses window coordinates and then draws quads in pixel coordinates will be off by the scale factor on a scaled display.

## 3. Geometry and the glyph atlas

`SDL_RenderGeometry()` submits triangles with a texture, per-vertex positions, per-vertex colors and normalized texture coordinates:

```c
#include <SDL3/SDL.h>

typedef struct {
	float u0, v0, u1, v1;   /* atlas rectangle in 0..1 */
	float w, h;             /* native glyph size in pixels */
} Glyph;

/* sketch: one glyph as two triangles */
static void draw_glyph(SDL_Renderer *ren, SDL_Texture *atlas,
                       const Glyph *g, float x, float y, SDL_FColor color)
{
	SDL_Vertex v[4] = {
		{ { x,         y         }, color, { g->u0, g->v0 } },
		{ { x + g->w,  y         }, color, { g->u1, g->v0 } },
		{ { x + g->w,  y + g->h  }, color, { g->u1, g->v1 } },
		{ { x,         y + g->h  }, color, { g->u0, g->v1 } },
	};
	int idx[6] = { 0, 1, 2, 0, 2, 3 };

	SDL_RenderGeometry(ren, atlas, v, 4, idx, 6);
}
```

The atlas holds rasterized glyphs once; the vertex color tints them, so a single white-on-transparent atlas serves every theme. Upload each glyph into a free cell at creation time and keep its rectangle in a codepoint-keyed cache. Accumulating the quads of a whole text run and submitting one `SDL_RenderGeometry()` call per run is cheaper than one call per glyph.

Two rules keep the text sharp:

- set `SDL_SCALEMODE_NEAREST` on the atlas, or linear filtering turns small glyphs into grey mush;
- glyph bitmaps are rasterized at their native font size and placed centered in the cell; they are **not** scaled at draw time. A larger UI scale means reloading the font at a larger pixel size, not stretching the existing bitmap ([[freetype_fontconfig]]).

Mixing a texture atlas with dynamic image panes requires distinct cache tags, or an upload for one view will overwrite another view's texture region.

## 4. Texture updates

```c
/* sketch: upload one glyph cell */
SDL_Texture *atlas = SDL_CreateTexture(ren, SDL_PIXELFORMAT_RGBA32,
                                       SDL_TEXTUREACCESS_STATIC, 1024, 1024);
SDL_SetTextureBlendMode(atlas, SDL_BLENDMODE_BLEND);
SDL_SetTextureScaleMode(atlas, SDL_SCALEMODE_NEAREST);

SDL_Rect cell = { x, y, w, h };
SDL_UpdateTexture(atlas, &cell, src, pitch);   /* pitch = bytes per row */
```

`SDL_UpdateTexture()` copies a rectangle; a `NULL` rectangle uploads the whole texture. `SDL_TEXTUREACCESS_STATIC` is fine for glyphs uploaded once; `SDL_TEXTUREACCESS_STREAMING` is the access hint for per-frame content such as frames of a video or a terminal surface. The pitch is the source row stride in bytes and is not necessarily `w * 4`: a surface from `SDL_RenderReadPixels()` can have padding, so always take `surface->pitch` rather than recomputing it.

`SDL_PIXELFORMAT_RGBA32` is the platform-endian RGBA layout; on little-endian machines the bytes in memory are R, G, B, A. An alpha-only glyph rasterized by FreeType must be expanded to RGBA with white color and the coverage in the alpha channel, otherwise vertex tinting has nothing to blend against.

## 5. The frame loop

Rendering is event-driven with a deadline: wait for input up to the next frame time, drain what arrived, draw, present.

```c
/* sketch: event-driven rendering at a fixed cadence */
SDL_Event ev;
Uint64 next = SDL_GetTicks();
bool running = true;

while (running) {
	Sint32 wait = (Sint32)next - (Sint32)SDL_GetTicks();
	if (wait < 0)
		wait = 0;

	if (SDL_WaitEventTimeout(&ev, wait)) {
		do {
			if (ev.type == SDL_EVENT_QUIT)
				running = false;
			handle_event(&ev);
		} while (SDL_PollEvent(&ev));   /* drain the queue with 0 timeout */
	}

	SDL_SetRenderDrawColor(ren, 20, 20, 24, 255);
	SDL_RenderClear(ren);
	draw_scene(ren);
	SDL_RenderPresent(ren);

	next += 16;                            /* ~60 Hz */
	if (SDL_GetTicks() - next > 100)       /* fell behind: resync */
		next = SDL_GetTicks();
}
```

`SDL_WaitEventTimeout()` returns `false` when the timeout elapsed without an event, and may implicitly pump the event queue. It must be called on the video thread. Draining with `SDL_PollEvent()` after the first wait is important: waiting again inside the drain loop would delay the frame by another timeout when the queue runs empty.

When nothing changed and no animation is active, skip the draw and wait only for events; a static UI then costs no GPU work. With vsync enabled, `SDL_RenderPresent()` paces the loop by blocking until the frame can be shown — do not add a sleep on top of it.

## 6. Screenshots

`SDL_RenderReadPixels()` reads the current rendering target into a new surface. It must be called after drawing and **before** `SDL_RenderPresent()`, while the backbuffer still holds the frame:

```c
/* sketch: after draw_scene(), before SDL_RenderPresent() */
SDL_Surface *shot = SDL_RenderReadPixels(ren, NULL);   /* whole viewport */
if (shot) {
	SDL_SaveBMP(shot, "screenshot.bmp");
	SDL_DestroySurface(shot);
}
```

In SDL3 the function returns an `SDL_Surface *` that the caller destroys with `SDL_DestroySurface()`; older SDL2 code passed a raw buffer and a pitch, and that signature no longer exists. Readback is a slow operation that synchronizes with the GPU, so it belongs on an explicit user action or on the recorder's cadence, never in the normal frame path.

## 7. Recording

A screen grabber outside the application reads what the display server shows. Under a compositor that is not the application's window: an X11 grabber captures the root window's pixmap, and composited client content is not in it, so the result is a black rectangle; on Wayland there is no protocol for reading another client's surface at all. The same limitation applies to any capture path that goes through the display server.

Recording therefore happens inside the renderer:

1. at a fixed cadence (for example 30 fps), read the backbuffer with `SDL_RenderReadPixels()`;
2. convert to a byte order ffmpeg understands (`SDL_PIXELFORMAT_BGRA32`);
3. write the rows to the encoder's standard input;
4. when nothing was redrawn, send the previous frame again, so the stream stays constant-rate.

```c
#define _GNU_SOURCE
#include <fcntl.h>
#include <stdio.h>
#include <unistd.h>

/* sketch: ffmpeg as an external encoder behind a pipe */
static int spawn_encoder(const char *path, unsigned w, unsigned h)
{
	int p[2];
	if (pipe2(p, O_CLOEXEC) != 0)
		return -1;

	pid_t pid = fork();
	if (pid == 0) {
		dup2(p[0], STDIN_FILENO);
		char size[32];
		snprintf(size, sizeof size, "%ux%u", w, h);
		execlp("ffmpeg", "ffmpeg", "-hide_banner", "-loglevel", "error",
		       "-f", "rawvideo", "-pix_fmt", "bgra", "-s", size,
		       "-r", "30", "-i", "-",
		       "-c:v", "libx264", "-pix_fmt", "yuv420p", path,
		       (char *)NULL);
		_exit(127);
	}
	close(p[0]);
	return p[1];
}
```

ffmpeg is not linked: the dependency is a process and a pipe, so a build without ffmpeg installs fine and the recorder reports "encoder not found" at runtime. The write side needs the usual discipline — loop on short writes and `EINTR`, and decide what to do with `EAGAIN`: a blocking pipe write stalls the frame loop, so either record on a worker thread or accept backpressure and drop the frame cadence. Rows are written one by one because the surface pitch may exceed `width * 4`; writing the raw buffer in one call transmits padding as if it were pixels.

The alternative design — spawn a grabber on the compositor's display — is the one that produces black frames; it cannot be fixed by retrying or by changing the grab region.

## 8. Placement, properties and effects

Window placement is the compositor's decision on Wayland. `SDL_SetWindowPosition()` becomes a request that the compositor may ignore: a client has no way to know the global coordinates of its surface, and a tiled window is positioned by the layout. Code must not depend on absolute placement for hit-testing, tooltips or screenshots; use window-relative coordinates.

Per-window attributes that SDL does expose:

| Attribute | API |
|---|---|
| title | `SDL_SetWindowTitle()` |
| opacity | `SDL_SetWindowOpacity()` |
| size / fullscreen | `SDL_SetWindowSize()`, `SDL_SetWindowFullscreen()` |
| platform handles | `SDL_GetWindowProperties()` |

`SDL_GetWindowProperties()` returns a property set that carries platform-specific pointers, for example the `wl_surface` and `wl_display` of a Wayland window (`SDL_PROP_WINDOW_WAYLAND_SURFACE_POINTER`) or the X11 window number. Those handles are how a backend binds protocol extensions that SDL does not wrap.

Background blur is one of them. SDL has no blur API: blurring what is behind a window is a compositor operation, requested through `ext-background-effect-v1` or a vendor protocol such as KDE's `org_kde_kwin_blur`, bound on the same connection the window already uses. It is optional at build time and compositor-dependent at runtime ([[background_blur]]).

## 9. Failure modes

- **Window opens but nothing draws** — the clear/render/present calls are missing, or the renderer was created on a different thread.
- **Blurry text** — linear filtering on the glyph atlas, or a bitmap stretched to a scale it was not rasterized for.
- **Screenshot is black** — read after `SDL_RenderPresent()`, or capture attempted through an external grabber under a compositor.
- **Recorder output is corrupted** — pitch ignored, wrong `-pix_fmt`, or the pipe closed before the encoder flushed.
- **Frame rate doubles or halves** — a sleep added on top of vsync, or the deadline advanced without a resync after a stall.
- **Window appears in the wrong place** — `SDL_SetWindowPosition()` treated as a guarantee on Wayland.
- **Input feels laggy while recording** — synchronous readback plus a blocking pipe write inside the frame loop.
- **Blur has no effect** — the protocol is not advertised by the running compositor; the window must remain usable without it.

```mermaid
sequenceDiagram
    participant App
    participant SDL as SDL3
    participant Comp as Compositor
    App->>SDL: SDL_WaitEventTimeout(16 ms)
    SDL-->>App: input events
    App->>App: update scene state
    App->>SDL: SDL_RenderGeometry (glyph quads)
    SDL->>SDL: SDL_RenderPresent
    SDL->>Comp: commit surface
    Comp-->>SDL: configure / frame callbacks
    App->>SDL: SDL_RenderReadPixels (recorder tick)
    App->>App: write BGRA rows to encoder pipe
```

## Related

- [[input]] — the events this loop consumes before drawing
- [[freetype_fontconfig]] — glyph rasterization and cell metrics for the atlas
- [[background_blur]] — the compositor effect SDL does not expose
- [[kms]] — the direct-scanout backend behind the windowed one
- [[page_flip]] — present and flip semantics without a compositor
- [[offscreen]] — a browser pane that supplies frames for this renderer
- [[framebuffer]] — the minimal software-present path
