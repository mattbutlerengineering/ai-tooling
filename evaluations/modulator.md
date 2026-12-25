# Evaluation: modulator

**Repo:** [PathGuided/modulator](https://github.com/PathGuided/modulator)
**Stars:** 165 | **Last updated:** 2026-12-25 (pushed) | **License:** Apache-2.0
**Last verified:** 2026-12-24
**Last triaged:** 2026-12-24  <!-- triaged: bulk -->
**Dev loop stage:** Implement
**Layer:** Tooling

---

## What it does

Event-driven runtime rules, completion gates, and isolated review for coding agents,
targeting Pi, DeepSeek Harness, and OpenCode. Rather than trusting an agent's own
"done" declaration, it enforces rules at runtime and gates completion behind an
isolated review step.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only — the
GitHub description and repo metadata (the repo carries no topics and a terse
description, so this read is thinner than most).

## What worked

- N/A — not run hands-on.

## What didn't work or surprised us

- N/A — not run hands-on.

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | neutral | Not exercised |
| Speed | neutral | Not exercised |
| Maintainability | neutral | Not exercised |
| Safety | + (plausible, unverified) | Runtime completion gates could catch an agent marking a task done prematurely, but unmeasured here |
| Cost Efficiency | neutral | Not exercised |
| Verifiability | neutral | Not exercised |

## Triage note

Left at `discovery-log` (P3 backlog) — newly catalogued today. Its closest catalogued
peers (`shift`, `orca`) are not STACK picks, so this does not trigger the P2 challenger
band. Apache-2.0, not archived, not a vendored skill/plugin. Not examined further in
this pass.

_Triaged 2026-12-24 by the P3 backlog band._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [modulator](https://github.com/PathGuided/modulator) | tool | Event-driven runtime rules, completion gates, and isolated review for coding agents (Apache-2.0; Pi, DeepSeek Harness, OpenCode) | A coding agent can declare a task done with no runtime-enforced gate checking the work, or isolated review of it, before it counts as complete | shift, claude-squad, orca |
