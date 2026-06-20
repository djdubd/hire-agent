<!-- Copyright 2026 Anthropic PBC -->
<!-- SPDX-License-Identifier: Apache-2.0 -->
<!-- Adapted for the homelab subscription runtime. See references/homelab-runtime.md for the substrate. -->

# Connectors — Discord is wired; design the rest now, wire later

On the homelab, **one connector is already real: Discord.** Every agent built here delivers its
output to the shared **`claude-managed-agents`** channel through the existing bot — that's the
default delivery path, no setup, no credential to chase. So the connector story splits in two:

- **Discord (delivery) → use the real helper.** It's already plumbed into `run.sh`. See "The real
  connector — Discord" below.
- **Everything else** (Slack, email, an issue tracker, a calendar, the founder's own backend, a
  brokerage) that can't be wired in this session — credential not on hand, OAuth too slow, or they
  just want to keep moving — don't drop the capability and don't pretend it exists. **Mock it,
  visibly**, so v0 already behaves as if the connector were there and the later version is a swap,
  not a redesign.

> Vocabulary note: the upstream skill swaps a mock for "an MCP server + an Anthropic Vault." We are
> NOT on that cloud substrate — there is no Vault. Here the swap target is **the Discord helper
> (already wired)** or **a local MCP server** with secrets read from a **local config file**. See
> `homelab-runtime.md` for the full CMA-primitive → homelab-equivalent map.

## The real connector — Discord (the default delivery path)

This is wired into the `run.sh` template (`homelab-runtime.md`); you usually don't write it by hand.
Recap so you know what's happening and how to reuse it for any "post a message" action:

- **Token:** `~/.claude-scheduler/config.json` → `discordBotToken` (the existing burn-bot creds — do
  not duplicate or put a token in `prompt.md`, the repo, or chat).
- **Channel:** `/mnt/apps/agents/discord.json` → `channelId` (the shared **`claude-managed-agents`**
  channel), falling back to the scheduler config's `discordChannelId`.
- **Endpoint:** `POST https://discord.com/api/v10/channels/<id>/messages`, header
  `Authorization: Bot <token>`, JSON body `{"content": "..."}`.
- **GOTCHA (proven, the #1 trap): a `User-Agent` header is REQUIRED.** Discord/Cloudflare 403s the
  default `python-urllib/x` UA. Send e.g. `DiscordBot (https://github.com/djdubd/homelab, 1.0)`.
  curl's default UA happens to work, so a manual `curl` test passes while a urllib POST 403s — don't
  be fooled into thinking the token or channel is wrong.
- **Chunk** content to ≤1900 chars on line boundaries (Discord's hard limit is 2000).

The minimal helper (the same one inside `run.sh` — lift it for any ad-hoc Discord post):

```python
import json, time, urllib.request, urllib.error
cfg = json.load(open("/root/.claude-scheduler/config.json")); token = cfg["discordBotToken"]
chan = json.load(open("/mnt/apps/agents/discord.json")).get("channelId", cfg["discordChannelId"])
UA = "DiscordBot (https://github.com/djdubd/homelab, 1.0)"   # REQUIRED — default urllib UA is 403'd
def post(text):
    req = urllib.request.Request(
        f"https://discord.com/api/v10/channels/{chan}/messages",
        data=json.dumps({"content": text}).encode(), method="POST",
        headers={"Authorization": f"Bot {token}", "Content-Type": "application/json", "User-Agent": UA})
    return urllib.request.urlopen(req, timeout=15).status
```

Because the deliverable already lands in Discord for free, **the mock styles below are for the OTHER
connectors** — the second output an agent might want (file an issue, draft an email, hit the
founder's backend) that isn't wired yet.

## Two mock styles

**1. Outbox mock — the default; works unattended and on a timer.**
The agent writes each would-be action as a JSON file to the agent's
`state/outbox/<seq>-<action>.json`, using the same payload shape the real call would take (schemas
below). One line in `prompt.md`: *"You cannot send/post X directly yet. For each action you would
take, write the exact payload to `state/outbox/` instead, one file per action."* Add an `outcome.md`
criterion that every outbox payload is complete and matches the schema. The founder can read the
outbox like a queue of "what it would have done" — and the run still completes cleanly on a systemd
timer, because nothing blocks waiting for an answer.
**Swap to real (v1):** replace the outbox-write instruction with the **Discord helper** above (if
the action is "post a message") or a **local MCP server** entry on `claude -p` for richer
connectors, gated read-only-by-default per the box's posture. The payloads the agent already
produces map 1:1 onto the real call's arguments — no redesign, just point the same payload at the
real sink.

**2. Inline-confirm mock — when the founder wants to feel the interaction live.**
Have the agent describe each action it would take and ask for a stubbed result in an **interactive**
`claude` session (not `claude -p`), e.g. it "calls" `issue.create` and you reply
`{"ok": true, "id": "mock_123"}`. Good for shaping tool-call behaviour while the founder watches;
**not** suitable for unattended timers — every call blocks until a human answers it, and a headless
`claude -p` run has no one to answer. **Swap to real:** same as above — wire the Discord helper or a
local MCP server and drop the confirm-in-chat step.

Either way: tell the founder which mock you used and why, and write the swap-to-real route into
`NEXT-DIRECTIONS.md` — which sink (Discord helper vs. which local MCP server), which **local config
file** holds the credential, and which gate (read-only-by-default; `always_ask`-equivalent confirm
before any write).

## Typical endpoint schemas

Use these as the outbox payload shape and/or the inline-confirm contract. Trimmed to the fields that
matter; extend per the founder's real system. (`discord.post_message` is here for completeness, but
on the homelab it's the wired helper above, not a mock.)

```jsonc
// discord.post_message  — the REAL homelab delivery connector (helper above); shown for parity
{"type":"object","required":["content"],"properties":{
  "content":{"type":"string","description":"Message body, markdown; chunk to <=1900 chars"},
  "channel_id":{"type":"string","description":"Defaults to the claude-managed-agents channel"}}}

// slack.post_message
{"type":"object","required":["channel","text"],"properties":{
  "channel":{"type":"string","description":"Channel name or ID"},
  "text":{"type":"string","description":"Message body (markdown)"},
  "thread_ts":{"type":"string","description":"Optional thread to reply in"}}}

// email.create_draft / email.send
{"type":"object","required":["to","subject","body_markdown"],"properties":{
  "to":{"type":"array","items":{"type":"string"}},
  "cc":{"type":"array","items":{"type":"string"}},
  "subject":{"type":"string"},
  "body_markdown":{"type":"string"},
  "attachments":{"type":"array","items":{"type":"string"},"description":"Paths under the agent's state/ folder"}}}

// issue.create  (Linear / Jira / GitHub Issues)
{"type":"object","required":["title","description_markdown"],"properties":{
  "title":{"type":"string"},
  "description_markdown":{"type":"string"},
  "labels":{"type":"array","items":{"type":"string"}},
  "assignee":{"type":"string"},
  "priority":{"type":"string","enum":["urgent","high","medium","low"]}}}

// webhook.post  (the founder's own backend / an n8n trigger / Home Assistant)
{"type":"object","required":["url","json_body"],"properties":{
  "url":{"type":"string"},
  "method":{"type":"string","enum":["POST","PUT","PATCH"],"default":"POST"},
  "headers":{"type":"object","additionalProperties":{"type":"string"}},
  "json_body":{"type":"object"}}}

// calendar.create_event
{"type":"object","required":["title","start_iso","end_iso"],"properties":{
  "title":{"type":"string"},
  "start_iso":{"type":"string","description":"ISO 8601 with timezone"},
  "end_iso":{"type":"string"},
  "attendees":{"type":"array","items":{"type":"string"}},
  "description":{"type":"string"}}}

// crm.create_note
{"type":"object","required":["entity","note_markdown"],"properties":{
  "entity":{"type":"string","description":"Company/contact name or CRM ID"},
  "note_markdown":{"type":"string"}}}

// broker.place_order  (mock / paper only — real execution is always a gated later version)
{"type":"object","required":["ticker","side","quantity","order_type"],"properties":{
  "ticker":{"type":"string"},
  "side":{"type":"string","enum":["buy","sell"]},
  "quantity":{"type":"number"},
  "order_type":{"type":"string","enum":["market","limit"]},
  "limit_price":{"type":"number"},
  "time_in_force":{"type":"string","enum":["day","gtc"],"default":"day"}}}
```
