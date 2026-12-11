# Evaluation: GasChronoDAG

**Repo:** [GasYt/GasChronoDAG](https://github.com/GasYt/GasChronoDAG)
**Stars:** 28 | **Last updated:** 2026-12-09 (pushed) | **License:** Apache-2.0
**Last verified:** 2026-12-11
**Last triaged:** 2026-12-11  <!-- triaged: bulk -->
**Dev loop stage:** Outer Loop
**Layer:** Tooling

---

## What it does

A deterministic replay and bisect debugger (Apache-2.0, Go + WASM) for AI/MCP agent runs —
records LLM calls, tool calls, and file edits for offline replay and KV-cache break analysis.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the repo's own
description against the catalog's existing agent-observability/replay tools. Offline replay and
bisect of an agent's own tool-call trace is a distinct capability from this catalog's existing
`langfuse`/`agit`/`ltrace`-style observability entries, none of which offer deterministic replay
plus bisect specifically. That is sufficient to decide this lead is not clearly dominated, which
is all this verdict claims; it would not be sufficient to support an ADOPT, and this eval offers
none.

## Triage note

No catalogued incumbent clearly covers deterministic replay-and-bisect for agent runs, so this
isn't a defensible SKIP under the P3 band's eliminate-only authority. Left at `discovery-log`
for a future hands-on eval.

## Verdict

**discovery-log — tentative read** — notes above, not a recommendation.

_Triaged 2026-12-11 by the P3 backlog band._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [GasChronoDAG](https://github.com/GasYt/GasChronoDAG) | tool | Deterministic replay and bisect debugger (Apache-2.0, Go + WASM) for AI/MCP agent runs — records LLM calls, tool calls, and file edits for offline replay and KV-cache break analysis | A misbehaving agent run can't be replayed offline, branched to test a fix, or bisected to find the step that broke it, without re-paying for tokens | agit, ltrace, langfuse |
