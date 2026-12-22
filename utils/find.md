---
aliases:
- find cheatsheet
- find command
- GNU find
tags:
  - linux
  - cli
  - find
  - files
  - cheatsheet
---

# find: select files by walking a directory tree

> `find` evaluates an expression against every path it visits; tests filter, actions do work, and operators combine them

## 1. How the command is built

```text
find [starting-point...] [expression]
```

If no starting point is given, `find` uses `.`. The expression is a sequence of tests, actions and operators. Tests and actions can be evaluated in any order; order matters because actions such as `-prune`, `-delete` and `-quit` change what happens next.

```mermaid
flowchart TD
  start["starting-point paths"] --> options["global options<br/>-P/-L/-H, -maxdepth, -xdev"]
  options --> walk["visit next entry"]
  walk --> expr["evaluate expression left to right"]
  expr --> test{"tests and operators"}
  test -->|true| action["run action<br/>-print, -exec, -delete"]
  test -->|false| next["continue traversal"]
  action --> prune{"-prune or -delete?"}
  prune -->|yes| skip["skip subtree / depth-first order"]
  prune -->|no| next
  next --> walk
  skip --> walk
```

The three link options are chosen before traversal:

| Option | Behaviour |
|---|---|
| `-P` | Never follow symbolic links (default) |
| `-L` | Follow symbolic links; `-type l` matches only broken links |
| `-H` | Follow links only on the command line, not while walking |

`-maxdepth N` and `-mindepth N` limit the depth of directory descent. `-xdev` (or `-mount`) stays on one filesystem. `-depth` processes a directory after its contents; it is implied by `-delete`.

## 2. Expression grammar

Tests and actions are combined with operators, highest precedence first:

| Operator | Meaning |
|---|---|
| `( expr )` | grouping; quote or escape parentheses for the shell |
| `! expr`, `-not expr` | logical negation |
| `expr1 expr2`, `expr1 -a expr2` | logical AND (implicit between adjacent terms) |
| `expr1 -o expr2`, `expr1 -or expr2` | logical OR |
| `expr1 , expr2` | evaluate both, result is the second |

A subtle rule that bites beginners: implicit AND binds tighter than OR. `find . -name '*.c' -o -name '*.h' -print` prints only the `.h` files because it parses as `(-name '*.c') -o ((-name '*.h') -print)`. Add explicit actions or grouping:

```bash
find . \( -name '*.c' -o -name '*.h' \) -print
```

If no action is given, `-print` is added to the whole expression. Once you add an explicit action such as `-exec`, `-delete` or `-quit`, remember that it only runs on branches where the expression reaches it.

## 3. Common tests

| Test | Matches |
|---|---|
| `-name PATTERN` | Base name against a shell glob (quote it) |
| `-iname PATTERN` | Same, case-insensitive |
| `-path PATTERN` | Whole path against a glob; use this when matching directories |
| `-regex PATTERN` | Whole path against a regular expression (GNU) |
| `-type f`, `-type d`, `-type l` | Regular file, directory, symlink |
| `-xtype l` | Broken symlink when following links |
| `-size +10M`, `-size -1k`, `-size 512c` | Size threshold; suffixes `c` bytes, `w` words, `b` 512-byte blocks, `k`, `M`, `G` |
| `-mtime -7`, `-mmin -60` | Modified within the last 7 days / 60 minutes |
| `-atime`, `-ctime`, `-amin`, `-cmin` | Access-time and inode-status-time variants |
| `-newer FILE` | Modified more recently than `FILE` |
| `-newerXY FILE` | Compare time `X` of candidate with time `Y` of `FILE` |
| `-user NAME`, `-group NAME` | Owner or group name (or numeric ID) |
| `-uid N`, `-gid N` | Numeric owner or group ID |
| `-perm -u+w`, `-perm /o+w` | Permission tests (see below) |
| `-empty` | Empty regular file or empty directory |
| `-links +1` | More than one hard link |
| `-samefile FILE` | Same inode as `FILE` |
| `-executable` | Executable file or searchable directory for the current user |
| `-lname PATTERN` | Symlink whose target matches a glob |

### Numeric tests are not simple comparisons

- `-mtime n` counts 24-hour periods with the fractional part ignored. `-mtime +1` means at least two days ago, `-mtime 0` means within the last day.
- `-size n` rounds the file size **up** to the next chosen unit. `-size -1M` matches only empty files, while `-size -1048576c` matches files smaller than 1 MiB. Prefer explicit byte thresholds when exact boundaries matter.
- `-perm` has three forms: `-perm MODE` requires an exact match; `-perm -MODE` requires all listed bits; `-perm /MODE` requires any listed bit. `-perm +MODE` is deprecated.

## 4. Actions

| Action | Effect |
|---|---|
| `-print` | Print the path followed by a newline (default action) |
| `-print0` | Print the path followed by NUL; pair with `xargs -0` or `sort -z` |
| `-printf FORMAT` | Custom output using `%p`, `%f`, `%s`, `%m`, `%u`, `%TY-%Tm-%Td`, and `\n` |
| `-ls` | `ls -dils`-style listing |
| `-delete` | Delete the matched entry; implies `-depth`; refuses non-empty directories |
| `-exec CMD {} \;` | Run `CMD` once per path |
| `-exec CMD {} +` | Append many paths to one `CMD` invocation |
| `-execdir CMD {} \;` | Run from the directory containing the file (safer for untrusted trees) |
| `-ok CMD {} \;` | Like `-exec`, but asks first |
| `-prune` | Do not descend into a matched directory |
| `-quit` | Stop after the current path; useful with `-print -quit` |

### `-exec` forms

`\;` terminates a separate command per file. `{} +` builds a command line with many files at the end, like `xargs`; the `{}` must be immediately before `+`. Use `+` when the command accepts multiple operands and `\;` when it needs one file at a time or must place `{}` in the middle of the argument list.

`-execdir` runs the command with the file's directory as the working directory and prefixes paths with `./`; it avoids a race when the tree can change between discovery and use. For `-execdir`, make sure `PATH` does not include `.` or empty entries.

## 5. Examples

### List, filter and count

```bash
# regular files in the top two levels
find . -maxdepth 2 -type f -print

# files modified in the last 24 hours, newest first
find . -type f -mmin -1440 -printf '%T@ %p\n' | sort -nr

# files larger than 100 MiB, human-readable size and path
find /var -xdev -type f -size +100M -printf '%s %p\n' | sort -nr | head

# stack traces from the last week, case-insensitive
find . -type f -iname '*.log' -mtime -7 -print
```

### Combine tests safely

```bash
# source files, but skip build and version-control directories
find . \
  \( -name build -o -name .git -o -name node_modules \) -prune -o \
  -type f \( -name '*.c' -o -name '*.h' \) -print

# exactly two hard links, or a setuid bit set
find /usr/local -type f -links +1 -print
find /usr/local -type f -perm -4000 -print
```

`-prune` returns true, so the `-o` branch only runs for paths that were not pruned. `-delete` implies `-depth`, which makes `-prune` ineffective; do not combine them.

### Delete with a test pass first

```bash
# dry run: inspect the exact list
find ./cache -type f -name '*.tmp' -print

# delete only after the list looks right
find ./cache -type f -name '*.tmp' -delete

# remove empty directories bottom-up
find ./cache -depth -type d -empty -delete
```

`-delete` deletes files and empty directories, and it will not remove a non-empty directory. Because expression evaluation is left to right, never put `-delete` before the tests that restrict it.

### Hand results to other tools

```bash
# spaces and newlines in names are safe with NUL delimiters
find . -type f -name '*.log' -print0 | xargs -0 gzip -9

# batch execution; many files per command line
find . -type f -name '*.c' -exec grep -nH 'TODO' {} +

# one file at a time, safer directory context
find . -type f -name '*.tmp' -execdir rm -- {} \;

# stop at the first matching path
find / -name 'libfoo.so*' -print -quit 2>/dev/null
```

### Custom reports

```bash
# path, type, mode and size
find . -maxdepth 2 -printf '%y %m %8s %p\n'

# files not owned by a user, with NUL-safe output
find /srv -xdev ! -user root -print0 | xargs -0 -r ls -ld --
```

## 6. Pitfalls

- **Forgetting quotes:** `-name *.log` is expanded by the shell before `find` sees it. Quote globs and regexes.
- **`-name` does not match directories in a path:** it matches the base name only; use `-path` or `-wholename` for path components.
- **Default `-print` disappears when you add another action:** `find . -name x -exec ...` prints nothing unless you add `-print` or make the action the printer.
- **Wrong side of `-o`:** only the right branch gets the action unless you group the tests.
- **`-delete` before tests:** deletes more than intended; test with `-print` first and keep the same expression order.
- **`-prune` with `-delete`:** `-delete` turns on `-depth`, so `-prune` no longer prevents descent.
- **Following symlinks accidentally:** use `-L` only when you understand loops and target matching; default `-P` is safer.
- **Newlines in names:** `-print | xargs` breaks on whitespace/newlines; use `-print0 | xargs -0`.
- **`-size` and `-mtime` rounding:** negative thresholds need explicit units or minutes.
- **Slow `-exec ... \;`:** one process per file; prefer `-exec ... {} +` or `-print0 | xargs -0`.

## Sources

- `man 1 find` — GNU findutils 4.11.0, including `EXAMPLES`, `TESTS`, `ACTIONS`, `OPERATORS`, and `UNUSUAL FILENAMES`.
- `man 1 xargs` — separator, batching and exit-status rules used in the examples.
- `find --version` — `find (GNU findutils) 4.11.0-modified`.

## Related

- [[grep]] — search the text of files selected by `find`
- [[xargs]] — safe batching for the `-print0` output
- [[sed]] — edit files matched by `find` in place
- [[tar]] — archive a selected tree
- [[rsync]] — copy selected trees with filters and resume
- [[vfs]] — inode, dentry and filesystem details behind traversal
