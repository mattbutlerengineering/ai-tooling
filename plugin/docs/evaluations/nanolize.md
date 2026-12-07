# Evaluation: nanolize

**Repo:** [NVlabs/nanolize](https://github.com/NVlabs/nanolize)
**Stars:** 129 | **Last updated:** 2026-12-07 (pushed) | **License:** Apache-2.0
**Last verified:** 2026-12-07
**Last triaged:** 2026-12-07  <!-- triaged: bulk -->
**Dev loop stage:** Review
**Layer:** Tooling

---

## What it does

Shrinks a repository to roughly half its code (NVIDIA Labs) while preserving
selected behaviors — a mechanical codebase-reduction pass rather than an
AI-context digest like `repomix`.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only:
repo metadata plus the CATALOG "Overlaps with" cell. That is sufficient to place
the lead against its closest catalog peers, not to support any verdict, and none
is offered here.

## Triage note

Newly discovered and catalogued today (★129, Apache-2.0, from NVIDIA's research
org). Overlaps `shrink-anything`, `simplify-codebase`, and `skylos` — none of
which is a STACK pick, so this doesn't band as a P2 challenger. The closest peers
(`shrink-anything`, `simplify-codebase`) are agent *skills* that prove-and-remove
dead code with a test gate; nanolize reads as a standalone tool rather than a
skill, and "half the code" is a stronger claim than either makes — worth a real,
measured look (does it actually preserve behavior at that cut depth) rather than
a mechanical disposal. Left at `discovery-log`.

_Triaged 2026-12-07 by the daily discovery-and-triage routine (bulk,
eliminate-only)._
