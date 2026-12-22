---
aliases:
- ssh cheatsheet
- ssh command
- OpenSSH client
- ssh tunnel
tags:
  - linux
  - cli
  - ssh
  - remote
  - networking
  - cheatsheet
---

# ssh: remote shells, commands and tunnels

> `ssh` authenticates to a remote host, optionally runs one command, and can carry arbitrary TCP or SOCKS traffic through an encrypted channel

## 1. Connecting and running commands

```text
ssh [options] destination [command [argument...]]
```

A destination is `[user@]hostname`, an IP address, or a `Host` alias from `~/.ssh/config`. Without a command, `ssh` allocates a pseudo-terminal and starts an interactive shell. With a command, it runs that command through the remote user's shell and exits with the command's status (or `255` if SSH itself failed).

```bash
ssh user@example.com                       # interactive shell
ssh -p 2222 user@example.com               # non-default port
ssh user@example.com 'uname -a; uptime'    # one remote shell line
ssh -T user@example.com 'cat > /tmp/file'  # no pseudo-terminal (pipes, binary)
ssh -t user@example.com 'sudo systemctl restart nginx'  # force a tty for sudo/password prompts
ssh -n user@example.com 'hostname'         # stdin from /dev/null; useful in loops
```

Quote the remote command carefully. The local shell processes the outer quotes first; the remaining string is passed to the remote shell. Use double quotes when local expansion is intended and single quotes to protect variables and globs for the remote side:

```bash
# local $HOME expands on the client
ssh host "echo local home is $HOME"

# remote $HOME and $(...) run on the server
ssh host 'echo remote home is $HOME; date -u'

# pass a script over stdin
ssh host 'bash -s' < ./deploy.sh
```

If `ssh` needs a terminal for a remote password prompt, use `-t`; if you are piping data, disable the terminal with `-T` so binary content is not mangled. `-n` redirects stdin from `/dev/null` and is the right choice for non-interactive loops.

## 2. Keys and host verification

OpenSSH uses public-key authentication. The private key stays on the client; the public key goes into `~/.ssh/authorized_keys` on the server.

```bash
# generate a modern key with a passphrase
ssh-keygen -t ed25519 -a 64 -C 'user@laptop'

# copy the public key to the server (convenience helper)
ssh-copy-id user@example.com

# use a specific key and stop trying other keys
ssh -i ~/.ssh/id_ed25519 -o IdentitiesOnly=yes user@example.com
```

Permissions matter: `~/.ssh` should be `700`, the private key `600`, and `authorized_keys` must not be writable by other users. A common cause of "Permission denied (publickey)" is a private key with group/other-readable permissions or too many keys being offered before the right one.

Host keys are stored in `~/.ssh/known_hosts`. On first connection, `ssh` asks whether to trust the host key. A changed key warning is a serious signal:

- `StrictHostKeyChecking=yes` refuses new and changed keys; maximum protection, requires pre-seeding.
- `accept-new` adds a new host key on first contact but refuses changed keys — convenient for a controlled fleet, still trusts first contact.
- `no` disables verification entirely; avoid it outside disposable test environments.

```bash
# inspect the stored key for a host
ssh-keygen -F example.com

# remove an obsolete host key after a legitimate host rebuild
ssh-keygen -R example.com

# verify which host key algorithms a server offers
ssh-keyscan -t ed25519 example.com
```

Do not blindly accept changed host keys; verify the fingerprint through a trusted channel before removing the old entry.

## 3. The client configuration file

`~/.ssh/config` removes repeated flags and makes host aliases predictable. Command-line options override configuration; for most directives the first obtained value wins, so order `Host` blocks from specific to general.

```sshconfig
Host bastion
  HostName bastion.example.com
  User ops
  Port 2222
  IdentityFile ~/.ssh/id_ed25519
  IdentitiesOnly yes
  ServerAliveInterval 30
  ServerAliveCountMax 3

Host db
  HostName 10.0.0.12
  User app
  ProxyJump bastion
  ControlMaster auto
  ControlPath ~/.ssh/cm-%C
  ControlPersist 10m

Host *.internal.example
  User deploy
  ForwardAgent no
  StrictHostKeyChecking yes
```

Then `ssh db` applies the hostname, user, port, key, jump host, multiplexing and keepalive. `ssh -G db` prints the effective configuration after `Host` and `Match` evaluation, which is the fastest way to see which key or user will actually be used. `-F FILE` selects an alternate config file.

Common directives:

| Directive | Meaning |
|---|---|
| `HostName`, `User`, `Port` | Connection target |
| `IdentityFile`, `IdentitiesOnly` | Key selection |
| `ProxyJump` | Connect through one or more jump hosts |
| `LocalForward`, `RemoteForward`, `DynamicForward` | Persistent tunnels |
| `ServerAliveInterval`, `ServerAliveCountMax` | Keepalive probes for idle/NAT connections |
| `ControlMaster`, `ControlPath`, `ControlPersist` | Connection sharing |
| `ForwardAgent` | Agent forwarding (use with care) |
| `RequestTTY`, `RemoteCommand` | Force a tty or run a fixed command |
| `StrictHostKeyChecking` | Host-key policy |

## 4. Port forwarding

Forwarding turns an SSH connection into a tunnel. The three directions are easy to mix up:

| Option | Listens on | Sends traffic to |
|---|---|---|
| `-L [bind:]port:host:hostport` | Client (local) | `host:hostport` as seen from the server |
| `-R [bind:]port:host:hostport` | Server (remote) | `host:hostport` as seen from the client |
| `-D [bind:]port` | Client (local) | Dynamic SOCKS4/5 proxy; destination chosen per connection |

```mermaid
flowchart LR
  lua["local browser<br/>127.0.0.1:8080"] -->|"-L 8080:localhost:80"| rs["service on server<br/>127.0.0.1:80"]
  soc["local SOCKS client<br/>127.0.0.1:1080"] -->|"-D 1080"| any["any destination<br/>through server"]
  rsvc["service on server<br/>127.0.0.1:9000"] -->|"-R 9000:localhost:3000"| lcl["local service<br/>127.0.0.1:3000"]
```

Local forwarding:

```bash
# open 127.0.0.1:8080 locally; traffic exits at the server to its localhost:80
ssh -N -L 8080:localhost:80 user@example.com

# keep the tunnel in the background and fail if forwarding cannot be set up
ssh -fN -o ExitOnForwardFailure=yes -L 8080:localhost:80 user@example.com

# bind on all interfaces (only on trusted networks; exposes the port)
ssh -N -L 0.0.0.0:8080:localhost:80 user@example.com
```

Remote forwarding:

```bash
# open 127.0.0.1:9000 on the server; connections there go to the client's localhost:3000
ssh -N -R 9000:localhost:3000 user@example.com

# bind on a non-loopback remote address requires GatewayPorts on the server
ssh -N -R 0.0.0.0:9000:localhost:3000 user@example.com
```

By default, a remote-forwarded TCP port listens on the server's loopback interface. The server's `GatewayPorts` and `PermitOpen` settings control whether a non-loopback bind or particular destinations are allowed. `ExitOnForwardFailure=yes` is important for scripts: without it, SSH may stay connected even when the requested port could not be bound.

Dynamic forwarding:

```bash
# local SOCKS4/5 proxy on 127.0.0.1:1080
ssh -N -D 1080 user@example.com

# use it with curl
curl --socks5-hostname 127.0.0.1:1080 https://internal.example/
```

Jump hosts:

```bash
# connect through a bastion without opening a shell on it
ssh -J ops@bastion.example.com app@10.0.0.12

# multiple hops, visited in order
ssh -J ops@bastion1,ops@bastion2 app@10.0.0.12
```

`ProxyJump` uses SSH's direct-tcpip channel; unlike `ProxyCommand` with `nc`, it does not require a separate netcat binary and handles nested authentication. The configuration for jump hosts is not automatically taken from the destination's `Host` block; define aliases for each hop if they need special keys or ports.

## 5. Connection sharing and keepalives

Opening a new SSH connection for every command is slow. Connection multiplexing keeps one master TCP/TLS session and opens channels over it:

```sshconfig
Host *
  ControlMaster auto
  ControlPath ~/.ssh/cm-%C
  ControlPersist 10m
  ServerAliveInterval 30
  ServerAliveCountMax 3
```

- `%C` is a hash of the local and remote host, user and port, making the socket path unique and short.
- `ControlMaster auto` creates a master if needed, or reuses an existing one.
- `ControlPersist 10m` leaves the master alive for 10 minutes after the last client exits.
- `ssh -M -S ~/.ssh/control.sock host` creates an explicit master; `ssh -O check|exit -S ~/.ssh/control.sock host` inspects or closes it.

Keepalives do not keep an idle shell alive forever by themselves; they detect dead peers and reset NAT/firewall state. `ServerAliveInterval 30` sends a probe every 30 seconds after no data; `ServerAliveCountMax 3` closes the connection after three unanswered probes. The server side has `ClientAliveInterval` and `ClientAliveCountMax` in `sshd_config`.

## 6. Agent forwarding and security

`ssh-agent` caches decrypted private keys so you do not retype a passphrase for every connection:

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
ssh-add -l
```

Agent forwarding (`ssh -A`, `ForwardAgent yes`) lets the remote host use your local agent to authenticate onward. It is convenient for a quick hop but risky: a compromised remote account can ask the forwarded agent to sign arbitrary authentication challenges for as long as the connection lives. Prefer `ProxyJump` for jumping; restrict agent forwarding to hosts you control and trust. `IdentitiesOnly yes` avoids offering unrelated keys from the agent and reduces login noise.

Use `AddKeysToAgent yes` in `ssh_config` if you want keys loaded on first use. Never copy a private key to a remote host; copy the public key only. For automation, use dedicated keys with restricted `authorized_keys` options (`command=`, `from=`, `restrict`) and no password authentication on the server when appropriate.

## 7. Practical examples

```bash
# run a remote tar stream into a local file
ssh user@host 'tar -C /srv -czf - data' > data.tar.gz

# compare a remote directory listing with a local file
ssh user@host 'find /srv -type f -printf "%p %s\n"' | sort > remote.txt

# execute a local script on the remote host over stdin
ssh -T user@host 'bash -s -- arg1 arg2' < script.sh

# check the effective client configuration for an alias
ssh -G db | grep -E '^(hostname|user|port|identityfile|proxyjump) '

# show why authentication fails (debug logs are verbose)
ssh -vvv user@host

# port-forward a private web UI to localhost and keep it in the background
ssh -fN -o ExitOnForwardFailure=yes -L 8443:localhost:443 user@host
```

Use `rsync -e 'ssh -p 2222 -i key'` for file transfer instead of `scp` when you need resume, deltas or excludes; see [[rsync]]. The older `scp` protocol is still available, but recent OpenSSH defaults to an SFTP-based `scp`; `sftp` gives an interactive file-transfer session.

## 8. Pitfalls

- **Local vs remote expansion:** quoting determines whether `$VAR`, `*` and command substitution run locally or remotely. Test with `echo`.
- **Pseudo-terminal mismatch:** `-T` for pipes and binaries; `-t` or `-tt` when a remote command needs a tty (sudo, interactive prompts).
- **`-L` and `-R` reversed:** `-L` listens locally and connects from the server; `-R` listens on the server and connects from the client.
- **Remote bind visibility:** a remote forward usually binds loopback only; `GatewayPorts` on the server controls external binding.
- **Silent forwarding failure:** use `-o ExitOnForwardFailure=yes` in scripts.
- **Weak host-key verification:** `StrictHostKeyChecking=no` disables MITM protection; verify changed keys instead of deleting them blindly.
- **Key permissions:** private keys readable by group/others are rejected; fix with `chmod 600`.
- **Wrong key chosen:** many keys or agent identities can cause "too many authentication failures"; use `IdentitiesOnly yes` and explicit `IdentityFile`.
- **Agent forwarding abuse:** treat `-A` as a trust delegation to the remote host; prefer `ProxyJump`.
- **Stale multiplexing socket:** if the master died, `ControlPersist` sockets may need `ssh -O exit` or manual cleanup; use `%C` paths.
- **SSH exit code:** a remote command's exit code is passed through; connection or authentication failures return `255`. Check the status, not only stderr text.

## Sources

- `man 1 ssh` — OpenSSH 10.6p1: options, `TCP FORWARDING`, `ESCAPE CHARACTERS`, `EXIT STATUS`.
- `man 5 ssh_config` — `Host`, `ProxyJump`, `LocalForward`, `RemoteForward`, `DynamicForward`, `ControlMaster`, `ControlPath`, `ControlPersist`, `StrictHostKeyChecking`.
- `ssh -V` — `OpenSSH_10.6p1, OpenSSL 4.1.0`.

## Related

- [[rsync]] — efficient file transfer over SSH
- [[curl]] — HTTP requests through a SOCKS or local-forwarded tunnel
- [[ss]] — check listeners created by port forwarding
- [[ip]] — local addressing and routing beneath SSH connections
- [[processes_signals]] — remote command execution, exit status and signals
- [[fd_and_poll]] — file descriptors and streams used by remote pipes
