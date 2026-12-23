# Evaluation: factory (browser-use)

**Repo:** [browser-use/factory](https://github.com/browser-use/factory)
**Stars:** 59 | **Last updated:** 2026-12-17 (pushed) | **License:** MIT
**Last verified:** 2026-12-19
**Last triaged:** 2026-12-19  <!-- triaged: bulk -->
**Dev loop stage:** Implement
**Layer:** Tooling

---

## What it does

A system that coordinates a team of Claude Code and Codex agents to do real software
delivery work on your own Linux VMs: you file a task with a front-desk agent, workers
build the change, get an independent review, and open a pull request; when a human
decision is needed the tool posts a card in a web app. It is scoped to software-delivery
tasks (bug fixes through merged PRs, approving releases), not a general AI-agent-building
framework, and it needs several paid accounts (~$215/mo) plus GitHub.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: repo
metadata and a README read. Sufficient to place it against catalogued peers, not to
confirm the review/approval pipeline works as described.

## Triage note

Overlaps `vibe-kanban` (dispatch/track multiple coding agents) and `software-factory-harness`
(full-SDLC agent harness), and cites a human-approval card UI similar to `CallBoard`'s shared
task board — pressure 2 in `next-evals.py`'s scoring, but none of the cited peers is a named
STACK incumbent doing the identical job (independent review + PR + human-approval web app in
one system). No disqualifying license. Left at `discovery-log` for a real hands-on eval.

_Triaged 2026-12-19 by the P3 backlog band._
