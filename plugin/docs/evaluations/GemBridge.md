# Evaluation: GemBridge

**Repo:** [mingzi206-gh/GemBridge](https://github.com/mingzi206-gh/GemBridge)
**Stars:** 78 | **Last updated:** 2026-12-08 (pushed) | **License:** MIT
**Last verified:** 2026-12-08
**Last triaged:** 2026-12-08  <!-- triaged: bulk -->
**Dev loop stage:** MCP Servers
**Layer:** Infrastructure

---

## What it does

Bridges cloud AI clients — Gemini Web, Claude Web — to local repos over HTTPS: native Remote
MCP (`/mcp` + OAuth 2.1), a local MCP hub, a loopback console, and automatic checkpoints, in two
Python deps. Run with `uvx gembridge up`.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the CATALOG
one-liner and repo metadata from today's discovery pass. That is sufficient to place the lead,
not to judge the OAuth flow or hub behavior hands-on — it would not support an ADOPT, and this
eval offers none.

## Triage note

Left at `discovery-log`. Newly catalogued today; zero overlap pressure against a STACK pick.
Closest catalogued peers (`DesktopCommanderMCP`, `mac-developer-bridge`) bridge a chat client to
a local terminal/filesystem generically; GemBridge is narrower and specifically OAuth-gated
Remote MCP for Gemini Web/Claude Web — differentiated enough that a mechanical SKIP would be
premature.

_Triaged 2026-12-08 by the P3 backlog band (daily discovery pass)._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [GemBridge](https://github.com/mingzi206-gh/GemBridge) | MCP server | Bridges cloud AI clients — Gemini Web, Claude Web — to local repos over HTTPS (MIT), with native Remote MCP (OAuth 2.1), a local MCP hub, a loopback console, and automatic checkpoints in two Python deps | Cloud-hosted chat clients can't reach a local repo without a tunnel or a heavyweight bridge; want OAuth-gated Remote MCP plus a local hub in one small install | DesktopCommanderMCP, mac-developer-bridge, exeora |
