# Evaluation: agent-safe-pipeline

**Repo:** [decionis/agentsafe](https://github.com/decionis/agentsafe) — successor; the former
`decionis/agent-safe-pipeline` is a read-only archive
**Stars:** 650 | **Last updated:** 2026-12-25 (pushed) | **License:** Apache-2.0
**Last verified:** 2026-12-25
**Last triaged:** 2026-12-25  <!-- triaged: bulk -->
**Dev loop stage:** Outer Loop
**Layer:** Infrastructure

---

## What it does

Catalog one-liner: "Reference architecture (Apache-2.0) where agents propose actions but cannot authorize them — immutable intent capture, an independent policy verdict, and a single-use execution grant." Agents capture intent, an independent Decionis policy verdict (ALLOW/ESCALATE/BLOCK) judges it, a human approval step confirms it, and only then does a SafeExecutor consume a single-use intent-bound grant to actually perform the action.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: repo metadata plus the CATALOG "Overlaps with" cell. That is sufficient to catalog the lead, not to reach a verdict.

## Verdict

**discovery-log — tentative read**

## Triage note

Left at `discovery-log`: a reference architecture for separating an agent's decision from its
execution authority is a real and underrepresented pattern in the Security & Safety category
(`decern` and `agent-governance-toolkit` are the closest existing entries, both also
un-exercised leads). Not SKIPped as redundant — the single-use intent-bound grant mechanism is
distinct enough from the existing entries' approaches to warrant a first look rather than a
mechanical dismissal.

_Triaged 2026-08-14 by the P3 backlog band (daily discovery routine)._

**Verified 2026-12-25 by the P1 successor-check band:** the successor is not inferred — the
archived repo's own GitHub description reads *"Moved to decionis/agentsafe. Read-only archive
that keeps pinned references working."* The successor is live and not archived, carries the same
Apache-2.0 licence, and has broadened from a reference architecture into a shippable runtime
("library, HTTP gateway, MCP proxy and CLI" for Decionis Control) — so the row is repointed
rather than SKIPped, and the earlier SOURCE-ONLY read describes the archive, not the successor.
The verdict stays at `discovery-log`: an eliminate-only pass may repoint the link, not promote
the row, and the successor's expanded packaging has not been exercised here.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [agent-safe-pipeline](https://github.com/decionis/agentsafe) | framework | Open-source runtime for Decionis Control (Apache-2.0) where agents act only within delegated authority — your policy clears routine calls, exceptions wait for a person, and every decision leaves an auditor-checkable record; ships as library, HTTP gateway, MCP proxy and CLI. Successor to the archived `decionis/agent-safe-pipeline` | Agents that both decide and execute a risky action have no separation of powers; want routine calls cleared by policy, exceptions escalated to a person, and each decision independently auditable | decern, agent-governance-toolkit, NeMo-Guardrails |
