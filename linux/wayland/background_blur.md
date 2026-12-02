---
aliases:
- Wayland background blur
- ext-background-effect-v1
- org_kde_kwin_blur
- compositor blur
tags:
  - linux
  - wayland
  - compositor
  - kde
  - graphics
  - cheatsheet
---

# Wayland background blur: protocol extensions behind a window
> the compositor owns the pixels behind your surface; a protocol extension lets you ask it to blur them

## 1. Why blur is a compositor feature

On Wayland the client renders its own surface, and the compositor composites it with everything else. There is no API to read or modify the pixels behind a window: the client cannot blur the desktop itself. Instead, the client asks the compositor to apply a background effect to a region of its surface.

Two protocol families exist:

- **`ext-background-effect-v1`** — the standardized extension for background effects (blur and similar) exposed by compositors that implement it.
- **`org_kde_kwin_blur`** — KDE's older extension, still used by KWin.

Both are optional at compile time and compositor-dependent at runtime. If the global is not advertised, the client must continue without blur; the window remains usable.

## 2. Protocol objects and binding

Wayland extensions are not part of `wayland-client` core. Their XML is processed by `wayland-scanner` at build time to generate a header and a private code file:

```cmake
wayland-scanner client-header \
  protocol/ext-background-effect-v1.xml \
  generated/ext-background-effect-v1-client-protocol.h
wayland-scanner private-code \
  protocol/ext-background-effect-v1.xml \
  generated/ext-background-effect-v1-protocol.c
```

At runtime the client binds the global from the registry:

```c
struct wl_registry *registry = wl_display_get_registry(display);
/* on global: interface == ext_background_effect_manager_v1_interface */
struct ext_background_effect_manager_v1 *mgr =
	wl_registry_bind(registry, name,
	                 &ext_background_effect_manager_v1_interface, 1);
```

The version in `wl_registry_bind()` must not exceed the version advertised by the compositor; request the minimum that provides the calls you need.

## 3. Getting the surface from SDL

A windowed backend usually does not own the Wayland connection. SDL3 creates the `wl_display` and `wl_surface` and exposes them as window properties; the backend binds the extension on that connection and attaches the effect to that surface.

```c
struct wl_display *display = SDL_GetPointerProperty(
	window, SDL_PROP_WINDOW_WAYLAND_DISPLAY_POINTER, NULL);
struct wl_surface *surface = SDL_GetPointerProperty(
	window, SDL_PROP_WINDOW_WAYLAND_SURFACE_POINTER, NULL);
```

The property names are backend-specific: check `SDL_GetCurrentVideoDriver()` first and treat a missing pointer as "not on Wayland". Do not create a second connection for the same window; the effect must be attached to the surface the compositor knows.

## 4. Requesting blur

Both extensions follow the same shape: create a per-surface effect object, describe a region, commit the effect.

For `ext-background-effect-v1`:

```c
struct ext_background_effect_surface_v1 *effect =
	ext_background_effect_manager_v1_get_background_effect(mgr, surface);

struct wl_region *region = wl_compositor_create_region(compositor);
wl_region_add(region, 0, 0, width, height);
ext_background_effect_surface_v1_set_blur_region(effect, region);
wl_region_destroy(region);

wl_surface_commit(surface);
```

For `org_kde_kwin_blur`:

```c
struct org_kde_kwin_blur *blur =
	org_kde_kwin_blur_manager_create(blur_manager, surface);
org_kde_kwin_blur_set_region(blur, region);
org_kde_kwin_blur_commit(blur);
```

The region is in **surface-local coordinates** and may be a rounded rectangle or a set of rectangles. Updating the region requires destroying and recreating it or using the protocol's setter again; it is not a property that follows resizes automatically.

```mermaid
sequenceDiagram
  participant app
  participant SDL
  participant display as wl_display
  participant comp as compositor
  SDL-->>app: wl_display + wl_surface
  app->>display: wl_display_get_registry
  display-->>app: globals (ext-background-effect / kde blur)
  app->>comp: bind manager
  app->>comp: create effect for surface
  app->>comp: set region
  app->>comp: commit surface
  comp-->>app: blurred backdrop
```

## 5. Transparency and stacking

Blur is visible only where the surface is translucent. A fully opaque window hides the effect; the client must render its own content with an alpha channel and let the compositor blend the blurred backdrop underneath. Window opacity and blur are separate properties.

The effect applies behind the surface, not to the window content. If the UI expects a frosted panel, the panel background must be semi-transparent; the protocol only controls the backdrop treatment.

## 6. Portability and failure modes

- **Global not advertised** — the compositor does not implement the extension. Disable the feature; never fail startup.
- **Compile-time optional** — guard the code with `HAVE_EXT_BACKGROUND_EFFECT` / `HAVE_KDE_BLUR`; missing headers must not break the build.
- **Compositor ignores the request** — the protocol is advisory; the result depends on the compositor's configuration and the user's settings.
- **Blur region wrong after resize** — the region is in surface-local pixels; recompute it when the surface size changes.
- **Blur visible but nothing behind it** — the surface is opaque, or the window is not stacked over other content.
- **Wayland-only assumptions** — on X11 there is no equivalent; feature-detect the video driver and keep the fallback path.

## 7. Minimal bind and apply

```c
/* sketch: called after the registry roundtrip, when the globals are known */
static void apply_blur(struct wl_display *display,
                       struct wl_surface *surface,
                       struct ext_background_effect_manager_v1 *mgr,
                       struct wl_compositor *comp,
                       int width, int height)
{
	struct wl_region *region = wl_compositor_create_region(comp);
	wl_region_add(region, 0, 0, width, height);

	struct ext_background_effect_surface_v1 *effect =
		ext_background_effect_manager_v1_get_background_effect(mgr, surface);
	ext_background_effect_surface_v1_set_blur_region(effect, region);

	wl_region_destroy(region);
	wl_surface_commit(surface);
	wl_display_flush(display);
}
```

## Related

- [[kms]] — the kernel display path under a Wayland compositor
- [[libinput]] — input reaches the client through the compositor, not directly
- [[framebuffer]] — the console fallback when no compositor is running
