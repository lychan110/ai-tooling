# Evaluation: SakanaCode

**Repo:** [SakanaAI/SakanaCode](https://github.com/SakanaAI/SakanaCode)
**Stars:** 266 | **Last updated:** 2026-12-17 (pushed) | **License:** Apache-2.0
**Last verified:** 2026-12-18 (repo page, README and installers read; not installed)
**Last triaged:** 2026-12-18  <!-- triaged: bulk -->
**Dev loop stage:** Implement
**Layer:** Tooling

---

## What it does

Sakana Code is an open-source coding agent from Sakana AI K.K., split so the agent core is a
library rather than a single CLI. The repository ships two halves: `sakana`, an interactive and
headless CLI (persistent session, slash commands, headless scripting flags), and
`sakanacode-core`, a frontend-agnostic Rust library with TypeScript bindings and plugin SDKs that
another frontend can embed. The CLI sandbox is verified locally with `sakana doctor` — Landlock on
Linux 6.2+, bubblewrap where available — and sign-in is either interactive (`sakana login`), a
pasted key (`--manual`), or `SAKANA_API_KEY` for headless hosts.

Installs: `curl -fsSL https://dl.code.sakana.ai/cli/install.sh | sh` (macOS/Linux, drops
`sakana` in `~/.local/bin`), `cargo install sakanacode`, or build from `cli/`; the desktop app
is macOS-only (README, read 2026-12-18).

## How we tested it

**Evidence:** REVIEW

**Source-grounded review — not run hands-on.**

Read the repository page and README on 2026-12-18, including the install paths, the Rust-core /
CLI split, the sandbox check and the product-status paragraph. Metadata figures come from
`repo-metadata.json` (`fetched_at` 2026-12-17), not a fresh manual lookup.

Not run: the released CLI is macOS/Linux only and the agent needs a Sakana account to do
anything, so a hands-on run would have needed a networked session and an API key this pass does
not hold. No metrics are claimed.

## What worked

- The core/library split is the real differentiator: a Rust core with TypeScript bindings and
  plugin SDKs is a shape you can embed in a second frontend, which most single-vendor agent CLIs
  do not offer.
- Sandbox enforcement is checkable rather than advertised — `sakana doctor` reports whether this
  machine can actually enforce it (Landlock/bubblewrap) instead of silently degrading.
- Install and headless paths are documented concretely: installer prerequisites named, a
  `cargo install` fallback, and `SAKANA_API_KEY` for SSH hosts.

## What didn't work or surprised us

- **Upstream labels the core and CLI "experimental software" with no fixed release schedule**
  (README, product-status section, read 2026-12-18). That is a supply-stability question before
  it is a capability question.
- The star figure is modest for a lab-backed release (★266 at 2026-12-17 per `repo-metadata.json`),
  so there is little outside-adoption evidence yet.
- The desktop app and the polished frontends are macOS-only; Windows gets the core and CLI only.

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | neutral | No measurement; a coding agent's output quality is the oracle and nobody has run it here. |
| Speed | neutral | Not measured. |
| Maintainability | + | A library core with plugin SDKs is a more extensible artefact than a monolith CLI. |
| Safety | + | `sakana doctor` reports real sandbox enforceability (Landlock/bubblewrap) instead of assuming it. |
| Cost Efficiency | neutral | Account-gated; no pricing or token economics read here. |
| Verifiability | neutral | Sandbox state is verifiable by one command; agent output quality is not. |

## Verdict

**discovery-log — tentative read**

Kept as a lead rather than SKIPped: the embeddable-core property is genuinely different from the
catalog's other agents, and the honest next question — does the Rust core actually take a foreign
frontend without forking — is answered by reading `core/` or trying a plugin, not by this pass.
The `experimental software, no fixed release schedule` label is the main reason this stays a lead
instead of a stronger read.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [SakanaCode](https://github.com/SakanaAI/SakanaCode) | harness | Open-source coding agent from Sakana AI (Apache-2.0) — `sakana` CLI plus the `sakanacode-core` Rust library with TypeScript bindings and plugin SDKs, a sandbox it verifies with `sakana doctor` (Landlock/bubblewrap on Linux) and headless scripting; upstream labels itself **experimental software** with no fixed release schedule | Want an extensible, sandboxed coding agent whose core is a reusable library another frontend can embed, not a single-vendor CLI only its own app drives | open-interpreter, FreeHand, towa, eca |
