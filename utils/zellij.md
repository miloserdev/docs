---
aliases:
- zellij cheatsheet
- zellij command
- terminal multiplexer
- zellij sessions
tags:
  - linux
  - cli
  - zellij
  - terminal
  - multiplexer
  - cheatsheet
---

# zellij: sessions, panes, tabs and modal keybindings

> Zellij is a terminal workspace: a background session server owns the panes, tabs and layouts, while one or more clients attach, detach and send input

## 1. How Zellij works

Zellij has a **client/server** model. The first `zellij` command starts a session server that creates panes (each pane is a pseudo-terminal running a shell or a command), tabs and optional WASM plugins such as the tab bar and status bar. Your terminal runs a thin client that draws the interface and forwards keystrokes. Detaching closes the client but leaves the server and its processes running; `zellij attach` reconnects a new client to the same session. Multiple clients can attach to one session and see the same state, which is the basis of Zellij's collaboration features.

```mermaid
flowchart LR
  term["terminal client<br/>draws UI, sends keys"] -->|"attach / detach"| srv["session server<br/>session state, tabs, panes"]
  srv --> p1["pane 1<br/>PTY + shell"]
  srv --> p2["pane 2<br/>PTY + command"]
  srv --> plug["builtin plugins<br/>tab-bar, status-bar, session-manager"]
  cli["zellij CLI<br/>run / edit / action"] -->|"commands target the session"| srv
```

Keys fall into two layers:

- **Normal mode** passes keys to the focused pane (your shell or program).
- **Modal modes** intercept keys and turn them into Zellij actions. Each mode has a key that enters it and usually `Esc`/`Enter` or the same `Ctrl` key to return to Normal.

This split is why `Ctrl+p` does not reach your application: it enters Pane mode. Lock the UI with `Ctrl+g` when an application needs all key combinations or when you are pasting text and do not want accidental shortcuts.

## 2. Sessions

A session is a named server process with its own tabs, panes, layout and environment. Start, list, attach and clean up sessions:

```bash
zellij                         # start a new session (unnamed)
zellij -s work                 # start a new session named work
zellij -l compact              # start with a predefined layout
zellij -l ./dev.kdl            # start with a layout file
zellij attach work             # attach to an existing session
zellij attach -c work          # create it if it does not exist, then attach
zellij attach -b work          # create a detached background session if missing

zellij list-sessions           # alias: zellij ls
zellij list-sessions -s        # short: names only
zellij list-sessions -n        # no formatting, suitable for scripts

zellij watch work              # read-only observer
zellij kill-session work       # kill the session process
zellij delete-session work     # delete session metadata; -f kills if running
zellij kill-all-sessions -y    # kill every active session
zellij delete-all-sessions -y  # delete every saved session; -f kills running ones
```

`-s`/`--session` names a **new** session; `attach` connects to an existing one. `kill-session` stops the server and its panes; `delete-session` removes the session record (and can force-kill it). `attach -b` is useful for starting a session from a script or systemd unit without needing a terminal.

Inside a session:

- `Ctrl+o` then `d` — **detach**, keeping the session and its processes alive.
- `Ctrl+q` — **quit** Zellij. If you want the work to survive closing the terminal, detach instead.
- `Ctrl+o` then `w` — open the session manager (switch, create, rename sessions).
- `Ctrl+o` then `[` / `]` — focus guest/host session in a multi-client session.

## 3. Modes and default keybindings

The default configuration is dumped by `zellij setup --dump-config`; the bindings below are from Zellij 0.45.1. Custom keybindings go in `config.kdl` (section 6).

### Global (Normal mode)

| Key | Action |
|---|---|
| `Ctrl+p` | Enter Pane mode |
| `Ctrl+t` | Enter Tab mode |
| `Ctrl+n` | Enter Resize mode |
| `Ctrl+h` | Enter Move mode |
| `Ctrl+s` | Enter Scroll/Search mode |
| `Ctrl+o` | Enter Session mode |
| `Ctrl+b` | Enter Tmux-compatible mode |
| `Ctrl+g` | Enter Locked mode (only `Ctrl+g` unlocks) |
| `Ctrl+q` | Quit Zellij |
| `Alt+n` | New pane |
| `Alt+f` | Toggle floating panes |
| `Alt+h/j/k/l` | Move focus (or switch tab at screen edge) |
| `Alt+i` / `Alt+o` | Move current tab left / right |
| `Alt+=` / `Alt+-` | Resize focused pane |
| `Alt+[` / `Alt+]` | Previous / next swap layout |
| `Alt+p` / `Alt+Shift+p` | Toggle pane in group / toggle group marking |

`Esc` or `Enter` returns to Normal from most modal modes (except input modes such as Rename or EnterSearch, which use their own cancel keys).

### Pane mode (`Ctrl+p`)

| Key | Action |
|---|---|
| `h` `j` `k` `l` or arrows | Move focus left/down/up/right |
| `p` | Switch focus to the next pane |
| `;` | Focus the last focused pane |
| `n` | New pane in the largest available space |
| `d` / `r` / `s` | New pane down / right / stacked |
| `x` | Close focused pane |
| `f` | Toggle fullscreen for focused pane |
| `Shift+f` | Fullscreen including Zellij UI |
| `z` | Toggle pane frames |
| `w` | Toggle floating panes |
| `e` | Embed/float the focused pane |
| `c` | Rename pane |
| `i` | Pin/unpin the focused pane |

### Tab mode (`Ctrl+t`)

| Key | Action |
|---|---|
| `n` | New tab |
| `x` | Close current tab |
| `r` | Rename tab |
| `h` / `l` (or arrows, `k`/`j`) | Previous / next tab |
| `1`..`9` | Go to tab by number |
| `s` | Toggle sync input across panes of the active tab |
| `b` | Break the focused pane out into a new tab |
| `]` / `[` | Break pane right / left |

### Resize, Move, Scroll and Search

| Mode | Keys |
|---|---|
| Resize (`Ctrl+n`) | `h/j/k/l` grow toward left/down/up/right; `H/J/K/L` shrink; `+`/`-` grow/shrink; `Ctrl+n` exits |
| Move (`Ctrl+h`) | `h/j/k/l` move focused pane; `n`/`Tab` move pane forward; `p` move backwards; `Ctrl+h` exits |
| Scroll (`Ctrl+s`) | `j/k` line, `d/u` half page, `Ctrl+f`/`Ctrl+b` page, `[`/`]` previous/next prompt, `e` edit scrollback in `$EDITOR`, `s` enter search, `Ctrl+c` scroll to bottom |
| Search (`Ctrl+s` then `s`) | Type query, `Enter` to search; `n`/`p` next/previous match; `c` case sensitivity; `w` wrap; `o` whole word; `Ctrl+c` bottom; `Esc` back |

Search works in the scrollback buffer, not in the application's live input. `e` in Scroll mode opens the pane's scrollback in your editor, which is useful for extracting output from a long build or log.

### Session mode (`Ctrl+o`)

| Key | Action |
|---|---|
| `d` | Detach and leave the session running |
| `w` | Session manager |
| `c` | Configuration plugin |
| `p` | Plugin manager |
| `l` | Layout manager |
| `a` | About Zellij |
| `s` | Share/session collaboration menu |
| `[` / `]` | Focus guest / host session |

### Locked mode (`Ctrl+g`) and Tmux mode (`Ctrl+b`)

Locked mode passes all keys to the application; only `Ctrl+g` works to return to Normal. This is the safe mode for terminal apps with conflicting shortcuts and for reading long output without triggering actions.

Tmux mode provides a familiar prefix layer for tmux users: after `Ctrl+b`, `"` splits down, `%` splits right, `c` creates a tab, `,` renames it, `p`/`n` switch tabs, `x` closes the pane, `z` toggles fullscreen, arrows/`h/j/k/l` move focus, `[` enters Scroll mode, `d` detaches, and `Space` applies the next swap layout. Pressing `Ctrl+b` again sends a literal `Ctrl+b` to the pane.

## 4. Panes, tabs and layouts in practice

- **Panes** are terminals running shells or commands. A pane can be normal, floating (overlaid), stacked (grouped panes), fullscreen or pinned. `Alt+f` toggles the floating layer; `Alt+n` opens a new pane.
- **Tabs** group panes. Each tab has its own layout; sync mode (`Ctrl+t s`) sends input to every pane in the active tab. Be careful with sync mode: typing `rm` or Ctrl-C affects every pane.
- **Swap layouts** (`Alt+[` / `Alt+]`) cycle predefined pane arrangements when the current tab shape is compatible.
- **Layouts** are KDL files applied when a session or tab starts. `-l`/`--layout` selects a named or file layout; inside an existing session, `-l` adds a **new tab** from that layout rather than replacing the current tab. `-n`/`--new-session-with-layout` always creates a new session.

A minimal layout file:

```kdl
layout {
    pane split_direction="vertical" {
        pane command="htop"
        pane {
            command "bash"
            cwd "/srv/app"
        }
    }
    pane size=1 borderless=true {
        plugin location="tab-bar"
    }
    pane size=1 borderless=true {
        plugin location="status-bar"
    }
}
```

A layout describes structure, not a saved copy of running processes: commands start fresh when the layout is applied. If you need to inspect the layout currently in use, use `zellij action dump-layout` inside the session; if you need to persist session state, enable serialization in the configuration.

## 5. CLI automation inside a session

`zellij action` sends commands to the current session; it is used by keybindings, scripts run inside a pane, and plugins. From a shell inside a Zellij pane:

```bash
# open a new pane running a command, closing when it exits
zellij run --direction right --close-on-exit -- htop

# edit a file in a new pane using $EDITOR/$VISUAL
zellij edit -d down /etc/hosts

# open a new tab with a name and layout
zellij action new-tab --name logs --layout compact

# inspect panes and tabs as JSON
zellij action list-panes --all --json
zellij action list-tabs --all --json

# send text and keys to the focused pane (or a specific pane id)
zellij action write-chars 'echo hello\n'
zellij action send-keys "Ctrl c"
zellij action send-keys -p terminal_1 "Enter"

# dump the focused pane's viewport or scrollback to a file
zellij action dump-screen --path /tmp/pane.txt
zellij action dump-screen --full --ansi --path /tmp/pane-full.txt

# rename, focus, close, detach
zellij action rename-tab logs
zellij action close-pane -p terminal_1
zellij action detach
```

`zellij action list-panes` reports pane IDs such as `terminal_1` and `plugin_2`; those IDs are the stable handles for `send-keys`, `write-chars`, `close-pane`, `dump-screen -p` and `focus-pane-id`. `zellij run -- htop` is the short form of `zellij action new-pane -- htop`; both accept direction, floating, in-place, name, cwd and close-on-exit options. `zellij edit` opens a file with your default `$EDITOR`/`$VISUAL` in a new pane.

The CLI is also how a script outside Zellij creates a background session:

```bash
zellij attach -b work -- sleep infinity   # create detached session if missing
zellij list-sessions -s
zellij attach work                        # later attach interactively
```

## 6. Configuration and paths

`zellij setup --check` prints the paths in effect. On a typical Linux setup:

| Path | Contents |
|---|---|
| `~/.config/zellij/config.kdl` | Main configuration |
| `~/.config/zellij/layouts/` | Named layout files |
| `~/.cache/zellij/` | Cache and runtime data |
| `~/.local/share/zellij/` | Plugins and data |
| `~/.local/share/zellij/plugins/` | User-provided WASM plugins |

Override paths with `--config FILE`, `--config-dir DIR`, `ZELLIJ_CONFIG_FILE`, or `ZELLIJ_CONFIG_DIR`. `zellij setup --clean` ignores the user config for one run; `zellij setup --dump-config` prints the default configuration; `zellij setup --dump-layout NAME` prints a builtin layout.

A small `config.kdl`:

```kdl
theme "default"
default_layout "compact"
mouse_mode true
scroll_buffer_size 10000

keybinds {
    normal {
        bind "Alt q" { Quit; }
    }
}
```

`keybinds` adds or overrides bindings while keeping other defaults. To replace all defaults, use `keybinds clear-defaults=true { ... }` and define every binding you need, as noted by the comment in `zellij setup --dump-config`. `zellij setup --check` shows the config directory even when no config exists; the file is loaded from `config.kdl` in that directory.

Other useful configuration keys visible in the default dump include `default_shell`, `default_cwd`, `pane_frames`, `pane_frame_style`, `auto_layout`, `session_serialization`, `scroll_buffer_size`, `simplified_ui`, `mouse_mode`, `theme_dark`/`theme_light` and `nested_session_handling` (ask/fullscreen/descend/never). Some are marked "Requires restart"; editing `config.kdl` affects new sessions, not already-running servers.

## 7. Pitfalls

- **`Ctrl+q` is not detach:** it quits Zellij. Use `Ctrl+o d` when you want processes to continue in the background.
- **Closing the terminal:** default `on_force_close` is `detach`, so the session survives a lost terminal; verify your config if you changed it.
- **Nested Zellij:** running Zellij inside a pane triggers nested-session handling; `Ctrl+o` shortcuts can be captured by the outer session. Use `nested_session_handling` or avoid nested instances.
- **`Ctrl+g` lock:** if nothing responds, you may be in Locked mode; press `Ctrl+g` once. Only that key is handled while locked.
- **`Ctrl+p` does not reach the app:** Pane mode steals it; lock mode or custom keybindings solve conflicts with editors and TUIs.
- **Sync mode in a tab:** `Ctrl+t s` broadcasts input to all panes; one typo runs in every pane. Toggle it off before normal work.
- **`-l` inside a session adds a tab:** `zellij -l file.kdl` inside an existing session adds a tab from the layout rather than replacing the session; use `-n` for a new session.
- **Layouts are not snapshots:** they recreate commands at the configured `cwd`; they do not restore shell history or process memory.
- **Plugin/data directories:** custom plugins need the right data dir and trust settings; `zellij setup --check` shows where Zellij looks.
- **Terminal font/UI issues:** missing arrow glyphs or box characters are terminal/font issues; `zellij options --simplified-ui true` or `--no-arrow-font` style options can help (see `zellij options --help`).
- **Detached sessions consume resources:** `list-sessions` shows only sessions known to the current user's runtime; orphaned sessions with heavy panes keep running until killed.
- **Copy/paste vs mouse:** Zellij mouse capture can interfere with terminal selection; hold Shift to bypass Zellij mouse handling, or configure `mouse_mode false` if you prefer selecting text directly.

## Sources

- `zellij --version` — `zellij 0.45.1`.
- `zellij --help` and subcommand help (`attach`, `list-sessions`, `run`, `edit`, `action`, `action dump-screen`, `action list-panes`, `setup`, `options`) — CLI syntax and behavior on this system.
- `zellij setup --dump-config` — default keybindings and configuration keys.
- `zellij setup --dump-layout default` and `compact` — builtin layout structure.
- `zellij setup --check` — config, cache, data, plugin and layout directories.
- No `zellij(1)` man page is installed on this system; the CLI help and generated default config are the local references.

## Related

- [[pty_vt]] — pseudo-terminals, terminal modes and the VT parser behind panes
- [[processes_signals]] — sessions, child processes, signals and exit status
- [[systemctl]] — running a detached Zellij session as a user service
- [[ssh]] — attaching to remote shells and forwarding ports alongside Zellij
- [[ss]] — inspecting sockets and listeners opened by panes or servers
- [[find]] — combine with `zellij edit`/`run` for file-oriented workflows
