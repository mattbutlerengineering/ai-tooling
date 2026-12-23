# Evaluation: agent-event-hooks

**Repo:** [846652073ab-eng/agent-event-hooks](https://github.com/846652073ab-eng/agent-event-hooks)
**Stars:** 90 | **Last updated:** 2026-12-04 (pushed) | **License:** MIT
**Last verified:** 2026-12-07
**Last triaged:** 2026-12-07  <!-- triaged: bulk -->
**Dev loop stage:** Skills & Plugins
**Layer:** Tooling

---

## What it does

Event middleware for AI coding agents — hooks, guardrails, deferred triggers, and
refusal folding, as a shared layer instead of hand-rolled per-project hook scripts.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only:
repo metadata plus the CATALOG "Overlaps with" cell. That is sufficient to place
the lead against its closest catalog peers, not to support any verdict, and none
is offered here.

## Triage note

Newly discovered and catalogued today (★90, one week old, MIT). Overlaps
`claude-code-hooks (karanb192)`, `cc-safety-net`, and `orchestkit` — none of
which is a STACK pick, so this doesn't band as a P2 challenger. "Deferred
triggers" and "refusal folding" aren't described anywhere else in the hooks
cluster, which is a plausible differentiator worth a real look rather than a
mechanical disposal. Left at `discovery-log`.

_Triaged 2026-12-07 by the daily discovery-and-triage routine (bulk,
eliminate-only)._

## Verdict

**SKIP** — repo returns HTTP 451 (as of 2026-12-23); unavailable on GitHub, no successor evident.
