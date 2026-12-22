---
aliases:
- sed cheatsheet
- sed command
- GNU sed
- stream editor
tags:
  - linux
  - cli
  - sed
  - text
  - regex
  - cheatsheet
---

# sed: stream editing with addresses and substitutions

> `sed` reads input one line at a time, edits a pattern space, optionally uses a hold space, and writes the result — one pass, no interactive editor

## 1. The execution model

`sed` is a non-interactive stream editor. Each input line is placed in the **pattern space**; the script's commands run against it; unless printing is suppressed, the pattern space is printed at the end of the cycle. A second buffer, the **hold space**, survives between lines and is used for multi-line logic.

```mermaid
flowchart TD
  read["read next line into pattern space"] --> addr{"address matches?"}
  addr -->|no| auto{"-n quiet?"}
  addr -->|yes| cmd["run commands:<br/>s, p, d, a, i, c, h, ..."]
  cmd --> auto
  auto -->|yes| next["next cycle"]
  auto -->|no| print["auto-print pattern space"]
  print --> next
  next -->|more input| read
  cmd -->|d / D / q| next
  cmd -->|h / H / x| hold["hold space<br/>persists across lines"]
  hold --> next
```

Useful invocation forms:

```bash
sed -n '10,20p' file              # print lines 10 through 20
sed -E 's/(foo|bar)/baz/g' file   # one script with extended regexes
sed -e 's/a/b/' -e 's/c/d/' file  # multiple commands
sed -f script.sed file            # commands from a file
sed -i.bak 's/foo/bar/g' file     # edit in place, keep file.bak
```

| Option | Meaning |
|---|---|
| `-n`, `--quiet`, `--silent` | Suppress automatic printing; only explicit `p` prints |
| `-e SCRIPT` | Add a script fragment; repeatable |
| `-f FILE` | Read script from `FILE` |
| `-i[SUFFIX]` | Edit files in place; with `SUFFIX`, keep a backup (GNU) |
| `-E` | Use extended regular expressions |
| `-r` | GNU alias for `-E`; less portable |
| `-s` | Treat files as separate streams instead of one concatenated stream |
| `-z` | Use NUL instead of newline as the record separator |
| `-u` | Unbuffered output; useful for pipes |
| `--follow-symlinks` | Follow symlinks when editing in place (GNU) |

## 2. Addressing

Every command can be prefixed by an address or a range:

| Address | Selects |
|---|---|
| `n` | Line number `n` |
| `$` | Last line |
| `/regexp/` | Lines matching `regexp` |
| `\cREGEXc` | Same, with another delimiter `c` |
| `first~step` | Lines `first`, `first+step`, ... (GNU) |
| `addr1,addr2` | From the line matching `addr1` through the line matching `addr2` |
| `addr1,+N` | `addr1` and the next `N` lines (GNU) |
| `addr1,~N` | From `addr1` to the next line number divisible by `N` (GNU) |
| `!addr` | Negate the address |

Ranges are useful for configuration blocks. `sed -n '/^\[server\]/,/^\[/p'` prints from `[server]` through the next section header, including that header; use `q` or a more precise end pattern if the trailing header should be omitted.

```bash
# delete comments and blank lines
sed -E '/^[[:space:]]*#/d; /^[[:space:]]*$/d' config.ini

# print a named section without printing the rest
sed -n '/^\[database\]/,/^\[/p' app.ini

# change only lines 5..10
sed '5,10s/old/new/' file
```

## 3. Commands you will use

| Command | Effect |
|---|---|
| `s/re/rep/flags` | Substitute in the pattern space |
| `p` | Print the pattern space |
| `d` | Delete the pattern space and start the next cycle |
| `D` | Delete through the first newline; restart without reading |
| `a text` | Append text after the current line (GNU one-line form) |
| `i text` | Insert text before the current line (GNU one-line form) |
| `c text` | Replace the selected line(s) with text |
| `y/abc/xyz/` | Translate characters pairwise |
| `q [code]` | Quit without reading more input |
| `n`, `N` | Read the next line into the pattern space; `N` appends |
| `h`, `H`, `g`, `G`, `x` | Copy/append/swap between pattern and hold spaces |
| `r FILE`, `w FILE` | Append a file's contents, or write the pattern space to a file |
| `=`, `l` | Print line number, or list the line with escapes |
| `:label`, `b label`, `t label` | Labels and branches for loops |

`d`, `D` and `q` end or restart the current cycle, so commands after them do not run for that line. `a`, `i` and `c` take text; GNU sed accepts `sed '1i header' file` while POSIX form needs a backslash-newline. In scripts that must run on BSD sed, use the explicit newline form or `sed -e '1i\' -e 'header'`.

## 4. Substitution in detail

```text
s/regexp/replacement/flags
```

The replacement can use `&` for the whole match and `\1` through `\9` for parenthesized groups. Any delimiter can follow `s`; choose `|` or `#` when the pattern contains slashes.

| Flag | Effect |
|---|---|
| `g` | Replace every match on the line, not just the first |
| `p` | Print the pattern space if a substitution happened |
| `N` | Replace only the Nth match |
| `i` or `I` | Case-insensitive matching (GNU) |
| `m` or `M` | Multiline mode for `^`/`$` (GNU) |
| `w file` | Write the pattern space to `file` if substituted |
| `e` | Execute the pattern space as a command (GNU; avoid with untrusted input) |

```bash
# first occurrence per line
sed 's/foo/bar/' file

# all occurrences, case-insensitive, in place with a backup
sed -i.bak -E 's#/usr/local#/opt#g; s/foo/bar/Ig' file

# & refers to the whole match; \1 refers to a group
sed -E 's/([0-9]{4})-([0-9]{2})-([0-9]{2})/\3.\2.\1/' dates.txt

# print only changed lines
sed -n 's/old/new/p' file
```

Escaping is the main source of bugs. A literal backslash in a replacement is `\\`; a literal `&` is `\&`; a newline in GNU sed can be inserted with `\n` in the replacement, but BSD sed may require a literal newline after a backslash.

## 5. Multiline and hold-space patterns

`N` appends the next input line to the pattern space, separated by a newline. This enables joins and paragraph processing, at the cost of GNU/POSIX differences.

```bash
# join all lines into one long line
sed ':a;N;$!ba;s/\n/ /g' file

# print even-numbered lines (skip odd, print the next)
sed -n 'n;p' file

# double-space a file (GNU)
sed G file
```

The `:a;N;$!ba;s/\n/ /g` loop works because `:a` labels the loop, `N` reads the next line, `$!ba` branches back until the last line, and the final `s` replaces all newlines. For large files, `tr '\n' ' '` or `awk` is usually simpler and faster; use hold-space scripts only when the line-oriented model genuinely helps.

A safer multiline example is joining continuation lines that end with `\`:

```bash
sed -E ':loop; /\\$/ { N; s/\\\n//; bloop }' file
```

## 6. Examples

```bash
# replace a value only in a named section
sed -i '/^\[server\]/,/^\[/ s/^port=.*/port=8080/' server.ini

# add a header before line 1 (GNU one-line form)
sed '1i # generated file -- do not edit' file

# delete trailing carriage returns (CRLF -> LF)
sed -i 's/\r$//' file

# print line numbers of non-empty lines
sed -n '/[^[:space:]]/=' file

# strip whitespace at both ends (GNU)
sed -E 's/^[[:space:]]+//; s/[[:space:]]+$//' file

# replace text in every Markdown file, with backups
sed -i.bak 's/TODO/DONE/g' ./*.md

# read a replacement block from a file after the first line
sed '1r header.txt' file
```

## 7. Pitfalls

- **`s///` replaces only the first match:** add `g` for all occurrences.
- **Regex flavor:** default BRE requires `\(` `\)` for groups and `\+` for one-or-more; use `-E` for ERE.
- **Delimiter collisions:** paths contain `/`; use `s|old|new|` or `s#old#new#`.
- **`-i` is GNU/BSD-incompatible:** GNU accepts `-i.bak`; macOS/BSD may need `-i ''` for no backup. Also `-i` edits files through temporary files, not an atomic rename in every edge case; plan permissions and symlinks.
- **`a`/`i`/`c` syntax differs:** test portability before putting one-liners in scripts.
- **`-n` hides everything:** with `-n`, an `s` only prints if you add `p`.
- **Line ranges keep scanning:** `addr1,addr2` reopens when `addr1` matches again; a regex start can match multiple times. Use `q` or more specific addresses when needed.
- **Greedy regexes:** `.*` in `s/.*foo/bar/` eats as much as possible; use `[^ ]*` or ERE refinements.
- **Newlines:** sed works on one line unless `N`/`-z` is used; do not expect `.` to match a newline by default.
- **In-place edits with `find`:** combine `find ... -exec sed -i ... {} +` carefully; test the selection first.

## Sources

- `man 1 sed` — GNU sed 4.10: `COMMAND SYNOPSIS`, `-i`, `-E`, substitution, addresses and hold-space commands.
- `sed --version` — `sed (GNU sed) 4.10`.
- `man 1 find` — safe batch composition with `-exec ... {} +` used in examples.

## Related

- [[grep]] — select lines before editing them
- [[awk]] — structured field processing when line substitution is not enough
- [[find]] — locate files for batch `sed -i` work
- [[xargs]] — feed file lists safely into editing commands
- [[vfs]] — file replacement and metadata changes behind in-place edits
- [[stdio_and_files]] — buffered file I/O and why in-place editing uses temporary files
