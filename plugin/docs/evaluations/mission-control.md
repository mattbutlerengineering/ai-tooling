# Evaluation: mission-control

**Repo:** [builderz-labs/mission-control](https://github.com/builderz-labs/mission-control)
**Stars:** 6,600 | **Last updated:** 2026-12 (pushed) | **License:** MIT
**Last verified:** 2026-12-25
**Last triaged:** 2026-12-25  <!-- triaged: bulk -->
**Dev loop stage:** Implement
**Layer:** Infrastructure

---

## What it does

Self-hosted control plane (TypeScript/Next.js, SQLite) for dispatching tasks to, reviewing
runs from, and tracking spend across multiple agent runtimes (OpenClaw, Claude Code, Codex),
with web UI, CLI, MCP server, REST/OpenAPI, WebSocket, and SSE surfaces. Alpha software per
its own README.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the repo's
own README, license file, and commit/star counts, read via WebFetch (this session's `gh`
access is scoped to the ai-tooling repo only, so a direct API lookup of this repo was not
available).

## Triage note

New lead: a genuine dispatch/review/spend control plane, distinct from the existing
visibility-only sidebars (`claude-super-sidebar`, `agent-orchestration-standard`) and close
in framing to `paperclip` (same "agent company control plane" idea) but lighter — no
business-process governance, budgets-as-hard-stops, or multi-adapter gateway. Left at
`discovery-log`: a P2-style challenger to `paperclip` rather than a novel gap, but the two
differ enough (business governance vs. a lighter ops dashboard) that a mechanical SKIP would
be premature; the README's own "alpha, APIs may change" disclaimer and its paid
install-service upsell are both worth a human's read before any stronger verdict.

_Triaged 2026-12-25 by the daily discovery routine (today's new lead)._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [mission-control](https://github.com/builderz-labs/mission-control) | platform | Self-hosted control plane (MIT, TS/Next.js) dispatching tasks, reviewing runs, and tracking spend across agent runtimes | Running several agent runtimes has no shared dashboard to dispatch tasks, inspect runs, or track spend | claude-squad, paperclip, agent-orchestration-standard |
