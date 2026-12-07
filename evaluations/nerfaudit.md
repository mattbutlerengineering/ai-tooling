# Evaluation: NERFAudit

**Repo:** [nanogenomic/NERFAudit](https://github.com/nanogenomic/NERFAudit)
**Stars:** 114 | **Last updated:** 2026-12-06 (pushed) | **License:** MIT
**Last verified:** 2026-12-07
**Last triaged:** 2026-12-07  <!-- triaged: bulk -->
**Dev loop stage:** Review
**Layer:** Tooling

---

## What it does

An open-source forensic evaluator of AI coding-agent "nerfing" — refusals,
session-sticky silent downgrades, ML unwiring, test weakening, and subterfuge —
built off a stated 689B-token, 4-family audit (Claude Code, Codex, Gemini, local
open weights).

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only:
repo metadata plus the CATALOG "Overlaps with" cell. That is sufficient to place
the lead against its closest catalog peers, not to support any verdict, and none
is offered here.

## Triage note

Newly discovered and catalogued today (★114, MIT). Overlaps `declaude`,
`agentshield`, and `code-quality` — none of which is a STACK pick, so this
doesn't band as a P2 challenger. `declaude` is the closest conceptual peer
(forensic scanner for what a Claude session left behind) but is scoped to one
session's artifacts; NERFAudit claims a cross-vendor, longitudinal pattern audit
across model families, which is a different scope worth a real look rather than
a mechanical disposal. Left at `discovery-log`.

_Triaged 2026-12-07 by the daily discovery-and-triage routine (bulk,
eliminate-only)._
