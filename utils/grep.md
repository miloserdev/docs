---
aliases:
- grep cheatsheet
- grep command
- GNU grep
tags:
  - linux
  - cli
  - grep
  - text
  - regex
  - cheatsheet
---

# grep: search text with regular expressions

> `grep` selects lines that match a pattern; it is a filter first, a recursive file searcher second, and its exit status is part of the interface

## 1. Basics and regex modes

```text
grep [OPTIONS] PATTERN [FILE...]
```

With no file operands, `grep` reads standard input. A single file operand prints matching lines without a filename prefix; multiple files add `file:line:` prefixes automatically. Use `-H`/`-h` to force or hide filenames and `-n` to add 1-based line numbers.

`grep` understands three regular-expression modes:

| Mode | Option | Use |
|---|---|---|
| Basic regular expression (BRE) | default | Historical syntax; `+`, `?`, `|`, `()` need backslashes |
| Extended regular expression (ERE) | `-E` | Predefined classes, alternation and groups without backslash clutter |
| Fixed strings | `-F` | Literal strings only; no regex metacharacters |
| Perl-compatible | `-P` | Lookarounds, `\d`, non-greedy quantifiers; not always built in |

Use `-E` for readable patterns and `-F` when the input is a literal string (paths, brackets, `.` in hostnames). `egrep` and `fgrep` are historical aliases; prefer `grep -E` and `grep -F`. A pattern beginning with `-` must be protected:

```bash
grep -- '-needle' file.txt
grep -e '-needle' file.txt
```

## 2. Matching control

| Option | Effect |
|---|---|
| `-i` | Case-insensitive matching |
| `-v` | Invert: select non-matching lines |
| `-w` | Match a whole word |
| `-x` | Match the whole line |
| `-e PATTERN` | Add a pattern; repeat for multiple alternatives |
| `-f FILE` | Read one pattern per line from `FILE` |
| `-m NUM` | Stop after `NUM` matching lines per file |
| `-q` | Quiet; exit on first match without printing |

Multiple `-e` patterns are OR-ed. `-f` is useful for blocklists and allowlists; combine it with `-F` when the patterns are literal strings. `-v` with `-f` means "lines matching none of these patterns".

## 3. Output selection

| Option | Effect |
|---|---|
| `-n` | Prefix line numbers |
| `-H`, `-h` | Always / never print the filename |
| `-o` | Print only the matching text, one match per line |
| `-c` | Count matching lines per file |
| `-l`, `-L` | Print names of files with / without any match |
| `-A N`, `-B N`, `-C N` | Trailing, leading, or equal context lines |
| `--group-separator=SEP` | Change the separator between context groups |
| `-Z` | NUL-terminate filenames (for `xargs -0`) |
| `--color=auto` | Highlight matches on a terminal |
| `--line-buffered` | Flush each line; useful in long pipelines |

`-c` counts **lines**, not occurrences. To count occurrences, use `-o` and count the output lines:

```bash
grep -oE '[0-9]+' log.txt | wc -l
```

`-A`, `-B` and `-C` have no effect with `-o`; `grep` warns about that combination. `-l` stops scanning a file after the first match, so it is often much faster than printing every match.

## 4. Files and directories

| Option | Effect |
|---|---|
| `-r`, `--recursive` | Recurse into directories; follows symlinks only on the command line |
| `-R`, `--dereference-recursive` | Recurse and follow all symlinks |
| `--include=GLOB` | Search only files whose base name matches |
| `--exclude=GLOB` | Skip files whose base name matches |
| `--exclude-dir=GLOB` | Skip directories whose base name matches |
| `-I` | Treat binary files as not matching |
| `-a` | Treat binary files as text |
| `--binary-files=TYPE` | `binary` (default), `text`, or `without-match` |

The include/exclude options apply to recursive searches and to files on the command line; the last matching rule wins, and if only `--include` was given, non-matching files are skipped. Hidden files are searched when recursing; exclude them explicitly if needed.

```bash
# search source, skipping build output and VCS metadata
grep -rnE --include='*.c' --include='*.h' \
  --exclude-dir=.git --exclude-dir=build --exclude-dir=node_modules \
  'TODO|FIXME' src/

# list only file names, NUL-safe for xargs
grep -rlZ --exclude-dir=.git 'deprecated' . | xargs -0 wc -l

# fixed string with regex metacharacters
grep -Fn 'a.b[0].conf' config.txt
```

## 5. Exit status and pipelines

`grep` has three meaningful exit codes:

| Code | Meaning |
|---:|---|
| `0` | At least one line was selected |
| `1` | No line was selected |
| `2` | An error occurred (bad option, unreadable file, bad regex) |

This makes `grep -q` a condition in shell scripts:

```bash
if grep -q '^root:' /etc/passwd; then
  echo "root entry present"
fi

grep -q 'ready' service.log || exit 1
```

`set -e` turns exit code 1 into an error; guard expected no-match cases with `if`, `|| true`, or `|| :`. In a pipeline, `grep` may get `SIGPIPE` when the downstream consumer exits early, which is normal. `grep -q` exits as soon as it finds a match, which can also close the pipe early.

```mermaid
flowchart TD
  input["input lines/file"] --> match{"pattern matches?"}
  match -->|yes| select["select line"]
  match -->|no| skip["next line"]
  select --> out["print / count / -l / -q"]
  out --> status{"any selected?"}
  status -->|yes| zero["exit 0"]
  status -->|no| one["exit 1"]
  input --> error{"read or regex error?"}
  error -->|yes| two["exit 2<br/>unless -q already matched"]
```

`-q` overrides the error status when a match was found: the man page states that with `-q`, a selected line gives exit status 0 even if an error occurred. Check errors separately if that distinction matters.

## 6. Examples

```bash
# lines with a timestamp, case-insensitive
grep -in 'error\|warning' app.log

# exact whole line in a configuration file
grep -Fx 'nameserver 1.1.1.1' /etc/resolv.conf

# show three lines after a panic
grep -n -A3 'Kernel panic' /var/log/kern.log

# unique matches instead of whole lines
grep -oE '[[:alnum:]_.-]+@[[:alnum:]_.-]+' mail.txt | sort -u

# patterns with special characters and whitespace
printf '%s\n' 'a.b' 'a-b' | grep -E '^a[.-]b$'

# recursive search with a context window and file names only
grep -rHn -C2 'TODO' --include='*.md' .

# count non-matching lines
grep -vc '^#' /etc/hosts
```

## 7. Pitfalls

- **Glob vs regex:** `grep '*.log'` is parsed as a regular expression (`*` is a quantifier), not as a filename glob. Use shell globs for paths and regexes for content.
- **BRE surprises:** `+`, `?`, `{n}`, `|` and parentheses need backslashes in the default mode; use `-E` to avoid this.
- **`-c` counts lines:** a line with three matches counts as one; use `-o | wc -l` for occurrences.
- **Binary files:** default output may print "binary file matches" instead of lines; use `-I` to skip or `-a` with care.
- **Leading dash:** patterns starting with `-` are parsed as options unless protected by `--` or `-e`.
- **Ignoring hidden files and excluded directories:** recursive search includes dotfiles by default; use `--exclude-dir` for `.git`, build output and caches.
- **`set -e` and exit code 1:** no match is not an error for `grep`, but it is an error for `set -e`; use `grep -q ... || true` or an `if`.
- **`-P` portability:** PCRE support is a compile-time option; use `-E` if the target may be a minimal system.
- **Locale-dependent classes:** ranges such as `[a-z]` depend on locale; use `[[:lower:]]` or `LC_ALL=C` for stable byte/ASCII behaviour.

## Sources

- `man 1 grep` — GNU grep 3.12, sections `OPTIONS`, `REGULAR EXPRESSIONS`, `EXIT STATUS`, `File and Directory Selection`.
- `grep --version` — `grep (GNU grep) 3.12-modified`.
- `man 1 xargs` — `-0`/NUL-safe composition used in examples.

## Related

- [[find]] — choose files by metadata before searching their contents
- [[sed]] — substitute, delete and restructure the selected lines
- [[awk]] — aggregate fields from matching records
- [[xargs]] — feed matching file names into commands safely
- [[fd_and_poll]] — filters, pipes and file descriptors at the system-call level
- [[vfs]] — how `grep -r` walks directories and inodes
