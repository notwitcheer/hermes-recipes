# Nous Portal profile presets

one-command Hermes Agent profile distributions tuned for [Nous Portal](https://portal.nousresearch.com/models).

in a default Hermes Agent install, `auxiliary.<task>.provider: auto` routes every side task (vision, context compression, smart approvals, session titles, monitors) to your main model ([docs](https://hermesagent.com/docs/user-guide/configuration#auxiliary-models)). these presets pin every side task and subagent reader to low-cost Portal models picked from our own API probes, and pair each profile with the toolsets, instructions, skills, and starter routines built for its job.

each preset lives in its own repository because `hermes profile install` reads `distribution.yaml` from a repository root ([docs](https://hermesagent.com/docs/user-guide/profile-distributions)). prices move on the Portal, so every repo README holds its dated probe numbers and links the live catalogue at [portal.nousresearch.com/models](https://portal.nousresearch.com/models).

## which preset fits your job

| preset | job | install command | repo |
|---|---|---|---|
| **portal-affordable** | general everyday use on low spend | `hermes profile install --alias https://github.com/notwitcheer/portal-affordable` | [notwitcheer/portal-affordable](https://github.com/notwitcheer/portal-affordable) |
| **portal-coder (mid / premium)** | coding planner + cheap delegated executor | `hermes profile install --alias https://github.com/notwitcheer/portal-coder-mid` | [mid](https://github.com/notwitcheer/portal-coder-mid) / [premium](https://github.com/notwitcheer/portal-coder-premium) |
| **portal-assistant** | everyday personal assistant and reminders | `hermes profile install --alias https://github.com/notwitcheer/portal-assistant` | [notwitcheer/portal-assistant](https://github.com/notwitcheer/portal-assistant) |
| **portal-mail** | isolated Gmail/Outlook inbox triage | `hermes profile install --alias https://github.com/notwitcheer/portal-mail` | [notwitcheer/portal-mail](https://github.com/notwitcheer/portal-mail) |
| **portal-wiki** | Obsidian / `llm-wiki` markdown research vault | `hermes profile install --alias https://github.com/notwitcheer/portal-wiki` | [notwitcheer/portal-wiki](https://github.com/notwitcheer/portal-wiki) |

---

## 1. portal-affordable

**job:** general-purpose Nous Portal profile tuned for low spend. lets you `/model` up to a frontier model for a hard turn while vision, compression, approvals, and titles stay cheap.

```bash
hermes profile install --alias https://github.com/notwitcheer/portal-affordable
portal-affordable setup
portal-affordable chat
```

**what it pins (`v0.1.0`, `hermes_requires: >=0.21.0`):**

- main model: `deepseek/deepseek-v4-flash-0731`, with `display.show_cost: true`
- vision: `inclusionai/ling-3.0-flash-vl` (fallbacks `google/gemma-4-26b-a4b-it`, `openai/gpt-4.1-nano`)
- compression: `deepseek/deepseek-v4-flash-0731` (`reasoning_effort: low`, fallback `openai/gpt-5-nano`)
- smart approval: `openai/gpt-5-nano` (`reasoning_effort: low`, fallback `deepseek/deepseek-v4-flash-0731`)
- titles and light side tasks: `inclusionai/ling-3.0-flash`
- memory and skill writers (`background_review`, `curator`) and planners stay on `auto`

repo: [github.com/notwitcheer/portal-affordable](https://github.com/notwitcheer/portal-affordable)

---

## 2. portal-coder (mid and premium)

**job:** software engineering with a strong planner that reviews and runs tests, plus a low-cost delegated executor (`delegate_task`) for multi-file edits. shipped in two standalone repositories for two planner budgets.

```bash
# mid-price planner (GLM-5.3)
hermes profile install --alias https://github.com/notwitcheer/portal-coder-mid
portal-coder-mid setup

# premium planner (Claude Sonnet 5.5)
hermes profile install --alias https://github.com/notwitcheer/portal-coder-premium
portal-coder-premium setup
```

**what it pins (`v0.1.0`, `hermes_requires: >=0.22.4`):**

- main planner: `z-ai/glm-5.3` (mid) or `anthropic/claude-sonnet-5.5` (premium)
- delegated coding (`delegation.model`): `openai/gpt-6-luna` (fallback `deepseek/deepseek-v4.1-flash` on mid, `anthropic/claude-haiku-5.5` on premium)
- coding posture: `agent.coding_context: focus`, plan-before-edit `agent.coding_instructions`, `approvals.mode: smart` with custom `smart_policy` escalating force pushes and out-of-project `rm -rf`
- vision, compression, and smart approval: `openai/gpt-6-luna` (fallback `anthropic/claude-haiku-5.5`)
- titles and light side tasks: `inclusionai/ling-3.0-flash` (fallback `openai/gpt-6-luna`)
- `/review`, `background_review`, `curator`, `kanban_decomposer`, and `goal_judge` stay on `auto`

repos: [github.com/notwitcheer/portal-coder-mid](https://github.com/notwitcheer/portal-coder-mid) · [github.com/notwitcheer/portal-coder-premium](https://github.com/notwitcheer/portal-coder-premium)

---

## 3. portal-assistant

**job:** everyday personal assistant for reminders, notes, short drafts, and voice replies from the Hermes mobile app or a messaging gateway.

```bash
hermes profile install --alias https://github.com/notwitcheer/portal-assistant
portal-assistant setup
portal-assistant config set timezone Europe/London
portal-assistant chat
```

**what it pins (`v0.1.1`, `hermes_requires: >=0.22.7`):**

- main model: `openai/gpt-6-luna`, `display.show_cost: true`, `approvals.mode: smart`
- eager reminders: removes `cronjob_manage` from `tools.tool_search.defer` so recurring reminders load on the first turn
- behaviour and safety: ask-before-acting `SOUL.md`, plus a trimmed `platform_toolsets.telegram` list (no terminal, code execution, browser automation, subagents, image generation, or computer use over Telegram)
- vision and smart approval: `openai/gpt-6-luna` (fallbacks `google/gemma-4-26b-a4b-it` and `anthropic/claude-haiku-5.5`)
- compression: `deepseek/deepseek-v4-flash-0731` (`reasoning_effort: low`, fallback `openai/gpt-6-luna`)
- titles and light side tasks: `deepseek/deepseek-v4-flash-0731` (fallback `mistralai/mistral-small-2603`)
- `background_review`, `curator`, `review`, `kanban_decomposer`, `goal_judge`, and `voice_chat` stay on `auto`

repo: [github.com/notwitcheer/portal-assistant](https://github.com/notwitcheer/portal-assistant)

---

## 4. portal-mail

**job:** isolated inbox triage for Gmail, Outlook, and Google Calendar over Nous Portal hosted connectors, built to stop prompt injection in hostile email bodies from reaching your shell, files, or web tools.

```bash
hermes profile install --alias https://github.com/notwitcheer/portal-mail
portal-mail setup
portal-mail connectors connect gmail
portal-mail config set timezone Europe/London
portal-mail chat
```

**what it pins (`v0.1.0`, `hermes_requires: >=1.0.0`):**

- main model: `deepseek/deepseek-v4.1-flash` (fallbacks `deepseek/deepseek-v4-flash-0731`, `z-ai/glm-5.3-flash`)
- cross-surface isolation: `agent.disabled_toolsets` strips `terminal`, `code_execution`, `browser`, `computer_use`, `file`, `web`, `image_gen`, and `delegation` across CLI, Hermes Desktop, mobile, gateways, and cron; `approvals.cron_mode`, `single_query_mode`, and `unattended_mode` all set to `deny`
- instructions, skill, and routine: draft-only untrusted-input `SOUL.md`, bundled `skills/inbox-triage/SKILL.md` (4 fixed buckets), eager `cronjob_manage` and `todo_list`, and a paused weekday 08:30 morning inbox brief in `cron/jobs.json`
- vision: `google/gemma-4-26b-a4b-it` (fallback `qwen/qwen4-35b-a3b`)
- compression: `deepseek/deepseek-v4-flash-0731` (`reasoning_effort: low`, fallback `qwen/qwen4-35b-a3b`)
- smart approval: `tencent/hy4-flash` (fallbacks `z-ai/glm-5.3-flash`, `anthropic/claude-haiku-5.5`)
- mail-importance `monitor`, titles, and light side tasks: `deepseek/deepseek-v4-flash-0731` (fallback `qwen/qwen4-35b-a3b`)

repo: [github.com/notwitcheer/portal-mail](https://github.com/notwitcheer/portal-mail)

---

## 5. portal-wiki

**job:** persistent markdown knowledge base and research assistant (Obsidian and `llm-wiki` compatible) with parallel source-reading subagents, read-only raw captures, contradiction tracking, and a weekly lint routine.

```bash
hermes profile install --alias https://github.com/notwitcheer/portal-wiki
portal-wiki setup
portal-wiki skills install official/research/llm-wiki
portal-wiki config set timezone Europe/London
portal-wiki chat
```

**what it pins (`v0.1.0`, `hermes_requires: >=1.0.0`):**

- main synthesiser: `anthropic/claude-haiku-5.5` (fallbacks `xiaomi/mimo-v2.6-pro`, `deepseek/deepseek-v4-pro`)
- parallel source reader (`delegation.model`): `deepseek/deepseek-v4-flash-0731` (cross-lab fallback `qwen/qwen4-35b-a3b`, inherits Portal login)
- wiki posture: optional `WIKI_PATH` env var (`~/wiki` default), `agent.disabled_toolsets` stripping `computer_use` and `image_gen`, `approvals.mode: smart` with `smart_policy` escalating writes inside `raw/` and `cron_mode`/`single_query_mode`/`unattended_mode: deny`, eager `session_search` and `cronjob_manage`
- instructions, skill, and routine: grounding and `raw/` immutability `SOUL.md`, bundled `skills/wiki-research-fanout/SKILL.md` (3+ URL fan-out contract, contested-fact reconciliation, 9-point lint), and a paused Sunday 09:00 `weekly-wiki-lint` cron in `cron/jobs.json`
- vision: `google/gemma-4-26b-a4b-it` (fallback `qwen/qwen4-35b-a3b`)
- compression: `deepseek/deepseek-v4-flash-0731` (`reasoning_effort: low`, fallbacks `qwen/qwen4-35b-a3b`, `anthropic/claude-haiku-5.5`)
- smart approval: `tencent/hy4-flash` (fallbacks `z-ai/glm-5.3-flash`, `anthropic/claude-haiku-5.5`)
- titles, `monitor`, and light side tasks: `deepseek/deepseek-v4-flash-0731` (fallback `qwen/qwen4-35b-a3b`)

repo: [github.com/notwitcheer/portal-wiki](https://github.com/notwitcheer/portal-wiki)

---

## keeping your own profile

installing a distribution replaces that profile's `config.yaml`. if you want to keep your existing profile and apply only the model pins and guardrails, each repository's README includes a copy-paste `hermes config set` overlay block.

## how models are picked

every model pin comes from concurrent probes run directly through the Nous Portal API (`https://inference-api.nousresearch.com/v1/models`) using Hermes Agent's own prompts and tool schemas, preferring non-promotional slugs with no expiry date. memory and skill writers (`background_review` and `curator`) stay on `auto` across all five presets so weak models do not write to long-term memory.

found a broken slug or a better Portal model for one of these jobs? open an issue on that preset's repo or on [notwitcheer/hermes-recipes](https://github.com/notwitcheer/hermes-recipes/issues).
