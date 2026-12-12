# Evaluation: mcpfs

**Repo:** [leostera/mcpfs](https://github.com/leostera/mcpfs)
**Stars:** 36 | **Last updated:** 2026-12-11 (pushed) | **License:** ⚠️ no declared license
**Last verified:** 2026-12-12
**Last triaged:** 2026-12-12  <!-- triaged: bulk -->
**Dev loop stage:** MCP Servers
**Layer:** Infrastructure

---

## What it does

MCP filesystem tools and a server, self-hostable on Cloudflare Artifacts instead of
requiring a locally-run process.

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

`server-filesystem` is the protocol authors' own reference filesystem MCP server, but
it carries a `SKIP | REVIEW` verdict in this catalog, not an adopted incumbent — so
there is no validated tool to call this redundant with. `triage.py` agrees, placing it
in P3 backlog with zero overlap pressure. Left at `discovery-log` for a real hands-on
eval later; the differentiator worth checking then is the Cloudflare-Artifacts hosting
model, not basic filesystem MCP coverage.

_Triaged 2026-12-12 by the P3 backlog band._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [mcpfs](https://github.com/leostera/mcpfs) | MCP server | MCP filesystem tools and server (⚠️ no declared license), self-hostable on Cloudflare Artifacts | Giving an agent structured filesystem access without running a local process means standing up your own server | server-filesystem, DesktopCommanderMCP |
