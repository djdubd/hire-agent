<!-- homelab-runtime.md — the subscription-runtime reference for hire-agent. -->
<!-- Replaces cma-api.md (the upstream cloud reference). If a detail here drifts from a
     proven, running agent on the box, the running agent wins — update this file. -->

# Homelab runtime — verified shapes (the subscription substrate)

> `hire-agent` builds agents that run on **your own infrastructure, on the Claude subscription** —
> NOT on Claude Managed Agents (CMA) cloud. There is **no Anthropic API key, no Console, no hosted
> sandbox, no Vault**. Execution is a headless `claude -p` agent loop on the homelab control box
> (`gemini-cli`); scheduling is a **systemd timer**; delivery is the **Discord bot**; secrets are
> **local files**. This file is the homelab equivalent of the upstream `cma-api.md`.

## Why this substrate (and when it holds)

- `claude -p` (headless) and interactive Claude Code both draw from the **Max subscription**, not a
  separate credit pool — the June-15-2026 Agent-SDK billing split was **paused/postponed**. If
  Anthropic revives it (they promised advance notice), revisit cost; the runtime shape is unchanged.
- Tool execution is **local** → an agent gets the box's filesystem + **full LAN reach** (SSH to
  LXCs, internal-only services, Docker) — the thing CMA cloud can't do without a self-hosted worker.
- Trade-off vs CMA: no server-side Outcome grader, no Console observability, no Anthropic-managed
  memory/vaults. We reproduce the valuable ones locally (self-grade, journal logs, folder-state).

## CMA primitive → homelab equivalent (the swap map)

| CMA primitive (cloud) | Homelab equivalent |
|---|---|
| Agent (`POST /v1/agents`, versioned) | `/mnt/apps/agents/<name>/prompt.md` (the system prompt) + git history for versioning |
| Environment (hosted sandbox, packages, networking) | the control box itself; "packages" = what's installed locally; "networking" = LAN access under a read-only-by-default posture |
| Session (`POST /v1/sessions` + kickoff) | one `claude -p "<prompt>"` invocation (the agent loop), driven by `run.sh` |
| Outcome grader (`user.define_outcome`) | self-verify instructions in `prompt.md` (default) + optional 2nd `claude -p` grader pass against `outcome.md` |
| Tools (`agent_toolset_20260401`) | `--allowedTools "Bash Read Grep Glob WebFetch"` on `claude -p` (pre-allowed so unattended runs never block on a permission prompt) |
| Skills | the Claude Code skills installed on the box |
| MCP servers + Vaults | local MCP servers; secrets from local config files (never Anthropic Vaults) |
| Memory store (cross-session) | the agent's `state/` folder (run-log + accumulated facts) and/or a git-tracked file |
| Scheduled deployment (cron, cloud) | a **systemd timer** firing `run.sh` |
| Events / streaming / Console | local logs (journald + `state/run.err`) + the Discord message itself |
| Files API (outputs) | files under the agent folder + the Discord delivery |
| Webhooks / event-driven | a Channels plugin or a small listener invoking `run.sh` (NEXT-DIRECTIONS) |
| Multiagent coordinator | Claude Code subagents / the Workflow tool (NEXT-DIRECTIONS), not a CMA roster |

## The per-agent folder contract — `/mnt/apps/agents/<name>/`

```
prompt.md            # the agent's instructions (== CMA "system"). Read-only/never-dos, self-verify,
                     #   {{SINCE}}-style RELATIVE dates, "output ONLY the deliverable" close.
run.sh               # the runner: claude -p loop + --allowedTools + Discord delivery + state update.
outcome.md           # the rubric (== CMA Outcome) — drives the self-grade pass / eval grading.
build-sheet.json     # source of truth: every decision from the interview + rationale.
state/               # run-log (last-run), accumulated memory, last-<deliverable>, run.err.
evals/               # case-01/ (= today's verified output) + held-back cases; run-evals.sh.
agent-overview.html  # the live-schema dashboard for THIS agent.
NEXT-DIRECTIONS.md   # the v1/v2 plan.
.gitignore           # fleet standard: state/ __pycache__/ *.pyc *.pyo .superpowers/ .env *.env (state + secrets NEVER versioned).
```
Plus two systemd units (only if the agent is scheduled):
`/etc/systemd/system/claude-<name>.service` (oneshot → run.sh) and `…/claude-<name>.timer` (OnCalendar).

## `run.sh` template (proven; from the morning-digest reference implementation)

```bash
#!/usr/bin/env bash
# <name> agent — gathers/produces (READ-ONLY where applicable) via a headless claude -p loop
# on subscription, then delivers to Discord. Trigger: systemd timer, or run manually to test.
set -uo pipefail
AGENT_DIR="/mnt/apps/agents/<name>"
STATE="$AGENT_DIR/state"; mkdir -p "$STATE"
export HOME=/root
export PATH="/root/.local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"

SINCE="$(cat "$STATE/last-run" 2>/dev/null || echo '24 hours ago')"
PROMPT="$(sed "s|{{SINCE}}|$SINCE|g" "$AGENT_DIR/prompt.md")"

DELIVERABLE="$(cd /mnt/apps && timeout 900 claude -p "$PROMPT" \
  --model claude-sonnet-4-6 \
  --allowedTools "Bash Read Grep Glob WebFetch" 2>"$STATE/run.err")"
[ -z "${DELIVERABLE// }" ] && { echo "[ERROR] empty output; see $STATE/run.err" >&2; exit 1; }
printf '%s\n' "$DELIVERABLE" > "$STATE/last-output.md"

# --- deliver to Discord (see "Discord delivery" below) ---
CFG="/root/.claude-scheduler/config.json"; AGENTS_DISCORD="/mnt/apps/agents/discord.json"
python3 - "$CFG" "$AGENTS_DISCORD" "$STATE/last-output.md" <<'PY'
import sys, os, json, time, urllib.request, urllib.error
cfg = json.load(open(sys.argv[1])); token = cfg["discordBotToken"]
chan = cfg["discordChannelId"]
if os.path.exists(sys.argv[2]): chan = json.load(open(sys.argv[2])).get("channelId", chan)
text = open(sys.argv[3]).read().strip()
UA = "DiscordBot (https://github.com/djdubd/homelab, 1.0)"   # REQUIRED — python-urllib's default UA is 403'd
chunks, cur = [], ""
for line in text.split("\n"):
    if len(cur) + len(line) + 1 > 1900: chunks.append(cur); cur = ""
    cur += line + "\n"
if cur.strip(): chunks.append(cur)
for i, c in enumerate(chunks):
    req = urllib.request.Request(f"https://discord.com/api/v10/channels/{chan}/messages",
        data=json.dumps({"content": c}).encode(), method="POST",
        headers={"Authorization": f"Bot {token}", "Content-Type": "application/json", "User-Agent": UA})
    try: r = urllib.request.urlopen(req, timeout=15); print(f"posted chunk {i+1}/{len(chunks)} -> {r.status}")
    except urllib.error.HTTPError as e: print(f"chunk {i+1} FAILED -> {e.code}: {e.read().decode()[:200]}"); sys.exit(1)
    time.sleep(0.5)
PY
[ $? -eq 0 ] && date -Iseconds > "$STATE/last-run" || { echo "[ERROR] delivery failed; last-run NOT updated" >&2; exit 1; }

# version any tracked changes this run produced (no-op if only state/ churned)
/mnt/apps/agents/lib/git-autocommit.sh "$AGENT_DIR" <name> || true
```

Notes: use `--model claude-sonnet-4-6` for routine summarizers (fast/cheap on quota); reach for Opus
only when the job needs it. `--allowedTools` is what lets an unattended run use Bash/etc. without a
permission prompt — keep it scoped to what the agent needs. The `{{SINCE}}` substitution gives the
agent its "since last run" window so it never repeats itself.

## `prompt.md` conventions (== the CMA system prompt)

- Open with role + the deliverable, in one or two lines.
- **HARD RULES block**: read-only where applicable; explicit never-dos; **self-verify** ("only state
  what you actually checked this run; say 'not checked' otherwise"); time-box.
- Use **relative dates** (`{{SINCE}}`, "today", "the last N days as of this run") — NEVER literal
  dates; the timer replays the same prompt every run.
- Close with: **"Print ONLY the final deliverable — no preamble, no 'here is…'. That printed text is
  the entire output."** (run.sh captures stdout verbatim and delivers it.)

## Discord delivery (the homelab "connector")

- Bot token: `~/.claude-scheduler/config.json` → `discordBotToken` (the existing burn-bot creds; do
  not duplicate). Channel: `/mnt/apps/agents/discord.json` → `channelId` (the shared
  **`claude-managed-agents`** channel; falls back to the scheduler config's `discordChannelId`).
- POST `https://discord.com/api/v10/channels/<id>/messages`, `Authorization: Bot <token>`.
- **GOTCHA (proven): a `User-Agent` header is REQUIRED.** Discord/Cloudflare 403s the default
  `python-urllib/x` UA. Send e.g. `DiscordBot (https://…, 1.0)`. (curl's default UA works, which is
  why a manual curl test passes while a urllib post 403s — don't be fooled.)
- Chunk content to ≤1900 chars on line boundaries (Discord's 2000-char limit).
- Mock-first delivery (when a connector can't be wired) stays per `mock-connectors.md` (outbox of
  schema-true payloads); Discord is the default real connector here because it's already wired.

## Scheduling — systemd timer (the homelab "deployment")

`/etc/systemd/system/claude-<name>.service`:
```ini
[Unit]
Description=<name> agent — <one line>
After=network-online.target
Wants=network-online.target
[Service]
Type=oneshot
User=root
ExecStart=/mnt/apps/agents/<name>/run.sh
TimeoutStartSec=1200
```
`/etc/systemd/system/claude-<name>.timer`:
```ini
[Unit]
Description=Fire <name> at <human time> (system TZ = America/Chicago)
[Timer]
OnCalendar=*-*-* 07:00:00       # system clock is Central; fires 07:00 local
Persistent=true                 # run after a missed/boot window
RandomizedDelaySec=120
[Install]
WantedBy=timers.target
```
Launch + test (the homelab equivalent of "create deployment + manual run"):
```bash
systemctl daemon-reload
/mnt/apps/agents/<name>/run.sh          # MANUAL test run first — confirm the deliverable + Discord
systemctl enable --now claude-<name>.timer
systemctl list-timers claude-<name>.timer   # confirm NEXT fire time
```
The system clock is on Central, so `OnCalendar` is local time — no inline TZ needed.

## Mobile / interactive runs (the always-on host)

Interactive sessions (start one from the Claude app, on tap) come from the **remote-control server**:
`claude remote-control --spawn same-dir` running as `claude-remote-control.service`
(`Restart=always`, `StandardOutput=null` to silence the TUI redraw, **no API key in the unit** —
remote control is subscription-only). That host presence is separate from the scheduled agents but
shares the substrate.

## Self-grade (the Outcome equivalent)

- **Default (v0): self-verify in `prompt.md`.** The agent grades its own work against the never-dos
  + the "only report what you checked" rule before printing. Cheap, no extra run.
- **Parity upgrade (v1): a grader pass.** After the agent produces `state/last-output.md`, run a
  second `claude -p` with `outcome.md` as the rubric: *"Grade this output against each criterion;
  return JSON {satisfied:bool, failures:[...]}."* Gate delivery (or prepend a ⚠ note) on the verdict.
  This reproduces CMA's separate-context grader locally; add it when a job's correctness matters
  enough to pay a second call.

## Evals (local)

`evals/case-NN/{input,expected}` + `evals/run-evals.sh`: loop cases → run the agent on each input →
compare to `expected` (or grade against `outcome.md`) → collect verdicts. Case-01 = today's verified
output (the regression baseline). Re-run before changing a scheduled agent's `prompt.md`.

## Cost & hygiene

- Runs bill the **Max subscription** (not API credits) — but they still consume quota; keep routine
  agents on Sonnet and on sane schedules (the window-scheduler tracks quota timing).
- Logs: journald (`journalctl -u claude-<name>.service`) + `state/run.err`. No Console.
- Secrets live ONLY in local config (`~/.claude-scheduler/config.json`, `/mnt/apps/agents/discord.json`);
  never in `prompt.md`, the repo, or chat.

## Gotchas (proven on the box)

- **Discord UA 403** — see Discord delivery above. The #1 trap.
- **systemd has no login env** — set `HOME=/root` and an explicit `PATH` in the unit/`run.sh`
  (cron/systemd strip the environment; `~/.local/bin` is invisible otherwise).
- **`--allowedTools` is mandatory for unattended runs** — otherwise `claude -p` blocks on a
  permission prompt with no one to answer.
- **Don't manually `run` an agent the instant a daemon-style cycle is starting** — workdir races
  (learned on libby-sync); for a oneshot timer agent this is moot.
- **`claude -p` is a nested claude invocation** — it authenticates via `~/.claude` independently;
  works fine spawned from another session or a systemd unit.
