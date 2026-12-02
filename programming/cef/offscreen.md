---
aliases:
- CEF offscreen rendering
- windowless CEF
- CEF C API embedding
- on_paint frame bridge
tags:
  - cef
  - chromium
  - rendering
  - offscreen
  - c-api
  - cheatsheet
---

# CEF offscreen rendering: a browser without a window
> the browser paints into a buffer; the host owns the window, injects input, and copies frames

## 1. The arrangement

Chromium Embedded Framework can host a browser whose view is never attached to a native window. The whole Chromium stack still runs — network, JavaScript, layout, paint — but presentation changes: frames arrive as a pixel buffer instead of going to a surface managed by the display server.

That removes window management from the browser and puts it on the host:

- there is no native window handle, so no compositor events arrive; the host injects input, resizes, focus and visibility;
- the page arrives through a single render-handler callback (`on_paint`);
- paints happen only when the page changes, so a static page costs nothing and an animating page costs one full frame per change;
- coordinates, sizes and frame rate are the host's responsibility, not the display server's.

The host's obligations are narrow: pump CEF's message loop on one thread, copy frames, forward input. Most embedding failures are a violation of one of those three, and they are detailed in [[lifecycle]].

## 2. Headers from source, binary from the distribution

The C API is header-only glue over the shared library. Headers live under `include/capi/` (per-interface headers such as `cef_app_capi.h`, `cef_client_capi.h`, `cef_browser_capi.h`) and the shared type definitions under `include/internal/`. The binary (`libcef.so` plus its resource and locale directories) is a separate download that must match the header revision.

Two build styles are possible:

- **link at build time** — add the include directory, link `libcef.so`, call the entry points directly;
- **load at runtime** — `dlopen` the library and resolve each entry point into a typed function pointer, so the application still starts when no browser distribution is installed.

```c
/* sketch: runtime loading, one entry point shown */
static void *cef_lib;

static int cef_load(void)
{
	cef_lib = dlopen("libcef.so", RTLD_NOW | RTLD_LOCAL);
	if (!cef_lib)
		return -1;              /* report dlerror(), disable browser panes */
	/* dlsym every entry point into a typed pointer; on any miss,
	   dlclose and report which symbol is missing */
	return 0;
}
```

A header that declares `int cef_initialize(...)` cannot be used as-is with `dlsym`; declare one function-pointer typedef per entry point and keep them in a table. The first call after loading must be `cef_api_hash()` — see [[lifecycle]] for why the version constant has to match the binary's build guards.

## 3. `cef_execute_process` first

Linux CEF runs as a multi-process tree: the host process becomes the browser process, and child processes are *re-executions of the host binary* with extra command-line arguments. Every process, including the children, executes the same `main()` from the start, so the first CEF call decides which role the process plays:

```c
/* sketch: process split, before any host initialization */
int main(int argc, char **argv)
{
	cef_main_args_t args = { .argc = argc, .argv = argv };

	if (cef_load() != 0 || cef_check_api_hash() != 0)
		return 1;

	int code = cef_execute_process(&args, app, NULL);
	if (code >= 0)
		_exit(code);            /* this process is a CEF subprocess */

	/* browser process: continue with the host's own setup */
}
```

Rules that matter:

- `cef_execute_process` is the very first CEF call; it must not depend on settings or on the host's own initialized state.
- a non-negative return means "this process was a subprocess and has finished"; `-1` means "this is the browser process, keep going".
- exit with `_exit()`, not `return` — a return unwinds C frames that a fork can invalidate ([[lifecycle]], stack guard).
- the subprocess branch must not `dlclose` the library and should set `PR_SET_PDEATHSIG` so it cannot outlive the host.

## 4. Application and client objects

CEF asks the host for handlers through two small C structs. Both are built by the embedder, start with a reference-counted base, and answer `get_*` callbacks by returning pointers to statically built handler structs (or `NULL` for "use the default").

| Object | Interface | What the host implements with it |
|---|---|---|
| application | `cef_app_t` | `on_before_command_line_parse` to append switches; optional resource hooks |
| client | `cef_client_t` | returns the render, life-span, display and load handlers |
| render | `cef_render_handler_t` | view rect, `on_paint`, cursor changes, popups |
| life span | `cef_life_span_handler_t` | `on_after_created`, `on_before_close`, `on_before_popup` |
| display | `cef_display_handler_t` | address, title and status changes |
| load | `cef_load_handler_t` | load start, end, error, loading state |

Each struct begins with `cef_base_ref_counted_t`, so construction is: allocate, `memset` to zero, fill `base.size`, then assign callback pointers. Handler objects live as long as the client; the client lives as long as the browser. Returning `NULL` from every unused `get_*` is the correct implementation, not laziness.

The application object is also where the command line is adjusted (section 8), because that hook runs before Chromium parses its own switches.

## 5. The windowless paint path

The render handler receives finished frames:

```c
void (CEF_CALLBACK *on_paint)(cef_render_handler_t *self,
                              cef_browser_t *browser,
                              cef_paint_element_type_t type,
                              size_t dirty_rect_count,
                              const cef_rect_t *dirty_rects,
                              const void *buffer, int width, int height);
```

Facts to build on:

- `type` is `PET_VIEW` for the page and `PET_POPUP` for in-page popups; both share the handler.
- the buffer is 32-bit, top-down, four bytes per pixel, and its channel order is BGRA;
- alpha handling depends on the distribution's build: a semi-transparent test page on a known background is the only reliable way to tell whether the buffer is premultiplied. The host must composite with the same convention, or text edges darken (premultiplied data treated as straight) or glow (the reverse);
- `dirty_rects` describes what changed, but the buffer is always the full view. A host that ignores dirty rects copies the whole frame and stays correct; a host that honors them must keep the previous full frame and upload only those regions.

The callback runs on the CEF UI thread, so it does the minimum: copy into a bridge buffer under a lock and mark the pane dirty. Swizzling and texture upload happen on the host's render thread.

```c
/* sketch: the paint callback copies, the main loop converts */
static void CEF_CALLBACK on_paint(cef_render_handler_t *self,
                                  cef_browser_t *browser,
                                  cef_paint_element_type_t type,
                                  size_t nrects, const cef_rect_t *rects,
                                  const void *buffer, int w, int h)
{
	(void)self; (void)browser; (void)nrects; (void)rects;

	struct pane *p = pane_for(type);        /* PET_VIEW or PET_POPUP */
	size_t n = (size_t)w * (size_t)h * 4;

	pthread_mutex_lock(&p->lock);
	if (!p->pixels || p->w != w || p->h != h) {
		free(p->pixels);
		p->pixels = malloc(n);
		p->w = w;
		p->h = h;
		p->generation++;
	}
	memcpy(p->pixels, buffer, n);
	p->dirty = 1;
	pthread_mutex_unlock(&p->lock);
}
```

The conversion on the host thread is a single pass that swaps red and blue in place:

```c
/* main thread: BGRA to RGBA on a changed frame */
static void swizzle_rgba(uint8_t *pix, size_t pixels)
{
	for (size_t i = 0; i < pixels; i++, pix += 4) {
		uint8_t b = pix[0];
		pix[0] = pix[2];
		pix[2] = b;
	}
}
```

Cost model: a static page produces no paints at all; a changing page costs one full-frame `memcpy` on the UI thread, one swizzle pass and one texture upload. That is acceptable for a pane-sized view and becomes the limiting factor for full-screen animation — which is the argument for honoring dirty rects later, not for skipping the copy now.

## 6. Input injection

There is no widget to deliver events to. The host calls methods on `cef_browser_host_t`, obtained from `cef_browser_t::get_host()`:

| Method | Arguments that matter |
|---|---|
| `send_mouse_click_event` | `cef_mouse_event_t`, `MBT_LEFT`/`MBT_MIDDLE`/`MBT_RIGHT`, `mouse_up`, `click_count` |
| `send_mouse_move_event` | `cef_mouse_event_t`, `mouse_leave` |
| `send_mouse_wheel_event` | `cef_mouse_event_t`, `delta_x`, `delta_y` |
| `send_key_event` | `cef_key_event_t` |
| `set_focus` | focus flag |
| `load_url` | target URL (section 7) |

Coordinates are view pixels with the origin at the top-left of the browser view, in the coordinate space the browser reports through `get_screen_info`. If the pane rect is in host pixels and the browser runs at a device scale factor other than 1, the host must divide by that scale, or clicks land offset by the scale ratio.

Key events carry several parallel descriptions and the browser uses different ones for different purposes:

- `windows_key_code` — the logical key (`VK_*` constants), used for shortcuts;
- `native_key_code` — the hardware code, when the host has one;
- `character` — the UTF-16 code unit for text input, valid only on `KEYEVENT_CHAR`;
- `modifiers` — `EVENTFLAG_SHIFT_DOWN`, `EVENTFLAG_CONTROL_DOWN`, `EVENTFLAG_ALT_DOWN` and friends.

The reliable sequence for a printable key is a raw key down, a char event carrying the text, then a key up on release. Sending only the char event breaks shortcuts; sending only raw key downs breaks text fields. A host that already has keysyms from a keymap layer ([[xkbcommon]]) should use them for `character` rather than guessing from the keycode ([[libinput]]).

```c
/* sketch: click and wheel */
cef_mouse_event_t ev = { .x = x, .y = y, .modifiers = mods };
host->send_mouse_click_event(host, &ev, MBT_LEFT, 0, 1);   /* press */
host->send_mouse_click_event(host, &ev, MBT_LEFT, 1, 1);   /* release */

cef_mouse_event_t whe = { .x = x, .y = y, .modifiers = mods };
host->send_mouse_wheel_event(host, &whe, 0, -120);         /* one notch up */
```

All of these are UI-thread calls. Calling them from the host's main thread is a violation even when it appears to work ([[lifecycle]]).

## 7. Asynchronous creation and navigation

Browser creation is asynchronous by design:

```c
/* sketch: windowless browser creation, no parent window */
cef_window_info_t wi;
memset(&wi, 0, sizeof wi);
wi.size = sizeof wi;
wi.windowless_rendering_enabled = 1;

cef_browser_settings_t bs;
memset(&bs, 0, sizeof bs);
bs.size = sizeof bs;
bs.windowless_frame_rate = 30;

cef_browser_host_create_browser(&wi, client, &url, &bs, NULL, NULL);
```

The call returns immediately; the `cef_browser_t` arrives later in `on_after_created`. The synchronous variant (`cef_browser_host_create_browser_sync`) blocks until the browser exists and can block indefinitely if the browser process is unhealthy, which turns a slow start into a frozen application — asynchronous creation is the safe default.

Navigation and state callbacks the host normally consumes:

| Callback | Use |
|---|---|
| `on_address_change` | update the address field; fires on fragment changes too, so compare before acting |
| `on_title_change` | pane title |
| `on_status_message` | hover status text; empty string means clear |
| `on_load_start` / `on_load_end` | progress, enable reload/stop |
| `on_load_error` | show the error instead of a blank pane |
| `on_loading_state_change` | spinner |

`load_url` on the host navigates the main frame. Back/forward and reload are host methods as well; the host should reflect their availability in the UI rather than track history itself.

## 8. Settings and command-line switches

Initialization settings are read once, at `cef_initialize`, and are not reloadable: changing one means restarting the browser process.

| Setting | Effect |
|---|---|
| `no_sandbox` | disables the Chromium sandbox; required when the sandbox helper cannot run, at the cost of process isolation |
| `windowless_rendering_enabled` | enables offscreen painting; must be set when no window exists |
| `cache_path` | disk cache directory; empty means in-memory |
| `user_agent` | overrides the user agent for every request |
| `log_severity` | `LOGSEVERITY_*` filter for the library's own log |
| `background_color` | ARGB clear color visible before the first paint and behind transparent content |
| `browser_subprocess_path` | helper executable when the host binary cannot be re-executed |
| `multi_threaded_message_loop` | leave `0` when the host pumps the loop itself |

Switches are a different mechanism: they are Chromium's own flags, appended before the browser process parses its command line.

| Switch | Purpose |
|---|---|
| `ozone-platform=headless` | no display server is assumed; avoids the Wayland/X11 path inside Chromium |
| `disable-gpu` | software rendering; the GPU process is the least stable part of an embedded stack |
| `disable-gpu-compositing` | keeps compositing off the GPU while other GPU features stay configurable |
| `disable-features=WebContentsForceDark,AutoDarkMode` | page colors stay as authored; forced dark inverts backgrounds and breaks host themes |
| `proxy-server=host:port` | routes all traffic through a proxy |

```c
/* sketch: append switches before browser start */
cef_command_line_t *cl = cef_command_line_get_global();
cef_string_t name = {0}, value = {0};

cef_string_from_utf8("ozone-platform", 14, &name);
cef_string_from_utf8("headless", 8, &value);
cl->append_switch(cl, &name, &value);
```

`cef_string_from_utf8` copies into the `cef_string_t`; release each string with `cef_string_clear` after use. Switches appended in `on_before_command_line_parse` apply to the process being initialized; switches needed by *every* child must be appended there too, because children re-run the same hook.

## 9. Frame production

```mermaid
flowchart LR
  nav["navigation or page change"] --> commit["renderer commits a frame"]
  commit --> paint["on_paint on the CEF UI thread"]
  paint --> copy["memcpy into the bridge buffer"]
  copy --> swz["BGRA to RGBA swizzle"]
  swz --> view["pane RGBA buffer"]
  view --> tex["texture upload"]
  tex --> scan["compositor"]
  idle["page unchanged"] -.-> nothing["no paint, no copy"]
```

The pipeline has a fixed shape: Chromium decides when a frame exists, the render handler copies it, and the host converts and uploads it. Nothing in the host can request a paint, so any animation the host drives (a blinking cursor over the page, a scrolling container) must either live outside the browser pane or be driven by page content.

## 10. Failure modes

- **Blank pane forever** — windowless rendering not enabled, no navigation issued, or the render handler never returned a view rect, so the browser believes the view is zero-sized.
- **Red and blue swapped** — BGRA treated as RGBA. Check with a page of pure red and pure blue before trusting any theme.
- **Dark halos around text** — premultiplied alpha composited as straight, or the reverse; the convention must match the binary.
- **Frozen page after the first frame** — the full-frame copy was replaced by dirty-rect uploads without keeping the previous frame.
- **Clicks offset** — host pixels sent without dividing by the device scale factor, or popup coordinates sent to the view.
- **Typing does nothing** — only raw key downs sent; text fields need `KEYEVENT_CHAR` with the character.
- **Application appears hung at startup** — synchronous browser creation on a browser process that is still starting.
- **Crash inside `libcef`** — header revision and binary do not match; check `cef_api_hash` first ([[lifecycle]]).
- **Wrong colors in dark environments** — forced dark mode inverted the page; turn it off with `disable-features` instead of restyling content.

## Related

- [[lifecycle]] — the thread, ownership and shutdown rules this note depends on
- [[xkbcommon]] — keysyms and text for injected key events
- [[libinput]] — raw pointer and keyboard events to forward into the browser
- [[rendering]] — texture uploads and the compositor this pane feeds
- [[framebuffer]] — the opposite extreme: a host that owns scanout directly
