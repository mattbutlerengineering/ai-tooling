# Evaluation: evocrew

**Repo:** [Zuckli/evocrew](https://github.com/Zuckli/evocrew)
**Stars:** 10 | **Last updated:** 2026-12-03 (pushed) | **License:** MIT
**Last verified:** 2026-12-08
**Last triaged:** 2026-12-08  <!-- triaged: bulk -->
**Dev loop stage:** Implement
**Layer:** Infrastructure

---

## What it does

A long-lived, self-evolving AI agent team harness with a durable PostgreSQL control plane,
living contracts, and nightly "Team Dream" consolidation.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the CATALOG
one-liner and repo metadata from today's discovery pass. That is sufficient to place the lead,
not to judge whether the "self-evolving" consolidation actually improves outcomes — it would not
support an ADOPT, and this eval offers none.

## Triage note

Left at `discovery-log`. Newly catalogued today; zero overlap pressure against a STACK pick, and
at ★10 it is a very early-stage project. Closest catalogued peers (`CoordClaw`, `tasktrooper`,
`babysitter`) are also multi-agent team/orchestration tools, but none is in STACK, so no P2
redundancy call applies.

_Triaged 2026-12-08 by the P3 backlog band (daily discovery pass)._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [evocrew](https://github.com/Zuckli/evocrew) | harness | Long-lived, self-evolving AI agent team harness (MIT) with a durable PostgreSQL control plane, living contracts, and nightly "Team Dream" consolidation | Agent teams reset between tasks with no durable control plane or mechanism for the team's shared understanding to improve over time | CoordClaw, tasktrooper, babysitter |
