# Evaluation: gritql

**Repo:** [biomejs/gritql](https://github.com/biomejs/gritql)
**Stars:** 4,639 | **Last updated:** 2026-12-17 (pushed) | **License:** MIT
**Last verified:** 2026-12-23
**Last triaged:** 2026-12-26  <!-- triaged: bulk -->
**Dev loop stage:** Plan
**Layer:** Tooling

---

## What it does

Declarative query and rewrite language for searching, linting, and modifying code structurally (MIT), now hosted under `biomejs/gritql` (formerly `getgrit/gritql`).

## How we tested it

**Evidence:** REVIEW

**Source-grounded inspection — NOT installed and NOT run hands-on.** Verified canonical repository slug (`biomejs/gritql`), stars, license, archived status, push date, and description via `gh api` on 2026-12-23 for issue #671. No GritQL query or rewrite was executed locally.

```bash
gh api repos/getgrit/gritql --jq '{full_name,stars:.stargazers_count,license:(.license.spdx_id // "none"),pushed:.pushed_at[0:10],archived}'
# biomejs/gritql · 4639 stars · MIT · pushed 2026-12-17 · archived: false
```

## What worked

- **Expressive declarative query/rewrite language under Biome stewardship.** 4.6K stars, MIT license, active (pushed 2026-12-17).
- **Bridges linting and codemods.** A single pattern language can both flag violations and rewrite them deterministically.

## What didn't work or surprised us

- **Repo moved from `getgrit/gritql` to `biomejs/gritql`.** Older references still point at `getgrit/gritql`.
- **Not exercised hands-on here.** Pattern syntax learning curve, language coverage, and rewrite accuracy were not measured.

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | + (claimed) | Structural pattern matching avoids brittle regex rewrites; unmeasured locally. |
| Speed | neutral | Not benchmarked locally. |
| Maintainability | + (claimed) | Declarative patterns unify lint checks and automated migrations. |
| Safety | neutral | MIT licensed; dry-run/check modes help validate rewrites before applying. |
| Cost Efficiency | + (claimed) | Deterministic pattern execution avoids per-file LLM token spend. |
| Verifiability | + (claimed) | Self-contained declarative rules produce reproducible findings and diffs. |

## Verdict

**discovery-log — tentative read** — Active MIT declarative structural query/rewrite language (`biomejs/gritql`, 4.6K stars). Left at `discovery-log` pending a hands-on comparison against `ast-grep` for agent-authored lint rules and codemods.

## Triage note

Left at `discovery-log`. No STACK pick is cited in this row's overlaps (`ast-grep`, `comby`, `codemod`, `openrewrite` are none of them STACK incumbents), so this is not a P2 redundancy call. `gritql`'s declarative query-and-rewrite language, now under Biome stewardship, is a different authoring model than the imperative/CLI tools in the same cluster — not clearly dominated. Left for the P0/eval-runner lane.

_Triaged 2026-12-26 by the daily discovery pass (bulk)._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [gritql](https://github.com/biomejs/gritql) | tool | Declarative query and rewrite language for searching, linting, and modifying code structurally, now under Biome (MIT) | Writing imperative AST visitor scripts is verbose and brittle; want a concise declarative pattern language for lint rules and codemods | ast-grep, comby, codemod, openrewrite |
