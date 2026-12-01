# Hermes Agent troubleshooting field guide

symptom-first fixes for the most common Hermes Agent errors and setup gotchas. every command, config key, and link here was checked against the live official docs and Hermes Agent v0.23.4 (2026-11-25).

this page is a quick-lookup companion to the official docs, not a replacement for them. start with the [official FAQ & Troubleshooting page](https://hermes-agent.nousresearch.com/docs/reference/faq) for the full upstream reference, and use this page when you want to jump straight from what you see on screen to the fix.

use the search bar at the top of the page (or `Ctrl+K` / `/`) to search by error message, status code, or command.

---

## start here: the first four checks

before editing config files, run these from your terminal to see where the problem actually lives:

```bash
hermes status                  # one-screen health summary (--full for every section, keys redacted)
hermes doctor                  # static setup diagnostics (--fix to auto-repair, --live to probe backends)
hermes logs errors -n 50       # last 50 error lines (also: agent, gateway, desktop, update)
hermes cron doctor             # scheduled-job health checks
```

if dependencies or Python environments look broken after an install or update:

```bash
hermes pm doctor               # check installed packages against the lockfile
hermes pm status               # latest package-manager sync receipt
```

official references: [CLI Commands](https://hermes-agent.nousresearch.com/docs/reference/cli-commands) · [FAQ & Troubleshooting](https://hermes-agent.nousresearch.com/docs/reference/faq) · [Package Management](https://hermes-agent.nousresearch.com/docs/reference/package-management)

---

## 1. install, PATH & updates

### `hermes: command not found` after install

your shell has not reloaded the updated `PATH`.

- **Linux / macOS:** reload your shell profile or open a new terminal:

```bash
source ~/.bashrc    # bash
source ~/.zshrc     # zsh
which hermes
ls ~/.local/bin/hermes
```

if you use another shell config, add `export PATH="$HOME/.local/bin:$PATH"` manually.

- **Windows (PowerShell):** open a new PowerShell window so it picks up `%LOCALAPPDATA%\hermes\bin` from User PATH, or run `& "$env:LOCALAPPDATA\hermes\bin\hermes.exe"` in the current window.

official docs: [FAQ (Installation Issues)](https://hermes-agent.nousresearch.com/docs/reference/faq#installation-issues) · [Windows (Native) Guide](https://hermes-agent.nousresearch.com/docs/user-guide/windows-native#common-pitfalls)

### `uv: command not found` or permission denied during install

- **missing `uv`:**

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
source ~/.bashrc
```

- **permission denied during install:** do not run the installer with `sudo`. it installs to `~/.local/bin`. if you previously installed with `sudo`, remove `/usr/local/bin/hermes` and re-run the standard installer:

```bash
sudo rm /usr/local/bin/hermes
curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash
```

- **permission denied on `source ~/.zshrc`:** fix file permissions on your shell config (`chmod 644 ~/.zshrc`) and reload, or open a new terminal window.

official docs: [FAQ (Installation Issues)](https://hermes-agent.nousresearch.com/docs/reference/faq#installation-issues)

### unsupported Python version

current first-party Hermes Agent installations require **Python 3.14**. the installer and packaged distributions provision their own pinned interpreter, so do not swap the Python binary inside an installed app or container.

run `hermes doctor` and update through your install method ([Updating & Uninstalling](https://hermes-agent.nousresearch.com/docs/getting-started/updating)).

### terminal commands say `node`, `nvm`, `pyenv`, or `cargo: command not found`

Hermes snapshots your shell environment using a login shell (`bash -l`), which reads `~/.bash_profile` and `~/.profile`, and auto-sources `~/.bashrc` by default. if your PATH exports live in `~/.zshrc` or a standalone init file like `~/.nvm/nvm.sh`, list them in `~/.hermes/config.yaml`:

```yaml
terminal:
  shell_init_files:
    - ~/.bashrc
    - ~/.zshrc
    - ~/.nvm/nvm.sh
```

note: setting `shell_init_files` replaces the default `~/.bashrc` auto-source, so include `~/.bashrc` explicitly if you want both. missing files are skipped silently.

official docs: [FAQ (Installation Issues)](https://hermes-agent.nousresearch.com/docs/reference/faq#installation-issues)

### broken dependencies or venv after an update

do not patch the venv with manual `pip install`. Hermes uses `hermes pm` to manage pinned Python environments and tool binaries:

```bash
hermes pm doctor      # compare installed state against the lockfile
hermes pm repair      # rebuild the recorded dependency environment without changing its graph
hermes config check   # check for new or missing config keys
hermes config migrate # interactively add new options
```

official docs: [Package Management](https://hermes-agent.nousresearch.com/docs/reference/package-management) · [Updating & Uninstalling](https://hermes-agent.nousresearch.com/docs/getting-started/updating)

### checking an update before running it (or switching `stable` vs `main`)

source checkouts track the **stable** release channel by default (published `vX.Y.Z` tags only). inspect what an update will touch before running it:

```bash
hermes update --check                 # check if a newer version exists
hermes update --plan                  # read-only fleet plan: install kind, running services, restart path
hermes update --backup                # zip full HERMES_HOME before updating
hermes update --set-channel main      # track every commit on main
hermes update --set-channel stable    # return to tagged releases only
```

packaged installs (macOS DMG, Windows MSIX / Microsoft Store, Docker, Nix, Termux) update through their own updater rather than `hermes update`.

official docs: [Updating & Uninstalling](https://hermes-agent.nousresearch.com/docs/getting-started/updating)

### Windows-specific install & runtime gotchas

- **`[scriptblock]::Create(...)` fails with `The assignment expression is not valid`:** your downloaded `install.ps1` picked up a UTF-8 BOM. use the plain `iex (irm ...)` one-liner, or re-save the script without a BOM.
- **`WinError 193: %1 is not a valid Win32 application`:** a hardcoded tool path bypassed the `.cmd` shim. point at the `.cmd` variant (for example `npx.cmd` instead of `npx`).
- **non-ASCII characters show as `?` in the CLI:** verify `HERMES_DISABLE_WINDOWS_UTF8` is not set, and use Windows Terminal instead of legacy `cmd.exe`.
- **MSIX alias shadowed by another install:** run `Get-Command hermes -All` and check Windows Settings -> Apps -> Advanced app settings -> App execution aliases.
- **YAML breaks after editing config or skills on Windows:** re-save the file as plain UTF-8 without a BOM (a BOM inside a folded YAML scalar silently breaks parsing).
- **Windows Smart App Control blocks unsigned local builds:** run Hermes inside WSL2 via `install.sh` and open `hermes dashboard` in your Windows browser at `http://localhost:9119`.

official docs: [Windows (Native) Guide](https://hermes-agent.nousresearch.com/docs/user-guide/windows-native#common-pitfalls) · [Windows (WSL2) Guide](https://hermes-agent.nousresearch.com/docs/user-guide/windows-wsl-quickstart) · [Web Dashboard](https://hermes-agent.nousresearch.com/docs/user-guide/features/web-dashboard)

---

## 2. providers, auth & API errors

### HTTP 400 on first run

usually a model ID typo, a model that is not enabled on your provider, or an OpenRouter key with zero credits.

```bash
hermes config show    # inspect active provider and model
hermes model          # re-run interactive provider + model selection
```

official docs: [FAQ (Error 400 on first agent run)](https://hermes-agent.nousresearch.com/docs/reference/faq#error-400-on-first-agent-run)

### HTTP 401 after editing `model.provider` by hand

if you edited `model.provider` directly in `config.yaml`, a stale `model.base_url` from the previous provider can remain in the file, sending your new key to the old endpoint.

fix it by switching through `hermes model` (or `/model provider:model` inside a chat), or remove the stale URL explicitly:

```bash
hermes config unset model.base_url
```

official docs: [LLM and Model Providers](https://hermes-agent.nousresearch.com/docs/integrations/providers) · [Configuration](https://hermes-agent.nousresearch.com/docs/user-guide/configuration)

### API key not working

make sure the key matches the provider (an OpenAI key will not work on OpenRouter, and vice versa) and check `~/.hermes/.env` for conflicting entries:

```bash
hermes config show
hermes model          # re-enter credentials cleanly
```

if you are on Nous Portal, check your active OAuth login and routing with `hermes portal info`, or re-run `hermes setup --portal`.

official docs: [FAQ (API key not working)](https://hermes-agent.nousresearch.com/docs/reference/faq#api-key-not-working) · [Nous Portal](https://hermes-agent.nousresearch.com/docs/integrations/nous-portal)

### `/model` only shows one provider, or a model is missing from the picker

- **only one provider listed:** `/model` inside chat only switches between providers you have already configured. exit chat and run `hermes model` from your terminal to add another provider, then start a new session.
- **model is live on the provider, not in the picker list:** the picker reads a curated catalog manifest. you can still select any valid live model directly by typing `/model <slug>` or `/model <provider>:<slug>`.

official docs: [FAQ (/model only shows one provider)](https://hermes-agent.nousresearch.com/docs/reference/faq#model-only-shows-one-provider--cant-switch-providers) · [LLM and Model Providers](https://hermes-agent.nousresearch.com/docs/integrations/providers)

### HTTP 429 rate limits, 5xx overload, or provider outages

set up a primary fallback chain so Hermes switches to a backup provider and model mid-session without losing the conversation:

```bash
hermes fallback add           # pick a backup provider + model
hermes fallback list          # view your chain
hermes fallback check         # static auth + config check (no inference call)
hermes fallback check --live  # send one minimal live probe per entry
```

if a rate-limited primary reports a short reset window and you would rather wait than swap models, set `fallback.min_switch_reset_seconds: 120` in `config.yaml`.

official docs: [Fallback Providers](https://hermes-agent.nousresearch.com/docs/user-guide/features/fallback-providers)

### `"Could not open a stream to <host> after N attempts (request X KB)"`

every connect attempt failed before a single stream event arrived, so nothing was billed. look at the request size in the message:

- **large request (hundreds of KB) while short new chats work:** the endpoint or a reverse proxy in front of it is rejecting large request bodies. raise the proxy body limit, or run `/compress` to shrink the session.
- **small request:** the endpoint is unreachable. check `base_url`, run `hermes logs agent`, and `/retry`.

official docs: [FAQ (Provider & Model Issues)](https://hermes-agent.nousresearch.com/docs/reference/faq#provider--model-issues)

### messaging gateway transport errors ("interrupted" vs "unreachable" vs "could not reach")

chat platforms map raw transport errors to three specific replies that tell you where to look:

| reply in chat | what happened | what to do |
| --- | --- | --- |
| **interrupted mid-request** | connection opened, then reset/EOF mid-stream | `/retry`; if it repeats on long chats, `/compress` |
| **not running or is unreachable** | nothing accepted the connection (refused, DNS, no route) | start the model server or fix `base_url`, then `hermes doctor` |
| **could not reach** (no detail) | generic SDK `APIConnectionError` without a cause | `/retry`, then inspect the raw trace in `hermes logs` |

official docs: [FAQ (Provider & Model Issues)](https://hermes-agent.nousresearch.com/docs/reference/faq#provider--model-issues)

### `"Hermes policy / guardrails"` or `"refused because of a policy on your account"`

- **prose claiming "Hermes policy" refused your request:** Hermes execution controls are always explicit (a tool error naming the blocked command/path, or an approval prompt). a refusal that appears only in assistant prose is almost always the underlying model or provider, not Hermes. run `/status`, and retry the prompt in a fresh session on a different model to isolate it.
- **`refused this request because of a policy on your account`:** the provider rejected your account or data/privacy routing settings (for example an aggregator's data-policy filter excluding every endpoint for that model). Hermes does not retry it; check your provider's account/privacy settings, switch with `/model`, or configure `hermes fallback add`.

official docs: [FAQ (Provider & Model Issues)](https://hermes-agent.nousresearch.com/docs/reference/faq#provider--model-issues) · [Security](https://hermes-agent.nousresearch.com/docs/user-guide/security)

---

## 3. local models (llama.cpp, Ollama, vLLM, SGLang, LM Studio)

### model narrates its plan or prints raw JSON instead of calling tools

your local inference server does not have tool-calling enabled, or the loaded model does not support it through that server's parser:

| server | fix |
| --- | --- |
| **llama.cpp / llama-server** | add `--jinja` to the server startup command |
| **vLLM** | add `--enable-auto-tool-choice --tool-call-parser hermes` |
| **SGLang** | add `--tool-call-parser <parser>` matching the model family |
| **Ollama** | verify the model supports tool calls with `ollama show <model>` |
| **LM Studio** | update to 0.3.6+ and use a model with native tool support |

official docs: [Troubleshooting Local Models](https://hermes-agent.nousresearch.com/docs/integrations/providers#tool-calls-appear-as-text-instead-of-executing)

### model forgets context, loops, or startup shows `"Context limit: 2048 tokens"`

Hermes needs at least **64,000 tokens** of context for reliable tool-using agent runs (the system prompt and tool schemas alone consume several thousand tokens).

two common traps:
1. **Ollama defaults to a small context window** under 24 GB VRAM, and Ollama's `/api/show` reports the model's *maximum* context rather than your active `num_ctx`. check the real `CONTEXT` column with `ollama ps`, set `OLLAMA_CONTEXT_LENGTH=64000` (or `num_ctx` in your Modelfile), and match it in Hermes.
2. **custom endpoints** may report a low or missing context size on `/v1/models`.

set the exact context window in `~/.hermes/config.yaml`:

```yaml
model:
  default: your-model
  provider: custom
  base_url: http://localhost:11434/v1
  context_length: 64000
```

for llama.cpp check `curl http://localhost:8080/props | jq '.default_generation_settings.n_ctx'` and pass `-c 64000`. for vLLM set `--max-model-len`.

official docs: [Troubleshooting Local Models](https://hermes-agent.nousresearch.com/docs/integrations/providers#troubleshooting-local-models) · [FAQ (Context length exceeded)](https://hermes-agent.nousresearch.com/docs/reference/faq#context-length-exceeded)

### `"The model server rejected this request as too large, but this conversation is only about N tokens..."`

on single-slot local servers (Ollama, LM Studio), this usually means another request is holding the server's slot right now, often a background memory review from an earlier session (`thread=bg-review` in `logs/agent.log`). wait a few seconds and run `/retry`.

if it keeps happening with nothing else running, your server loaded the model with a smaller context window than Hermes expects: raise the server's context setting or lower `model.context_length` to match it.

official docs: [FAQ (Context length exceeded)](https://hermes-agent.nousresearch.com/docs/reference/faq#context-length-exceeded)

### local model timeouts or responses cut off mid-sentence

- **timeouts on large local prompts:** Hermes relaxes streaming timeouts for local endpoints automatically (read timeout raised to 1800s). if you still time out on huge contexts, set `HERMES_STREAM_READ_TIMEOUT=1800` in `~/.hermes/.env`.
- **cut off mid-sentence:** check your server's default generation/output token cap (for example SGLang's `--default-max-tokens`) separately from `context_length`.

official docs: [Local LLM on Mac](https://hermes-agent.nousresearch.com/docs/guides/local-llm-on-mac) · [Troubleshooting Local Models](https://hermes-agent.nousresearch.com/docs/integrations/providers#responses-get-cut-off-mid-sentence)

### `"Connection refused"` from WSL2 to a Windows-hosted model server

in WSL2's default NAT networking mode, `http://localhost:<port>` points to WSL2 itself, not the Windows host. follow the WSL2 networking setup in the providers docs to reach a model server running on Windows.

official docs: [WSL2 Networking](https://hermes-agent.nousresearch.com/docs/integrations/providers#wsl2-networking-windows-users)

### local model barely fits VRAM and stalls or spills to system RAM

memory fit includes KV cache and runtime buffers, not just the raw weight file size. overflowing VRAM spills layers into system RAM and slows prefill dramatically. if you use Hermes's built-in local models runtime, check the per-file GPU fit indicator before downloading.

official docs: [Local Models](https://hermes-agent.nousresearch.com/docs/user-guide/local-models)

---

## 4. "my agent feels dumber", memory & token usage

the official [Troubleshooting: "My Agent Feels Dumber"](https://hermes-agent.nousresearch.com/docs/guides/troubleshooting-agent-quality) guide walks through these in priority order. quick map:

### answers suddenly got shallower across the board

check which model the current session is actually running:

```text
/model
/status
```

a plain `/model <name>` switch is **session-only** by default (use `/model <name> --global` or set `model.persist_switch_by_default: true` to persist). changing the main model in the web dashboard applies to **new sessions only**, not already-open chats.

### "I told it to remember something and it forgot in the same session"

working as designed. memory writes persist to disk right away, but the memory block in the system prompt is a **frozen snapshot loaded at session start** so the LLM prompt cache stays intact. the saved entry appears in the system prompt on your **next** session (and stays in the current chat's message history unless compressed away).

official docs: [Persistent Memory](https://hermes-agent.nousresearch.com/docs/user-guide/features/memory) · [Troubleshooting Agent Quality](https://hermes-agent.nousresearch.com/docs/guides/troubleshooting-agent-quality#4-i-told-it-something-and-it-forgot--the-frozen-memory-snapshot)

### "it forgot what we discussed last week"

persistent memory is intentionally small and curated (2,200 chars for `MEMORY.md`, 1,375 chars for `USER.md`). it stores durable facts and preferences, not chat transcripts.

for past-conversation recall, ask the agent to search past sessions (it uses `session_search` over SQLite full-text search). to inspect what is saved in memory and skills, run `hermes journey list`.

official docs: [Troubleshooting Agent Quality](https://hermes-agent.nousresearch.com/docs/guides/troubleshooting-agent-quality#5-memory-is-bounded-and-curated--not-a-transcript)

### long session degrading or losing earlier details

check context pressure and compact cleanly:

```text
/usage
/context
/compress
/compress here 10            # keep the last 10 exchanges verbatim, summarise the rest
/compress focus <topic>      # bias the summary towards one thread
```

with the default `compression.in_place: true`, pre-compaction turns are soft-archived and remain searchable via `session_search`.

official docs: [Troubleshooting Agent Quality](https://hermes-agent.nousresearch.com/docs/guides/troubleshooting-agent-quality#2-check-context-usage)

### high token usage or credits burning fast

measure the fixed prompt overhead first (runs offline, zero API calls):

```bash
hermes prompt-size
hermes prompt-size --platform telegram
```

three biggest levers to cut spend:
1. disable unused toolsets (`hermes tools`) and skills (`hermes skills`).
2. avoid switching `/model` back and forth inside a long session: every `/model` switch breaks the prompt cache so the next turn re-reads the entire conversation at full input price. route side tasks via `delegation` or start a fresh `/new` session instead.
3. use `/compress` regularly in long sessions rather than carrying huge tool outputs forever.

official docs: [FAQ (High token usage)](https://hermes-agent.nousresearch.com/docs/reference/faq#high-token-usage) · [FAQ (Multi-model workflows)](https://hermes-agent.nousresearch.com/docs/reference/faq#using-different-models-for-different-tasks-multi-model-workflows)

### context file (`.hermes.md`, `AGENTS.md`, `CLAUDE.md`) only loads sometimes

- **only one project context type loads per session** (first match wins): `.hermes.md` -> `AGENTS.override.md` -> `AGENTS.md` -> `CLAUDE.md` -> `.cursorrules`.
- **gateway and cron sessions** start in `terminal.cwd` (your home directory if unset), not your repo folder, so project files in a repo will not load at startup unless `terminal.cwd` points there or the agent reads into that folder (progressive subdirectory discovery works for `AGENTS.md`/`CLAUDE.md`).
- **`SOUL.md`** loads from `HERMES_HOME/SOUL.md` only, never from the project working directory.
- symlinks pointing outside the project root are skipped for security.

official docs: [Context Files](https://hermes-agent.nousresearch.com/docs/user-guide/features/context-files)

### agent lost a skill or tool it used to have

check what is actually active in the current session:

```text
/skills
/reload-skills
/tools list
/tools enable <toolset>
/context all
```

starting a chat with `hermes chat -t "terminal"` trims the toolset for that session.

official docs: [Troubleshooting Agent Quality](https://hermes-agent.nousresearch.com/docs/guides/troubleshooting-agent-quality#6-check-that-skills-and-tools-are-loaded)

---

## 5. messaging gateway (Telegram, Discord, Slack, WhatsApp)

### bot not responding or gateway will not start

```bash
hermes gateway status
hermes gateway start
hermes logs gateway -n 50
hermes config show
```

if a messaging dependency is missing on a source install, run `hermes pm doctor` (or `hermes pm repair`). verify your bot token with `hermes gateway setup`, and check for port conflicts (`lsof -i :8080`) if using webhook platforms.

official docs: [FAQ (Messaging Issues)](https://hermes-agent.nousresearch.com/docs/reference/faq#messaging-issues) · [Messaging Gateway](https://hermes-agent.nousresearch.com/docs/user-guide/messaging)

### Telegram bot works only one way or drops updates

if you see `terminated by other getupdates request` in `hermes logs gateway`, **two processes are polling the same Telegram bot token** (most commonly Hermes Desktop plus a separate `systemd`/`launchd` gateway, or two profiles reusing one token).

stop the duplicate gateway and keep a strict **one bot token per profile** rule (create extra bots via `@BotFather`).

official docs: [FAQ (Can two profiles share the same bot token?)](https://hermes-agent.nousresearch.com/docs/reference/faq#can-two-profiles-share-the-same-bot-token) · [Telegram](https://hermes-agent.nousresearch.com/docs/user-guide/messaging/telegram)

### allowlist confusion (bot ignores messages or lets the wrong person talk)

check which authorisation mode is active in `~/.hermes/config.yaml`:

| mode | behaviour |
| --- | --- |
| **Allowlist** | only listed user IDs can interact |
| **DM pairing** | first user to DM claims exclusive access |
| **Open** | anyone can interact (avoid in production) |

official docs: [FAQ (Allowlist confusion)](https://hermes-agent.nousresearch.com/docs/reference/faq#allowlist-confusion--who-can-talk-to-the-bot)

### Telegram spams tool logs, or skills hit the 100 slash-command limit

- **hide tool activity and logs:** set `display.tool_progress: "off"` (or `"new"` for brief one-liners) in `config.yaml`, and optionally enable `/verbose` with `display.tool_progress_command: true`.
- **Telegram 100-command limit / missing skill commands:** disable unused skills for Telegram via `hermes skills config` (which writes `platform_disabled` under `skills:` in `config.yaml`), then stop and start the gateway so the Telegram command menu rebuilds.

official docs: [FAQ (Workflows & Patterns)](https://hermes-agent.nousresearch.com/docs/reference/faq#workflows--patterns)

### WSL2: gateway disconnects or `hermes gateway start` fails

WSL2 systemd is off by default and can drop across Windows idle/restarts. either run the gateway in foreground inside `tmux`:

```bash
tmux new -s hermes 'hermes gateway run'
```

or enable systemd in `/etc/wsl.conf` (`[boot]` / `systemd=true`), run `wsl --shutdown` in PowerShell, and verify with `systemctl is-system-running`.

official docs: [FAQ (WSL gateway)](https://hermes-agent.nousresearch.com/docs/reference/faq#wsl-gateway-keeps-disconnecting-or-hermes-gateway-start-fails)

### macOS: gateway cannot find `node`, `ffmpeg`, or Homebrew tools

`launchd` inherits a bare PATH (`/usr/bin:/bin:/usr/sbin:/sbin`), which breaks the WhatsApp bridge (`node not found`) or voice transcription (`ffmpeg not found`). re-snapshot your current shell PATH into the plist:

```bash
hermes gateway install
hermes gateway start
```

verify with `/usr/libexec/PlistBuddy -c "Print :EnvironmentVariables:PATH" ~/Library/LaunchAgents/ai.hermes.gateway.plist`.

official docs: [FAQ (macOS gateway PATH)](https://hermes-agent.nousresearch.com/docs/reference/faq#macos-nodejs--ffmpeg--other-tools-not-found-by-gateway)

### Windows: gateway will not stay running after login

run `hermes gateway status` to inspect the Task Scheduler entry and live PID. if Group Policy blocks `ONLOGON` triggers, inspect the task failure reason with:

```powershell
schtasks /Query /TN Hermes_Gateway /V /FO LIST
```

(for a named profile, use `Hermes_Gateway_<profile>`.)

official docs: [Windows (Native) Guide](https://hermes-agent.nousresearch.com/docs/user-guide/windows-native#common-pitfalls)

### shared threads & multiple agents on one WhatsApp number

- **shared conversation for multiple users:** Slack sessions key by thread and Discord sessions key by channel (shared context). on per-user platforms, use a dedicated Slack thread or Discord channel.
- **multiple agents on one WhatsApp number:** WhatsApp (Baileys) holds one session per phone number, so two profiles cannot bind to the same number. use separate numbers per profile, use `/personality` / cron jobs in one profile, or move multi-bot setups to Telegram or Discord.

official docs: [FAQ (Workflows & Patterns)](https://hermes-agent.nousresearch.com/docs/reference/faq#workflows--patterns)

---

## 6. cron & scheduled jobs

### jobs are not firing

work through these four checks in order:

1. **is the job active?** run `hermes cron list` and confirm `[active]` (not `[paused]` or `[completed]`). one-shot schedules (`30m`, `1d`, ISO timestamp) disappear after firing once.
2. **is the gateway running?** cron is ticked every 60 seconds by the gateway background thread. a plain `hermes chat` CLI session does **not** fire cron jobs. run `hermes gateway status` and `hermes gateway start`. (`hermes cron tick` also requires a running gateway for agent jobs.)
3. **is the clock/timezone right?** jobs use the host's local timezone; compare `date` against `next_run` in `hermes cron list`.
4. **run the built-in check:** `hermes cron doctor`.

official docs: [Cron Troubleshooting](https://hermes-agent.nousresearch.com/docs/guides/cron-troubleshooting)

### job runs, but delivers nothing

- **wrong delivery target:** target names (`telegram`, `discord`, `slack`, `origin`, `local`, or `platform:chat_id`) are case-sensitive and require that platform's credentials in `.env`.
- **`[SILENT]` suppression:** if the agent output contains `[SILENT]` anywhere (even inside an explanation), delivery is intentionally suppressed. prompt it to reply with *only* `[SILENT]` when nothing changed.
- **missing bot permissions:** Telegram bots need admin/post rights in target groups/channels; Discord bots need send permission in the channel; Slack bots need `chat:write` and workspace membership.
- **relay-fronted platforms (Hermes Cloud / Team Gateway):** delivery goes through the running gateway's live relay adapter. start the gateway; standalone `hermes cron run <id>` forwards over `api_server` (needs `API_SERVER_KEY`, 16+ chars).
- **wrapping issues:** if a downstream platform dislikes the default header/footer, set `cron.wrap_response: false` in `config.yaml`.

official docs: [Cron Troubleshooting (Delivery Failures)](https://hermes-agent.nousresearch.com/docs/guides/cron-troubleshooting#delivery-failures)

### skill or script fails inside a cron job

- **script not found:** pass an absolute path (`hermes cron edit <job_id> --script ~/.hermes/scripts/your-script.py`).
- **skill not found:** skill names are case-sensitive and must match the installed folder name from `hermes skills list`.
- **interactive tools unavailable:** cron disables `cronjob`, `messaging`, and `clarify` toolsets by design so headless jobs cannot loop or stall waiting for user input.

official docs: [Cron Troubleshooting (Skill Loading Failures)](https://hermes-agent.nousresearch.com/docs/guides/cron-troubleshooting#skill-loading-failures)

### lock contention or `jobs.json` permissions

if duplicate Hermes processes contend on the cron store or `jobs.json` is unreadable:

```bash
ps aux | grep hermes
ls -la ~/.hermes/cron/jobs.json
chmod 600 ~/.hermes/cron/jobs.json
hermes logs agent -n 50
```

official docs: [Cron Troubleshooting (Job Errors and Failures)](https://hermes-agent.nousresearch.com/docs/guides/cron-troubleshooting#job-errors-and-failures)

---

## 7. browser, credential vault, security & terminal

### agent refuses to type my password or log into a site

working as designed. Hermes keeps passwords out of the model context using the built-in encrypted **Credential Vault** (`browser_vault`). never paste a password into chat.

save the login once (including optional 2FA authenticator setup keys) and the agent can sign in on that exact origin without ever seeing the secret:

```bash
hermes vault add        # save a login, card, or address
hermes vault list       # list saved handles (metadata only, never secrets)
hermes vault sources    # check detected 1Password (op) / Bitwarden (bw) CLIs
```

on Desktop, manage them in **Settings -> Passwords & Logins**. if `op` (1Password) or `bw` (Bitwarden) is installed and signed in, Hermes picks it up automatically.

note: headless sessions (cron, webhooks, API server) can use saved local vault logins, but cannot answer interactive save prompts or card-payment confirmations.

official docs: [Passwords & Logins](https://hermes-agent.nousresearch.com/docs/user-guide/features/credential-vault)

### browser tool times out, or WSL2 cannot control Windows Chrome

- **browser launch timeouts:** run `hermes doctor` and `hermes pm doctor`, check `hermes tools`, and raise `browser.command_timeout` in `config.yaml` if first Chromium startup is slow.
- **WSL2 + signed-in Windows Chrome:** prefer adding `chrome-devtools-mcp` as an MCP server through `cmd.exe` or `powershell.exe` rather than trying to bridge `/browser connect` across the WSL2/Windows boundary.

official docs: [Browser Automation](https://hermes-agent.nousresearch.com/docs/user-guide/features/browser) · [FAQ (WSL2 + Chrome)](https://hermes-agent.nousresearch.com/docs/reference/faq#i-run-hermes-in-wsl2-whats-the-best-way-to-control-my-normal-windows-chrome)

### command blocked as dangerous, or agent refuses to reboot the host

- **dangerous command prompt (`rm -rf`, `DROP TABLE`, etc.):** safety approval is on by default. review the command and approve with `y`, or add explicit patterns to `command_allowlist` in `config.yaml`.
- **host shutdown/reboot refused with no override:** host power commands (`shutdown`, `reboot`, `halt`, `poweroff`, `systemctl reboot`) sit on the hardline blocklist because the agent has no recovery path once the machine goes down. run host reboots outside the agent (OS scheduler or SSH).

official docs: [Security](https://hermes-agent.nousresearch.com/docs/user-guide/security) · [FAQ (Terminal Issues)](https://hermes-agent.nousresearch.com/docs/reference/faq#terminal-issues)

### `sudo` fails via Telegram, Discord, or Slack

messaging gateways run without an interactive TTY, so `sudo` cannot prompt for a password. either ask the agent for a non-root approach, allow passwordless `sudo` for specific narrow commands in `/etc/sudoers`, or run admin tasks from `hermes chat` in a real terminal.

official docs: [FAQ (sudo via gateway)](https://hermes-agent.nousresearch.com/docs/reference/faq#sudo-not-working-via-messaging-gateway)

### Docker terminal backend will not connect

confirm the Docker daemon is running and your user belongs to the `docker` group:

```bash
docker info
sudo usermod -aG docker $USER
newgrp docker
docker run hello-world
```

official docs: [FAQ (Docker backend)](https://hermes-agent.nousresearch.com/docs/reference/faq#docker-backend-not-connecting)

---

## 8. MCP servers

### MCP server not connecting

verify the server runtime and test launching the server binary directly before debugging inside Hermes:

```bash
node --version
npx --version
npx -y @modelcontextprotocol/server-filesystem /path/to/allowed/dir
```

check your `mcp_servers:` block in `~/.hermes/config.yaml`, and if MCP Python deps look missing on a source install, run `hermes pm doctor`.

### MCP tools not showing up

- run `/reload-mcp` after editing `config.yaml` (or start a fresh `hermes chat`).
- check `hermes config show` for `tools.include`, `tools.exclude`, or `enabled: false` under that server.
- confirm the server implements `tools/list`, and check `hermes logs` for startup errors.

### MCP timeout errors

if an MCP server **crashes mid-request**, Hermes reports it as a timeout. check the MCP server's own logs (not only `hermes logs`), confirm the process stays alive, and increase the server timeout in `config.yaml` if the tool is legitimately slow.

official docs: [FAQ (MCP Issues)](https://hermes-agent.nousresearch.com/docs/reference/faq#mcp-issues) · [MCP](https://hermes-agent.nousresearch.com/docs/user-guide/features/mcp)

---

## 9. profiles & machine migration

### two agents corrupting memory or colliding on one bot token

- **never run two live agents against the same profile or `HERMES_HOME`:** both write memory and state concurrently, degrading stored state over time. use one profile per agent (`hermes profile create <name>`).
- **one bot token per profile:** two gateways cannot share the same Telegram/Discord bot token.

official docs: [Profiles](https://hermes-agent.nousresearch.com/docs/user-guide/profiles) · [FAQ (Profiles)](https://hermes-agent.nousresearch.com/docs/reference/faq#profiles)

### profile folder exists, but `hermes -p <name>` says it is missing

a directory under `~/.hermes/profiles/` only counts as a valid profile when it holds at least one identity file (`config.yaml`, `.env`, `SOUL.md`, `profile.yaml`, `auth.json`, or `state.db`). a leftover bare directory is ignored, and `hermes profile create <name>` refuses to overwrite it until you move or remove the empty folder.

official docs: [FAQ (How many profiles can I run?)](https://hermes-agent.nousresearch.com/docs/reference/faq#how-many-profiles-can-i-run)

### moving Hermes to a new machine vs sharing a single profile

| goal | commands | credentials included? |
| --- | --- | --- |
| **full machine migration** | `hermes backup` -> `hermes import <archive>.zip` | yes (`.env` and `auth.json`) |
| **port or share one profile** | `hermes profile export <name> ./out.tar.gz` -> `hermes profile import ./out.tar.gz <name>` | no (stripped for safe sharing) |

**vault keychain gotcha:** if you migrated your Credential Vault key into the OS keychain (`vault.key_storage: keychain`), backups hold ciphertext without the key. run `hermes vault key migrate --to file` before backing up for a machine move.

official docs: [FAQ (Exporting Hermes)](https://hermes-agent.nousresearch.com/docs/reference/faq#exporting-hermes-to-another-machine) · [Passwords & Logins (Key storage)](https://hermes-agent.nousresearch.com/docs/user-guide/features/credential-vault#where-the-vault-key-is-kept)

### applying one API key or setting across every profile

profiles are isolated by design (no automatic config inheritance). to set a value across all profiles at once, loop `hermes -p <profile> config set <key> <value>` over `hermes profile list`.

official docs: [Profiles](https://hermes-agent.nousresearch.com/docs/user-guide/profiles)

---

## still stuck?

1. check the [official FAQ & Troubleshooting](https://hermes-agent.nousresearch.com/docs/reference/faq) and [CLI Commands](https://hermes-agent.nousresearch.com/docs/reference/cli-commands).
2. search [NousResearch/hermes-agent issues](https://github.com/NousResearch/hermes-agent/issues) or ask in the [Nous Research Discord](https://discord.gg/nousresearch).
3. when filing a bug report, attach `hermes --version`, `python3 --version`, your OS, the exact error text, and the relevant lines from `hermes logs errors`.
4. spotted a missing symptom or a stale fix on this page? [open an issue on hermes-recipes](https://github.com/notwitcheer/hermes-recipes/issues).

---

<div style="margin:1.5rem 0;padding:1rem 1.2rem;border:1px solid rgba(255,179,0,0.35);border-radius:8px;background:rgba(255,179,0,0.06);">
  <p style="margin:0 0 0.5rem 0;"><strong>the witcheer almanac</strong>: one weekly curated dispatch on Hermes Agent tips, community builds, and local model benchmarks. plus the full starter pack on confirm.</p>
  <form action="https://buttondown.com/api/emails/embed-subscribe/witcheer" method="post" target="_blank" style="display:flex;flex-wrap:wrap;gap:0.5rem;align-items:center;margin:0;">
    <input type="email" name="email" required placeholder="you@example.com" aria-label="Email address" style="flex:1;min-width:220px;padding:0.5rem 0.75rem;border-radius:6px;border:1px solid rgba(255,255,255,0.2);background:rgba(0,0,0,0.35);color:inherit;font-size:0.9rem;" />
    <input type="hidden" name="tag" value="recipes" />
    <input type="hidden" name="embed" value="1" />
    <button type="submit" style="padding:0.5rem 1rem;border-radius:6px;border:none;background:#ffb300;color:#111;font-weight:600;font-size:0.9rem;cursor:pointer;">Subscribe</button>
  </form>
  <p style="margin:0.45rem 0 0 0;font-size:0.8rem;opacity:0.75;">no spam, no sponsors. check your inbox to confirm. <a href="https://buttondown.com/witcheer/archive/">read past issues</a>.</p>
</div>
