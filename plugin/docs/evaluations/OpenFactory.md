# Evaluation: OpenFactory

**Repo:** [AgentlyLabs/OpenFactory](https://github.com/AgentlyLabs/OpenFactory)
**Stars:** 792 | **Last updated:** 2026-12-28 | **License:** MIT
**Last verified:** 2026-12-28
**Dev loop stage:** Plan
**Layer:** Process

---

## What it does

An open "AI factory" standard plus a setup command: `npx github:AgentlyLabs/openfactory setup`
writes a `factory/` folder into the project — three roles (lead, builder, reviewer), four
workflows (feature, bug, review, upkeep), a CI job for common stacks — and leaves plain files
the repo owns. A `STANDARD.md` of nine rows (Find / Build / Check / Ship) is what the setup is
checked against; a screen (`npx github:AgentlyLabs/openfactory`) reads Git and the tasks given
to agents to show what shipped, how fast, and what waits for a human. Model- and CLI-agnostic:
per-CLI guidance pages exist for Claude Code, Codex, Gemini CLI, Grok Build and OpenCode.

## How we tested it

**Evidence:** SOURCE-ONLY

> **Source-grounded review — not run hands-on.** Running `setup` mutates the target repo's
> `factory/` tree and, for known stacks, adds a CI job; doing that to a live project to spot-check
> a fresh catalog lead is out of scope for an unattended pass. Findings below are from the README,
> `STANDARD.md` and the docs tree, not from an executed `setup`.

The completion promise is agent-mediated and cannot be checked mechanically here (unlike
`open-factory-spec`, which has a real `nv eval` runner); that gap is why this stays a lead.

## What worked

- One-command, agent-agnostic bootstrap: the same `factory/` files work under any CLI that can read files and run commands, so it is not a Claude-Code-only dependency.
- The nine-row `STANDARD.md` gives a concrete, testable checklist (instructions true, risky actions stop, a second agent reviews) instead of vague "use agents well" advice.

## What didn't work or surprised us

- **Fresh and unproven:** created 2026-12-24, four days before this review, with no releases and a `0`-tag changelog.
- **Adjacent commercial product.** The README pushes "Agently Rooms" (the same idea as a hosted app). The open part is the file standard; the polish is in the paid product.
- **Initiative-heavy setup.** The paste-with `npx` sets project files "without asking anything", which is convenient but couples setup trust to an unpinned GitHub-main `npx` target.

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | + | A stated nine-row standard makes "is the setup sound?" checkable rather than vibes-based |
| Speed | neutral | It structures roles/workflows; it does not itself make a single agent faster |
| Maintainability | + | Plain files in the repo, any CLI; nothing locked to one harness |
| Safety | + | Risky steps (money, access, delete, production) are designed to wait for a human |
| Cost Efficiency | neutral | No cost claim; runs on whatever plan the CLI already uses |
| Verifiability | + | The nine-row checklist and a numbers screen make the loop inspectable |

## Verdict

**discovery-log — tentative read**

Unproven (four days old, no releases) but the shape is exactly the gap — a harness-agnostic,
files-in-repo software-factory standard rather than another Claude-Code skill pack. Worth a
hands-on `setup` on a throwaway project before any positive verdict. Not run here; Evidence is
SOURCE-ONLY.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [OpenFactory](https://github.com/AgentlyLabs/OpenFactory) | harness | Open "AI factory" standard (MIT) — one `npx setup` writes roles, workflows and CI for build-check-review agents, checked against a nine-row `STANDARD.md` | Agent loops have no shared structure for who builds, who reviews, and what waits for a human; want a portable, CLI-agnostic factory instead of a per-harness skill pack | superpowers, gstack, ECC, hermes-conductor |
