# Evaluation: agent-board

**Repo:** [timschmidtt/agent-board](https://github.com/timschmidtt/agent-board)
**Stars:** 4 | **Last updated:** 2026-12-03 (pushed) | **License:** MIT
**Last verified:** 2026-12-05
**Last triaged:** 2026-12-05  <!-- triaged: bulk -->
**Dev loop stage:** Outer Loop
**Layer:** Tooling

---

## What it does

Live mission control for multi-agent sessions in the OpenCode terminal UI — a sidebar,
resizable agent column, or full-screen board showing every agent's state, activity
timeline, context usage, and findings. Read-only by design.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: it rests
on the repo's own description, license, and star count, caught two days after the repo was
created. It is sufficient for a first-pass catalog placement, not for a behavioral verdict.

## Triage note

Nothing structural bands this lead — no catalogued STACK pick is cited in its own overlaps,
it is not archived, and it is not vendored under a disqualifying license. It is small (★4)
but fills a real gap: the existing multi-agent dashboards (claude-super-sidebar,
agent-orchestration-standard) target Claude Code/Codex, not OpenCode's own terminal UI. Left
at `discovery-log` for a real eval if it keeps developing; stamped as examined today.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [agent-board](https://github.com/timschmidtt/agent-board) | plugin | Live mission-control sidebar (MIT) for multi-agent sessions in the OpenCode terminal UI | Running several agents in OpenCode gives no at-a-glance view of each one's state, activity timeline, context usage, or findings | claude-super-sidebar, agent-orchestration-standard, lot-map |
