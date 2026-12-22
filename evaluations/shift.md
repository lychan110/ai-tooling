# Evaluation: shift

**Repo:** [chen9965/shift](https://github.com/chen9965/shift)
**Stars:** 1,391 | **Last updated:** 2026-12-20 (pushed) | **License:** MIT
**Last verified:** 2026-12-21 (repo page and README read; not installed)
**Last triaged:** 2026-12-22  <!-- triaged: bulk -->
**Dev loop stage:** Implement
**Layer:** Tooling

---

## What it does

Shift is an open-source coding-agent harness built around one bug at a time. Rather than
handing a task to a single agent and accepting whatever it reports, it runs a small team on
each task: after a scouting step, two workers attack the same fix independently in separate
git worktrees, and a third worker — which has not seen either patch — writes checks from the
requirements alone. A judge then compares the two diffs against that independently-produced
evidence and picks a winner. The README states the design goal directly: a worker grading its
own patch is circular, so the oracle is written by an agent that cannot see the candidate
code.

It ships four frontends over the same core — a CLI, an MCP server, a web UI and a desktop app
— and publishes macOS, Linux and Windows release binaries. The README requires Node.js 24+,
Git and a configured model for the CLI path.

The repository topics name `claude-code`, `codex`, `deepseek` and `git-worktree`, and the
README's own framing of `src/server/team-plan.ts` ("gives one model three parallel jobs after
scouting") is harness-agnostic: nothing in the described loop depends on a particular vendor's
agent, and the "Skill Market" section suggests the skill layer is shared across harnesses.

**Vendor benchmark, quoted as the vendor's:** the repo advertises DeepSeek V4.1 Flash resolving
48/51 tasks on the SWE-bench Pro V2 HARD-51 subset, at an average per-attempt cost the README
states as $0.38 in "OpenCode Go allowance" or $0.64 at API list prices. That figure is the
project's own and was not reproduced here.

## How we tested it

**Evidence:** REVIEW

**Source-grounded review — not run hands-on.** This is the discovery lane of an unattended
routine pass: the pass surfaces and catalogues candidates, it does not install or measure
them. Nothing below is a measured result.

What was actually done:

- `gh` is unavailable on this host, so the repo was read over the REST API: metadata
  (`/repos/chen9965/shift`) plus the raw `README.md`.
- Confirmed: MIT license, not archived, `pushed_at` 2026-12-20, 1,391 stars at read time.
- Read the README's Quickstart section, the Fast Arena / independent-oracle description, the
  MCP & Skill section and the benchmarks section.

Not verified: that the CLI actually runs on this Windows host, that the independent-test
worker genuinely cannot see the candidate patches at runtime (a code-read of `src/server/`
would answer this; the pass did not read the source), and any of the benchmark numbers.

## What worked

- The independent-oracle idea is a real and specific mechanism, not a rebrand: the third
  worker's blindness to the candidates is the whole value proposition, and it is stated as a
  design constraint rather than a feature bullet.
- Four frontends (CLI, MCP server, web, desktop) over one core means the orchestration loop is
  reusable from a script or another agent, not locked into one UI.
- MIT licensed with published release binaries across all three desktop OSes, which is more
  than most parallel-agent harnesses in the catalog offer.

## What didn't work or surprised us

- The README leads with a vendor benchmark and a cost figure denominated in an "OpenCode Go
  allowance", which is not reproducible without knowing what that allowance is; the API list
  price ($0.64) is the only comparable number and is still unverified here.
- The catalog already carries a dense parallel-worktree cluster (claude-squad, orca,
  worktrunk, sandcastle, stargate, agent-of-empires); shift's differentiator is the
  independent test author, and whether that survives real use is exactly the open question.
- Node.js 24+ is a steep floor for a young project and was not checked against this host.

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | + | The independent-oracle design targets the known failure mode of an agent grading its own work. |
| Speed | − | Two patches plus an independent test author plus a judge is several times the token spend of a single attempt per bug. |
| Maintainability | neutral | Git worktrees and a model-agnostic core are standard; four frontends over one core is more surface to keep in sync. |
| Safety | + | Worktree isolation per worker keeps competing patches from colliding in one checkout. |
| Cost Efficiency | − | The README's own cost accounting is per *attempt*, and the attempt count is the part that grows. |
| Verifiability | + | The strongest claim in the row: checks written without sight of the patch are harder to game than self-reported success. |

## Verdict

**discovery-log — tentative read**

Kept as a lead rather than SKIPped because the independent-test-author mechanism is a genuinely
different answer to a problem the catalog's other parallel harnesses do not address (they
isolate and display; shift tries to *grade*). The honest next question — can the test-author
worker be kept blind to the candidates in practice, and does that improve the merge decision
on real bugs — is answered by reading `src/server/team-plan.ts` and running one task, not by
this pass.

## Triage note

**Re-triaged 2026-12-22 by the P2 challenger band: no change.** Left at `discovery-log`.

The band lists this row as challenging `claude-squad`, but the overlap is not a redundancy.
`claude-squad` is a TUI that *manages* parallel sessions — it is a frontend for running several
agents at once (`STACK.md`: "TUI for managing parallel agent sessions (tmux + git worktrees per
task)"). shift's differentiator is the opposite half of the problem: it *grades* the output,
by having a third worker author checks it never showed the candidates. `NEXT-EVALS.md` scores
it at pressure 0, which is `triage.py` itself saying the incumbent does not cover this job. A
`SKIP — redundant with claude-squad` would be a reason nobody made, so it was not written.
Left for a hands-on eval, which is the honest home for a mechanism this specific.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [shift](https://github.com/chen9965/shift) | tool | Open-source coding-agent harness (MIT, ★1.4K) for one bug at a time — two workers patch it independently in separate git worktrees, a third writes checks from the requirements without seeing either patch, and a judge compares diffs against that evidence; ships CLI, MCP server, web and desktop frontends, with macOS/Linux/Windows releases | Agents grading their own patches is circular and one attempt per bug is slow; want competing implementations plus an independently-designed oracle before merging | claude-squad, orca, sandcastle, worktrunk, stargate |
