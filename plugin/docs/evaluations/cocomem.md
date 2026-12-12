# Evaluation: cocomem

**Repo:** [cocoindex-io/cocomem](https://github.com/cocoindex-io/cocomem)
**Stars:** 20 | **Last updated:** 2026-12-12 (pushed) | **License:** Apache-2.0
**Last verified:** 2026-12-12
**Last triaged:** 2026-12-12  <!-- triaged: bulk -->
**Dev loop stage:** Memory & Context
**Layer:** Tooling

---

## What it does

A memory search tool for coding agents built on the premise that "the log is the
memory" — rather than standing up a separate memory store and ingestion pipeline, it
searches what the agent already logged, aiming to be cheap, fast, and reliable.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the
CATALOG one-liner, the repo's own description, and the CATALOG "Overlaps with" cell —
sufficient to check whether a named incumbent covers the same job, not to assess the
tool's own behaviour. It would not support an ADOPT, and this eval offers none.

## Verdict

**SKIP** — redundant with `claude-mem`. `claude-mem` is already an ADOPT/KEEP STACK
pick (MEASURED) solving the same job this lead advertises — persistent, searchable
memory for a coding agent across sessions — and is already installed and validated.
`cocomem`'s one-liner states no differentiation from that incumbent beyond "cheap,
fast, reliable," which `claude-mem` already is in practice. A second tool for the same
job earns nothing without a stated reason to prefer it.

_Triaged 2026-12-12 by the P2 challenger band._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [cocomem](https://github.com/cocoindex-io/cocomem) | tool | Gives a coding agent a cheap, fast, reliable memory search tool built on the idea that the log already is the memory (Apache-2.0) | Agent memory layers usually need a separate store and ingestion pipeline instead of searching what was already logged | claude-mem, OMEGA, mem0 |
