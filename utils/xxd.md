---
aliases:
- xxd cheatsheet
- xxd command
- hex dump
- hex dump reverse
tags:
  - linux
  - cli
  - xxd
  - hex
  - binary
  - cheatsheet
---

# xxd: hex dump, reverse and binary patching

> `xxd` reads bytes and prints them as offsets, hexadecimal groups and an ASCII column; `xxd -r` parses that representation back into bytes

## 1. What the output means

```text
xxd [options] [infile [outfile]]
xxd -r [options] [infile [outfile]]
```

Without `infile`, `xxd` reads standard input; without `outfile`, it writes to standard output. The default view has three columns:

```text
00000000: 4865 6c6c 6f2c 2077 6f72 6c64 210a       Hello, world!.
```

| Column | Example | Meaning |
|---|---|---|
| Offset | `00000000:` | Byte position in the input, hexadecimal by default |
| Hex bytes | `4865 6c6c ...` | Each byte as two hex digits, grouped in pairs by default |
| ASCII | `Hello, world!.` | Printable byte shown as a character; non-printables as `.` |

By default there are 16 bytes per line, groups of 2 bytes, lower-case hex and an 8-digit hexadecimal offset. The last line may be shorter. `-a` replaces runs of all-NUL lines with a single `*` when autoskip is enabled and the run is long enough.

`xxd` is a byte-level tool: it knows nothing about record boundaries, endianness or text encodings. The layout is just a representation; when you reverse it, only the hex data and line offsets matter.

## 2. Output modes

| Option | Output |
|---|---|
| default | Offset + hex + ASCII |
| `-p`, `-ps`, `-plain` | Continuous plain hex, no offsets or ASCII |
| `-b`, `-bits` | Binary digits (8 per byte) instead of hex |
| `-e` | Little-endian hex dump, grouping bytes as words |
| `-i`, `-include` | C `unsigned char name[]` array plus length |
| `-u` | Upper-case hex letters |
| `-d` | Decimal offsets instead of hex |
| `-g N` | Group every `N` bytes (default 2; 4 with `-e`; 1 with `-b`; 0 = no grouping) |
| `-c N` | Bytes per line (default 16; `-i` 12; `-p` 30; `-b` 6; max 256) |
| `-a` | Autoskip long runs of NUL lines with `*` |
| `-R when` | Colorize printable/non-printable bytes (`never`, `always`, `auto`) |
| `-o N` | Add `N` to the displayed offset (display only) |
| `-l N` | Stop after `N` bytes |

Useful combinations:

```bash
# 8 bytes per line, one byte per group
xxd -g 1 -c 8 file.bin

# plain continuous hex for copying or scripting
xxd -p file.bin

# upper-case hex
xxd -u file.bin

# compact autoskip view of a sparse file
xxd -a -c 12 file.bin

# first 120 bytes only
xxd -l 120 file.bin
```

The parser is intentionally "lazy": options may be abbreviated to their first letter when a value follows, and parameters may be decimal, hex or octal (`-c8`, `-c 8`, `-c 010` and `-cols 8` are accepted). Write full options in scripts for clarity.

## 3. Seeking and offsets

```text
-s [+][-]seek
```

- `-s 0x30`: start at byte offset `0x30` (48 decimal).
- `-s -0x30`: start 48 bytes before the end.
- `-s +N`: relative to the current stdin position; meaningful only when stdin is shared with another reader.
- `-o N`: add `N` to displayed offsets without seeking (presentation offset).

```bash
# dump from offset 0x100
xxd -s 0x100 file.bin

# last 64 bytes
xxd -s -64 file.bin

# dump from offset 0x100, 32 bytes long
xxd -s 0x100 -l 32 file.bin
```

`-o` is useful when a chunk belongs at a known base address: `xxd -o 0x1000 chunk.bin` shows `00001000:` for the first line while reading from the start of the chunk. On `-r`, the related option is `-seek offset`, which adds an offset to line positions found in the dump.

## 4. Reverting a dump

`xxd -r` converts a readable dump back to binary. The offset at the start of each line tells `xxd` where to place bytes; if the output is seekable, line offsets may be out of order, missing or overlapping and `xxd` will seek accordingly. If the output is a pipe, only gaps are allowed and they are filled with NUL bytes.

```bash
# normal dump and reverse through a file
xxd file.bin > file.hex
xxd -r file.hex > restored.bin

# plain hex: any whitespace and line breaks are allowed
xxd -p file.bin > file.hex
xxd -r -p file.hex > restored.bin

# reverse a bit dump
xxd -b file.bin > file.bits
xxd -r -b file.bits > restored.bin
```

`xxd -r -p` is the most forgiving format: it ignores whitespace and line structure and interprets any pair of hex digits. Use it for hand-copied byte strings; it does not use offsets.

Without `-p`, `xxd -r` uses the line offsets. It reads enough hex columns from each line and **ignores everything after them**, including the ASCII column. This is the most important consequence for editing:

- Changing bytes in the hex column changes the output.
- Changing characters in the ASCII column is ignored by `xxd -r`.
- Garbage that is not a valid hex dump is silently skipped (`xxd -r` never reports parse errors).

When writing to a file that already exists, `xxd -r` writes into it **without truncating it**. That is what makes patching possible, but it can leave stale trailing bytes if the new content is shorter:

```bash
# safe: create a new file through stdout redirection
xxd -r patch.hex > target.bin

# patch an existing file in place (same length or shorter patch)
echo '00000034: 3574 68' | xxd -r - target.bin
```

The second form is a sparse edit: line `00000034:` puts the bytes at file offset `0x34`; bytes elsewhere in the file remain untouched. For a full replacement, prefer stdout redirection or delete the output file first so it is truncated.

## 5. Patching with a hex dump

`xxd -r` can write a patch to stdout or into an existing file. The man page's example changes a date in a text file:

```bash
# write the replacement bytes at offset 0x34
printf '0000034: 3574 68\n' | xxd -r - file.txt

# verify by dumping that region
xxd -s 0x33 -l 13 -c 13 file.txt
```

The offset width in the dump need not be the default 8 digits; `xxd` parses the leading offset before `:`. A line with fewer bytes than `-c` is allowed. Editing dumps by hand is easier with `-g 1 -c 8` or plain `-p` output, but remember that plain `-p` does not carry offsets and starts writing at position 0 unless `-s`/`-seek` is used.

## 6. C include output

`xxd -i file` prints a complete C definition:

```c
unsigned char file_bin[] = {
  0x48, 0x65, 0x6c, 0x6c, 0x6f, 0x0a
};
unsigned int file_bin_len = 6;
```

Details from the man page:

- The array is named after the input file path, with non-identifier characters replaced; use `-n name` to choose the array and length variable names explicitly.
- Reading from standard input has no filename to derive a name from; use `-i -n name` when piping data.
- `-i` defaults to 12 bytes per line and can be combined with `-b` for binary digit output.
- `-C` capitalizes the generated variable names.
- `-t` appends a terminating zero byte to the array; the length variable is still the original input length (the example `xxd -i -t digits` produces 11 initializers and `digits_len = 10`).

```bash
xxd -i -n logo_png logo.png > logo_png.h
xxd -i -t -n message message.txt > message.h
```

## 7. Little-endian and bit modes

`-e` displays groups of bytes as little-endian words: the bytes in each group are reversed for the hex column while the ASCII column still shows original order.

```bash
printf 'ABCD' | xxd -e
# 00000000: 44434241                             ABCD
```

`-b` shows each byte as eight binary digits:

```bash
printf 'ABCD' | xxd -b -c 4
# 00000000: 01000001 01000010 01000011 01000100  ABCD
```

Incompatibilities from the man page: `-e` does not work with `-r`, `-p` or `-i`; `-b` is incompatible with `-p` (but can be combined with `-i`); `-E` (EBCDIC character column) is meaningless with `-r`, `-p` or `-i`.

```mermaid
flowchart LR
  bin["binary file or stdin"] --> xxd["xxd reads bytes"]
  xxd --> mode{"output mode"}
  mode -->|"default / -g / -c / -s"| dump["offset + hex + ASCII"]
  mode -->|"-p / -ps"| plain["continuous hex digits"]
  mode -->|"-b"| bits["8 binary digits per byte"]
  mode -->|"-i"| c["C array + length"]
  dump --> edit["edit hex bytes"]
  plain --> edit
  bits --> edit
  edit --> rev["xxd -r<br/>seek by offset, parse hex"]
  rev --> out["binary file or stdout"]
```

## 8. Practical recipes

```bash
# check a file signature / magic bytes
xxd -l 16 file.bin

# find a string offset in a binary
grep -abo 'pattern' file.bin

# inspect a small text file with byte grouping
xxd -g1 -c16 file.txt | less

# convert plain hex from another tool into bytes
printf '48656c6c6f0a\n' | xxd -r -p > hello.bin

# create a binary with a single byte 0x41 at offset 0x10000
printf '010000: 41\n' | xxd -r > sparse.bin

# patch one byte in an existing copy
cp config.bin config.bin.orig
printf '00000010: ff\n' | xxd -r - config.bin

# export a binary as a C header with a chosen symbol name
xxd -i -n assets_blob assets.bin > assets_blob.h

# inspect bytes as binary with 8 bytes per line
xxd -b -c 8 file.bin
```

For interactive browsing and manual editing, `hexedit` is more convenient; for reproducible patches, scripts and generated C headers, `xxd` is the right tool. See [[hexedit]].

## 9. Pitfalls

- **Editing the ASCII column does nothing on reverse:** `xxd -r` reads hex bytes and ignores the printable column. Patch the hex side.
- **`xxd -r` never reports parse errors:** malformed content is silently skipped; verify the result with another dump or checksum.
- **Existing output is not truncated:** `xxd -r in.hex out.bin` writes over `out.bin` without shrinking it, leaving stale trailing bytes; use `xxd -r in.hex > out.bin` for a clean file.
- **Plain mode has no offsets:** `-p` output is just hex digits; reversing it with `-r -p` starts at position 0 unless you add `-seek`/`-s`.
- **Wrong mode pairing:** `-e` cannot be reversed with `-r`; `-b` and `-p` do not mix; match the dump mode with the reverse options.
- **Offset vs display offset:** `-o` only changes the printed offset; `-s` seeks in the input; on reverse, `-seek` adjusts line positions.
- **Seek relative to stdin:** `-s +N` is relative to the current stdin position and only matters when a previous reader consumed part of a shared stream; `-s -N` counts from the end.
- **Large files on a terminal:** NUL bytes and binary data can mess up the terminal; pipe through `less -R` or redirect to a file.
- **C include naming:** the generated name comes from the filename; use `-n` and `-C` to control identifiers. `-t` adds a zero byte but does not include it in `_len`.
- **Lazy option parser:** abbreviations can collide or surprise; use full long option names in scripts.
- **Endianness of the display:** `-e` changes display grouping, not the underlying bytes; it does not convert data to little-endian for you.

## Sources

- `man 1 xxd` — xxd documentation (2026-03-09 manual; tool version string `xxd 2026-06-16 by Juergen Weigert et al.`), sections `OPTIONS`, `CAVEATS`, `EXAMPLES`, `RETURN VALUES`.
- `xxd --help` — option summary on this system.
- `xxd -v` — version string.

## Related

- [[hexedit]] — interactive hex viewer/editor with search, marks and undo
- [[grep]] — `grep -abo` for byte offsets in binaries and text
- [[tar]] — archives whose contents often need binary inspection
- [[stdio_and_files]] — binary streams and `stdio` buffering in C
- [[vfs]] — files, offsets and reading devices as streams
- [[types_and_operators]] — byte representation and signed/unsigned interpretation in C
