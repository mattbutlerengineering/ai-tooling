# Evaluation: pm-handoff

**Repo:** [mx-otmakhov/pm-handoff](https://github.com/mx-otmakhov/pm-handoff)
**Stars:** 6 | **Last updated:** 2026-12-06 (pushed) | **License:** MIT
**Last verified:** 2026-12-12
**Last triaged:** 2026-12-12  <!-- triaged: bulk -->
**Dev loop stage:** Memory & Context
**Layer:** Tooling

---

## What it does

Keeps project memory in Markdown + Git so any AI agent can pick up a project where the
last session left off, instead of losing the working context a human would normally
hand off verbally.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the
CATALOG one-liner, the repo's own description, and the CATALOG "Overlaps with" cell —
sufficient to check whether a named incumbent covers the same job, not to assess the
tool's own behaviour. It would not support an ADOPT, and this eval offers none.

## Verdict

**SKIP** — redundant with `claude-mem`, `beads`. Both are already ADOPT/KEEP STACK
picks (MEASURED) solving the same job this lead advertises — persistent project memory
that survives a session handoff — and both are already installed and validated. A
git-tracked Markdown memory file is also the exact shape of several existing
Memory & Context catalog entries (`ownmem`, `ai-memory`, `OpenLtm`); this is a crowded
niche with two measured incumbents already in STACK and no stated differentiation from
either.

_Triaged 2026-12-12 by the P2 challenger band._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [pm-handoff](https://github.com/mx-otmakhov/pm-handoff) | tool | Project memory (MIT) kept in Markdown + Git, so any AI agent can pick up a project where the last session left off | Switching agents or sessions on a project loses the working context a human would normally hand off verbally | claude-mem, beads, agentmemory |
