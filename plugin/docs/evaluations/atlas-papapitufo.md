# Evaluation: atlas (papapitufo)

**Repo:** [papapitufo/atlas](https://github.com/papapitufo/atlas)
**Stars:** 722 | **Last updated:** 2026-12-13 (pushed; created 2026-12-07) | **License:** MIT
**Last verified:** 2026-12-13
**Last triaged:** 2026-12-13  <!-- triaged: bulk -->
**Dev loop stage:** Plan
**Layer:** Tooling

---

## What it does

A Claude Code plugin visualizing a codebase as nested boxes (a treemap-style spatial view),
with a view of what changed in a recent diff.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the repo's
own description and the CATALOG "Overlaps with" cell (`Understand-Anything`, `codegraph`,
`graphify`). That is sufficient to check it against the STACK incumbent it cites
(`codegraph`); not sufficient to support an ADOPT, and this eval offers none.

## Verdict

**discovery-log — tentative read** — bands as a P2 challenger against `codegraph` (STACK
ADOPT, MEASURED), but the two differ in modality rather than job: `codegraph` builds a
pre-indexed, auto-syncing knowledge graph for an **agent** to query structurally, while
`atlas` renders a nested-boxes spatial view **for a human** to look at, plus a diff overlay.
One is machine-consumed structure, the other is a human visualization — not a clear
duplicate.

## Triage note

Left at `discovery-log`, not SKIPped. `Understand-Anything` and `graphify` are the other two
cited peers; neither is a STACK pick (`graphify` is explicitly evaluations-only, not in
STACK, per `CLAUDE.md`), so they don't bear on this band placement.

_Triaged 2026-12-13 by the P2 challenger band (daily discovery routine)._
