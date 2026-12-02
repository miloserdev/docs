---
aliases:
- SDL3 keyboard input
- SDL3 text input
- keycode vs text
tags:
  - sdl3
  - input
  - keyboard
  - clipboard
  - c
  - cheatsheet
---

# SDL3 input: keycodes, text and modifiers
> SDL reports the key that was pressed and, separately, the text the layout produced; mixing them is how non-US layouts break

## 1. Two channels, one keyboard

SDL3 delivers keyboard activity as two independent event streams:

| Event | Carries | Use for |
|---|---|---|
| `SDL_EVENT_KEY_DOWN` / `SDL_EVENT_KEY_UP` | scancode, keycode, modifier mask, repeat flag | shortcuts, navigation, editing commands |
| `SDL_EVENT_TEXT_INPUT` | UTF-8 string | inserting text |
| `SDL_EVENT_TEXT_EDITING` | composition string and cursor | IME preedit |

The split exists because a key press has two meanings. The physical key (`SDLK_a` on a US layout) is what a shortcut binds to; the character it produces on the current layout and shift state (`a`, `A`, or the layout's own symbol) is what a text field consumes. A consumer that derives one from the other is guessing, and the guesses fail on non-US layouts.

`SDL_StartTextInput(window)` enables the text path for a window; `SDL_StopTextInput()` disables it. Focus changes should toggle it, so a background pane does not receive composed text.

## 2. Scancode, keycode, keymod

`SDL_KeyboardEvent` exposes the key three ways:

```c
/* abridged from the SDL3 3.4.20 headers */
typedef struct SDL_KeyboardEvent
{
	SDL_EventType type;      /* SDL_EVENT_KEY_DOWN or SDL_EVENT_KEY_UP */
	Uint32 reserved;
	Uint64 timestamp;
	SDL_WindowID windowID;
	SDL_KeyboardID which;
	SDL_Scancode scancode;   /* physical position, layout-independent */
	SDL_Keycode key;         /* virtual key, layout-translated, unshifted */
	SDL_Keymod mod;          /* current modifiers */
	Uint16 raw;
	bool down;
	bool repeat;
} SDL_KeyboardEvent;
```

- **Scancode** identifies the physical key. It is the same on every layout: the key at the position of US `A` is `SDL_SCANCODE_A` on a Cyrillic layout too.
- **Keycode** is the *unmodified character that the current layout assigns to that key*, or an `SDLK_*` constant for keys that produce no character. On a US layout the A key yields `SDLK_a` (`0x61`); with Shift held the keycode stays `SDLK_a` and the shift appears only in the modifier mask and the text event. On a Russian layout the same key yields the Cyrillic codepoint.
- **Keymod** is a bitmask of `SDL_KMOD_*` flags, one bit per modifier, including left/right distinctions (`SDL_KMOD_LSHIFT` `0x0001`, `SDL_KMOD_RSHIFT` `0x0002`, `SDL_KMOD_LCTRL` `0x0040`, `SDL_KMOD_LALT` `0x0100`, `SDL_KMOD_LGUI` `0x0400`). SDL3 3.4 defines `SDL_Keymod` as a 16-bit value and the combined masks `SDL_KMOD_SHIFT`, `SDL_KMOD_CTRL`, `SDL_KMOD_ALT`, `SDL_KMOD_GUI`.

Two consequences follow from "layout-translated but unshifted":

1. A shortcut bound to `SDLK_a` is bound to the letter `a` on a US layout and to a Cyrillic letter on a Russian one. Layout-independent shortcuts must bind `scancode` plus `mod`, or a keysym that the user configured.
2. Shift never changes the keycode. `Shift+1` reports `SDLK_1` with `SDL_KMOD_LSHIFT`; the `!` exists only in the text event.

Modifier keys are ordinary key events whose keycode has the `SDLK_SCANCODE_MASK` bit (`1 << 30`) set: left shift is `SDLK_LSHIFT` = `0x400000E1`, right control is `SDLK_RCTRL` = `0x400000E4`. They are **not** printable and must not be run through a text or keysym mapping. On the console side the equivalent raw values are evdev keycodes, and [[xkbcommon]] performs the mapping ([[libinput]]). Values here are checked against SDL3 3.4.20.

## 3. Text input

`SDL_EVENT_TEXT_INPUT` carries `event.text.text`, a UTF-8 string:

- it is already layout- and shift-aware, so `Shift+1` arrives as `"!"`, and a Russian layout arrives as Cyrillic;
- it may contain several codepoints at once (compose sequences, dead keys, paste);
- it has no scancode and cannot be converted back into a key;
- it is the only source of printable input. A view that synthesizes characters from keycodes will double-insert them when the text event also arrives.

Composition (IME, dead keys) is reported separately through `SDL_EVENT_TEXT_EDITING`, which carries the in-progress string and the selection range within it. Show it inline in the focused field, and replace it when the final `TEXT_INPUT` arrives. `SDL_SetTextInputArea()` tells the input method where the caret is so candidate windows appear near it.

## 4. The modifier guard

A pure modifier press produces a `KEY_DOWN` with a non-printable keycode. Any generic "handle the key" path that does not special-case it will treat it as input or as a command. The resulting failure class is recognizable:

- pressing Shift alone cancels an edit session, commits a value or moves focus;
- holding Shift while typing inserts stray characters or triggers a shortcut;
- the same shortcut behaves differently on a non-US layout because the keycode changed;
- shifted punctuation produces two characters because the view inserted the keycode's symbol and then the text event.

The guard is explicit:

```c
/* sketch: modifier presses are state, not input */
static bool is_modifier(SDL_Keycode k)
{
	return k == SDLK_LSHIFT || k == SDLK_RSHIFT ||
	       k == SDLK_LCTRL  || k == SDLK_RCTRL  ||
	       k == SDLK_LALT   || k == SDLK_RALT   ||
	       k == SDLK_LGUI   || k == SDLK_RGUI;
}

static void on_key(const SDL_KeyboardEvent *k)
{
	if (is_modifier(k->key))
		return;                       /* state only: no text, no action */

	if (k->down && !k->repeat && (k->mod & SDL_KMOD_CTRL) && k->key == SDLK_C)
		copy_selection();
	/* ... other shortcuts ... */
}

static void on_text(const SDL_TextInputEvent *t)
{
	insert_utf8(t->text);             /* the only text insertion path */
}
```

Read modifier state from `k->mod` (or `SDL_GetModState()`) rather than from previously seen key events: the mask is authoritative and already reflects both Shift keys.

For a binding system that stores characters, translate them once against the active layout and keep the keysym as the canonical value; then match `KEY` events against that keysym, not against the text stream. This is the same separation the console backend implements with [[xkbcommon]], and it is what keeps a shortcut working on a layout that never produces the Latin letter.

## 5. Mouse

Motion and buttons arrive as separate events:

```c
/* sketch: event dispatch, helper calls elided */
case SDL_EVENT_MOUSE_MOTION:
	/* x, y are window coordinates, float; xrel/yrel are deltas */
	motion(ev.motion.x, ev.motion.y);
	break;

case SDL_EVENT_MOUSE_BUTTON_DOWN:
	if (ev.button.button == SDL_BUTTON_LEFT)
		click(ev.button.x, ev.button.y, ev.button.clicks);
	break;

case SDL_EVENT_MOUSE_WHEEL:
	/* positive y scrolls away from the user; direction may be FLIPPED */
	wheel(ev.wheel.y, ev.wheel.integer_y);
	break;
```

- Coordinates are `float` window coordinates in SDL3, not integers.
- `ev.motion.state` is a button bitmask (`SDL_BUTTON_LMASK`, `SDL_BUTTON_MMASK`, `SDL_BUTTON_RMASK`), useful for drags that started outside the window.
- `ev.button.clicks` counts consecutive clicks (1 single, 2 double), so double-click detection does not need a timer.
- `ev.wheel.y` is a float delta; `integer_y` accumulates whole ticks (SDL 3.2.12+). A `SDL_MOUSEWHEEL_FLIPPED` direction means the values are inverted — multiply by `-1` rather than special-casing every consumer.
- Convert window coordinates to output pixels before hit-testing a high-DPI render target.

## 6. Cursor

System cursors are created once and switched by role:

```c
SDL_Cursor *beam = SDL_CreateSystemCursor(SDL_SYSTEM_CURSOR_TEXT);
SDL_Cursor *hand = SDL_CreateSystemCursor(SDL_SYSTEM_CURSOR_POINTER);
SDL_SetCursor(beam);
/* ... */
SDL_DestroyCursor(beam);
SDL_DestroyCursor(hand);
```

`SDL_SYSTEM_CURSOR_TEXT` is the I-beam; recent SDL3 releases renamed it from `SDL_SYSTEM_CURSOR_IBEAM` (the old spelling only exists with the compatibility names enabled). Build the cursor set at startup, keep the handles, and call `SDL_SetCursor()` only when the hovered role changes — creating a cursor per frame leaks and flickers. A custom cursor is `SDL_CreateColorCursor()` from a surface.

## 7. Clipboard

```c
/* sketch: clipboard round trip */
char *text = SDL_GetClipboardText();   /* UTF-8, free with SDL_free() */
if (text) {
	paste(text);
	SDL_free(text);
}
SDL_SetClipboardText("copied text");
```

The returned string is owned by the caller and must be released with `SDL_free()`. `SDL_HasClipboardText()` avoids an empty paste. On X11 and Wayland a separate **primary selection** exists (middle-click paste); use `SDL_GetPrimarySelectionText()` and `SDL_SetPrimarySelectionText()` when the platform has it. The clipboard is asynchronous with the display server: a set is serviced later, and `SDL_EVENT_CLIPBOARD_UPDATE` signals that the content changed.

## 8. Focus, repeat and lifecycle

- `SDL_EVENT_WINDOW_FOCUS_LOST` — stop text input and drop any editing composition; a pane that keeps its IME session receives text meant for another window.
- `SDL_EVENT_KEY_DOWN` with `repeat == true` — the platform autorepeat, not a second physical press. Shortcuts usually ignore repeats; text fields do not need them, because text arrives on the text channel.
- `SDL_EVENT_KEY_UP` may be missed when focus changes mid-press (Alt-Tab, compositor shortcut). Reset held-modifier assumptions on focus loss instead of relying on the matching release.
- The event queue is pumped by `SDL_PollEvent()` or `SDL_WaitEventTimeout()`; both are main-thread calls, and a slow handler delays every later event in the same queue.

## 9. Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| characters inserted twice | view inserts on both `KEY` and `TEXT_INPUT` | text only from `TEXT_INPUT` |
| Shift alone cancels editing | modifier keycode treated as printable/command | explicit modifier guard |
| shortcut fails on a non-US layout | bound to a letter keycode | bind scancode + mod, or a configured keysym |
| wrong characters on a non-US layout | text synthesized from keycodes | use the text event |
| `"!"` becomes `"1"` | shift ignored; keycode is unshifted | take text from the text event |
| key stuck after Alt-Tab | release event never delivered | reset state on focus loss |
| double-click never fires | manual timing instead of `clicks` | use `ev.button.clicks` |
| paste shows mojibake | clipboard bytes treated as Latin-1 | it is UTF-8 |

```mermaid
flowchart LR
  ev["SDL_EVENT_KEY_DOWN / UP"] --> key["keycode + scancode + mod"]
  key --> ismod{"modifier only?"}
  ismod -->|yes| state["update modifier state"]
  ismod -->|no| norm["normalize against layout"]
  norm --> short["shortcut: scancode + mod"]
  norm --> keyev["KEY event with keysym"]
  text["SDL_EVENT_TEXT_INPUT"] --> dedup["single text insertion path"]
  dedup --> field["focused text field"]
  short --> view["view state"]
  keyev --> view
```

## Related

- [[xkbcommon]] — the same keycode/keysym/text split on the console
- [[libinput]] — raw keycodes before any layout translation
- [[rendering]] — the event loop and frame cadence these events feed
- [[pty_vt]] — encoding key events into terminal escape sequences
