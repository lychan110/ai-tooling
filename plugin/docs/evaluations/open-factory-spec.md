# Evaluation: open-factory-spec

**Repo:** [warpdotdev/open-factory-spec](https://github.com/warpdotdev/open-factory-spec)
**Stars:** 1,741 | **Last updated:** 2026-12-18 (pushed) | **License:** MIT
**Last verified:** 2026-12-21 (repo page and README read; not run)
**Last triaged:** 2026-12-22  <!-- triaged: bulk -->
**Dev loop stage:** Plan
**Layer:** Process

---

## What it does

Open Factory Spec is a specification, not an installer: it defines a file format for describing
a "software factory" — the coordinated system of agents, workflows, triggers, execution
environments, governance controls and evaluation loops a team uses to build software — as
version-controlled Markdown and YAML.

The shape it specifies is a directory tree rooted at a required `factory.yaml`, which carries
repository defaults, governance and an optional blueprint. Around it sit `stages/<name>.md`
(stage prompts), `workers/<name>/worker.md` (agent definitions, one of which is the `foreman`
orchestrator, with optional worker-scoped `skills/`), `automations/<name>/automation.md`
(event, webhook or cron triggers), `runners/<name>.yaml` (Linux/macOS/Windows sandboxes),
`webhooks/<name>.yaml`, shared `skills/` (SKILL.md), `scorers/<slug>/scorer.md`
(LLM-as-a-judge evaluators) and `benchmarks/<suite-slug>/` with `suite.yaml` plus tasks pinned
to exact Git commit SHAs. Optional `imports/<alias>.yaml` files pull shared components from
other Git repositories.

The stated intent is to move from per-contributor agent configuration on each machine to one
shared definition a team can build, measure and improve together. The spec's `benchmarks/`
section is the part with teeth: comparing two factory configurations means replaying the same
pinned tasks, which is the kind of claim that is checkable rather than rhetorical.

It is published by Warp (`warpdotdev`); whether any implementation consumes the spec yet is
not established by the README excerpt this pass read.

## How we tested it

**Evidence:** SOURCE-ONLY

**Not run hands-on, and nothing to run.** This is a specification document: it defines a
file format and does not ship a CLI, server or installer of its own. The discovery lane read
the metadata and the README's structure section over the REST API (`gh` is unavailable on this
host) and stopped there; nothing was validated against a real `factory.yaml`.

Not verified: that the schema in the README is complete or stable, that a validator exists,
and whether any runner implements it. A follow-up that matters would be reading the repo for a
JSON Schema or `validate` command — none was seen or excluded in the section read.

## What worked

- The benchmark tree (tasks pinned to commit SHAs, `scorers/` for LLM-as-judge) is the piece
  most agent-configuration specs leave out, and it is what would let a team A/B one factory
  configuration against another.
- Markdown + YAML with Git-based `imports/` keeps the definition reviewable in a normal PR —
  no bespoke tooling required to read or diff it.
- MIT licensed and vendor-published with a recent push date; low commitment to adopt as a
  format even if the runner ecosystem never arrives.

## What didn't work or surprised us

- A spec without a reference implementation is a paper contract: its value depends on
  someone else building a runner, and the README excerpt read did not name one.
- The catalog's software-factory neighbours (software-factory-plugin, software-factory-harness,
  factory (addyosmani)) are runnable artefacts; this row is the format they would converge on,
  or not. Overlap is real, but the kind of thing each row is differs.
- 1.7K stars on a nine-day-old spec repo is attention, not adoption — the same trap the
  catalog notes for several promotion-driven harness rows.

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | neutral | Defines structure and evaluation hooks; correct behaviour still depends on whatever runner reads the spec. |
| Speed | neutral | No execution surface of its own. |
| Maintainability | + | One version-controlled definition replaces per-machine agent config, and the format is plain Markdown/YAML. |
| Safety | + | Governance controls, named runners and scorers are first-class in the schema rather than bolted on. |
| Cost Efficiency | neutral | `scorers/` and replayable benchmarks make cost comparison possible but do not reduce it themselves. |
| Verifiability | + | Commit-pinned benchmark tasks plus scorer definitions is the most checkable shape an agent-config spec can take. |

## Verdict

**discovery-log — tentative read**

A lead worth keeping because it is the only catalog row that describes the *format* for a
software factory rather than one implementation of one. It stays a lead rather than something
stronger on the same rule the rest of this repo follows: a spec was read, not exercised, and
the open question — does a runner exist and does anyone's factory validate against this — is
answered by the repo's own tooling, not by this pass.

## Triage note

**Re-triaged 2026-12-22 by the P3 backlog band: no change.** Left at `discovery-log`.

P3's disposition is "leave; stamp only", and there is no incumbent to test for redundancy:
this row is a *format* specification (`factory.yaml` plus a tree of worker, scorer and
benchmark definitions), while its three named overlaps — `software-factory-plugin`,
`software-factory-harness`, `factory (addyosmani)` — are runnable artefacts. A spec is not
redundant with an implementation of a different spec. Stamped so the next pass skips it; the
open question that would change its band (does any runner actually validate against this?)
needs someone to read the repo's tooling, not another unattended pass.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [open-factory-spec](https://github.com/warpdotdev/open-factory-spec) | reference | Open, declarative specification (MIT, ★1.7K) for a "software factory" as version-controlled Markdown + YAML — `factory.yaml` roots a tree of worker definitions, stage prompts, skills, runners, scorers and replayable benchmarks, so a team's agent setup is one reviewable definition rather than per-machine configuration | Every contributor configures their own agent locally, so a team cannot review, measure or improve agent output together; want the whole agent system described in files the repo can carry | software-factory-plugin, software-factory-harness, factory (addyosmani), hermes-conductor |
