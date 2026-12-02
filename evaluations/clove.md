# Evaluation: clove

**Repo:** [pierre-borckmans/clove](https://github.com/pierre-borckmans/clove)
**Stars:** 73 | **Last updated:** 2026-12-02 (pushed) | **License:** MIT
**Last verified:** 2026-12-02
**Last triaged:** 2026-12-02  <!-- triaged: bulk -->
**Dev loop stage:** Implement (git worktree mechanics)
**Layer:** Tooling

---

## What it does

Copy-on-write git worktrees that arrive with their dependencies already
installed, so a new worktree for a parallel agent branch doesn't need a fresh
install step before work can start.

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

The P3 backlog band carries this lead with zero overlap pressure. `git-coworktree`
and `worktrunk` are the closest peers and both already give copy-on-write
isolation; clove's distinguishing claim is that dependencies are already
installed in the new worktree, which `git-coworktree`'s own row does not
claim. That is a real, checkable difference rather than a bulk-SKIP-as-
redundant case, so it's left for a real hands-on eval that specifically
checks whether the "dependencies already installed" claim holds up and how it
differs mechanically from git-coworktree's copy-on-write approach.

_Triaged 2026-12-02 by the P3 backlog band._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [clove](https://github.com/pierre-borckmans/clove) | tool | Copy-on-write git worktrees (MIT) with dependencies already installed | A worktree per parallel agent branch means re-running the dependency install every time; want it already there | git-coworktree, worktrunk, kovra |
