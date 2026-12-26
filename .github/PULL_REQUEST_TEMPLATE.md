## Summary

One paragraph: the changed-file set, the scope of the behavior (no more, no
less), and the deploy tree or external-service path if the change touches one.

Issue link: `Closes #<n>` when this PR fully addresses the issue, otherwise
`Refs #<n>` plus a comment on the issue naming what remains. Commits use `Refs`
only - closing keywords belong here in the PR body.

## What changed

One bullet per distinct behavior, with file paths.

## Verification (PR checks on the pushed head - read each, do not infer)

- CI: <pass|fail> (or "not yet run") - exact command and short verbatim result
- commit-lint (if this repo runs a subject gate): <pass|fail>
- Kilo review: 0 CRITICAL, 0 WARNING, 0 SUGGESTION on the pushed head

## Specs & audits (only if an artifact already exists - never create one to fill this)

Name the existing spec/audit file(s) - e.g. docs/specs/ or thoughts/specs/,
whichever this repo uses. If none exist, write "none".

## Base gates (fill only if the base is red)

If the base CI is red for files this PR does not touch, name the base SHA and
affected files and say it predates the branch. Otherwise "n/a".
