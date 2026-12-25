# Evaluation: Oria

**Repo:** [Audrey-cn/Oria](https://github.com/Audrey-cn/Oria)
**Stars:** 200 | **Last updated:** 2026-12-24 (pushed) | **License:** AGPL-3.0
**Last verified:** 2026-12-24
**Last triaged:** 2026-12-24  <!-- triaged: bulk -->
**Dev loop stage:** Implement
**Layer:** Tooling

---

## What it does

A local-first, Electron/TypeScript desktop workbench for coding agents. It runs tasks
in parallel Git worktrees and adds a review step — diff review and file verification —
before a task's changes are considered done.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only — the
GitHub description, topics, and repo metadata. ⚠️ AGPL-3.0: this is a desktop
application you would *run*, not a skill/plugin vendored (copied) into a consuming
repo, so the copyleft term does not by itself disqualify it the way it would a vendored
skill — but it is still a material fact for anyone considering redistributing or
modifying it.

## What worked

- N/A — not run hands-on.

## What didn't work or surprised us

- N/A — not run hands-on.

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | neutral | Not exercised |
| Speed | neutral | Not exercised |
| Maintainability | neutral | Not exercised |
| Safety | + (plausible, unverified) | A review/verify step before delivery could catch bad agent output, but unmeasured here |
| Cost Efficiency | neutral | Not exercised |
| Verifiability | neutral | Not exercised |

## Triage note

Left at `discovery-log` (P3 backlog) — newly catalogued today, not archived. It overlaps
the `herdr`/`claude-squad`/`shift` cluster conceptually (parallel-worktree agent
management), but the only STACK pick in that cluster is `claude-squad`, a TUI rather
than a desktop workbench with Oria's built-in diff-review/verify step — different
enough in shape that an eliminate-only pass should not SKIP it as a pure redundancy
call. Left open rather than banded P2.

_Triaged 2026-12-24 by the P3 backlog band._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [Oria](https://github.com/Audrey-cn/Oria) | tool | ⚠️ AGPL-3.0 — local-first desktop workbench (Electron/TypeScript) running coding-agent tasks in parallel Git worktrees, with diff review and file verification before delivery | Running several coding-agent tasks in parallel worktrees has no desktop workbench reviewing diffs and verifying files before they're delivered | herdr, claude-squad, shift, VelaTerm |
