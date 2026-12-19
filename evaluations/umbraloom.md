# Evaluation: umbraloom

**Repo:** [vdd3/umbraloom](https://github.com/vdd3/umbraloom)
**Stars:** 69 | **Last updated:** 2026-12-17 (pushed) | **License:** Apache-2.0
**Last verified:** 2026-12-19
**Last triaged:** 2026-12-19  <!-- triaged: bulk -->
**Dev loop stage:** Plan
**Layer:** Tooling

---

## What it does

A CLI-based requirements-delivery tool that keeps a project's requirements context in a
local "Core" and organizes work into versioned specs, tracked changes, and an explicit
proposed → applied → verified → merged state machine. Commands like `spec stale` and
`spec impact` show what a requirement change affects downstream. The engine is
deterministic (no model calls); integrations exist for Claude Code, Codex, Qoder, and
DeepSeek Harness via project-level commands and skills.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: repo
metadata and a README read. Sufficient to place it against catalogued peers, not to
confirm its change-impact tracking works as described.

## Triage note

Overlaps `spec-kit`/`OpenSpec` (spec-driven development ceremony) and `requirement-ledger`
(drift capture from corrections), but differs in scope: it is a deterministic structure/
memory layer rather than a model-driven planning framework, and its change-impact tracking
(`spec stale`/`spec impact`) is not duplicated by either peer. No STACK incumbent cited, no
disqualifying license. Left at `discovery-log` for a real hands-on eval.

_Triaged 2026-12-19 by the P3 backlog band._
