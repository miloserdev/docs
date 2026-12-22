---
aliases:
- command line cheatsheets
- CLI utilities
- utils index
tags:
  - linux
  - cli
  - cheatsheet
  - utils
---

# Command-line utilities: manpage-grounded cheatsheets

> One page per command, written from the installed man pages, with working examples, failure modes and diagrams for the tricky parts

These notes are quick references for everyday Linux command-line tools and self-hosted utilities. Each page starts with the mental model, then options and examples, then pitfalls and the exact man page or official documentation it was checked against. Commands are tested with current GNU/userland versions on Linux; where behaviour is GNU-specific or differs on BSD/macOS, or where a tool is documented from upstream docs rather than a local install, it is called out.

## Notes

| Command | Use it for | Read this when |
|---|---|---|
| [[find]] | Walk directory trees and select files by name, type, size, time, owner or permissions | building cleanup jobs, backups, `-exec` batches |
| [[grep]] | Search lines for patterns, recursively or in pipelines | regex vs glob confusion, exit codes, recursive search |
| [[sed]] | Edit a stream or files line by line with substitutions and addresses | in-place edits, ranges, hold space, multiline records |
| [[awk]] | Process records and fields: filter, transform, aggregate and report | columnar data, grouping, `NR==FNR` joins |
| [[xargs]] | Turn stdin items into command arguments in batches | filenames with spaces, parallel jobs, empty input |
| [[tar]] | Create, inspect and extract archives | paths inside archives, excludes, `-C`, compression |
| [[rsync]] | Copy, mirror and resume directory trees locally or over SSH | trailing slash semantics, `--delete`, filters, dry runs |
| [[curl]] | Transfer data over HTTP(S) and other URL schemes | headers, JSON, multipart upload, redirects, retries |
| [[ssh]] | Log in remotely, run commands and forward ports | keys and config, jump hosts, `-L`/`-R`/`-D` tunnels |
| [[systemctl]] | Inspect and control systemd units | enable vs start, failed units, drop-ins, timers |
| [[journalctl]] | Query the systemd journal | boot/unit/time filters, priority, JSON output, vacuuming |
| [[ip]] | Inspect and change links, addresses, routes, rules and namespaces | routing lookup, policy routing, netns |
| [[ss]] | Inspect sockets, listeners, connections and socket queues | which process owns a port, TCP state filters, timers |
| [[zellij]] | Terminal workspaces: sessions, panes, tabs, layouts and modal keybindings | detach/attach, default keys, CLI actions, config and layouts |
| [[xxd]] | Hex dumps, reverse conversion, C arrays and binary patching | offsets, plain/include/bit modes, safe `-r` usage |
| [[hexedit]] | Interactive hex/ASCII viewing and editing | modeline, editing/search keys, copy/fill, safe editing workflow |
| [[openclaw]] | Self-hosted personal AI assistant Gateway | install, onboarding, config, channels, agent CLI, security |

## Conventions used in these notes

- `$` means a normal user shell; commands that change kernel or service state need root (`sudo`).
- Long options are shown where they make the intent clearer; short options are shown when they are the common idiom.
- `man <section> <name>` is the source of truth for your installation. Version-specific details are noted in each `## Sources`.
- Examples that delete or overwrite data are shown with a dry-run or a listing step first.
- Diagrams describe control flow, data flow or state changes, not a second syntax reference.

## Related

- [[fd_and_poll]] — file descriptors, non-blocking I/O and `poll()` from the C side
- [[processes_signals]] — processes, signals and fork/exec behind shell pipelines
- [[vfs]] — inodes, dentries and the filesystem view that `find` walks
- [[block_io]] — the block layer under `tar`, `rsync` and disk images
- [[syscalls]] — the kernel entry points used by these tools
- [[netlink]] — the kernel interface behind `ip` and `ss`
