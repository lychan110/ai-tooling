# Evaluation: canban

**Repo:** [jjyr/canban](https://github.com/jjyr/canban)
**Stars:** 42 | **Last updated:** 2026-11-30 (pushed) | **License:** Apache-2.0
**Last verified:** 2026-12-01
**Last triaged:** 2026-12-01  <!-- triaged: bulk -->
**Dev loop stage:** Outer Loop
**Layer:** Infrastructure

---

## What it does

A kanban app for native agent CLIs (Apache-2.0, Rust + libghostty) — each card maps to a git worktree,
so parallel Claude Code/Codex/Cursor sessions work the board in isolation, in a terminal-embedded UI.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: repo metadata
(`jjyr/canban`, 42 stars, Apache-2.0, pushed 2026-11-30) plus the CATALOG row and its "Overlaps with"
cell (`kanzo`, `agent-track`, `dmux`, `worktrunk`). That is enough to place the lead and to name the
rows it overlaps; it is not enough to judge the board's behaviour, and this eval offers no verdict
beyond the leave.

## Triage note

Left at `discovery-log`. A fresh discovery-batch row (catalogued 2026-11-30) with no eval of its own.
A redundancy SKIP here would have to name one of its four overlaps as the incumbent, and none of them
carries a settled verdict:

- `kanzo` — `discovery-log` (left 2026-11-25; the rows it overlaps are themselves un-disposed).
  Nearest neighbour on job (agent-driven card board) but a different shape: kanzo is a hosted
  self-hosted server (AGPL-3.0, one binary + MCP), canban is a terminal-embedded app whose cards
  *are* git worktrees.
- `dmux` — `SKIP`, but on `claude-squad` (itself a `KEEP`). dmux is a session/worktree pane manager;
  it has no board and no card-claim protocol.
- `agent-track` — `discovery-log` (left 2026-09-07, 1★ today).
- `worktrunk` — `discovery-log` (a P0-measure lead, #533), not settled.

The one genuinely distinctive angle — a card that is a git worktree the agent drives directly, with a
terminal UI — is not covered by a settled row. Too thin a lead to SKIP against an un-disposed
neighbour; left for a real eval rather than a mechanical verdict.

_Triaged 2026-12-01 by the P3 backlog band._
