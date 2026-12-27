# Issue labels

One convention for every issue in this repo. Before touching an issue, obtain sign-off from its owner or a maintainer. Apply this convention during triage; never invent a near-duplicate.

**Shape:** exactly one `kind` · exactly one `P0`-`P3` · zero or more app labels · at most one area label · at most two domain labels. All labels are bare names: no `x:y` prefixes.

- **kind** (one): `bug` · `enhancement` · `refactor` · `docs` · `test` · `tech-debt` · `tracker` · `investigation` · `design`
- **priority** (one): `P0` production broken or the core operator path unusable · `P1` a shipped feature is broken or blocking real usage · `P2` normal planned work — correctness defects, a11y / CI / test-signal gaps, scoped migrations · `P3` polish, design and UX backlog, housekeeping
- **app** (zero or more; every app the work touches): `chimera` · `brain-bound` · `rolodex` · `rsvp` · `cost-radar` · `research-prism` · `webapp-shared`
- **area** (at most one): `bridge` · `web` · `ui` · `kanban`
- **domain** (at most two): `frontend` · `backend` · `ux` · `mobile` · `fleet` · `ci` · `tooling` · `integration` · `gitbutler` · `shadcn` · `deploy` · `typescript`
- **workflow** (optional, at most one): `backlog` accepted but unscheduled · `waiting` blocked on an external dependency or decision · `follow-up` deferred out of another issue · `fix-it` mechanical or routine, safe to route to an automated worker
- **triage-state** (temporary; removed when resolved): `needs-details` missing information required for routing · `needs-decision` human choice required before action

Rules:

- A `tracker` keeps its body as the index of its children and carries the priority of the most urgent work it tracks.
- `investigation` produces a decision, not code — never add `fix-it` to one.
- Never add `fix-it` to work an agent or human already owns; it dispatches a worker and creates duplicate ownership.
- Converge, do not accumulate: merge a new meaning into the existing label rather than adding a synonym (`feature`→`enhancement`, `documentation`→`docs`, `e2e`/`testing`→`test`). Each label's own description states its meaning — update the descriptions when the convention changes.
- Every label is a bare name: never create `x:y` variants (`domain:backend`, `priority:P2`, `workflow:follow-up`).
