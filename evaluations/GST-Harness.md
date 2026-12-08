# Evaluation: GST-Harness

**Repo:** [Nerolithos/GST-Harness](https://github.com/Nerolithos/GST-Harness)
**Stars:** 9 | **Last updated:** 2026-12-06 (pushed) | **License:** MIT
**Last verified:** 2026-12-08
**Last triaged:** 2026-12-08  <!-- triaged: bulk -->
**Dev loop stage:** Implement
**Layer:** Tooling

---

## What it does

A Python agent harness for changes you can score — optional review, regression gates, and
evidence-backed memory.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the CATALOG
one-liner and repo metadata from today's discovery pass. That is sufficient to place the lead,
not to judge the scoring/regression-gate behavior hands-on — it would not support an ADOPT, and
this eval offers none.

## Triage note

Left at `discovery-log`. Newly catalogued today; zero overlap pressure against a STACK pick, and
at ★9 it is a very early-stage project. Closest catalogued peers (`no_human`, `cruise`, `Jixu`)
cover adjacent ground (ticket-to-PR gating, durable resumable execution) but none couples a
regression gate with evidence-backed memory the way this claims to — not a clear redundancy.

_Triaged 2026-12-08 by the P3 backlog band (daily discovery pass)._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [GST-Harness](https://github.com/Nerolithos/GST-Harness) | harness | Python agent harness (MIT) for changes you can score — optional review, regression gates, and evidence-backed memory | Agent-driven changes ship with no scoring, regression gate, or evidence trail behind the claim that they worked | no_human, cruise, Jixu |
