<!-- BEGIN IMMUTABLE PR RULES - agents only, strip before publishing
PR title: state the concrete work being done in plain words and imperative mood, so it still describes the change after the issue is closed. Never use ephemeral process terms such as WIP, fix, update, follow-up, re-review, round 2, final, apply all, or as requested, and never put issue numbers, PR numbers, SHAs, or `Closes`/`Refs` tokens in the title. Example: "Add shellcheck to the graphify MCP environment".

PR body: never use artificial line breaks in prose. Write each paragraph as one continuous line and break only at paragraph boundaries, headings, bullet lines, table rows, and fenced code blocks. Do not hard-wrap prose to 80 columns, in this template or in any section you fill in.

These rules are immutable and must remain the first section of every PR template. Agents follow them and delete this entire comment block before publishing a PR body. Never publish these rules in a PR body.
END IMMUTABLE PR RULES -->

## Body rules (keep this section)

Ban everything that can drift: any value that can change as the code, the CI, or the PR itself changes - logs, line numbers, SHAs, run IDs, timestamps, statuses, PR states - stays out of this body. Record only stable facts and point at things by name (file, section, issue or PR number). No data dumps: never paste logs, tool output, transcripts, or JSON blobs into the body; state in prose what they showed and why it matters.

## Summary

One paragraph, kept meaningful across review rounds: what this PR changes semantically, why the change exists, and how it achieves it - meaning in prose, not a file inventory. Name the deploy tree or external-service path if the change touches one.

Issue link: `Closes #<n>` when this PR fully addresses the issue, otherwise `Refs #<n>` plus a comment on the issue naming what remains. Commits use `Refs` only - closing keywords belong here in the PR body.

## What changed

One bullet per distinct behavior, with file paths (no line numbers - the body rules above apply).

## Graphify (related issues and PRs)

Before publishing, check the graph: run `triage_prs` (or `list_prs`) and `get_pr_impact`, then summarize in 1-3 prose lines - which open PRs overlap this change (by number and title only), which graph areas or communities the change touches (blast radius), and the verdict: no overlap, stacks behind #<n>, or conflicts. If nothing overlaps, say that and cite what triage returned. Never paste raw tool output.

## Specs & audits (only if an artifact already exists - never create one to fill this)

Name the existing spec/audit file(s) under thoughts/specs/ or thoughts/audits/. If none exist, write "none". Carry any decision or constraint this change touches in docs/agents/ (the repo wiki).

## Publication gate (fill only if the base is red)

If the base CI is red for files this PR does not touch, name the affected areas and say it predates the branch; otherwise "n/a".
