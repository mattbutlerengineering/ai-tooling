# Evaluation: openuse

**Repo:** [mylesndavid/openuse](https://github.com/mylesndavid/openuse)
**Stars:** 19 | **Last updated:** 2026-12-10 (pushed) | **License:** MIT
**Last verified:** 2026-12-12
**Last triaged:** 2026-12-12  <!-- triaged: bulk -->
**Dev loop stage:** MCP Servers
**Layer:** Infrastructure

---

## What it does

Free, open-source computer use for any AI agent — generic desktop/computer-use control
not tied to one model vendor.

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

Overlaps `nuphus-mcp`, `open-computeruse`, and `DesktopCommanderMCP` in job (generic
computer-use control for an agent), but none of the named peers is a validated STACK
incumbent — `DesktopCommanderMCP` is a terminal+filesystem tool, a narrower job, and
the other two are themselves un-adopted leads. `triage.py` agrees, placing it in P3
backlog with zero overlap pressure. Left at `discovery-log`; the one-liner states no
differentiation from the other computer-use leads already catalogued, which a real
eval should compare directly rather than adopting on its own.

_Triaged 2026-12-12 by the P3 backlog band._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [openuse](https://github.com/mylesndavid/openuse) | tool | Free, open-source computer use for any AI agent (MIT) | Giving an arbitrary agent desktop/computer-use control usually means a proprietary tool or a hand-rolled bridge | nuphus-mcp, open-computeruse, DesktopCommanderMCP |
