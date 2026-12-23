# Evaluation: trace-mcp

**Repo:** [nikolai-vysotskyi/trace-mcp](https://github.com/nikolai-vysotskyi/trace-mcp)
**Stars:** 211 | **Last updated:** 2026-12-23 (pushed); latest release v3.48.1 (2026-12-20) | **License:** MIT
**Last verified:** 2026-12-23
**Last triaged:** 2026-11-12  <!-- triaged: bulk -->
**Dev loop stage:** Plan / Implement (code understanding before and during a change); touches Review (CI change-impact reports) and Reflect (decision memory)
**Layer:** Tooling (a queryable code-graph index served over MCP)

---

## What it does

Catalog one-liner: *"Local-first framework-aware code graph over MCP — cross-language change-impact, task context, and code-linked decision memory in one tool call."* (The earlier `"~42 minutes"` slogan has been removed from upstream's README.)

Mechanically, trace-mcp builds a **framework-aware, cross-language dependency graph** of a codebase once (tree-sitter symbol extraction → cross-file resolution via PSR-4 / ES modules / Python modules / Vue + Inertia bridges / Blade inheritance / ORM relations → optional LSP enrichment), stores it in `~/.trace-mcp/`, keeps it incrementally fresh via a file watcher, and exposes it through MCP. Instead of the agent issuing dozens of Read/Grep/Glob calls to reconstruct structure every turn, it calls a graph tool once. The headline capability is `get_change_impact` (reverse-dependency blast radius across languages) and `get_task_context` / `get_feature_context` (an "optimal code subgraph" for a described task). Beyond plain symbol lookup, it claims **framework-aware edges** — e.g. it understands that `Inertia::render('Users/Show')` links a PHP controller to a Vue page, that `@Injectable()` creates a DI edge, that `$user->posts()` maps to a `posts` table reconstructed from migrations. It layers on **code-linked decision memory** (mines Claude Code / Codex JSONL session logs for decisions and links them to symbols), **cross-session intelligence** (`get_wake_up`, `plan_turn`, `search_sessions` over FTS5), **security scanning** (OWASP/taint), **subproject/cross-service impact**, **CI/PR change-impact reports**, and the *same engine over markdown vaults* (Obsidian/Logseq — `[[wikilinks]]` become graph edges). It also ships an Electron desktop app with a GPU graph explorer over the same index.

The project advertises 81 framework integrations across ~80 languages and ~170 tools. It self-describes as "the recomputation → reuse layer for AI systems."

## How we tested it

**Evidence:** REVIEW

**Source-grounded inspection — NOT run against a live MCP client and NOT benchmarked hands-on.** Initially inspected v1.43.1 on 2026-06-22 (shallow clone, README, `src/analytics/benchmark.ts`, `SECURITY.md`, `AGENTS.md`, `hooks/trace-mcp-guard.sh`). Re-checked live via `gh api` on 2026-12-23 following maintainer issue #585: verified `src/telemetry/usage-ping.ts` (daily anonymous usage ping added in v1.47.0), `benchmarks/pr-context/dataset.json` and the current README benchmark section (60 merged PRs across external repos; `"~42 minutes"` removed), and closed fix `nikolai-vysotskyi/trace-mcp#889` (2026-09-04). We still did **not** run `npx tsx scripts/bench-pr-context.ts`, did not wire it into Claude Code, and did not independently reproduce any token or time figure. Every benchmark figure below is cited as the **project's own published claim**.

```bash
gh api repos/nikolai-vysotskyi/trace-mcp --jq '{stars,license:.license.spdx_id,pushed:.pushed_at[0:10],archived}'
# 211 stars · MIT · pushed 2026-12-23 · archived: false
gh api 'repos/nikolai-vysotskyi/trace-mcp/releases?per_page=3' --jq '.[] | "\(.tag_name) \(.published_at[0:10])"'
# v3.48.1 (2026-12-20)
gh api repos/nikolai-vysotskyi/trace-mcp/issues/889 --jq '{state,title,closed_at:.closed_at[0:10]}'
# closed 2026-09-04 — fix(hooks): let Bash fall back when trace-mcp is unreachable (TRA-845)
gh api repos/nikolai-vysotskyi/trace-mcp/contents/src/telemetry/usage-ping.ts
gh api repos/nikolai-vysotskyi/trace-mcp/contents/benchmarks/pr-context/dataset.json
```

## What worked

- **Genuinely mature for an 88-star project.** This is not a thin repo. v1.43.1 on npm, a 144 KB CHANGELOG, 624 test files, CI + CodeQL + Semgrep + OpenSSF Scorecard badges, Dependabot, a security policy with path-traversal / symlink-escape / secret-file exclusion controls, and a release-please pipeline. Maturity is far above the "thin → SKIP" bar.
- **The core idea is sound and matches a real failure mode.** Agents *do* re-read hot files 5–15× per task and re-derive structure every turn. Serving a precomputed graph over MCP is the right architecture, and it's the same bet codegraph (ADOPT) makes.
- **Framework-aware cross-language edges are a real differentiator.** The PHP→Vue (Inertia), DI (`@Injectable()`), and ORM→migration→table reconstruction are capabilities plain symbol-graph tools (and codegraph as described) don't claim. If they work as advertised, `get_change_impact` crossing a PHP/Vue boundary is materially better than grep.
- **Local-first with opt-out anonymous telemetry.** Index lives in `~/.trace-mcp/`, never inside the repo; ONNX embeddings run offline by default with no API keys; the whole footprint is one deletable directory. Since **v1.47.0 (2026-08-09)**, trace-mcp sends at most one anonymous daily active-install ping via GA4 Measurement Protocol (`src/telemetry/usage-ping.ts`): locally generated UUID, version, Node major, platform, country derived from timezone (no IP), MCP client name and primary model, repo count (no names/paths), machine class (arch, cores, whole GB RAM, OS version), tool preset and count, new-install/version-change flag, and four aggregate counters (tool calls, estimated tokens saved, daemon starts, unclean restarts). No IP, paths, repo names, query content, or code. Suppressed when `CI` is set, and disabled via `TRACE_MCP_TELEMETRY=off` or `"telemetry": { "usage_ping": false }` in `~/.trace/.config.json`.
- **Honest benchmark methodology in the source.** `src/analytics/benchmark.ts` openly labels itself a "SYNTHETIC ESTIMATOR, not a real measurement harness" producing "upper-bound estimates," and the README's token table is explicitly the tool's *own* TS/Vue codebase under structured tasks, with "expect 40–50% on mixed production workloads" stated plainly. The transparency is better than most.
- **Real Claude Code integration depth.** `trace-mcp init` wires the MCP client, adds a routing block to CLAUDE.md/AGENTS.md, and (Claude Code only) can install a PreToolUse guard hook and tweakcc system-prompt rewrites. The catalog's most Claude-Code-native code-graph entry.

## What didn't work or surprised us

- **The earlier `"~42 minutes"` slogan has been removed and replaced by an external-repo PR-context benchmark (still not independently re-run here).** In our 2026-06-22 review, `"~42 minutes"` appeared once in README prose with no derivation. Upstream removed it and added `benchmarks/pr-context/dataset.json` + `scripts/bench-pr-context.ts`, pinning 60 merged PRs across `hono`, `axios`, `express`, `requests`, `flask`, and `got`. The current README (checked 2026-12-23) reports a median **1,732 input tokens** with trace-mcp vs **13,595** for diff + touched files (**86.9% less**, counted with `gpt-tokenizer`; the maintainer's 2026-09-04 note in #585 cited an earlier run of 1,326 vs 13,595 / 90.6%). It discloses 10 PRs where the index did not pay off (2 cost more than reading files outright, 2 lost a changed-symbol body, 6 saved <50%) and reports 174/176 non-wrapper changed-symbol bodies arrived. Treat these as reproducible vendor-published figures until independently re-run.
- **Anonymous opt-out telemetry was added in v1.47.0.** Our original `"no telemetry"` note is no longer accurate; see the `Local-first with opt-out anonymous telemetry` bullet above. Note that the baked-in GA4 credentials are public by design (per `src/telemetry/usage-ping.ts` / `SECURITY.md`), so aggregate counts are unauthenticated/inflatable.
- **Scope sprawl is a risk.** ~182 tools, 91 framework integrations, 81 languages, decision memory, cross-session intelligence, security scanning, subprojects, CI reports, a desktop app, *and* markdown-vault indexing — broad surface area to maintain, even as the repo matured to v3.48.1 (211 stars as of 2026-12-23).
- **The guard hook can hard-block native tools (dead-daemon fallback fixed in #889).** Level 3/4 enforcement installs a PreToolUse hook that, in `strict` mode, *denies* Read/Grep/Glob on source files and redirects to trace-mcp. Default is `advisory` (warn, allow). Six `Bash` deny sites previously failed to check whether trace-mcp was reachable, leaving no fallback when the daemon died; fixed in `nikolai-vysotskyi/trace-mcp#889` (2026-09-04). Stale-index risk in `strict` mode remains.
- **180+ tools is a lot of MCP surface.** Exposing many tools inflates the tool-list context budget and can confuse routing — partly why the project leans on presets, CLAUDE.md routing rules, and a guard hook.
- **Adoption is still modest (211 stars as of 2026-12-23).** Release cadence and test coverage are high, but the community footprint is still relatively small.
- **Not verified hands-on here.** Neither the PR-context benchmark nor the framework edges were independently executed in this evaluation.

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | + (claimed) | Framework-aware cross-language impact analysis and graph-derived task context should reduce wrong-file exploration and missed dependencies; upstream benchmark reports 174/176 non-wrapper changed-symbol bodies arrived (2 markdown headings missed), unverified here. |
| Speed | + (claimed) | One `get_task_context` / `get_change_impact` call replaces sequential Read/Grep ops — fewer round-trips; unverified here. |
| Maintainability | + | CI/PR change-impact reports, dead-code/test-gap detection, and decision memory help keep changes scoped and rationale recorded. Adds an external index + optional guard hook to the toolchain. |
| Safety | neutral / − | Local-first index with path-traversal/symlink/secret controls; opt-out anonymous daily usage ping via GA4 since v1.47.0 (`TRACE_MCP_TELEMETRY=off`, suppressed in `CI`). Dead-daemon fallback for `Bash` deny sites was fixed in #889 (2026-09-04); `strict` guard mode still denies native tools on source files. |
| Cost Efficiency | + (claimed) | Upstream's pinned 60-PR external-repo benchmark reports 1,732 vs 13,595 median input tokens (86.9% less, `gpt-tokenizer`, 10 non-paying PRs disclosed); not independently re-run here. |
| Verifiability | neutral | Pinned benchmark dataset (`benchmarks/pr-context/dataset.json`) and reproduction script improve checkability, though results remain unverified locally. |

## Verdict

**discovery-log — tentative read**

trace-mcp is a surprisingly mature, well-engineered, local-first code-graph MCP server whose core thesis — serve a precomputed framework-aware graph instead of letting the agent re-read the repo every turn — is exactly right and well-targeted at the Plan/Implement bottleneck. Its real differentiator over [codegraph](https://github.com/colbymchenry/codegraph) (ADOPT) and [code-context-engine](https://github.com/elara-labs/code-context-engine) is **framework-aware cross-language edges** (PHP↔Vue via Inertia, DI graphs, ORM→migration schema reconstruction) plus code-linked decision memory and deep Claude Code integration. **Adopt it conditionally on framework-heavy, multi-language stacks it explicitly supports** (Laravel/Vue/Inertia, NestJS, Django, Rails, etc.) where those edges pay off — and run `npx trace-mcp benchmark .` on your own repo to see real numbers before committing.

It is **not** an unconditional ADOPT like codegraph because: (1) while the earlier `"~42 minutes"` slogan is gone and upstream now publishes a reproducible 60-PR external-repo benchmark (1,732 vs 13,595 median tokens, 86.9% less), we have not yet independently re-run it hands-on; (2) it carries broad scope (~182 tools, 91 integrations) at modest adoption (211 stars as of 2026-12-23); (3) anonymous opt-out telemetry (GA4 daily ping) was added in v1.47.0; and (4) the strict guard hook denies native tools — keep it in `advisory` mode (dead-daemon `Bash` fallback was fixed in #889). It is **not SKIP**: the repo is substantial, honestly documented (including publishing 10 PRs where the benchmark did not pay off), MIT-licensed, and the framework-edge capability genuinely extends the catalog. Re-evaluate toward ADOPT after independently running the benchmark on a real polyglot project.

## Triage note

Left at `discovery-log`, not SKIPped — this evaluation says so directly:
**"It is *not* SKIP"**, on the grounds that the repo is substantial, honestly documented,
MIT-licensed, and that framework-aware cross-language edges genuinely extend what
[`codegraph`](https://github.com/colbymchenry/codegraph) (STACK) offers.

Updated 2026-12-23 for [#585](https://github.com/mattbutlerengineering/ai-tooling/issues/585):
corrected the stale `"no telemetry"` claim (opt-out GA4 daily ping since v1.47.0), noted that
`"~42 minutes"` was removed and replaced by a pinned 60-PR external-repo benchmark (not yet
independently re-run here), and noted the `Bash` dead-daemon fallback fix in upstream #889.
Verdict intentionally left unchanged per #585 (no ask to move the verdict).

_Triaged 2026-08-04, re-examined 2026-11-12 (no change) by the P2 challenger band ([#265](https://github.com/mattbutlerengineering/ai-tooling/issues/265))._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [trace-mcp](https://github.com/nikolai-vysotskyi/trace-mcp) | MCP server | Local-first framework-aware code graph over MCP — cross-language change-impact, task context, and code-linked decision memory in one tool call | Agents recompute structure every turn (re-read/re-grep the repo) and are framework-blind to cross-language edges (PHP↔Vue, DI, ORM→schema) | codegraph, code-context-engine, SocratiCode, gortex, Serena (graph navigation); MemPalace / claude-mem (decision memory) |
