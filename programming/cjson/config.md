---
aliases:
- cJSON configuration
- hot reload on mtime
- JSON config and themes
- UI state persistence
tags:
  - cjson
  - json
  - configuration
  - hot-reload
  - c
  - cheatsheet
---

# cJSON configuration: one file, defaults in code, reload without losing state
> parse into a new tree, validate, swap, and re-derive everything that depends on it — panes stay alive

## 1. What the configuration holds

A single JSON file carries every user-tunable value: font family and size, theme colors, keybindings, and a few layout defaults. Two rules keep that file usable:

- **defaults live in code**, not in the file. A missing key is a fallback, never an error. A file written for an older version keeps working with a newer binary.
- **one format for everything.** A theme file is a JSON object with the same keys as the `theme` section of the main file, parsed by the same code. A separate theme syntax means a second parser and a second set of bugs.

cJSON is a small single-file JSON parser: `cJSON_Parse` returns a tree of `cJSON` nodes, every lookup is a linear scan of an object's children, and the tree is freed with a single `cJSON_Delete`. That is exactly the right size for a configuration file read a few times per session.

## 2. Schema and defaults

```json
{
  "font": {
    "family": "monospace",
    "size_px": 14,
    "line_spacing": 1.2
  },
  "theme": {
    "background": "#101014",
    "foreground": "#d8d8d8",
    "accent": "#8ecbff"
  },
  "keybindings": [
    { "mods": ["ctrl"], "key": "t", "action": "pane.new" },
    { "mods": ["alt"], "key": "h", "action": "pane.focus_left" }
  ],
  "ui": {
    "sidebar_width": 220,
    "scrollback": 10000
  }
}
```

The corresponding defaults in C are a statically initialized struct with exactly these fields, so the merge step is mechanical: for each field, if the JSON provided a valid value, overwrite; otherwise keep the compiled value.

Numbers are `double` inside cJSON. Integers beyond 2^53 lose precision, and `valueint` is a truncated `int`; for pixel sizes and counts validate the range after reading and store into an `int` explicitly.

### Merge semantics

The merge is field-by-field, not tree-by-tree. Copying the parsed node over the default struct would make an absent key indistinguishable from an explicit `null`, and cJSON does not track whether a key was written. The loader walks the schema it knows — font family, font size, line spacing, every color, every binding — and writes only fields that are present and valid. Consequences:

- a key added to the schema later starts with its compiled default, so an old file keeps working;
- an explicit `null` is treated as "not provided", which is what most users mean;
- the merged result is a plain struct with no pointers into the JSON tree, so the tree is deleted immediately after the merge and the config does not pin the file's memory.

The same rule applies to a theme object loaded from a separate file: merge over compiled defaults, then delete the tree.

## 3. Parsing

```c
#include <cjson/cJSON.h>          /* path depends on the package layout */

static cJSON *config_parse(const char *buf, size_t len)
{
	cJSON *root = cJSON_ParseWithLength(buf, len);
	if (!root) {
		const char *at = cJSON_GetErrorPtr();
		fprintf(stderr, "config: parse error near: %.40s\n",
		        at ? at : "(unknown)");
	}
	return root;
}
```

Lookups must be case-sensitive and type-checked:

```c
static int cfg_int(const cJSON *obj, const char *key, int fallback)
{
	const cJSON *it = cJSON_GetObjectItemCaseSensitive(obj, key);
	return cJSON_IsNumber(it) ? it->valueint : fallback;
}

static const cJSON *cfg_obj(const cJSON *obj, const char *key)
{
	const cJSON *it = cJSON_GetObjectItemCaseSensitive(obj, key);
	return cJSON_IsObject(it) ? it : NULL;
}
```

- `cJSON_GetObjectItem` compares case-*insensitively*; with it, `"Font"` silently matches `"font"` and a typo becomes a supported spelling. Use the case-sensitive variant for every schema key.
- `cJSON_IsString`, `cJSON_IsNumber`, `cJSON_IsBool`, `cJSON_IsArray`, `cJSON_IsObject` all accept `NULL` and return false, so a missing key and a wrong type collapse into the fallback path — log which one it was, or the user gets no feedback.
- booleans are a distinct node type in modern cJSON; do not test `valueint` for a flag.
- duplicate keys are accepted and the last one wins; JSON has no comments and no trailing commas, and cJSON follows the spec.

`cJSON_Delete(root)` frees the whole tree. Strings produced by `cJSON_Print` must be released with `cJSON_free`, not `free`, unless the library was built with the default allocators.

## 4. Themes in the same format

A theme file is a bare object with the color keys:

```json
{ "background": "#101014", "foreground": "#d8d8d8", "accent": "#8ecbff" }
```

Merge it over the *compiled defaults*, not over the currently active theme. Merging over the active theme makes removal impossible: deleting a key from the file changes nothing because the old value is still in the base. Colors are validated as `#rrggbb` or `#rrggbbaa` and rejected (with the field name) otherwise; an invalid color must not become black by accident.

Derived colors — selection background, dim foreground, cursor — are computed from the base set in code, so a theme file only carries what a user would actually pick.

## 5. Keybinding tables

Keybindings are a table, not a chain of conditionals:

- **normalize on load**: modifiers to a bitmask, key to a canonical keysym or keycode, action to an enum;
- **last definition wins** for the same chord, and log which earlier action was overridden;
- **unknown action names are warnings, not errors** — a config written for a newer version loses one binding instead of failing to start;
- **an explicit empty action unbinds** a default chord, which is the only way to remove a built-in binding.

Dispatch walks the table by `(mods, key)`; with `mods` as a sorted mask the lookup is a compare, not a search. Multi-key chords need a prefix table and a timeout, and the timeout must be driven by the same timer that drives other deferred input, or a half-typed chord swallows the next keystroke.

Key names come from the keymap layer ([[xkbcommon]]); store the keysym value, not a string, once parsed.

## 6. UI state persistence

State that changes constantly does not belong in the configuration file:

- **separate file**, written by the application, never hand-edited;
- contents: pane layout tree, pane identifiers, active pane, scroll offsets, window geometry;
- written atomically — write a temporary file in the same directory, `fsync`, `rename` — because a crash mid-write otherwise leaves an unparseable state file;
- written on a debounce (a second of inactivity) and at exit, not on every keystroke.

Keeping state out of the config prevents the reload loop described in section 9: if the application rewrites the file the watcher is watching, it reloads its own write.

## 7. Hot reload by mtime

Polling `stat` is enough and has no dependency:

```c
static int config_stamp(const char *path, struct timespec *out)
{
	struct stat st;
	if (stat(path, &st) != 0)
		return -1;
	*out = st.st_mtim;
	return 0;
}

/* called from the main loop, roughly once per second */
static void config_poll(struct config_state *cs)
{
	struct timespec now;

	if (config_stamp(cs->path, &now) != 0)
		return;
	if (now.tv_sec == cs->stamp.tv_sec && now.tv_nsec == cs->stamp.tv_nsec)
		return;

	cs->stamp = now;
	config_reload(cs);          /* parse, validate, apply */
}
```

Details that decide whether this works in practice:

- compare `st_mtim` (seconds and nanoseconds), not `st_mtime` alone; a fast editor writes twice in the same second;
- editors that save by writing a temporary file and renaming produce a new inode and a new mtime, which the poll catches; the path is resolved on every poll, so no decision depends on the old inode;
- a reload can start while the file is half-written. Read, and on a parse error retry once after a short delay before reporting failure;
- `inotify` is the alternative, but it adds a dependency, needs a watch per directory, and behaves differently on network filesystems. One `stat` per second costs nothing.

The read itself is bounded, because the file is user-controlled:

```c
/* sketch: read a config file with a hard size cap */
static char *config_read(const char *path, size_t *len)
{
	enum { MAX_CONFIG = 1 << 20 };
	struct stat st;
	if (stat(path, &st) != 0 || st.st_size > MAX_CONFIG)
		return NULL;

	FILE *f = fopen(path, "rb");
	if (!f)
		return NULL;

	char *buf = malloc((size_t)st.st_size);
	size_t n = buf ? fread(buf, 1, (size_t)st.st_size, f) : 0;
	fclose(f);

	if (!buf || n != (size_t)st.st_size) {
		free(buf);
		return NULL;
	}
	*len = n;
	return buf;
}
```

`cJSON_ParseWithLength` takes the buffer length, so the parser does not need a terminating zero — but it still treats the input as text, so a file with a stray NUL is rejected as a parse error rather than silently truncated.

## 8. Applying a reload without losing panes

A reload is not a restart. The order below is what keeps running processes and their scrollback intact:

```mermaid
flowchart TD
  poll["stat: mtime changed"] --> read["read the file (bounded size)"]
  read --> parse["cJSON parse into a new tree"]
  parse --> valid{"types and names valid?"}
  valid -- no --> keep["keep the old config, log the error"]
  valid -- yes --> merge["merge over compiled defaults"]
  merge --> swap["swap the config pointer"]
  swap --> fonts["reload fonts if metrics changed"]
  fonts --> theme["re-derive theme colors"]
  theme --> keys["rebuild the keybinding table"]
  keys --> layout["relayout panes, same pane ids"]
```

Consequences of that order:

- **validate before swapping.** A partially applied config is worse than an unparsed one: the UI is in a state no file describes.
- **fonts**: a size change reloads faces and remeasures cell metrics ([[freetype_fontconfig]]); glyphs are not scaled, so the grid changes with the font, not after it.
- **panes keep their identity.** A pane is found by a stable id that survives reload; the reload changes its rectangle and its column/row counts, and sends `TIOCSWINSZ` to the pty so the program inside gets `SIGWINCH` like a normal terminal resize ([[pty_vt]]). Recreating the pane would kill the shell.
- **keymaps rebuild before relayout**, so a keystroke arriving during the relayout is dispatched against the new table rather than the old one.
- reads of the active config happen on one thread; the swap is a pointer store, and readers either run on the same thread or take a lock for the duration of one frame.

## 9. Failure modes

- **Typo silently accepted** — case-insensitive lookup, or a type mismatch folded into the fallback without a message. Log key, expected type, fallback used.
- **Config reloads in a loop** — the application writes UI state into the watched file; separate the files.
- **Reload kills running programs** — panes were rebuilt instead of relaid out; key the layout by pane id.
- **Half-written file applied** — no debounce or retry; treat a parse error as "keep the old config" and retry once.
- **Theme edits ignored** — the theme was merged over the active theme rather than over defaults, so deleted keys persist.
- **Huge file freezes the UI** — read with a size cap (a configuration is kilobytes, not megabytes) and reject beyond it.
- **Reload only works on the second save** — the mtime was stored before parsing, so a write during the parse is missed; store the stamp after a successful read.
- **Unknown action aborts startup** — an action name from a newer version was treated as fatal; warn and skip.

## Related

- [[freetype_fontconfig]] — font matching and metrics re-applied after a reload
- [[pty_vt]] — pane identity, `TIOCSWINSZ` and `SIGWINCH` on relayout
- [[xkbcommon]] — keysyms behind the keybinding table
- [[args_dispatcher]] — the same table-driven dispatch idea applied to command lines
- [[cmake]] — locating cJSON and the other optional dependencies
- [[offscreen]] — the pane hosting a browser, whose settings are deliberately *not* hot-reloadable
