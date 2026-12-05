# Evaluation: cluede

**Repo:** [dwisiswant0/cluede](https://github.com/dwisiswant0/cluede)
**Stars:** 24 | **Last updated:** 2026-12-04 (pushed) | **License:** Apache-2.0
**Last verified:** 2026-12-05
**Last triaged:** 2026-12-05  <!-- triaged: bulk -->
**Dev loop stage:** Reflect
**Layer:** Tooling

---

## What it does

Lossless, searchable local memory for Claude Code sessions — a tool that keeps session
history on disk and makes it queryable instead of letting it vanish when the chat ends.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: it rests
on the repo's own description, license, and star count, caught the day after the repo was
created. It is sufficient for a first-pass catalog placement and overlap check, not for a
behavioral verdict.

## Triage note

Brand new (created 2026-12-04) and cites `claude-mem` — already an ADOPT in STACK — in its
own "Overlaps with" cell, which puts it in the P2 challenger band. SKIPping a tool as
"redundant" one day after it was discovered, with no hands-on look at what "lossless" means
in practice versus claude-mem's semantic-search approach, would be a premature judgment call
this lane isn't equipped to make. Left at `discovery-log` for a real eval if it keeps
developing; stamped as examined today.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [cluede](https://github.com/dwisiswant0/cluede) | tool | Lossless, searchable local memory for Claude Code sessions (Apache-2.0) | Claude Code session history isn't searchable or durable, so past work and decisions get lost once a chat ends | claude-mem, ownmem, ai-memory |
