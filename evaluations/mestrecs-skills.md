# Evaluation: mestrecs/skills

**Repo:** [mestrecs/skills](https://github.com/mestrecs/skills)
**Stars:** 5 | **Last updated:** 2026-11-27 (pushed) | **License:** MIT
**Last verified:** 2026-11-29
**Last triaged:** 2026-11-29  <!-- triaged: bulk -->
**Dev loop stage:** Implement
**Layer:** Process

---

## What it does

An agent skill for running parallel AI coding-agent chats on one repo without collisions: a git
worktree per chat, a test queue, a PR each, cross-model review, and a merge queue — for Claude
Code, Codex, and Gemini CLI.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the CATALOG
one-liner and repo metadata plus the catalog's "Overlaps with" cell. That is sufficient for a SKIP
that turns on *redundancy with catalogued incumbents*, not on the tool's behaviour. It would not
support an ADOPT, and this eval offers none.

## Verdict

**SKIP** — redundant with `groundcrew` and `pullboard`. The worktree-per-task dispatch half of
this skill is `groundcrew`'s job (dispatch a task backlog to local agents, one sandboxed git
worktree per task); the test-queue/verify/merge-queue half is `pullboard`'s job (agents claim
spec items in their own worktree, run the repo's gate command, a different agent verifies before
accepting). Between the two, this is the single most crowded category in the catalog — dozens of
worktree-orchestration tools already cover this exact combination — and mestrecs/skills (5 stars,
a skill rather than a standalone tool) adds nothing differentiated beyond what groundcrew+pullboard
already cover together.

_Triaged 2026-11-29 by the daily discovery pass (today's new leads)._
