# Evaluation: pinpoint

**Repo:** [multipletwigs/pinpoint](https://github.com/multipletwigs/pinpoint)
**Stars:** 80 | **Last updated:** 2026-12-21 | **License:** MIT
**Last verified:** 2026-12-28
**Dev loop stage:** Verify
**Layer:** Tooling

---

## What it does

Wraps a Node.js (22.15+) or Go (1.24+) process and records it call by call — arguments,
results, errors, timing and the HTTP requests it made — then prints the record in a compact
form written for an agent to read. `pinpoint run pnpm dev` records; `pinpoint list`,
`show`, `top`, `diff <a> <b>` and `find <text>` query the traces. It keeps a short block between
`<!-- BEGIN:pinpoint-agent-rules -->` markers in `AGENTS.md`/`CLAUDE.md` telling the agent to
read the trace first. Traces stay on disk, unedited source, no `go.mod` change.

## How we tested it

**Evidence:** SOURCE-ONLY

> **Source-grounded review — not run hands-on.** It wraps a running app's process; exercising it
> would mean instrumenting a real project on this host, which this unattended pass does not do.
> Findings are from the README and `docs/reference.md`, not from a recorded trace.

The mechanism is the interesting part and it is inherently runtime (you need a process actually
doing something to see the payoff), so a source read is the honest ceiling for this pass.

## What worked

- Zero-edit instrumentation: it sits in front of the command you already run (`npx usepinpoint run …`), so no source change, no config.
- The output is shaped for an agent (`pinpoint call <trace> <n>` gives full arguments/results), which is the difference from a generic profiler dump an agent has to parse.

## What didn't work or surprised us

- **Traces are unredacted.** By its own accounting they "hold whatever the app handled, secrets included", so the trace file must stay out of version control — a real footgun for an agent told to "read the trace".
- **Runtime-only reach.** Node ≥ 22.15 / Go ≥ 1.24; Python, Rust, etc. are out. It grounds an agent only where it can wrap a process.
- **Young.** Created 2026-12-13, one tag, no releases beyond it; a small maintainership.

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | + | Gives the agent real arguments/returns instead of reading code and guessing |
| Speed | + | `pinpoint top` and `diff` collapse a call tree, so the agent does not read all of it |
| Maintainability | neutral | No source edits; it wraps the run command |
| Safety | − | Unredacted traces (secrets included) must be kept out of the repo by hand |
| Cost Efficiency | + | Grounding in a short trace reduces the exploration tokens an agent spends guessing |
| Verifiability | + | A recorded call tree is evidence a change did what it claims |

## Verdict

**discovery-log — tentative read**

Runtime-grounding for coding agents is a real gap (the agent stops guessing what the request
did) and the wrap-in-front-of-your-command design is clean, but it is days old and the
unredacted-trace footgun is notable. Worth a hands-on record/diff on a small Node app before a
positive verdict. Not run here; Evidence is SOURCE-ONLY.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [pinpoint](https://github.com/multipletwigs/pinpoint) | tool | Runtime execution tracing (MIT) that wraps a Node.js/Go process and prints its call tree in agent-readable form, with `top`/`diff`/`find` | Coding agents read code and guess what a request did; want them grounded in real arguments, returns and timings from the actual run | chrome-devtools-mcp, agent-browser, logfire |
