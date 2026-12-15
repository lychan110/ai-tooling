# Evaluation: FreeHand

**Repo:** [microsoft/FreeHand](https://github.com/microsoft/FreeHand)
**Stars:** 2,429 | **Last updated:** 2026-12-05 | **License:** MIT
**Last verified:** 2026-12-05
**Last triaged:** 2026-12-15  <!-- triaged: bulk -->
**Dev loop stage:** Implement
**Layer:** Tooling

---

## What it does

Minimalist agent harness from Microsoft Research (MIT) — a ~200-word runtime prompt, one `bash` tool, model-owned context and a self-visible meter for context, cost and time; claims top score and lowest cost against Codex, Claude Code, Gemini CLI and OpenCode on frontier models.

The mechanism is deliberately thin. Instead of the mainstream harness shape — a long system prompt with workflow rules, a suite of 20+ preset tools, fixed command timeouts and threshold-triggered auto-compaction — Freehand gives the model a short descriptive runtime blurb, a single `bash` tool, and a per-turn meter showing context size, tokens (including the cached share), cost and elapsed time. The model chooses its own approach, builds the commands it needs from bash, sets each command's timeout, and prunes its own history. Optional threshold compaction exists and is off by default. Interfaces: terminal, a browser UI (`freehand web`) and a desktop app, sharing sessions with the terminal.

## How we tested it

**Evidence:** SOURCE-ONLY

> **Source-grounded review — not run hands-on.** This pass is an intake scan: it read the repository README, the install paths and the project's own benchmark tables. It did not install Freehand, did not run a `freehand` session, and did not reproduce any benchmark figure.

Not-run reasons (either is sufficient): the tool targets macOS and Linux only — native Windows support is "coming soon" per the README — and this host is Windows, so the documented install (`curl -LsSf … install.sh | sh`, or `pip install freehand-ai`) has no supported native target here. It also needs a frontier-model subscription (ChatGPT Plus/Pro) or an API key to exercise. Its own disclosed security posture compounds the case: the README states in a callout that Freehand is alpha and **has no sandbox and no approval prompt** — model commands run with the user's permissions — so it recommends a container or VM for code you do not trust.

Every figure below is **the vendor's**, quoted as such, not measured here.

## What the source says

- **Positioning.** Part of Microsoft Research's *AgentOpt* series (SkillLens, SkillOpt, Resource2Skill, EnvOpt, EvalOpt, Freehand); paper at arXiv:2612.02442.
- **Benchmark shape (vendor-reported).** Across 11 settings — five benchmarks × GPT-6-astra, Claude Opus 5.5 and Gemini 4 Carbon — the README reports the highest score and lowest cost in every one, e.g. Terminal-Bench 4 with GPT-6-astra at 57.1% / $3.12 versus Codex at 54.6% / $5.88, and with Claude Opus 5.5 at 61.9% / $3.38 versus Claude Code at 54.9% / $4.91.
- **The honest counter-claim.** The README states the ordering *reverses* on lower-tier models — on Terminal-Bench 4 the first-party harness wins with GPT-6 Sol, Claude Sonnet 5.5 and DeepSeek V4.1 Flash. It positions itself as a frontier-model harness, not a universal one.
- **Install paths.** `install.sh`, `pip install freehand-ai` / `uv tool install freehand-ai` (Python 3.10+), and `uv tool install --python 3.12 git+https://github.com/microsoft/FreeHand`. PyPI package is `freehand-ai`.
- **Platforms.** macOS (Apple Silicon and Intel) and Linux (x64); CLI and web UI also run under WSL2. Native Windows not yet supported.

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | ? | Vendor reports best-in-setting scores on five benchmarks with three frontier model families; not independently reproduced. |
| Speed | ? | Vendor reports shortest mean normalized time per task and 17–62% longer runs for the other harnesses; not reproduced. |
| Maintainability | neutral | One bash tool and a ~200-word prompt is a small surface to understand; but the tool is explicitly alpha and the model owns its own context strategy, so behaviour is less prescribed and less predictable. |
| Safety | − | README states there is no sandbox and no approval prompt; commands run with the user's permissions. Recommended containment is a container or VM. |
| Cost Efficiency | ? | Vendor reports lowest cost per task in every setting, and ships a per-turn cost meter; unreproduced. |
| Verifiability | + | Every turn displays context, tokens (including cached share), cost and elapsed time, making the harness's own overhead directly observable. |

## Verdict

**discovery-log — tentative read**

Genuinely interesting and squarely in scope: a Microsoft Research harness arguing the mainstream prompt+tools+compaction stack under-performs for frontier models, and that shows its own working with a per-turn meter. But nothing here was run — there is no native Windows install target and the benchmark numbers are self-reported — so it stays a lead. Re-evaluate when a Linux VM or container is available to run an A/B against a first-party harness on a disclosed task set, or when native Windows support lands.

**Re-triaged 2026-12-15 by the P3 backlog band:** no change — left at `discovery-log`. The
source-grounded review above stands; the reason it is still a lead is unchanged (no native
Windows install target on this host, and the benchmark figures are the vendor's). P3's
rule is stamp-only, so this pass records the examination and does not re-adjudicate the
verdict. The band's head now yields to the next un-examined backlog row.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [FreeHand](https://github.com/microsoft/FreeHand) | harness | Minimalist agent harness from Microsoft Research (MIT) — a ~200-word runtime prompt, one `bash` tool, model-owned context and a self-visible meter for context, cost and time; claims top score and lowest cost against Codex, Claude Code, Gemini CLI and OpenCode on frontier models | Mainstream harnesses bake in long prompts, 20+ preset tools and fixed compaction thresholds, which cage a frontier model; want the model itself to choose strategy, tools and what to remember | aster, eca, pi |
