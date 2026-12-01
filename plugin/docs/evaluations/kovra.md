# Evaluation: kovra

**Repo:** [Bersulang/kovra](https://github.com/Bersulang/kovra)
**Stars:** 5 | **Last updated:** 2026-11-30 (pushed) | **License:** MIT
**Last verified:** 2026-12-01
**Last triaged:** 2026-12-01  <!-- triaged: bulk -->
**Dev loop stage:** Implement (parallel worktree process management)
**Layer:** Tooling

---

## What it does

A local process control center for parallel development — spins up isolated git
worktree environments for several agent workstreams at once without port collisions
between them.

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
as a peer but is itself only a `discovery-log` candidate (not a STACK pick), so there is
no incumbent to SKIP this as redundant against. `worktrunk`'s own one-liner doesn't claim
port-conflict handling for several simultaneously-running worktrees, which is this tool's
stated differentiator. Very low star count (5) and unverified claims, so this is weak
signal either way — left at `discovery-log` rather than guessed at either direction.

_Triaged 2026-12-01 by the P3 backlog band._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [kovra](https://github.com/Bersulang/kovra) | tool | Local process control center (MIT) for parallel development — isolated git worktree environments with zero port conflicts | Running several agent worktrees side by side means manually assigning ports and tracking which process owns which | worktrunk, git-coworktree, fireworks-branch-killer |
