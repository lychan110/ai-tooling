# Evaluation: cospan

**Repo:** [keli-wen/cospan](https://github.com/keli-wen/cospan)
**Stars:** 160 | **Last updated:** 2026-12-03 (pushed) | **License:** MIT
**Last verified:** 2026-12-04
**Last triaged:** 2026-12-04  <!-- triaged: bulk -->
**Dev loop stage:** Implement
**Layer:** Tooling (cross-harness delegation adapters)

---

## What it does

Cross-harness async delegation: one adapter dispatches a peer `Model × Harness` unit (Antigravity, Codex, Claude Code, DeepSeek Harness, Grok) from the host's prompt, waits non-blockingly, and collects the report or resumes the same native session.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: repo metadata (via `repo-metadata.json`, fetched 2026-12-03) plus the CATALOG "Overlaps with" cell. A hands-on eval has not happened yet, which is exactly why the row stays at discovery-log.

## Verdict

**discovery-log — tentative read** — new row from the 2026-12-03 discovery pass; first examined by the 2026-12-04 triage pass.

## Triage note

P2 challenger: the row cites STACK pick `claude-squad` in Overlaps with, so "redundant with `claude-squad`" was the verdict to weigh. It does not apply: claude-squad (STACK, RUN) is a TUI for a human managing parallel interactive agent sessions in tmux + git worktrees; cospan is the delegation primitive itself — a host agent dispatches a subtask to a peer `Model × Harness` unit, waits non-blockingly, and collects the report or resumes that native session. Session management for a human operator and headless cross-harness delegation are different jobs, and the same gap separates it from orca, agent-of-empires and hermes-conductor. Differentiated, active (pushed 2026-12-03, ★160), MIT — deserves a real hands-on eval. Left at discovery-log.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with | Ships inside |
|------|------|-----------|-------------------|---------------|--------------|
| [cospan](https://github.com/keli-wen/cospan) | tool | Cross-harness async delegation (MIT) — one adapter dispatches a peer `Model × Harness` unit (Antigravity, Codex, Claude Code, DeepSeek Harness, Grok) from the host's prompt, waits non-blockingly, and collects the report or resumes the same native session | Combining frontier models means hand-bridging harnesses with copy-pasted handoff prompts that block the host context; want agents to delegate to peer harnesses asynchronously and pull status only when needed | claude-squad, orca, agent-of-empires, hermes-conductor |  |
