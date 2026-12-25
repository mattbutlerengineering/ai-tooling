# Evaluation: Acontext

**Repo:** [memodb-io/Acontext](https://github.com/memodb-io/Acontext)
**Stars:** 3,656 | **Last updated:** 2026-10-24 (pushed) | **License:** Apache-2.0
**Last verified:** 2026-12-25
**Last triaged:** 2026-12-25  <!-- triaged: bulk -->
**Dev loop stage:** Memory & Context
**Layer:** Tooling

---

## What it does

A skill-as-memory layer that distills what worked or failed in agent runs into editable Markdown skill files.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: repo metadata (`repo-metadata.json`) plus the CATALOG row. It would not support an ADOPT, and this eval offers none.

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

Left at `discovery-log`. The repo is archived (read-only since 2026-10); archived usually means moved, so this is not an auto-SKIP. This pass could not read other repositories to look for a successor (GitHub access outside this repo returned 403), so the successor check is still open. Not examined further.

_Triaged 2026-12-25 by the P1 successor-check band (bulk)._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [Acontext](https://github.com/memodb-io/Acontext) | tool | Skill-as-memory layer for agents (Apache-2.0, ★3.5K) — automatically distills what worked/failed from agent runs into editable Markdown **skill files** (you define the schema in `SKILL.md`); recall is by `get_skill`/`get_skill_file` tool use and progressive disclosure, not semantic top-k; export as ZIP, framework-agnostic (⚠️ archived 2026-10 — upstream is read-only) | Opaque vector/embedding memory is hard to inspect, debug, or correct; want learnings stored as plain, shareable skill files the agent reasons over | ACE, evolver, memU, pro-workflow, letta-code |
