---
aliases:
- libinput
- libinput udev seat0
- console input Linux
- evdev input
tags:
  - linux
  - input
  - libinput
  - udev
  - console
  - cheatsheet
---

# libinput on the console: devices, events and autorepeat
> one pollable file descriptor, a normalized event stream, and the rules that keep keys from sticking

## 1. What libinput gives you

`libinput` turns raw evdev devices into a normalized event stream: keyboard keys, pointer motion, buttons, scroll axes, touch and gestures. It handles device discovery through libudev, applies device configuration (tap-to-click, natural scrolling), and exposes all devices as **one file descriptor** that fits into an existing `poll()` loop.

On a console or a custom backend there is no compositor to do this work; libinput plus libudev is the standard replacement. It is not a keymap engine — keycodes stay evdev codes, and text/keysyms come from [[xkbcommon]].

## 2. Creating the context

```c
#include <libinput.h>
#include <libudev.h>

static int open_restricted(const char *path, int flags, void *user_data)
{
	(void)user_data;
	int fd = open(path, flags | O_CLOEXEC);
	return fd < 0 ? -errno : fd;
}

static void close_restricted(int fd, void *user_data)
{
	(void)user_data;
	close(fd);
}

static const struct libinput_interface iface = {
	.open_restricted = open_restricted,
	.close_restricted = close_restricted,
};

struct udev *udev = udev_new();
struct libinput *li = libinput_udev_create_context(&iface, NULL, udev);
if (!li || libinput_udev_assign_seat(li, "seat0") != 0) {
	/* no seat or no permission: report and fall back */
}

int fd = libinput_get_fd(li);
```

`seat0` is the local seat on a normal Linux machine. A remote or containerized session may expose no seat or a different name; assign the seat that owns the devices you need.

## 3. The event loop

libinput is level-triggered through its fd:

```c
struct pollfd pfd = { .fd = libinput_get_fd(li), .events = POLLIN };

for (;;) {
	poll(&pfd, 1, timeout_ms);

	/* always dispatch, even when the application queue is non-empty */
	libinput_dispatch(li);

	struct libinput_event *ev;
	while ((ev = libinput_get_event(li))) {
		handle_event(ev);
		libinput_event_destroy(ev);
	}
}
```

Two invariants matter:

1. **Call `libinput_dispatch()` on every wakeup**, before reading events. Skipping dispatch while the application has queued work delays key releases behind queued repeats and can leave a key repeating forever.
2. **Never drop key and button events under queue pressure.** Coalesce pointer motion if needed; deliver key/button events in order.

## 4. Event types

The common events for a console/TUI backend:

| Event | Meaning |
|---|---|
| `LIBINPUT_EVENT_DEVICE_ADDED` / `REMOVED` | configure or forget a device |
| `LIBINPUT_EVENT_KEYBOARD_KEY` | evdev keycode + pressed/released |
| `LIBINPUT_EVENT_POINTER_MOTION` | relative `dx`, `dy` |
| `LIBINPUT_EVENT_POINTER_MOTION_ABSOLUTE` | absolute position (tablets, touchpads in absolute mode) |
| `LIBINPUT_EVENT_POINTER_BUTTON` | button code + pressed/released |
| `LIBINPUT_EVENT_POINTER_AXIS` | scroll axis with discrete and continuous values |
| `LIBINPUT_EVENT_TOUCH_*` | touch sequences; map to a pointer if the app only understands a mouse |

On `DEVICE_ADDED`, apply configuration the device advertises:

```c
struct libinput_device *dev = libinput_event_get_device(ev);
if (libinput_device_config_tap_get_finger_count(dev) > 0)
	libinput_device_config_tap_set_enabled(dev, LIBINPUT_CONFIG_TAP_ENABLED);
if (libinput_device_config_scroll_has_natural_scroll(dev))
	libinput_device_config_scroll_set_natural_scroll_enabled(dev, 0);
```

Check capability before configuring; not every device supports every option.

## 5. Keycodes are not text

`libinput_event_keyboard_get_key()` returns an **evdev keycode**. It is layout-independent: the same physical key reports the same code on a US and a Russian layout. Turning it into a keysym or UTF-8 text is [[xkbcommon]]'s job, and the two representations must not be mixed:

- a **KEY** event carries the keycode and modifier state;
- a **TEXT** event carries the layout- and shift-aware string;
- printable input must come from the text path, not from synthesizing characters in the view.

## 6. Autorepeat

libinput does **not** repeat keys. A console backend synthesizes repeat itself:

- a repeat delay (commonly 500 ms) before the first repeat;
- a repeat interval (commonly 33 ms) afterwards;
- repeat state tracked **by keycode**;
- cleared on key release and on device removal.

If repeats are queued in the same queue as input and the loop stops dispatching libinput, a release can be delayed behind repeats and the key appears stuck. Dispatch libinput first, then drain the application queue.

Click counting (double/triple click) is also application-level: derive it from event timestamps and pointer positions, with a distance threshold so a moving pointer starts a new sequence.

## 7. Access control

libinput needs read access to `/dev/input/event*` and udev metadata. Two common setups:

- the user is in the **`input`** group;
- logind grants **uaccess ACLs** to the active local session.

If neither holds, libinput finds no devices and the backend should refuse to start with an explicit message, not silently show a dead UI.

## 8. Failure modes

- **No devices** — permissions, wrong seat, or a container without `/dev/input`.
- **A key repeats forever** — a release event was delayed or dropped, or autorepeat was not cleared on release/removal.
- **Input lag while rendering** — libinput is dispatched only when the render queue is empty. Poll and dispatch it unconditionally.
- **Pointer jitter** — motion events were not coalesced; apply the last position per frame rather than queueing every delta.
- **Wrong characters** — keycodes were treated as text, or the keymap was not updated on layout change. Use [[xkbcommon]] and the text-event path.
- **Stuck button after unplug** — device removal did not release its pressed keys/buttons.

```mermaid
flowchart LR
  dev["/dev/input/event*"] --> udev["libudev seat0"]
  udev --> li["libinput fd"]
  li --> poll["poll()"]
  poll --> dispatch["libinput_dispatch"]
  dispatch --> queue["normalized events"]
  queue --> app["application event queue"]
  app --> keys["keymap: xkbcommon"]
  app --> panes["terminal / UI"]
```

## 9. Minimal loop

```c
/* sketch: one libinput context, one poll loop */
int li_fd = libinput_get_fd(li);

for (;;) {
	struct pollfd pfd = { .fd = li_fd, .events = POLLIN };
	poll(&pfd, 1, 16);

	libinput_dispatch(li);

	struct libinput_event *ev;
	while ((ev = libinput_get_event(li))) {
		switch (libinput_event_get_type(ev)) {
		case LIBINPUT_EVENT_KEYBOARD_KEY: {
			struct libinput_event_keyboard *k =
				libinput_event_get_keyboard_event(ev);
			uint32_t code = libinput_event_keyboard_get_key(k);
			enum libinput_key_state st =
				libinput_event_keyboard_get_key_state(k);
			app_key(code, st == LIBINPUT_KEY_STATE_PRESSED);
			break;
		}
		case LIBINPUT_EVENT_POINTER_MOTION: {
			struct libinput_event_pointer *p =
				libinput_event_get_pointer_event(ev);
			app_motion(libinput_event_pointer_get_dx(p),
			           libinput_event_pointer_get_dy(p));
			break;
		}
		default:
			break;
		}
		libinput_event_destroy(ev);
	}

	app_tick();
}
```

## Related

- [[xkbcommon]] — keymaps, keysyms and UTF-8 text from evdev keycodes
- [[pty_vt]] — forwarding input into a pty and parsing the terminal output
- [[framebuffer]] — an output backend that usually pairs with console input
- [[kms]] — the DRM output path used by the same console session
