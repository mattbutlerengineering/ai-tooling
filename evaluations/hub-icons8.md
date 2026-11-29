# Evaluation: hub (icons8)

**Repo:** [icons8/hub](https://github.com/icons8/hub)
**Stars:** 74 | **Last updated:** 2026-11-29 (pushed) | **License:** Apache-2.0
**Last verified:** 2026-11-29
**Last triaged:** 2026-11-29  <!-- triaged: bulk -->
**Dev loop stage:** Implement
**Layer:** Tooling

---

## What it does

Runs 100 Claude Code or Codex sessions with the claimed overhead of running 5 — a
scaling-efficiency play on the session-manager category.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: repo metadata
plus the CATALOG "Overlaps with" cell. The 100-sessions-at-5x-overhead claim is self-reported and
unverified. That is sufficient for a redundancy judgement, not for the tool's behaviour. It would
not support an ADOPT, and this eval offers none.

## Triage note

Cites `claude-squad` (a STACK pick) in "Overlaps with," banding this P2 challenger. Left at
`discovery-log` rather than SKIPped: if the scaling claim holds up, this would be a materially
different (more efficient) answer to the same job claude-squad does, not a redundant restatement
of it — too significant a claim to dismiss mechanically at this signal level, and too unverified
to confirm. Deserves a real look rather than a guess either way.

_Triaged 2026-11-29 by the P2 challenger band (one of the oldest-untriaged leads in that band)._
