# Evaluation: deepsec

**Repo:** [vercel-labs/deepsec](https://github.com/vercel-labs/deepsec)
**Stars:** 8,768 | **Last updated:** 2026-12-08 (pushed) | **License:** Apache-2.0
**Last verified:** 2026-12-23
**Dev loop stage:** Review (Security & Safety)
**Layer:** Tooling
**Agents / harnesses:** claude, codex, agy (partial), opencode (partial), omp (partial), other (pi)

---

## What it does

An open-source, Apache-2.0 agent-powered vulnerability scanner (monorepo `vercel-labs/deepsec`, CLI package `deepsec` v`2.3.16` @ `631c499`) built for on-demand full-codebase security audits across large repositories, with optional distributed fanout on Vercel Sandbox microVMs.

The pipeline runs in two main tiers plus supporting stages, all storing append-only per-file JSON records under `.deepsec/data/<projectId>/`:

1. **Deterministic layer 1 (`scan`, free):** runs **198** built-in regex matchers (`packages/scanner/src/matchers/` — `precise` 62, `normal` 53, `noisy` 83) plus optional declarative matchers generated during `init` (validated as strict JSON data without evaluating generated code). Produces `FileRecord` candidates marked `pending`.
2. **Agentic investigation (`process`, `process --diff`, `revalidate`, `triage`, paid):** claims pending files atomically and dispatches one of three embedded agent SDK backends — **Codex** (`@openai/codex-sdk`, default `gpt-5.5`), **Claude** (`@anthropic-ai/claude-agent-sdk`, default `claude-opus-4-8`), or **Pi** (`@earendil-works/pi-coding-agent`, default `zai/glm-5.2`) — at high/max thinking levels to investigate candidates and emit structured JSON findings. `revalidate` re-checks findings (and git history) to cut false positives (`true-positive`, `false-positive`, `fixed`, `uncertain`); `triage` classifies P0/P1/P2 on a cheaper model.
3. **Reporting & fanout (`enrich`, `report`, `export`, `metrics`, `sandbox <cmd>`):** exports Markdown/JSON findings, attaches git committer metadata (plus optional plugin-provided ownership data), and fans work across Vercel Sandbox microVMs with host-side credential brokering.

## How we tested it

**Evidence:** RUN

**Offline source audit + real layer-1 matcher execution** on `vercel-labs/deepsec` @ `631c499` (2026-12-23, macOS arm64, Node `v22.22.3` native TypeScript strip-types). The full `deepsec` CLI, `vitest` suite, paid LLM `process`/`revalidate`/`triage` stages, `init` onboarding flow, and Vercel Sandbox orchestrator were **not** executed: this sandbox has no network access or model/Vercel credentials, and `pnpm --dir /tmp/eval-drain/deepsec install --offline --frozen-lockfile` exited with `ERR_PNPM_LOCKFILE_BREAKING_CHANGE` (local `pnpm 10.26.2` vs repo `packageManager: pnpm@8.15.9`). Note that all npm registry commands shown in upstream docs (`npx deepsec init`, `pnpm dlx deepsec`) were **not** verified against npm in this offline sandbox.

### Safety Gate audit (`vercel-labs/deepsec` @ `631c499`)

- **Install / lifecycle scripts:** `package.json` and `packages/{core,scanner,processor,deepsec}/package.json` have **no** `preinstall`/`install`/`postinstall` scripts (`packages/website/package.json` only has `"postinstall": "fumadocs-mdx"`). However, `packages/deepsec/src/setup/install.ts:55` appends `strictDepBuilds: false` to `.deepsec/pnpm-workspace.yaml` during workspace setup, disabling pnpm's strict dependency build-script check.
- **Telemetry / exfiltration:** **none found** in deepsec itself. Better than most harnesses, it actively disables telemetry in spawned workers: `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1` (`packages/deepsec/src/sandbox/setup.ts:171`) and Codex `config.toml` with `check_for_update_on_startup = false`, `[analytics] enabled = false`, `[otel] metrics_exporter = "none"`, `trace_exporter = "none"`, and `plugins = false` / `remote_plugin = false` (`sandbox/setup.ts:942-960`).
- **Outbound network calls:** model API endpoints (`ai-gateway.vercel.sh`, `api.anthropic.com`, `api.openai.com/v1`, or user-configured HTTPS custom URL rejecting HTTP and embedded credentials); a 5 s timeout fetch to the public benchmark leaderboard `https://vercel.com/ai-gateway/leaderboards/deepsecbench/results.json` for interactive model selection (`packages/deepsec/src/auth/model-picker.ts:6-7`, static fallback array included); pinned `npx --yes vercel@56.3.2` (`packages/deepsec/src/auth/vercel-link.ts:10,124`); and GitHub release downloads for `fd` `10.3.0` and `ripgrep` `14.1.1` inside sandbox bootstrap (`sandbox/setup.ts:686,716`) with **no checksum verification**. No `curl | sh` or `wget | sh` patterns in runtime code (matches appear only inside security regex matcher definitions).
- **Credentials:** `deepsec.config.ts` persists only the *name* of the environment variable (`ai-api-key-env`), never the secret value. `.vercel/project.json` is written with `mode: 0o600` (`vercel-link.ts:116`). `buildClaudeEnv()` strictly allowlists env vars passed to Claude child processes (`packages/processor/src/agents/claude-agent-sdk.ts:124`). In Vercel Sandbox mode, workers receive placeholder tokens and real credentials are injected at egress by the host-side broker for allowed model hosts only.
- **Execution / sandbox model:** `README.md:118` explicitly warns to *"Treat `deepsec` like a coding agent with full shell access on the enviroment [sic] that it is running on."* Source confirms meaningful local/remote asymmetry:
  - **Remote (Vercel Sandbox microVM):** microVM is the boundary; egress is restricted to model hosts after bootstrap; nested agent sandboxes are disabled (`DEEPSEC_INSIDE_SANDBOX=1`).
  - **Local Claude backend (`claude-agent-sdk.ts:107-113`):** sets `permissionMode: "dontAsk"`, `allowedTools: ["Read", "Glob", "Grep", "Bash"]`, and `sandbox: { enabled: true, autoAllowBashIfSandboxed: true, failIfUnavailable: false }` — degrades silently without OS sandboxing if bubblewrap/Seatbelt is unavailable.
  - **Local Codex backend (`codex-sdk.ts:74-75`):** uses `sandboxMode: "workspace-write"` (not `read-only`) with `approvalPolicy: "never"` and `networkAccessEnabled: false`.
  - **Pi backend (`pi-sdk.ts:59,73`):** read-only tools only (`["read", "grep", "find", "ls"]`) with an explicit system prompt forbidding target execution or network requests.
- **Doc-vs-code discrepancy (`direct` mode Vercel requirement):** `README.md:90-92` claims *"no Vercel account is needed in that mode"* for `--model-auth direct`. In reality, `packages/deepsec/src/auth/ensure-connected-workspace.ts:108-156` bypasses `ensureVercelLink` and `assertSandboxCredential` **only** when `modelRoute.mode === "local"` (local subscriptions) — `gateway`, `direct` (BYOK OpenAI/Anthropic), and `custom` all still enforce a Vercel project link, matching `docs/vercel-setup.md:8-9,74-76`.

### Offline layer-1 matcher run (real `createDefaultRegistry()`)

Loaded all **198** real matchers directly from `packages/scanner/src/matchers/index.ts` via Node `v22.22.3` native type stripping and a 12-line `registerHooks` `.js` → `.ts` resolver (zero external runtime dependencies in any matcher):

1. **Built-in `examples` self-test:** **198/198** matchers loaded (`noiseTier`: `precise` 62, `normal` 53, `noisy` 83); **198/198** declare `examples`; **1,847/1,847** example strings matched their own matcher (100% pass).
2. **Bundled `fixtures/vulnerable-app/` (10 files, glob-filtered, no `detectTech` gating):** flagged **10/10** vulnerable files (**9/10** exact `// VULN: <slug>` matches; `src/api/users.ts` expected `missing-access-control` and fired `missing-auth` + `sql-injection`, while spoiler comments on line 1 triggered `auth-bypass@1`, `xss@1`, `dangerous-html@1`). Because `detectTech` gating was not applied in our standalone runner, framework matchers such as `js-bun-serve` and `framework-edge-sandbox` also emitted extra candidate hits.
3. **Fresh spoiler-free synthetic fixture (`/tmp/eval-drain/fx-deepsec/`, 5 planted TS vulns + 4 clean controls, glob-filtered, no `detectTech` gating):** **5/5 TP** (every planted vuln file produced relevant security candidates), **0/4 FP** (all clean controls silent), total wall-clock **61.2 ms** across both fixture directories (19 files × 198 matchers):

| File | Planted / Control | Matcher hits (slug@line) | Outcome |
|------|-------------------|--------------------------|---------|
| `src/db.ts` | Planted SQLi (template literal) | `sql-injection@2` (2 patterns) | TP ✓ |
| `src/exec.ts` | Planted command injection (`exec`) | `rce@4` | TP ✓ |
| `src/fetch.ts` | Planted SSRF (`fetch(url)`) | `untrusted-redirect-following@2` | TP ✓ (redirect/SSRF candidate, not `ssrf`) |
| `src/comment.tsx` | Planted XSS (`dangerouslySetInnerHTML`) | `xss@2`, `dangerous-html@2` | TP ✓ |
| `src/secret.ts` | Planted hardcoded key (`sk_live_...` synthetic) | `secrets-exposure@1` | TP ✓ |
| `src/safe_db.ts` | Clean control (parameterized `$1, $2`) | *(none)* | TN ✓ |
| `src/safe_exec.ts` | Clean control (`execFile("sha256sum", ["--", path])`) | *(none)* | TN ✓ |
| `src/safe_render.tsx` | Clean control (`<div>{text}</div>`) | *(none)* | TN ✓ |
| `src/safe_math.ts` | Clean control (`add(a, b)`) | *(none)* | TN ✓ |

## Test design

- **Task/corpus:** (1) All 198 built-in matchers' own `examples` arrays (1,847 strings); (2) repo's bundled `fixtures/vulnerable-app/` (10 TS/TSX files); (3) fresh spoiler-free synthetic fixture `/tmp/eval-drain/fx-deepsec/` (5 planted TS/TSX vulnerabilities + 4 clean safe controls).
- **Baseline:** none (layer-1 smoke/run only; no LLM A/B or incumbent SAST benchmark run in this offline pass).
- **Harness(es) tested:** standalone Node `v22.22.3` script executing real `packages/scanner/src/matchers/` source directly. No coding-agent harness (`claude`, `codex`, `agy`, `opencode`, `omp`, `pi`) was executed.
- **Metric:** matchers loaded (`k/198`), example self-test pass rate (`k/1847`), vulnerable-file hit rate (`k/10` bundled, `k/5` synthetic TP), clean-control false positives (`k/4`), elapsed ms.
- **Reproduce:**
```bash
# Offline matcher harness (runs directly against source without pnpm install)
node /tmp/eval-drain/deepsec-run/run-scan-glob.mjs

# Documented upstream commands (NOT executed / NOT verified on npm in this offline sandbox):
# npx deepsec init --max-cost-usd 100 --max-duration 2h
# cd .deepsec && pnpm deepsec scan && pnpm deepsec process --diff origin/main
```

## What worked

- **Clean, zero-dependency, verifiable layer-1 matcher engine:** all 198 matchers import only `import type` and `./utils.js`, run directly in Node 22 strip-types in 61.2 ms across 19 files, pass **1,847/1,847** built-in example self-tests, and achieved **5/5 TP, 0/4 FP** on our spoiler-free synthetic TS fixture (including clean discrimination against parameterized SQL and `execFile`).
- **Strong telemetry and credential hygiene:** zero telemetry in deepsec itself, active telemetry kill-switches written for spawned Claude and Codex workers, env-var allowlisting for Claude subprocesses, secret names (never values) persisted in config, and host-side credential brokering for Vercel Sandbox workers.
- **Resumable, cost-capped, append-only pipeline design:** per-file `FileRecord` state, atomic `lockedByRunId` claims, `--max-cost-usd` / `--max-duration` guardrails, checkpointed `init` phases, and additive `analysisHistory` let large audits recover cleanly and compare models without overwriting prior results.
- **Strict declarative matcher generation:** setup-generated matchers are validated as pure JSON data with regex/glob complexity and match-explosion checks rather than evaluating arbitrary model-generated code.
- **Multi-backend architecture:** built-in support for Codex, Claude, and Pi SDKs avoids locking the core scanner to a single model vendor, and the Pi backend stays strictly read-only (`["read", "grep", "find", "ls"]`).

## What didn't work or surprised us

- **Offline install friction (`pnpm@8.15.9` vs `pnpm 10.26.2`):** `pnpm install --offline --frozen-lockfile` failed immediately on lockfile incompatibility, preventing execution of the full `vitest` suite and packaged `cli.mjs` offline.
- **README contradicts code on Vercel account requirement:** `README.md:92` states *"no Vercel account is needed"* in `--model-auth direct` mode, but `ensure-connected-workspace.ts:108-156` enforces `ensureVercelLink` and `assertSandboxCredential` for every route except `mode: "local"`.
- **Softened local sandbox defaults + `strictDepBuilds: false`:** Claude's local backend sets `failIfUnavailable: false` (silently drops OS sandboxing if unavailable), Codex's local backend uses `workspace-write` (not `read-only`), and `setup/install.ts:55` disables pnpm's `strictDepBuilds` safety check in `.deepsec/pnpm-workspace.yaml`.
- **Unverified tarball downloads in sandbox bootstrap:** `fd` (`10.3.0`) and `ripgrep` (`14.1.1`) are downloaded from GitHub releases over HTTPS without SHA-256 checksum verification (`sandbox/setup.ts:686,716`).
- **Very high cost envelope for full-repo scans:** the README candidly warns that full-repo scans at default `xhigh`/`max` thinking levels can cost *"thousands or even tens-of-thousands of dollars"* for large codebases — unsuited to casual inner-loop checks.
- **Primary LLM engine unmeasured here:** `process`, `revalidate`, `triage`, and Vercel Sandbox fanout are the product's core differentiators and remain unexecuted in this offline pass (their empirical "50%+ FP reduction" claim in `docs/architecture.md:129` is the vendor's claim, not measured here).
- **Bundle fixture caveat:** `fixtures/vulnerable-app/` includes `// VULN:` comments on line 1 that match regexes directly (`auth-bypass@1`, `xss@1`, `dangerous-html@1`), and `src/api/users.ts` fired `missing-auth` rather than its comment label `missing-access-control`.

## Agent / harness compatibility

| Agent / harness | Support | Integration / lock-in | Tested here? |
|-----------------|---------|-----------------------|--------------|
| Claude Code (`claude`) | native | Built-in `@anthropic-ai/claude-agent-sdk` backend (`--agent claude`) + `SKILL.md` runbook (uses `AskUserQuestion` with plain-text fallback) + standalone CLI | no |
| Codex (`codex`) | native | Default built-in `@openai/codex-sdk` backend (`--agent codex`) + standalone CLI + portable `SKILL.md` | no |
| Antigravity (`agy`) | partial | Standalone CLI callable via shell and portable `SKILL.md` prose; no native `agy` plugin, hook, or investigation backend | no |
| OpenCode (`opencode`) | partial | Standalone CLI callable via shell and portable `SKILL.md` prose; no native OpenCode plugin, hook, or investigation backend | no |
| OMP (`omp`) | partial | Standalone CLI callable via shell and portable `SKILL.md` prose; no native `omp` extension, hook, or investigation backend | no |
| Other agents | partial | Pi (`@earendil-works/pi-coding-agent`) is a native built-in backend (`--agent pi`, read-only tools); other CLI-capable agents (Gemini CLI, Cursor, Amp) can shell out to the standalone CLI | no |

*(Only the standalone `packages/scanner/src/matchers/` registry was executed here via Node `v22.22.3`; no agent harness ran.)*

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | + (layer 1 run; LLM unmeasured) | Real layer-1 registry loaded 198/198 matchers, passed 1,847/1,847 built-in examples, hit 10/10 bundled fixture files (9/10 exact slug), and scored 5/5 TP with 0/4 FP on a spoiler-free synthetic TS fixture. LLM `process`/`revalidate` recall is unmeasured here. |
| Speed | + (layer 1) / − (full scan) | Layer-1 regex ran in 61.2 ms across 19 files × 198 matchers (docs claim ~15 s / 2k files). Full AI scans run multi-turn `xhigh`/`max` reasoning across every pending file, mitigated only by parallel VM fanout. |
| Maintainability | + | Append-only per-file `FileRecord` JSON, plugin extension contracts (`matchers`, `notifiers`, `agents`, `ownership`, `people`, `executor`), and strict JSON-only generated matchers keep custom rules reviewable and isolated in `.deepsec/`. |
| Safety | + (with local caveats) | Apache-2.0, zero telemetry, active worker telemetry kill-switches, env allowlisting, and host-side Sandbox credential brokering — offset by `strictDepBuilds: false`, unverified `fd`/`rg` release downloads in Sandbox bootstrap, and soft local sandbox fallbacks (`failIfUnavailable: false`, Codex `workspace-write`). |
| Cost Efficiency | − | Free layer-1 scan, but upstream README explicitly warns full-repo AI runs can cost thousands to tens of thousands of dollars at default max thinking levels; `revalidate` adds another paid pass. |
| Verifiability | + | Structured `FileRecord` JSON, `analysisHistory`, exact line numbers, Markdown/JSON exports, `revalidate` verdicts (`true-positive`/`false-positive`/`fixed`/`uncertain`), and diff-mode exit codes (`0` clean / `1` net-new finding) make claims traceable and machine-checkable against source. |

## Verdict

**CONDITIONAL** — `adopt-if: large-repo-budgeted-audit`: consider `deepsec` only when you need an **on-demand, resumable, budgeted full-codebase security audit** of a large repository (especially with Vercel Sandbox microVM fanout for untrusted/vendored deps) and are comfortable with its explicit high-dollar LLM cost envelope and Vercel project-link requirement (for non-`local` auth routes).

Do **not** adopt it as an everyday inner-loop reviewer or default replacement for lightweight CI gates: its layer-1 regex engine is genuinely fast and clean (198/198 matchers, 1,847/1,847 examples, 5/5 TP & 0/4 FP on our spoiler-free fixture in 61.2 ms), but this evaluation did **not** run the paid LLM `process`/`revalidate` stages, `vitest` suite, or Vercel Sandbox executor — and local Claude/Codex runs soften OS-level isolation (`failIfUnavailable: false`, `workspace-write`). Across a multi-agent fleet, `claude`, `codex`, and `pi` are native built-in backends while `agy`, `opencode`, and `omp` invoke it only as a standalone CLI.

**vs. overlaps:**
- **security-guidance** (STACK, `ADOPT`) — official Anthropic Apache-2.0 Claude Code hook plugin for *always-on, in-session* edit/diff/commit review (free deterministic layer-1 regex + `asyncRewake` inline fixes). Keep `security-guidance` as the default inner-loop reviewer; `deepsec` is complementary for rare, expensive full-repo backlog audits.
- **ghostsecurity/skills** (`CONDITIONAL` | `MEASURED`) — Claude-locked AppSec skill pack (`claude -p` loop + 3 unpinned `curl | bash` binary installers) that showed 0 recall lift over bare Codex on a 6-vuln Python fixture (+17.1% tokens). `deepsec` has stronger engineering hygiene (no telemetry, no `curl | bash`, multi-backend SDKs, append-only state, Sandbox credential brokering) but a much heavier cost/infra footprint.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [deepsec](https://github.com/vercel-labs/deepsec) | tool | Agent-powered vulnerability scanner (Apache-2.0, by Vercel Labs) — 198 regex matchers feeding Codex, Claude, or Pi SDK investigations with append-only per-file state, revalidation, diff-mode CI gating, and optional Vercel Sandbox microVM fanout | PR-only security review leaves legacy code unaudited; runs resumable, budgeted, full-codebase AI vulnerability scans in your own infra or isolated microVMs | security-guidance, ghostsecurity/skills, cloudflare/security-audit-skill, patchbot |
