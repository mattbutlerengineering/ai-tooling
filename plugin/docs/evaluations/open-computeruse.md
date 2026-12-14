# Evaluation: open-computeruse

**Repo:** [Sakura-0311/open-computeruse](https://github.com/Sakura-0311/open-computeruse)
**Stars:** 47 | **Last updated:** 2026-12-14 (pushed) | **License:** MIT
**Last verified:** 2026-12-14
**Last triaged:** 2026-12-14  <!-- triaged: bulk -->
**Dev loop stage:** MCP Servers
**Layer:** Tooling

---

## What it does

An MCP server for Windows desktop automation, with a safe default mode and a separate, locally
-gated "Full Access" mode an operator must explicitly grant before the agent can take
unrestricted control of the desktop.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the CATALOG
"Overlaps with" cell (`nuphus-mcp`, `DesktopCommanderMCP`, `browser-use`) and the repo's own
description. Sufficient to place the tool, not to confirm the safe-default/full-access gating
holds up under test.

## Triage note

Oldest-untriaged P3 backlog pick (no prior eval or triage stamp). Windows-specific desktop
automation with a named safety mode is a real differentiator from the general-purpose desktop
automation MCP servers already catalogued, but at ★47 and newly created there isn't yet a basis
for a redundancy SKIP against any one incumbent. Left at `discovery-log`.
