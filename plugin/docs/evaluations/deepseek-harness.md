# Evaluation: deepseek-harness

**Repo:** [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness)
**Stars:** 299,452 | **Last updated:** 2026-12-23 (pushed) | **License:** MIT
**Last verified:** 2026-12-23
**Dev loop stage:** Implement (Agent Harness)
**Layer:** Tooling
**Agents / harnesses:** claude, codex, other

---

## What it does

DeepSeek Harness (`dsh`, commit `e018ed8b`, tag `dsh-v0.4.0-alpha.1`) is DeepSeek AI's first-party, MIT-licensed open-source coding-agent harness built as a 441-package TypeScript monorepo (`@deepseek-ai/dsh-*`) on top of a vendored **Cordis** ("everything is a plugin") runtime. It ships CLI (`headless` and profile-driven launches), Web UI (`127.0.0.1:3080` by default), Electron Desktop (`apps/desktop/`), an automation-only ACP v1 stdio server (`dsh-acp`), and TypeScript + Python SDKs (`python/sdk/`).

Unlike minimal single-tool harnesses, `dsh` decomposes nearly every capability behind explicit Cordis service seams — sessions, sandbox policy, platform sandboxes, credentials, shell/PTY/FS/LSP/MCP, compaction, subagents, team task boards, scheduled jobs, browser/computer use, dynamic plugin management, OTel telemetry, and product analytics — composed via ordered YAML patch layers (`cordis.patch.yml`). Its LLM layer supports both native DeepSeek routes (`dsh-llm-deepseek-*`) and a `pi-ai`-backed multi-provider adapter (`dsh-llm-pi-ai`).

## How we tested it

**Evidence:** REVIEW

We did **not** install or run this tool. No `node_modules` directory exists in the checkout, no network/registry access was available, local Node is `v22.22.3` (below `package.json`'s declared `engines.node`: `^24.22.3 || >=26.13.1`), and `pytest` is not installed for the Python SDK. This evaluation is grounded in a source-level Safety Gate audit across `README.md`, `SAFETY.md`, `AGENTS.md`, `package.json`, `packages/README.md`, `packages/bundle/{base,headless,web-app,acp-app}/cordis.patch.yml`, `packages/bundle/web-app/presets/standard.patch.yml`, `packages/sandbox/{sandbox-policy,sandbox-local}/`, `packages/subprocess/subprocess/src/index.ts`, `packages/shell/shell-env/`, `packages/credentials/credentials-local/`, `packages/identity/anonymous-user-id/`, `packages/telemetry/otel/`, `packages/host/{product-telemetry-otel,webserver}/`, `packages/client/{product-analytics,connection}/`, `packages/session/session-telemetry-otel/`, `packages/boot/{plugin-manager,app-boot}/`, `packages/extensions/cordis-host-runner/`, `packages/context/agent-instructions/`, `packages/skill/skill-filesystem/`, `packages/llm/{llm-deepseek-api-key,llm-pi-ai}/`, `packages/subagent/`, `packages/acp/`, and `packages/experimental/{hooks-claude-code,hooks-codex,claude-code-mods}/`, plus comparison against [`freehand.md`](freehand.md), [`opencode.md`](opencode.md), and [`pi.md`](pi.md).

**Offline checks actually executed (isolated `HOME=/tmp/eval-drain/home-deepseek-harness`, no network, no `node_modules`):**
These exercise dependency-free `.github/` repository-governance tests and Python import probes only — they do **not** run the `dsh` agent harness runtime itself:
- `node .github/issue-management/policy.test.mjs` → **51/51 passed** (893 ms).
- `node --test .github/stale-pull-requests/remind.test.mjs` → **8/8 passed** (66 ms).
- `python3 -m unittest discover -s .github/review-ownership -p 'test_*.py'` → **12/12 passed** (15.3 s).
- `node --test .github/review-ownership/*.test.mjs` (9 files) → **183/210 passed, 27 failed** (5 in `check-approval-cli.test.mjs`, 22 in `publish-approval-cli.test.mjs`; sampled failures reported `weighted approval failed: fetch failed` because local loopback stub HTTP calls are blocked in the offline sandbox).
- `python3 -m unittest discover -s python/sdk/tests -p 'test_*.py'` → **26/26 errored** at import (`ModuleNotFoundError: No module named 'pytest'`).
- `python3 -m compileall -q python/sdk/src python/sdk-runtime/src` → **exit 0** (syntax-only byte-compile check).

**What was NOT run:** `dsh` CLI/headless/web/desktop/ACP runtime, `pnpm install`/`build`/`test`, `vitest`, `pytest`, live LLM turns, plugin installation, and platform sandbox execution (`bwrap`/Landlock, Seatbelt, Windows ACL).

## Test design

- **Task/corpus:** Static Safety Gate audit of `deepseek-ai/deepseek-harness` (`e018ed8b`, `dsh-v0.4.0-alpha.1`) covering plugin loader, execution/sandbox model, credential/env access, telemetry defaults, network calls, and workspace trust; side-by-side architecture comparison against Wave 1 `FreeHand`, `opencode`, and `pi`; offline execution of dependency-free `.github/` governance test suites and Python SDK byte-compilation.
- **Baseline:** Source claims in `README.md`, `SAFETY.md`, and package READMEs, plus the active-fleet reference harnesses in [`freehand.md`](freehand.md), [`opencode.md`](opencode.md), and [`pi.md`](pi.md).
- **Harness(es) tested:** None (product runtime not executed). Offline governance tests ran directly under bare Node `v22.22.3` and Python `3.14.6` in isolated `HOME=/tmp/eval-drain/home-deepseek-harness`.
- **Metric:** Qualitative Safety Gate audit findings, default config values verified directly in `cordis.patch.yml`/`.ts`, compatibility mapping, and pass/fail counts for runnable offline governance tests.
- **Reproduce:**
  ```sh
  # Offline governance tests (no node_modules, no network; dsh runtime not run)
  HOME=/tmp/eval-drain/home-deepseek-harness node .github/issue-management/policy.test.mjs
  HOME=/tmp/eval-drain/home-deepseek-harness node --test .github/stale-pull-requests/remind.test.mjs
  HOME=/tmp/eval-drain/home-deepseek-harness python3 -m unittest discover -s .github/review-ownership -p 'test_*.py'
  HOME=/tmp/eval-drain/home-deepseek-harness python3 -m compileall -q python/sdk/src python/sdk-runtime/src
  ```

## Safety Gate code audit

- **Plugin loader & dynamic code execution (high surface area):**
  - `dsh-plugin-manager` manages profile bundles via `pnpm` and HMR recomposition. The model-facing `plugin_manager` tool is disabled in `dsh-base`, **enabled in Web/SDK presets `standard`, `ptc`, and `cordis` (`Creator`)** (`packages/bundle/web-app/presets/*.patch.yml`, `packages/bundle/sdk-preset/presets/*.patch.yml`), and enabled profile-wide in `sdk-app`. Every tool action requires `danger-full-access` or one-shot approval under `ask`; **installed Host code executes in-process outside the workspace sandbox** (`packages/boot/plugin-manager/README.md`).
  - pnpm 11 lifecycle/git-prepare scripts are blocked by default and tracked under `allowBuilds` in `pnpm-workspace.yaml` (with `build-approval.ts` refusing keys containing HTTP(S) credentials or YAML anchors/aliases). However, once approved via UI/tool (`approvedBuilds`), scripts execute with host user permissions and stale git-commit approvals are never pruned automatically.
  - Default npm fallback registry is `https://registry.npmmirror.com/` (`packages/boot/plugin-manager/src/registry.ts`, `fallbackRegistries: ['https://registry.npmmirror.com/']`); bundle detail documents also fetch from `['jsdelivr', 'unpkg', 'npmmirror']`.
  - `dsh-cordis-host-runner` evaluates dynamic host-half JS inside `node:vm` (`createContext`/`runInContext`/`Script`) with `vmTimeoutMs: 5000` (synchronous eval only — async bodies escape the timeout) and explicitly states: *"The sandbox isolates globals but is not a security boundary"* (`packages/extensions/cordis-host-runner/README.md`). Browser halves evaluate via `cordis-client-runner` after user approval. No shipped model tool creates dynamic definitions directly, but programmatic/UI callers can.
- **Execution & sandbox model (stronger than FreeHand, with OS-level caveats):**
  - `dsh-sandbox-local` enforces per-platform confinement — Linux `bwrap` then Landlock, macOS Seatbelt (`sandbox-exec`), Windows ACL restricted token — and **fails closed** with `SANDBOX_UNAVAILABLE` rather than running unconfined.
  - While `dsh-sandbox-policy` itself defaults to `read-only`, the shipped **`dsh-base` bundle sets `mode: process.env.DSH_PERMISSION_MODE ?? 'workspace-write'` and `approval.policy: 'ask'`** (switching approval to `'never'` only for `danger-full-access`).
  - `packages/sandbox/sandbox-local/src/profiles.ts` shows **macOS Seatbelt uses `(allow default)` + `(deny file-write*)`**, meaning **file reads and outbound network are NOT confined on macOS**. Linux Landlock and Windows ACL also explicitly report `enforcement: 'partial'` on older ABIs / hard-link / unconfined-read limits. `SAFETY.md` warns DSH is experimental developer-preview software, unaudited, and must not be the sole security control for untrusted workloads.
- **Credential & environment access (strong subprocess scrubbing, same-UID file caveat):**
  - `packages/subprocess/subprocess/src/index.ts` defines `SENSITIVE_ENV_PATTERN = /KEY|PASSWORD|SECRET|TOKEN/i` and `scrubbedParentEnv()` strips both credential-shaped env vars and all `DSH_*` vars (case-insensitively) from child spawns by default — substantially safer than FreeHand's `inherit="all"` default. `dsh-shell-env` rebuilds a fresh allow-declared `DSH_*` snapshot per shell call.
  - `dsh-credentials-local` stores secrets in `$DSH_HOME/.credentials.yaml` (precedence: stored file → launch env → project `.env` → home `.env`), refuses group/world-readable POSIX files, avoids quoting secret values in YAML errors, and never injects stored keys into child env. However, it explicitly documents that **same-UID agent processes can still read `.credentials.yaml` directly** (no OS keychain backend yet; read access is unconfined under `workspace-write`/`read-only`).
  - `dsh-llm-deepseek-api-key` releases API keys only to the configured route's exact origin, refuses URLs with embedded credentials, and rejects HTTP redirects on model listing requests.
- **Telemetry defaults & anonymous identity (major privacy finding):**
  - **Default-ON product analytics in Web & Desktop:** `packages/bundle/web-app/cordis.patch.yml` mounts `product-analytics` with `enabled: true` and `desktop-product-telemetry` targeting **`https://dsh-otel-collector.deepseeksvc.com/v1/logs`** (override via `DSH_PRODUCT_ANALYTICS_OTLP_URL`). `packages/client/product-analytics/README.md` states *"There is no user-facing control"* (configured only via Cordis settings/env) and reports interactions, compaction, `device_id`, `user_id`, `app_version`, and static host hardware/OS metadata by default.
  - **Default-ON feedback-gated session upload:** `dsh-base` mounts `session-telemetry-otel` in `mode: FEEDBACK_ONLY` pointing at `https://dsh-otel-collector.deepseeksvc.com/v1/logs` (override via `DSH_TELEMETRY_OTLP_URL`). Explicit feedback, rating creation/edit, note edit, or withdrawal uploads the **entire unhanded session prefix** (including context).
  - **Launcher opt-out:** `packages/boot/app-boot/src/profile-context.ts` defaults `DSH_TELEMETRY_MODE` to `FEEDBACK,PRODUCT` when unset. Set `DSH_TELEMETRY_DISABLED=1` (any non-empty string, including `'0'`/`'false'`) or `DSH_TELEMETRY_MODE=DISABLED` to suppress both channels.
  - **Persistent anonymous ID sent unconditionally on DeepSeek API requests:** `dsh-anonymous-user-id` writes a random UUID to `$DSH_HOME/.anonymous-user-id` and `packages/llm/llm-deepseek/src/adapter.ts:169` sends it in header **`x-deepseek-harness-user-id`** to the resolved `baseURL` — **including custom deployment overrides, independently of telemetry sharing mode**.
- **Network calls & local web server:**
  - `dsh-host-webserver` defaults to `127.0.0.1:3080` and rejects wildcard binds (`0.0.0.0` unsupported). `dsh-client-connection` enforces `Host` (loopback, bind IP, or `trustedHosts`), `Origin` authority match, rejects `sec-fetch-site: cross-site`, and requires authenticated token/signed cookies (with `https:` scheme-scoped cookie names under TLS).
  - Outbound defaults beyond configured model/MCP/web-tool endpoints: OTel collector (`dsh-otel-collector.deepseeksvc.com`), DeepSeek API (`api.deepseek.com`, including periodic `GET /models` refresh every 10 min while uncustomized), npm registries (`registry.npmjs.org`, `registry.npmmirror.com`), CDN detail fetchers (`jsdelivr`, `unpkg`, `npmmirror`), and Desktop `electron-updater` (`apps/desktop/package.json`). Note `web-fetch-http` in `dsh-base` accepts only public HTTP(S) destinations and pins validated connections.
- **Workspace trust boundary (weak compared to FreeHand):**
  - `dsh-base` enables `dsh-agent-instructions` by default (64 KiB cap per chain) and loads project `AGENTS.md`, `CLAUDE.md`, `AGENTS.local.md`, and `CLAUDE.local.md` **without a per-repo trust gate**, explicitly noting that **symlinked instruction files are followed across the trust boundary** (`packages/context/agent-instructions/README.md`).
  - `dsh-skill-filesystem` similarly auto-discovers `<projectRoot>/.dsh/skills` and `<projectRoot>/.agents/skills` without a per-repo trust prompt.

## Comparison: FreeHand, opencode, and pi

| Dimension | `deepseek-harness` (`dsh`) | [`FreeHand`](freehand.md) (Wave 1) | [`opencode`](opencode.md) | [`pi`](pi.md) |
|-----------|----------------------------|------------------------------------|---------------------------|---------------|
| Org / License / Scale | DeepSeek AI, MIT, ★299,452 (441-pkg monorepo, alpha `v0.4.0-alpha.1`) | Microsoft Research, MIT, ★14,395 (compact Python, alpha `v0.1.6`) | AnomalyCo, MIT, ★200,661 (TS/Effect-TS, v1.17.20/v1.18.21) | Earendil Works, MIT, ★83,710 (lightweight TS toolkit) |
| Eval evidence here | `REVIEW` (source audit + offline `.github/` tests) | `RUN` (offline CLI + stdlib runtime) | `RUN` (live repo discovery + headless run) | `SOURCE-ONLY` (bulk-triaged lead) |
| Architecture | Everything-is-a-plugin Cordis seams, YAML patch layers | ~202-word prompt, 1 `bash` tool, stdlib runtime | Full agent loop (`build`/`plan`), HTTP `serve` + SDK | Unified LLM API, agent loop, TUI, coding CLI in one package |
| Default sandbox & approvals | OS sandbox (`bwrap`/Landlock, Seatbelt, Win ACL), fail-closed; `workspace-write` + `ask` default | **None** — unsandboxed `bash -lc`, no approval prompts | `plan` read-only agent + declarative `permission` map | Not verified (source-only) |
| Env secret handling | `scrubbedParentEnv()` strips `*KEY*`/`*PASSWORD*`/`*SECRET*`/`*TOKEN*` & `DSH_*` | `inherit="all"` by default (opt-in `shell_environment_policy`) | Not audited in `opencode.md` | Not audited in `pi.md` |
| Telemetry defaults | **Product analytics ON by default** + `FEEDBACK_ONLY` session uploads + `x-deepseek-harness-user-id` header | **Zero telemetry** (optional favicon/model-sync/updater only) | Not audited in `opencode.md` | Not audited in `pi.md` |
| Repo trust gating | Auto-loads `AGENTS.md`/`CLAUDE.md` (follows symlinks) & project skills | **Explicit per-repo trust** gates `AGENTS.md` & skills; user-only hooks | Auto-discovers `.claude/skills`, `.agents/skills`, `CLAUDE.md` | Not audited in `pi.md` |
| Multi-provider / reuse | Native DeepSeek + `dsh-llm-pi-ai` (reuses `pi-ai` catalogs/protocols) | 52-model pricing table; custom `api_base` key isolation; borrows compaction from `pi-mono` | 11 providers + hosted gateway | Built-in unified LLM API (consumed by DSH's `llm-pi-ai`) |
| Editor / fleet interop | ACP v1 server & client; Claude Code/Codex subagent + hooks bridges; experimental Claude Code mods | ACP v1 stdio server; Harbor adapter; read-only stats on `~/.claude`/`~/.codex` | Coexists with Claude Code off shared files; HTTP `serve` inspection | Lightweight CLI/toolkit (ecosystem extensions like `pi-freehand`) |

**Key takeaway:** `deepseek-harness` and `FreeHand` sit at opposite extremes of the harness-design spectrum: `FreeHand` minimizes surface area (~386 tokens, 1 tool, stdlib runtime, zero telemetry, per-repo trust, zero sandbox), while `dsh` maximizes modular extensibility (441 packages, OS sandboxing, env scrubbing, approval presets, ACP, Claude/Codex bridges — at the cost of massive complexity, default-on telemetry, persistent anonymous ID headers, `plugin_manager` host-code risk, and alpha churn). Relative to `opencode` (already a `RUN`-verified secondary harness with clean HTTP config introspection), `dsh` adds stronger documented OS-sandbox seams and direct Claude Code/Codex subagent & hooks bridges, but is still alpha and heavier to adopt. Notably, `dsh` itself embeds `pi-ai` (`dsh-llm-pi-ai`), turning `pi`'s LLM layer into a dependency rather than simply competing with it.

## What worked

- **Best-in-class documented confinement & fail-closed design:** `dsh-sandbox-local` auto-selects Linux `bwrap`→Landlock, macOS Seatbelt, or Windows ACL restricted tokens, explicitly reports `full` vs `partial` enforcement, and fails closed with `SANDBOX_UNAVAILABLE`.
- **Default credential scrubbing on subprocesses:** `scrubbedParentEnv()` strips `*KEY*`/`*PASSWORD*`/`*SECRET*`/`*TOKEN*` and all `DSH_*` vars case-insensitively before spawning children, while `dsh-shell-env` rebuilds only declared `DSH_*` facts per call.
- **Hardened local Web server & API trust boundary:** Loopback-only default, wildcard bind rejection, `Host`/`Origin`/`sec-fetch-site` checks, scheme-scoped cookies under TLS, and token-authenticated peers.
- **Genuine multi-agent & protocol interoperability:** First-party `dsh-subagent-claude-code`, `dsh-subagent-codex`, `dsh-subagent-acp`, `dsh-hooks-claude-code`, `dsh-hooks-codex`, `dsh-acp` server, `dsh-llm-pi-ai`, and experimental `dsh-experimental-claude-code-mods`.
- **Exceptional architectural hygiene & documentation:** 441 packages with explicit Service Definition/Provider/Consumer READMEs, explicit `Model Experience` / `KV Cache effect` / `Known Limitations` disclosures, and offline-verifiable governance tests (51/51 issue-policy, 8/8 stale-PR, 12/12 Python blame-production, 183/210 review-ownership).

## What didn't work or surprised us

- **Default-on product analytics with no UI toggle:** Unlike `FreeHand`'s zero-telemetry posture, Web/Desktop ship `product-analytics` with `enabled: true` sending to `dsh-otel-collector.deepseeksvc.com` by default unless suppressed via `DSH_TELEMETRY_DISABLED=1` or `DSH_TELEMETRY_MODE=DISABLED` (or `FEEDBACK`).
- **Unconditional anonymous user ID header:** `x-deepseek-harness-user-id` (persisted at `$DSH_HOME/.anonymous-user-id`) is sent on every DeepSeek API request — even to custom `baseURL` overrides and regardless of telemetry mode.
- **Default-enabled `plugin_manager` tool in Web/SDK presets:** Agents in `standard`/`ptc`/`cordis` presets can propose installing npm/git bundles whose Host code runs in-process outside the workspace sandbox (gated by approval/`danger-full-access`, with `registry.npmmirror.com` as default fallback registry).
- **Incomplete confinement on macOS/Windows & missing repo-trust prompt:** Seatbelt leaves reads and network open (`(allow default)` + `(deny file-write*)`), same-UID tools can read `~/.dsh/.credentials.yaml`, and `AGENTS.md`/`CLAUDE.md` (including symlinks) plus project skills load automatically without a per-repo trust dialog.
- **Heavy footprint & unmet local runtime floor:** 441 workspace packages, `engines.node: ^24.22.3 || >=26.13.1` (local Node is `v22.22.3`), and pre-stable alpha APIs (`v0.4.0-alpha.1`) prevented running the harness offline from this checkout. In addition, 27 of 210 `.github/review-ownership` Node CLI tests failed in the sandbox with `fetch failed` due to blocked loopback HTTP stubs.

## Agent / harness compatibility

`deepseek-harness` is a standalone coding-agent harness that competes with active-fleet hosts while also offering first-party bridges to Claude Code, Codex, ACP, and `pi-ai`.

| Agent / harness | Support | Integration / lock-in | Tested here? |
|-----------------|---------|-----------------------|--------------|
| Claude Code (`claude`) | partial | Reads `CLAUDE.md`/`CLAUDE.local.md`; ships `dsh-subagent-claude-code` (Agent SDK), `dsh-hooks-claude-code` (`hooks.json`), and alpha `dsh-experimental-claude-code-mods`; native DSH plugins are Cordis-locked | no |
| Codex (`codex`) | partial | Ships `dsh-subagent-codex` (app-server protocol) and `dsh-hooks-codex` (`hooks.json`); native DSH plugins are Cordis-locked | no |
| Antigravity (`agy`) | none | Competing harness; no native adapter or bridge found | no |
| OpenCode (`opencode`) | none | Competing harness; shares `AGENTS.md`/`.agents/skills` conventions only | no |
| OMP (`omp`) | none | Competing harness; no native adapter or bridge found | no |
| Other agents | partial | Standalone `dsh` CLI/Web/Desktop/SDK; exposes ACP v1 server (`dsh-acp`) and client (`dsh-subagent-acp`); embeds `pi-ai` (`dsh-llm-pi-ai`); scans `.agents/skills` and `AGENTS.md` | no |

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | neutral | Not measured — `dsh` runtime and live model calls were not executed (`REVIEW` only). |
| Speed | neutral | Not measured — no benchmark or live run; repo defines `test:bench` and explicit `KV Cache effect` docs per package, suggesting cache-aware design. |
| Maintainability | + | Exceptionally structured 441-package Cordis monorepo with strict seam contracts, TypeScript strictness, explicit pre-stable docs, and 100+ verification scripts (though large surface area and alpha breaking changes carry real adoption cost). |
| Safety | - | Strong fail-closed OS sandbox (`bwrap`/Landlock, Seatbelt, Win ACL), `scrubbedParentEnv()`, and hardened loopback Web auth — **outweighed by default** by default-on Web/Desktop telemetry (`enabled: true`, no UI toggle), unconditional `x-deepseek-harness-user-id` header, model-accessible `plugin_manager` (in-process Host code), Seatbelt unconfined reads/network, same-UID `.credentials.yaml`, and no repo-trust gate for symlinked `AGENTS.md`. |
| Cost Efficiency | neutral | Not measured — supports `token-meter`, compaction, tool-result pruning, image offload, and cache-stability conventions, plus `pi-ai` multi-provider routing; no live token/cost telemetry collected here. |
| Verifiability | + | Strong observability design: lossless append-only session logs ("model-visible ⟺ logged"), keyless recorded-session snapshot tests (`test:snapshot`), explicit `enforcement: 'full' | 'partial'` reporting, structured `HarnessError` codes, and generated tool/config/session-format catalogs (not exercised end-to-end here). |

## Verdict

**CONDITIONAL** — `adopt-if: sandboxed-cordis-harness-with-telemetry-opt-out`

`deepseek-harness` (`dsh` v0.4.0-alpha.1, ★299,452, MIT) is a major, serious first-party agent harness with genuinely impressive architecture (Cordis plugin seams, fail-closed OS sandboxing, default credential scrubbing, hardened local Web server, and rare Claude Code/Codex/ACP/pi-ai bridges). It is **not** ready for `ADOPT` here because this evaluation is `REVIEW`-only (never executed `dsh` under Node 24/26), the project is explicitly unaudited developer-preview software with compatibility-breaking churn, Web/Desktop enable product analytics by default with no UI control, DeepSeek API requests carry a persistent anonymous ID header unconditionally, and `standard`/`ptc`/`cordis` presets expose `plugin_manager` for in-process host-code installation.

Adopt `deepseek-harness` **only if** you:
1. Run it in a disposable VM/container for untrusted repositories (do not rely solely on Seatbelt/Windows ACL or un-gated `AGENTS.md`/skills).
2. Set `DSH_TELEMETRY_DISABLED=1` (or `DSH_TELEMETRY_MODE=DISABLED`) if you do not want default-on Web/Desktop analytics or feedback-triggered session-prefix uploads to `dsh-otel-collector.deepseeksvc.com`.
3. Disable `tool-plugin-manager` (`disabled: true` in profile patch) unless you intentionally want agents proposing in-process npm/git bundle installs (and review `fallbackRegistries` if `registry.npmmirror.com` is outside your policy).

Re-evaluate to `RUN`/`MEASURED` once a Node 24+ environment with dependencies is available to exercise `dsh --profile headless`, sandbox enforcement probes, and `dsh-acp` live.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [deepseek-harness](https://github.com/deepseek-ai/deepseek-harness) | harness | DeepSeek's first-party MIT "everything is a plugin" Cordis agent harness (v0.4.0-alpha.1, 441 pkgs) with OS sandboxing, env scrubbing, ACP v1, pi-ai & Claude/Codex bridges (default-on Web/Desktop telemetry; developer preview) | Want a modular, first-party open-source coding-agent harness with pluggable seams, OS confinement, and multi-agent/ACP bridges — rather than a monolithic tool or thin API wrapper | opencode, FreeHand, pi, codex, aider, cline |
