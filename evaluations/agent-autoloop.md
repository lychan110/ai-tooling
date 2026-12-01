# Evaluation: agent-autoloop

**Repo:** [KKKKhazix/agent-autoloop](https://github.com/KKKKhazix/agent-autoloop)
**Stars:** 6,960 | **Last updated:** 2026-12-01 (pushed) | **License:** MIT
**Last verified:** 2026-12-01
**Last triaged:** 2026-12-01  <!-- triaged: bulk -->
**Dev loop stage:** Outer Loop
**Layer:** Infrastructure

---

## What it does

A lightweight self-hosted agent scheduler (MIT, Node 24) — a zero-dependency kernel turns
cron/webhook events into task runs for any CLI agent (Claude Code, Codex, ACP, DSH, Hermes); when the
agent needs a decision it pushes a card to Feishu/DingTalk/Slack/Discord/desktop and exits, spending
no tokens until you answer. Plugins for event source, agent, channel, and delivery.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: repo metadata
(`KKKKhazix/agent-autoloop`, 6,960 stars, MIT, pushed 2026-12-01) plus the CATALOG row and its
"Overlaps with" cell (`claude-squad`, `lobehub`, `gastown`, `Archon`). That is enough to place the
lead and to name the rows it overlaps; it is not enough to judge the scheduler's behaviour, and this
eval offers no verdict beyond the leave.

## Triage note

Left at `discovery-log`. A fresh discovery-batch row (catalogued 2026-11-30) whose star count alone
(6,960, pushed today) earns a real read rather than a mechanical SKIP. A redundancy verdict against
any of its four overlaps does not survive the check:

- `claude-squad` — `KEEP` (STACK), but it is a TUI for *parallel interactive* sessions on one
  machine; it has no scheduler, no event kernel, and no human-approval card channel. Different job.
- `lobehub` — `SKIP` (it is a multi-model workspace **outside** the development loop, not a coding
  agent). Its scheduling is enterprise fleet management, not CLI-agent task runs.
- `gastown` — `discovery-log`, not settled.
- `Archon` — `discovery-log`, not settled, and a workflow engine (plan→validate→PR), not a scheduler.

The distinctive angle — cron/webhook-triggered CLI-agent runs that exit to a human-approval card and
spend **zero tokens** while waiting — is not covered by a settled row. That is a differentiated
capability in the harness-orchestration space; it deserves a real hands-on eval, not a mechanical
verdict. Left for the P0-measure / eval-runner lane.

_Triaged 2026-12-01 by the P2 challenger band._
