# Evaluation: git-mq

**Repo:** [stefanpenner/git-mq](https://github.com/stefanpenner/git-mq)
**Stars:** 145 | **Last updated:** 2026-12-16 (pushed) | **License:** MIT
**Last verified:** 2026-12-16
**Last triaged:** 2026-12-16  <!-- triaged: bulk -->
**Dev loop stage:** Ship
**Layer:** Tooling

---

## What it does

Local PRs, stacked worktrees, and a merge queue kept entirely in Git refs — lets coding agents land several branches through a git-native queue instead of a hosted PR/merge-queue service.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the
repo's description and search metadata (GitHub search API). Sufficient to place it
against catalogued git-landing peers, not to confirm its behaviour.

## Verdict

**discovery-log — tentative read** — not exercised; overlaps catalogued git worktree/landing tools (gitai, worktrunk — a STACK pick — and kovra), differentiator is a merge queue and stacked local PRs kept in Git refs rather than worktree isolation or compare-and-swap landing.

_Triaged 2026-12-16 by the daily discovery pass. Left at `discovery-log`: it overlaps `worktrunk`, a STACK pick, but worktrunk's job is worktree isolation while git-mq's is a merge queue and stacked PRs — different enough functions that a redundancy SKIP would be the wrong call; it needs a hands-on eval before any verdict._
