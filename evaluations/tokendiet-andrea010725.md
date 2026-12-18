# Evaluation: tokendiet (Andrea010725)

**Repo:** [Andrea010725/tokendiet](https://github.com/Andrea010725/tokendiet)
**Stars:** 30 | **Last updated:** 2026-12-11 (pushed) | **License:** MIT
**Last verified:** 2026-12-18
**Last triaged:** 2026-12-18  <!-- triaged: bulk -->
**Dev loop stage:** Review
**Layer:** Tooling

---

## What it does

Zero-dependency CLI, Agent Skill, and `PostToolUse` hook that gates Python/ML
coding-agent changes on a numerical-verification check, with optional MCP.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: repo
metadata plus the CATALOG "Overlaps with" cell.

## Triage note

Catalogued under the disambiguated name `tokendiet (Andrea010725)` because its bare
name collides under `name_key` normalization with the already-catalogued, unrelated
`token-diet` (zekariasasaminew/token-diet, a different Claude Code token-reduction
plugin) — same identity-by-name trap this repo's governance repeatedly guards against
(#343/#366/#374). Left at `discovery-log`: a numerical-correctness gate for ML agent
output is differentiated from the review/mutation-testing peers it cites, not a clear
mechanical redundancy.

_Triaged 2026-12-18 by the P3 backlog band._
