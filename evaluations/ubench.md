# Evaluation: ubench

**Repo:** [uditgoenka/ubench](https://github.com/uditgoenka/ubench)
**Stars:** 46 | **Last updated:** 2026-12-05 (pushed) | **License:** Apache-2.0
**Last verified:** 2026-12-08
**Last triaged:** 2026-12-08  <!-- triaged: bulk -->
**Dev loop stage:** Plan
**Layer:** Process

---

## What it does

Four agent skills for Claude Code and Codex — plan, build, bug-hunt, and restructure — each
built around an explicit state machine and a requirement for measured proof before a step is
considered done, rather than the agent's own prose claim.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the CATALOG
one-liner and repo metadata from today's discovery pass. That is sufficient to place the lead,
not to judge the skills' actual behavior hands-on — it would not support an ADOPT, and this eval
offers none.

## Triage note

Left at `discovery-log`. Newly catalogued today; zero overlap pressure against a STACK pick, so
no mechanical SKIP applies. The checked-state-machine framing is close to `ratchet (itsthecsguy)`
and `GoodCode` (guardrails that turn prose rules into deterministic checks), but those audit
agent-instruction files, while ubench scopes four workflow phases (plan/build/bug-hunt/restructure)
directly — a different target, not a clear redundancy. Worth a real hands-on look before any
disposition stronger than this.

_Triaged 2026-12-08 by the P3 backlog band (daily discovery pass)._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [ubench](https://github.com/uditgoenka/ubench) | skill | Four Claude Code/Codex skills (Apache-2.0) for plan, build, bug-hunt, and restructure with measured proof and explicit state machines | Agent-driven plan/build/debug/restructure steps default to prose judgment with no checked state machine or measured proof behind them | ratchet (itsthecsguy), GoodCode, zodchiy |
