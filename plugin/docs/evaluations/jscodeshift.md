# Evaluation: jscodeshift

**Repo:** [meta/jscodeshift](https://github.com/meta/jscodeshift)
**Stars:** 10,056 | **Last updated:** 2026-12-21 (pushed) | **License:** MIT
**Last verified:** 2026-12-23
**Last triaged:** 2026-12-26  <!-- triaged: bulk -->
**Dev loop stage:** Plan
**Layer:** Tooling

---

## What it does

The canonical JavaScript/TypeScript codemod toolkit (formerly `facebook/jscodeshift`, MIT), wrapping `recast` to preserve formatting while running parallel AST transform workers over large JS/TS repositories.

## How we tested it

**Evidence:** REVIEW

**Source-grounded inspection — NOT installed and NOT run hands-on.** Verified canonical repository slug (`meta/jscodeshift`), stars, license, archived status, push date, and description via `gh api` on 2026-12-23 for issue #671. No transform was executed locally.

```bash
gh api repos/facebook/jscodeshift --jq '{full_name,stars:.stargazers_count,license:(.license.spdx_id // "none"),pushed:.pushed_at[0:10],archived}'
# meta/jscodeshift · 10056 stars · MIT · pushed 2026-12-21 · archived: false
```

## What worked

- **Industry-standard JS/TS codemod ecosystem.** 10K stars, MIT license, active (pushed 2026-12-21); many framework migration guides ship ready-made `jscodeshift` transforms agents can invoke deterministically.
- **Formatting preservation via `recast`.** Minimizes unrelated diff noise during large refactors.

## What didn't work or surprised us

- **JS/TS only and untyped ASTs.** Does not cover non-JS languages and lacks the full type-checker ergonomics of `ts-morph`.
- **Not exercised hands-on here.** Transform authoring ergonomics and parallel worker throughput were not measured.

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | + (claimed) | AST transforms avoid regex syntax corruption across JS/TS files; untyped without extra tooling. |
| Speed | + (claimed) | Parallel worker runner over JS/TS codebases; unmeasured here. |
| Maintainability | + (claimed) | Formatting-preserving transforms keep bulk migration diffs small and reviewable. |
| Safety | neutral | MIT licensed; dry-run mode helps verify before writing. |
| Cost Efficiency | + (claimed) | Reuses deterministic transforms instead of paying LLM tokens per file. |
| Verifiability | + (claimed) | Deterministic transform scripts and minimal diffs are straightforward to test and review. |

## Verdict

**discovery-log — tentative read** — Established JS/TS codemod runner (`meta/jscodeshift`, 10K stars, MIT). Left at `discovery-log` pending a hands-on comparison against `ts-morph` and `ast-grep` on a representative JS/TS migration.

## Triage note

Left at `discovery-log`. No STACK pick is cited in this row's overlaps (`ts-morph`, `codemod`, `ast-grep`, `openrewrite` are none of them STACK incumbents), so this is not a P2 redundancy call. `jscodeshift` is the canonical JS/TS-specific codemod runner with the largest install base and ecosystem of ready-made transforms in this cluster — not dominated by the more general polyglot tools (`comby`, `gritql`). Left for the P0/eval-runner lane.

_Triaged 2026-12-26 by the daily discovery pass (bulk)._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [jscodeshift](https://github.com/meta/jscodeshift) | tool | JavaScript/TypeScript codemod runner over recast AST transforms (MIT) | Bulk JS/TS refactors via regex or LLM edits risk formatting churn and syntax breakage; want deterministic AST transform workers | ts-morph, codemod, ast-grep, openrewrite |
