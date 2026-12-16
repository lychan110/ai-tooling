# Evaluation: SeniorMode

**Repo:** [EnesKeremAYDIN/SeniorMode](https://github.com/EnesKeremAYDIN/SeniorMode)
**Stars:** 218 | **Last updated:** 2026-11-30 (pushed) | **License:** MIT (code) · CC BY 4.0 (decision library)
**Last verified:** 2026-12-16
**Last triaged:** 2026-12-16  <!-- triaged: bulk -->
**Dev loop stage:** Implement
**Layer:** Process

---

## What it does

SeniorMode is a **knowledge pack plus a lookup surface** for coding agents: 107 engineering
decisions across 13 categories, plus 16 engineering standards, addressed locally while the
agent works. Its pitch is the gap between code that runs and code that holds up — the README
slogan is "Working code is not enough. Your AI can code. Now make it engineer."

Its own worked example is the clearest statement of the intent: the request "add shuffle to my
music app" is shown answered three ways — `Random sort` (3 adjacent repeats), Fisher–Yates
(1), and an artist-aware shuffle (0) — to argue that a decision library changes *which*
approach the agent picks, not just how tidily it writes it.

Distribution is a skill install across five hosts (Codex, Claude Code, Cursor, Gemini CLI,
OpenCode) via the Vercel skills installer or a manual copy of `skills/seniormode`, plus an
optional local CLI (`node bin/seniormode.js`) and an MCP server for standards and workflows.
The split licence is deliberate: code and skill workflows under MIT, the engineering decision
library and generated catalog pages under CC BY 4.0.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the
repository README pulled 2026-12-16 (install paths, decision/standard counts, the shuffle
worked example, the CLI/MCP surface, the security statement) plus `repo-metadata.json`
(fetched 2026-12-14, which records ★218, `license_spdx: MIT`, `pushed_at` 2026-11-30,
`archived: false`). That is enough to place the lead; it does **not** support a positive
verdict, and this evaluation offers none.

## What worked (as documented)

- **The counts are stated and specific** — 107 decisions, 13 categories, 16 standards, 5
  agents — rather than gestured at, which makes the claim checkable by anyone who opens
  `skills/seniormode`.
- **It addresses a real failure mode.** "Code that runs but ignores failure modes, boundaries
  and trade-offs" is the gap a linter cannot close, and a decision library is a plausible
  place to close it — the shuffle example is a fair illustration of the difference.
- **Local-first and no telemetry.** The README states the CLI and MCP server send no
  SeniorMode telemetry and that it runs without an API key; only the host agent's own data
  settings apply. Correct posture for a thing that injects into every session.
- **Install hygiene is unusually careful.** The managed CLI records what it owns and refuses to
  update or remove files it did not install or that have been edited; the "install with AI"
  prompt explicitly asks the agent to check the target, preserve settings and existing edits,
  and ask before overwriting. That is more care than most skill packs take with `~/.claude/`.
- **Breadth with a downstream escape hatch** — the bundled records work without the MCP server,
  so the skill is not hostage to an extra process.

## What didn't work or surprised us

- **A `benchmarks/` directory exists but no benchmark is claimed in the README.** The README
  argues quality from worked examples, not measurement. Whether the library actually improves
  agent output is the open question and it is not answered by the repo's own framing.
- **The decision library is editorial, not empirical.** 107 decisions sourced from one author's
  engineering judgment is a claim about taste as much as correctness; the CC BY 4.0 split
  license acknowledges the content is the product. Quality of curation is unverified here.
- **Dual licensing complicates reuse.** MIT for code, CC BY 4.0 for content — fine for use,
  worth knowing before vendoring the records into anything.
- **Small footprint so far** (★218, one maintainer, last push 2026-11-30). Not a criticism of
  the design, but it is a young, single-maintainer artifact being injected into every session.
- **Not hands-on tested.** No install, no observation of whether an agent actually selects the
  skill unprompted (the README itself notes automatic discovery "depends on your agent"), and
  no comparison of output quality with and without the pack.

## Triage note

P3 backlog this pass: `Overlaps with` cites `open-steps`, `humanizer` and `wondelai/skills`,
and **none of the three is a `STACK.md` pick** (`wondelai/skills` is SKIP, `open-steps` and
`humanizer` are themselves undisposed `discovery-log` leads), so there is no incumbent to write
`redundant with <incumbent>` against and P2's disposition is unavailable. Left at
`discovery-log`.

Worth a measured run rather than a bulk disposition: the honest question — does a curated
decision library change what the agent builds, or just how it narrates — is answerable with an
A/B on one real task (same prompt with and without the skill, judge the diff), and nothing in
this repo has asked it yet.

_Triaged 2026-12-16 by the P3 backlog band._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with | Ships inside |
|------|------|-----------|-------------------|---------------|--------------|
| [SeniorMode](https://github.com/EnesKeremAYDIN/SeniorMode) | skill | MIT knowledge pack for coding agents — 107 engineering decisions across 13 categories plus 16 standards, installed for Claude Code/Codex/Gemini CLI/Cursor/Copilot and applied locally while the agent works | Agents write code that runs but ignores failure modes, boundaries and trade-offs; want real engineering judgment in the loop instead of another linter | open-steps, humanizer, wondelai/skills |  |
