# Evaluation: project-blueprint

**Repo:** [ZeeMaicee/project-blueprint](https://github.com/ZeeMaicee/project-blueprint)
**Stars:** 90 | **Last updated:** 2026-12-18 (pushed) | **License:** MIT
**Last verified:** 2026-12-18
**Last triaged:** 2026-12-18  <!-- triaged: bulk -->
**Dev loop stage:** Plan
**Layer:** Tooling

---

## What it does

Portable Agent Skill (`SKILL.md`, works across OpenCode/Claude Code/Codex/Cursor/
Copilot) that generates a set of project documents before code is written — 14 docs,
an `AGENTS.md`, a phased plan, and security gates.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: repo
metadata plus the CATALOG "Overlaps with" cell.

## Triage note

Cited as challenging `GSD` on overlap pressure, but the two operate at different
granularity: GSD is a whole Discuss→Plan→Execute→Verify→Ship loop framework with
subagents and durable state, while project-blueprint is a narrower doc/spec/security-
gate generator for the Plan stage specifically, cross-harness (5 agents) rather than
Claude-Code-only. That's differentiated enough to deserve a real hands-on eval rather
than a mechanical "redundant" SKIP — left at `discovery-log` for the P0/eval-runner
lane.

_Triaged 2026-12-18 by the P2 challenger band._
