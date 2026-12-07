# Evaluation: CCMonitor

**Repo:** [cjakey188-sketch/CCMonitor](https://github.com/cjakey188-sketch/CCMonitor)
**Stars:** 146 | **Last updated:** 2026-12-04 (pushed) | **License:** MIT
**Last verified:** 2026-12-07
**Last triaged:** 2026-12-07  <!-- triaged: bulk -->
**Dev loop stage:** Review
**Layer:** Tooling

---

## What it does

A native anti-leak sentinel and IP-purity detection panel for Claude Code CLI
developers (macOS Liquid Glass & Windows) — STUN/DNS audit and a process
kill-switch.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only:
repo metadata plus the CATALOG "Overlaps with" cell. That is sufficient to place
the lead against its closest catalog peers, not to support any verdict, and none
is offered here.

## Triage note

Newly discovered and catalogued today (★146, MIT). Overlaps `geiger`,
`declaude`, and `agent-scan` — none of which is a STACK pick, so this doesn't
band as a P2 challenger. Those peers inventory or forensically audit agent/MCP
footprint; this one is narrower and more operational (live IP/network-leak
monitoring plus a kill-switch for the CLI process itself), which reads as a
different job rather than a duplicate. Left at `discovery-log`.

_Triaged 2026-12-07 by the daily discovery-and-triage routine (bulk,
eliminate-only)._
