# Evaluation: capsa

**Repo:** [svetlovtech/capsa](https://github.com/svetlovtech/capsa)
**Stars:** 46 | **Last updated:** 2026-12-05 (pushed) | **License:** Apache-2.0
**Last verified:** 2026-12-05
**Last triaged:** 2026-12-05  <!-- triaged: bulk -->
**Dev loop stage:** Reflect
**Layer:** Infrastructure

---

## What it does

A self-hosted memory and knowledge base for AI agents: OKF markdown bundles served over MCP
from one HelixDB server, searchable by meaning and by words with no LLM in the loop — the
agent decides what becomes knowledge.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: it rests
on the repo's own description, license, and star count, caught the week it was created. It
is sufficient for a first-pass catalog placement, not for a behavioral verdict.

## Triage note

Nothing structural bands this lead — no catalogued STACK pick is cited in its own overlaps,
it is not archived, and it is not vendored under a disqualifying license. A single-binary,
no-embeddings-required knowledge base is differentiated enough from the existing memory/KB
entries (kaas, daidocs) to deserve a real hands-on look. Left at `discovery-log`; stamped as
examined today.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [capsa](https://github.com/svetlovtech/capsa) | MCP server | Self-hosted memory and knowledge base for AI agents, served over MCP (Apache-2.0) | Standing up a knowledge base for agents usually means hosted infra or vector-DB setup; want one self-hosted binary searchable by meaning and by words | kaas, daidocs, OMEGA |
