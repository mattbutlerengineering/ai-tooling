# Evaluation: mission-control

**Repo:** [builderz-labs/mission-control](https://github.com/builderz-labs/mission-control)
**Stars:** 6,611 | **Last updated:** 2026-12-25 (pushed) | **License:** MIT
**Last verified:** 2026-12-26
**Last triaged:** 2026-12-26  <!-- triaged: bulk -->
**Dev loop stage:** Implement
**Layer:** Infrastructure
**Agents / harnesses:** agnostic

---

## What it does

A self-hosted control plane for dispatching tasks, reviewing runs, and tracking spend across OpenClaw, Claude Code, Codex, and other agent runtimes.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only — the GitHub description and repo metadata from today's daily discovery scan.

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
| Safety | neutral | Not exercised |
| Cost Efficiency | neutral | Not exercised |
| Verifiability | neutral | Not exercised |

## Triage note

Left at `discovery-log` (new lead). Closely overlaps `paperclip` (also a self-hosted control-plane-for-agent-fleets, already a lead) and `orca`/`claude-squad` — a human comparison across this cluster of control-plane tools would settle more than one lead at once. MIT, high stars, actively pushed; a reasonable P0/eval-runner candidate.

_Triaged 2026-12-26 by the daily discovery pass (bulk)._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [mission-control](https://github.com/builderz-labs/mission-control) | platform | Self-hosted control plane (MIT) dispatching tasks, reviewing runs, and tracking spend across OpenClaw, Claude Code, Codex, and other agent runtimes | Running several coding-agent runtimes has no single place to dispatch tasks, review runs, and track spend across them | paperclip, orca, claude-squad |
