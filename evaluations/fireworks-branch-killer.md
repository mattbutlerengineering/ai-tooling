# Evaluation: fireworks-branch-killer

**Repo:** [yizhiyanhua-ai/fireworks-branch-killer](https://github.com/yizhiyanhua-ai/fireworks-branch-killer)
**Stars:** 22 | **Last updated:** 2026-11-30 (pushed) | **License:** MIT
**Last verified:** 2026-12-01
**Last triaged:** 2026-12-01  <!-- triaged: bulk -->
**Dev loop stage:** Implement (worktree/branch hygiene)
**Layer:** Tooling

---

## What it does

A zero-dependency, deterministic engine for cleaning up stale git worktrees and dead
feature branches, plus a 7-harness AI agent skill wrapping the same logic so an agent can
run the cleanup itself across harnesses.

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
no incumbent to SKIP this as redundant against. `worktrunk` manages worktrees for
parallel agent work; this tool's job is hygiene/cleanup of *stale* worktrees and branches,
which is a different, narrower problem `worktrunk` does not claim to solve. Left at
`discovery-log` for a real hands-on eval later.

_Triaged 2026-12-01 by the P3 backlog band._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [fireworks-branch-killer](https://github.com/yizhiyanhua-ai/fireworks-branch-killer) | tool | Zero-dependency Git worktree and feature-branch hygiene engine (MIT) plus a 7-harness AI agent skill | Stale worktrees and dead feature branches pile up across harnesses with nothing automatically cleaning them up | worktrunk, git-coworktree, kovra |
