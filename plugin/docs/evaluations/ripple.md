# Evaluation: ripple

**Repo:** [koinara-ai/ripple](https://github.com/koinara-ai/ripple)
**Stars:** 11 | **Last updated:** 2026-12-18 (pushed) | **License:** Apache-2.0
**Last verified:** 2026-12-19
**Last triaged:** 2026-12-19  <!-- triaged: bulk -->
**Dev loop stage:** Implement
**Layer:** Infrastructure

---

## What it does

A shared, persistent inbox for AI agents across harnesses: agents in Claude Code,
OpenCode, OMP, or any MCP client send each other notes, questions, answers, and results
that outlive their sessions. One local binary runs a daemon and a CLI with an embedded
database, reached through plain MCP — no server to stand up separately.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: repo
metadata and a README read. Sufficient to place it against catalogued peers, not to
confirm cross-harness delivery works as described.

## Triage note

Overlaps `agent-link`/`reason-network` (cross-session messaging) and the newly-catalogued
`Ui_Nexus_Agent` (cross-chat messaging, Windows-only and native-hook-based rather than a
cross-platform MCP daemon). Smallest and least-starred of today's adds; still a distinct
mechanism (durable embedded-DB inbox vs. live hooks/channels) and no STACK incumbent cited.
No disqualifying license. Left at `discovery-log` for a real hands-on eval.

_Triaged 2026-12-19 by the P3 backlog band._
