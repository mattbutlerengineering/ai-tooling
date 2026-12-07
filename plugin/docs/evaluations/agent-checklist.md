# Evaluation: agent-checklist

**Repo:** [Froredion/agent-checklist](https://github.com/Froredion/agent-checklist)
**Stars:** 23 | **Last updated:** 2026-12-05 (pushed) | **License:** Apache-2.0
**Last verified:** 2026-12-07
**Last triaged:** 2026-12-07  <!-- triaged: bulk -->
**Dev loop stage:** Outer Loop
**Layer:** Tooling

---

## What it does

A checklist of what your Claude Code, Codex, Gemini CLI, opencode, and Cursor
sessions are working on — sessions named for what they do, with a ping when one
finishes, fails, or needs you.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only:
repo metadata plus the CATALOG "Overlaps with" cell. That is sufficient to place
the lead against its closest catalog peers, not to support any verdict, and none
is offered here.

## Triage note

Newly discovered and catalogued today (★23, Apache-2.0). Overlaps
`claude-super-sidebar`, `shoulder`, and `agent-board` — none of which is a STACK
pick, so this doesn't band as a P2 challenger. Its differentiator against that
cluster is the attention/ping model (named sessions, alert on finish/fail/need-you)
rather than a live visual dashboard, which is a plausible real difference worth a
look. Left at `discovery-log`.

_Triaged 2026-12-07 by the daily discovery-and-triage routine (bulk,
eliminate-only)._
