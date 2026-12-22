---
aliases:
- systemctl cheatsheet
- systemctl command
- systemd units
- service management
tags:
  - linux
  - cli
  - systemd
  - systemctl
  - services
  - cheatsheet
---

# systemctl: inspect and control systemd units

> a unit is a file plus runtime state; `enable` controls boot links, `start` controls the running process, and `daemon-reload` makes unit-file edits visible

## 1. Units and the two separate questions

Systemd manages **units**: `.service`, `.socket`, `.timer`, `.mount`, `.automount`, `.target`, `.path`, `.device`, `.swap`, `.slice`, `.scope`. Two questions are independent:

1. **Is it enabled?** Does the unit have symlinks in `.wants/` or `.requires/` directories so it starts at boot or when a target is reached? This is the on-disk `UnitFileState`.
2. **Is it active now?** What is the current runtime state (`ActiveState`/`SubState`)? This is what `start`, `stop`, `restart` change.

`systemctl enable` does not start a service by default; `systemctl start` does not enable it for the next boot. Use `--now` to do both:

```bash
sudo systemctl enable --now nginx.service
sudo systemctl disable --now nginx.service
```

```mermaid
stateDiagram-v2
  [*] --> inactive
  inactive --> activating: start
  activating --> active: success
  activating --> failed: failure
  active --> deactivating: stop
  deactivating --> inactive: done
  active --> active: reload
  active --> failed: crash or timeout
  failed --> activating: restart
  inactive --> inactive: disable
  active --> active: enable (no runtime change)
```

`enable`/`disable` never appear in that state diagram because they modify boot links, not the current process. `systemctl status` shows the unit file path, load state, active/sub state, main PID, recent journal output and the enablement state.

## 2. Units, files and drop-ins

Unit files are searched in several directories; later/administrative directories override earlier ones:

| Location | Purpose |
|---|---|
| `/usr/lib/systemd/system` (or `/lib/systemd/system`) | Distribution/vendor units |
| `/run/systemd/system` | Runtime-generated units |
| `/etc/systemd/system` | Administrator overrides and local units |

Never edit vendor files in `/usr/lib`; edits are lost on package upgrade and are unsupported. Options:

- **Drop-in override:** `sudo systemctl edit foo.service` creates `/etc/systemd/system/foo.service.d/override.conf` with just the changed settings.
- **Full override:** `sudo systemctl edit --full foo.service` copies the whole unit into `/etc/systemd/system` for editing.
- **Inspect:** `systemctl cat foo.service` prints all fragments that make up the effective unit, with source paths.
- **Revert:** `sudo systemctl revert foo.service` removes local overrides created by `edit`.

After editing unit files manually, reload the manager's configuration:

```bash
sudo systemctl daemon-reload
```

`daemon-reload` re-reads unit files and rebuilds dependency graphs. It does not restart running services; changes to a service take effect only after `restart` (or `reload` if the service supports it). If you change a drop-in, run `daemon-reload` and then restart the unit.

## 3. Start, stop, restart and reload

| Command | Effect |
|---|---|
| `systemctl start UNIT` | Start the unit now |
| `systemctl stop UNIT` | Stop the unit now |
| `systemctl restart UNIT` | Stop and start; brief downtime |
| `systemctl try-restart UNIT` | Restart only if already running |
| `systemctl reload UNIT` | Ask the running service to reload configuration (service must support it) |
| `systemctl reload-or-restart UNIT` | Reload if supported, otherwise restart |
| `systemctl condrestart UNIT` | Alias for `try-restart` |
| `systemctl kill UNIT` | Send a signal to processes of the unit |
| `systemctl status UNIT` | Show state, main process and recent logs |

`reload` sends a service-specific signal (often `SIGHUP`) declared by `ExecReload=`; many applications treat that as "re-read config". `restart` always replaces the process. `reload-or-restart` is useful in package upgrades and automation because it avoids downtime when a reload is safe.

```bash
# check before changing
systemctl status nginx.service --no-pager
systemctl is-active nginx.service
systemctl is-enabled nginx.service

# apply config changes
sudo systemctl reload nginx.service
sudo systemctl restart nginx.service

# restart only if it is already running
sudo systemctl try-restart nginx.service
```

## 4. Enablement, masking and presets

```bash
# enable one or more units at boot (does not start them)
sudo systemctl enable nginx.service

# enable and start in one step
sudo systemctl enable --now nginx.service

# disable at boot; --now also stops it
sudo systemctl disable --now nginx.service

# list states
systemctl is-enabled nginx.service
systemctl list-unit-files --type=service --state=enabled
systemctl list-unit-files 'nginx*'
```

| Unit file state | Meaning |
|---|---|
| `enabled` | Boot symlinks exist |
| `disabled` | No boot links |
| `static` | Unit has no `[Install]` section; cannot be enabled directly, pulled in by another unit |
| `masked` | Symlinked to `/dev/null`; cannot be started until unmasked |
| `indirect` | Enabled only via another unit's dependencies |
| `generated` | Dynamically generated unit |

Masking is stronger than disabling:

```bash
sudo systemctl mask sleep.target suspend.target
sudo systemctl unmask sleep.target suspend.target
```

A masked unit cannot be started, even as a dependency, until unmasked. Use masking to prevent a package or dependency from activating a unit; use `disable` when you only want to remove it from boot. `systemctl preset` applies distribution-defined presets; `preset-all` resets enablement across installed units.

## 5. Listing and inspecting

```bash
# currently loaded units (active, failed or with pending jobs)
systemctl list-units

# all installed unit files and their enablement state
systemctl list-unit-files

# failed units only
systemctl --failed

# running services
systemctl list-units --type=service --state=running

# pending timers and their next elapse
systemctl list-timers --all

# dependency tree for a unit or target
systemctl list-dependencies nginx.service
systemctl list-dependencies --reverse nginx.service

# properties for scripts
systemctl show -p Id,LoadState,ActiveState,SubState,MainPID,UnitFileState nginx.service

# journal output for this unit
systemctl status nginx.service
```

`list-units` shows units currently in memory, not every installed unit; an inactive unit that has never been referenced may be absent. Use `list-unit-files` for installed files and `systemctl status` for a specific unit. `--all` includes inactive and unused units in `list-units`.

## 6. Timers and targets

A timer activates a matching service (same name with `.timer` instead of `.service`). Enable the timer, not the service, if the sole purpose is scheduled execution:

```bash
sudo systemctl enable --now backup.timer
systemctl list-timers backup.timer
systemctl status backup.timer
journalctl -u backup.timer -u backup.service --since today
```

Timer definitions commonly use `OnCalendar=` (wall-clock schedule), `OnBootSec=`/`OnUnitActiveSec=` (monotonic intervals), `Persistent=true` (run missed calendar events after downtime) and `AccuracySec=`. The associated service should usually be `Type=oneshot`.

Targets group units and represent system states: `multi-user.target` (normal multi-user boot), `graphical.target` (display manager), `rescue.target`, `emergency.target`, `reboot.target`, `poweroff.target`. `systemctl get-default` prints the default boot target; `systemctl set-default multi-user.target` changes it. `systemctl isolate rescue.target` switches immediately and stops units not part of the new target — avoid isolating targets over a remote session unless you know which units provide your network and shell.

## 7. User manager and system manager

`systemctl` controls the system manager by default. Add `--user` to manage per-user units:

```bash
systemctl --user daemon-reload
systemctl --user enable --now myapp.service
systemctl --user status myapp.service
journalctl --user -u myapp.service
```

User unit files live in `~/.config/systemd/user` (or `/usr/lib/systemd/user` for vendor units). User services normally run while the user has a session; for a user service that must start at boot and stay running without a login, enable lingering:

```bash
loginctl enable-linger "$USER"
```

System-level changes usually require root; desktop environments may prompt through polkit for privileged actions. `--system` explicitly targets the system manager, and `--machine`/`--host` can target another manager.

## 8. Common workflows

```bash
# a service fails: inspect state and logs
systemctl status myapp.service --no-pager
journalctl -u myapp.service -b -n 100 --no-pager

# fix a unit drop-in and apply it
sudo systemctl edit myapp.service
sudo systemctl daemon-reload
sudo systemctl restart myapp.service
systemctl status myapp.service

# enable at boot, then verify both dimensions
sudo systemctl enable myapp.service
systemctl is-enabled myapp.service
systemctl is-active myapp.service

# find what is slowing or changing boot
systemd-analyze blame
systemd-analyze critical-chain

# stop a unit and prevent it from starting again
sudo systemctl disable --now myapp.service

# isolate to a target (caution: stops unrelated units)
sudo systemctl isolate multi-user.target
```

`systemd-analyze` is a separate command in the same suite; it reads boot timing from the manager and is useful with `systemctl status` when a unit has ordering or timeout problems.

## 9. Pitfalls

- **Confusing enable with start:** enabling changes boot links only; use `--now` or a separate `start`.
- **Forgetting `daemon-reload`:** edited unit files are not visible until the manager reloads; restarting the service alone may still use old settings.
- **Editing vendor units:** changes under `/usr/lib/systemd/system` are overwritten; use `systemctl edit` or `/etc/systemd/system`.
- **Masked units:** a masked unit fails to start even as a dependency; check `systemctl is-enabled` and `systemctl cat`.
- **`reload` on services that do not support it:** it fails or sends an unexpected signal; check `ExecReload` or use `restart`.
- **`isolate` on a remote machine:** it stops units not required by the target, potentially including SSH and networking.
- **User vs system manager:** `systemctl status` without `--user` cannot see user units; logs need `journalctl --user`.
- **No linger:** a `--user` service stops at logout unless lingering is enabled and the user manager is available.
- **Timers require the timer unit:** starting only `backup.service` runs it once; enable/start `backup.timer` for a schedule.
- **Ignoring exit codes in scripts:** `systemctl is-active --quiet` is the right check; parsing localized human text is fragile.
- **Unbalanced `--now`:** `disable --now` stops a service that may be needed by other units; check reverse dependencies first with `list-dependencies --reverse`.

## Sources

- `man 1 systemctl` — systemd 262: unit commands, `enable`/`disable`/`mask`, `status`, `show`, `list-units`, `list-unit-files`, `list-timers`, `daemon-reload`, `edit`.
- `systemctl --version` — `systemd 262 (262.2-1-arch)`.
- `man 5 systemd.unit`, `man 5 systemd.service`, `man 5 systemd.timer`, `man 5 systemd.target` — unit semantics referenced by the commands above.
- `systemd-analyze --help` — boot analysis companion tool.

## Related

- [[journalctl]] — read unit logs and filter by boot, unit and priority
- [[processes_scheduling]] — task state and process lifecycle behind unit start/stop
- [[ss]] — check ports and sockets opened by services
- [[ip]] — network state for services that fail at startup
- [[processes_signals]] — processes, signals and exit status behind `start`/`stop`
- [[syscalls]] — system calls used to spawn and control service processes
