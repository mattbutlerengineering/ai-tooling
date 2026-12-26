# Evaluation: comby

**Repo:** [comby-tools/comby](https://github.com/comby-tools/comby)
**Stars:** 2,701 | **Last updated:** 2026-12-22 (pushed) | **License:** Apache-2.0
**Last verified:** 2026-12-23
**Last triaged:** 2026-12-26  <!-- triaged: bulk -->
**Dev loop stage:** Plan
**Layer:** Tooling

---

## What it does

Language-aware structural search-and-replace CLI supporting nearly every programming language via balanced delimiter, string, and comment parsing without requiring full language grammars (Apache-2.0).

## How we tested it

**Evidence:** REVIEW

**Source-grounded inspection — NOT installed and NOT run hands-on.** Verified repository metadata (stars, license, archived status, push date, description) via `gh api` on 2026-12-23 for issue #671. No rewrite was executed locally.

```bash
gh api repos/comby-tools/comby --jq '{full_name,stars:.stargazers_count,license:(.license.spdx_id // "none"),pushed:.pushed_at[0:10],archived}'
# comby-tools/comby · 2701 stars · Apache-2.0 · pushed 2026-12-22 · archived: false
```

## What worked

- **Broad language reach with tiny pattern syntax.** Handles nested parentheses/braces, strings, and comments across languages that may lack a dedicated AST parser.
- **Permissive and active.** Apache-2.0, 2,701 stars, pushed 2026-12-22.

## What didn't work or surprised us

- **Weaker than full AST / type-aware parsers.** Structural hole matching is coarser than tree-sitter (`ast-grep`) or compiler APIs (`ts-morph`, `openrewrite`).
- **Not exercised hands-on here.** False-match rates and execution speed were not measured.

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | + (claimed) | Aware of strings, comments, and balanced delimiters; coarser than full AST/type resolution. |
| Speed | neutral | Not benchmarked locally. |
| Maintainability | + (claimed) | Concise rewrite templates are easier to inspect than sprawling regexes. |
| Safety | neutral | Apache-2.0 licensed; dry-run diff review recommended for bulk edits. |
| Cost Efficiency | + (claimed) | Deterministic CLI rewrites avoid repetitive LLM editing loops. |
| Verifiability | + (claimed) | Explicit match/rewrite rules produce reproducible diffs. |

## Verdict

**discovery-log — tentative read** — Lightweight polyglot structural search-and-replace CLI (`comby-tools/comby`, 2.7K stars, Apache-2.0). Left at `discovery-log` pending a hands-on comparison against `ast-grep` on non-standard or mixed-language files.

## Triage note

Left at `discovery-log`. No STACK pick is cited in this row's overlaps (`ast-grep`, `gritql`, `openrewrite`, `sem` are none of them STACK incumbents), so this is not a P2 redundancy call. `comby`'s pitch — structural matching without a full grammar, across nearly every language — is distinct from the type-aware/AST-native tools in the same cluster (`ast-grep`, `jscodeshift`, `LibCST`); not clearly dominated. Left for the P0/eval-runner lane.

_Triaged 2026-12-26 by the daily discovery pass (bulk)._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [comby](https://github.com/comby-tools/comby) | tool | Language-aware structural search-and-replace CLI supporting nearly every language without full grammar setup (Apache-2.0) | Regex edits mishandle nested delimiters and comments across polyglot repos; want lightweight structural matching and rewriting | ast-grep, gritql, openrewrite, sem |
