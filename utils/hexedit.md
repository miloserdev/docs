---
aliases:
- hexedit cheatsheet
- hexedit command
- interactive hex editor
tags:
  - linux
  - cli
  - hexedit
  - hex
  - binary
  - cheatsheet
---

# hexedit: interactive hex and ASCII editor

> `hexedit` shows the hex and ASCII sides of a file at once, lets you navigate, search and edit in either pane, and keeps changes in memory until you save

## 1. How it works

`hexedit` is a full-screen curses editor. It reads the file in pieces rather than loading the whole thing, so it can also inspect block devices. The screen has two representations of the same bytes:

- a **hexadecimal pane** showing byte values;
- an **ASCII pane** showing printable characters and dots for non-printables.

The cursor has a mode: hex or ASCII. `Tab` toggles between them. In hex mode only `0`–`9`, `a`–`f` and `A`–`F` are accepted as input; in ASCII mode typed characters are written as bytes. The cursor position is shared between the panes, so switching sides keeps you at the same byte.

Operations:

- **Open:** `hexedit [options] filename`; `filename` may be a regular file or a device.
- **Read-only:** if the file is not writable, hexedit refuses edits and reports "File is read-only".
- **Buffered changes:** edits are shown in bold and held in memory until save. The modeline changes from `--` (unmodified) to `**` (modified); `%%` means read-only.
- **Save:** `F2` or `Ctrl+W` writes modifications. `Ctrl+X`/`F10` quits (use `F2` first if you want to be certain; `Ctrl+C` exits unconditionally without saving).
- **Undo:** `Backspace`/`Ctrl+H` undoes the modification on the previous byte, `Esc+Ctrl+H` undoes previous bytes, and `Ctrl+U`/`Ctrl+_`/`Ctrl+/` forgets all modifications.

Unlike `xxd -r` patching, hexedit edits the file's bytes directly (through its in-memory buffer). Keep a backup copy of important files and devices before editing.

## 2. Starting options

```text
hexedit [-s | --sector] [-m | --maximize] [-l<n> | --linelength <n>] [--color] [-h | --help] filename
```

| Option | Effect |
|---|---|
| `-s`, `--sector` | Format and scroll in whole sectors; the modeline shows the current sector |
| `-m`, `--maximize` | Try to maximize the display area |
| `-l N`, `--linelength N` | Number of bytes displayed per line |
| `--color` | Enable colors when the terminal supports them |
| `-h`, `--help` | Usage summary |

```bash
# inspect a file interactively
hexedit image.bin

# view a block device by sector (read-only is safer: do not save)
sudo hexedit -s /dev/sdb

# limit the display to 32 bytes per line
hexedit -l 32 config.bin
```

Editing a device node writes raw blocks and can destroy a filesystem; use `hexedit` on devices only for deliberate recovery work and with the device unmounted. For ordinary files, `cp file file.bak` before editing.

## 3. Reading the screen

The bottom **modeline** (borrowed from Emacs) shows:

- `--` unmodified, `**` modified, `%%` read-only;
- the current file name;
- the cursor offset and total file size (total size is approximate for devices);
- the current sector when `--sector` is used.

In normal mode, the offset is a byte position. In sector mode, the display is aligned to sectors and the cursor moves/scolls by sector boundaries. `Esc+L` forces the page to start at the current cursor position.

```mermaid
flowchart LR
  open["open file or device"] --> view["hex pane + ASCII pane<br/>modeline: -- unmodified"]
  view -->|"Tab"| edit["edit hex or ASCII byte"]
  edit -->|"change held in memory"| mod["modified<br/>modeline: **"]
  mod -->|"Backspace / Ctrl-U"| undo["undo byte / undo all"]
  undo --> view
  mod -->|"F2 / Ctrl-W"| save["write modifications"]
  save --> view
  mod -->|"Ctrl-C"| discard["quit without saving"]
  view -->|"Ctrl-X / F10"| quit["quit"]
  mod -->|"Ctrl-X / F10"| savequit["save prompt then quit"]
```

## 4. Moving around

| Key | Action |
|---|---|
| Arrow keys, `Ctrl+F/B/N/P` | Move one character/line |
| `Ctrl+Right/Left/Up/Down`, `Esc+Arrow` | Move `n` times |
| `Home`, `Ctrl+A` | Beginning of line |
| `End`, `Ctrl+E` | End of line |
| `Page Up`, `Esc+V`, `F5` | One page up |
| `Page Down`, `Ctrl+V`, `F6` | One page down |
| `<`, `Esc+<`, `Esc+Home` | Beginning of file |
| `>`, `Esc+>`, `Esc+End` | End of file (for regular files with a known size) |
| `Ctrl+G`, `F4` | Go to a position in the file |
| `Return` | Go to a sector in sector mode, otherwise go to a position |
| `Esc+L` | Display the page starting at the cursor |
| `Ctrl+L` | Redraw the screen after terminal corruption |
| `Ctrl+Z` | Suspend hexedit |

`Return` (or `Ctrl+G`/`F4`) is the fast way to jump to a known offset. In sector mode it interprets the position as a sector; in normal mode it is a byte offset. The man page notes that on some terminals `Esc` combinations work better with `Alt`.

## 5. Editing bytes

### Hex mode

Press `Tab` until the cursor is in the hex pane. Type two hex digits to replace the byte under the cursor. Only `0`–`9`, `a`–`f`, `A`–`F` are accepted; other keys are unbound. The changed byte is shown in bold and the modeline shows `**`.

### ASCII mode

Press `Tab` until the cursor is in the ASCII pane and type characters. Characters that are bound to hexedit commands (for example `/`, which starts a search) cannot be typed directly. Use **quoted insert** (`Ctrl+Q`), then press the desired key: hexedit inserts that character literally.

```text
Ctrl+Q /     # inserts a literal '/' in ASCII mode
Ctrl+Q Ctrl+C # inserts a literal 0x03 byte in ASCII mode
```

### Undo and save

| Key | Action |
|---|---|
| `Backspace`, `Ctrl+H` | Undo the modification on the previous byte |
| `Esc+Ctrl+H` | Undo modifications on the previous bytes |
| `Ctrl+U`, `Ctrl+_`, `Ctrl+/` | Undo all modifications |
| `F2`, `Ctrl+W` | Save modifications |
| `Ctrl+X`, `F10` | Quit (with the usual save prompt when modified) |
| `Ctrl+C` | Unconditional quit without saving |

`Ctrl+C` is the escape hatch when a file is corrupted or a save is not desired; do not confuse it with `Ctrl+X`/`F10`.

## 6. Searching

`/` or `Ctrl+S` searches forward; `Ctrl+R` searches backward. While entering the search string, `Tab` toggles between **ASCII search** and **hex search**.

- In ASCII mode, type the characters you want.
- In hex mode, enter an **even number** of hex digits: each pair is one byte.
- Endianness matters for multi-byte numbers. On a little-endian machine, the 32-bit value `0x12345678` is stored as bytes `78 56 34 12`; to find it in hex search you must enter `78563412`, not `12345678`.
- If the file has unsaved changes, hexedit asks whether to save before searching. A failed search reports `not found`; press a key to dismiss it and continue.

```text
/ ready    # search forward for ASCII "ready"
Ctrl+S     # same search-forward entry
Ctrl+R     # search backward
Tab        # while entering search: toggle ASCII/hex mode
```

The search moves the cursor to the beginning of the match. Search operates on the raw buffer, so it works in both hex and ASCII views; it is not a regular-expression search.

## 7. Copy, paste, fill and truncate

- **Set mark:** `Ctrl+Space` or `F9` at the start of the region.
- **Select:** move the cursor to the end of the region; the selection is shown in reverse video.
- **Copy:** `Esc+W`, `Delete` or `F7` copies the selected region.
- **Paste:** `Ctrl+Y`, `Insert` or `F8` pastes the copied bytes at the cursor, in the current file or another opened file.
- **Paste to file:** `Esc+Y`, `F11` writes the copied region to a file.
- **Fill:** `Esc+I` or `F12` fills the selected region with a string you enter.
- **Open another file:** `Ctrl+O`, `F3`; useful for copying between files.
- **Truncate:** `Esc+T` truncates the file at the current cursor location.

The copy buffer contains the modifications present at copy time. Undoing modifications later does not change a region already copied. Filling a large block warns because all modifications stay in memory until save; hexedit is not optimized for very large fills.

## 8. A safe editing workflow

1. **Back up the file** before opening it if the change matters:
   ```bash
   cp config.bin config.bin.orig
   ```
2. **Open and inspect** the relevant offset:
   ```bash
   hexedit config.bin
   ```
   Use `Ctrl+G`/`F4` or `/` to jump to a known position or byte pattern.
3. **Edit** in the hex pane for exact byte values or in the ASCII pane for text; use `Ctrl+Q` for characters that collide with commands.
4. **Verify** around the edit and check the modeline shows `**` only for intended changes. `Backspace` undoes the previous byte; `Ctrl+U` resets all changes.
5. **Save** with `F2`/`Ctrl+W`, then quit with `Ctrl+X`/`F10`.
6. **Compare** the result with the backup:
   ```bash
   cmp -l config.bin.orig config.bin | head
   xxd -s 0x100 -l 64 config.bin
   ```

For scripted, reproducible patches, use `xxd -r` (see [[xxd]]); for inspecting a binary without changing it, `xxd`, `od` or `hexdump` are non-interactive alternatives.

## 9. Pitfalls

- **No automatic backup:** hexedit writes the file you opened. Copy it first for important data.
- **Editing devices:** `sudo hexedit -s /dev/sdX` can overwrite filesystems or firmware; use only when you know the exact blocks and have a backup/recovery path.
- **ASCII pane commands:** typing `/`, `Tab` or control keys in ASCII mode may trigger editor functions; use `Ctrl+Q` quoted insert for literal bytes.
- **Hex search endianness:** multi-byte values are searched in memory byte order; write bytes as they appear in the hex pane, not as a big-endian human number.
- **Sector mode semantics:** in `-s` mode, scrolling and `Return` work in sectors and the modeline reports sectors; positions are not plain byte offsets.
- **Large changes stay in memory:** fills and edits are buffered until save; huge edits can consume memory or fail.
- **Undo history is limited:** the undo controls are byte/previous-byte/undo-all, not an unlimited multi-branch history.
- **Save vs quit:** `Ctrl+X`/`F10` is the normal finish; `Ctrl+C` discards changes unconditionally. Know which one you are pressing.
- **Terminal quirks:** curses display corruption can be repaired with `Ctrl+L`; `Esc` shortcuts may need `Alt` on some terminals.
- **Read-only files:** permissions are enforced; open with appropriate privileges only if you actually intend to edit, not just view.
- **No hex dump export:** hexedit is interactive; use `xxd`, `od` or `hexdump` when you need a diffable or scriptable representation.

## Sources

- `man 1 hexedit` — Pixel (Pascal Rigaux) hexedit, manual dated 12 July 1998: options, key bindings, modeline, editing, searching, selection/fill and limitations.
- `hexedit --help` — usage summary on this system.
- Installed package: `hexedit 1.6-3` (Arch Linux package database).
- `man 1 xxd` — non-interactive dump/revert alternative used in comparisons.

## Related

- [[xxd]] — scriptable hex dump, reverse and C include output
- [[grep]] — `-abo` byte offsets for locating patterns before editing
- [[tar]] — archives and binary formats often inspected with hex tools
- [[stdio_and_files]] — binary file streams and buffered I/O in C
- [[vfs]] — file offsets and device files as byte streams
- [[types_and_operators]] — byte order and numeric representation in memory
