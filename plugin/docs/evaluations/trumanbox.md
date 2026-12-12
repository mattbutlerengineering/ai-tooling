# Evaluation: trumanbox

**Repo:** [NicolasCarrasco/trumanbox](https://github.com/NicolasCarrasco/trumanbox)
**Stars:** 32 | **Last updated:** 2026-12-12 (pushed) | **License:** Apache-2.0
**Last verified:** 2026-12-12
**Last triaged:** 2026-12-12  <!-- triaged: bulk -->
**Dev loop stage:** Verify
**Layer:** Tooling

---

## What it does

A self-hosted browser hypervisor for AI agents — many isolated, already-signed-in
Chromium desktops running on one server, reachable through a single MCP endpoint for
any agent.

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

Named peers (`groundhog`, `vercel-sandbox`, `browser-use`) are each a discovery-log
lead or a sandboxing platform for a different job (code execution, not a fleet of
signed-in browser profiles); none is a validated STACK incumbent covering "many
isolated signed-in browser desktops behind one MCP endpoint" specifically.
`triage.py` agrees, placing it in P3 backlog with zero overlap pressure. Left at
`discovery-log` for a real hands-on eval later.

_Triaged 2026-12-12 by the P3 backlog band._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [trumanbox](https://github.com/NicolasCarrasco/trumanbox) | tool | Self-hosted browser hypervisor for AI agents (Apache-2.0) — many isolated, signed-in Chromium desktops on one server, one MCP endpoint for any agent | Giving several agents their own signed-in browser sessions means hand-rolling isolated Chrome profiles with no shared MCP endpoint | groundhog, vercel-sandbox, browser-use |
