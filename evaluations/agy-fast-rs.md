# Evaluation: agy-fast-rs

**Repo:** [PyModel/agy-fast-rs](https://github.com/PyModel/agy-fast-rs)
**Stars:** 132 | **Last updated:** 2026-12-25 (pushed) | **License:** other (unrecognised by GitHub)
**Last verified:** 2026-12-25
**Last triaged:** 2026-12-25  <!-- triaged: bulk -->
**Dev loop stage:** Implement
**Layer:** Tooling

---

## What it does

A pure-Rust MCP server and plugin for Google Antigravity that batches searches, edits, reads and checks into fewer calls. The README claims 93% fewer tokens for outlines and a 20.7x faster warm search than the TypeScript agy-fast; those numbers are self-reported and unverified here.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only — the GitHub description and repo metadata from the daily discovery scan (repo created 2026-12-18).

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

Left at \`discovery-log\` (P3). Newly catalogued; the license is not an SPDX-recognised one, so a human should read it before any adoption call. Closest peer is the already catalogued \`agy-fast\` (the TypeScript original it benchmarks against), so a later redundancy call belongs with that eval. Benchmark figures are self-reported and not examined.

_Triaged 2026-12-25 by the daily discovery pass (bulk)._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [agy-fast-rs](https://github.com/PyModel/agy-fast-rs) | plugin | ⚠️ license "other" — pure-Rust MCP server and plugin batching searches, edits and reads for Google Antigravity | Antigravity spends extra turns and tokens on separate search/read/edit calls; a no-Node batching layer claims to cut them (self-reported benchmarks) | agy-fast, agy-staff, antiglaude |
