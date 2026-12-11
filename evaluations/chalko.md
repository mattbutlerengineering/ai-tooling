# Evaluation: chalko

**Repo:** [ardacankyaa/chalko](https://github.com/ardacankyaa/chalko)
**Stars:** 3 | **Last updated:** 2026-12-07 (pushed) | **License:** Apache-2.0
**Last verified:** 2026-12-11
**Last triaged:** 2026-12-11  <!-- triaged: bulk -->
**Dev loop stage:** Review
**Layer:** Tooling

---

## What it does

A completion gate for coding agents (Apache-2.0) — runs the project's own checks when an agent
tries to stop, and sends failures back into the same session instead of letting it declare done.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the repo's own
description against the catalog's "Overlaps with" cell (`doneguard`, `cc-safety-net`,
`tdd-guard`). None of those three is a STACK pick today — `cc-safety-net` is itself still a
`discovery-log` promotion candidate (measured but awaiting human confirmation, per its own
eval) — so there is no adopted incumbent this lead is redundant with. That is sufficient to
decide this lead is not clearly dominated; it would not be sufficient to support an ADOPT, and
this eval offers none.

## Triage note

At 3 stars and 5 days old, this is thin, but the completion-gate pattern (block/hand-back on a
failing check at stop-time) isn't covered by an adopted incumbent, so a SKIP would be forcing a
redundancy claim this catalog can't back yet. Left at `discovery-log`.

## Verdict

**discovery-log — tentative read** — notes above, not a recommendation.

_Triaged 2026-12-11 by the P3 backlog band._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [chalko](https://github.com/ardacankyaa/chalko) | tool | Completion gate for coding agents (Apache-2.0) — runs the project's own checks when an agent tries to stop and sends failures back into the same session | Agents declare work done without a project's checks actually passing, with no gate that catches the failure and hands it back automatically | doneguard, cc-safety-net, tdd-guard |
