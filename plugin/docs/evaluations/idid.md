# Evaluation: idid

**Repo:** [useidid/idid](https://github.com/useidid/idid)
**Stars:** 20 | **Last updated:** 2026-12-14 (pushed) | **License:** MIT
**Last verified:** 2026-12-14
**Last triaged:** 2026-12-14  <!-- triaged: bulk -->
**Dev loop stage:** Outer Loop
**Layer:** Tooling

---

## What it does

A local-first Node/SQLite tool that reads AI coding sessions across machines and agents (Claude
Code, Codex, "agy") into one database. It gives a Today timeline, day/week/month calendar,
repository breakdown, a 12-week activity heatmap, and — once connected to a local CLI agent — four
structured review perspectives (habits & rules, time & focus, decisions & trade-offs, blockers),
every conclusion linked back to the originating transcript turns. Ships a local MCP server too.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the repo's
README and online demo description. Sufficient to place the tool against catalogued session-log
peers, not to confirm the review perspectives are useful in practice.

## Triage note

New today (P3 backlog). Adjacent to `bar-observatory`, `peek`, and `tracecrate` (session-log
tooling) but angled at reflective review/insight rather than cost or trace debugging — closer to a
work journal than an observability dashboard. Differentiated enough from the existing session-log
cluster to be worth a real look rather than a mechanical SKIP; left at `discovery-log`.
