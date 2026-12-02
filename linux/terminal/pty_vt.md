---
aliases:
- pty and VT parser
- pseudoterminal
- terminal emulator core
- forkpty
tags:
  - linux
  - terminal
  - pty
  - tty
  - posix
  - cheatsheet
---

# Terminal core: pty, VT parser and input encoding
> a pseudoterminal carries bytes between a shell and the emulator; the emulator turns those bytes into a grid and keys back into escape sequences

## 1. The two halves

A terminal emulator is two state machines connected by a pseudoterminal:

- **pty side** — the kernel's pseudoterminal pair. The slave end is the shell's controlling terminal; the master end is read and written by the emulator.
- **emulator side** — a VT parser that interprets the byte stream (text, control characters, escape sequences) into a screen grid, plus an encoder that turns key events into the escape sequences the application expects.

The kernel TTY layer underneath the slave end is described in [[tty_subsystem]]; this note is the userspace side.

## 2. Creating a pty

The simplest portable call is `forkpty()` (from `<pty.h>`, link with `-lutil`):

```c
#include <pty.h>
#include <utmp.h>

struct winsize ws = { .ws_row = 24, .ws_col = 80,
                      .ws_xpixel = 0, .ws_ypixel = 0 };

int master;
pid_t pid = forkpty(&master, NULL, NULL, &ws);
if (pid == 0) {
	/* child: stdin/stdout/stderr are the slave pty */
	execlp(getenv("SHELL") ? getenv("SHELL") : "/bin/sh", "sh", NULL);
	_exit(127);
}
```

The manual version gives more control:

```c
int master = posix_openpt(O_RDWR | O_NOCTTY | O_CLOEXEC);
grantpt(master);
unlockpt(master);
const char *slave_name = ptsname(master);   /* open in the child */
```

- `O_CLOEXEC` keeps the master out of every `exec`'d child; a leaked master in a child prevents EOF on the slave.
- The child must call `setsid()` and `ioctl(slave, TIOCSCTTY, 0)` if it is not using `forkpty()`.
- Set `TIOCSWINSZ` on the master when the view resizes; the kernel sends `SIGWINCH` to the foreground process group.

## 3. Reading without starving the rest

The master fd is non-blocking and pollable. Read in bounded chunks per pump:

```c
for (;;) {
	struct pollfd pfd = { .fd = master, .events = POLLIN };
	poll(&pfd, 1, 16);

	if (pfd.revents & POLLIN) {
		uint8_t buf[4096];
		ssize_t n;
		int budget = 16;                 /* chunks per pump */
		while (budget-- > 0 && (n = read(master, buf, sizeof buf)) > 0)
			vt_feed(&vt, buf, (size_t)n);
		if (n == 0 || (n < 0 && errno == EIO))
			pane_exited();
	}
}
```

An unbounded `while (read(...) > 0)` loop lets a single noisy process — `yes`, a build log — starve input, timers and every other pane. Bound the drain and return to `poll()`.

## 4. The VT parser

The parser is a state machine over bytes:

- **ground** — printable UTF-8 text, BEL, BS, TAB, LF, CR;
- **escape** — `ESC` followed by a final byte (`ESC [`, `ESC ]`, `ESC P`, `ESC (` …);
- **CSI** — `ESC [` + parameter bytes (`0-9;:<=>?`) + intermediate + final; cursor movement, erase, SGR, mode set/reset, device queries;
- **OSC** — `ESC ]` + a command string terminated by BEL or `ESC \`; window title, hyperlinks, clipboard;
- **DCS/SOS/PM/APC** — string sequences terminated by `ESC \`, usually consumed and ignored.

The output is a grid plus state:

- screen buffer (cells with text, foreground/background, attributes);
- cursor position, saved cursor;
- scroll region, tab stops;
- current SGR attributes;
- alternate screen buffer (used by full-screen applications);
- scrollback ring for the primary screen.

Resizing reflows or clips depending on the emulator; a fixed grid can simply re-wrap and keep the cursor in range.

## 5. Input encoding

Keys do not travel as keycodes; the slave-side application expects xterm-style sequences:

| Key | Sequence |
|---|---|
| Arrow keys | `ESC [ A` … `ESC [ D` |
| Home / End | `ESC [ H` / `ESC [ F` |
| Function keys | `ESC O P` … or `ESC [ 15 ~` |
| Modified arrow (Ctrl+Up) | `ESC [ 1 ; 5 A` |
| Alt+key | `ESC` followed by the key |
| Paste | bracketed paste markers `ESC [ 200 ~` … `ESC [ 201 ~` |

Mouse reporting is negotiated through modes 1000/1002/1003/1006:

- **X10** — `ESC [ M` + three bytes (button, x+32, y+32);
- **SGR** — `ESC [ < b ; x ; y M` / `m`, which handles coordinates above 223.

The emulator must track which modes the application enabled; sending mouse sequences when the application did not request them corrupts input.

```mermaid
sequenceDiagram
  participant user
  participant app as emulator
  participant pty
  participant shell
  user->>app: key / paste
  app->>pty: xterm escape sequence
  pty->>shell: bytes on the slave
  shell-->>pty: output bytes
  pty-->>app: read(master)
  app->>app: VT parser
  app->>app: grid update + render
```

## 6. Escape sequences are untrusted input

A process can emit any escape sequence. Treat the parser as a security boundary:

- cap the length of OSC/DCS strings and drop oversized ones;
- do not execute clipboard writes (`OSC 52`) without an explicit policy;
- sanitize titles and hyperlinks before rendering them in UI chrome;
- never pass raw sequences into a different terminal or a log viewer.

## 7. Failure modes

- **Input lag while a process floods output** — the pty drain is unbounded. Bound it and return to the event loop.
- **EOF never arrives** — the master was inherited by a child (`O_CLOEXEC` missing), so the slave never closes.
- **No `SIGWINCH` on resize** — `TIOCSWINSZ` was not updated on the master.
- **Stuck child after the emulator dies** — use `prctl(PR_SET_PDEATHSIG, SIGTERM)` in the child, or a pty monitor that closes the master.
- **Broken UTF-8** — the parser decodes bytes per chunk instead of carrying an incomplete sequence across reads.
- **Wrong arrow keys in vim/tmux** — the encoder emits a different variant than `TERM` advertises; keep the terminfo entry and the encoder in sync.
- **Corrupted screen after resize** — the grid and the alternate screen were not resized consistently; cursor and scroll region must be clamped.

## 8. Minimal pty + parser loop

```c
/* sketch: forkpty, bounded drain, parser feed */
int master;
struct winsize ws = { .ws_row = 24, .ws_col = 80 };
pid_t pid = forkpty(&master, NULL, NULL, &ws);
if (pid == 0) {
	execlp("/bin/sh", "sh", NULL);
	_exit(127);
}

struct vt vt;
vt_init(&vt, ws.ws_col, ws.ws_row);

for (;;) {
	struct pollfd pfd = { .fd = master, .events = POLLIN };
	poll(&pfd, 1, 16);
	if (!(pfd.revents & POLLIN))
		continue;

	uint8_t buf[4096];
	ssize_t n;
	int budget = 16;
	while (budget-- > 0 && (n = read(master, buf, sizeof buf)) > 0)
		vt_feed(&vt, buf, (size_t)n);
	if (n == 0 || (n < 0 && errno == EIO))
		break;

	vt_render(&vt);
}
```

## Related

- [[tty_subsystem]] — the kernel TTY stack behind the pty slave
- [[libinput]] — where key events come from before encoding
- [[xkbcommon]] — keycodes to keysyms and UTF-8 text before the escape encoding
- [[freetype_fontconfig]] — rasterizing the grid cells
