# Evaluation: free-model-rotation-skill-for-ai-agents

**Repo:** [tadshino/free-model-rotation-skill-for-ai-agents](https://github.com/tadshino/free-model-rotation-skill-for-ai-agents)
**Stars:** 57 | **Last updated:** 2026-12-09 (pushed) | **License:** MIT
**Last verified:** 2026-12-12
**Last triaged:** 2026-12-12  <!-- triaged: bulk -->
**Dev loop stage:** Outer Loop
**Layer:** Process

---

## What it does

An agent skill for free-LLM operations: a monthly survey that catches new free models,
tier changes, and shutdowns from primary sources, a pinned usage order with measured
swap rules instead of gateway auto-routing, and field-tested pitfall fixes (announced
vs. released, an adoption checklist, a token-frugal weekly micro-benchmark).

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the
CATALOG one-liner, the repo's own description, and the CATALOG "Overlaps with" cell —
sufficient to check whether a named incumbent covers the same job, not to assess the
tool's own behaviour. It would not support an ADOPT, and this eval offers none.

## Verdict

**discovery-log — tentative read** — a tentative read, not yet exercised.

## Triage note

`triage.py`'s P2 band flags this against `ccusage` (STACK, MEASURED) on the "cost
tracking" overlap token. `ccusage` tracks Claude Code's own token/cost usage after the
fact; this lead is about *which free model to route to* before spending anything, plus
staying current on which free tiers still exist — a planning/selection job, not a
usage-tracking one. The overlap citation does not establish that `ccusage` dominates
this lead's actual job, so SKIPping it as redundant would not be a defensible,
evidence-backed call. Left at `discovery-log` for a real hands-on eval later.

_Triaged 2026-12-12 by the P2 challenger band._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [free-model-rotation-skill-for-ai-agents](https://github.com/tadshino/free-model-rotation-skill-for-ai-agents) | skill | Agent skill (MIT) that surveys free LLM tiers monthly and keeps a pinned usage order with measured swap rules for coding-agent work | Free-model tiers, limits, and shutdowns change constantly, and nothing keeps a coding agent's model rotation current without manual research each time | agent-smith, tokencost, ccusage |
