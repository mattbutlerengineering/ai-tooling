# Evaluation: deskuse

**Repo:** [huuufu/deskuse](https://github.com/huuufu/deskuse)
**Stars:** 55 | **Last updated:** 2026-12-08 (pushed) | **License:** MIT
**Last verified:** 2026-12-12
**Last triaged:** 2026-12-12  <!-- triaged: bulk -->
**Dev loop stage:** MCP Servers
**Layer:** Infrastructure

---

## What it does

Lets Gemini, Claude, ChatGPT, or any MCP client operate a Windows PC — a native Rust
executable with zero Python/Node runtime dependency.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the
CATALOG one-liner, the repo's own description, and the CATALOG "Overlaps with" cell —
sufficient to check whether a named incumbent covers the same job, not to assess the
tool's own behaviour. It would not support an ADOPT, and this eval offers none.

## Verdict

**discovery-log — tentative read** — brand-new lead (found in today's discovery pass),
never exercised.

## Triage note

Heavily overlaps `open-computeruse` and `nuphus-mcp` in job (Windows/desktop computer
use over MCP), but neither is a validated STACK incumbent — both are themselves
un-adopted `discovery-log` leads, so there is no incumbent to call this redundant with.
`triage.py` agrees, placing it in P3 backlog with zero overlap pressure. Left at
`discovery-log`; a real eval would want to compare it directly against
`open-computeruse` and `nuphus-mcp` rather than adopt all three.

_Triaged 2026-12-12 by the P3 backlog band._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [deskuse](https://github.com/huuufu/deskuse) | MCP server | Lets Gemini, Claude, ChatGPT, or any MCP client operate a Windows PC (MIT) — native Rust .exe, zero Python/Node | Automating a Windows desktop for an agent usually means a Python/Node runtime dependency and per-model wiring | open-computeruse, nuphus-mcp, DesktopCommanderMCP |
