<!-- Copyright 2026 Anthropic PBC -->
<!-- SPDX-License-Identifier: Apache-2.0 -->

# Founder interview → homelab agent folder

> How the skill turns a short, iterative interview with a technical founder into a concrete, runnable agent — a `/mnt/apps/agents/<name>/` folder that runs on the **Claude subscription**, on your own box.
> Companion to `homelab-runtime.md` (the verified runtime shapes — `claude -p` flags, the folder contract, systemd unit templates, the Discord helper). There is **no Anthropic API key, no Console, no hosted sandbox, no Vault** anywhere in this build.
>
> **Note:** this is the portable interview *methodology* — it reads "founder" / "you" generically; here that's Dan. The craft (the clusters, let-them-explain-first, the consistency checks, the eval discipline) is unchanged from upstream; only the primitive-mapping and sequencing were retargeted to the homelab runtime.

> **A note on vocabulary.** This file still uses Claude Managed Agents (CMA) primitive names — Agent, Session, Outcome, Tools, Memory store, Deployment — but only as a **teaching device**. Each one is glossed to its homelab equivalent on first use, and the swap map below is the authoritative translation. You never need a cloud account or an API key to build any of this. When in doubt, `homelab-runtime.md` wins.

## The shape of the thing

The interview is not a form — it's a **mapping exercise**. Every answer locks in one or more decisions about the agent folder. The output is a **build sheet** (`build-sheet.json` + the human-readable files in `/mnt/apps/agents/<name>/`) that fully determines:

| Decision | Where it lands in the agent folder |
|---|---|
| Who the agent is, what it does, what it must never do | `prompt.md` (role + the deliverable + HARD RULES) |
| What "done" looks like | `outcome.md` (the rubric) + the self-verify block in `prompt.md` |
| What it needs to read/know | `--allowedTools` in `run.sh` (web/Bash/Read), local files, local MCP servers, `state/` memory |
| What it produces and where | the printed deliverable → `state/last-output.md` → Discord (or a mock outbox) |
| When it runs | manual `run.sh` (on-demand) vs a **systemd timer** (scheduled) vs a listener firing `run.sh` (event-driven) |
| What software the task needs | what's installed on the box (the "environment" is local) |
| What it's allowed to touch | the read-only-by-default posture + scoped `--allowedTools` + never-dos in `prompt.md` |
| One worker or several | a single agent (default); fan-out → Claude Code subagents / the Workflow tool (NEXT-DIRECTIONS) |
| Whether it gets smarter | the `state/` folder (run-log + accumulated facts), seeded at build |
| Who interacts with it, and how | terminal / the agent-overview page / the Discord channel; a generated interface is a NEXT-DIRECTIONS extension |

**Start from the defaults, build what the job needs.** The interview's job is to find what the founder's v0 actually requires beyond the starting point — not to ask about every primitive, and not to gatekeep the ones the job genuinely needs.

## How the architecture maps onto our constructs

Anthropic's framing of the agent architecture is **brain / hands / session**: the *brain* is the model + harness (system prompt, decision logic, tool routing), the *hands* are the execution environment, and the *session* is the run — everything that happened. On the homelab those three sit on top of our own substrate one-to-one:

- **Brain** ↔ what the interview's Q1/Q4/Q6/Q8 produce → `prompt.md` + the `--allowedTools` line in `run.sh` → the **Agent**, **Tools**, **Skills** cards.
- **Hands** ↔ Q3 (what's installed) + Q6 (read-only posture / LAN reach) → the control box itself → the **Environment** card. There is no sandbox to provision; the environment is this machine.
- **Session** ↔ each run; Q5 decides who starts it (you by hand, a systemd timer, or a small listener) → `run.sh` + the systemd units → the **Deployment** card + the header's Planned/Live status.
- The thing CMA adds beyond brain/hands/session — the **Outcome grader** — is reproduced locally: Q2/Q2b feed `outcome.md` and the self-verify block in `prompt.md`, which is why the build kit treats `outcome.md` + `evals/` as first-class files rather than prompt text.

### Primitive-by-primitive map (CMA name → homelab mechanism)

| CMA primitive (teaching name) | Decided by | Lands in the agent folder as | Card on agent-overview.html | What runs it on the box | Cookbook to lift ideas from (cloud-CMA) |
|---|---|---|---|---|---|
| **Agent** (name, model, system) | Q1 job, Q6 behavioral never-dos, Q8 model/budget | `prompt.md` (the system prompt) + git history for versioning | Agent | edited file + `git commit` (a new version is a new commit, not an API call) | Quickstart "Coding Assistant" |
| **Tools + permissions** | Q3 inputs, Q4 outputs, Q6 read-only posture | the `--allowedTools "Bash Read Grep Glob WebFetch"` line in `run.sh` | Tools | scoped pre-allow so an unattended `claude -p` never blocks on a permission prompt | Tools docs |
| **Skills** | Q4 outputs | the Claude Code skills installed on the box | Skills | invoked in-run by `claude -p` | Skills docs "Financial Analyst" |
| **MCP servers** (+ "Vaults") | Q3 inputs behind logins | local MCP server config; secrets from **local config files** | Connectors | a local MCP server `claude -p` can call — never an Anthropic Vault | CMA_operate_in_production (cloud) |
| **Custom tools** | Q4 "trigger something downstream" | a Bash step in `run.sh` or a stubbed mock (see `mock-connectors.md`) | Tools | runs locally as part of the loop | CMA_gate_human_in_the_loop (cloud) |
| **Multiagent** (coordinator + roster) | Q8 shape | a NEXT-DIRECTIONS note: use **Claude Code subagents / the Workflow tool** | Next directions | not a CMA roster — fan-out is local subagents | CMA_coordinate_specialist_team (cloud) |
| **Environment** (packages, networking) | Q3 heavy inputs, Q6 posture | "what's installed on the box" + the read-only LAN posture | Environment | the control box itself (no sandbox to create) | Environments docs (cloud) |
| **Session** | Q5 = on-demand; also every eval run | one `claude -p "<prompt>"` invocation driven by `run.sh` | header status | `run.sh` (manual or timer-fired) | Quickstart |
| **Kickoff / steering** | Q2 (kickoff content) | the `{{SINCE}}`-substituted `prompt.md` itself | — (live view is the journal + Discord) | `sed`-substituted into the prompt at run time | Events docs (cloud) |
| **Outcome** (rubric + grader) | Q2 done, Q2b evidence | `outcome.md` + the **self-verify** block in `prompt.md` | Outcome | self-grade in-prompt (v0) + optional 2nd `claude -p` grader pass vs `outcome.md` (v1) | CMA_verify_with_outcome_grader (cloud) |
| **Files / outputs** | Q2b eval cases, Q3 on-hand inputs, Q4 deliverable | `evals/` inputs, `state/last-output.md`, the Discord message | Evals | printed stdout captured by `run.sh` → file → Discord | Outcomes docs (cloud) |
| **Memory store** (cross-run) | Q7 learning | the `state/` folder (run-log + accumulated facts) and/or a git-tracked file | Memory store | read/written by `run.sh` + the prompt each run (`{{SINCE}}` window) | CMA_remember_user_preferences (cloud) |
| **Scheduled deployment** | Q5 = recurring | `claude-<name>.service` (oneshot → run.sh) + `claude-<name>.timer` (OnCalendar) | Deployment | a **systemd timer** firing `run.sh` | Scheduled-deployments docs (cloud) |
| **Webhooks / event-driven** | Q5 = event-driven, or unattended monitoring | NEXT-DIRECTIONS entry (a small listener invoking `run.sh`) | Next directions | a Channels plugin / tiny listener (deferred) | CMA_operate_in_production (cloud) |

Reading the table by column: the **interview** column is where the decision gets made, the **agent folder** column is the founder's editable copy, the **card** column is how it shows up on the overview page, and the **runs it** column is what actually executes on the box. Anything that ends up in the Next-directions column never runs today — that's the definition of "deferred." The cookbook column is **inspiration only**: those examples assume the CMA cloud + an API key; lift the *idea*, not the plumbing.

### The starting point (what every build begins from)

- **One agent** — `prompt.md` with a clear role, HARD RULES (read-only where applicable, never-dos, self-verify, time-box), and the "print ONLY the deliverable" close. Default model `claude-sonnet-4-6` for routine summarizers; reach for Opus only when the job needs it.
- **One environment = this box** — full LAN reach under a read-only-by-default posture; "packages" = what's already installed locally.
- **`--allowedTools "Bash Read Grep Glob WebFetch"`** in `run.sh` (scope it to what the job needs) so the unattended `claude -p` run never blocks on a permission prompt.
- **Self-verify in `prompt.md`** as the v0 Outcome (the agent grades its own work before printing); `outcome.md` written as the rubric.
- Output printed verbatim to stdout → captured to `state/last-output.md` → delivered to the **Discord `claude-managed-agents` channel**.

From there, **build what the job needs — scoped into versions, not gatekept by primitive**. Anything (a local MCP connector, a memory file, a real Discord delivery, a custom skill, a systemd schedule, even local-subagent fan-out) belongs in v0 if the core job doesn't work without it and it's wireable now. Everything the job wants but doesn't need on the first pass is laid out explicitly as **v1, v2, …** in NEXT-DIRECTIONS — a numbered sequence of planned increments, each with its mechanism — so "not in v0" reads as "scheduled for v1", never "cut".

The standing recommendation (not a rule): v0 is **read/analyze/draft only** — write-actions into external systems (send/post/merge/delete/restart/place orders) usually ship in a later version once the founder trusts the output, and on the homelab the agent runs **READ-ONLY by default**. If the founder explicitly wants a write-action in v0, wire it carefully (a narrowly-scoped `--allowedTools`, a paper/sandbox variant, or a gate) rather than refusing — say what the recommendation is and why, then build what they choose.

---

## The interview

Eight question clusters, run **iteratively** — never as a form. Open light: a couple of warm sentences, 2–3 archetype examples from the examples bank, then Q1 — no boundaries block, no process talk. After their first answer, let them keep explaining (one open follow-up) before any suggestions or option menus; a founder telling their story usually answers 2–4 clusters at once, so only ask what's still open. Whenever the answer space is enumerable (which task, sources, schedule time, scope options, connector now vs later), use AskUserQuestion with concrete options; keep open-ended questions to one per turn. Boundaries and caveats are raised in context, briefly, when they matter. For each cluster below: what to ask, what you're listening for, and the mapping rules.

### Q1. The job — "Tell me about yourself and what you'd like to build."

Open and unrestrictive — they can bring anything an agent can do: their own task, a piece of their product, a customer-facing worker, an experiment. Listening for: a job with (a) real judgment+tool work in it and (b) inputs they can actually provide. Whether it recurs only decides the cadence question later (Q5) — it is not a requirement, and "this is for my product / my users" is just as good a starting point as "this eats my week".

**Maps to:** the agent `name` (the folder `/mnt/apps/agents/<name>/`), the core of `prompt.md`, and the archetype (ops chore / research-analyst / product probe / customer-facing worker).

Rules:
- **Let them explain first.** One open follow-up ("what would it actually do? what does a great first version look like to you?") before any reshaping, boundaries, or AskUserQuestion menus — respond to their picture, don't pre-empt it.
- If the ask needs things agents truly can't do (live phone calls, sub-second real-time reaction) → say so honestly and reshape to the nearest can-do. Keep hard limits separate from defaults: building a UI on top of the agent is fine (that's the generated-interface extension); gated/scoped write-actions are possible, even in v0 if they want them — don't undersell.
- If they describe a *pipeline* of many jobs → capture the whole pipeline, build **stage one** today; the rest goes into Next directions (and may justify local-subagent fan-out later, see Q8).

### Q2. Done — "Show me what a good result looks like. Concretely. What would you check to know it's right?"

Ask this **after** the job is understood, under its own clearly-named step ("Outcome & evals") — never in the opening message.

Listening for: checkable, binary-ish criteria. Push past "a useful summary" to "a markdown message with the 5 most important items, each with a link and one line of why".

**Maps to:** the **Outcome** — `outcome.md` (the task + a markdown, per-criterion rubric) and the **self-verify** block in `prompt.md`.

Rules:
- 3–6 explicit criteria; each independently gradeable. Vague criteria → noisy self-grading.
- If they have a known-good past example → use it: derive the rubric from what makes that example good (the docs explicitly recommend this).
- Time-box the run instead of an iteration cap: `prompt.md` says "a few minutes"; `run.sh` wraps `claude -p` in a `timeout` (e.g. 900s). That's the homelab stop condition.
- The rubric lives in `outcome.md`, **not** the system prompt — so sharpening it later is free (no agent-version commit needed for a rubric tweak).

### Q2b. Evidence — "Do you have real examples we can test against? Past cases where you know what the right answer was?"

Asked in the same "Outcome & evals" step as Q2, not upfront. Listening for: real historical inputs **with known-good outputs** — last month's actual emails and how they triaged them, a competitor report they wrote by hand, the spreadsheet a contractor produced, tickets they already answered. This is the founder's eval set, and most founders have one without realizing it.

**Maps to:** the `evals/` folder (the test harness) for v0 and beyond.

| What they have | What we do with it |
|---|---|
| 2–5 real past cases with known-good results | **Golden set.** Use one as the v0 build input; hold the rest back. After the rubric passes on case 1, run the held-back cases through `run-evals.sh` and compare against what they actually did. |
| One known-good artifact, no inputs | Derive the rubric *from* it (per the Outcomes docs guidance) and use it as the reference when grading run #1. |
| Real inputs but no "right answers" | The founder is the grader: run it, they mark each rubric criterion pass/fail by hand on run #1 — that judgment becomes sharper rubric criteria for run #2. |
| Nothing real on hand (stealth, no data yet) | Synthesize 2–3 plausible test inputs *with them* during the interview; flag in NEXT-DIRECTIONS that the first week of real usage is the eval. |
| Fresh-data recurring task (news, raises, monitoring) — golden answers age out by design | The rubric IS the eval. Today's first verified output gets saved as `evals/case-01/expected.md` at close — it's the regression baseline for the next agent version, not a permanent golden answer. |
| Sensitive real data | Stays **on the box** the whole time — there's no cloud transmission beyond the subscription model calls and the Discord delivery. Still: if a value shouldn't go to Discord, have the agent redact it, and use synthesized look-alikes for eval inputs you'd rather not keep around. |

How evals actually run on the homelab (no separate eval product needed):
- **The `outcome.md` rubric IS the per-run eval** — the self-verify pass (and the optional 2nd `claude -p` grader pass) scores each run against it; the verdict goes to `state/` and, when it matters, is prepended to the delivery as a ⚠ note.
- **A golden-set pass = N runs of `run.sh` (or `run-evals.sh`), one per test case**, against the same `prompt.md` (pin the agent by git commit so results are comparable). Cheap to script: loop over `evals/case-NN/input.*`, run the agent, collect each verdict + output into `evals/results-<commit>.json`.
- **Regression check after iteration:** after any `prompt.md` change (v2, v3…), re-run the golden set and diff verdicts — catches "fixed one case, broke another".

Rules:
- Don't gate v0 on a big eval set — **one real case to build against + 2–4 held back** is plenty; more goes in Next directions.
- If they picked a scheduled timer (Q5), the golden set re-run becomes the pre-flight check before changing the deployed `prompt.md` (i.e. before `git commit` + the next timer fire).
- Record in the build sheet: where the eval cases live (`evals/`), which runs were the eval runs, and the verdict per case.

### Q3. Inputs — "What does it need to read or know to do this well?"

Triage every input they name into one of these buckets (this is the heart of the config):

| Input type | Maps to |
|---|---|
| Content they have on hand (docs, samples, exports) | **Local files** the agent reads (`Read`/`Grep`/`Glob`) — drop them in the agent folder or point at their path |
| Live public information (sites, competitors, news, docs) | `WebFetch` (and a web-search MCP if configured) — add it to `--allowedTools` |
| Their code | a **local git repo** the agent reads via `Bash`/`git -C <repo> log` (the box has the working trees) |
| Internal-only homelab services (Pi-hole, ABS, HA, an LXC over SSH) | **Bash + the box's LAN reach** — read-only `curl`/`ssh -o ConnectTimeout=… "<read-only cmd>"`; this is the thing the cloud can't do |
| A SaaS behind a login with a local MCP server | a **local MCP server** entry; secrets from **local config files** (never an Anthropic Vault) |
| Any API/CLI keyed by a token | the token from a **local config file** (e.g. `~/.claude-scheduler/config.json`), read at run time — never pasted into chat or committed |
| Knowledge that should accumulate across runs (preferences, past decisions, what was already reported) | the **`state/` folder** (see Q7) — read at the top of the run, written at the end |

Rules:
- **Credential test:** if a token isn't on the box *right now*, v0 does without it — substitute public web, local files, or LAN read-only checks, or **mock the connector** (outbox of schema-true payloads — see `mock-connectors.md`) so the agent's behaviour is already shaped for the real thing; the credentialed version is a one-step swap later.
- **Read-only posture:** the homelab default is that an agent only *inspects* — `--allowedTools` is scoped, and `prompt.md` forbids modify/restart/deploy/commit and `pct exec`/`lxc-attach` on Proxmox hosts. Spell this out in the HARD RULES.
- If an input requires heavy parsing libraries (PDFs, spreadsheets, specific SDKs) → that's an **environment** concern: it must already be installed on the box, or it's a NEXT-DIRECTIONS "install X first" note.

### Q4. Outputs — "What artifact comes out, and where does it need to land?"

| Output | Maps to |
|---|---|
| Markdown / text / JSON report | default — the agent **prints it as the only stdout**; `run.sh` captures it to `state/last-output.md` and delivers to Discord |
| Spreadsheet, deck, doc, PDF | a **Claude Code skill** that produces the file locally (the agent writes it under the agent folder); the Discord message links/notes it |
| A draft inside another system (PR, ticket, email draft, CRM note) | **draft-text-only output** in v0 (the message body as the deliverable); a real write goes through a connector behind a gate in a later version |
| Triggering something downstream | a **Bash step in `run.sh`** or a stubbed mock now (`mock-connectors.md`); the real trigger is the v1 swap |
| Something a human must review before it goes anywhere | keep the agent **draft-only**; the human reads the Discord message and acts |
| A repeatable house format or procedure (report template, triage checklist, brand voice) | bake it into `prompt.md`, or author a small **custom skill** now; otherwise a NEXT-DIRECTIONS entry with the skill outline |

Rules:
- v0 never *sends/posts/merges/deletes/restarts* in external systems — drafting (or read-only reporting) is the deliverable. **Say what the guardrail actually is** — "the agent drafts; sending is wired later through a connector with an ask-before-send gate" — not just "it can't email".
- **Discord is the default real connector** (it's already wired): `run.sh` posts the printed deliverable to the `claude-managed-agents` channel. **GOTCHA (proven): the Discord POST needs a `User-Agent` header** — python-urllib's default UA is 403'd by Discord/Cloudflare, while a manual `curl` test passes (don't be fooled). The token comes from `~/.claude-scheduler/config.json`; the channel from `/mnt/apps/agents/discord.json`. See `homelab-runtime.md` → "Discord delivery".
- When the founder names a *different* delivery destination (Slack, email, a webhook), name the route back: a local MCP server or a small Bash step, the local secret it needs, and whether it's wireable today or Next direction #1. Slack/email take real setup (app creation, OAuth/webhook, a token in local config), so default to **mocking the connector in v0** and wiring it for real as v1; if the founder wants to do it now, go for it — pull the latest connector docs first.
- Can't wire it now but they want the behaviour? **Mock it** (`mock-connectors.md`): the agent writes schema-true payloads to an outbox, and the real connector becomes a one-step swap in v1.
- When delivery is the point of the agent, **the v0 deliverable is the message itself** — the exact Discord/Slack message / email text (or schema-true payload) as the printed output, ready to post by hand or auto-deliver via the Discord helper. The next version then only adds the *other* sending path; the content and format are already proven.

### Q5. Cadence — "When should this run: when you ask, on a schedule, or when something happens?"

| Answer | Maps to |
|---|---|
| "When I ask" | Run **`run.sh` by hand**. Fine for v0 and for testing — no timer at all. |
| "Every Monday at 7" / "nightly" / "weekly" | A **systemd timer**: `claude-<name>.timer` (`OnCalendar`) firing `claude-<name>.service` (oneshot → `run.sh`). Test instantly with a manual `run.sh` before enabling the timer. |
| "When a PR opens / when an email arrives / when X happens" | Event-driven: a **small local listener** (a Channels plugin or a tiny webhook handler) invoking `run.sh`. Flag as a NEXT-DIRECTIONS mechanism — v0 runs on-demand or on a timer. |

Rules:
- Even for scheduled work, run everything by hand first; the **timer is created last**, once a manual `run.sh` has produced a deliverable that passes the rubric (`systemctl daemon-reload` → manual `run.sh` → `systemctl enable --now claude-<name>.timer` → `systemctl list-timers` to confirm the next fire).
- Capture the `OnCalendar` line + timezone note verbatim in the build sheet. The box's system clock is on **Central (America/Chicago)**, so `OnCalendar` is local time — no inline TZ needed (note it so a reader isn't confused). Warn about the 1–3am DST window only if they pick it.
- **Cadence vs lookback consistency check:** if the run frequency and the data window disagree (e.g. daily run, 14-day lookback → mostly repeated content every run), resolve it now with one question (shorter window, less frequent run, or use the `state/last-run` window so the agent only reports since it last ran) rather than deferring it silently.
- Anything reused on a schedule (the prompt) must use **relative dates** — the `{{SINCE}}` placeholder that `run.sh` substitutes from `state/last-run`, plus "today" / "the last N days as of this run", **never a literal date** — the timer replays the same `prompt.md` every fire.

### Q6. Boundaries — "What must it never do?"

Two things are handled quietly, as defaults — not a discussion:
- **Time-box** via `run.sh`'s `timeout` wrapper around `claude -p` (e.g. 900s) and a "a few minutes" line in `prompt.md` — the built-in stop condition. No spend-limit step (runs draw on the Max subscription quota, not a credit pool).
- Behavioral never-dos ("never contact anyone", "never present guesses as facts", "READ-ONLY", "no `pct exec`/`lxc-attach`") → lines in the `prompt.md` HARD RULES. Cheap, do them now.

Everything else a founder raises here is **hardening, not v0** — capture it in **Next directions** with the exact mechanism so they can apply it after the session:

| Concern raised | Next-direction entry (mechanism) |
|---|---|
| "Only touch these specific sites/hosts" | Narrow `--allowedTools` (drop `Bash`/`WebFetch` if not needed) + explicit allowed-host list in the `prompt.md` rules; for true network isolation, run it in a restricted LXC |
| "Ask me before it runs commands / posts anywhere" | Keep the agent read-only/draft-only; a real write goes behind a gate (a separate confirmation step or a human reading the Discord message and acting) — an unattended timer run has no one to answer a prompt, so default to no-write |
| "Don't let it rewrite our reference docs" | Keep that material outside the agent's write path; the agent reads it (`Read`) but `prompt.md` forbids editing it, and `--allowedTools` excludes `Edit`/`Write` |
| Compliance / data residency | Already satisfied — execution and data stay on your box; only model calls + the Discord delivery leave it. Note any value that must not reach Discord and redact it in `prompt.md`. |

### Q7. Learning — "Should run #10 be smarter than run #1? What should it remember?"

| Answer | Maps to |
|---|---|
| "No, each run is independent" | No persisted memory beyond `state/last-run` (the `{{SINCE}}` window). Simpler. Done. |
| "It should remember my preferences / past decisions / what it already processed" | The **`state/` folder** as a `read_write` memory: a small git-tracked or plain file the prompt reads at the top of the run and the agent appends to at the end; seed it with 2–3 starter facts at build |
| "There's reference material it should always consult but never change" | A **read-only file** the agent reads but `prompt.md` forbids editing (and `--allowedTools` excludes write tools) — cheap insurance against accidental clobbering |
| "Memory will get messy over time" | Roadmap note: a periodic consolidation pass (a second `claude -p` that summarizes `state/` back down) — NEXT-DIRECTIONS |

Keep it focused: small files, the few facts the job actually needs across runs — not a growing dump. `state/last-run` (the lookback window) is the minimal form every scheduled agent already uses.

### Q8. Shape & surface — "Who uses this — just you, your team, or your customers? And where do they interact with it?"

This determines two things: **single agent or fan-out**, and **what their interface is**.

Fan-out rules (default is single agent):
- One job, one context → **single agent**. Always start here — one `prompt.md`, one `run.sh`.
- Genuinely separable specializations, or fan-out over many independent items, or an escalation tier → use **Claude Code subagents or the Workflow tool** (not a cloud multiagent roster). Build the single most valuable worker first; coordination comes after at least one worker runs alone. This is a NEXT-DIRECTIONS mechanism, not a v0 default.

Interface mapping:
| "Who/where" | What it implies |
|---|---|
| Just the founder, terminal is fine | `run.sh` + the **Discord channel** ARE the interface; nothing more to build |
| Founder + small team, want visibility | The **agent-overview page** we generate (a static live-schema dashboard) + the shared Discord channel. A **generated interface** (Claude Code builds it in a follow-up session — a results viewer over `state/`/`evals/`, or a way to trigger/talk to the agent) is the standard tailored extension offer here — v1, not v0. |
| Their customers, inside their product | Their app shells out to `run.sh` (or its own `claude -p` loop) per job and renders the output. That's their build, not ours; the build sheet gives them the folder contract to wire it. (No per-end-user vaults — this is your box, single operator.) |

Also captured here: model & budget posture — default `claude-sonnet-4-6` for routine summarizers (fast, easy on quota); reach for an Opus-class model only when the job's correctness genuinely needs it. Runs draw on the **Max subscription**, not API credits, but still consume quota — keep routine agents on Sonnet and on sane schedules.

---

## Output of the interview: the agent folder

Everything above lands in `/mnt/apps/agents/<name>/` (the source of truth — not a cloud launch):

| File | Contents |
|---|---|
| `build-sheet.json` | The full structured mapping (every decision + rationale) — **this is what the overview page renders from** |
| `prompt.md` | The agent's instructions (== the CMA "system"): role + deliverable, the HARD RULES block (read-only / never-dos / self-verify / time-box), `{{SINCE}}`-style **relative dates**, and the "print ONLY the final deliverable" close |
| `run.sh` | The runner: the `claude -p` loop + `--model` + `--allowedTools` + `{{SINCE}}` substitution + Discord delivery + `state/` update (template in `homelab-runtime.md`) |
| `outcome.md` | The rubric (== the CMA Outcome) — drives the self-grade pass and eval grading |
| `state/` | Runtime memory: `last-run` (the `{{SINCE}}` window), `last-output.md`, `run.err`, plus any accumulated facts the agent reads back next run |
| `evals/` | The golden set: one folder per test case (`case-NN/input.*` + `expected.md` or known-good artifact), plus `run-evals.sh` (loop: run the agent per case, collect verdicts + outputs into `evals/results-<commit>.json`) |
| `agent-overview.html` | The "spec sheet" page: a static, self-contained live-schema view of every primitive in use (agent, rubric, tools, connections, memory, schedule, evals, next directions). **Claude Code generates and regenerates it directly** — a workflow step in the skill (after the interview, after the first real run, after every iteration), not a script the founder runs. Template: `references/overview-template.html`. Live observability = the journal + the Discord channel. |
| `NEXT-DIRECTIONS.md` | The version plan. **Whenever something doesn't belong in v0 — at any point in the session — it goes here, in the moment**, slotted into a numbered later version (v1, v2, …) with the exact mechanism: write-actions behind a gate, narrower tool scoping, a real connector + local secret not yet on the box, local-subagent fan-out, a 2nd `claude -p` grader pass, an event listener, the founder's own interface. It reads as a sequence of planned releases, not a list of cuts. |

Plus two systemd units, **only if the agent is scheduled** (Q5):
`/etc/systemd/system/claude-<name>.service` (oneshot → `run.sh`) and `/etc/systemd/system/claude-<name>.timer` (`OnCalendar`). Templates in `homelab-runtime.md`.

The folder *is* the deliverable: it's editable, git-trackable, and runs entirely on your box and your subscription. Versioning is `git commit` (a new agent version is a new commit on `prompt.md`), not a cloud version bump.

## Sequencing (v0 first, upgrades after)

1. **Light open + interview** → warm welcome, 2–3 examples, the open question, then let them explain before steering; the iterative interview with boundaries raised only in context; the design read back as the brief (primitives table · v1/v2 section · eval table) and approved via AskUserQuestion; **agent-overview.html generated and opened immediately on approval** (something to look at while the rest is built), then the build sheet + folder files emitted. Eval cases (Q2b) collected into `evals/` — case 1 becomes the v0 input, the rest are held back.
2. **Stage** → emit `prompt.md`, `run.sh` (from the `homelab-runtime.md` template), `outcome.md`, `build-sheet.json`; create the agent folder + `state/`. **No key step, ever** — `claude -p` authenticates via the box's `~/.claude` on the subscription. Confirm the Discord creds are already in place (`~/.claude-scheduler/config.json` + `/mnt/apps/agents/discord.json`) — never paste a token into chat. Model pick happens here (default `claude-sonnet-4-6`; show the full slug from then on).
3. **Run v0** → a **manual `run.sh`** on eval case 1 (the agent loop on subscription). Watch stderr / `state/run.err`; confirm the deliverable printed and the Discord message landed in the `claude-managed-agents` channel.
4. **While it runs / right after** → regenerate agent-overview.html with the real run details; draft NEXT-DIRECTIONS; seed the `state/` memory if planned.
5. **Grade & iterate** → read the self-grade (or the optional 2nd `claude -p` grader pass) against `outcome.md` *and* against the known-good answer for case 1 (grading table); pick the next move via AskUserQuestion; change ONE thing (rubric edit in `outcome.md` = free; `prompt.md`/tool change = a new git commit = agent v2); re-run. Once a version passes, fire the held-back eval cases (`run-evals.sh`) against the winning commit.
6. **Make it theirs** → if scheduled: write the two systemd units (relative dates only in `prompt.md`), `daemon-reload`, a final manual `run.sh`, then `enable --now` the timer + confirm the next fire with `systemctl list-timers`; eval results recorded per commit; Next directions finalized (incl. "re-run evals before committing any new `prompt.md` to a live timer"); then invoke `/agent-closeout` — it owns the close: overview page reopened, primitives recap table, run log + live status, 1–2 tailored extensions, hygiene sweep.

---

## Note on the founder's *own* interface (the FYI)

The thing built here is the **worker** — the agent folder. How the founder (or their users) talk to it afterwards is a separate, deliberate choice captured in Q8 and written into NEXT-DIRECTIONS:

- **Terminal + Discord** is legitimate and complete for a solo operator (`run.sh` + the `claude-managed-agents` channel + the journal).
- **Internal surface**: the agent-overview page we generate doubles as a minimal spec/status view; a **generated interface** is offered as a tailored extension when it suits the need — a results viewer over `state/`/`evals/`, or a way to trigger/talk to the agent — built by Claude Code in a follow-up session.
- **Productized**: their app owns the UX — shelling out to `run.sh` per job (or its own `claude -p` loop), rendering outputs. That's their build, not ours; the folder contract gives them the map for it.
