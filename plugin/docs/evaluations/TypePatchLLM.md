# Evaluation: TypePatchLLM

**Repo:** [Elfonie/TypePatchLLM](https://github.com/Elfonie/TypePatchLLM)
**Stars:** 38 | **Last updated:** 2026-12-12 (pushed) | **License:** ⚠️ no declared license
**Last verified:** 2026-12-12
**Last triaged:** 2026-12-12  <!-- triaged: bulk -->
**Dev loop stage:** Review
**Layer:** Tooling

---

## What it does

Recovers C and C++ type information locally inside Ghidra and lets a coding agent
query the saved structs over MCP, with no API key needed for the type-recovery step
itself.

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

`triage.py` places it in P3 backlog with zero overlap pressure: its named peers
(`ida-pro-mcp`, `Corvus`, `revelix`) are general-purpose reverse-engineering MCP
servers, none of which is a STACK pick, and none specifically does type recovery for
Ghidra the way this one claims to. No declared license also means it is not
independently adoptable as written, but that is a question for a real eval to confirm
(the license field could be missing rather than absent — see `refresh-metadata.py`'s
README/manifest fallback), not a mechanical P4 SKIP, since this is an MCP server
(run, not vendored) and the license bar in this pass's governing rules applies to
vendored skill/plugin artifacts. Left at `discovery-log` for a real hands-on eval
later.

_Triaged 2026-12-12 by the P3 backlog band._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [TypePatchLLM](https://github.com/Elfonie/TypePatchLLM) | MCP server | Recovers C/C++ types locally in Ghidra and lets a coding agent query saved structs over MCP (⚠️ no declared license), with no API key needed | Reverse-engineering a stripped binary with an agent means re-deriving struct/type information by hand each session | ida-pro-mcp, Corvus, revelix |
