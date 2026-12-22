---
aliases:
- tar cheatsheet
- tar command
- GNU tar
- tarball
tags:
  - linux
  - cli
  - tar
  - archive
  - backup
  - cheatsheet
---

# tar: create, list and extract archives

> `tar` stores a directory tree as a sequence of headers and file contents; compression is a separate filter applied around that stream

## 1. Operations and the archive stream

GNU tar has three common styles of options, but the meaning is the same. Pick one style and stay consistent:

```bash
tar -czf archive.tar.gz dir/      # create, gzip, verbose? no; -z -c -f
tar -xzf archive.tar.gz -C /tmp/  # extract, gzip, into /tmp
tar -tzf archive.tar.gz           # list members without extracting
```

| Operation | Long form | Meaning |
|---|---|---|
| `-c` | `--create` | Build a new archive from files |
| `-x` | `--extract`, `--get` | Extract members |
| `-t` | `--list` | List archive contents |
| `-r` | `--append` | Append files to an archive (not compressed) |
| `-u` | `--update` | Append only files newer than the archive copy |
| `-d` | `--diff`, `--compare` | Compare archive members with files on disk |
| `-A` | `--catenate` | Concatenate archives (not compressed) |

`-f ARCHIVE` selects the archive file; `-f -` uses stdin for reading or stdout for writing. If `-f` is omitted, GNU tar falls back to `$TAPE` or a compiled-in default device, which is almost never what you want.

Compression is a filter around the archive stream:

| Option | Filter |
|---|---|
| `-z` | `gzip` |
| `-j` | `bzip2` |
| `-J` | `xz` |
| `--zstd` | `zstd` |
| `-a` | Choose compression from the archive suffix (`-a` with `-c`) |
| `-I COMMAND` | Use an explicit compress program |

For reading, GNU tar detects common compression formats from the stream header on `-x`/`-t`, so `tar -xf file.tar.gz` usually works without `-z`. When creating an archive, state the compressor or use `-a`; the output filename does not add compression by itself.

```mermaid
flowchart LR
  paths["file paths"] --> tar["tar<br/>headers + data"]
  tar --> filter["compression filter<br/>gzip / xz / zstd"]
  filter --> file["archive file"]
  file --> filter2["auto-detected filter<br/>on -x / -t"]
  filter2 --> stream["tar stream"]
  stream --> out["files in -C destination<br/>or list on stdout"]
```

## 2. Creating archives

```bash
# archive a directory, keeping its name in the archive
tar -czf logs.tar.gz logs/

# archive the contents of a directory, not the directory itself
tar -czf logs.tar.gz -C /var/log .

# choose compression from the output suffix
tar -caf backup.tar.xz -C /srv data

# exclude VCS metadata, caches and temporary files
tar -czf project.tar.gz \
  --exclude-vcs --exclude='*.pyc' --exclude='node_modules' \
  -C /home/user project

# preserve numeric ownership and permissions for a system backup
sudo tar -czpf root-backup.tar.gz --numeric-owner /etc /var/lib

# read member names from a file, one per line
find /srv/data -type f -print0 | tar --null -T - -czf data.tar.gz

# follow symlinks and archive the targets instead of the links
tar -czhf app.tar.gz /opt/app
```

`-C DIR` changes directory before processing what follows, so placement matters. `tar -czf out.tgz -C /src dir` stores `dir/...` relative to `/src`; `tar -czf out.tgz -C /src .` stores the contents of `/src`.

By default, tar stores symlinks as symlinks. `-h`/`--dereference` follows them, which can duplicate large trees or pull in files outside the intended scope. `--exclude` patterns are globs; by default they match after any `/` (components), not necessarily anchored at the archive root. Use `--anchored` when needed.

## 3. Listing and verifying

```bash
# list names
tar -tzf archive.tar.gz | head

# list with permissions, owner, size and date
tar -tvzf archive.tar.gz | head

# search names inside an archive
tar -tzf archive.tar.gz | grep 'pattern'

# compare archive contents with a directory tree
tar -df archive.tar.gz -C /restore/location
```

`tar -d` returns exit code `1` when differences are found; `0` means no differences and `2` is a fatal error. This is useful in backup verification scripts, but remember that timestamps, ownership and permissions can create differences even when contents match.

## 4. Extracting safely

```bash
# inspect first
tar -tzf archive.tar.gz | head -20

# extract into an empty directory
mkdir -p /tmp/unpack
tar -xzf archive.tar.gz -C /tmp/unpack

# drop the first path component
tar -xzf archive.tar.gz -C /tmp/unpack --strip-components=1

# extract only one member
tar -xzf archive.tar.gz -C /tmp/unpack path/to/file.txt

# extract to stdout (single file or member)
tar -xOzf archive.tar.gz path/to/file.txt > file.txt

# keep existing files instead of overwriting
tar -xzf archive.tar.gz -C /tmp/unpack --keep-old-files

# overwrite files explicitly
tar -xzf archive.tar.gz -C /tmp/unpack --overwrite

# extract with the permissions stored in the archive as a normal user
tar -xzpf archive.tar.gz -C /tmp/unpack
```

Key rules:

- `-C DIR` must exist; tar does not create the destination for you in the usual invocation.
- Extraction as root restores ownership by default; `--no-same-owner` makes files owned by the invoking user. Ordinary users get `--no-same-owner` and `--no-same-permissions` behaviour by default.
- `-p` preserves permissions; without it, a non-root extraction applies the user's umask.
- `--numeric-owner` stores or restores numeric UID/GID instead of resolving names on the current machine.
- Never extract an untrusted archive as root. Archives can contain absolute paths, `..` components or symlinks that escape the destination; inspect with `-t` and extract into an empty directory as an unprivileged user.
- `-P`/`--absolute-names` preserves leading slashes on create and allows absolute paths on extract; avoid it unless you specifically need it.
- `--strip-components=N` applies on extraction and removes `N` leading path components; it is common when an archive wraps everything in a top-level directory.

### Deployment pattern

A common release layout is a single top-level directory:

```text
release-1.2/
  bin/app
  config/app.ini
```

Extract it without the wrapper into `/opt/app`:

```bash
mkdir -p /opt/app
tar -xzf release-1.2.tar.gz -C /opt/app --strip-components=1
```

## 5. Updating, appending and removing

```bash
# append a new file to an uncompressed archive
tar -rf archive.tar newfile.txt

# add only files newer than those already in the archive
tar -uf archive.tar logs/

# remove a member from an uncompressed archive
tar --delete -f archive.tar oldfile.txt

# create an archive and remove the source files after success
tar -czf logs.tar.gz --remove-files logs/
```

Compressed archives cannot be appended to or updated in place; decompress, modify and recompress. `--remove-files` deletes the source files after they are added; use it only when the archive has been verified and the source is disposable.

## 6. Excludes and member lists

```bash
# exclude patterns from a file
tar -czf src.tar.gz --exclude-from=.tarignore src/

# exclude VCS directories and backup files
tar -czf home.tar.gz --exclude-vcs --exclude-backups /home/user

# include only selected files from a NUL-separated list
find /srv -type f -name '*.conf' -print0 | tar --null -T - -czf confs.tar.gz

# anchor an exclude at the archive root (GNU)
tar -czf out.tar.gz --anchored --exclude='./cache' -C /data .
```

Excludes are applied while reading the file list; a pattern that matches a directory prevents descending into it in many cases, which also makes the operation faster. Keep patterns quoted so the shell does not expand them before tar sees them.

## 7. Exit status and pitfalls

| Exit code | Meaning |
|---:|---|
| `0` | Success |
| `1` | Some files differ (`-d`), or files changed while being archived |
| `2` | Fatal error |
| other | A child compressor or remote helper failed and its exit code was propagated |

Pitfalls:

- **Forgetting `-f`:** tar may try a default tape device instead of a file.
- **Wrong `-C` placement:** it changes directory for what follows; put it before the paths it should affect.
- **Archive path prefixes:** `tar -czf a.tgz dir/` includes `dir/` in every member; `tar -czf a.tgz -C dir .` does not.
- **Extracting untrusted input as root:** path traversal and ownership/permission surprises; inspect first and extract unprivileged.
- **Compression flag mismatch on create:** `tar -cf out.tgz dir` creates an uncompressed tar named `.tgz`; use `-z` or `-a`.
- **Appending to compressed archives:** `-r` and `-u` do not work through compression filters.
- **Symlink dereference:** `-h` changes what is archived; default stores links.
- **Overwriting:** extraction overwrites existing files unless `--keep-old-files` is used; verify the target.
- **Sparse files:** plain tar stores holes as zeros unless a sparse option is used; backups can grow unexpectedly.
- **Large archives on stdout:** `-f -` mixed with verbose output can corrupt the stream; send messages to stderr or avoid `-v`.

## Sources

- `man 1 tar` — GNU tar 1.35: `SYNOPSIS`, compression options, `-C`, `--strip-components`, `--exclude`, `--numeric-owner`, `RETURN VALUE`.
- `tar --version` — `tar (GNU tar) 1.35`.
- `man 1 find` — `-print0` member lists used with `tar --null -T -`.

## Related

- [[rsync]] — copy trees directly without an intermediate archive
- [[find]] — select files for `tar -T` lists and excludes
- [[xargs]] — run per-file commands over extracted or selected files
- [[ssh]] — transport archives or stream them over a remote shell
- [[vfs]] — file metadata, links and permissions stored in tar headers
- [[block_io]] — storage stack under large archives and backups
