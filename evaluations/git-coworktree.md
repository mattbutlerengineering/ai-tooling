# Evaluation: git-coworktree

**Repo:** [dwisiswant0/git-coworktree](https://github.com/dwisiswant0/git-coworktree)
**Stars:** 118 | **Last updated:** 2026-11-30 (pushed) | **License:** Apache-2.0
**Last verified:** 2026-12-01
**Last triaged:** 2026-12-01  <!-- triaged: bulk -->
**Dev loop stage:** Implement (git worktree mechanics)
**Layer:** Tooling

---

## What it does

`git worktree`, but copy-on-write: instead of duplicating the full checkout onto disk for
each worktree, it uses APFS/btrfs/XFS copy-on-write cloning so a worktree per parallel
agent branch no longer costs a second copy of the working tree.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the
CATALOG one-liner, the repo's own description, and the CATALOG "Overlaps with" cell. That
is sufficient to check whether a named incumbent covers the same job, not to assess the
tool's own behaviour. It would not support an ADOPT, and this eval offers none.

## Verdict

**discovery-log — tentative read** — brand-new lead (found in today's discovery pass),
never exercised.

## Triage note

The P3 backlog band carries this lead with zero overlap pressure — `worktrunk` is cited
as a peer but is itself only a `discovery-log` candidate (STACK.md names it as "pending a
hands-on eval," not an adopted pick), so there is no STACK incumbent to SKIP this as
redundant against. `worktrunk` is a workflow CLI around worktrees; `git-coworktree`
solves a narrower, filesystem-level problem (disk duplication) that `worktrunk` does not
address. Left at `discovery-log` for a real hands-on eval later.

_Triaged 2026-12-01 by the P3 backlog band._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [git-coworktree](https://github.com/dwisiswant0/git-coworktree) | tool | `git worktree`, but copy-on-write on APFS, btrfs, and XFS (Apache-2.0) | A worktree per parallel agent branch duplicates the checkout on disk; want the isolation without the copy | worktrunk, kovra, fireworks-branch-killer |
