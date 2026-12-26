type(scope): concise subject line (what changed, imperative mood)

Body: why this change, the behavior it affects, and verification evidence
(exact command and result, or `not yet run`). One blank line separates
subject from body. Wrap at 72 characters.

Footer: `Closes #N` when this commit fully addresses the issue.
`Refs #N` when only partially addressed — never `Closes` for partial work.

Rules:
- No ephemeral labels, no task codes, no unexplained acronyms.
- Atomic: one durable behavior per commit.
- If base gates are red on files outside this commit, disclose the base
  SHA and affected files here; failures naming files you touched are defects.
