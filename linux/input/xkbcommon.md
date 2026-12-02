---
aliases:
- xkbcommon
- XKB keymap
- keysym to UTF-8
- keyboard layout handling
tags:
  - linux
  - input
  - keyboard
  - xkbcommon
  - console
  - cheatsheet
---

# xkbcommon: keymaps, keysyms and text
> evdev gives you a keycode; xkbcommon turns it into a symbol, a modifier state and, when it is printable, a string

## 1. What xkbcommon does

xkbcommon compiles an XKB keymap and evaluates key events against it. It answers four questions for every key press:

1. Which **keysym** does this keycode produce in the current layout and shift level?
2. What **modifiers** are active (Shift, Control, Alt, Super, lock states)?
3. What **UTF-8 text** does the key produce, if any?
4. Which **layout group** is active (for example `us` or `ru`)?

It does not read devices and does not render anything. Input comes from [[libinput]] (console) or SDL (windowed), and the text it produces is rendered with a font stack such as [[freetype_fontconfig]].

## 2. Context, keymap, state

```c
#include <xkbcommon/xkbcommon.h>

struct xkb_context *ctx = xkb_context_new(XKB_CONTEXT_NO_FLAGS);

/* the system defaults: rules "evdev", model "pc105", layout from the environment */
struct xkb_keymap *keymap =
	xkb_keymap_new_from_names(ctx, NULL, XKB_KEYMAP_COMPILE_NO_FLAGS);

struct xkb_state *state = xkb_state_new(keymap);
```

On a console there is no compositor-provided keymap, so the keymap is built from system defaults (`XKB_DEFAULT_RULES`, `XKB_DEFAULT_MODEL`, `XKB_DEFAULT_LAYOUT`). In a windowed session, the compositor already manages layouts; xkbcommon may be used only for keysym constants and modifier queries.

Keymaps can also be compiled from a string or a file with `xkb_keymap_new_from_string()` / `xkb_keymap_new_from_file()`, which is useful for embedding a fixed layout.

## 3. From a key event to text

```c
/* evdev keycodes are offset by 8 in XKB */
xkb_keycode_t kc = evdev_code + 8;

enum xkb_key_direction dir =
	pressed ? XKB_KEY_DOWN : XKB_KEY_UP;

xkb_state_update_key(state, kc, dir);

xkb_keysym_t sym = xkb_state_key_get_one_sym(state, kc);
char utf8[64];
int n = xkb_state_key_get_utf8(state, kc, utf8, sizeof utf8);
```

- `xkb_state_key_get_one_sym()` — the keysym for the active layout/shift level. Use it for shortcuts and for keys without text.
- `xkb_state_key_get_utf8()` — the printable string, possibly several bytes for a dead-key composition. An empty string means the key produces no text.
- `xkb_state_key_get_utf32()` — the same as a single code point when one exists.

The keycode offset is a common source of silent bugs: `libinput_event_keyboard_get_key()` returns an evdev code, while xkbcommon expects the XKB code, which is `evdev + 8` under the standard evdev rules.

## 4. Modifiers

Modifiers can be queried by name or serialized as a mask:

```c
xkb_mod_mask_t ctrl =
	xkb_state_serialize_mods(state, XKB_STATE_MODS_DEPRESSED |
	                                XKB_STATE_MODS_LATCHED |
	                                XKB_STATE_MODS_LOCKED);

int shift_active = xkb_state_mod_name_is_active(
	state, XKB_MOD_NAME_SHIFT, XKB_STATE_MODS_EFFECTIVE);
```

A robust shortcut check is: get the keysym with the current state, then test the relevant modifier by name. Do not compare raw masks against constants from a different keymap; modifier indices are keymap-dependent.

## 5. Layout groups

With `us,ru` configured, the same physical key produces different symbols:

- `xkb_state_key_get_layout(state, kc)` returns the active group index;
- `xkb_state_key_get_syms()` returns the symbol list for that key;
- `xkb_state_key_get_utf8()` returns the text for the active group and shift level.

The active group changes through the layout-switch key (often Alt+Shift or Super+Space) or through `xkb_state_update_mask()` when a compositor drives it. Any view that displays text must consume the **text event**, not a fixed keycode-to-character table, or it will break as soon as the layout changes.

## 6. The SDL split

In an SDL backend the division of labour is different:

- SDL supplies key events whose keycodes are **layout-translated but unshifted**;
- modifier keys may arrive as raw SDL keycodes unless mapped explicitly;
- printable text must come from `SDL_EVENT_TEXT_INPUT`.

xkbcommon is still useful there for keysym constants and for normalizing modifier semantics, but synthesizing text from SDL key events duplicates the text-input path and produces regressions (a lone Shift press becoming a character, a non-US layout delivering the wrong symbol).

```mermaid
flowchart LR
  evdev["evdev keycode"] --> kc["xkb keycode = evdev + 8"]
  kc --> state["xkb_state_update_key"]
  state --> sym["keysym / modifiers"]
  state --> text["UTF-8 text"]
  sym --> shortcuts["shortcuts and KEY events"]
  text --> views["text input"]
```

## 7. Failure modes

- **Off-by-eight keycodes** — evdev code was passed directly to xkbcommon. Shift the code first.
- **Wrong characters after a layout switch** — the application caches characters per keycode instead of using the text event.
- **Shift produces text on a non-US layout** — the SDL key event was treated as printable. Printable input must come from the text event only.
- **Shortcut works on one layout but not another** — the check used a raw keycode or a hard-coded modifier mask instead of a keysym plus an active-modifier test.
- **Stuck modifiers** — a key release was dropped or the state was not updated for a modifier key. Update the state for every press and release.
- **No text on the console** — the keymap failed to compile or the layout environment is empty; provide an explicit fallback layout rather than starting with no keymap.

## 8. Minimal event handler

```c
/* evdev_code comes from libinput; pressed is the key state */
static void on_key(struct xkb_state *state, uint32_t evdev_code, int pressed)
{
	xkb_keycode_t kc = evdev_code + 8;
	xkb_state_update_key(state, kc, pressed ? XKB_KEY_DOWN : XKB_KEY_UP);

	xkb_keysym_t sym = xkb_state_key_get_one_sym(state, kc);
	char text[64] = {0};
	xkb_state_key_get_utf8(state, kc, text, sizeof text);

	app_key_event(kc, sym, text,
	              xkb_state_mod_name_is_active(state, XKB_MOD_NAME_CTRL,
	                                           XKB_STATE_MODS_EFFECTIVE));
}
```

## Related

- [[libinput]] — where evdev keycodes come from on the console
- [[pty_vt]] — encoding keys into xterm sequences and parsing the pty output
- [[freetype_fontconfig]] — turning the produced text into glyphs
- [[tty_subsystem]] — the kernel TTY layer underneath the pty
