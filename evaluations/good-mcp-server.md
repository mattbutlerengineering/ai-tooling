# Evaluation: good-mcp-server

**Repo:** [glassray/good-mcp-server](https://github.com/glassray/good-mcp-server)
**Stars:** 40 | **Last updated:** 2026-12-04 (pushed) | **License:** MIT
**Last verified:** 2026-12-07
**Last triaged:** 2026-12-07  <!-- triaged: bulk -->
**Dev loop stage:** MCP Servers
**Layer:** Tooling

---

## What it does

An agent skill that audits, fixes, and tests an MCP server, so agents pick the
right tool, keep the rules that matter, and can't do damage through it.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only:
repo metadata plus the CATALOG "Overlaps with" cell. That is sufficient to place
the lead against its closest catalog peers, not to support any verdict, and none
is offered here.

## Triage note

Newly discovered and catalogued today (★40, MIT). Overlaps `mcp-migrate`,
`agnix`, and `mcp-audit-tool` — none of which is a STACK pick, so this doesn't
band as a P2 challenger. Those peers mostly audit MCP server *configs* for
security/spec issues; this one claims to additionally fix and test behavior,
which is a plausible differentiator worth a real look. Left at `discovery-log`.

_Triaged 2026-12-07 by the daily discovery-and-triage routine (bulk,
eliminate-only)._
