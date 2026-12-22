---
aliases:
- OpenClaw
- OpenClaw cheatsheet
- OpenClaw setup
- OpenClaw Gateway
tags:
  - linux
  - cli
  - openclaw
  - ai
  - assistant
  - cheatsheet
---

# OpenClaw: self-hosted personal AI assistant

> OpenClaw runs a long-lived Gateway on your machine, connects it to chat channels and devices, and gives an AI agent a workspace, tools, sessions and automation under your control

## 1. What OpenClaw is

OpenClaw is an open-source personal AI assistant that you host yourself. Instead of a single chat window, it is a **Gateway** daemon that:

- connects to messaging surfaces such as Telegram, WhatsApp, Discord, Slack, Signal, iMessage, Matrix, Microsoft Teams, Feishu and WebChat;
- exposes a WebSocket API on the configured bind address, by default `127.0.0.1:18789`;
- connects clients such as the CLI, terminal UI, Control UI, desktop apps and automations;
- accepts **Nodes** (macOS, iOS, Android, headless devices) that expose capabilities such as camera, screen recording or location under an explicit pairing model;
- runs one or more **agents** with sessions, a workspace, tools, skills and plugins.

```mermaid
flowchart LR
  chats["chat channels<br/>Telegram, WhatsApp, Slack, Discord, Signal, ..."] -->|"provider connections"| gw["Gateway daemon<br/>WebSocket + HTTP<br/>127.0.0.1:18789"]
  clients["clients<br/>CLI, TUI, Control UI, desktop apps"] -->|"WebSocket"| gw
  nodes["nodes<br/>macOS, iOS, Android, headless"] -->|"WebSocket + pairing"| gw
  gw --> runtime["sessions and agent runtime<br/>model + tools + skills"]
  runtime --> ws["agent workspace<br/>~/.openclaw/workspace"]
  gw --> state["config and state<br/>~/.openclaw/openclaw.json"]
  gw --> plugins["plugins and channel adapters"]
```

Key architectural invariants from the official docs:

- One Gateway per host owns the messaging surfaces; for WhatsApp that means one Gateway controls a Baileys session per host.
- All clients use the WebSocket protocol. The first frame must be `connect`; non-local connections require explicit pairing approval and Gateway authentication.
- Nodes declare `role: "node"` and capabilities/permissions during `connect`; pairing is device-based.
- The Gateway validates inbound frames against JSON Schema and emits events such as `agent`, `chat`, `presence`, `health`, `heartbeat` and `cron`.
- A Gateway is a trust boundary for one operator or a mutually trusting team. OpenClaw is not a hostile multi-tenant security boundary; use separate gateways, credentials and ideally separate OS users/hosts for mixed-trust users.

## 2. Requirements and installation

Official requirements (as of 2026-12-22):

- **Node.js 24.16.0+ on 24.x, or 26.1.0+**; Node 26 is recommended. Use 24.24.0+ or 26.15.1+ for the security fixes.
- macOS, Linux, or Windows (native Windows Hub, PowerShell installer, or WSL2).
- `pnpm` only when installing/building from source.
- A chat model: sign in with a supported provider, enter an API key, reuse a Claude Code/Codex CLI login, or use a local model (Llama, llama.cpp, LM Studio, Ollama).

### Fast paths

```bash
# run onboarding directly from npx
npx openclaw@latest

# recommended installer script (macOS / Linux / WSL2)
curl -fsSL https://openclaw.ai/install.sh | bash

# installer without starting onboarding
curl -fsSL https://openclaw.ai/install.sh | bash -s -- --no-onboard

# Windows PowerShell installer
iwr -useb https://openclaw.ai/install.ps1 | iex
```

On a fresh install, choose **Quick start** or **Custom setup** in onboarding. Quick start detects available AI access, verifies the chosen connection with a real completion, offers to install the background service, and opens the dashboard. Custom setup shows all guided options.

### npm, pnpm, bun and source

```bash
# npm 12 or npm 11.16+
npm install -g openclaw@latest --allow-scripts=openclaw
openclaw onboard --install-daemon

# npm 11.15 and earlier: omit --allow-scripts=openclaw
npm install -g openclaw@latest
openclaw onboard --install-daemon

# pnpm
pnpm add -g --allow-build=openclaw openclaw@latest
openclaw onboard --install-daemon

# bun (1.4.4+)
bun add -g --trust openclaw@latest
bun run --bun openclaw onboard --install-daemon --daemon-runtime bun

# from source
git clone https://github.com/openclaw/openclaw.git
cd openclaw
corepack enable
pnpm install && pnpm build && pnpm ui:build
pnpm add --global "openclaw@link:$PWD"
openclaw onboard --install-daemon
```

The docs also cover Docker, Podman, Nix, Ansible, standalone builds and cloud/VPS hosting; see the Install page for those paths. Git installs build from source and need substantial memory (the docs' full-build guard requires at least 4352 MiB Node heap).

### Verify the installation

```bash
openclaw --version
openclaw doctor          # configuration and health checks; may offer repairs
openclaw gateway status  # should show the Gateway listening on port 18789
```

If `openclaw` is not found, check `node -v`, `npm prefix -g` and whether the global npm bin directory is on `PATH`.

## 3. Onboarding and Gateway service

### CLI onboarding

```bash
openclaw onboard                 # guided onboarding (Quick start or Custom setup)
openclaw onboard --classic       # classic step-by-step wizard
openclaw onboard --install-daemon # classic flow + install background service
openclaw configure               # edit selected settings of an existing setup
openclaw setup --baseline        # baseline config + workspace without guided flow
openclaw onboard --team          # create a coordinator + specialists team
```

The wizard proceeds in this order:

1. **Model / inference** — choose a detected connection or a provider; an API key, OAuth, existing Claude/Codex login, local model or custom OpenAI/Anthropic-compatible endpoint. The chosen connection must pass a real completion test before the model is saved. `Skip for now` prepares the workspace/Gateway baseline without starting the Gateway.
2. **Workspace** — agent files live under `~/.openclaw/workspace` by default.
3. **Gateway** — port, bind address, auth mode (token by default, even on loopback), Tailscale exposure and secret storage.
4. **Channels** — configure Telegram, WhatsApp, Discord, Slack, Signal, iMessage and others; an operator user ID can be set for admin commands without DM pairing.
5. **Web search** — optional provider (Brave, Exa, Tavily, Perplexity, SearXNG and others).
6. **Skills and daemon** — install recommended skills and the background service.
7. **Health check** — waits for the Gateway started by onboarding or checks reachability if it was not started.

Useful onboarding behaviors:

- `openclaw onboard` on an already-configured install keeps the existing model as the first choice and offers a verification/repair pass.
- `--non-interactive` is the flag for scripts; `--json` alone does not imply non-interactive mode.
- `--reset` is destructive: by default it resets config, credentials and sessions; `--reset-scope full` also removes the workspace. It requires TTY/option validation and non-interactive setup requires `--accept-risk`.
- Configure a specific section later with e.g. `openclaw configure --section memory` or `openclaw configure --section web`.
- Provider auth and model changes should be done with `openclaw onboard` or `openclaw configure`, not only by editing JSON.

### Gateway service lifecycle

Quick start and Custom setup install the service when you accept **Keep OpenClaw running in the background?**. Otherwise install it explicitly:

```bash
openclaw gateway install     # register LaunchAgent / systemd user unit / Scheduled Task
openclaw gateway start       # wait for health and readiness checks
openclaw gateway status      # inspect status and listening port
openclaw gateway stop
openclaw gateway restart
openclaw gateway uninstall
```

On Linux and WSL2 the service is a **systemd user unit**; on macOS a LaunchAgent; on native Windows a Scheduled Task with a Startup-folder fallback. `gateway install` returns once the service is registered, while `gateway start` waits until the Gateway passes health/readiness checks. `openclaw gateway` (or `gateway run`) runs the Gateway in the foreground with logs on stdout for debugging.

```bash
# inspect logs from the Gateway service
openclaw logs --follow

# open the web Control UI
openclaw dashboard
```

The Control UI is served by the Gateway HTTP server on its configured port, by default <http://127.0.0.1:18789>. In remote setups, reach it through Tailscale/VPN or an SSH tunnel instead of exposing the port publicly.

## 4. Configuration

OpenClaw reads an optional **JSON5** config from:

```text
~/.openclaw/openclaw.json
```

If the file is missing, safe defaults apply. The config is validated strictly: unknown keys, malformed types or invalid values make the Gateway refuse to start. The only root-level exception is `$schema` for editor tooling. `openclaw doctor --fix` can migrate/repair legacy keys before startup.

```json5
// ~/.openclaw/openclaw.json
{
  agents: { defaults: { workspace: "~/.openclaw/workspace" } },
  channels: { whatsapp: { allowFrom: ["+15555550123"] } },
}
```

This is a minimal example; do not replace an existing config wholesale. Merge only the keys you intend to change, because the file holds other Gateway, agent, channel and plugin settings. Editing directly triggers hot reload for supported keys; some settings still require a Gateway restart.

Configuration paths and overrides:

| Item | Value |
|---|---|
| Default config file | `~/.openclaw/openclaw.json` |
| Default workspace | `~/.openclaw/workspace` |
| State directory | `~/.openclaw` by default; override with `OPENCLAW_STATE_DIR` |
| Config path override | `OPENCLAW_CONFIG_PATH` |
| Home override | `OPENCLAW_HOME` |
| Isolated dev state | `--dev` uses `~/.openclaw-dev`, default Gateway port `19001`, shifted derived ports |
| Named profile | `--profile <name>` uses `~/.openclaw-<name>` or explicit state/config env paths |

CLI configuration commands:

```bash
openclaw config file                 # print the active config path
openclaw config get agents.defaults.workspace
openclaw config set agents.defaults.userTimezone "Europe/Vienna"
openclaw config unset plugins.entries.brave.config.webSearch.apiKey
openclaw config validate             # validate against the schema
openclaw config schema               # print the authoritative JSON Schema
openclaw doctor --fix                # repair legacy keys / strict-validation failures
```

Other editing paths:

- **Interactive wizard:** `openclaw configure` or `openclaw onboard`.
- **Control UI:** open the dashboard Config tab; it renders a form from the live schema with a Raw JSON editor as an escape hatch.
- **Direct edit:** edit `~/.openclaw/openclaw.json` preserving unrelated settings.
- **Includes and secrets:** the schema supports `$include`, environment substitution and SecretRefs (`env`, `file`, `exec`, `store`). Use SecretRefs/env references instead of pasting long-lived tokens into a world-readable file.

If hot reload or startup fails validation, the Gateway keeps the last accepted configuration; the diagnostics point to `openclaw doctor` and `openclaw doctor --fix`.

## 5. Channels: connecting chat apps

Telegram is the fastest first channel: it needs a bot token and no separate plugin install.

```bash
openclaw channels add --channel telegram --token <bot-token>
openclaw channels status --probe
```

Run `openclaw channels add` without flags to pick a channel interactively. With default hot reload, a running Gateway applies the new account configuration; start the Gateway if it is offline. Verify with `channels status --probe`.

Supported channels include Telegram, WhatsApp, Discord, Slack, Signal, iMessage, Matrix, Mattermost, Microsoft Teams, Feishu, Google Chat, IRC, LINE, Nextcloud Talk, Nostr, QQ Bot, SMS, Tlon, Twitch, WeChat/WeCom (external plugins), WebChat, X/Twitter, Zalo and more. Official-plugin channels can be installed with:

```bash
openclaw plugins install @openclaw/<id>
```

Channel management and safety:

```bash
openclaw channels list
openclaw channels status
openclaw channels remove ...
openclaw pairing list
openclaw pairing approve ...
```

Default access behavior is conservative:

- On a regular host install the Gateway binds to loopback.
- Unknown DM senders usually receive a pairing code instead of having their message processed.
- Group access is allowlisted, often behind a mention gate; per-channel docs state exact defaults.
- `channels.<channel>.allowFrom` limits allowed senders; channel accounts have per-account settings.
- `channels.<channel>.joinIntro: false` disables the one-time introduction posted when the bot joins an allowed group (supported on Discord, LINE, Matrix, Slack, Telegram).
- Multiple configured channels require selecting one with `--channel <name>`; with exactly one configured channel it is the default.

## 6. Daily usage

### Terminal UI and dashboard

```bash
openclaw                 # open the TUI
openclaw tui             # explicit TUI command
openclaw dashboard       # open the web Control UI
openclaw tui --session main --deliver
openclaw tui ws://127.0.0.1:18789 --token <token>
```

`openclaw tui` connects to the Gateway by default; use `--url`, `--token`, `--password`, `--tls-fingerprint` for a remote or secured Gateway. `--session <key>` selects a session, `--deliver` sends replies through configured channels, and `--thinking` overrides the thinking level for the run. `openclaw chat` and `openclaw terminal` are aliases for `tui --local`: they use the embedded agent runtime without a Gateway and refuse to start while a Gateway owns the state directory.

### One-shot and scripted agent turns

```bash
# run a turn in a session derived from a recipient, then deliver the reply
openclaw agent --to +15555550123 --message "status update" --deliver

# target a named agent
openclaw agent --agent ops --message "Summarize logs"

# read the prompt from a file or stdin
openclaw agent --agent ops --message-file ./task.md
cat task.md | openclaw agent --agent ops --message-file -

# explicit session, model, thinking and JSON output
openclaw agent --session-key incident-42 --message "Summarize status" --thinking medium --json

# headless embedded run for CI or coding automation
openclaw agent exec "Run the focused tests and fix failures"
openclaw agent exec --message-file task.md --cwd ./repo
cat task.md | openclaw agent exec --message-file - --json
```

`openclaw agent` runs through the Gateway and accepts `--to`/`--session-key`/`--session-id`/`--agent` as session selectors, `--model`, `--thinking`, `--deliver`, `--reply-channel`, `--reply-to` and `--json`. `openclaw agent exec` is a separate embedded path that needs no Gateway; by default it uses temporary state, creates a fresh session scoped to `--cwd`, and is designed for reproducible headless jobs. It exits 0 on success, 1 on error, 2 on timeout.

### Sending messages from the CLI

```bash
# single send; channel can be inferred when only one is configured
openclaw message send --channel telegram --target @mychat --message "Build finished"

# attach media and dry-run first
openclaw message send --channel slack --target channel:C123 \
  --message "Report attached" --media ./report.pdf --dry-run

# broadcast one payload to multiple targets
openclaw message broadcast --targets channel:123 channel:456 --channel discord \
  --message "Maintenance starts in 10 minutes" --dry-run
```

`openclaw message` supports `send`, `broadcast`, `poll`, `react`, `read`, `edit`, `delete`, `pin`/`unpin`, `search`, threads, roles and moderation actions depending on channel capabilities. Target formats differ by channel: Telegram accepts a chat ID or `@username` (and `<chatId>:topic:<topicId>` for forum topics); Discord/Slack use `channel:<id>` or `user:<id>`; Signal uses E.164, `group:<id>` or `uuid:<id>`; Matrix uses `@user:server`, `!room:server` or `#alias:server`.

### Sessions, automation and status

```bash
openclaw status                       # overall status
openclaw status --usage               # provider usage/quota where supported
openclaw health                       # Gateway health
openclaw sessions list                # list sessions
openclaw sessions tail <key>          # follow a session transcript
openclaw sessions compact <key>       # compact a session transcript
openclaw resume                       # attach the TUI to an existing Gateway session
openclaw cron list                    # scheduled jobs
openclaw hooks list                   # hooks
openclaw skills list                  # installed skills
openclaw skills search <query>        # browse skills
openclaw plugins list                 # installed plugins
openclaw nodes list                   # paired nodes
openclaw devices list                 # paired devices
openclaw logs --follow                # Gateway logs
```

In chat, slash commands include `/status` for quick diagnostics, `/trace` for session-scoped plugin traces, `/config` for persisted config changes and `/debug` for runtime-only overrides (requires `commands.debug: true`). Automation surfaces include cron jobs (`openclaw cron`), hooks, webhooks, subagents and team presets (`openclaw agents team create`). Skills and plugins can add tools and commands; inspect what they can do before installing them from third parties.

### Remote access

Preferred remote access is Tailscale or a VPN. An SSH tunnel is the direct alternative:

```bash
ssh -N -L 18789:127.0.0.1:18789 user@gateway-host
```

The same handshake and Gateway authentication apply over the tunnel. A TUI or client connecting to a remote Gateway URL uses `--url`/`--token`/`--password` or configured remote auth; do not expose a Gateway directly to the public internet without a deliberate authentication and exposure plan.

## 7. Security and operations

OpenClaw ships conservative defaults, but it is an agent with tools and messaging access. Treat it as a privileged automation account:

```bash
openclaw security audit       # inspect configuration and exposure findings
openclaw policy ...           # inspect/test tool policy where configured
openclaw doctor               # configuration/health diagnostics
openclaw triage               # read-only diagnosis bundle for troubleshooting
```

Security checklist:

- **Keep the Gateway on loopback** unless you specifically need remote access; use Tailscale or SSH tunnels. Docker images may default to an exposed bind — pair that with Gateway auth and inspect the exposure runbook before publishing ports.
- **Keep authentication on.** Onboarding defaults to token auth even on loopback. `gateway.auth.mode: "none"` disables shared-secret auth and is only for a fully trusted local machine; never use it on public or untrusted ingress.
- **Pairing is mandatory for non-local clients and nodes**; approve devices deliberately and revoke/rotate tokens you no longer use.
- **Use allowlists and DM pairing.** Unknown DMs are not processed by default; group access is allowlisted. Do not switch to open DM/group policies without understanding the trust boundary.
- **One trust boundary per Gateway.** Mixed-trust or adversarial users need separate Gateways/credentials, ideally separate OS users or hosts. An agent with message-tool access can send across conversations and providers by default; restrict cross-provider messaging when needed.
- **Treat external content as untrusted.** Web pages, emails, room titles, file contents and tool output can carry prompt injection. Prefer stronger/latest-generation models for tool-enabled agents, keep tool policy strict and use sandboxing/approvals for shell, browser and file tools.
- **Protect secrets and state.** Credentials, channel sessions, transcripts and logs can live under `~/.openclaw` (or `$OPENCLAW_STATE_DIR`). Use SecretRefs or environment variables instead of plaintext tokens where possible; do not commit the state directory or config to Git; restrict file permissions and review backups.
- **Review plugins and skills.** Plugins can add tools, channels and commands; install from trusted sources and inspect capabilities before granting access.
- **Keep OpenClaw updated.** Use `openclaw update` and check release notes; security fixes may require a minimum Node version.

Backup and lifecycle commands:

```bash
openclaw backup create        # create a state archive
openclaw backup verify ...
openclaw backup restore ...
openclaw update               # update install (stable/dev channels)
openclaw reset                # destructive: reset config/credentials/sessions
openclaw uninstall            # remove OpenClaw
```

The exact flags for backup/restore and update depend on the installed version; use `openclaw backup --help`, `openclaw update --help` and `openclaw reset --help` before destructive operations.

## 8. First-day workflow

```bash
# 1. install and verify
npx openclaw@latest
openclaw --version
openclaw doctor

# 2. complete onboarding (Quick start is fine for a first local setup)
openclaw onboard

# 3. ensure the background Gateway is running and healthy
openclaw gateway install
openclaw gateway start
openclaw gateway status

# 4. open the dashboard and send a test message in the Control UI
openclaw dashboard

# 5. connect Telegram as the first phone channel
openclaw channels add --channel telegram --token <bot-token>
openclaw channels status --probe

# 6. use the TUI or send a message from the CLI
openclaw
openclaw message send --channel telegram --target @mychat --message "Hello from OpenClaw"

# 7. audit exposure before opening remote access
openclaw security audit
```

## 9. Pitfalls

- **Node version:** OpenClaw needs Node 24.16+ or 26.1+; older Node versions fail before installation or at runtime.
- **Strict config:** unknown keys or malformed JSON5 cause the Gateway to refuse to start. Run `openclaw doctor --fix` and `openclaw config validate`; do not blindly replace `openclaw.json` and lose unrelated settings.
- **Hot reload is not universal:** some settings take effect immediately, others require `gateway restart`; docs mark which keys are restart-only.
- **`--reset` destroys state:** default reset drops config, credentials and sessions; `--reset-scope full` also removes the workspace. Back up first.
- **Local vs Gateway mode:** `openclaw tui --local`, `openclaw chat`, `openclaw terminal` and `openclaw agent --local` use the embedded runtime; they refuse while a Gateway owns the state directory. Use the Gateway path or stop the Gateway first.
- **One Gateway per host:** running two Gateways against the same WhatsApp/Baileys state or state directory creates conflicts.
- **Channel ambiguity:** with more than one configured channel, commands that send need `--channel <name>`; omitting it is an error rather than a guess.
- **Pairing and allowlists block unknown senders by design:** if a channel seems silent, check pairing/allowlists and `openclaw channels status --probe` before changing security settings.
- **Exposed Gateway:** binding `0.0.0.0` or publishing Docker ports without auth exposes messaging and agent tooling. Use loopback + tunnel or hardened auth/Tailscale.
- **Prompt injection through tools/channels:** agents that read web pages, messages or files can be manipulated by their content; constrain tools, sandbox, and monitor actions.
- **Secrets in the state dir:** `~/.openclaw` can contain credentials, channel sessions and transcripts; protect permissions, exclude it from backups you share, and use SecretRefs where possible.
- **Docs move quickly:** OpenClaw is under active development. Command flags and model/provider names change; verify against `openclaw <command> --help` and the official docs for your installed version.
- **No local OpenClaw on the authoring host:** this note is based on the official documentation fetched on 2026-12-22, not on executing the commands locally. Check `openclaw --version` and `--help` on your machine.

## Sources

- OpenClaw docs, *Getting started*: <https://docs.openclaw.ai/start/getting-started>
- OpenClaw docs, *Install*: <https://docs.openclaw.ai/install>
- OpenClaw docs, *Onboarding*: <https://docs.openclaw.ai/start/onboarding>
- OpenClaw docs, *CLI reference*: <https://docs.openclaw.ai/cli>
- OpenClaw docs, *Gateway architecture*: <https://docs.openclaw.ai/concepts/architecture>
- OpenClaw docs, *Configuration*: <https://docs.openclaw.ai/gateway/configuration>
- OpenClaw docs, *Chat channels*: <https://docs.openclaw.ai/channels>
- OpenClaw docs, *Security*: <https://docs.openclaw.ai/gateway/security>
- OpenClaw docs, *CLI: agent*: <https://docs.openclaw.ai/cli/agent>
- OpenClaw docs, *CLI: message*: <https://docs.openclaw.ai/cli/message>
- OpenClaw docs, *CLI: gateway*: <https://docs.openclaw.ai/cli/gateway>
- OpenClaw docs, *CLI: tui*: <https://docs.openclaw.ai/cli/tui>
- Documentation fetched on 2026-12-22; OpenClaw version and flags were not executed locally on the authoring host.

## Related

- [[systemctl]] — the Linux systemd user service that runs the Gateway
- [[ssh]] — SSH tunnels and remote access to a Gateway
- [[ss]] — check listeners and sockets (for example port 18789)
- [[journalctl]] — user/system service logs for Gateway diagnostics
- [[curl]] — HTTP health checks and API probes from scripts
- [[zellij]] — terminal workspace for running monitoring and logs alongside the assistant
