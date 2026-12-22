---
aliases:
- xargs cheatsheet
- xargs command
- GNU xargs
tags:
  - linux
  - cli
  - xargs
  - pipelines
  - cheatsheet
---

# xargs: turn stdin items into command arguments

> `xargs` reads items from standard input, groups them into argument lists, and executes a command once per list — or in parallel with `-P`

## 1. The data flow

```text
xargs [option...] [command [initial-argument...]]
```

By default, input items are separated by blanks (spaces, tabs, newlines) with shell-like quotes and backslashes; this breaks on filenames containing spaces or newlines. Use `-0` when the producer can emit NUL separators (`find -print0`, `grep -lZ`, `printf '%s\0'`). With no command, `xargs` runs `echo`.

```mermaid
flowchart LR
  producer["producer<br/>find -print0<br/>grep -lZ"] --> input["stdin bytes"]
  input --> split{"separator mode"}
  split -->|default| whitespace["blanks/newlines<br/>quotes and backslash"]
  split -->|"-0"| nul["NUL bytes<br/>everything literal"]
  whitespace --> batch["batch items<br/>-n, -L, -s"]
  nul --> batch
  batch --> workers["run command<br/>up to -P processes"]
  workers --> status["exit status<br/>0, 123, 124, ..."]
```

## 2. Item separation

| Option | Behaviour |
|---|---|
| `-0`, `--null` | Items end at NUL; quotes and backslashes are literal |
| `-d DELIM`, `--delimiter=DELIM` | Use one character or C-style escape as separator; disables quote handling |
| `-a FILE`, `--arg-file=FILE` | Read items from `FILE` instead of stdin |
| `-E STR`, `--eof=STR` | Stop at a line equal to `STR`; use `-E ""` to ensure no EOF string |
| `-r`, `--no-run-if-empty` | Do not run the command if input has no nonblank items |

`-0` is the safe default for filenames. `-d '\n'` is useful for newline-separated lists, but it still treats every character literally; it cannot represent a newline inside an item. GNU `xargs` has no default EOF string; other implementations may use a default end-of-file marker, so use `-E ""` when portability requires none.

## 3. Batching and parallelism

| Option | Effect |
|---|---|
| `-n N`, `--max-args=N` | Use at most `N` arguments per invocation |
| `-L N`, `--max-lines=N` | Use at most `N` nonblank input lines per invocation |
| `-s N`, `--max-chars=N` | Cap the command-line length in characters |
| `-P N`, `--max-procs=N` | Run up to `N` commands concurrently; `0` means as many as possible |
| `-x`, `--exit` | Abort if the size limit is exceeded instead of using fewer args |
| `-I STR`, `--replace=STR` | Replace `STR` in the command template with one input item; implies `-L 1` and `-x` |
| `-t`, `--verbose` | Print each command line to stderr before running it |
| `-p`, `--interactive` | Prompt before each command; implies `-t` |
| `-o`, `--open-tty` | Reopen stdin as `/dev/tty` for the child command |

`-n`, `-L` and `-I` are mutually exclusive; the last one on the command line wins (with the special exception that `-n 1` after `-I` is ignored because it already means one item). For `-P` to actually parallelize, use `-n 1` or `-I`; otherwise `xargs` may batch all items into a single invocation and spawn only one process.

When multiple children write to the same stdout, their output can interleave or arrive out of order. Have each child write to its own file, or use a lock if output must be ordered.

`SIGUSR1` increases and `SIGUSR2` decreases the number of allowed processes while `xargs` runs with `-P`; the change cannot exceed the implementation limit or drop below one.

## 4. `-I` replacement

`-I` inserts an item wherever the replacement string appears in the command arguments. It is common with commands that need the item in a fixed position, not appended to the end:

```bash
printf '%s\n' a b c | xargs -I{} echo "item: {}"
find . -name '*.conf' -print0 | xargs -0 -I{} cp -- {} /backup/
```

Because `-I` uses one input item per invocation, it is slower for large lists but predictable. Do not use `-I` with `-n` or `-L`; choose one strategy.

When a command needs a shell pipeline per item, pass the item as a positional argument rather than pasting it into the shell script:

```bash
find . -type f -name '*.log' -print0 |
  xargs -0 -r -I{} sh -c 'wc -l -- "$1"' _ {}
```

The `{}` becomes `$1`, so spaces and shell metacharacters in the filename are not re-parsed as shell syntax.

## 5. Examples

```bash
# list candidates first, then delete them
find ./tmp -depth -type d -empty -print
find ./tmp -depth -type d -empty -print0 | xargs -0 -r rmdir --

# compress files in parallel, one file per process
find . -type f -name '*.log' -print0 | xargs -0 -r -P 4 -n 1 gzip -9

# run a command with no arguments when the input is empty? -r avoids that
printf '' | xargs -r echo "should not run"

# inspect commands before execution
find . -maxdepth 1 -name '*.bak' -print0 | xargs -0 -t rm --

# use a file as the item source; stdin stays available to the child
xargs -a paths.txt -I{} wc -l {}

# cap arguments when a command has a strict per-invocation limit
find . -type f -print0 | xargs -0 -n 100 md5sum

# prompt for each deletion
find ./cache -type f -print0 | xargs -0 -p rm --
```

## 6. Exit status

| Exit code | Meaning |
|---:|---|
| `0` | Success; all invoked commands exited 0 |
| `123` | Some command exited with a status other than 0 or 255 |
| `124` | A command exited with status 255; `xargs` stops immediately and reads no more input |
| `125` | A command was killed by a signal |
| `126` | The command could not be invoked |
| `127` | The command was not found |
| `1` | Other `xargs` error (for example, usage error) |

`xargs` runs the command directly with `execvp(2)`, not through a shell. Shell pipeline operators, redirections and globbing in the command string need an explicit `sh -c`. If any invoked command returns 255, `xargs` stops immediately, which is useful for fail-fast scripts.

## 7. Pitfalls

- **Whitespace/quote parsing by default:** filenames with spaces, quotes or newlines are split incorrectly. Use `-0` with a NUL-producing source.
- **Forgetting `-r`:** with empty input, the command still runs once with no items. `printf '' | xargs echo` prints an empty line; add `-r`.
- **`-P` without `-n` or `-I`:** one large invocation is created, so no parallel work happens. Use `-n 1` or per-item commands.
- **Output interleaving:** parallel children share stdout; write to distinct files or synchronize.
- **Shell injection from `-I`:** do not place `{}` inside a `sh -c` script string; pass it as `$1`.
- **Missing command boundary:** append `--` when the generated arguments could start with `-` and the command supports end-of-options.
- **`-0` mismatch:** the producer and `xargs` must agree on NUL separation; `find -print` without `-0` still emits newlines.
- **Ignoring exit status:** scripts should check `xargs` return values, especially 123/124; a failing child does not always stop later batches.
- **Huge item counts:** `xargs` adapts to `ARG_MAX` and `-s`, but very long single items or environment size can still hit limits; inspect with `--show-limits`.

## Sources

- `man 1 xargs` — GNU findutils 4.11.0: options, `EXAMPLES`, `EXIT STATUS`, `STANDARDS CONFORMANCE`.
- `xargs --version` — `xargs (GNU findutils) 4.11.0-modified`.
- `man 1 find` — `-print0`, `-exec ... {} +` and safe deletion patterns.

## Related

- [[find]] — produces NUL-safe file lists for `xargs -0`
- [[grep]] — `grep -lZ` feeds matching file names
- [[sed]] — batch editing with `xargs`
- [[tar]] — archive lists passed through `-T`/pipes
- [[processes_signals]] — fork/exec and signal behavior behind parallel children
- [[fd_and_poll]] — stdin, stdout and pipe semantics in pipelines
