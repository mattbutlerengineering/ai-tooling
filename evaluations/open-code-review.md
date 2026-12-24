# Evaluation: open-code-review

**Repo:** [alibaba/open-code-review](https://github.com/alibaba/open-code-review)
**Stars:** 60,497 | **Last updated:** 2026-12-24 (pushed) | **License:** Apache-2.0
**Last verified:** 2026-12-23
**Dev loop stage:** Review
**Layer:** Tooling
**Agents / harnesses:** claude, codex, agy, opencode, other

---

## What it does

OpenCodeReview (`ocr`) is an Apache-2.0 Go CLI code-review tool from Alibaba (`647728e`, `fix(ci): cancel OCR reviews when a PR is closed or merged (#2435)`) that reads Git diffs (workspace, branch range, single commit, or GitHub PRs via a Python helper) or full files (`ocr scan`), sends changed files to a configurable LLM (Anthropic, OpenAI Chat Completions, OpenAI Responses, AWS Bedrock, or 20+ built-in/custom providers), and emits structured line-level comments in text, JSON, or SARIF.

**Important correction to the prior catalog description:** this is **not** a static-analysis / AST rule engine alongside an LLM agent. Its "deterministic engineering × agent hybrid" splits work between:
1. **Deterministic orchestration** — file selection/filtering (`internal/config/allowlist/`), secret-path blocking (`secret_path.go`), related-file bundling (`internal/agent/grouping*.go`), template-based rule matching (`internal/config/rules/system_rules.json`: **75 glob patterns** mapping to **71 Markdown checklists** under `rule_docs/`), and comment positioning/reflection passes.
2. **LLM review agent** — the actual bug/security checks (NPE, SQLi, XSS, thread safety, resource leaks) are performed by the model guided by those Markdown rule checklists and read/search tools (`file_read`, `code_search`, `file_find`, `code_comment`).

It also ships a second mode, **delegation mode** (`ocr delegate preview` / `ocr delegate rule`), which uses the `ocr` CLI only for file selection and rule resolution while the host coding agent performs the review on its own model and quota.

Answering the prior triage note's P0 question: the built-in checklist coverage is **broad and non-JVM** — `system_rules.json` maps dedicated Markdown rule docs for TypeScript/JavaScript/React (`ts_js_tsx_jsx.md`, 40 lines incl. XSS/hooks/async/null checks), Python (`python.md`, 77 lines incl. mutable defaults, bare `except:`, SQL f-strings, `pickle`, `yaml.load`, `subprocess shell=True`), Go (`go.md`, 69 lines), Rust, C/C++, C#, Java (`java.md`, 41 lines), SQL, Terraform, GitHub Actions, and 60+ more formats, falling back to `default.md` (22 lines).

## How we tested it

**Evidence:** REVIEW

**Source-grounded review — not run hands-on** for the Go CLI binary (`ocr`). The `go` toolchain is not installed on this host, and no live LLM endpoint or API key was configured, so the Go binary was neither compiled nor executed against a real diff, and live registry install commands were not verified offline.

What we **did** verify directly on the checkout at `/tmp/eval-drain/open-code-review` (`647728e`):
1. **Full source-level Safety Gate audit** across `ASSURANCE_CASE.md`, `bin/ocr.js`, `scripts/update.js`, `scripts/install.js`, `install.sh`, `action.yml`, `.github/workflows/ocr-review.yml`, `skills/open-code-review/scripts/review_pr.py`, `internal/telemetry/config.go`, `internal/telemetry/exporter.go`, `internal/llm/resolver.go`, `internal/llm/providers.go`, `internal/llm/keycmd_unix.go`, `internal/chatgptauth/store.go`, `internal/config/allowlist/{secret_path.go,default_secret_patterns.json,default_exclude_patterns.json,supported_file_types.json}`, `internal/config/rules/{system_rules.go,system_rules.json,rule_docs/*}`, `internal/tool/{code_comment.go,filereader.go}`, `internal/reviewtask/tool_failure_streak.go`, `internal/viewer/hostguard.go`, `internal/mcp/client.go`, `cmd/opencodereview/{review_cmd.go,provider_cmd.go,shell_unix.go}`, and agent plugin manifests.
2. **Offline Node, shell, Python, and JSON checks** run with an isolated `HOME` (all exited `0`):
   - `node scripts/version.test.js` — passed (`version tests passed`).
   - `node bin/ocr.test.js` — passed (exit-code, signal, teardown, and integration launcher tests).
   - `node scripts/github-actions/post-review-comments.test.js` — passed.
   - `node scripts/github-actions/check-translation-sync.test.js` — passed.
   - `node scripts/github-actions/action-contract.test.js` — **53/53** `ok -` checks passed.
   - `node scripts/github-actions/check-plugin-contract.test.js` — passed.
   - `node scripts/github-actions/release-contract.test.js` — **18/18** `PASS` checks passed.
   - `node scripts/github-actions/check-pr-commit-policy.test.js` — **66/66** `PASS` checks passed.
   - `sh -n install.sh` — syntax OK.
   - `python3 -B -c "import py_compile; py_compile.compile('skills/open-code-review/scripts/review_pr.py', doraise=True)"` — OK.
   - JSON parse check across 10 config/manifest files (`.opencodereview/rule.json`, `default_secret_patterns.json` [10], `default_exclude_patterns.json` [118], `supported_file_types.json` [145], `system_rules.json` [2 top-level keys: `default_rule` + 75 `path_rule_map` entries], `.antigravity-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `.kimi-plugin/plugin.json`, `plugins/open-code-review/.cursor-plugin/plugin.json`, `plugins/open-code-review/plugin.json`) — all valid JSON; `rule_docs/` contains **71** `.md` checklists.

```bash
# Offline checks executed in isolated HOME (exit 0; Go CLI binary NOT built or executed)
ISOHOME=$(mktemp -d /tmp/ocr-eval-home.XXXXXX)
HOME="$ISOHOME" node scripts/version.test.js
HOME="$ISOHOME" node bin/ocr.test.js
HOME="$ISOHOME" node scripts/github-actions/post-review-comments.test.js
HOME="$ISOHOME" node scripts/github-actions/check-translation-sync.test.js
HOME="$ISOHOME" node scripts/github-actions/action-contract.test.js
HOME="$ISOHOME" node scripts/github-actions/check-plugin-contract.test.js
HOME="$ISOHOME" node scripts/github-actions/release-contract.test.js
HOME="$ISOHOME" node scripts/github-actions/check-pr-commit-policy.test.js
sh -n install.sh
python3 -B -c "import py_compile; py_compile.compile('skills/open-code-review/scripts/review_pr.py', doraise=True)"
```

## Safety Gate audit

| Surface | Finding | Risk | Source evidence |
|---------|---------|------|-----------------|
| **Outbound LLM calls** | Sends git diffs, full read files (via `file_read`), and optional `--background` context over HTTPS to whichever provider endpoint is configured (20+ built-in endpoints in `internal/llm/providers.go`, including OpenAI, Anthropic, Gemini, OpenRouter, DeepSeek, DashScope/Aliyun, Volces/Ark, Moonshot, Zhipu, MiniMax, xAI, Mistral). No hardcoded third-party exfiltration outside the configured provider. `InsecureSkipVerify` is absent from `cmd/` and `internal/`. | Expected (BYO-model) | `internal/llm/providers.go`, grep for `InsecureSkipVerify` (0 hits) |
| **Diff exfiltration scope / secret filtering** | `secret_path.go` unconditionally blocks `.env` / `.env.*` (except `.env.example`/`.sample`/`.template`), `**/.ssh/**`, `id_rsa`/`dsa`/`ecdsa`/`ed25519`, `.netrc`, `_netrc`, `.npmrc`, `.pypirc`, `.dockercfg` — and **cannot** be overridden by include rules. **Gaps:** `prod.env` (suffix `.env`, explicitly tested as `false` in `secret_path_test.go:79`), `credentials.json`, and `*.json`/`*.yaml`/`*.toml` secrets pass both `secret_path.go` and `supported_file_types.json` (`.pem`/`.key`/`.p12` are not in `supported_file_types.json`, so filtered by extension allowlist unless added). Check is purely path-based, never content-scanning. | Low-medium | `internal/config/allowlist/secret_path.go:41-71`, `default_secret_patterns.json`, `supported_file_types.json` |
| **Telemetry defaults** | **Opt-in only (disabled by default).** `DefaultConfig()` sets `Enabled: false`, `ContentLog: false`, `OTLPEndpoint: ""`. Telemetry requires `OCR_ENABLE_TELEMETRY=1` (or `telemetry.enabled: true` in config.json); prompt/response content logging requires a separate `OCR_CONTENT_LOGGING=1`. No phone-home endpoint hardcoded in `internal/telemetry/`. | Clean | `internal/telemetry/config.go:34-66`, `internal/telemetry/exporter.go` |
| **Background auto-updater (supply chain)** | When `OCR_NO_UPDATE` is unset (the default for interactive CLI runs), `bin/ocr.js` spawns `scripts/update.js` detached every 18 minutes (`OCR_UPDATE_INTERVAL`), queries `https://registry.npmjs.org` for `@alibaba-group/open-code-review/latest`, and **silently runs `npm i -g <pkg>@<latest>`** with no signature/provenance check beyond a semver regex. `action.yml` and `review_pr.py` explicitly set `OCR_NO_UPDATE=1`, acknowledging the risk. | **Medium** | `bin/ocr.js:89-107`, `scripts/update.js:146-164` |
| **Credentials & shell RC scraping** | Config persistence (`saveConfig`) chmods existing `~/.opencodereview/config.json` to `0600` before `WriteFile(..., 0600)`; ChatGPT OAuth store (`internal/chatgptauth/store.go`) creates dirs at `0700` and writes `accounts.json` via atomic temp file at `0600`. `api_key_cmd` / `auth_token_cmd` run user-configured commands via `sh -c` without `Setpgid` (documented reason: allow `pinentry`/`op` tty prompts). **Notable surprise:** fallback strategy `tryShellRC` reads `~/.zshrc`, `~/.bashrc`, `~/.bash_profile`, and `~/.profile` looking for `export ANTHROPIC_{BASE_URL,AUTH_TOKEN,MODEL}=...` and will silently reuse Claude Code shell exports if no OCR config/env is set. | Low-medium | `cmd/opencodereview/provider_cmd.go:447-453`, `internal/chatgptauth/store.go:92-160`, `internal/llm/resolver.go:756-839`, `internal/llm/keycmd_unix.go:32-34` |
| **Sandbox / `exec.Command`** | Repo operations invoke `git` directly with explicit arg lists and `--end-of-options` (no shell interpolation). `file_read` validates paths with `pathutil.WithinBase()` both before and after symlink resolution. `viewer/hostguard.go` enforces loopback/allowlist `Host` header checking (blocks DNS rebinding). Only user-configured hooks run arbitrary commands: `shellCommand` (`sh -c`) is called solely at `review_cmd.go:701` for `serverCfg.Setup` in user MCP config; `mcp.NewClient` spawns user-configured MCP commands; `keycmd` runs user-configured credential commands; `browser.go` opens viewer/OAuth URLs. | Clean | `cmd/opencodereview/review_cmd.go:701`, `internal/tool/filereader.go:149-190`, `internal/viewer/hostguard.go:88-105`, `internal/mcp/client.go:44` |
| **CI hooks & PR mode** | The repo's `.github/workflows/ocr-review.yml` uses `pull_request_target` with `permissions: contents: read, pull-requests: write` to grant LLM secrets to fork PRs, checking out the trusted base branch and asserting OCR does not execute PR code. `review_pr.py` adds strong policy guards: refuses runs when `OCR_HOME` is set, refuses if `mcp_servers` is configured, aborts if the PR edits `.gitignore`/`.gitmodules`/`.gitattributes`, strips `.opencodereview/` via sparse-checkout so PRs cannot inject rules, and pins fetched base/head SHAs against GitHub. Note `action.yml` defaults `ocr_version: latest` unless pinned by callers. | Low-medium (verify pin & `pull_request_target` model) | `.github/workflows/ocr-review.yml:26-49`, `skills/open-code-review/scripts/review_pr.py:124-144`, `action.yml:83-86` |
| **Installers** | Both `install.sh` and `scripts/install.js` verify SHA-256 against `sha256sum.txt` (HTTPS-only in `install.js`). `install.sh` warns when `OCR_GITHUB_MIRROR` is set and falls back to `sudo install` for unwritable dirs. | Clean (prefer pinned `OCR_VERSION`) | `install.sh:50-92`, `scripts/install.js:204-249` |

## Comparison vs incumbents & Wave 2 `vet`

| Dimension | `open-code-review` (this eval) | [`code-review`](./code-review.md) (STACK / KEEP) | [`pr-review-toolkit`](./pr-review-toolkit.md) (STACK / KEEP) | [`vet`](./vet.md) (Wave 2, CONDITIONAL / MEASURED) |
|-----------|-------------------------------|--------------------------------------------------|--------------------------------------------------------------|-----------------------------------------------------|
| **Scope** | Local diff, branch range, commit, full-file `ocr scan`, GitHub PR (`review_pr.py` / `action.yml`) | GitHub PR only (no local diff mode in v1.0.0) | Local `git diff` via `/review-pr` | Local diff, agent **conversation history** (`--history-loader`), CI |
| **Architecture** | Deterministic file selection/bundling + 75 glob-matched Markdown checklists + tool-using LLM agent (or host delegation) | 5 parallel Sonnet agents + Haiku 0–100 scorer, hard ≥80 gate | 6 specialized subagents (bijection-verified), incl. `silent-failure-hunter` | 35 issue codes + agentic/API modes (BYO-model) |
| **Failure-mode / CI exit policy** | **Mostly fails closed:** `reviewManifestRequiresNonZeroExit()` exits non-zero on `StateFailed` and any non-budget item failure (only budget-stop partial coverage exits `0`). **Caveat:** `tool_failure_streak.go:65-72` silently skips an individual finding after 3 consecutive malformed `code_comment` tool calls rather than failing the task/review. `bin/ocr.js` maps signal kills to `128+signo`. | Posts comment when ≥80 issues exist; no CI exit gate | Prose output only; no machine-checkable exit gate | **Broken silent fail-open on `--agentic --agent-harness codex` (v0.2.16):** `CodexErrorItem`/commentary text breaks bare-JSON parsing; `common.py:92-95` swallows `ResponseParsingError` and exits **`0`** (`{"issues": []}`) while hiding 5/5 planted defects (incl. SQLi) |
| **Multi-agent portability** | Broadest of the four: native plugins/skills for Claude Code, Codex, Antigravity, OpenCode, Kimi, Cursor, Copilot CLI, plus standalone CLI/SARIF | Claude Code plugin only | Claude Code plugin only | `.agents/`, `.claude/`, `.codex/`, `.opencode/` + CLI |
| **Evidence here** | `REVIEW` (source + offline Node/shell/Python/JSON tests; Go binary **not** run) | `MEASURED` (source + deterministic oracle) | `MEASURED` (source + routing bijection) | `MEASURED` (live Codex CLI vs baseline, 5 planted defects + 2 clean controls) |
| **Unique wedge** | Delegation mode (zero extra API key), `ocr scan`, SARIF, 75-pattern non-JVM checklist routing, PR policy isolation (`review_pr.py`) | Hard ≥80 confidence gate to curb nit spam | Focused error/type/comment/test/simplify prompts | Intent-adherence verification of coding-agent transcripts |

Unlike Wave 2's `vet` — where a single parser bug turned a 5-defect PR (SQL injection, inverted auth guard, off-by-one, unclosed file, missing validation) into a silent green `exit 0` — `open-code-review` explicitly distinguishes operational failures (`timeout`, `provider`, `config`, `panic`, `unknown`) from budget stops and forces non-zero exit in CI (`review_cmd.go:435-452`). Its remaining blind spot is narrower: dropping an individual malformed `code_comment` after 3 failed retries (`tool_failure_streak.go:65-72`) instead of marking the file/run incomplete.

## What worked

- **Unusually mature security & CI engineering.** Verified across source and offline tests: opt-in-only telemetry (`DefaultConfig().Enabled == false`), `--end-of-options` on git calls, `pathutil.WithinBase()` pre- and post-symlink resolution, loopback-only viewer `hostGuard` (DNS-rebinding defense), `0600`/`0700` credential file permissions, SHA-256 checksum verification in both installers, and hardened PR mode (`review_pr.py` blocks PR-injected `.opencodereview/` rules, MCP configs, and `.gitattributes`/`.gitignore`/`.gitmodules` tampering).
- **Real non-JVM checklist coverage.** The prior eval's open question is resolved: `system_rules.json` covers 75 path patterns across 71 Markdown docs, with substantive checklists for Python, TypeScript/JS/React, Go, Rust, SQL, and GitHub Workflows — not just Java/JVM.
- **Fail-closed CI & signal handling.** `reviewManifestRequiresNonZeroExit` prevents partial operational failures from reporting green, `bin/ocr.js` maps signal deaths to `128+signo`, and all 6 offline GitHub Actions contract suites passed cleanly (`53` action contract, `18` release contract, `66` PR commit policy, plus comment-posting, translation-sync, and plugin-contract suites).
- **Broadest harness coverage with zero-key delegation mode.** Native integrations span Claude Code, Codex, Antigravity, OpenCode, Kimi Code, Cursor, and Copilot CLI, and `ocr delegate` lets teams reuse an existing coding-agent subscription without configuring a separate OCR API key.

## What didn't work or surprised us

- **Silent background auto-updater by default.** Unless `OCR_NO_UPDATE=1` is exported, `bin/ocr.js` spawns `scripts/update.js` every 18 minutes and runs `npm i -g @alibaba-group/open-code-review@<latest>` silently with no signature verification. This is an unnecessary supply-chain surprise for a security-sensitive review tool (both `action.yml` and `review_pr.py` explicitly disable it).
- **Not a deterministic static-analysis engine.** The prior catalog description overstated the hybrid architecture: deterministic code handles file selection, bundling, and glob-to-Markdown-doc matching — all bug/security detection itself is still probabilistic LLM output. It does not replace `eslint`, `ruff`, `go vet`, or `semgrep`.
- **Fallback shell-RC scraping.** `tryShellRC` (`internal/llm/resolver.go:756-839`) reads `~/.zshrc`, `~/.bashrc`, `~/.bash_profile`, and `~/.profile` for `ANTHROPIC_*` exports if no OCR config is present, which can unexpectedly send diffs using a host shell's Claude Code credentials.
- **Path-only secret filtering gaps.** `secret_path.go` blocks `.env` / `.env.*` (except templates) and `.ssh`/`.netrc`/`.npmrc`/`.pypirc`/`.dockercfg`, but explicitly does *not* block `prod.env`, `credentials.json`, or inline secrets in `.json`/`.yaml`/`.toml` files.
- **Single-finding silent drop after 3 malformed tool calls.** `internal/reviewtask/tool_failure_streak.go:65-72` drops a finding after 3 consecutive invalid `code_comment` payloads without failing the file or review — far narrower than `vet`'s whole-run fail-open bug, but still a real blind spot.
- **Go binary not exercised here.** Because `go` is absent on this host and no live LLM key was used, recall/precision, latency, token cost, and `ocr review` vs `code-review`/`pr-review-toolkit` A/B performance remain **unmeasured**. Vendor AACR-Bench figures are vendor-reported only and are not cited as measured results.
- **Unverified registry install instructions.** The upstream README documents installing via npm (`@alibaba-group/open-code-review`) and `skills` (`alibaba/open-code-review`); neither registry endpoint was verified in this offline review.

## Agent / harness compatibility

| Agent / harness | Support | Integration / lock-in | Tested here? |
|-----------------|---------|-----------------------|--------------|
| Claude Code (`claude`) | native | `.claude-plugin/marketplace.json`, `/open-code-review:review` and `/open-code-review:delegate-review` slash commands + skills (requires `ocr` CLI) | no |
| Codex (`codex`) | native | `plugins/open-code-review/codex/` marketplace plugin with native + delegate skills (requires `ocr` CLI) | no |
| Antigravity (`agy`) | native | `.antigravity-plugin/plugin.json` + `install-local.sh` exposing `/open-code-review` and `/open-code-review-delegate` (requires `ocr` CLI) | no |
| OpenCode (`opencode`) | native | `plugins/open-code-review/opencode/` dual-form plugin (1.x/2.x) with `ocr_review`, `ocr_health`, `ocr_delegate_preview`, `ocr_delegate_rule` tools & slash commands | no |
| OMP (`omp`) | partial | No dedicated OMP manifest in repo; usable via standalone `ocr` CLI or portable `skills/` (`SKILL.md`) | no |
| Other agents | native / partial | Dedicated manifests for Kimi Code (`.kimi-plugin/`), Cursor (`.cursor-plugin/`), Copilot CLI (`plugins/open-code-review/plugin.json`), QCA Forward template, plus standalone CLI (`json`/`sarif`) and GitHub Action (`action.yml`) | no |

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | neutral | Source review confirms 75 glob-matched language checklists (TS/JS, Python, Go, Rust, Java) and fail-closed operational exit policy, but also found no true static-analysis engine and a 3-retry silent finding drop (`tool_failure_streak.go:65-72`); **unmeasured** on real diffs. |
| Speed | neutral | Parallel file workers (default concurrency 8) with bundling exist in design; actual wall-clock latency not measured here. |
| Maintainability | + | Custom `.opencodereview/rule.json` path rules, `merge_system_rule`, resumable sessions, and delegation mode cleanly separate repo standards from host-agent prompts. |
| Safety | neutral | Strong defense-in-depth (opt-in telemetry, `WithinBase()`, `--end-of-options`, loopback viewer guard, `0600` credentials, hardened `review_pr.py`), offset by default-on background `npm i -g` auto-update (`OCR_NO_UPDATE` unset), fallback shell-RC scraping (`tryShellRC`), and path-only secret filtering gaps (`prod.env`, `credentials.json`). |
| Cost Efficiency | neutral | Delegation mode reuses existing host-agent quota with zero extra API key, and `--max-tokens-budget` caps native spend; actual per-PR token consumption not measured here. |
| Verifiability | + | Structured JSON/SARIF output, explicit `manifest.coverage` reporting (`total`/`failed`/`skipped`), fail-closed CI exit codes on operational failures, and `review_pr.py`'s pinned-SHA verification step make review coverage auditable — superior to prose-only plugins and `vet`'s silent fail-open Codex path. |

## Verdict

**CONDITIONAL** — Graduated from `discovery-log | SOURCE-ONLY` to **`CONDITIONAL | REVIEW`**. On source inspection and offline contract tests, `alibaba/open-code-review` is far better engineered than its prior one-liner suggested — Apache-2.0, opt-in telemetry, strong PR-isolation and path-safety controls, fail-closed CI exit semantics (unlike Wave 2's `vet` fail-open bug), broad non-JVM checklist coverage (TS/Python/Go/Rust), and native integrations across Claude Code, Codex, Antigravity, OpenCode, Kimi, and Cursor. It does **not** earn `ADOPT` without a live planted-defect measurement against `code-review`, `pr-review-toolkit`, and bare agent review — and teams should mitigate its default-on background auto-updater and shell-RC credential fallback.

**`adopt-if:`**
1. **`ocr-no-update-pinned`:** Set `OCR_NO_UPDATE=1` in CLI/CI environments and pin `ocr_version` in `action.yml` (instead of defaulting to `latest`), disabling silent background `npm i -g` self-updates.
2. **`live-binary-bench`:** Build or install a verified release binary and run a hands-on `MEASURED` planted-defect A/B (TS/Python/Go diffs) comparing native `ocr review` and `ocr delegate` against `code-review` / `pr-review-toolkit` / bare agent review for recall, precision, latency, and token cost.
3. **`secret-and-env-hygiene`:** Exclude repo-specific secret filenames (`prod.env`, `credentials.json`, etc.) via `rule.json` excludes (since `secret_path.go` is path-only and misses them), and set explicit OCR credentials (or use delegation mode) to avoid silent `tryShellRC` fallback.
4. **`ci-trust-boundary`:** If using `action.yml` on `pull_request_target`, confirm the workflow pins trusted checkout refs and does not execute PR-supplied code or expose writable tokens/secrets beyond the LLM endpoint.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [open-code-review](https://github.com/alibaba/open-code-review) | tool | Multi-agent CLI code reviewer from Alibaba (Apache-2.0, ★60.5K, Go) — deterministic file selection/bundling + 75 glob-matched Markdown checklists + tool-using LLM agent, with SARIF, PR isolation, and zero-key delegation mode across Claude/Codex/Antigravity/OpenCode | Code review with generic agents misses files, drifts on line numbers, and lacks CI exit guarantees; combines deterministic orchestration, scoped checklists, and fail-closed reporting | code-review, pr-review-toolkit, vet, PR-Agent, kodus-ai |
