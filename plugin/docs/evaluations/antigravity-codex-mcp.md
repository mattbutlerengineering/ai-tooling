# Evaluation: antigravity-codex-mcp

**Repo:** [poliucode/antigravity-codex-mcp](https://github.com/poliucode/antigravity-codex-mcp)
**Stars:** 93 | **Last updated:** 2026-12-05 (pushed) | **License:** MIT
**Last verified:** 2026-12-06
**Last triaged:** 2026-12-06  <!-- triaged: bulk -->
**Dev loop stage:** Implement
**Layer:** Infrastructure

---

## What it does

A local MCP server exposing OpenAI Codex as a tool inside Google's Antigravity
Orchestrator, plus a live monitor for MCP App calls — lets Antigravity dispatch work to
Codex as a subagent without a hand-rolled bridge.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: it
rests on the repo's own description, license, and star count. That is sufficient for a
first-pass catalog placement and overlap check, not for a behavioral verdict.

## Triage note

Brand new. P3 backlog — no STACK pick cited in its own "Overlaps with" cell. Narrow,
Antigravity-specific integration; left at `discovery-log` for a real eval if it keeps
developing. Stamped as examined today.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [antigravity-codex-mcp](https://github.com/poliucode/antigravity-codex-mcp) | MCP server | Local MCP server (MIT) exposing OpenAI Codex plus a live MCP-App monitor inside Google's Antigravity Orchestrator | Running Codex as a subagent inside Antigravity has no local MCP bridge or way to watch MCP App calls live | agy-staff, agy-fast, modelcontextprotocol/servers |
