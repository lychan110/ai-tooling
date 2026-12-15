# Evaluation: towa

**Repo:** [gfx-labs/towa](https://github.com/gfx-labs/towa)
**Stars:** 4 | **Last updated:** 2026-12-07 | **License:** Apache-2.0
**Last verified:** 2026-12-07
**Last triaged:** 2026-12-15  <!-- triaged: bulk -->
**Dev loop stage:** Implement
**Layer:** Infrastructure

---

## What it does

`towa` is a coding-agent harness written in Go whose interface is the Agent Client Protocol (ACP) and nothing else. It ships no UI: every turn is spoken over ACP on stdio, a unix socket, or TCP with mTLS, and the README points desktop users at a separate ACP-native client (`gfx-labs/wist`). One process can serve many connections and is built so an idle session wakes no goroutine — the stated workload is a swarm of short sessions, e.g. one session per sandbox. It brings no tools of its own; the model runs `bash`, `rg` and `find` from the `PATH` the binary was started with. Configuration is per-run (env, CLI flags, or a file), on the assumption that a caller — another LLM, a scheduler, a program — sets it up each time.

## How we tested it

**Source-grounded review — not run hands-on.**

**Evidence:** SOURCE-ONLY

Not installed or executed. The repo was created 2026-11-11 and had ★4 at review time, so it is an early lead with no usage record to lean on. What was checked: the README install paths (nix flake, `go install ...@latest` on Go 1.27.3, and a static-binary release with a published `checksums.txt`), the Apache-2.0 `LICENSE` read at HEAD, and the repository metadata (Go, active push on 2026-12-07). The claims about idle-goroutine cost, swarm behaviour and mTLS are the maintainer's, not measured here. A real test needs a provider key plus an ACP client, and either a nix or Go toolchain on this host — none of which the review pass had.

## What worked

- The install surface is unusually honest: three documented routes, a pinned Go version, and a release checksum file rather than a bare `curl | sh`.
- "No built-in UI, one static binary, ACP only" is a coherent design with a real problem behind it — driving agents from scripts and schedulers without a terminal emulator in the loop.

## What didn't work or surprised us

- At ★4 and a few weeks old, there is no evidence yet that anyone runs it in the workload it targets. Treat the swarm/memory claims as unverified.
- The single-maintainer, nix-first shape makes it awkward for a Windows host like this one; the release binaries are linux and darwin only.

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | neutral | Not exercised; no oracle was built. |
| Speed | neutral | The low-memory / idle-cheap claim is the maintainer's, unmeasured here. |
| Maintainability | − | Very young, one owner, pre-1.0 release tags only. |
| Safety | neutral | mTLS and per-run config are promising; no audit of the tool surface (`bash`/`rg`/`find` from `PATH`) was done. |
| Cost Efficiency | neutral | No token or cost data exists yet. |
| Verifiability | + | Headless ACP plus a checksummed static binary makes a run reproducible and inspectable, which is more than most harnesses offer. |

## Verdict

**discovery-log — tentative read**

A clean idea — an ACP-only, no-UI harness built for many sandboxed sessions — documented well enough to install from three routes, but too new and too lightly used to say anything about how it behaves. Worth a hands-on run once an ACP client is in reach.

**Re-triaged 2026-12-15 by the P3 backlog band:** no change — left at `discovery-log`. The
review above stands (three documented install routes, thin usage record, no hands-on run).
P3's rule is stamp-only, so this pass records the examination without re-adjudicating.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [towa](https://github.com/gfx-labs/towa) | harness | ACP-first agent harness in Go (Apache-2.0, ★4) — one static binary with no built-in UI at all: every turn is spoken over the Agent Client Protocol (stdio, unix socket or TCP with mTLS), one process serves many idle-cheap sessions, brings no tools of its own and runs `bash`/`rg`/`find` from `PATH`; designed for sandbox swarms and orchestrated multi-turn runs | Running many short agent sessions per host or per sandbox leaves idle processes and a heavyweight UI; want a headless, configurable-per-run harness that only speaks ACP so a caller — another agent, scheduler or script — drives it | FreeHand, pi, mare (ext.) |
