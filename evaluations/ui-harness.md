# Evaluation: ui-harness

**Repo:** [browser-use/ui-harness](https://github.com/browser-use/ui-harness)
**Stars:** 104 | **Last updated:** 2026-12-11 (pushed) | **License:** MIT
**Last verified:** 2026-12-14
**Last triaged:** 2026-12-14  <!-- triaged: bulk -->
**Dev loop stage:** MCP Servers
**Layer:** Tooling

---

## What it does

An MCP server, written in Go by browser-use, giving a coding agent control of both Chrome and
native macOS apps from one server — the stated successor to the project's earlier
`browser-harness`.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the CATALOG
"Overlaps with" cell (`browser-use`, `browser-hands`, `cua`) and the repo's own description.
Sufficient to place the tool, not to confirm the combined browser+native-app control works as
claimed.

## Triage note

Oldest-untriaged P3 backlog pick (no prior eval or triage stamp). From a known, already-catalogued
vendor (`browser-use`) and positioned as a one-server replacement for covering both browser and
native desktop control, which is a real gap in the narrower single-surface tools it overlaps with.
Significant enough (★104, active vendor) to deserve a real hands-on eval rather than a mechanical
SKIP; left at `discovery-log`.
