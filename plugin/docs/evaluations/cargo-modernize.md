# Evaluation: cargo-modernize

**Repo:** [Dankosik/cargo-modernize](https://github.com/Dankosik/cargo-modernize)
**Stars:** 14 | **Last updated:** 2026-11-28 (pushed) | **License:** Apache-2.0
**Last verified:** 2026-12-02
**Last triaged:** 2026-12-02  <!-- triaged: bulk -->
**Dev loop stage:** Review
**Layer:** Process with a Tooling component (knowledge catalog + a read-only scanner)

---

## What it does

A version-accurate knowledge catalog of Rust modernization opportunities
spanning editions/APIs across Rust 1.64–1.100, packaged as an AI agent skill,
plus a fast read-only workspace scanner that flags which opportunities apply
to a given codebase.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only:
the repo's own description and the CATALOG "Overlaps with" cell. That is
sufficient to check whether a named incumbent already covers the same job, not
to assess the tool's own behavior. It would not support an ADOPT, and this eval
offers none.

## Verdict

**discovery-log — tentative read** — brand-new lead (found in today's discovery
pass), never exercised.

## Triage note

The P3 backlog band carries this lead with zero overlap pressure. `openrewrite`
and `rust-anything` are cited as peers, but both are general-purpose/multi-
language transformation engines, while cargo-modernize is a narrow,
version-pinned Rust-edition knowledge base with a read-only scanner rather
than a rewriter. That narrower, language-specific shape is differentiated
enough to deserve its own look rather than a bulk SKIP as redundant. Left at
`discovery-log` for a real hands-on eval later.

_Triaged 2026-12-02 by the P3 backlog band._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [cargo-modernize](https://github.com/Dankosik/cargo-modernize) | skill | Rust modernization knowledge catalog (Apache-2.0) plus a read-only workspace scanner spanning Rust 1.64–1.100 | Modernizing a Rust codebase to current idioms means manually tracking which edition/API changes apply across 36 releases | openrewrite, rust-anything, ts-morph |
