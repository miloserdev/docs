---
aliases:
- PNG and JPEG decoding
- libpng simplified API
- libjpeg decompression
- image panes
tags:
  - images
  - libpng
  - libjpeg
  - decoding
  - rgba
  - cheatsheet
---

# Image decoding: PNG and JPEG into RGBA, uploaded once per change
> decode to one pixel format, present under a stable tag, and let the renderer cache the texture

## 1. The contract

An image viewer needs very little from a decoder: dimensions, and 8-bit RGBA pixels in a known row order. Everything else — palette expansion, 16-bit depth, grayscale, chroma subsampling — is the decoder's problem, because the host standardizes on one format:

- **RGBA8**, four bytes per pixel, top-down rows;
- no row padding: stride is `width * 4` (decoders are allowed to pad, so the stride must be carried explicitly, not assumed);
- straight (non-premultiplied) alpha, matching what the compositor expects for still images;
- sRGB-encoded values, because the screen is sRGB.

A pane that accepts any other format pushes the conversion into the renderer, where it is repeated for every upload and every backend.

## 2. Choosing the decoder

Sniff the container from the first bytes rather than the file extension: a `.png` that is really a JPEG is common, and users rename files.

| File | Signature |
|---|---|
| PNG | `89 50 4E 47 0D 0A 1A 0A` |
| JPEG | `FF D8 FF` |

`png_sig_cmp()` performs the PNG check without allocating a decoder. JPEG has no standard signature check API; the three-byte prefix plus a successful `jpeg_read_header` is the test.

Both libraries are optional dependencies: a build without libpng still decodes JPEG and vice versa, and a build with neither simply has no image panes. That is a compile-time decision, not a runtime error dialog.

## 3. PNG with the simplified API

libpng's simplified API (`png_image`) reads a whole file into memory and converts to a requested output format in one call. It replaces the setjmp-based long form for the common case.

```c
#include <png.h>

/* sketch: decode any PNG into RGBA8 */
static int decode_png(const char *path, struct image *out)
{
	png_image img;
	memset(&img, 0, sizeof img);
	img.version = PNG_IMAGE_VERSION;

	if (!png_image_begin_read_from_file(&img, path))
		return -1;                       /* bad signature or header; img.message has the reason */

	if (img.width == 0 || img.height == 0 ||
	    img.width > IMAGE_MAX_SIDE || img.height > IMAGE_MAX_SIDE) {
		png_image_free(&img);
		return -1;                       /* reject before allocating */
	}

	img.format = PNG_FORMAT_RGBA;        /* set after begin_read */

	uint8_t *pixels = malloc(PNG_IMAGE_SIZE(img));
	if (!pixels) {
		png_image_free(&img);
		return -1;
	}

	if (!png_image_finish_read(&img, NULL, pixels, 0, NULL)) {
		free(pixels);
		png_image_free(&img);
		return -1;                       /* truncated or corrupt data */
	}

	out->w = (int)img.width;
	out->h = (int)img.height;
	out->stride = (int)img.width * 4;
	out->pixels = pixels;
	png_image_free(&img);                /* frees the decoder, not `pixels` */
	return 0;
}
```

- `PNG_IMAGE_SIZE(img)` is the byte count for the requested format; with `PNG_FORMAT_RGBA` it is `width * height * 4`.
- the background argument `NULL` means "do not composite"; alpha survives. Passing a color composites partially transparent pixels against it, which is the opposite of what a viewer showing a checkerboard wants.
- the simplified API delivers 8-bit sRGB by default and converts palette, grayscale and 16-bit inputs; do not apply a second gamma correction.
- `img.message` is a fixed-size text buffer that `png_image_free` invalidates — copy it out if the error is shown later.
- `png_image_free` must be called on both success and failure; it releases any partially allocated decoder state.

## 4. JPEG with libjpeg

The classic API is incremental and has one property that cannot be ignored: the default error manager calls `exit()` on a fatal error. A corrupt download would silently terminate the application.

```c
#include <setjmp.h>
#include <stdio.h>
#include <jpeglib.h>

struct jpeg_err {
	struct jpeg_error_mgr pub;
	jmp_buf jump;
};

static void on_jpeg_error(j_common_ptr cinfo)
{
	struct jpeg_err *err = (struct jpeg_err *)cinfo->err;
	longjmp(err->jump, 1);               /* default handler exits the process */
}

/* sketch: decode a whole JPEG into RGBA8 */
static int decode_jpeg(FILE *fp, struct image *out)
{
	struct jpeg_decompress_struct cinfo;
	struct jpeg_err err;
	uint8_t *pixels = NULL;

	memset(&cinfo, 0, sizeof cinfo);
	cinfo.err = jpeg_std_error(&err.pub);
	err.pub.error_exit = on_jpeg_error;

	if (setjmp(err.jump)) {
		jpeg_destroy_decompress(&cinfo);
		free(pixels);
		return -1;
	}

	jpeg_create_decompress(&cinfo);
	jpeg_stdio_src(&cinfo, fp);
	jpeg_read_header(&cinfo, TRUE);

	cinfo.out_color_space = JCS_EXT_RGBA;   /* libjpeg-turbo; see below */
	jpeg_start_decompress(&cinfo);

	size_t stride = (size_t)cinfo.output_width * cinfo.output_components;
	pixels = malloc(stride * cinfo.output_height);
	if (!pixels) {
		jpeg_destroy_decompress(&cinfo);
		return -1;
	}

	while (cinfo.output_scanline < cinfo.output_height) {
		JSAMPROW row = pixels + (size_t)cinfo.output_scanline * stride;
		jpeg_read_scanlines(&cinfo, &row, 1);
	}

	out->w = (int)cinfo.output_width;
	out->h = (int)cinfo.output_height;
	out->stride = (int)stride;
	out->pixels = pixels;

	jpeg_finish_decompress(&cinfo);
	jpeg_destroy_decompress(&cinfo);
	return 0;
}
```

- `JCS_EXT_RGBA` is a libjpeg-turbo extension (`JCS_EXT_RGBX` and friends are too). With a stock libjpeg, request `JCS_RGB` and append a 255 alpha byte per pixel while copying.
- JPEG has no alpha channel. After decoding, alpha must be set to 255; a buffer allocated with `malloc` is not zeroed, and a straight-alpha compositor will treat garbage as transparency.
- `cinfo.output_components` is 4 with `JCS_EXT_RGBA` and 3 with `JCS_RGB`; the stride follows from it, not from an assumption.
- progressive JPEGs need no special handling in the default (non-buffered) mode: `jpeg_start_decompress` consumes all scans before scanline output begins. Buffered mode is only for multi-pass rendering.
- `decode_jpeg` must be re-entrant per image: `cinfo` is a large stack object, so run it off the UI thread for full-size photos.
- EXIF orientation is not applied by libjpeg. A portrait photo stored sideways decodes sideways; honor the orientation tag separately if the viewer rotates.

For images already in memory (a network response, an embedded resource), `jpeg_mem_src(&cinfo, buf, len)` replaces `jpeg_stdio_src`; libpng has `png_image_begin_read_from_memory` with the same signature shape.

## 5. Normalizing

Two conversions happen at most once, ideally in the decoder path:

- **channel order** — `PNG_FORMAT_RGBA` and `JCS_EXT_RGBA` both yield R,G,B,A in memory. Anything else (BGRA from a browser frame, BGR from a 24-bit framebuffer) is converted here, not in the renderer.
- **alpha convention** — images are straight alpha; a browser's offscreen buffer is premultiplied and stays in its own path ([[offscreen]]). Mixing the two conventions in one texture cache produces dark edges on text and glowing edges on photos.

A decode failure returns no partial image. Either the buffer is complete or the pane shows a placeholder; a half-decoded image with the tail uninitialized is a crash waiting in the upload path.

## 6. Presenting under a stable tag

The scene graph has an image command: destination rectangle plus a texture reference. The texture reference is a host-chosen **tag** plus a **generation**, not a pointer:

```c
/* sketch: publish a decoded image to the scene */
scene_image(pane, /*tag=*/pane->id, /*generation=*/pane->generation,
            img.w, img.h, img.pixels, img.stride);
```

- the tag is the pane's stable identity, so replacing the image in the same pane updates the existing texture instead of creating a new one;
- the generation increments on every successful decode; the backend compares `(tag, generation, size)` and skips the upload when nothing changed;
- tags are global and unnamespaced: an image pane and a browser frame must not share a tag, or each will show the other's pixels intermittently (see [[lifecycle]]);
- the decoded buffer can be released after upload unless the pane needs rescaling or re-layout at another size.

## 7. Cost

The whole path is: read file, decode, copy into the scene buffer, upload one texture, present. Decoding dominates for photographs; the upload dominates for large images displayed small if the image is re-uploaded every frame.

Rules that keep it cheap:

- upload on change, not per frame — the generation counter makes this automatic;
- cap dimensions before allocating (the decoder's header parse reports size first);
- decode off the UI thread and present the result on the next frame, so a slow file does not stall input;
- for thumbnails, downscale once after decode and cache the reduced texture; do not let the renderer downscale on every present unless it has a mipmap chain;
- keep the decoded buffer only if the pane may be re-laid out at another size; otherwise free it after the upload.

Measure before optimizing: a 4000x3000 photo costs tens of milliseconds to decode and a few milliseconds to upload, while a 2000x2000 PNG of flat colors can cost more to decode than to draw. The generation counter tells you whether an upload happened; the decoder's wall time tells you where to spend effort. Neither number is worth guessing.

```mermaid
flowchart LR
  file["file bytes"] --> sniff{"signature"}
  sniff -- PNG --> png["png_image decode"]
  sniff -- JPEG --> jpg["libjpeg decompress"]
  png --> rgba["RGBA8 buffer"]
  jpg --> rgba
  rgba --> cmd["scene image command (tag, generation)"]
  cmd --> cache{"tag and generation cached?"}
  cache -- yes --> reuse["reuse texture"]
  cache -- no --> upload["texture upload"]
  reuse --> screen["screen"]
  upload --> screen
```

## 8. Failure modes

- **Application exits on a bad file** — libjpeg's default error handler; install `error_exit` and longjmp.
- **Image shown with garbage transparency** — JPEG buffer treated as RGBA without setting alpha to 255.
- **Black or washed-out image** — double gamma correction, or 16-bit PNG data interpreted as 8-bit.
- **Memory spike and OOM** — dimensions trusted before allocation; check the header size against a limit and against `SIZE_MAX / 4`.
- **Truncated image displayed** — `finish_read` failure ignored, or a short JPEG scanline loop accepted. A truncated file must produce the placeholder, not a partial picture.
- **Image appears one frame late, or flickers** — the generation changed twice in one frame, or the upload used the tag but not the generation.
- **Another pane's pixels** — tag collision with a browser frame or another image pane.
- **Stretched or skewed image** — stride assumed to be `width * 4`; decoders may pad rows.
- **Rotated sideways** — EXIF orientation ignored.

## 9. Color and alpha notes

- PNG can carry an embedded ICC profile. The simplified API converts to sRGB and ignores the profile beyond that; a viewer that cares about color-managed output needs the full API and a CMS, which is out of scope for a terminal image pane.
- grayscale PNGs expand to R=G=B; no manual conversion is needed.
- palette PNGs with a `tRNS` chunk become per-pixel alpha in the simplified API's RGBA output.
- JPEG chroma subsampling and quantization show as color fringing on sharp edges; that is the format, not the decoder. Downscaling after decode (rather than decoding at a reduced size) is what makes a thumbnail look clean.
- If the compositor expects premultiplied alpha, premultiply once at upload and mark the texture as premultiplied; converting per present is a per-pixel pass over the whole image.

## Related

- [[giflib]] — the animated sibling: the same RGBA canvas and tag discipline, plus timing
- [[offscreen]] — frames from an embedded browser, the other producer of textures
- [[rendering]] — the scene command and texture cache this note feeds
- [[framebuffer]] — a backend that converts to its own pixel format on every present
- [[freetype_fontconfig]] — glyph uploads share the same cache and tag rules
