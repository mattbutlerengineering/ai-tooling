# Evaluation: brain-recall

**Repo:** [0xTaoZ/brain-recall](https://github.com/0xTaoZ/brain-recall)
**Stars:** 29 | **Last updated:** 2026-12-06 (pushed) | **License:** MIT
**Last verified:** 2026-12-06
**Last triaged:** 2026-12-06  <!-- triaged: bulk -->
**Dev loop stage:** Reflect
**Layer:** Tooling

---

## What it does

Raw-RAG local memory framework for coding agents — a CLI plus MCP server giving Claude
Code, Codex, Gemini CLI, OpenCode, and Cursor a shared, zero-LLM-call memory of past
work, aimed at answering recurring questions without re-reading the whole codebase.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: it
rests on the repo's own description, license, and star count, caught two days after the
repo was created. That is sufficient for a first-pass catalog placement and overlap
check, not for a behavioral verdict on its "28 of 29" self-reported benchmark.

## Triage note

Brand new (created 2026-12-04). P3 backlog — no STACK pick cited in its own "Overlaps
with" cell, so no redundancy signal to act on either way. Left at `discovery-log`;
stamped as examined today.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [brain-recall](https://github.com/0xTaoZ/brain-recall) | tool | Raw-RAG local memory (MIT) for coding agents — zero-LLM recall across Claude Code, Codex, Gemini CLI, OpenCode, Cursor | Coding agents forget past sessions, and most memory recall layers need an LLM call or hosted backend to answer | cluede, onebrain-rooms, ownmem |
