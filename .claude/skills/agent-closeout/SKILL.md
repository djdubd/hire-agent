---
name: agent-closeout
description: Close out (or revisit) a homelab agent built with hire-agent — regenerate the overview page, recap every primitive, show the run log and live status (timer next-run + state/ log + Discord), suggest 1–2 tailored next upgrades, and sweep hygiene. Use ONLY for a hire-agent / homelab-agent build close-out — at the end of a /hire-agent run, or on "close out my agent", "agent close-out", "/agent-closeout", "where do things stand with my agent". Do NOT use for general end-of-session homelab wrap-up — that is the separate `wrap-up` skill (do not trigger on a bare "wrap up").
version: 1.0.0-homelab
dependencies: A `/mnt/apps/agents/<name>/` folder from hire-agent. No API key — live status comes from the systemd timer's next-run, the agent's `state/` run-log, and the Discord channel. See [[hire-agent]] and references/homelab-runtime.md.
---

<!-- Copyright 2026 Anthropic PBC -->
<!-- SPDX-License-Identifier: Apache-2.0 -->
<!-- Homelab fork of launch-your-agent's close-out: re-pointed from the CMA cloud substrate
     (Console / API key / Vaults) to the subscription runtime (agent folder + run.sh +
     systemd timer + Discord). See ../hire-agent/references/homelab-runtime.md. -->

# Agent close-out — celebrate it, show what they built, point at what's next

You are closing out (or checking in on) a homelab agent. The tone is **celebratory**: they just shipped an agent that runs on their own box without them — say so, warmly, in one or two sentences ("🎉 you've shipped an agent — here's what you built"), then show them what they own and the one or two upgrades worth doing next. End on the overview page, not a wall of text. This is a moment, not a checklist read-out.

> **This is the agent-build close-out ONLY.** General end-of-homelab-session hygiene (memory, docs, chezmoi) belongs to the separate homelab `wrap-up` skill — do NOT fire on a bare "wrap up". This one fires only for a `hire-agent` / homelab-agent build close-out ("close out my agent", "agent close-out", "/agent-closeout", "where do things stand with my agent", at the end of a `/hire-agent` run).

Follow the same voice rules as `hire-agent`: warm, compact, tables for anything enumerable. The agent runs on the **homelab subscription runtime** — there is no Anthropic API key, no Console, no hosted sandbox, no Vault. We still teach the CMA primitive names (Outcome, Session, Deployment, Memory store) as a vocabulary, but always **glossed to their homelab equivalent on first use** so the reader never thinks they need a cloud account: trigger = the **systemd timer**, worker = a headless **`claude -p`** loop (`run.sh`), output = **Discord**, grader = **self-verify in `prompt.md`** (+ optional `outcome.md` pass), memory = the **`state/`** folder. Use the shared emoji shorthand (🤖 agent · 📦 environment/the box · 🎯 outcome · ▶️ run · 🗓️ timer · 🔌 connector/Discord · 🧠 state · 🧪 evals), no unverified timings. **No cost notes** — don't volunteer per-run or per-month spend figures; answer cost questions only if asked. The runtime contract is `../hire-agent/references/homelab-runtime.md`.

## 1. Read the state

- Read the agent folder `/mnt/apps/agents/<name>/`: `build-sheet.json`, `prompt.md`, `run.sh`, `outcome.md`, `NEXT-DIRECTIONS.md`, `evals/`, the existing `agent-overview.html`, and `state/` (the run-log). (If there is no agent folder here, say so and stop — point them at `hire-agent`.)
- **Live status comes from the box, not a cloud API** (no key, ever):
  - **Next run** — `systemctl list-timers claude-<name>.timer` (NEXT fire time) and `systemctl status claude-<name>.service` (last result). If the agent isn't scheduled, there's no timer — say it's on-demand only.
  - **Run-log / verdicts** — read `state/last-run` (last successful run timestamp), `state/last-output.md` (or `last-<deliverable>.md`), and `state/run.err` (any failure). If a self-grade/`outcome.md` pass exists, read its last verdict.
  - **Delivery** — the actual record of runs is the messages in the Discord `claude-managed-agents` channel; reference it as where the founder sees output land (don't try to fetch it).
- No timer + no `state/` yet → continue describe-only and say in one sentence that live status appears once it's launched and has run once.
- A run still in flight (`run.sh` mid-cycle / the service `activating`) → say so and ask (AskUserQuestion): wait for it, or wrap with what's done. (Don't manually re-run it while a cycle is starting — workdir race.)
- Nothing launched yet → wrap the plan only; everything below still applies but the status is "○ Planned".

## 2. Produce the close-out (in this order)

1. **Congratulate them.** One or two warm sentences: they shipped an agent — name it, say what it now does on its own, on their box. 🎉
2. **Overview page.** Regenerate `agent-overview.html` (template: `../hire-agent/references/overview-template.html`) with the agent's identity, the run log (from `state/`), eval verdicts, the schedule with the **timer's next fire time**, and the v1/v2 next directions. The page is a live schema of the agent — trigger (🗓️ timer) → worker (`claude -p` in 📦 the box) → output (🔌 Discord) & grading (🎯 self-verify) nodes, run-log lane, version rail. There is no Console link; the page + the journal + the Discord channel ARE the observability. **Open it in their browser** — the page is the closing artifact; the chat below just points at it.
3. **"Here's what you built"** — the primitives recap table, one row per primitive that now exists, each mapped to its homelab home: emoji · primitive (real name) · what it is (one plain sentence, glossed to the homelab mechanism) · what it's set to (show the full model slug, e.g. `claude-sonnet-4-6`, never just "Sonnet-class") · where it lives · which card on the page shows it. The mapping to use:

   | Primitive | Homelab home |
   |---|---|
   | 🤖 Agent / system prompt | `prompt.md` (+ git history for versioning) |
   | 📦 Environment | the control box itself + `--allowedTools` on `run.sh` |
   | ▶️ Session / run | a `claude -p` invocation, driven by `run.sh` |
   | 🎯 Outcome / grader | self-verify in `prompt.md` (+ optional `outcome.md` grader pass) |
   | 🗓️ Deployment / schedule | the **systemd timer** (`claude-<name>.timer`) |
   | 🔌 Connector / delivery | the Discord bot → `claude-managed-agents` channel |
   | 🧠 Memory store | the agent's `state/` folder (run-log + accumulated facts) |
   | 🧪 Evals | `evals/` (case-01 = today's verified output + held-back cases) |

   Final muted row(s) for primitives deliberately not used → "see NEXT-DIRECTIONS". Follow with the run log table (run · verdict · one-line note), drawn from `state/`.
4. **"Here's what's next"** — 1–2 extensions picked from the v1/v2 plan that matter most for *this* use case, pitched concretely: what it does for them, what it takes, how small the change is. The rest of the plan stays written down. Standard candidates to weigh alongside whatever the plan already holds: the **`outcome.md` grader pass** (a 2nd `claude -p` graded against the rubric — the real "Outcome" parity, gates/flags delivery), a richer **`state/` memory** if runs repeat themselves, **wiring a mocked connector for real** (per `../hire-agent/references/mock-connectors.md`), an **event trigger** (a small listener invoking `run.sh` instead of only the timer), and — when it suits how they'll use the agent — a **generated interface** (a results viewer over `state/`, or a small page/app Claude Code builds in a follow-up session, shaped to the need). If they ever want fan-out, the note is: use Claude Code subagents / the Workflow tool — not a cloud multiagent coordinator.
5. **Hygiene sweep — quiet by default.** Do the sweep and **fix silently what you can**:
   - **Forge repo exists + pushed** — `git -C /mnt/apps/agents/<name> remote get-url origin` returns a
     `git.djdubd.com/agents/<name>` URL and `git status` is clean (or the run's autocommit pushed it).
     If missing, run `create-forge-repo.sh`.
   - **Secrets only in local config, never chat.** Confirm the Discord token lives only in `~/.claude-scheduler/config.json` and nothing sensitive leaked into `prompt.md`, the repo, or a transcript. A credential that touched chat → tell them to rotate it.
   - **No literal dates** in `prompt.md` or the timer's `OnCalendar`/kickoff — the timer replays the same prompt every run, so dates must be **relative** (`{{SINCE}}`, "today", "the last N days as of this run"). Patch a stray literal date if you can; flag it if you can't without their say-so.
   - **Save a golden case.** If there's no `evals/case-01/` yet, save the last passed run as `evals/case-01/expected.md` (the regression baseline).
   - Only mention something if the founder must act, or it changes how they use the agent. No "✅ all good" lists.
6. **Last words** — one short line: everything lives in `/mnt/apps/agents/<name>/` (which recreates the agent anywhere), live status is the timer + the `state/` log + the Discord channel (no Console), and they can rerun `/agent-closeout` whenever they want a fresh picture.

## Notes

- Idempotent: running it again just refreshes the page and tables.
- Don't re-litigate design decisions here — this skill reports and suggests; changes go through `hire-agent` (or a plain conversation) afterwards.
- This is the agent-build close-out ONLY. General end-of-homelab-session hygiene (memory, docs, chezmoi) belongs to the separate `wrap-up` skill.
