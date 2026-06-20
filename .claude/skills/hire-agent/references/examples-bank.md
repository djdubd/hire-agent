<!-- Copyright 2026 Anthropic PBC -->
<!-- SPDX-License-Identifier: Apache-2.0 -->
<!-- Homelab fork (hire-agent): §1–§4 are upstream cloud-CMA references kept as inspiration —
     the patterns transfer, the cloud API does not. §6 is the homelab-native archetype set,
     grounded in homelab-runtime.md and the proven Morning Digest reference implementation. -->

# Inspiration & example bank — homelab agents

> Reference points for the skill: archetypes to offer as opening examples in the interview, plus
> upstream cloud cookbooks/proof-points to lift *patterns* from. The agents this skill builds run on
> **your own box, on the Claude subscription** — a headless `claude -p` loop, a systemd timer, and the
> Discord bot (see `homelab-runtime.md`). **No Anthropic API key, no Console, no cloud sandbox.**
>
> **How to read the cloud references (§1–§4):** they describe Claude Managed Agents (CMA), the hosted
> cloud product. **The patterns transfer; the API does not.** Treat each cloud primitive as a teaching
> device and read it through the swap map in `homelab-runtime.md` — e.g. a CMA "scheduled deployment"
> is a **systemd timer**, an "Outcome grader" is **self-verify in `prompt.md`** (+ an optional 2nd
> `claude -p` grader pass), a "Vault" is a **local config file**. Never tell a founder they need a
> cloud account or an API key — they don't.
>
> **Sourcing rule (unchanged):** every cloud example in §1–§3 traces to an official Anthropic source
> (cookbook, docs, or Claude/Anthropic blog); every homelab archetype in §6 traces to a real, running
> agent on the box. Our own unvalidated ideas live in §5 (backlog). Collected 2026-06-14; updated for
> the homelab fork 2026-06-20. **A running agent on the box wins over this file**; live sources win
> over the cloud links.

## How the skill uses this bank

- **In the opening (and any time during Q1):** offer the 2–3 closest archetypes as concrete examples
  of what an agent can be. Lead with the **homelab archetypes (§6)** — they're the ones the founder
  can actually run here, framed in v0/next-directions terms. If the founder wants a menu, AskUserQuestion
  with the closest few.
- **When emitting the build kit:** if the founder's problem rhymes with a homelab archetype (§6), lift
  its `prompt.md` shape, `--allowedTools` set, and delivery flow from the named reference agent. If it
  only rhymes with an upstream cookbook (§1), lift the cookbook's *config shape* (which tools, what the
  event flow is, where human approval gates) — then translate it onto the homelab runtime, and put the
  cookbook link in NEXT-DIRECTIONS.md as their "go deeper" reading.
- **When a founder asks "is anyone actually doing this?":** point at the **Morning Digest** (it runs on
  this box every morning) first; the cloud production stories (§2) are the answer for the larger-scale
  CMA patterns.

---

## 1. Official Anthropic cookbooks — cloud-CMA references (patterns transfer, API does not)

> These are CMA (cloud) cookbooks. Use them for the *shape* of a problem — which tools, what the event
> flow is, where the human-approval gate sits — and translate that shape onto the homelab runtime. The
> Python/notebook/REST machinery they show (`stream_until_end_turn`, hosted sandboxes, vaults) is **not**
> how we run agents; see `homelab-runtime.md` for what we use instead.

Repo: [anthropics/claude-cookbooks → managed_agents/](https://github.com/anthropics/claude-cookbooks/tree/main/managed_agents) · rendered on [platform.claude.com/cookbook](https://platform.claude.com/cookbook/managed-agents-cma-iterate-fix-failing-tests). Python notebooks; include `utilities.py` (e.g. `stream_until_end_turn`), example data, and integration subfolders (slack/, sentry/, linear/, cma-mcp/, self_hosted_sandboxes/).

### Applied cookbooks (closest to "a founder's real agent")

| Cookbook | What it builds | Pattern it demonstrates | Homelab read |
|---|---|---|---|
| [data_analyst_agent](https://platform.claude.com/cookbook/managed-agents-data-analyst-agent) | CSV in → narrative HTML report with charts (pandas/plotly) | input file → analysis → styled artifact → deliver | Any "read this data and report" agent: a `claude -p` run over a local file, deliverable to Discord (or an HTML file under the agent folder) |
| slack_data_bot | The analyst wrapped in a Slack bot; @mention with a CSV, replies continue the session | a chat surface as the agent's interface; resumable conversation | Our chat surface is **Discord** (the wired connector); a back-and-forth bot is a NEXT-DIRECTIONS upgrade (a small listener invoking `run.sh`) |
| [sre_incident_responder](https://platform.claude.com/cookbook/managed-agents-sre-incident-responder) | Pager alert → investigate → draft fix/PR → pause for human approval → merge | event-triggered run, investigate-then-gate, human-in-the-loop | The pattern behind our **Alert triager** (§6.2): filter a noisy source, escalate only real issues; any write stays gated/manual |

### Guided tutorials (one pattern each, end-to-end)

| Tutorial | Pattern it teaches | Homelab read |
|---|---|---|
| [CMA_iterate_fix_failing_tests](https://platform.claude.com/cookbook/managed-agents-cma-iterate-fix-failing-tests) | **The do→observe→fix loop.** A single agent run that acts, checks its own result, and corrects. | The core `claude -p` loop; the self-check is our **self-verify in `prompt.md`** |
| CMA_orchestrate_issue_to_pr | Multi-turn steering: issue → fix → PR → CI → review → merge, with mid-chain recovery | An interactive build, not a scheduled one — drive it from a Claude Code session, not a timer |
| CMA_explore_unfamiliar_codebase | Grounding in a codebase before acting; adding context mid-task | A grounding pass (`Read`/`Grep`/`Glob`) at the top of the prompt |
| CMA_gate_human_in_the_loop | Human-in-the-loop approval before a write action | We default to **read-only / drafts-only**; a real write goes through a manual/gated step, never an unattended timer |
| [CMA_prompt_versioning_and_rollback](https://platform.claude.com/cookbook/managed-agents-cma-prompt-versioning-and-rollback) | Agent versioning, regression detection, rollback | **git history on `prompt.md`** + re-run `evals/` before promoting a change |
| [CMA_operate_in_production](https://platform.claude.com/cookbook/managed-agents-cma-operate-in-production) | MCP toolsets, credentials, webhooks, resource lifecycle | Local MCP servers + **secrets in local config files** (never Anthropic Vaults); a webhook trigger is a NEXT-DIRECTIONS listener |
| [CMA_remember_user_preferences](https://platform.claude.com/cookbook/managed-agents-cma-remember-user-preferences) | Memory across runs | The agent's **`state/` folder** (run-log + accumulated facts) and/or a git-tracked file |
| [CMA_coordinate_specialist_team](https://platform.claude.com/cookbook/managed-agents-cma-coordinate-specialist-team) | A coordinator delegating to scoped specialists | Use **Claude Code subagents / the Workflow tool** if you ever need fan-out — there is no cloud coordinator here (NEXT-DIRECTIONS) |
| [CMA_verify_with_outcome_grader](https://platform.claude.com/cookbook/managed-agents-cma-verify-with-outcome-grader) | The grade-and-revise loop against a rubric | **`outcome.md`** + the optional 2nd `claude -p` grader pass; the rubric is also the eval grader |

**Mapping to our interview:** Q2/Q2b (done) ↔ verify_with_outcome_grader (→ `outcome.md` + self-verify) · Q3 credentials ↔ operate_in_production (→ local config files) · Q5 cadence/event ↔ sre_incident_responder + the Scheduled-deployments docs (→ systemd timer / listener) · Q7 learning ↔ remember_user_preferences (→ `state/`) · Q8 shape ↔ coordinate_specialist_team (→ subagents) · iteration/eval regression ↔ prompt_versioning_and_rollback (→ git + `evals/`).

### Worked examples inside the cloud docs themselves

- **Financial analyst building a DCF model in .xlsx** — the running example of the [Outcomes page](https://platform.claude.com/docs/en/managed-agents/define-outcomes) and the [Skills page](https://platform.claude.com/docs/en/managed-agents/skills). *Homelab read:* a rubric-graded artifact — the rubric is `outcome.md`, the skill is just a Claude Code skill installed on the box.
- **Weekly compliance scan** — the running example of the [Scheduled deployments page](https://platform.claude.com/docs/en/managed-agents/scheduled-deployments) (`0 20 * * 5`, America/New_York); the launch post also names **nightly data sync** and **daily digest** as the intended uses. *Homelab read:* this is exactly our **Morning Digest / Scheduled scout** shape — a `claude -p` run fired by a **systemd timer** (`OnCalendar`), delivered to Discord.
- **Coding assistant** — the quickstart's default agent (write code, run it, verify the output file). *Homelab read:* an interactive Claude Code session, not a scheduled agent.
- **Per-end-user agents with vaults** — the [Vaults page](https://platform.claude.com/docs/en/managed-agents/vaults)'s "Alice's Slack digest" pattern. *Homelab read:* **does not apply** — we're a single-user homelab; there are no per-end-user vaults and no productization tier here.

---

## 2. Real production deployments (cloud proof points)

For "is anyone actually doing this *at scale*?" — point at the customer stories in [the evolution of agentic surfaces](https://claude.com/blog/building-with-claude-managed-agents) and [Claude Managed Agents: get to production 10x faster](https://claude.com/blog/claude-managed-agents). The common thread: the agent operates **inside the systems people already use** — codebase, wiki, ticketing, chat.

The homelab translation of that thread: our agent operates **inside the systems you already run** — the LXC fleet over SSH, the Docker stacks, the git repos under `/mnt/apps`, and Discord as the chat surface — with the **subscription runtime** removing the infra build instead of a managed cloud harness.

Also worth reading: [Scaling Managed Agents: decoupling the brain from the hands](https://www.anthropic.com/engineering/managed-agents) (Anthropic engineering) — the architecture story (brain = model+harness, hands = sandbox, session = the persistent event log). Useful framing; just remember our "hands" are **this box's filesystem + LAN**, and our "session" is **one `claude -p` invocation**, not a hosted event log.

---

## 3. Cloud archetypes to offer (each traces to an official source)

> Offer these only as *patterns*, glossed to the homelab runtime — never as something requiring a cloud
> account. For most founders, lead with the **homelab archetypes (§6)** instead; reach here when the
> founder's idea matches a cloud pattern that isn't yet in our native set. The "next directions" column
> is reframed for our runtime (systemd timer, Discord, `state/`, subagents) — not for CMA deployments.

| # | Archetype | v0 (here, today) | Cloud source (pattern) | Natural next directions (homelab) |
|---|---|---|---|---|
| 1 | **Data analyst** | Point it at a CSV/export → narrative report (Discord, or a styled HTML file under the agent folder): what's interesting, what changed. | data_analyst_agent cookbook | A systemd timer against a fresh export; richer HTML artifact; a back-and-forth Discord listener |
| 2 | **Ops responder (gated)** | An alert/event → investigate read-only → draft the fix or steps → stop. Never acts unattended. | sre_incident_responder cookbook | Wire to a real trigger (a listener invoking `run.sh`); a manual/gated apply step for the fix |
| 3 | **Document-producing analyst** | A research/finance task whose deliverable is a graded artifact judged against a rubric (`outcome.md`). | Outcomes + Skills docs (DCF example) | The 2nd `claude -p` grader pass; pptx/docx variants via a skill; a recurring refresh on a timer |
| 4 | **Engineering agent: issue → PR** | Take an issue, fix it, open the PR, recover when CI/review pushes back. | CMA_orchestrate_issue_to_pr + fix_failing_tests | Best driven **interactively** from a Claude Code session; a grounding pass on an unfamiliar repo first |
| 5 | **Assistant that remembers** | A helper whose `state/` folder accumulates facts/preferences across runs. | CMA_remember_user_preferences | Promote `state/` to a git-tracked memory file; periodic consolidation pass |
| 6 | **Recurring digest / sweep** | A scheduled sweep that runs and files its report with no one present. | Scheduled-deployments docs + launch blog | This is the **Morning Digest** shape — see §6.1, the reference implementation |
| 7 | **Specialist team** | A job split across scoped helpers working in parallel. | CMA_coordinate_specialist_team | Use **Claude Code subagents / the Workflow tool** — there is no cloud coordinator here |

Personalization rule: change only the name/context slots, one sentence of domain context, and the output format — the underlying shape comes from the source cookbook/doc, translated onto the runtime.

---

## 4. Other cloud references (for pattern reading, not for running here)

- [Quickstart](https://platform.claude.com/docs/en/managed-agents/quickstart) — the minimal four-call cloud launch. *Homelab read:* our launch is the per-agent folder + `run.sh` + (optional) systemd units in `homelab-runtime.md` — not REST calls.
- [What's new in Claude Managed Agents](https://claude.com/blog/whats-new-in-claude-managed-agents) — scheduled deployments + env-var vault credentials (June 2026).
- [anthropics/skills → claude-api/shared/managed-agents-overview.md](https://github.com/anthropics/skills/blob/main/skills/claude-api/shared/managed-agents-overview.md) — how Anthropic's own skills summarize CMA (tone/altitude reference for our SKILL.md).
- Community walk-throughs exist (blog tutorials, third-party onboarding repos) — fine as colour, but defer to the official docs for the *cloud* patterns and to `homelab-runtime.md` for how we actually run.

---

## 5. Other ideas backlog

Not yet validated against an official cloud example or a running homelab agent — don't offer in the interview menu.

- Inbox triage (bucket emails, draft replies, never send)
- Competitive / market watch (weekly cited digest of competitor changes)
- Support-ticket / review summarizer (cluster by root cause, top-3 fixes)
- Research-to-brief (one question → decision-ready brief with sources)
- Investor update drafter (monthly metrics + notes → update draft)

---

## 6. Homelab archetypes (grounded in our runtime — offer these first)

> These are the agents this skill actually builds: a headless `claude -p` loop on the **subscription**,
> per-agent folder under `/mnt/apps/agents/<name>/`, **read-only by default**, delivered to the Discord
> **`claude-managed-agents`** channel (User-Agent header required — see `homelab-runtime.md`). Each traces
> to a real or directly-derived agent on the box. The "v0 / next directions" framing is unchanged from
> upstream — just retargeted at our runtime (systemd timer for cadence, `outcome.md` + the 2nd grader
> pass for grading, `state/` for memory, Claude Code subagents for fan-out).
>
> **Sourcing rule:** §6.1 is the **proven reference implementation** (running on the box). §6.2–§6.3 are
> direct, low-risk derivatives of it (same loop, same delivery, different gather/filter). Anything not
> derivable from a running agent goes to §5, not here.

### 6.1 Morning Digest — the reference implementation (proven, running)

| | |
|---|---|
| **What it is** | A scheduled, **read-only** "what happened overnight" sweep across the homelab → a concise, phone-friendly digest posted to Discord each morning. |
| **v0 (today, shipped)** | Four sections — overnight git activity (since-last-run), key-service reachability, infra disk-vitals (early-warning >80%), backups & alerts (PBS→Jotta, Pulse). Self-verifying ("only report what you actually checked this run"), time-boxed, under ~1500 chars. |
| **Runtime shape** | `claude -p` on `--model claude-sonnet-4-6` with `--allowedTools "Bash Read Grep Glob WebFetch"`; `{{SINCE}}` window from `state/last-run`; fired by a **systemd timer** at ~07:00 Central; delivered to Discord. |
| **Reference agent (copy this)** | `/mnt/apps/agents/morning-digest/` — `prompt.md`, `run.sh`, units `claude-morning-digest.{service,timer}`. **This is the canonical template** for a scheduled read-only gather→Discord agent. |
| **Next directions** | v1: add the 2nd `claude -p` grader pass against `outcome.md` (Outcome parity). v2: pull recency-bias correction (surface Pulse/Uptime-Kuma alerts, don't just say "all green"); accumulate notable facts into `state/` so the digest can say "still down since Tuesday". |

### 6.2 Alert triager / watcher — filter a noisy source, escalate only real issues

| | |
|---|---|
| **What it is** | A watcher over a **noisy** signal that filters out the benign churn and escalates **only genuine problems** to Discord — so the founder stops ignoring a channel that cries wolf. Derived from the Morning Digest loop (same `claude -p` + Discord delivery) narrowed to one source with a real/benign classifier. |
| **v0 (today)** | One source, read-only. Pull the latest run/log, **classify each event real-vs-benign against an explicit rubric**, and post **only** the real issues (or a single "all clear, N benign events suppressed" line). Example sources: the **PBS→Jotta backup** sync (rclone LXC 130 — a "🚨 N errors" result is usually a benign server-side 421/CorruptUpload storm that self-resolves, *not* a real failure; the rubric must encode that so it doesn't escalate noise) or **Pulse** alerts (suppress flapping/recovered-without-initial, escalate sustained threshold breaches). |
| **Runtime shape** | Same as §6.1: `claude -p` (Sonnet), read-only `--allowedTools`, `{{SINCE}}` window so it never re-alerts on the same event, systemd timer at the source's cadence, Discord delivery. The real/benign rubric lives in `outcome.md` and is enforced by self-verify in `prompt.md`. |
| **Reference** | Build from `/mnt/apps/agents/morning-digest/` (strip to one source + add the classifier). Pattern parallel: the cloud sre_incident_responder (§1) — investigate-then-gate, but here the "action" is *escalate vs suppress*, never a write. |
| **Next directions** | v1: the 2nd grader pass to audit suppression decisions (catch a real issue wrongly suppressed). v2: per-source severity tiers; a daily "suppressed summary" so nothing is silently dropped; a manual/gated remediation step for the common real cases. |

### 6.3 Scheduled scout — recurring web research → Discord

| | |
|---|---|
| **What it is** | A recurring **outward-facing** research run: a standing question answered fresh on a cadence, with sources, delivered to Discord — the homelab take on the cloud "recurring cited digest". |
| **v0 (today)** | One question, read-only web access. `WebFetch` (and/or the SearXNG MCP) to gather, summarize with **inline source links**, dedupe against last run via the `{{SINCE}}` window / a `state/seen.json` so it reports only what's *new*. Phone-friendly, under Discord's chunk limit. Example: artists/tours near Minneapolis; release/security advisories for a stack you run; competitor or topic watch. |
| **Runtime shape** | `claude -p` (Sonnet) with `--allowedTools "WebFetch Read Bash Grep Glob"`; systemd timer at the research cadence (weekly `OnCalendar`); Discord delivery; sourcing enforced in `prompt.md` ("every claim carries a link; say 'not found' rather than guess"). |
| **Reference** | The Morning Digest loop with the gather swapped from local/LAN checks to web research, and a `state/seen.json` for dedupe. |
| **Next directions** | v1: the 2nd grader pass to verify each claim is actually supported by its cited source (anti-hallucination). v2: fan-out across several questions via **Claude Code subagents / the Workflow tool** (the homelab stand-in for a multiagent coordinator), one digest assembled from the parts. |
