---
aliases:
- journalctl cheatsheet
- journalctl command
- systemd journal
- system logs
tags:
  - linux
  - cli
  - systemd
  - journalctl
  - logs
  - cheatsheet
---

# journalctl: query the systemd journal

> the journal stores structured log entries; matches, boot and time filters, priority and output formats let you turn them into a focused query

## 1. Sources, persistence and access

`journald` collects logs from the kernel, systemd, services, sockets and user session managers. Journal files live in:

| Directory | Persistence |
|---|---|
| `/run/log/journal` | Volatile, in memory, lost on reboot |
| `/var/log/journal` | Persistent across reboots |
| `~/.local/share/systemd/user` or user journal paths | Per-user journal (when enabled) |

`Storage=` in `/etc/systemd/journald.conf` controls where data goes:

- `volatile` — only `/run/log/journal`;
- `persistent` — `/var/log/journal` when writable, with fallback to `/run`;
- `auto` — persistent if `/var/log/journal` exists, otherwise volatile;
- `none` — disable journal storage.

To make a machine keep logs across reboots, ensure `/var/log/journal` exists (or set `Storage=persistent`), reload/restart `systemd-journald`, and check with `journalctl --disk-usage` and `journalctl --header`. Root, members of `systemd-journal`, `adm` and usually `wheel` can read the system journal; normal users can always read their own `--user` journal.

```bash
# which journal files are being used?
journalctl --header | head -40

# how much disk space does the journal use?
journalctl --disk-usage

# show a field name/value from the structured store
journalctl -N | grep -E '^(MESSAGE|PRIORITY|_SYSTEMD_UNIT|_PID)$'
```

## 2. Filtering

```text
journalctl [OPTIONS...] [MATCHES...]
```

Filters combine with logical AND across different fields and OR within the same field. A standalone `+` splits the query into OR-ed groups. Matches are structured fields such as `_SYSTEMD_UNIT=nginx.service`, `_PID=1234`, `_COMM=sshd`, `_UID=1000`, `SYSLOG_IDENTIFIER=myapp` or `PRIORITY=3`.

| Filter | Meaning |
|---|---|
| `-u UNIT` | Messages for a systemd unit (pattern allowed) |
| `--user-unit UNIT` | Messages for a user-session unit |
| `-b`, `-b -1`, `--boot=all` | Current boot, previous boot, all boots |
| `--list-boots` | Show boot numbers, IDs and time ranges |
| `-p LEVEL` | Priority threshold or range; `err` includes emerg through err |
| `--since`, `--until` | Time window; ISO dates, `today`, `yesterday`, `now`, `-1h` |
| `-g PATTERN` | PCRE2 regex on `MESSAGE`; lowercase-only patterns are case-insensitive |
| `-t IDENT` | Filter by `SYSLOG_IDENTIFIER` |
| `-k` | Kernel messages only (`--dmesg`; implies current boot unless `-b` set) |
| `FIELD=VALUE` | Structured match, for example `_PID=4242` |

```bash
# errors from nginx in the current boot
journalctl -u nginx.service -p err -b --no-pager

# all logs from the previous boot
journalctl -b -1 --no-pager

# kernel messages for the current boot
journalctl -k -b

# messages from one process or command name
journalctl _PID=4242
journalctl _COMM=sshd --since yesterday

# time window and pattern; quote the relative time
journalctl --since '2026-12-22 10:00' --until '2026-12-22 10:15'
journalctl --since '-1h' -g 'timeout|refused'

# combine two units (the same field is OR-ed)
journalctl -u nginx.service -u php-fpm.service -b

# explicit OR between groups
journalctl -u nginx.service + _TRANSPORT=kernel
```

`-p err` selects priority 3 and lower numbers (more severe): emerg, alert, crit, err. A range uses `FROM..TO`. `-g` is not a shell grep over the formatted output; it filters the `MESSAGE` field itself, so it combines cleanly with structured matches.

## 3. Output format and paging

| Option | Effect |
|---|---|
| `-o short` | Classic syslog-like one-line format (default) |
| `-o short-full` | Includes weekday, year and timezone; parseable timestamps |
| `-o short-iso` | ISO 8601 timestamps |
| `-o short-precise` | Microsecond precision |
| `-o cat` | Message text only; useful in pipelines |
| `-o verbose` | All fields, one per line |
| `-o json`, `-o json-pretty` | JSON objects with every field |
| `-o export` | Binary-safe export format for archiving/importing |
| `-n N` | Show only the last `N` entries (default 10 when no argument) |
| `-r` | Newest first |
| `-f` | Follow new entries continuously |
| `--no-pager` | Do not invoke `less` |
| `-x` | Add message-catalog explanations where available |
| `--output-fields=LIST` | Limit fields for verbose/JSON/cat output |

```bash
# last 100 lines, newest first, no pager
journalctl -u myapp.service -n 100 -r --no-pager

# compact message text for a pipeline
journalctl -u myapp.service -b -o cat | grep -i 'connection reset'

# structured export for a script
journalctl -u myapp.service -b -o json-pretty |
  jq -r 'select(.PRIORITY | tonumber <= 3) | "\(.__REALTIME_TIMESTAMP) \(.MESSAGE)"'

# follow one service while reproducing a bug
journalctl -fu myapp.service
```

`-f` starts with the most recent entries and then waits for new ones; combine it with `-u`, `-p` or `-g` to reduce noise. `-x` is helpful for a human reading one message, but do not include catalog text in machine-parsed logs. `journalctl -o cat` keeps only `MESSAGE`, which is convenient for scripts but discards timestamps, PIDs and priority unless you add `-o json` or `--output-fields`.

## 4. The query flow

```mermaid
flowchart LR
  files["journal files<br/>/run, /var, --user"] --> matches["structured matches<br/>-u, -b, FIELD=VALUE"]
  matches --> range["priority and time<br/>-p, --since, --until"]
  range --> text["message filters<br/>-g, -t"]
  text --> format["output<br/>-o short/json/cat, -n, -r"]
  format --> follow["-f: keep streaming"]
```

Each stage narrows the result. Journalctl treats the options as one query; the diagram is logical, not a guarantee about internal execution order. Use narrow `-u`/`-b` filters for both clarity and speed.

## 5. Disk usage and maintenance

```bash
# show current usage
journalctl --disk-usage

# limit archived journal files to 500 MiB
sudo journalctl --vacuum-size=500M

# remove archived files older than two weeks
sudo journalctl --vacuum-time=2weeks

# keep at most 10 journal files
sudo journalctl --vacuum-files=10

# rotate active files before vacuuming, so active data can be archived
sudo journalctl --rotate --vacuum-size=500M

# flush volatile journal data to persistent storage (when configured)
sudo journalctl --flush

# sync journal files to disk
sudo journalctl --sync
```

Vacuuming only removes **archived** journal files; active files remain in use. Combining `--rotate` with a vacuum makes active files eligible for archiving before cleanup. Persistent limits belong in `/etc/systemd/journald.conf`, for example `SystemMaxUse=500M`, `SystemKeepFree=1G`, `RuntimeMaxUse=100M`, `MaxRetentionSec=2weeks`; reload `systemd-journald` after changing them. Prefer setting limits there over running vacuum commands manually, because limits are enforced as the journal grows.

```bash
# validate journal file integrity
sudo journalctl --verify
```

`--verify` checks journal file hashes/consistency; errors can indicate corruption or an incomplete shutdown. `--disk-usage` includes active and archived files, so it can be higher than the vacuum target immediately after cleanup.

## 6. Examples for debugging

```bash
# service failed at boot: show unit logs with priority warning and above
journalctl -u myapp.service -b -p warning --no-pager

# correlate a PID with the systemd unit that launched it
journalctl _PID=4242 -o verbose --no-pager

# find all boots and inspect the one before a crash
journalctl --list-boots
journalctl -b -1 -p err --no-pager

# kernel messages around a hardware event
journalctl -k --since '2026-12-22 09:00' --until '2026-12-22 09:05'

# follow a user service (systemd --user)
journalctl --user -u myapp.service -f

# export logs from a time range for a bug report
journalctl --since '2026-12-22 10:00' --until '2026-12-22 10:30' --no-pager \
  > /tmp/support.log
```

For bug reports, include the unit name, boot ID (from `journalctl --list-boots`), time window and priority; `journalctl -o short-full` keeps parseable timestamps and timezones.

## 7. Pitfalls

- **Volatile journal:** on systems without `/var/log/journal` and with `Storage=auto`, logs disappear after reboot. Check before blaming the application.
- **Wrong unit name:** a pattern matching nothing returns no output, not an error; use `systemctl status` to confirm the exact unit and `journalctl -u 'name*'` for patterns.
- **`-p` direction:** `-p err` means severity err **and more severe** (lower numeric values), not only `err`; use `-p 3` or a range when you need an exact level.
- **`-g` is not `grep`:** it matches the structured `MESSAGE` field using PCRE2; lowercase-only patterns are case-insensitive, which can surprise case-sensitive searches.
- **Multiple matches:** same field is OR-ed, different fields are AND-ed; use a standalone `+` for OR groups across fields.
- **`-f` with no filters:** following the entire system journal can be overwhelming; narrow with `-u`, `-p` or `-g`.
- **Vacuum expectations:** `--vacuum-size` does not remove active files and is not a hard cap including active data; use `--rotate` or persistent config.
- **Permissions:** a normal user may only see their own journal; missing system logs may be an access-control issue rather than a storage issue.
- **Paging and scripts:** journalctl may page output through `less`; use `--no-pager` in scripts or non-interactive sessions.
- **JSON bloat:** `-o json-pretty` includes all fields and binary data; use `--output-fields` or `-o cat` when only messages matter.
- **Timezone confusion:** default output is local time; use `--utc` or `-o short-full` when correlating with UTC logs.

## Sources

- `man 1 journalctl` — systemd 262: source options, filtering options, output formats, `--disk-usage`, `--vacuum-*`, `--list-boots`, `-g`, `-f`, `-x`.
- `man 5 journald.conf` — `Storage=`, size limits, `MaxRetentionSec=`, `ForwardTo*`.
- `man 7 systemd.journal-fields` — structured field names used in matches.
- `journalctl --version` — `systemd 262 (262.2-1-arch)`.

## Related

- [[systemctl]] — unit state and lifecycle that generates journal entries
- [[grep]] — filter exported logs or plain files
- [[awk]] — parse `-o cat` or exported log lines
- [[find]] — locate rotated logs or custom log directories
- [[processes_signals]] — process, signal and exit status context for service logs
- [[interrupts]] — kernel interrupt and driver diagnostics that show up in `-k` logs
