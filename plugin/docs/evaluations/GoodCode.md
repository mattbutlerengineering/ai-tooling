# Evaluation: GoodCode

**Repo:** [matasurbonavicius/GoodCode](https://github.com/matasurbonavicius/GoodCode)
**Stars:** 11 | **Last updated:** 2026-11-30 (pushed) | **License:** MIT
**Last verified:** 2026-12-01
**Last triaged:** 2026-12-01  <!-- triaged: bulk -->
**Dev loop stage:** Plan (agent-instruction standard)
**Layer:** Tooling

---

## What it does

A software engineering standard for AI agents: 40 checkable rules an agent is meant to
write code to, review its own and others' work against, and cite when it does. Ships as
a Claude Code plugin.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the
CATALOG one-liner, the repo's own description, and the CATALOG "Overlaps with" cell. That
is sufficient to check whether a named incumbent covers the same job, not to assess the
tool's own behaviour. It would not support an ADOPT, and this eval offers none.

## Verdict

**discovery-log — tentative read** — brand-new lead (found in today's discovery pass),
never exercised.

## Triage note

The P3 backlog band carries this lead with zero overlap pressure — none of its cited
peers (`ratchet (itsthecsguy)`, `model-citizen`, `reporails/cli`) is a STACK pick, so
there is no incumbent to SKIP this as redundant against. `ratchet (itsthecsguy)` is a
*mechanism* — it typechecks whatever rules a repo's CLAUDE.md/AGENTS.md/SKILL.md already
state into deterministic checks. `GoodCode` is a *content* offering — a specific,
pre-written set of 40 rules — so the two are complementary rather than one dominating the
other (a repo could plausibly adopt GoodCode's ruleset and have ratchet enforce it).
Left at `discovery-log` for a real hands-on eval later.

_Triaged 2026-12-01 by the P3 backlog band._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [GoodCode](https://github.com/matasurbonavicius/GoodCode) | tool | Software engineering standard (MIT) — 40 checkable rules an agent writes to, reviews against, and cites; ships as a Claude Code plugin | Agent-instruction guardrails are prose nobody mechanically verifies, so rule drift goes unnoticed — the same gap ratchet (itsthecsguy) closes from a different angle | ratchet (itsthecsguy), model-citizen, reporails/cli |
