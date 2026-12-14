# Evaluation: heimdall

**Repo:** [ArihantDeva/heimdall](https://github.com/ArihantDeva/heimdall)
**Stars:** 29 | **Last updated:** 2026-08-23 (pushed) | **License:** MIT
**Last verified:** 2026-08-23
**Last triaged:** 2026-08-23  <!-- triaged: bulk -->
**Dev loop stage:** Cross-cutting (Memory & Context)
**Layer:** Tooling

---

## What it does

Persistent memory for AI coding agents — one verified `kb_search` call is meant to replace the grep/find/ls orientation loop an agent otherwise repeats every task. Cross-repo, CPU-only (no GPU/embedding-service dependency claimed), and pitched as zero additional token spend.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: repo metadata plus the CATALOG "Overlaps with" cell. That is sufficient for a leave decision, not on the tool's behaviour. It would not support an ADOPT, and this eval offers none.

## Triage note

Left at `discovery-log`, not SKIPped. Memory & Context is the catalog's most crowded category, but "replace the grep/find/ls orientation loop with one verified lookup" is a specific, testable claim distinct from the generic persistent-memory pitch most neighbors make (lean-ctx and engram are the closer comparisons). Brand new (created 2026-08-20) and unproven — the "zero token spend" and "CPU-only" claims are exactly what a hands-on run would need to verify before any redundancy call.

_Triaged 2026-08-23 by the P3 backlog band (daily discovery routine)._

## Gone

The repository is gone: `https://github.com/ArihantDeva/heimdall` returns **404** as of 2026-12-14, with no
archived marker and no rename target the sweep could follow. Detector H reported it as `GONE ... not archived,
and the entry still lists it` in the drift sweep on issue #22, which is where this was corrected. The CATALOG row
is kept and annotated rather than deleted: the evaluation is the only record of what the tool claimed, and the
row still names a slug anyone might search for. Nothing about the tool's behaviour was ever verified here — the
eval was and remains SOURCE-ONLY.
