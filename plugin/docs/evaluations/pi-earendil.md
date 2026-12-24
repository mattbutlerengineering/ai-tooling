# Evaluation: pi (earendil-works)

**Repo:** [earendil-works/pi](https://github.com/earendil-works/pi)
**Stars:** 129,065 | **Last updated:** 2026-12-23 (pushed) | **License:** MIT
**Last verified:** 2026-12-23
**Dev loop stage:** Implement (Agent Harness)
**Layer:** Tooling
**Agents / harnesses:** other

---

## What it does

Pi (`@earendil-works/pi-coding-agent` v1.11.0, MIT) is a minimal, extensible TypeScript agent toolkit and standalone terminal coding-agent harness — maintained as the successor monorepo to Mario Zechner's `badlogic/pi-mono` (retaining `@mariozechner/*` loader aliases in `packages/coding-agent/src/core/extensions/loader.ts` for backward compatibility).

The monorepo contains 12 packages (`agent`, `ai`, `chord`, `codemode`, `coding-agent`, `durable`, `env`, `evals`, `mcp`, `schema`, `telemetry`, `tui`) plus 5 apps (`p2`, `p2-mac`, `roam`, `roam-mac`, `roam-windows`). Rather than baking in sub-agents or plan mode, Pi keeps a compact default tool surface (`read`, `bash`, `edit`, `write` — with optional `powershell`, `grep`, `find`, `ls`), 101 provider modules under `packages/ai/src/providers/`, an opt-in QuickJS WASM `codemode` tool (`quickjs-wasi`), MCP client support, RPC/JSON/print automation modes, and a TypeScript SDK (`@earendil-works/pi-agent-core`, `@earendil-works/pi-ai`, `@earendil-works/pi-durable`).

### Relationship to `omp`, `pi-freehand`, and `microsoft/FreeHand`

- **[`can1357/oh-my-pi`](oh-my-pi.md) (`omp`, active fleet member):** Hard fork of `badlogic/pi-mono` (Pi's earlier upstream), which diverged into a Bun + ~55k-line Rust core CLI with 32 built-in tools, LSP/DAP integration, Hashline edits, and 40+ providers. Because `omp` is a separate hard fork, `earendil-works/pi` is a **sibling/upstream lineage**, not a package you install into `omp`. Notably, tools that target Pi specifically (such as [`entire-cli`](entire-cli.md)'s `cmd/entire/cli/agent/pi/`) integrate with `@earendil-works/pi-coding-agent` rather than `omp`.
- **[`seandavi/pi-freehand`](pi-freehand.md) (★50, no license, `SOURCE-ONLY`):** A thin third-party extension built *on top of* `pi`, stripping it to a single bash tool, minimal prompt, and nested-run usage meter.
- **[`microsoft/FreeHand`](freehand.md) (Wave 1, ★14,395, MIT, `RUN`, `CONDITIONAL`):** A completely separate Python coding-agent harness from Microsoft Research (unrelated to `seandavi/pi-freehand`), though it adapts its opt-in rolling compaction module (`src/freehand/runtime/compaction.py`) from `badlogic/pi-mono` (MIT, cited in FreeHand's `THIRD_PARTY_NOTICES.md` §5).

> **Catalog hygiene note:** [`evaluations/pi.md`](pi.md) is a second stub evaluation pointing to the exact same `earendil-works/pi` repository; it should be deduplicated against this evaluation during catalog sync.

## How we tested it

**Evidence:** REVIEW

We performed a source-level Safety Gate audit across `README.md`, `SECURITY.md`, `package.json`, `packages/coding-agent/package.json`, `packages/coding-agent/docs/{security,containerization,codemode}.md`, `packages/coding-agent/src/core/{auth-storage,trust-manager,project-trust,remote-catalog-provider,resolve-config-value,radius,bug-report,bug-report-upload,client-identity,settings-defaults,model-runtime,model-resolver,system-prompt,package-manager}.ts`, `packages/coding-agent/src/core/tools/{bash,index}.ts`, `packages/coding-agent/src/core/extensions/loader.ts`, `packages/coding-agent/src/utils/shell.ts`, `packages/coding-agent/src/cli/startup-ui.ts`, `packages/coding-agent/src/modes/interactive/components/first-time-setup.ts`, `packages/ai/src/cache-warming.ts`, and `packages/telemetry/src/index.ts`, plus offline zero-dependency static checks and repo-script tests on Node.js v22.22.3 with isolated `HOME=/tmp/eval-drain/home-pi` and `PI_OFFLINE=1` (checkout commit `a6f957f`).

**What was NOT run:** We did **not** install dependencies, run the `pi` CLI/TUI/RPC/SDK, execute the extension loader, invoke any live LLM turn, or run the `vitest` suite (`node_modules` is absent in the offline checkout and no registry installs were performed). No runtime benchmarks or edit-accuracy metrics are claimed.

## Test design

- **Task/corpus:** Offline supply-chain checks (`check-pinned-deps.mjs`, `check-entry-graphs.mjs`), zero-dependency Node test runner scripts (`scripts/*.test.mjs`, `scripts/model-catalog-protocol.test.ts`), and native TypeScript module import probes (`packages/telemetry/src/{noop,memory}.ts`, `packages/coding-agent/src/core/resolve-config-value.ts`).
- **Baseline:** Repository claims in `README.md`, `SECURITY.md`, and `packages/coding-agent/docs/{security,codemode}.md`.
- **Harness(es) tested:** None (offline Node.js v22.22.3 static/script checks only; `pi` CLI itself not executed).
- **Metric:** Process exit codes, test pass/fail counts, and source-verified security/config behavior.
- **Reproduce:**

```bash
mkdir -p /tmp/eval-drain/home-pi && cd /tmp/eval-drain/pi
HOME=/tmp/eval-drain/home-pi PI_OFFLINE=1 node scripts/check-pinned-deps.mjs
HOME=/tmp/eval-drain/home-pi PI_OFFLINE=1 node scripts/check-entry-graphs.mjs
HOME=/tmp/eval-drain/home-pi PI_OFFLINE=1 node --test \
  scripts/check-pinned-deps.test.mjs \
  scripts/check-released-changelogs.test.mjs \
  scripts/model-catalog-protocol.test.ts \
  scripts/package-artifacts.test.mjs \
  scripts/package-files.test.mjs \
  scripts/sync-versions.test.mjs \
  scripts/git-hooks.test.mjs \
  scripts/update-model-catalog-pin.test.mjs
HOME=/tmp/eval-drain/home-pi PI_OFFLINE=1 node -e "
Promise.all([
  import('./packages/telemetry/src/noop.ts'),
  import('./packages/telemetry/src/memory.ts'),
]).then(([n, m]) => console.log('telemetry exports:', Object.keys(n), Object.keys(m)));
"
```

### Observed output (excerpt)

- `node scripts/check-pinned-deps.mjs` → **exit 0** (all direct external deps pinned exact).
- `node scripts/check-entry-graphs.mjs` → `Entry point graphs are within budget.` (**exit 0**).
- 8 zero-dependency script test files → **36 passed, 0 failed** (exit 0, 6.2 s).
- `packages/telemetry/src/{noop,memory}.ts` import probe → succeeded on Node 22.22.3 native TS stripping (`NOOP_TELEMETRY_CONTEXT`, `NOOP_TELEMETRY_METRICS`, `NOOP_TELEMETRY_PROPAGATION`, `InMemoryTelemetryContext`, `telemetryNow`).
- Expected offline failures (no `node_modules` / sandboxed loopback):
  - Broader 15-file script test run → 64 tests: 46 passed, 18 failed (`check-runtime-deps.test.mjs` and `pre-commit-stage.test.mjs` missing `typescript` / `@biomejs/biome`; `local-package-install.test.mjs` missing options/deps; `preview-packages.test.mjs` loopback `fetch failed`).
  - `check-runtime-deps.mjs` and `check-ts-relative-imports.mjs` → `ERR_MODULE_NOT_FOUND: Cannot find package 'typescript'`.
  - Direct import of `packages/coding-agent/src/core/resolve-config-value.ts` → `ERR_MODULE_NOT_FOUND: Cannot find package 'cross-spawn'`.

## Safety Gate code audit

- **Tool execution loop (no sandbox / no approval prompts, by design):** `packages/coding-agent/src/core/tools/bash.ts` executes shell commands directly via `spawn()` under the invoking OS user's permissions without per-call approval prompts. `getShellEnv()` (`src/utils/shell.ts`) inherits all of `process.env` (prepending `getBinDir()` to `PATH`), so API keys/tokens in the process environment are visible to model-executed commands. On Windows, `powershell.ts` launches PowerShell with `-ExecutionPolicy Bypass`. Both `SECURITY.md` and `docs/security.md` explicitly declare local code execution, lack of sandboxing, and prompt injection out of scope, recommending Docker, Docker Sandboxes, OpenShell, or the Gondolin micro-VM extension (`docs/containerization.md`). Process groups are stopped/killed on abort or timeout (`killProcessTree`).
- **Codemode sandbox (stronger opt-in boundary):** `docs/codemode.md` runs model-generated JS inside a QuickJS WASM sandbox (`quickjs-wasi`) with no Node APIs, filesystem, network, or timers; scripts reach outside only through callable session tools (`tools.*`) and non-LLM `models`. Note that tool calls invoked by a script still run with host permissions and are not rolled back on script error.
- **Extension loading (unsandboxed in-process code):** `packages/coding-agent/src/core/extensions/loader.ts` loads TypeScript extension modules dynamically via `jiti` inside the main Pi process with full user permissions (no isolation). Extensions can intercept `project_trust`, register tools/providers, and invoke `execCommand`.
- **Project trust boundary (useful guard, documented leaks):** `trust-manager.ts` and `project-trust.ts` gate `.pi/{settings.json,mcp.json,extensions,skills,prompts,themes,SYSTEM.md,APPEND_SYSTEM.md}` and ancestor `.agents/skills` behind decisions saved in `~/.pi/agent/trust.json` (default `defaultProjectTrust: "ask"`, skipped in non-UI print/json/rpc modes unless `--approve` or `"always"`). Two honest caveats are documented in `docs/security.md`: project `sessionDir` is read *before* trust resolution, and context files (`AGENTS.override.md`, `AGENTS.md`, `CLAUDE.md`) load regardless of project trust.
- **Auth storage & config command execution:** `auth-storage.ts` creates the parent dir with `0o700` and `auth.json` with `0o600` (creation-only so admin ACLs remain intact), using `proper-lockfile` on the resolved real path to avoid symlink lock-splitting. `resolve-config-value.ts` supports `!`-prefixed config values executed via `execSync`/`spawnSync` (cached in memory for process lifetime) — powerful for secret managers, sensitive if an untrusted config is loaded. `client-identity.ts` embeds the Google AI Ultra installed-app OAuth client ID/secret (public per RFC 8252 §8.5; protected by loopback redirect, PKCE, and DPoP; `README.md` instructs forks to register their own).
- **Telemetry & analytics:** `packages/telemetry` is strictly vendor-neutral tracing/metrics contracts plus `NOOP_TELEMETRY_CONTEXT` and `InMemoryTelemetryContext`; grep across `packages/` found zero third-party analytics SDKs (PostHog/Sentry/Mixpanel/Amplitude/Datadog). First-time setup (`src/cli/startup-ui.ts`, `first-time-setup.ts`) includes an anonymous usage-sharing prompt (`enableAnalytics: false` default), gated strictly behind `PI_EXPERIMENTAL=1`, official distribution, default agent dir, and missing `settings.json`. `bug-report.ts` strips `trackingId`/`deviceId` and redacts URL credentials/sensitive keys before multipart upload to the Radius gateway `/v1/bug-reports` (`bug-report-upload.ts`).
- **Outbound network calls & `PI_OFFLINE` inconsistency:** Beyond configured LLM providers and MCP servers:
  1. `remote-catalog-provider.ts` fetches provider model overlays from `https://pi.dev/api/models/providers/<id>?types=chat,image,classifier` every 4 hours (sending `User-Agent` with Pi version).
  2. Only `utils/tools-manager.ts:105` explicitly sets `redirect: "manual"`; no global `_NoRedirect` HTTP wrapper was observed for provider/catalog fetches.
  3. Optional Radius gateway (`PI_RADIUS_GATEWAY`) serves auth, MCP, and bug-report uploads.
  4. **Minor `PI_OFFLINE` bug:** `package-manager.ts:84` treats only `1`/`true`/`yes` as offline, while `model-runtime.ts:254` and `model-resolver.ts:595` check `process.env.PI_OFFLINE === undefined` — meaning `PI_OFFLINE=0` still disables remote catalog refresh.
- **Default-on paid prompt cache warming:** `settings-defaults.ts:66` sets `cacheWarming: "idle"` (with `notices.cacheWarming: false`), keeping eligible prompt caches warm during active runs and up to 30 minutes idle when economics predict >=$0.05 savings (`packages/ai/src/cache-warming.ts`, `CACHE_WARMING_IDLE_CONTINUATION_PROBABILITY = 0.15`). Same cost-surprise category as [`microsoft/FreeHand`](freehand.md)'s `cache_keepalive_s: 240`.
- **Supply-chain hardening (strong):** Exact pinned direct deps (`check-pinned-deps.mjs` passed), `.npmrc` `save-exact=true` & `min-release-age=2`, `--ignore-scripts` throughout docs/CI/updater, explicit `allowScripts` deny-list in root `package.json`, and generated `packages/coding-agent/install-lock/` for reproducible pinning.

## What worked

- Exceptional supply-chain hygiene for a fast-moving JS/TS agent monorepo: exact direct pins verified offline, `min-release-age=2`, `--ignore-scripts`, `allowScripts` deny-list, and lockfile-backed install lock.
- Clean, composable package boundaries: `@earendil-works/pi-ai`, `pi-agent-core`, `pi-durable`, `pi-mcp`, `pi-codemode`, `pi-telemetry`, and `pi-tui` can be consumed independently as MIT libraries — explaining why `omp`, `pi-freehand`, `OpenClaw`, and `entire-cli` all build on or integrate with Pi's lineage.
- Honest, well-engineered security documentation (`SECURITY.md`, `docs/security.md`, `docs/containerization.md`) that explicitly states the lack of sandboxing, `sessionDir` pre-trust lookup, and `AGENTS.md` prompt-injection exposure instead of overselling safety.
- Thoughtful opt-in `codemode` architecture using QuickJS WASM (`quickjs-wasi`) with bounded output and store limits.
- Vendor-neutral `packages/telemetry` contracts with no hidden phone-home SDKs, plus credential redaction in bug reports.

## What didn't work or surprised us

- **No built-in sandbox or approval prompts**, full `process.env` inheritance into `bash`, and unsandboxed in-process `jiti` extension loading mean Pi must be containerized/VM-isolated for untrusted repositories or sensitive hosts.
- **Hidden cost behavior default:** `cacheWarming: "idle"` is enabled by default with `notices.cacheWarming: false`, sending economics-gated refresh calls for up to 30 min after runs settle unless set to `"off"`.
- **`PI_OFFLINE=0` inconsistency** between `package-manager.ts` and `model-runtime.ts` / `model-resolver.ts`.
- **Context files bypass project trust:** `AGENTS.override.md`, `AGENTS.md`, and `CLAUDE.md` load even when project trust is declined (documented, but still a prompt-injection vector unless context loading is disabled).
- **Large monorepo footprint / offline friction:** Running the CLI or most checks/tests requires installing npm dependencies (`typescript`, `vitest`, `cross-spawn`, `@biomejs/biome`, etc.); only supply-chain script checks and zero-dep module imports ran in the bare checkout.
- **Active duplication in catalog:** Both `evaluations/pi.md` and `evaluations/pi-earendil.md` map to `earendil-works/pi`.

## Agent / harness compatibility

Pi is itself a standalone agent harness and SDK toolkit — a competing/alternative harness rather than a plugin or skill inside the active fleet, and the upstream ancestor of `omp`.

| Agent / harness | Support | Integration / lock-in | Tested here? |
|-----------------|---------|-----------------------|--------------|
| Claude Code (`claude`) | none | Competing harness; reads `CLAUDE.md` as project context fallback (same convention, no runtime integration) | no |
| Codex (`codex`) | none | Competing harness; shares `AGENTS.md` / `.agents/skills` conventions | no |
| Antigravity (`agy`) | none | Competing harness; no native integration | no |
| OpenCode (`opencode`) | none | Competing harness; no native integration | no |
| OMP (`omp`) | none | Sibling hard fork of `badlogic/pi-mono` (diverged Bun + Rust core); incompatible package/extension ecosystem at runtime despite shared ancestry | no |
| Other agents | native | Standalone CLI (`@earendil-works/pi-coding-agent`), RPC/JSON/print automation, TypeScript SDK (`pi-ai`, `pi-agent-core`, `pi-durable`), and `@mariozechner/*` extension compat aliases; targeted directly by integrations like `entire-cli` and `OpenClaw` | no (offline repo scripts only) |

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | neutral | Not exercised hands-on (no live LLM calls or `vitest` run); clean modular architecture and strong static checks (`check-pinned-deps`, `check-entry-graphs`), but no verified task-accuracy claim here. |
| Speed | neutral | Minimal 4-tool default surface and QuickJS `codemode` batching are designed to reduce round-trips, but unmeasured in this offline review. |
| Maintainability | + | Well-factored 12-package MIT monorepo with exemplary supply-chain discipline, clear RFCs/docs, backward-compatible `@mariozechner/*` aliases, and explicit local artifact packing scripts. |
| Safety | - | Zero built-in sandboxing or approval prompts, full `process.env` inheritance in `bash`, unsandboxed `jiti` extensions, `!`-command config execution, and `AGENTS.md`/`CLAUDE.md` loading outside project trust (partially offset by `trust.json`, `0o600` `auth.json`, QuickJS `codemode`, and containerization docs). |
| Cost Efficiency | +/- | Minimal default tool surface and `codemode` output filtering help control tokens, but default `cacheWarming: "idle"` with `notices.cacheWarming: false` can trigger paid background cache-refresh calls unless opted out. |
| Verifiability | + | Structured session logs, JSON/RPC modes, `packages/telemetry` vendor-neutral span/metric contracts, redacted bug-report bundles, and `packages/evals` harness infrastructure support inspectable runs (though not executed hands-on here). |

## Verdict

**CONDITIONAL** — `adopt-if: building-custom-agent-or-containerized-harness`

`earendil-works/pi` is the strongest **MIT-licensed TypeScript agent toolkit and minimal-harness foundation** in the catalog — with rare supply-chain rigor, clean composable packages (`pi-ai`, `pi-agent-core`, `pi-durable`, `pi-tui`, `pi-codemode`, `pi-telemetry`), honest security boundaries, and massive ecosystem gravity (★129K, backing `OpenClaw`, `entire-cli`, and the `badlogic/pi-mono` lineage that spawned `omp` and influenced `microsoft/FreeHand`).

However, for our active fleet (`claude`, `codex`, `agy`, `opencode`, `omp`), **do not install Pi just to duplicate `omp`** — `omp` already covers the Pi-lineage terminal agent slot with deeper native LSP/DAP/Hashline tooling, while Pi shares the same unsandboxed local-user risk profile (plus default-on `cacheWarming: "idle"` and `AGENTS.md`/`CLAUDE.md` loading outside project trust).

Adopt `earendil-works/pi` **only if**:
1. You are **building a custom agent/app** on `@earendil-works/pi-ai` / `pi-agent-core` / `pi-durable`, **or**
2. You specifically want the minimal extensible Pi CLI inside a **container/VM sandbox** (with `cacheWarming: "off"` if cost-sensitive and explicit `PI_OFFLINE=1` when air-gapped).

Prefer `earendil-works/pi` (or [`microsoft/FreeHand`](freehand.md) for ultra-minimal Python) over the unmaintained, no-license [`seandavi/pi-freehand`](pi-freehand.md). Follow-up: deduplicate [`evaluations/pi.md`](pi.md) into this entry, and promote to a `RUN` evaluation only if Pi is scheduled to replace or supplement `omp`.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [pi](https://github.com/earendil-works/pi) | harness | Minimal, extensible MIT TypeScript agent toolkit and coding-agent CLI (successor to `badlogic/pi-mono`) — 12 packages (`pi-ai`, `pi-agent-core`, `pi-durable`, `pi-tui`, `pi-codemode`, `pi-mcp`, `pi-telemetry`), 101 providers, QuickJS codemode sandbox, supply-chain hardening; no built-in OS sandbox | Want a clean, composable MIT agent toolkit or minimal extensible coding CLI (upstream lineage of `omp`/`pi-freehand`) rather than a monolithic harness | oh-my-pi, freehand, pi-freehand, opencode, aider, command-code |
