## Summary

One paragraph naming: the exact changed-file set, the scope of the behavior (no more, no less), the deploy tree or external-service path if the change touches them, and the CI status on the pushed head.

Issue link: `Closes #N` when this PR fully addresses the issue (GitHub closes it on merge). `Refs #N` plus a comment on the issue itself when only partially addressed — never `Closes` for partial work.

## What changed

- Distinct behavior 1 — file(s): path(s)
- Distinct behavior 2 — file(s): path(s)

## Verification

CI on the pushed head: `<pass|fail>` — exact command and result (or `not yet run` if this PR hasn't been pushed).

## Specs & audits

- `thoughts/specs/<file>.md` — only when a spec artifact already exists for this change
- `thoughts/audits/<file>.md` — only when an audit artifact already exists for this change

## Base poisoning disclosure

If base gates are red on files outside this PR's changed set, name the base SHA and affected files here; failures naming PR-touched files are PR defects and must be fixed before push.

## Kilo verdict (Kilo-reviewed repos only)

Target: 0 CRITICAL · 0 WARNING · 0 SUGGESTION on the pushed head. Read the first verdict block, not previous rounds.
