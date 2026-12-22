---
aliases:
- rsync cheatsheet
- rsync command
- rsync trailing slash
- remote sync
tags:
  - linux
  - cli
  - rsync
  - backup
  - sync
  - cheatsheet
---

# rsync: copy, mirror and resume directory trees

> rsync compares source and destination with a quick check, transfers only differences, and can delete extras to make the destination an exact mirror

## 1. Syntax forms

```text
rsync [OPTION...] SRC... [DEST]

# local copy
rsync -a src/ dest/

# push to a remote host over SSH
rsync -a ./site/ user@host:/var/www/site/

# pull from a remote host
rsync -a user@host:/var/www/site/ ./site/
```

| Source/destination form | Transport |
|---|---|
| `path` | Local filesystem |
| `[user@]host:path` | Remote shell (SSH by default) |
| `host::module` | rsync daemon over its own protocol |
| `rsync://host/module/path` | rsync daemon URL |
| one source without destination | List files instead of copying |

Rsync must be installed on both sides when using a remote shell; the remote shell starts a temporary rsync process. It copies in one direction only (source to destination) and cannot copy between two different remote hosts in one invocation.

## 2. The trailing slash rule

This is the single most important thing to get right:

```bash
rsync -a /src/ /dest/    # copy the CONTENTS of /src into /dest
rsync -a /src  /dest/    # copy the directory /src itself into /dest (creates /dest/src)
```

A trailing slash on a **source directory** means "copy its contents"; without it, the directory itself is copied by name. A trailing slash on the destination is much less important: the destination is normally the target directory. When the destination does not exist, the first form creates it and puts the source contents there; the second form may create a nested directory.

```mermaid
flowchart TD
  cmd["rsync -a SOURCE DEST"] --> slash{"source ends with /?"}
  slash -->|yes| contents["copy contents of SOURCE"]
  slash -->|no| dir["copy SOURCE directory by name"]
  contents --> dest1["DEST gets files at top level"]
  dir --> dest2["DEST gets SOURCE/ as a child"]
  dest1 --> delete{"--delete?"}
  dest2 --> delete
  delete -->|yes| prune["remove extra files in DEST dirs<br/>included in the transfer"]
  delete -->|no| keep["leave extra files in DEST"]
```

`--delete` is evaluated on the **destination** directory being synchronized. With the wrong slash, the receiver may consider extra files in a parent directory and remove them. Always run with `--dry-run` and check the itemized output before using `--delete` on anything important.

## 3. Quick check, checksums and transfer

By default rsync's quick check treats a file as unchanged if its size and modification time match. It does not compare contents unless needed for a delta. Options that change this decision:

| Option | Effect |
|---|---|
| `-c`, `--checksum` | Compare checksums instead of size+mtime; slower but catches same-size/same-time changes |
| `-u`, `--update` | Skip files that are newer on the receiver |
| `--ignore-times`, `-I` | Do not skip files because of size and time |
| `--size-only` | Skip files whose size matches, ignoring mtime |
| `--append` | Append to shorter files; `--append-verify` checks the old data too |
| `--inplace` | Update destination files in place; lower space/latency, not crash-safe for readers |
| `--partial` | Keep partially transferred files for resume |
| `-P` | Same as `--partial --progress` |
| `-z`, `--compress` | Compress file data over the wire; often slower on fast local networks |
| `--bwlimit=RATE` | Limit transfer speed (bytes/s or suffix `K`/`M`) |
| `--sparse` | Turn long runs of zeros into sparse files |
| `--mkpath` | Create missing destination path components (newer rsync) |
| `--remove-source-files` | Sender removes successfully transferred files (non-directories) |

If a transfer is interrupted, `--partial` or `-P` keeps the partial file in the destination directory or a partial directory, and the next run resumes. `--inplace` avoids creating a temporary file but exposes readers to a half-written file; the default writes a temporary file and renames it into place when complete, which is safer for live web roots.

```mermaid
flowchart LR
  src["source tree"] --> filters["filter rules<br/>include/exclude"]
  filters --> quick["quick check<br/>size + mtime"]
  quick -->|"same"| skip["skip"]
  quick -->|"different"| delta["delta algorithm<br/>blocks that differ"]
  delta --> wire["SSH / daemon stream<br/>optional -z"]
  wire --> temp["temporary file on receiver"]
  temp --> rename["verify + rename<br/>or --inplace"]
  rename --> attrs["apply permissions, links,<br/>owners if requested"]
```

Rsync sends only changed blocks when a destination file already exists, which makes it fast for large files with small changes. The delta algorithm needs a matching file on the receiver; `--checksum` can make the initial scan more accurate but does not make the delta transfer free.

## 4. Archive mode and metadata

`-a` is the common "archive" preset:

```text
-a  =  -r -l -p -t -g -o -D
```

- `-r` recursive
- `-l` copy symlinks as symlinks
- `-p` preserve permissions
- `-t` preserve modification times
- `-g` preserve group
- `-o` preserve owner (requires root on the receiver)
- `-D` preserve devices and special files

`-a` does **not** include ACLs (`-A`), extended attributes (`-X`), hard links (`-H`), atimes (`-U`) or numeric IDs (`--numeric-ids`). Add them when each is required: `rsync -aHAX --numeric-ids ...` for full system-like backups. Without root, ownership and special files may be skipped or reported as errors; `--no-owner --no-group` makes that explicit.

```bash
# typical directory backup with sparse files and attributed metadata
rsync -aHAX --numeric-ids --info=progress2 /srv/ /backup/srv/

# copy a tree over SSH and show itemized changes
rsync -avhi --mkpath ./site/ user@host:/var/www/site/

# dry run a mirror; inspect what would be deleted or changed
rsync -avhn --delete --itemize-changes ./site/ /var/www/site/
```

## 5. Deletion and backup options

`--delete` removes files in the destination directories that are not present in the source. It only affects directories included in the transfer, which is why trailing slashes and multiple source arguments matter so much.

| Option | Effect |
|---|---|
| `--delete` | Delete extraneous files from destination dirs (alias for delete-during) |
| `--delete-before` | Delete before transferring |
| `--delete-during` | Delete while transferring |
| `--delete-delay` | Find deletions during transfer and delete afterwards |
| `--delete-after` | Delete after transfer |
| `--delete-excluded` | Also delete destination files that are excluded from the transfer |
| `--existing` | Skip creating new files on the receiver |
| `--ignore-existing` | Skip updating files that already exist |
| `--backup`, `-b` | Rename overwritten/deleted files with a suffix |
| `--backup-dir=DIR` | Move backups into a separate directory tree |
| `--suffix=SUFFIX` | Backup suffix (default `~`) |
| `--link-dest=DIR` | Hardlink unchanged files to a previous snapshot |

A safe mirror workflow:

```bash
# 1. verify source and destination paths, then dry-run
rsync -avhn --delete --itemize-changes /src/ /dest/

# 2. run the mirror
rsync -avh --delete /src/ /dest/
```

With `--backup --backup-dir=/backup/old/2026-12-22`, replaced files are moved into a timestamped hierarchy instead of overwritten. `--link-dest` is the basis for space-efficient snapshots: unchanged files become hard links to the previous snapshot, changed files are copied.

## 6. Filters and excludes

Rsync filters are ordered rules. A leading `-` excludes, `+` includes, and patterns are matched against relative transfer paths. The first matching rule wins, so place exceptions before broader excludes.

```bash
# skip VCS, caches and logs
rsync -av --exclude='.git/' --exclude='node_modules/' --exclude='*.log' \
  ./project/ /backup/project/

# include only a subtree class; include rule must come before the exclude
rsync -av --include='*/' --include='*.conf' --exclude='*' \
  ./configs/ /backup/configs/

# read patterns from a file
rsync -av --exclude-from=.rsyncignore ./src/ /dest/

# exclude everything in a directory except one file
rsync -av --include='keep.txt' --exclude='*' ./data/ /dest/data/

# limit and prune empty directories after filtering
rsync -av --prune-empty-dirs --exclude='*.tmp' ./src/ /dest/
```

`--exclude='dir/'` excludes the directory and its contents; `--include='*/'` is needed if you want rsync to descend into directories while filtering file types. Test filter rules with `--dry-run`; a missing include for directories can cause rsync to skip an entire branch.

## 7. Remote shell and SSH details

```bash
# custom SSH port and identity file
rsync -avh -e 'ssh -p 2222 -i ~/.ssh/id_ed25519' ./src/ user@host:/srv/src/

# pull a remote directory into the current directory
rsync -avh user@host:/srv/src/ ./

# resume a large transfer
rsync -avhP user@host:/srv/big.iso ./

# keep unusual file names intact through the remote shell
rsync -avhs --mkpath './odd names/' user@host:/srv/odd/

# show transfer statistics at the end
rsync -avh --stats ./src/ /dest/
```

Newer rsync versions support `-s`/`--secluded-args` (also called `--protect-args`) to protect spaces and shell metacharacters in file names when using a remote shell. `--rsync-path` selects a nonstandard rsync binary on the remote host, for example `--rsync-path='sudo rsync'`.

## 8. Pitfalls

- **Trailing slash on the source:** `rsync -a src /dest/` creates `/dest/src`; `rsync -a src/ /dest/` copies contents. Check with `--dry-run`.
- **`--delete` with the wrong destination:** it can remove files you expected to keep; always dry-run and check paths. `--delete-excluded` is even more aggressive.
- **No root, no ownership:** `-a` includes `-o`/`-g`, but non-root receivers cannot preserve owners; use `--no-owner --no-group` or run as root when needed.
- **Quick check misses content changes:** same-size files with preserved mtimes can be skipped; use `-c` when content integrity matters more than speed.
- **`--inplace` during live reads:** readers can observe partial files; prefer the default temp-file-and-rename for web content.
- **`-z` on a fast LAN:** compression can reduce throughput; measure before enabling.
- **Filter order:** include rules must come before excludes, and directories often need `--include='*/'` to be traversed.
- **Hardlinks and ACLs are not in `-a`:** add `-H`, `-A`, `-X` if you need them.
- **Missing parent directory:** older rsync does not create intermediate destination paths; use `--mkpath` or create them first.
- **Remote shell injection/quoting:** use `-s`/`--secluded-args` with untrusted names and avoid passing unsafe strings as remote options.

## Sources

- `man 1 rsync` — rsync 3.5.2: `SYNOPSIS`, `USAGE`, `-a` expansion, `--delete`, filters, `--checksum`, `--link-dest`, `--backup-dir`, `--mkpath`.
- `rsync --version` — `rsync 3.5.2 protocol 33`.
- `man 1 ssh` — remote transport options used with `-e`.

## Related

- [[tar]] — archive a tree instead of syncing it in place
- [[find]] — select files and build include/exclude lists
- [[ssh]] — keys, config and port forwarding for remote syncs
- [[xargs]] — batch commands over changed or selected files
- [[vfs]] — inode metadata, links and ownership that rsync preserves
- [[block_io]] — storage and I/O path for large copies and backups
