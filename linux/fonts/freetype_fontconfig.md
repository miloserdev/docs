---
aliases:
- FreeType
- fontconfig
- font matching and rasterization
- glyph atlas
tags:
  - linux
  - fonts
  - freetype
  - fontconfig
  - rendering
  - cheatsheet
---

# FreeType and fontconfig: from a family name to pixels
> fontconfig finds a file, FreeType rasterizes a glyph, and the renderer must agree with both about the cell

## 1. Two libraries, two jobs

- **fontconfig** resolves a request — family, style, weight, size, language — to a font file and face index. It also handles substitution and fallback when the requested font is missing.
- **FreeType** loads that file, rasterizes glyphs into bitmaps, and reports the metrics needed to lay them out.

Neither library draws to the screen. The renderer — a texture atlas in a windowed backend, a blit in a framebuffer backend — consumes the bitmaps and positions them.

## 2. Matching a font with fontconfig

```c
#include <fontconfig/fontconfig.h>

FcPattern *pat = FcNameParse((const FcChar8 *)"monospace:weight=regular:size=14");
FcConfigSubstitute(NULL, pat, FcMatchPattern);
FcDefaultSubstitute(pat);

FcResult result;
FcPattern *match = FcFontMatch(NULL, pat, &result);
FcChar8 *file = NULL;
int index = 0;
FcPatternGetString(match, FC_FILE, 0, &file);
FcPatternGetInteger(match, FC_INDEX, 0, &index);
```

- `FC_FILE` + `FC_INDEX` identify the face inside a font collection (`.ttc`).
- `FC_WEIGHT` uses the CSS-style 100–900 scale.
- `FcFontMatch()` always returns a best effort; check `FcPatternGetString(FC_FAMILY)` to see what was actually chosen.
- A fallback list is a sequence of patterns: try each until one covers the code point.

Fontconfig reads system configuration and caches; a missing or stale cache shows up as slow startup or a surprising font choice, not as an error.

## 3. Loading and rasterizing with FreeType

```c
#include <ft2build.h>
#include FT_FREETYPE_H

FT_Library lib;
FT_Face face;
FT_Init_FreeType(&lib);
FT_New_Face(lib, (const char *)file, index, &face);
FT_Set_Pixel_Sizes(face, 0, pixel_height);

FT_Load_Char(face, codepoint, FT_LOAD_RENDER);
FT_GlyphSlot g = face->glyph;

/* g->bitmap: 8-bit alpha coverage, g->bitmap_left/top, g->bitmap.rows/width */
/* g->advance.x / g->advance.y: 26.6 fixed point */
```

- `FT_LOAD_RENDER` rasterizes immediately into `g->bitmap` with the current size.
- `FT_LOAD_TARGET_LIGHT`/`MONO`/`LCD` trade shaping quality for speed; hinting mode matters for small text.
- `g->bitmap.pitch` is the row stride of the glyph bitmap; it can be larger than `width`.
- The glyph is 8-bit alpha unless a color/mono format is requested; a renderer converts it to its texture format.

## 4. Cell metrics and the monospace grid

A terminal grid needs one cell size for every glyph:

- **`cell_w`** — the advance of a representative character in the monospace face (or the maximum advance if the face lies);
- **`cell_h`** — the line height derived from the face's ascender and descender (or a configured line spacing);
- **baseline** — where the glyph origin sits inside the cell.

```c
int cell_w = (int)(face->size->metrics.max_advance >> 6);
int cell_h = (int)((face->size->metrics.ascender -
                    face->size->metrics.descender) >> 6);
int ascent = (int)(face->size->metrics.ascender >> 6);
```

FreeType metrics are in 26.6 fixed point; shift by 6 to get pixels. The face's `max_advance` may include wide glyphs; for a monospace face the advance of a normal character is the reliable cell width.

Glyphs are drawn at their native size and centered inside the measured cell. A renderer that scales the glyph box instead of the cell gets blurred text and broken alignment; a UI scale change reloads fonts at a new pixel size rather than transforming existing bitmaps.

```mermaid
flowchart LR
  req["family, weight, size"] --> fc["fontconfig match"]
  fc --> file["file + face index"]
  file --> ft["FreeType load"]
  ft --> raster["rasterized glyph bitmap"]
  raster --> cache["glyph cache / atlas"]
  cache --> grid["cell grid"]
  grid --> screen["screen"]
```

## 5. Glyph cache

Rasterization is expensive; every renderer caches glyphs:

- **key** — code point, style (regular/bold/italic), pixel size, and subpixel/hinting mode;
- **value** — bitmap, bearing, advance;
- **storage** — a texture atlas in a GPU backend, a small bitmap cache in a software backend.

The cache must be invalidated when the font size or face changes. In a texture atlas, each glyph needs a disjoint region; reusing a tag for two different images is a classic source of stale frames.

## 6. Fallback and coverage

A single font rarely covers everything. Terminal output includes box-drawing characters, block elements, arrows, symbols and emoji. The renderer needs a fallback chain:

1. the primary monospace face;
2. a symbol/box-drawing face;
3. a last-resort face with broad coverage (Unifont is a common choice in consoles).

A fallback font with a different advance breaks a fixed grid unless the renderer either accepts the wider cell or substitutes a replacement glyph. Measure the fallback's advance at load time; do not assume it matches the primary face.

## 7. Failure modes

- **Text misaligned** — `cell_w` came from a proportional face, or the fallback's advance differs from the primary's.
- **Blurry text** — glyphs were rasterized at one size and scaled at draw time. Rasterize at the pixel size actually used.
- **Wrong font silently chosen** — no check of the matched family; `FcFontMatch()` substituted something.
- **Missing glyphs (tofu)** — no fallback chain, or the code point is outside every loaded face.
- **Garbage or skewed glyphs** — the bitmap pitch was ignored; rows are `pitch`, not `width`.
- **High-DPI blur** — the framebuffer or texture uses a different scale than the rasterized size.
- **Slow startup** — fontconfig cache is cold or the face is reopened per glyph instead of cached.

## 8. Minimal font load

```c
/* sketch: match a monospace face and measure one cell */
FcPattern *pat = FcNameParse((const FcChar8 *)"monospace:size=14");
FcConfigSubstitute(NULL, pat, FcMatchPattern);
FcDefaultSubstitute(pat);

FcResult res;
FcPattern *match = FcFontMatch(NULL, pat, &res);
FcChar8 *file;
int index = 0;
FcPatternGetString(match, FC_FILE, 0, &file);
FcPatternGetInteger(match, FC_INDEX, 0, &index);

FT_Library lib;
FT_Face face;
FT_Init_FreeType(&lib);
FT_New_Face(lib, (const char *)file, index, &face);
FT_Set_Pixel_Sizes(face, 0, 14);

FT_UInt glyph = FT_Get_Char_Index(face, 'M');
FT_Load_Glyph(face, glyph, FT_LOAD_DEFAULT);
int cell_w = (int)(face->glyph->advance.x >> 6);
int cell_h = (int)((face->size->metrics.ascender -
                    face->size->metrics.descender) >> 6);
```

## Related

- [[xkbcommon]] — where the text and key events that need rendering come from
- [[pty_vt]] — the terminal grid that consumes these cell metrics
- [[framebuffer]] — a software backend that blits the rasterized glyphs directly
