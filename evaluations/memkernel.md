# Evaluation: MemKernel

**Repo:** [flufy3d/MemKernel](https://github.com/flufy3d/MemKernel)
**Stars:** 260 | **Last updated:** 2026-12-23 (pushed) | **License:** MIT
**Last verified:** 2026-12-26
**Last triaged:** 2026-12-26  <!-- triaged: bulk -->
**Dev loop stage:** Implement
**Layer:** Infrastructure
**Agents / harnesses:** agnostic

---

## What it does

A fixed-size 128KB memory for AI agents implemented in C++, with no database and no PyTorch dependency. The README claims it cut DeepSeek's input tokens by 98.6% while matching the baseline score on 100 long-memory questions; those numbers are self-reported and unverified here.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only — the GitHub description and repo metadata from today's daily discovery scan. The 98.6%-fewer-tokens claim is quoted as self-reported, not measured.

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

Left at `discovery-log` (new lead). MIT. Distinct from `claude-mem`/`OMEGA`/`cocomem` in approach — a no-database, no-ML-framework, fixed-size C++ memory rather than a semantic-search/knowledge-graph layer — and aimed at agent memory generally rather than coding-agent sessions specifically. Token-savings claim is self-reported and would need the token-savings-protocol before any stronger verdict.

_Triaged 2026-12-26 by the daily discovery pass (bulk)._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [MemKernel](https://github.com/flufy3d/MemKernel) | tool | Fixed-size 128KB memory for AI agents in C++ (MIT), no database or PyTorch, claims 98.6% fewer input tokens at equal score on a 100-question long-memory benchmark (self-reported) | Agent memory layers usually need a database or ML framework dependency; want a small, dependency-free fixed-size memory | cocomem, claude-mem, brain-recall |
