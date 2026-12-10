# Evaluation: eling

**Repo:** [withabdul/eling](https://github.com/withabdul/eling)
**Stars:** 69 | **Last updated:** n/a (not checked via API; this session's GitHub access is repo-scoped) | **License:** Apache-2.0
**Last verified:** 2026-12-10
**Last triaged:** 2026-12-10  <!-- triaged: bulk -->
**Dev loop stage:** Memory & Context
**Layer:** Tooling

---

## What it does

A local-first, high-recall long-term memory engine for coding agents: a single
SQLite-backed Rust binary, so recall doesn't depend on a hosted backend or an LLM
call.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only:
repo metadata plus the CATALOG "Overlaps with" cell. That is sufficient for the
SKIP below, which turns on *redundancy with a catalogued incumbent*, not on the
tool's behaviour — a question the overlap answers directly. It would not support
an ADOPT, and this eval offers none.

## Verdict

**SKIP** — redundant with `claude-mem`. `claude-mem` is already a STACK pick
(ADOPT, MEASURED) covering persistent memory with semantic search, timeline, and
knowledge-graph recall across sessions — the same job `eling` targets (long-term
memory for coding agents). `eling`'s architecture (single local binary, no
hosted/LLM-call recall path) is a real implementation difference, but it is a
different way to do the same job the incumbent already covers, not a different job.
At 69 stars with no documented capability `claude-mem` lacks, there is nothing here
to weigh against the incumbent. Revisit if a later look surfaces a capability gap
`claude-mem` genuinely doesn't cover.

_Triaged 2026-12-10 by the P2 challenger band._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [eling](https://github.com/withabdul/eling) | MCP server | Local-first, high-recall long-term memory engine for coding agents (Apache-2.0, Rust, SQLite-backed single binary) | Coding agents lose long-term context across sessions, and most memory layers need a hosted backend or an LLM call to recall it | claude-mem, cluede, brain-recall |
