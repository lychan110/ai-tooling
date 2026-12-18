# Evaluation: ael

**Repo:** [0xff-ai/ael](https://github.com/0xff-ai/ael)
**Stars:** 488 | **Last updated:** 2026-12-17 (pushed) | **License:** Apache-2.0
**Last verified:** 2026-12-18 (repo page and README read; not installed)
**Last triaged:** 2026-12-18  <!-- triaged: bulk -->
**Dev loop stage:** Plan / Review
**Layer:** Tooling

---

## What it does

Agentic Engineering Language (AEL) keeps a repository's architecture spec in `.ael/` as typed
KCL — components with `uses`/`forbids` dependency edges, interfaces, invariants, and the
`Decision` records behind them — and binds each component to code through file globs, tree-sitter
AST symbols, `@ael-label` sections and bound test verifiers. `ael check` re-verifies those bindings
against the syntax tree with **zero LLM calls**: an import that crosses a forbidden edge is an
error with the violated decision quoted, and the exit code is non-zero. `ael contract <file>`
prints the component owner, forbidden imports, governing decisions and verifiers for the file an
agent is about to edit; `ael setup` scans a repo and installs the drafting skills and a
ready-to-paste prompt; `ael serve` opens a workbench showing the system map beside the spec.

Built-in static-import/symbol/signature resolution covers Rust, TypeScript/JavaScript, C and Go;
Python is listed as experimental (README, read 2026-12-18).

## How we tested it

**Evidence:** REVIEW

**Source-grounded review — not run hands-on.**

Read the repository page and full README on 2026-12-18: install instructions (shell installer,
`brew install 0xff-ai/tap/ael`, `docker run ghcr.io/0xff-ai/ael`, release zip on Windows),
the Redis `ae`/`networking` worked example including the captured `ael check` output, the
spec-layer diagram, the trust model and the "Scope and limits" list. The metadata figures here
come from `repo-metadata.json` (`fetched_at` 2026-12-17), not from a fresh manual lookup.

Nothing was installed or executed: the tool is Linux/macOS-first (Windows only via a release
zip), and a hands-on run needs a repository whose `.ael/` spec has actually been drafted to be
meaningful — drafting that spec is the agent-skills part of the product, not a one-command setup.

## What worked

- The oracle is real and cheap: `ael check` is deterministic and LLM-free, so "does this rule
  still hold" is a CI question rather than a review question. That is the property `CLAUDE.md`
  prose cannot offer — a sentence in a style guide cannot fail a build.
- Rules are bound to code rather than described near it — globs, AST symbols, `@ael-label`
  sections and test verifiers — so the spec cannot silently drift while the code moves.
- The "Scope and limits" section is unusually honest about its own boundary: it does not run
  tests, does not prove prose, pins signatures but not bodies, and sees static imports only.
- Pinning is a reviewed act: `ael pin` rewrites `.ael/ael.pins`, `ael check` fails on an
  unpinned signature change, and editing `.ael/` itself makes `check` exit 3 until accepted.

## What didn't work or surprised us

- Spec edits are accept-self-declared: an agent with shell access can pass `--allow-spec-edit`,
  so the README's own answer is that enforcement lives in CI (`--strict` against the merge base)
  plus CODEOWNERS on `.ael/` and `.github/`. Without that wiring the trust model is a suggestion.
- "Anything unbound is unchecked" — an invariant with no `verified_by` binding is a sentence. The
  value of the tool therefore depends entirely on the quality of the drafted spec.
- A body-only edit passes unless covered by a label or a bound test, so the tool pins interfaces,
  not behaviour.

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | + | Boundaries and locked signatures become machine-checked facts rather than review vigilance. |
| Speed | neutral | Adds a `.ael check` step to the loop; no claim of a faster inner loop. |
| Maintainability | + | The architecture record lives beside the code and fails CI on drift. |
| Safety | neutral | Guards agent edits to architecture, not the blast radius of a command. |
| Cost Efficiency | neutral | Zero LLM calls in `ael check` — cheap per run, but the spec must be drafted once. |
| Verifiability | ++ | Deterministic, exit-coded output naming the violated decision is about as checkable as agent-repo hygiene gets. |

## Verdict

**discovery-log — tentative read**

Worth a measured run, and the run is cheap to design: check out a repo whose `AGENTS.md` already
states an architecture rule, draft `.ael/` with an agent, and compare how many planted
boundary-crossing edits `ael check` catches against the current "prose rule + human review" arm.
Not done here — this pass examined the lead, and `--strict` CI wiring plus a drafted spec are
what a hands-on run would need.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [ael](https://github.com/0xff-ai/ael) | tool | Apache-2.0 CLI (★488 at 2026-12-17) that keeps a repo's architecture spec in `.ael/` as typed KCL and binds it to code via file globs, AST symbols and `@ael-label` sections; `ael check` re-verifies boundaries, locked signatures and bound tests against the syntax tree with **zero LLM calls**, and `ael contract <file>` prints the rules a coding agent must respect before it edits | Architecture rules live in prose `CLAUDE.md`/`AGENTS.md` that cannot fail a build and drift silently; want boundaries and locked signatures that break CI the moment an agent crosses them | ratchet, zodchiy, pristine-skill, Understand-Anything |
