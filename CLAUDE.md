<!-- Copyright 2026 Anthropic PBC -->
<!-- SPDX-License-Identifier: Apache-2.0 -->

# hire-agent — "hire a homelab agent" skill (homelab fork)

## What this project is
`djdubd/hire-agent` is a **homelab fork** of `anthropics/launch-your-agent`. It keeps the upstream's
entire methodology — the interview, build-sheet-as-source-of-truth, evals/golden-set discipline, the
NEXT-DIRECTIONS v1/v2 framing, the overview dashboard, the celebratory close-out — and re-points every
"launch/grade/run" mechanic OFF Claude Managed Agents (CMA) **cloud** and ONTO the homelab
**subscription** runtime. A Claude Code **skill** (`hire-agent`) helps a technical builder go
interview → build kit → run → eval → iterate → scheduled deployment.

**There is no Anthropic API key, no Console, no hosted sandbox, no Vault — ever.** Everything runs on
Dan's Max subscription. Execution is a headless `claude -p` agent loop on the homelab control box
(`gemini-cli`, working dir `/mnt/apps`); scheduling is **systemd timers**; delivery is the **Discord
bot** (to the `claude-managed-agents` channel); secrets are **local config files only**.

> **Source of truth for the runtime = `references/homelab-runtime.md`** (it replaces upstream's
> `cma-api.md`). The proven **reference implementation** is the Morning Digest at
> `/mnt/apps/agents/morning-digest/` — match its `run.sh` / `prompt.md` / systemd units exactly.

## CMA vocabulary is a teaching device only
Keep CMA primitive names (Agent, Session, Outcome, Environment, Deployment, Memory, Vault) ONLY to
teach the concept, and **always gloss each to its homelab equivalent** (see the swap map in
`homelab-runtime.md`). Never leave the reader thinking they need a cloud account or API key.

## Repo map
| Path | What it is |
|---|---|
| `.claude/skills/hire-agent/SKILL.md` | **The launcher skill** (4 phases): Phase 1 interview kept ~verbatim; Phases 2–4 target the homelab runtime (folder + `run.sh` + systemd + Discord). |
| `.claude/skills/hire-agent/references/homelab-runtime.md` | **Runtime source of truth** — `claude -p` flags, the swap map, the per-agent folder contract, `run.sh`/systemd templates, the Discord helper (UA header gotcha), self-grade + evals. Replaces `cma-api.md`. |
| `.claude/skills/hire-agent/references/cma-api.md` | Upstream cloud reference, **kept for upstream-diffing only** — NOT the runtime. Do not point builders at it. |
| `.claude/skills/hire-agent/references/{interview,examples-bank,mock-connectors}.md` | Interview clusters · sourced archetypes · mock-connector patterns. Substrate-agnostic; kept ~verbatim. |
| `.claude/skills/hire-agent/references/{build-sheet.example.json,overview-template.html}` | Build-sheet shape + the live-schema overview dashboard (lightly de-clouded). |
| `.claude/skills/agent-closeout/SKILL.md` | **Companion close-out skill** `agent-closeout` — overview regen, primitives recap, run log + live status, 1–2 tailored upgrades, hygiene sweep. De-clouded to the homelab runtime. hire-agent's Phase 4 invokes it. |
| `cma-primitives.md` | Upstream CMA primitive inventory — **reference/diffing only**, not how we run. |
| `ui/` | The overview example + example build sheet (open locally in a browser). |
| `/root/launch-your-agent-upstream/` | **Pristine upstream clone** (moved out of `/mnt/apps` so its skills don't collide); also added as the `upstream` git remote for diffing. |

## Key decisions (the swap, locked)
- **Subscription runtime, no API key.** `claude -p` (headless) draws from the Max plan; remote-control
  is subscription-only and an API key would BREAK it. Drop the upstream key/handover step entirely.
- **Agent = a folder, not a cloud resource.** Each agent lives at `/mnt/apps/agents/<name>/`
  (`prompt.md` == CMA "system", `run.sh`, `outcome.md`, `build-sheet.json`, `state/`, `evals/`,
  `agent-overview.html`, `NEXT-DIRECTIONS.md`). Versioning = git history. See `homelab-runtime.md`.
- **Run = `claude -p` loop.** `run.sh` runs `claude -p "<prompt>" --model claude-sonnet-4-6
  --allowedTools "Bash Read Grep Glob WebFetch"` (Sonnet for routine summarizers; Opus only when the
  job needs it). `--allowedTools` is mandatory so unattended runs never block on a permission prompt.
- **Self-grade = self-verify-in-prompt (v0); optional grader pass (v1).** v0: the prompt's HARD RULES
  make the agent verify its own work ("only report what you actually checked"). v1 parity: a 2nd
  `claude -p` grader pass against `outcome.md` returning a JSON verdict. Replaces the CMA Outcome grader.
- **Schedule = systemd timer.** `claude-<name>.service` (oneshot → `run.sh`) + `claude-<name>.timer`
  (`OnCalendar`, system clock is Central so it's local time). Only when the use case is actually recurring.
- **Memory = the `state/` folder.** Run-log (`last-run` drives the `{{SINCE}}` window so the agent
  never repeats itself), accumulated facts, `run.err`. Never an Anthropic memory primitive/Vault.
- **Delivery = the Discord bot.** Token from `~/.claude-scheduler/config.json` (`discordBotToken`),
  channel from `/mnt/apps/agents/discord.json` (`channelId` → `claude-managed-agents`). **A
  `User-Agent` header is REQUIRED** — Discord/Cloudflare 403s python-urllib's default UA (the #1 trap).
  Mock-first delivery for unwired connectors stays per `mock-connectors.md`.
- **DROP cloud-only:** API key + handover, Console links/observability, hosted environments/sandboxes,
  Anthropic Vaults, CMA beta headers + `/v1` REST as the runtime, vault-per-end-user productization.
  Multiagent coordinator → use Claude Code subagents / the Workflow tool (note in NEXT-DIRECTIONS).
- **Secrets** live ONLY in local config; never in `prompt.md`, the repo, or chat.
- **KEEP verbatim:** the interview craft, build-sheet-as-source-of-truth, the eval/golden-set
  discipline, the NEXT-DIRECTIONS v1/v2 framing, mock-connector patterns, the overview-page concept,
  the voice rules (warm, dense, primitive shorthand glossed on first use), the celebratory close-out.

## Testing the skill
- Triggers: `/hire-agent` (the launcher) and `/agent-closeout` (the close-out).
- The reference implementation, Morning Digest (`/mnt/apps/agents/morning-digest/`), is the canonical
  example — re-build it *through* `hire-agent` to prove the fork end-to-end.
- Log every friction point during a test; fix `SKILL.md` + references in this repo (the source of truth).
- Apache-2.0 headers stay on files that carry them.
