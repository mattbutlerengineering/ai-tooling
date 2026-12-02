# Evaluation: screenbench

**Repo:** [xintu1314/screenbench](https://github.com/xintu1314/screenbench)
**Stars:** 168 | **Last updated:** 2026-12-02 (pushed) | **License:** MIT
**Last verified:** 2026-12-02
**Last triaged:** 2026-12-02  <!-- triaged: bulk -->
**Dev loop stage:** Review (UI design-system review)
**Layer:** Tooling

---

## What it does

A local MCP server giving Claude Code, Cursor, Codex, and Antigravity a visual
workbench for multi-screen UI design systems — a way for an agent to inspect
and compare a design system across several screens/breakpoints at once.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only:
the repo's own description and the CATALOG "Overlaps with" cell. That is
sufficient to check whether a named incumbent already covers the same job, not
to assess the tool's own behavior. It would not support an ADOPT, and this eval
offers none.

## Verdict

**discovery-log — tentative read** — brand-new lead (found in today's discovery
pass), never exercised.

## Triage note

The P3 backlog band carries this lead with zero overlap pressure. `ui-ux-pro-max`,
`oa-design`, and `Figma-Context-MCP` are cited as peers, but they are design
*knowledge*/component-recipe skills or a Figma-specific bridge, while
screenbench is a local, tool-agnostic visual workbench an agent calls directly
over MCP — a distinct, infrastructure-shaped tool worth a real look rather
than a bulk SKIP. Left at `discovery-log` for a real hands-on eval later.

_Triaged 2026-12-02 by the P3 backlog band._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [screenbench](https://github.com/xintu1314/screenbench) | MCP server | Local MCP visual workbench (MIT) for multi-screen UI design systems across Claude Code, Cursor, Codex, and Antigravity | Reviewing a UI design system across several screens/breakpoints has no local, agent-callable visual workbench | ui-ux-pro-max, oa-design, Figma-Context-MCP |
