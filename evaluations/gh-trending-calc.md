# Evaluation: gh-trending-calc

**Repo:** [moritzfuch1/gh-trending-calc](https://github.com/moritzfuch1/gh-trending-calc)
**Stars:** 40 | **Last updated:** 2026-12-07 (pushed) | **License:** MIT
**Last verified:** 2026-12-14
**Last triaged:** 2026-12-14  <!-- triaged: bulk -->
**Dev loop stage:** MCP Servers
**Layer:** Tooling

---

## What it does

A stdio MCP server that computes GitHub Trending daily/weekly velocity thresholds and a fork-ratio
skew check, plus a benchmark dataset, so an agent (or a human) can tell a genuinely trending repo
from one inflated by forking or brigading without eyeballing star counts by hand.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the CATALOG
"Overlaps with" cell (`mcp-github-trending`, `awesome-mcp-servers`) and the repo's own description.
Sufficient to place the tool, not to confirm the velocity/skew thresholds are well-calibrated.

## Triage note

Oldest-untriaged P3 backlog pick (no prior eval or triage stamp). Niche discovery-tooling MCP
server — mildly self-referential to this catalog's own discovery problem, but narrow (★40) with
no clear incumbent to call it redundant against. Left at `discovery-log`.
