# Evaluation: coding.sh

**Repo:** [jackulau/coding.sh](https://github.com/jackulau/coding.sh)
**Stars:** 421 | **Last updated:** 2026-12-03 (pushed) | **License:** MIT
**Last verified:** 2026-12-04
**Last triaged:** 2026-12-04  <!-- triaged: bulk -->
**Dev loop stage:** Outer Loop
**Layer:** Tooling (local OTLP receiver + viewer + MCP server)

---

## What it does

Local-first observability and evals for coding agents: an OTLP receiver and hook adapters trace Claude Code, Codex and Cursor sessions, subagents and gateways into a local viewer with per-session model, duration, cost and test badges; ships an MCP server and an evals CLI.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: repo metadata (via `repo-metadata.json`, fetched 2026-12-03) plus the CATALOG "Overlaps with" cell. A hands-on eval has not happened yet, which is exactly why the row stays at discovery-log.

## Verdict

**discovery-log — tentative read** — new row from the 2026-12-03 discovery pass; first examined by the 2026-12-04 triage pass.

## Triage note

P3 backlog: no STACK pick among its overlaps (tracecrate, peek, agentsview, phoenix), so no redundancy SKIP is available and none is forced. At ★421 and pushed the day it was catalogued, this is a significant standalone tool — local per-step model/duration/cost tracing plus a scoring CLI is a real outer-loop observability job that deserves a measured hands-on eval, not a bulk disposition. Left at discovery-log.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with | Ships inside |
|------|------|-----------|-------------------|---------------|--------------|
| [coding.sh](https://github.com/jackulau/coding.sh) | tool | Local-first observability + evals for coding agents (MIT) — OTLP receiver and hook adapters trace Claude Code, Codex, Cursor sessions, subagents and gateways into a local viewer with per-session model, duration, cost and test badges; ships an MCP server and evals CLI | Session transcripts show what an agent said but not its model/duration/cost per step, and there is no way to score a prompt or config change against a recorded run without a hosted backend | tracecrate, peek, agentsview, phoenix |  |
