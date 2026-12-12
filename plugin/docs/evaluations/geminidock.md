# Evaluation: geminidock

**Repo:** [hejingzhouai/geminidock](https://github.com/hejingzhouai/geminidock)
**Stars:** 226 | **Last updated:** 2026-12-12 (pushed) | **License:** MIT
**Last verified:** 2026-12-12
**Last triaged:** 2026-12-12  <!-- triaged: bulk -->
**Dev loop stage:** Implement
**Layer:** Tooling

---

## What it does

Turns the local macOS Gemini.app (task mode) into a zero-popup, purely background CLI
and MCP subagent, so Antigravity, Codex, Claude Code, or Cursor can call it directly
instead of a human copy-pasting between a chat window and a coding agent.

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

Overlaps with `gemlatch`, which does a similar job (turning a free Gemini session into
a scriptable subagent for a coding agent), but `gemlatch` is itself an un-adopted
`discovery-log` lead, not a STACK/catalog incumbent — there is no validated tool here
to call this redundant with. `triage.py` places it in P3 backlog with zero overlap
pressure for the same reason. Left at `discovery-log` for a real hands-on eval later,
which would also be the moment to compare it directly against `gemlatch`.

_Triaged 2026-12-12 by the P3 backlog band._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [geminidock](https://github.com/hejingzhouai/geminidock) | MCP server | Turns macOS Gemini.app into a zero-popup background subagent (MIT) reachable by CLI and MCP from Claude Code, Codex, Antigravity, or Cursor | Using Gemini.app's task mode alongside a paid coding agent means manual window-switching instead of a scriptable background subagent | gemlatch, duo, orca |
