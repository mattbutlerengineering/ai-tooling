# Evaluation: LibCST

**Repo:** [Instagram/LibCST](https://github.com/Instagram/LibCST)
**Stars:** 1,979 | **Last updated:** 2026-12-18 (pushed) | **License:** MIT / PSF dual-license (GitHub SPDX returns `NOASSERTION`)
**Last verified:** 2026-12-23
**Last triaged:** 2026-12-26  <!-- triaged: bulk -->
**Dev loop stage:** Plan
**Layer:** Tooling

---

## What it does

Concrete syntax tree (CST) parser, serializer, and codemod framework for Python that preserves comments, whitespace, and exact source formatting while offering AST-like ergonomics.

## How we tested it

**Evidence:** REVIEW

**Source-grounded inspection — NOT installed and NOT run hands-on.** Verified repository metadata and raw `LICENSE` text via `gh api` on 2026-12-23 for issue #671. Confirmed contributions are MIT-licensed with a subset of stdlib-derived parser files dual-licensed MIT and PSF (explaining GitHub's `NOASSERTION` SPDX result). No codemod was run locally.

```bash
gh api repos/Instagram/LibCST --jq '{full_name,stars:.stargazers_count,license:(.license.spdx_id // "none"),pushed:.pushed_at[0:10],archived}'
# Instagram/LibCST · 1979 stars · NOASSERTION · pushed 2026-12-18 · archived: false
gh api repos/Instagram/LibCST/license --jq '.content' | base64 -d | head -n 6
# All contributions towards LibCST are MIT licensed. Some Python files ... dual licensed (both MIT and PSF).
```

## What worked

- **Lossless Python round-tripping.** Unlike stdlib `ast`, LibCST preserves comments, indentation, and formatting during codemods.
- **Permissive licensing and active maintenance.** MIT (plus MIT/PSF dual-licensed stdlib-derived parser files), 1,979 stars, pushed 2026-12-18.

## What didn't work or surprised us

- **GitHub SPDX reports `NOASSERTION`.** Because of the mixed MIT/PSF notice in `LICENSE`, automated license checks need the manual clarification above.
- **Python only, and not exercised hands-on here.** Codemod speed and ergonomics were not measured locally.

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | + (claimed) | Full concrete syntax tree avoids syntax corruption and preserves comments/formatting on rewrite. |
| Speed | neutral | Not benchmarked locally. |
| Maintainability | + (claimed) | Formatting-preserving Python codemods keep review diffs minimal and clean. |
| Safety | neutral | MIT / PSF permissive dual-license (verified from LICENSE text). |
| Cost Efficiency | + (claimed) | Deterministic Python transforms replace repetitive LLM editing passes. |
| Verifiability | + (claimed) | Deterministic CST visitors produce reproducible diffs. |

## Verdict

**discovery-log — tentative read** — Established lossless Python CST/codemod framework (`Instagram/LibCST`, 2.0K stars, MIT/PSF). Left at `discovery-log` pending a hands-on evaluation on a real Python refactoring task against `ast-grep` and stdlib `ast`.

## Triage note

Left at `discovery-log`. No STACK pick is cited in this row's overlaps (`openrewrite`, `ast-grep`, `ts-morph`, `comby` are none of them STACK incumbents), so this is not a P2 redundancy call. `LibCST`'s Python-specific, formatting-preserving concrete syntax tree is a different mechanism from the polyglot structural tools in the same cluster and not clearly dominated by any of them. GitHub's `NOASSERTION` SPDX read is already explained in this eval's own "How we tested it" section (MIT + PSF dual-license on a subset of files), so it is not a P4 mechanical-skip candidate. Left for the P0/eval-runner lane.

_Triaged 2026-12-26 by the daily discovery pass (bulk)._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [LibCST](https://github.com/Instagram/LibCST) | framework | Concrete syntax tree parser, serializer, and codemod framework for Python that preserves formatting and comments (MIT / PSF dual-license) | Python `ast` drops comments and whitespace on round-trip; want deterministic Python codemods that preserve exact formatting | openrewrite, ast-grep, ts-morph, comby |
