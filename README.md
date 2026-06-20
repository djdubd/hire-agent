<!-- Copyright 2026 Anthropic PBC -->
<!-- SPDX-License-Identifier: Apache-2.0 -->
<!-- Homelab fork of anthropics/launch-your-agent. The interview-to-shipped-agent
     methodology is kept verbatim; the cloud (CMA) runtime is swapped for the
     subscription substrate documented in
     .claude/skills/hire-agent/references/homelab-runtime.md. -->

# hire-agent

A [Claude Code](https://code.claude.com) skill that builds **homelab agents on your own subscription runtime** — a scheduled summarizer, an alert triager, a watcher, a scout. It interviews you about what the agent should do, scopes a v0, stages it as a per-agent folder on the control box, runs it with a headless `claude -p` loop, grades it against your own definition of done, iterates, and (if it should run on a clock) puts it on a systemd timer that delivers to Discord — with everything bigger laid out as an explicit v1/v2 plan.

This is a homelab fork of Anthropic's [launch-your-agent](https://github.com/anthropics/launch-your-agent). It keeps the entire interview-to-shipped-agent craft and **re-points every "launch / grade / run" mechanic off Claude Managed Agents (CMA) cloud and onto the Claude subscription**: `claude -p` agent loops + per-agent folders + systemd timers + Discord delivery, on your Max plan, **with no API key, ever**. The runtime contract is `references/homelab-runtime.md`.

> Homelab fork. The CMA primitive vocabulary (Agent, Environment, Session, Outcome, Deployment, Vault) is kept only as a **teaching device** — every term is glossed to its homelab equivalent in `homelab-runtime.md`. You never need a cloud account, a Console, or an API key. Licensed under [Apache 2.0](./LICENSE).

## Quickstart

```bash
git clone https://github.com/djdubd/hire-agent.git
cd hire-agent
claude
```

Then type:

```
/hire-agent
```

The skills in `.claude/skills/` are picked up automatically when you run Claude Code inside this folder — nothing to install.

When you're done (or any time later), `/agent-closeout` regenerates the overview page, recaps every primitive you now own, shows the run log and live status, and suggests the next 1–2 upgrades.

## What you need

- Claude Code installed and signed in **on the subscription** (the Max plan). Headless `claude -p` and remote-control both draw from the subscription, not a credit pool.
- The **homelab control box** (`gemini-cli`) — that's where agents are staged, run, and scheduled. An agent's tools run locally, so it gets the box's filesystem and full LAN reach.
- **No Anthropic API key.** There is no key handover step, no Console, no hosted sandbox, no Vault. Secrets (the Discord bot token) already live in local config on the box.

## What you walk away with

A live agent under `/mnt/apps/agents/<name>/`:

| File | What it is |
|---|---|
| `prompt.md` | The agent's instructions (== the CMA "system" prompt): role, hard rules, self-verify, `{{SINCE}}`-style relative dates, "print ONLY the deliverable" close. |
| `run.sh` | The runner: a `claude -p` loop + `--allowedTools` + Discord delivery + state update. |
| `outcome.md` | The rubric (== the CMA Outcome) — drives the self-grade pass and eval grading. |
| `build-sheet.json` | Source of truth: every decision from the interview, with rationale. |
| `state/` | Run-log (`last-run`), accumulated memory, last deliverable, `run.err`. |
| `evals/` | `case-01/` (= today's verified output, the regression baseline) + held-back cases + `run-evals.sh`. |
| `agent-overview.html` | The live-schema dashboard for this agent. |
| `NEXT-DIRECTIONS.md` | The v1/v2 plan — everything bigger, written in-the-moment as numbered planned releases. |

Plus, **if the agent runs on a clock**, two systemd units: `/etc/systemd/system/claude-<name>.service` (oneshot → `run.sh`) and `…/claude-<name>.timer` (`OnCalendar`). Delivery goes to the Discord **`claude-managed-agents`** channel.

## Repo layout

| Path | What it is |
|---|---|
| `.claude/skills/hire-agent/` | The main skill: 4 phases (interview → stage & run → grade & iterate → run without you) + `references/`. |
| `.claude/skills/hire-agent/references/homelab-runtime.md` | **The runtime contract** — `claude -p` flags, the per-agent folder, the `run.sh` template, systemd unit templates, the Discord delivery helper, self-grade and evals. Replaces the upstream cloud reference. |
| `.claude/skills/hire-agent/references/interview.md` | The interview: the 8 question-clusters mapped to primitives, "let them explain", AskUserQuestion for enumerables, the consistency checks. |
| `.claude/skills/hire-agent/references/examples-bank.md` | Sourced example agents and an other-ideas backlog. |
| `.claude/skills/hire-agent/references/mock-connectors.md` | Mock-first delivery patterns (outbox of schema-true payloads / stubbed tools) for when a connector can't be wired yet. |
| `.claude/skills/hire-agent/references/overview-template.html` | The overview-page template (the live-schema dashboard). |
| `.claude/skills/hire-agent/references/build-sheet.example.json` | An example build sheet. |
| `.claude/skills/agent-closeout/` | Companion skill: explicit close-out / status check for a built agent. |
| `cma-primitives.md` | **Upstream cloud reference (kept):** the inventory of CMA primitives and limits, from Anthropic's public docs — used only to gloss the teaching vocabulary. |
| `.claude/skills/hire-agent/references/cma-api.md` | **Upstream cloud reference (kept):** the original CMA REST API call shapes. The homelab runtime does **not** use these — `homelab-runtime.md` is the source of truth here. |
| `ui/` | Example overview page + build sheet — open locally in a browser. |

The authoritative runtime reference is `.claude/skills/hire-agent/references/homelab-runtime.md`. If a detail there ever drifts from a proven, running agent on the box, the running agent wins.

## Multiagent fan-out

There is no CMA multiagent coordinator here. If you ever need fan-out, use **Claude Code subagents** or the **Workflow tool** instead — noted in each agent's `NEXT-DIRECTIONS.md` when it comes up.

## Credit

Forked from Anthropic's [launch-your-agent](https://github.com/anthropics/launch-your-agent), licensed under [Apache 2.0](./LICENSE). The interview craft, build-sheet-as-source-of-truth, eval discipline, the v1/v2 NEXT-DIRECTIONS framing, the overview dashboard, and the celebratory close-out are all upstream's; this fork swaps the cloud runtime for the homelab subscription substrate.
