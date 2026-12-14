# Evaluation: context-hygiene

**Repo:** [epoko77-ai/context-hygiene](https://github.com/epoko77-ai/context-hygiene)
**Stars:** 7 | **Last updated:** 2026-12-06 (pushed) | **License:** MIT
**Last verified:** 2026-12-14
**Last triaged:** 2026-12-14  <!-- triaged: bulk -->
**Dev loop stage:** Implement
**Layer:** Tooling

---

## What it does

A Claude Code/Codex/Antigravity plugin that diagnoses prompt-cache waste with a turn-1 X-ray,
offers safe archival of stale context, uses non-blocking hooks, and supports a one-command
rollback if the archival turns out to have removed something needed.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the CATALOG
"Overlaps with" cell (`tokensafe`, `pithio`, `cache-tax`) and the repo's own description. Sufficient
to place the tool, not to confirm the X-ray diagnostic or rollback behave as described.

## Triage note

Oldest-untriaged P3 backlog pick (no prior eval or triage stamp). Very early (★7) and narrow; the
reversible-rollback angle on context archival is a real but small differentiator from its named
overlaps. Not significant enough on current evidence to justify either a confident SKIP or a
priority eval; left at `discovery-log`.
