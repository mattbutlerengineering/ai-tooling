# Evaluation: xrad-agent

**Repo:** [CallMeDiegoJr/xrad-agent](https://github.com/CallMeDiegoJr/xrad-agent)
**Stars:** 30 | **Last updated:** 2026-12-09 (pushed) | **License:** MIT
**Last verified:** 2026-12-12
**Last triaged:** 2026-12-12  <!-- triaged: bulk -->
**Dev loop stage:** Review
**Layer:** Tooling

---

## What it does

Seats cheap and strong models into five fixed review roles (zero deps), with a
self-reported ~86% cheaper review loop than running every role on one expensive model.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the
CATALOG one-liner, the repo's own description, and the CATALOG "Overlaps with" cell —
sufficient to check whether a named incumbent covers the same job, not to assess the
tool's own behaviour. It would not support an ADOPT, and this eval offers none. The
~86% figure is the repo's own self-report, not independently measured here.

## Verdict

**discovery-log — tentative read** — a tentative read, not yet exercised.

## Triage note

`triage.py`'s P2 band flags this against `code-review` and `pr-review-toolkit` (both
STACK, MEASURED) on the "code review" overlap token. Both incumbents are Claude Code
review skills/plugins; this lead is a multi-model cost-routing layer that seats
different-cost models into fixed review roles — a different mechanism (model
selection/routing) aimed at spend, not a competing review-skill content pack. The
overlap citation does not establish that either incumbent dominates this lead's actual
job, so SKIPping it as redundant would not be a defensible, evidence-backed call. Left
at `discovery-log` for a real hands-on eval later, which should also verify the
self-reported cost-savings figure.

_Triaged 2026-12-12 by the P2 challenger band._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [xrad-agent](https://github.com/CallMeDiegoJr/xrad-agent) | tool | Seats cheap and strong models into five fixed review roles (MIT, zero deps) — self-reported ~86% cheaper review loops | Running every review role on the expensive model wastes spend when most roles in a review loop don't need it | kerpeten, code-review, pr-review-toolkit |
