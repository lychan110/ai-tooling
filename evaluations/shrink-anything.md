# Evaluation: shrink-anything

**Repo:** [EL4CTEO/shrink-anything](https://github.com/EL4CTEO/shrink-anything)
**Stars:** 628 | **Last updated:** 2026-12-08 (pushed) | **License:** MIT
**Last verified:** 2026-12-16
**Last triaged:** 2026-12-16  <!-- triaged: bulk -->
**Dev loop stage:** Implement
**Layer:** Tooling

---

## What it does

`shrink-anything` finds dead code, files, dependencies and assets, deletes them, and runs
**your own test command** after every cut — keeping each cut only if that check still exits 0
*and* at least as many tests run as before. It is the "the repo's own tests decide what is
safe to cut" posture rather than a static analyser's opinion. A cut that breaks the check is
put back; `undo` restores byte for byte.

Distribution is broad for a young tool: `npm i -g @el4cteo/shrink-anything` or
`cargo install shrink-anything`, plus a Claude Code / Codex plugin marketplace
(`.agents/plugins/marketplace.json`) and a built-in MCP server exposing `shrink_scan`,
`shrink_cut`, `shrink_task`, `shrink_verify`, `shrink_undo`, `shrink_report`, `shrink_weigh`
and `shrink_status`.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the
repository README pulled 2026-12-16, plus `repo-metadata.json` (fetched 2026-12-14, which
records ★628, MIT, `pushed_at` 2026-12-08, `archived: false`). That is enough to place the
lead and describe its design honestly; it does **not** support any positive verdict, and this
evaluation offers none.

## What worked (as documented)

- **The safety oracle is the repo's own suite, not a linter.** A cut survives only if the
  test command exits 0 with no fewer tests than before, and a check that already fails is
  refused outright — so the tool declines to operate on a red tree instead of guessing.
- **Failing cuts are bisected, not abandoned.** Cuts go in batches and a failing batch is
  split until the single breaking cut is identified and reverted.
- **Edits pass through the language's own parser first** (Python, Node, Ruby, PHP, Lua,
  Bash) before the check runs — a real guard against the tool emitting syntactically broken
  code it then declares "safe" because the test runner crashed.
- **Deliberately conservative where it cannot prove a cut.** Public methods, library
  exports, framework-registered classes and convention-loaded files are escalated to an
  agent (`task`) or require `--aggressive`; names mentioned only in a doc are kept and listed
  with the doc as the reason. The README states the tradeoff plainly: it counts names rather
  than building a call graph, so it can miss dead code but never invent it.
- **Reversibility is a first-class command** (`undo`, `--all`, `--force`), which is the right
  posture for an unattended delete-and-test loop.

## What didn't work or surprised us

- **The headline savings are self-reported on planted demos.** The "−45% / −39% / −38% /
  −56%" table and the "46% fewer tokens" figure come from the project's own `examples/`
  projects with dead code deliberately planted. That is a reasonable demonstration but not
  evidence about a real codebase; treat the numbers as illustrative until measured here.
- **"No tests means a scan, not a cut you should trust"** — the tool is only as good as the
  suite you point it at. On a repo with thin coverage its oracle is thin too, and the failure
  mode is silent: cuts pass because nothing catches them.
- **Name-counting rather than a call graph** is the documented design, and it is why the tool
  is safe; it also means echo/dynamic-dispatch-heavy code will under-report rather than
  over-report. Correct direction for a destructive tool, but a real coverage limit.
- **Not hands-on tested.** No install, no cut run against a real repo, no verification that
  `undo` truly restores byte for byte, and no check that the MCP server's eight tools match
  the CLI's behaviour.

## Triage note

P3 backlog this pass: `Overlaps with` cites `skylos`, `deadeye-cc` and `skillex-cli`, and
**none of the three is a `STACK.md` pick** — `skylos` is CONDITIONAL in COMPARISON but not in
the stack, so there is no incumbent to write `redundant with <incumbent>` against and P2's
disposition is unavailable. Left at `discovery-log`.

That is not a stall: this is a genuinely differentiated entry. Its differentiator from
`skylos` and `deadeye-cc` is the oracle — neither of those deletes-and-runs-your-suite with
bisect-and-put-back and byte-for-byte undo. It is also small (★628, first pushed recently) and
self-reported on savings, which is exactly the combination that argues for a measured run
rather than an unattended verdict: install it on a throwaway repo with planted dead code,
confirm the −% claims and the `undo` guarantee, then write a real verdict.

_Triaged 2026-12-16 by the P3 backlog band._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with | Ships inside |
|------|------|-----------|-------------------|---------------|--------------|
| [shrink-anything](https://github.com/EL4CTEO/shrink-anything) | tool | npm/Cargo CLI (MIT, ★628 at 2026-12-08) that finds dead code, files, dependencies and assets, deletes them, and runs *your own* tests after every cut — keeping each cut only if the check still exits 0 with no fewer tests; `undo` reverses byte for byte | Agents re-read code nobody uses; want the dead weight removed with the repo's own tests — not a static analyser — deciding what is safe to cut | skylos, deadeye-cc, skillex-cli |  |
