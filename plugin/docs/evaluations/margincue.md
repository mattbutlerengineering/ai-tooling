# Evaluation: margincue

**Repo:** [fus3r/margincue](https://github.com/fus3r/margincue)
**Stars:** 51 | **Last updated:** 2026-11-27 (pushed) | **License:** MIT
**Last verified:** 2026-11-29
**Last triaged:** 2026-11-29  <!-- triaged: bulk -->
**Dev loop stage:** Plan
**Layer:** Tooling

---

## What it does

Previews how Claude Code or Codex will read a prompt before it runs, and lets you switch the
choices the agent would make.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: repo metadata
plus the CATALOG "Overlaps with" cell. That is sufficient for a redundancy judgement, not for the
tool's behaviour. It would not support an ADOPT, and this eval offers none.

## Triage note

Cites `GSD` (a STACK pick) in "Overlaps with," banding this P2 challenger — but GSD is a
spec-driven-development framework, not a prompt-interpretation previewer, so that citation is a
weak match. The closer peer is `know-before-act` (not in STACK), a protocol forcing uncertainty
reduction before execution — a different mechanism (a discipline skill vs. an interactive preview
tool) for an adjacent problem. Neither incumbent is close enough to call margincue confidently
redundant. Left at `discovery-log`.

_Triaged 2026-11-29 by the P2 challenger band (one of the oldest-untriaged leads in that band)._
