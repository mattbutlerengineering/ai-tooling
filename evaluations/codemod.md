# Evaluation: codemod

**Repo:** [codemod/codemod](https://github.com/codemod/codemod)
**Stars:** 1,150 | **Last updated:** 2026-12-22 (pushed) | **License:** Apache-2.0
**Last verified:** 2026-12-23
**Last triaged:** 2026-12-25  <!-- triaged: bulk -->
**Dev loop stage:** Plan
**Layer:** Tooling

---

## What it does

Polyglot codemod CLI (formerly `codemod-com/codemod`) for scaffolding, sharing, and running multi-step code transformations of any size, with first-class `ast-grep` support (Apache-2.0).

## How we tested it

**Evidence:** REVIEW

**Source-grounded inspection — NOT installed and NOT run hands-on.** Verified canonical repository slug (`codemod/codemod`), stars, license, archived status, push date, and description via `gh api` on 2026-12-23 for issue #671. No codemod was scaffolded or run locally.

```bash
gh api repos/codemod-com/codemod --jq '{full_name,stars:.stargazers_count,license:(.license.spdx_id // "none"),pushed:.pushed_at[0:10],archived}'
# codemod/codemod · 1150 stars · Apache-2.0 · pushed 2026-12-22 · archived: false
```

## What worked

- **Multi-step orchestration with `ast-grep` integration.** Packages repeatable migrations rather than leaving one-off scripts scattered across PRs.
- **Permissive and active.** Apache-2.0, 1,150 stars, pushed 2026-12-22.

## What didn't work or surprised us

- **Repo moved from `codemod-com/codemod` to `codemod/codemod`.** Older links and docs still cite the former slug.
- **Not exercised hands-on here.** Workflow reliability, registry quality, and execution speed were not measured.

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | + (claimed) | Structured multi-step transforms with `ast-grep` support aim to keep migrations repeatable; unverified here. |
| Speed | neutral | Not benchmarked locally. |
| Maintainability | + (claimed) | Shareable, versioned codemods beat disposable migration scripts. |
| Safety | neutral | Apache-2.0 licensed; third-party registry packages require the usual review before execution. |
| Cost Efficiency | + (claimed) | Deterministic transform reuse avoids re-prompting an LLM for every file in a migration. |
| Verifiability | + (claimed) | Codemod steps and resulting diffs are inspectable and reproducible. |

## Verdict

**discovery-log — tentative read** — Active Apache-2.0 polyglot codemod runner/scaffolder (`codemod/codemod`, 1,150 stars) with first-class `ast-grep` support. Left at `discovery-log` pending a hands-on evaluation on a real multi-step migration.

## Triage note

Left at `discovery-log` (P3 backlog — `ast-grep` is not itself a STACK pick, so this is
not a P2 challenger): a significant standalone multi-step codemod runner with no
hands-on comparison yet against `ast-grep`/`openrewrite`/`jscodeshift`; a mechanical
SKIP would be premature.

_Triaged 2026-12-25 by the daily discovery routine._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [codemod](https://github.com/codemod/codemod) | framework | Polyglot codemod CLI and registry for scaffolding, sharing, and running multi-step transforms with first-class ast-grep support (Apache-2.0) | Large framework migrations mix ad hoc scripts with manual edits; want repeatable, shareable multi-step codemods with ast-grep integration | ast-grep, openrewrite, jscodeshift, ts-morph |
