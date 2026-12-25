# Evaluation: jscpd

**Repo:** [kucherenko/jscpd](https://github.com/kucherenko/jscpd)
**Stars:** 6,739 | **Last updated:** 2026-12-23 (pushed) | **License:** MIT
**Last verified:** 2026-12-23
**Last triaged:** 2026-12-25  <!-- triaged: bulk -->
**Dev loop stage:** Review
**Layer:** Tooling
**Agents / harnesses:** agnostic (standalone Rust CLI, stdio MCP server, LSP server, GitHub Action, pre-commit hook, and portable `SKILL.md` pack)

---

## What it does

Copy/paste and code-duplication detector rewritten as a self-contained Rust engine (`v5.4.4`) supporting 224 language formats — plus opt-in Type-2/Type-3/Type-4 clone detection, dead-code scanning (`--dead-code` / standalone `basta`), complexity hotspots, git-history trends, a 0–100 health score, boundary rules, a token-efficient `ai` reporter, an LSP server (`--lsp`), and a stdio MCP server (`--mcp`).

Mechanically, jscpd tokenizes each file using language-aware comment/string rules (using the `oxc` parser for JS/TS/JSX/TSX and section-aware extraction for Vue, Svelte, Astro, Markdown, and Razor) and finds repeated token sequences via rolling Rabin-Karp hashing. Default runs report exact (Type-1) clones only. Opt-in passes add renamed/literal-normalized clones (`--ignore-identifiers`, `--ignore-literals`, Type-2), gap-merged or normalized-AST function similarity (`--max-gap-lines`, `--similarity`, Type-3), and experimental local/API embedding similarity (`--semantic`, `--compare`, Type-4). Critically for CI and agent Review/Verify gates, `--baseline-from-ref origin/main --fail-on-new-clones 0` (and `--changed`) gates **only newly introduced clones** instead of failing on legacy duplication, and `--reporters ai` emits compact path-compressed locations (upstream reports ~79% fewer tokens than `console`).

## How we tested it

**Evidence:** REVIEW

**Source-grounded review — not run hands-on.** We cloned `kucherenko/jscpd` to `/tmp/eval-sandbox/jscpd` and audited its Rust workspace, license/advisory config, HTTP/model-download code, MCP server, pre-commit hook, GitHub Action, AI docs, and bundled agent skills directly. We did **not** compile, install, or execute `jscpd`: `cargo` and `rustc` are absent in this environment, no prebuilt `jscpd` binary or `node_modules/` exists in the clone, and we performed no external registry installs (`jscpd` / `cpd` were read from upstream `rust/package.json` and `pyproject.toml` only, not verified against npm/PyPI/crates.io offline). Consequently, we did **not** run or independently verify upstream's speed/token benchmarks.

### Safety Gate audit (source-grounded)

- **Telemetry & analytics:** **None found.** Searching across all Rust crates (`rust/crates/**/*.rs`) shows zero telemetry, analytics, crash-reporting, or phone-home clients. The only promotional output is a tip/OpenCollective sponsor URL on interactive TTYs, automatically suppressed by `--no-tips`, `CI`, or `JSCPD_NO_TIPS`.
- **Network calls & strict opt-in semantics:**
  - Core duplication, `--dead-code`, `--complexity`, `--summary`, `--health`, `--dashboard`, `--history`, `--mcp`, and `--lsp` are **100% offline/local** with zero network calls.
  - Network code exists **only** in `cpd-semantic` (`ureq` 3, opt-in `--semantic` / `--compare` / `--semantic-download`). Per `docs/ai-ready.md`, `--mcp` **never** auto-downloads an embedding model; missing models return `semantic` under `unavailable`.
  - Model downloads (`rust/crates/cpd-semantic/src/embed/models.rs`) verify **both exact byte size and pinned SHA-256 checksums**, rejecting and discarding mismatched files before atomic commit. Default host is `https://huggingface.co` (overridable via `HF_ENDPOINT`).
- **Credentials & repo-config exfiltration hardening (`rust/crates/cpd-semantic/src/embed/http.rs`):**
  - API keys are **never** read from `.jscpd.json` — only from the `JSCPD_SEMANTIC_API_KEY` env var (`cli.rs` L904 explicitly errors otherwise).
  - If a repo's shared config file sets `semantic.url` to a non-loopback host, jscpd **refuses to send code** unless `--semantic` was explicitly passed on the CLI, **and still withholds `JSCPD_SEMANTIC_API_KEY`** (`key_withheld`).
  - `JSCPD_SEMANTIC_API_KEY` is **refused over plain `http://`** to any non-loopback host (must be HTTPS or loopback).
- **MCP / LSP transport & subprocesses:** In v5, both `--mcp` and `--lsp` are **stdio-only** (no listening TCP ports, no HTTP server; v4 HTTP server lives on the separate `master-v4` branch). `compare_folders` enforces paths within configured scan roots. `Command::new` usage in `cpd` is limited to `git` (`testing.rs`), `node` (`compare/html.rs`), and LSP client spawn helper (`lsp/server.rs`).
- **Supply chain & licensing:** `LICENSE` is MIT (`Copyright (c) 2013-2024 Andrey Kucherenko`). `rust/deny.toml` enforces a permissive-only license allowlist (`MIT`, `Apache-2.0`, `BSL-1.0`, `BSD-2/3`, `ISC`, `Unicode-*`, `OpenSSL`, `Zlib`, `CDLA-Permissive-2.0`), declares `[advisories]`, and `rust/Cargo.toml` patches the unmaintained `paste` crate (`RUSTSEC-2024-0436`). GitHub Action (`action.yml`) fetches `https://jscpd.dev/install.sh` via `curl` with retries when installing from the action (standard release-installer pattern, not verified in CI here). README displays OpenSSF Scorecard / Best Practices / Socket badges (upstream claims, not independently fetched offline).
- **Extension / browser permissions:** Not applicable (CLI/MCP/LSP static analyzer).

## Test design

- **Task/corpus:** Source-grounded static security, architecture, and skill audit of `kucherenko/jscpd` at `/tmp/eval-sandbox/jscpd` (`v5.4.4`).
- **Baseline:** Existing Review/Verify-stage static gates in this repo: [`skylos.md`](skylos.md) (`CONDITIONAL`/`RUN`), [`anti-slop.md`](anti-slop.md) (`discovery-log`/`SOURCE-ONLY`), and [`anti-slop-oxlint.md`](anti-slop-oxlint.md) (`discovery-log`/`SOURCE-ONLY`).
- **Harness(es) tested:** none (source-grounded review only; `cargo`/`rustc` and prebuilt binary absent).
- **Metric:** Qualitative checklist across Safety Gate dimensions (telemetry, network/TLS, credential handling, SHA-256 pinning, supply chain, MCP transport) and deterministic-gate suitability against AI-generated duplication/slop.
- **Reproduce:** Inspect `rust/Cargo.toml`, `rust/deny.toml`, `rust/crates/cpd-semantic/src/embed/http.rs`, `rust/crates/cpd-semantic/src/embed/models.rs`, `rust/crates/cpd/src/mcp/tools.rs`, `rust/crates/cpd/src/cli.rs`, `docs/ai-ready.md`, `action.yml`, and `skills/*/SKILL.md`.

### Vendor benchmarks (upstream `benchmark/BENCHMARK.md` — NOT measured here)

Upstream reports on its own `fixtures/` corpus (547 files, 21,645 lines, 150+ formats, Apple Silicon Darwin arm64):
- **Wall-clock speed:** `jscpd@5` **84 ms** (347 files, 212 clones, 9,133 dup lines) vs `jscpd-rs` 111 ms, `Duplo` 162 ms, `Fallow dupes` 164 ms (JS/TS only, 34 files), `Simian` 964 ms, `PMD CPD` 35.980 s (71 files).
- **AI reporter token reduction (`docs/ai-ready.md`):** ~4,500 chars (~1,100 tokens) vs `console` ~21,800 chars (~5,400 tokens) — **~79% fewer tokens** (upstream estimate).

### Documented usage (upstream — NOT run here, packages not verified offline)

```bash
# Install manifests observed in repo: npm jscpd / cpd@5.4.4, PyPI jscpd==5.4.4, crates.io jscpd
# Gate CI on NEW duplication only (recommended by upstream over threshold: 0):
jscpd . --baseline-from-ref origin/main --fail-on-new-clones 0

# Compact agent-ready output for Review/Verify loops:
jscpd --reporters ai --summary --no-tips .

# Stdio MCP server (checks snippets against in-memory token index):
jscpd --mcp /path/to/project
```

### Bundled agent skills (not exercised)

Ships 5 portable `SKILL.md` workflows under `skills/`: `jscpd`, `dry-refactoring`, `codebase-refactoring`, `compare-codebases`, and `code-migration`. None were triggering-tested or A/B-evaluated here.

## What worked

- **Exceptionally clean security posture.** Zero telemetry, offline-by-default core, stdio-only MCP/LSP, pinned SHA-256 checksums on opt-in model downloads, strict `JSCPD_SEMANTIC_API_KEY` TLS/config-exfiltration guards, and `cargo-deny` permissive license enforcement with an explicit `RUSTSEC-2024-0436` patch.
- **Purpose-built as a deterministic CI/agent gate against duplication and AI slop.** `--baseline-from-ref origin/main --fail-on-new-clones 0`, `--changed`, exit-code rigor (`--fail-on-empty`, erroring on bad flags/paths), SARIF/CodeClimate/OpenMetrics outputs, and `.jscpd.json` boundary rules directly address the classic failure mode where LLM agents copy-paste helpers instead of reusing existing ones.
- **Strong "check before writing" MCP primitive.** `check_duplication(code, format, ...)` lets an agent test a candidate snippet against an in-memory project token index before committing duplicated code — complementing post-hoc PR review.
- **Smart honesty in its own skills.** `skills/dry-refactoring/SKILL.md` explicitly warns agents that Type-1 exact clones are real copy-paste while Type-2/Type-3 passes are noisier leads that require human judgment (not blind refactoring).

## What didn't work or surprised us

- **Could not run or benchmark locally.** Without `cargo`/`rustc` or a prebuilt binary in this sandbox, all upstream speed (84 ms), adoption (10M+ npm downloads/mo claimed in README), and token-efficiency (~79%) figures remain **vendor-reported**, not measured here.
- **Dead-code (`--dead-code` / `basta`) scope is narrower than clone detection.** While duplication spans 224 formats, dead-code detection covers only JavaScript, TypeScript, and Python (and Type-2/3/4 overlap with `skylos` and semantic reviewers — expect framework-callback false positives to be checked hands-on, just as we measured in [`skylos.md`](skylos.md)).
- **Experimental `--semantic` / `--compare` require a 548 MB model download or external embeddings API** and explicitly warn that related non-duplicate code (e.g., client + server endpoint) also matches. Treat Type-4 findings as advisory review leads, never blocking CI gates.
- **`action.yml` uses `curl https://jscpd.dev/install.sh`.** Standard convenience pattern, though security-sensitive CI pipelines should prefer pinning a version/checksum, container digest, or installing from the verified language package registry.
- **Rust MSRV `1.98` (edition 2024).** Anyone building from source needs a very recent Rust toolchain (most users will use prebuilt npm/PyPI/Homebrew/Docker binaries).

## Deterministic Verify/Review gate comparison (vs duplication & AI-slop tools)

| Dimension | `jscpd` (REVIEW) | `skylos` (`CONDITIONAL` · `RUN`) | `anti-slop` / `anti-slop (oxlint)` (`discovery-log` · `SOURCE-ONLY`) |
|-----------|------------------|----------------------------------|---------------------------------------------------------------------|
| **Primary AI-slop target** | Copy-paste & structural/semantic duplication (224 langs) + complexity + JS/TS/Py dead code + architectural boundaries | Security flaws (`new Function`, XSS), secrets, CVEs, dead code (12 langs), missing guards / fake helpers | `anti-slop`: substance defects in prose/code/docs; `oxlint`: guessed TS/JS types & unchecked assumptions |
| **Determinism** | High for Type-1 (exact Rabin-Karp) & Type-2/3 AST; experimental for Type-4 embeddings | High (static AST/pattern); known dead-code FP at 100% confidence (Web Components) | Structural/lint rules (not exercised here) |
| **CI gating ergonomics** | `--baseline-from-ref`, `--fail-on-new-clones 0`, `--changed`, SARIF, exit codes, pre-commit hook | `skylos . -a` scorecard, `skylos verify --range`, GitHub Action | Source-only; not tested |
| **Agent integration** | `--reporters ai` (~79% smaller claimed), stdio `--mcp` (`check_duplication`), `--lsp`, 5 `SKILL.md`s | CLI JSON output (`verify --range`) | `oxlint` skill |
| **Overlap / role** | **Complementary.** Owns cross-language duplication & baseline-ratchet gating; does **not** scan secrets, XSS, or CVEs | **Complementary.** Owns security/XSS/CVE scanning; keep dead-code advisory | **Complementary.** Prose slop / TS-specific type discipline |

## Agent / harness compatibility

| Agent / harness | Support | Integration / lock-in | Tested here? |
|-----------------|---------|-----------------------|--------------|
| Claude Code (`claude`) | native | Standalone CLI, stdio MCP (`--mcp`), LSP (`--lsp`), or portable `skills/*/SKILL.md` | no |
| Codex (`codex`) | native | Standalone CLI, stdio MCP, or portable `SKILL.md` | no |
| Antigravity (`agy`) | native | Standalone CLI, stdio MCP, or portable `SKILL.md` | no |
| OpenCode (`opencode`) | native | Standalone CLI, stdio MCP, or portable `SKILL.md` | no |
| OMP (`omp`) | native | Standalone CLI, stdio MCP, or portable `SKILL.md` | no |
| Other agents | native | Any CLI/MCP/LSP client (Cursor, Neovim, Helix, JetBrains, CI via GitHub Action / pre-commit) | no |

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | + | Deterministic Type-1 token detection and baseline-from-ref gating catch real copied logic regressions without LLM judge noise (source-reviewed, not run here). |
| Speed | + | Self-contained Rust engine with parallel `--workers` and `--changed` incremental scans; upstream reports 84 ms on 547 fixtures (not benchmarked here). |
| Maintainability | + | Prevents AI agents from multiplying duplicate helpers across repos; `--summary`, `--health`, and boundary rules keep duplication measurable over git history. |
| Safety | + | Zero telemetry, offline-by-default core, stdio-only MCP/LSP, SHA-256-pinned model downloads, strict config-file URL/API-key exfiltration guards, and `cargo-deny` permissive allowlist. |
| Cost Efficiency | + | Free MIT binary; deterministic check avoids spending LLM review tokens on copy-paste detection, and `--reporters ai` is designed to shrink prompt payloads (upstream claims ~79%). |
| Verifiability | + | Exact file/line/token spans, SARIF output, reproducible `--baseline-from-ref` exit codes, and `check_duplication` MCP responses are directly machine-checkable. |

## Verdict

**discovery-log — tentative read**

One of the strongest Review/Verify-gate candidates audited this cycle: mature MIT project, zero telemetry, exemplary Rust supply-chain and config-exfiltration security hygiene, 224-language coverage, harness-agnostic CLI/MCP/LSP/CI surfaces, and **baseline-ratchet gating** (`--baseline-from-ref origin/main --fail-on-new-clones 0`) that avoids the "threshold: 0 fails on legacy code" trap. It complements rather than overlaps `skylos` (security/XSS/CVEs) and `/code-review` (semantic logic/intent), specifically targeting the copy-paste duplication AI coding agents routinely introduce.

**Path to real verdict (`ADOPT`/`CONDITIONAL` candidate):** not promoted yet solely because we could not execute the binary offline (no `cargo`/`rustc` or prebuilt binary here). Once installed in an environment with registry access or Rust 1.98+, run a quick `MEASURED` pass on a real multi-language repo: (1) verify wall-clock speed and Type-1/Type-2 false-positive rate against `--baseline-from-ref`, (2) measure `--reporters ai` vs `console` token counts, and (3) spot-check `--dead-code` on framework callbacks (as done for `skylos`) to confirm whether it belongs in blocking CI or advisory mode.

## Triage note

Left at `discovery-log` (P3 backlog — no STACK pick cited in overlaps, so this is not
a P2 challenger): one of the strongest-reviewed leads in the backlog already, but its
own verdict says a hands-on `MEASURED` run (needs Rust/registry access this sandbox
lacks) is the one thing standing between it and a real verdict — exactly the case
where leaving it for a human/eval-runner pass beats a mechanical disposition.

_Triaged 2026-12-25 by the daily discovery routine._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [jscpd](https://github.com/kucherenko/jscpd) | tool | Rust copy/paste detector for 224 languages (MIT) with baseline-ratchet CI gating, dead code, complexity, health score, AI reporter, stdio MCP/LSP, and 5 agent skills | AI agents and teams introduce duplicate code that LLM reviewers miss or waste tokens checking; want a fast, offline, deterministic duplication gate across languages | skylos, anti-slop, anti-slop (oxlint) |
