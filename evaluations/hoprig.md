# Evaluation: hoprig

**Repo:** [allswebtech/hoprig](https://github.com/allswebtech/hoprig)
**Stars:** 371 | **Last updated:** 2026-12-07 | **License:** Apache-2.0
**Last verified:** 2026-12-07
**Last triaged:** 2026-12-15  <!-- triaged: bulk -->
**Dev loop stage:** Implement
**Layer:** Tooling

---

## What it does

Hoprig is a self-hosted "dev environment plus dashboard" for coding agents. One installer line sets up a computer for Claude Code and OpenCode and opens a browser tab already signed in. From then on every session it knows about lands on one page — reachable from a phone — and a session that hits a provider's usage limit can continue on another provider or account. Rules, skills and a per-project AI memory are kept in git so one command restores the same setup on the next machine. It uses the Claude plan or API key you already have; the project describes itself as free and open source and runs on your own computers.

## How we tested it

**Source-grounded review — not run hands-on.**

**Evidence:** SOURCE-ONLY

Not installed. The documented install paths are `irm .../install.ps1 | iex` on Windows and `curl -fsSL .../install.sh | sh` (or `wget -qO- ... | sh`) on macOS and Linux — all three pipe a remote script straight into a shell, and this review pass would not run that on the host it is recorded on. What was checked instead: the repository metadata (Apache-2.0 declared, active push 2026-12-07, ~3 weeks old), the Apache-2.0 `LICENSE` read at HEAD, and the README's feature list and install commands. The provisioning, phone dashboard, provider-failover and git-backed memory claims are the maintainer's and were not exercised. Note also that the README's own Windows install is PowerShell-first, which needs a separate check before this host's bash tooling can drive it.

## What worked

- The problem is concrete and recurring: a new machine takes hours to make agent-ready, sessions scattered across machines are invisible, and a run stops dead at a usage limit. One tool addressing all three is a real proposition.
- Keeping rules, skills and per-project memory in git is the right storage choice for reproducibility, and it lands the setup on `main` rather than in an opaque local config.
- MIT-market peers exist for the dashboard half (`orca`, `agent-of-empires`), which makes the rest of the row comparable rather than unique.

## What didn't work or surprised us

- Every install route is remote-script-to-shell with no checksum or signature step, which is the single biggest adoption risk for a tool that also provisions the machine.
- At ~3 weeks and ★371 the usage record is thin; "moves it to another provider at a usage limit" depends on the other provider's terms and was not verified.

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | neutral | Not run; provisioning correctness is unverified. |
| Speed | + | Setup time is the headline claim: one command versus a hand-built environment. Unmeasured here. |
| Maintainability | neutral | Young single-owner project; the git-backed rules/skills story helps the project's own upkeep. |
| Safety | − | Install is `curl \| sh` / `irm \| iex` with no verification step, on a tool that changes the host. |
| Cost Efficiency | + | Claims to reuse an existing Claude plan/key and fail over rather than pay for a second subscription; unverified. |
| Verifiability | neutral | The dashboard makes sessions visible, but provisioning has no audit trail of its own. |

## Verdict

**discovery-log — tentative read**

A well-aimed answer to dev-environment drift and usage-limit stalls, but the only install routes pipe an unverified remote script into a shell and the project is three weeks old. Needs a hands-on install on a throwaway machine before it can carry anything above a lead.

**Re-triaged 2026-12-15 by the P3 backlog band:** no change — left at `discovery-log`. The
review above stands: the unverified `curl | sh` install route on a host-modifying tool is
still the blocking signal, and nothing was run. P3's rule is stamp-only, so this pass
records the examination without re-adjudicating the verdict.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [hoprig](https://github.com/allswebtech/hoprig) | tool | One-command setup for a machine plus a session dashboard (Apache-2.0, ★371) for Claude Code and OpenCode — provisions the computer, puts every session on one page reachable from a phone, and moves a session to another provider or account when one hits its usage limit; keeps rules, skills and per-project memory in git so one command restores them on the next machine | Starting on a new machine means hours of setup, sessions across machines are invisible from anywhere else, and a run stops dead at a usage limit; want the dev environment reproducible and steered from one dashboard | orca, agent-of-empires, HolyClaude, Nimbalyst |
