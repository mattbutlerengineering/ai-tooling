# Evaluation: ast-grep

**Repo:** [ast-grep/ast-grep](https://github.com/ast-grep/ast-grep)
**Stars:** 17,180 | **Last updated:** 2026-12-23 (pushed) | **License:** MIT
**Last verified:** 2026-12-23
**Last triaged:** 2026-12-24  <!-- triaged: bulk -->
**Dev loop stage:** Plan
**Layer:** Tooling

---

## What it does

Fast Rust CLI built on tree-sitter for structural code search, linting, and AST rewriting across languages (MIT). Coding agents and scripts can match syntactic patterns instead of fragile regexes, inspect exact AST matches, and apply deterministic rewrites.

## How we tested it

**Evidence:** REVIEW

**Source-grounded inspection — NOT installed and NOT run hands-on.** Verified repository metadata (stars, license, archived status, push date, description) via `gh api` on 2026-12-23 for issue #671. No benchmark or rewrite run was executed here.

```bash
gh api repos/ast-grep/ast-grep --jq '{full_name,stars:.stargazers_count,license:(.license.spdx_id // "none"),pushed:.pushed_at[0:10],archived}'
# ast-grep/ast-grep · 17180 stars · MIT · pushed 2026-12-23 · archived: false
```

## What worked

- **Widely adopted structural search/rewrite engine.** 17.2K stars, MIT license, actively maintained (pushed 2026-12-23), and already cited in `CATALOG.md` as an overlap peer of `ts-morph`.
- **Polyglot tree-sitter foundation.** Matches code structure rather than raw text lines, avoiding false hits in comments and strings.

## What didn't work or surprised us

- **Syntax-level, not type-aware.** Unlike `ts-morph` or `openrewrite`, tree-sitter pattern matching lacks full cross-file type resolution.
- **Not exercised hands-on here.** Rewrite speed, rule ergonomics, and agent-invocation accuracy were not measured in this review.

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | + (claimed) | AST-aware matching avoids regex false positives in comments/strings; not type-aware. |
| Speed | + (claimed) | Native Rust CLI over tree-sitter; not benchmarked locally. |
| Maintainability | + (claimed) | Deterministic, reviewable YAML lint/rewrite rules instead of ad hoc edit scripts. |
| Safety | neutral | MIT licensed; dry-run/preview workflows reduce unintended bulk edits (unverified here). |
| Cost Efficiency | + (claimed) | Offloads bulk structural edits from iterative LLM token loops to deterministic transforms. |
| Verifiability | + (claimed) | Deterministic pattern matches produce reproducible diffs that humans can inspect directly. |

## Verdict

**discovery-log — tentative read** — Core polyglot structural search/lint/rewrite CLI (17.2K stars, MIT, active). Left at `discovery-log` pending a hands-on evaluation comparing agent-driven `ast-grep` rewrites against regex/LLM edits and `ts-morph`.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [ast-grep](https://github.com/ast-grep/ast-grep) | tool | Rust CLI for tree-sitter structural code search, linting, and AST rewriting across languages (MIT) | Regex search/replace breaks across formatting and syntax; want fast, deterministic structural queries and rewrites scripts and agents can run | ts-morph, openrewrite, comby, gritql |
