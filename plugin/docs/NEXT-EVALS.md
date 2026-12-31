# Next evals — a banded promotion queue

The 608 `discovery-log` leads, **derived** (not hand-maintained) from data already in the repo plus `repo-metadata.json`. Regenerate with `uv run triage.py`; do not edit between the markers.

Leads are grouped into **bands**, not a single ranked list. Within a band the order is `2*overlap_pressure + stage_gap_weight + evidence_bonus` (see `next-evals.py`), but that score has only 108 distinct values across these 608 leads (264 have zero overlap pressure; largest tie: 51) — enough to pick a head, not to rank a tail. In the score-based bands (`P2`/`P3`) a lead stamped `**Last triaged:**` sinks within its band so each pass surfaces un-examined ones. **The structural bands do not work that way**: `P1`/`P4`/`P5` hold a row because of a metadata fact (`archived`, a disqualifying license, `Ships inside`), so a stamp neither clears nor reorders them — a one-row structural band means the fact is still true, not that the queue is exhausted.

**Eliminate-only.** Outside `P0 measure`, an unattended agent may SKIP a lead or leave it at `discovery-log`; it may never write ADOPT/KEEP/CONDITIONAL. A false SKIP is cheap and reversible; a false ADOPT poisons STACK. Detector Q gates this.

| Band | Definition | Leads | An agent may conclude |
|------|------------|-------|-----------------------|
| **P0 measure** | score-ranked head | 25 | human or `eval-runner` only — the one band that may reach ADOPT |
| **P1 successor-check** | `archived == true` | 0 | repoint the link to a successor, or SKIP "archived, no successor" |
| **P2 challenger** | overlaps a tool already in STACK | 174 | SKIP "redundant with `<incumbent>`", or leave at discovery-log |
| **P3 backlog** | everything else | 404 | leave; stamp `**Last triaged:**` only |
| **P4 mechanical-skip** | vendored Type under a disqualifying license | 0 | SKIP — zero judgement |
| **P5 ships-inside** | the row declares a `Ships inside` container (#343) | 5 | settle the container, or SKIP "ships inside `<container>`" — never an independent lead |

<!-- NEXT-EVALS:START -->

## P0 measure — 25 leads

_human or `eval-runner` only — the one band that may reach ADOPT._

| Tool | Stage | Score | Why | Command |
|------|-------|-------|-----|---------|
| supermemory | Memory & Context | 36.2 | pressure 14, gap 6.2 | `/evaluate-tool supermemory` |
| sandcastle | Implement | 35.7 | pressure 14, gap 5.7 | `/evaluate-tool sandcastle` |
| opik | Outer Loop | 33.4 | pressure 12, gap 7.4 | `/evaluate-tool opik` |
| MemOS | Memory & Context | 32.2 | pressure 12, gap 6.2 | `/evaluate-tool MemOS` |
| ratchet | Review | 31.2 | pressure 12, gap 7.2 | `/evaluate-tool ratchet` |
| OpenSpec | Plan | 29.8 | pressure 11, gap 5.8 | `/evaluate-tool OpenSpec` |
| awesome-agent-skills | Reference | 29.1 | pressure 10, gap 7.1 | `/evaluate-tool awesome-agent-skills` |
| awesome-agent-skills (libukai) | Reference | 29.1 | pressure 10, gap 7.1 | `/evaluate-tool awesome-agent-skills (libukai)` |
| orca | Implement | 53.7 | pressure 23, gap 5.7 | `/evaluate-tool orca` |
| vet | Review | 49.2 | pressure 20, gap 7.2 | `/evaluate-tool vet` |
| aider | Implement | 41.7 | pressure 18, gap 5.7 | `/evaluate-tool aider` |
| worktrunk | Ship | 41.1 | pressure 16, gap 7.1 | `/evaluate-tool worktrunk` |
| gastown | Implement | 39.7 | pressure 16, gap 5.7 | `/evaluate-tool gastown` |
| OpenHands | Implement | 37.7 | pressure 15, gap 5.7 | `/evaluate-tool OpenHands` |
| ghostsecurity/skills | Review | 35.2 | pressure 13, gap 7.2 | `/evaluate-tool ghostsecurity/skills` |
| agentmemory | Memory & Context | 34.2 | pressure 13, gap 6.2 | `/evaluate-tool agentmemory` |
| impeccable | Skills & Plugins | 32.6 | pressure 12, gap 6.6 | `/evaluate-tool impeccable` |
| ui-ux-pro-max | Skills & Plugins | 32.6 | pressure 12, gap 6.6 | `/evaluate-tool ui-ux-pro-max` |
| ralph-claude-code | Implement | 31.7 | pressure 12, gap 5.7 | `/evaluate-tool ralph-claude-code` |
| browser-use | Verify | 30.1 | pressure 11, gap 6.1 | `/evaluate-tool browser-use` |
| ACE (agentic-context-engine) | Memory & Context | 28.2 | pressure 10, gap 6.2 | `/evaluate-tool ACE (agentic-context-engine)` |
| Understand-Anything | Plan | 27.8 | pressure 11, gap 5.8 | `/evaluate-tool Understand-Anything` |
| gptme | Implement | 27.7 | pressure 10, gap 5.7 | `/evaluate-tool gptme` |
| gstack | Implement | 27.7 | pressure 10, gap 5.7 | `/evaluate-tool gstack` |
| ruflo | Implement | 27.7 | pressure 10, gap 5.7 | `/evaluate-tool ruflo` |

## P1 successor-check — 0 leads

_repoint the link to a successor, or SKIP "archived, no successor"._

_Fact-driven: a row leaves when `archived` clears or its successor is linked. A `**Last triaged:**` stamp changes nothing here._

_(none)_

## P2 challenger — 174 leads

_SKIP "redundant with `<incumbent>`", or leave at discovery-log._

_Listing 12 of 174 — rerun `uv run triage.py` and read the source for the tail (no silent cap)._

| Tool | Stage | Score | Why | Command |
|------|-------|-------|-----|---------|
| OpenFactory | Ship | 7.1 | challenges GSD · pressure 0, gap 7.1 | `/triage-lead OpenFactory` |
| cove | Implement | 5.7 | challenges claude-squad · pressure 0, gap 5.7 | `/triage-lead cove` |
| claude-octopus | Review | 27.2 | challenges code-review · pressure 9, gap 7.2 | `/triage-lead claude-octopus` |
| openskills | Skills & Plugins | 26.6 | challenges skill-creator · pressure 9, gap 6.6 | `/triage-lead openskills` |
| agentsview | Outer Loop | 25.4 | challenges abtop · pressure 8, gap 7.4 | `/triage-lead agentsview` |
| memU | Memory & Context | 24.2 | challenges claude-mem · pressure 9, gap 6.2 | `/triage-lead memU` |
| compound-engineering | Implement | 23.7 | challenges GSD · pressure 8, gap 5.7 | `/triage-lead compound-engineering` |
| HolyClaude | Implement | 21.7 | challenges claude-squad · pressure 7, gap 5.7 | `/triage-lead HolyClaude` |
| strands-agents (harness-sdk) | Implement | 21.7 | challenges fastmcp · pressure 7, gap 5.7 | `/triage-lead strands-agents (harness-sdk)` |
| roundtable | Outer Loop | 21.4 | challenges abtop · pressure 7, gap 7.4 | `/triage-lead roundtable` |
| garak | Outer Loop | 21.4 | challenges SkillSpector · pressure 6, gap 7.4 | `/triage-lead garak` |
| skill-scanner | Review | 21.2 | challenges SkillSpector · pressure 7, gap 7.2 | `/triage-lead skill-scanner` |

## P3 backlog — 404 leads

_leave; stamp `**Last triaged:**` only._

_Listing 12 of 404 — rerun `uv run triage.py` and read the source for the tail (no silent cap)._

| Tool | Stage | Score | Why | Command |
|------|-------|-------|-----|---------|
| loglane | Outer Loop | 7.4 | pressure 0, gap 7.4 | `/triage-lead loglane` |
| trajectdb | Outer Loop | 7.4 | pressure 0, gap 7.4 | `/triage-lead trajectdb` |
| clove | Ship | 7.1 | pressure 0, gap 7.1 | `/triage-lead clove` |
| mirabase | Memory & Context | 6.2 | pressure 0, gap 6.2 | `/triage-lead mirabase` |
| pinpoint | Verify | 6.1 | pressure 0, gap 6.1 | `/triage-lead pinpoint` |
| CLIProxyAPI | Implement | 25.7 | pressure 10, gap 5.7 | `/triage-lead CLIProxyAPI` |
| claude-code-router | Implement | 25.7 | pressure 9, gap 5.7 | `/triage-lead claude-code-router` |
| qwen-code | Implement | 25.7 | pressure 9, gap 5.7 | `/triage-lead qwen-code` |
| gemini-cli | Implement | 23.7 | pressure 8, gap 5.7 | `/triage-lead gemini-cli` |
| NeMo-Guardrails | Outer Loop | 23.4 | pressure 8, gap 7.4 | `/triage-lead NeMo-Guardrails` |
| ag-ui | Reference | 23.1 | pressure 7, gap 7.1 | `/triage-lead ag-ui` |
| awesome-claude-skills (Composio) | Reference | 23.1 | pressure 7, gap 7.1 | `/triage-lead awesome-claude-skills (Composio)` |

## P4 mechanical-skip — 0 leads

_SKIP — zero judgement._

_Fact-driven: a row leaves when the license changes. A `**Last triaged:**` stamp changes nothing here._

_(none)_

## P5 ships-inside — 5 leads

_settle the container, or SKIP "ships inside `<container>`" — never an independent lead._

_Fact-driven: a row leaves when its container is settled. A container that is itself an open lead keeps this band's size until that row is answered — a one-row band is an unsettled container, not an exhausted queue._

| Tool | Stage | Score | Why | Command |
|------|-------|-------|-----|---------|
| prisma | MCP Servers | 14.5 | ships inside `prisma/prisma` · pressure 3, gap 6.5 | `/triage-lead prisma` |
| typescript-mcp-server-generator | Skills & Plugins | 8.6 | ships inside `github/awesome-copilot` · pressure 0, gap 6.6 | `/triage-lead typescript-mcp-server-generator` |
| confluence | MCP Servers | 8.5 | ships inside `sooperset/mcp-atlassian` · pressure 0, gap 6.5 | `/triage-lead confluence` |
| jira | MCP Servers | 8.5 | ships inside `sooperset/mcp-atlassian` · pressure 0, gap 6.5 | `/triage-lead jira` |
| presentation-creator | Skills & Plugins | 6.6 | ships inside `getsentry/skills` · pressure 0, gap 6.6 | `/triage-lead presentation-creator` |

<!-- NEXT-EVALS:END -->
