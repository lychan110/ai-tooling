# Evaluation: nanolize

**Repo:** [NVlabs/nanolize](https://github.com/NVlabs/nanolize)
**Stars:** 787 | **Last updated:** 2026-12-10 (pushed) | **License:** Apache-2.0
**Last verified:** 2026-12-12
**Last triaged:** 2026-12-12  <!-- triaged: bulk -->
**Dev loop stage:** Plan
**Layer:** Tooling

---

## What it does

NVlabs CLI/plugin (Apache-2.0) that rewrites a whole repository into a smaller "nano"
version — half the tokens with selected behaviour preserved — run by the coding agent you
already use, via Claude Code/Codex/Antigravity plugins or a bundled MCP server.

Mechanically: you install the `nanolize` runtime (`uv tool install …` or `pipx`), register
the plugin with your agent (`claude plugin install nanolize@nanolize`, `codex plugin add …`,
or start `nanolize serve` as an MCP server), then point the agent at a repo. A local page
opens where you pick the capabilities to keep; the *agent* performs the rewrite. Runs are
confined to a `nanolize-runs/` directory on separate branches — per the README, "runs never
touch your checkout or branch."

This is a **one-time structural shrink of a codebase**, not an index or a retrieval layer:
the artifact is a smaller checked-in repo, not a service answering per-query. That is the
distinction that matters against `serena`, which this row's score pairs it with.

## How we tested it

**Evidence:** SOURCE-ONLY

**Source-grounded review — not run hands-on.** This is an unattended triage pass: it read
the repo's README, its published benchmark table and its install commands, and did not
execute a rewrite. A real verdict needs an end-to-end run on a throwaway repo with a
measured token delta and a preserved-behaviour check; that is a `P0`-style measured
evaluation, not an eliminate-only disposition.

The vendor's own published figures (quoted as the vendor's, not as measured here): 23
published nano repositories, token reduction averaging −45.3% on 9 full-repo Python
benchmarks and −58.8% on 14 multi-language repos, with 1,318/1,318 frozen behaviour checks
passing across all 23. Every install command above was read from the README and resolves
to the documented GitHub source; none was executed.

## Test design

Not a `MEASURED` eval. The protocol a real evaluation would use:

- **Task/corpus:** a throwaway repo with a frozen test suite (the README's own benchmarks are Python-focused).
- **Baseline:** the original repo's token count and test pass-rate.
- **Metric:** token delta excluding tests/non-code, plus behaviour checks passing / passing-on-original.
- **Reproduce:** `/nanolize:nanolize path/to/repo` with a pinned scope, then diff tokens and run the suite.

## What worked

- The safety posture is unusually explicit: work stays in `nanolize-runs/` on separate branches, no merges or uploads unless requested, and `nanolize stop` cleans up background processes.
- The vendor publishes its benchmarks repo-by-repo with per-repo check counts, which is the shape that makes a claim checkable rather than a single headline number.
- Runs on the coding agent you already have, so there is no second model or key to provision; the MCP-server path means a non-plugin client can use it too.

## What didn't work or surprised us

- It requires Python 3.11+, Git, and a **logged-in coding agent**; the Claude Code and Gemini runners also need `bwrap` (bubblewrap), which is a heavier prerequisite than a plain CLI.
- "Preserve all (selected) behaviours" is the crux: the value is bounded by your choice of scope, and a wrong scope drop deletes behaviour silently. That judgement is the eval's real subject and nothing here measured it.
- Its cost story is a *one-time* rewrite, not an ongoing saving — you pay agent tokens up front for the shrink, and the README does not state that up-front cost.

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | neutral | Behaviour is preserved only within the scope you select; vendor reports 1,318/1,318 checks, not reproduced here. |
| Speed | neutral | Reduces tokens per read/edit/run afterwards, at the cost of a one-off rewrite run. |
| Maintainability | + | A structurally smaller repo is cheaper to read and edit for every later agent turn. |
| Safety | + | Runs isolated to `nanolize-runs/` branches, no auto-merge or upload (README). |
| Cost Efficiency | + | Vendor-measured −45% to −59% token reduction on its benchmarks; unverified here. |
| Verifiability | + | Frozen-behaviour-check model with per-repo published counts makes its claim checkable. |

## Verdict

**discovery-log — tentative read**

Not run hands-on, so this carries no verdict word. It is **not** redundant with `serena`:
serena is an LSP symbol-retrieval MCP server that answers per query, while nanolize is a
one-time rewrite that produces a smaller repo — different artifact, complementary rather
than competing. No `Ships inside` container. It stays a lead, stamped so the `P2` band
moves on to the next un-examined row; a runner or human can promote it by running the
rewrite on a throwaway repo and measuring the token delta and check pass-rate.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [nanolize](https://github.com/NVlabs/nanolize) | tool | NVlabs CLI/plugin (Apache-2.0) that rewrites a whole repository into a smaller "nano" version — half the tokens with selected behaviour preserved — run by the coding agent you already use, via Claude Code/Codex/Antigravity plugins or a bundled MCP server | Codebases bloat as agents write more of them, and every read/edit/run costs tokens forever; want a one-time structural shrink instead of a per-query index | code-context-engine, neuromesh, repomix, serena |
