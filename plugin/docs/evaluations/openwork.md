# Evaluation: OpenWork

**Repo:** [different-ai/openwork](https://github.com/different-ai/openwork)
**Stars:** 24,869 | **Last updated:** 2026-12-24 (pushed) | **License:** Split — MIT (outside `ee/`) + OpenWork EE License (`ee/`, source-available; converts to MIT after 2 years; prior `ee/` releases FSL-1.1-MIT)
**Last verified:** 2026-12-23
**Dev loop stage:** Agent Orchestration
**Layer:** Tooling
**Agents / harnesses:** opencode, claude, codex, other

---

## What it does

OpenWork (`different-ai/openwork`, HEAD `2610bed`) is an open-source desktop alternative to Claude Cowork built on [OpenCode](https://github.com/anomalyco/opencode) — a React UI (`apps/app`), Electron shell (`apps/desktop`), and local HTTP server (`apps/server`) for macOS, Windows, and Linux where agents operate on local files, connect 50+ model providers (BYOK or hosted), run scheduled automations, use an embedded browser panel, and share skills/MCP servers.

The monorepo also ships **OpenWork Den** under `ee/` — a separate source-available control plane (`ee/apps/den-api`, `den-web`, `den-gateway`, `gateway`, `headless-runner`, `workbot`, `mobile-ios`) providing SSO/SCIM, desktop policy enforcement, inference routing, and a remote **OpenWork MCP** gateway (`https://api.openworklabs.com/mcp/agent` exposing `search_capabilities`, `execute_capability`, `list_skills`, `get_skill`). GitHub reports `NOASSERTION` because the repository uses a directory-split license (`LICENSE`, `REUSE.toml`, `ee/LICENSE`).

### How it compares to `opencode`, `orca`, and `herdr-app`

| Tool | License | Primary role | Runtime / UI | Multi-agent model |
|------|---------|--------------|--------------|-------------------|
| **`openwork`** (`different-ai/openwork`) | Split: **MIT** (`apps/`, `packages/`) + **EE** (`ee/`, source-available) | Desktop Cowork workspace + optional org control plane | Electron + React + `openwork-server` + bundled `opencode`/`opencode2` sidecars | Single embedded OpenCode engine (+ optional Den cloud/MCP gateway for team skill sharing) |
| **`opencode`** (`anomalyco/opencode`) | MIT | Core coding agent harness | Terminal TUI + desktop + scriptable HTTP `serve` | Direct agent CLI/server; no Cowork shell or org control plane |
| **`orca`** (`stablyai/orca`) | MIT | Parallel agent IDE ("ADE") | Electron + WebGL terminals + mobile companion + CLI | Parallel git worktrees across Codex, Claude Code, OpenCode, Pi |
| **`herdr-app`** (`herdrdev/herdr-app`) | Apache-2.0 | Native GPUI desktop client for `herdr-core` (`hc`) | Rust GPUI + QuickJS mods (macOS/Linux/Windows) | Multi-agent terminal multiplexer UI with OSC 7501 status sidebar |

Unlike `orca` and `herdr-app`, OpenWork is **not** a parallel-worktree or multi-TUI coding-agent multiplexer; it is a **file/knowledge-work desktop workspace** around OpenCode (plus an enterprise team/MCP plane under `ee/`). If you already run raw `opencode`, OpenWork adds a Cowork-style GUI, built-in browser with secret injection, computer-use helper, Claude Cowork importer, and team sharing — at the cost of a much heavier Electron + sidecar + Node 24 stack and a split license for team features.

## How we tested it

**Evidence:** RUN

**Static Safety Gate code audit + offline Node unit/syntax checks in an isolated `HOME` (`/tmp/eval-drain/iso-home-openwork`).** Did **not** run `pnpm install`, did **not** build or launch the Electron desktop app, `openwork-server`, `opencode` sidecar, or Den control plane, and did **not** invoke any hosted OpenWork Cloud endpoints. Host environment ran Node `v22.22.3` (below `package.json`'s required `>=24.24.0 <25`) without `node_modules` or `helm`.

```text
# Core Electron main-process syntax checks (8/8 exit 0)
node --check apps/desktop/electron/{main,preload,updater,sentry,desktop-analytics,secure-vault-key,ui-control-server,remote-debug-port}.mjs
# -> ALL_SYNTAX_OK

# 19 pure-JS desktop unit test suites in isolated HOME/XDG_* (Node v22.22.3, no node_modules)
HOME=$ISO XDG_CONFIG_HOME=$ISO/config XDG_DATA_HOME=$ISO/data XDG_CACHE_HOME=$ISO/cache \
  node --test apps/desktop/electron/{desktop-analytics,desktop-distribution,remote-debug-port,no-bare-external-fetch,managed-updates,update-policy,update-grace,updater,media-permissions,client-certificates,connect-link-branding,context-menu,session-pins,stream-http-fetch,system-proxy-relay,floating-view-window,enterprise-activation-confirm-window,computer-diagnostics,computer-local-diagnostics}.test.mjs
# -> 315 pass, 14 fail, 2 skipped (331 total, 1.49s)

# Targeted 4-file analytics/distribution/updater subset
node --test apps/desktop/electron/{desktop-analytics,desktop-distribution,remote-debug-port,updater}.test.mjs
# -> 151 pass, 1 fail, 1 skipped (153 total; 1 fail: electron-updater 6.8.3 missing)

# 5-file desktop security test subset (apps/desktop/test/)
node --test apps/desktop/test/{enterprise-error-reporting,sidecar-layout,open-external,engine-force-policy,sandbox-feature-origin}.test.mjs
# -> 9 pass, 2 fail (11 total; both fails: missing @openwork/paths)

# Repository node-runtime baseline suite (package.json test:node-runtime)
node --test scripts/tests/node-runtime-baseline.test.mjs apps/server/test/node-runtime.test.mjs .devcontainer/node-runtime.test.mjs packaging/helm/openwork-ee/tests/node-runtime.mjs
# -> 44 pass, 1 fail (45 total; 1 fail: spawnSync helm ENOENT)

# Repository guardrail unit tests (scripts/*.test.mjs)
node --test scripts/{check-app-structure,check-code-habits,check-node-source-imports,check-package-names,check-prose-habits,check-ui-guardrails}.test.mjs
# -> 4 pass, 5 fail (9 total; check-package-names passed 4/4, others missing typescript devDep)

# Guardrail failure caught directly in source:
node --test apps/desktop/electron/no-bare-external-fetch.test.mjs
# -> fail: apps/desktop/electron/update-policy.mjs:34 uses unmarked bare fetch()
```

### Offline failure breakdown

- **Real repo guardrail violation:** `apps/desktop/electron/no-bare-external-fetch.test.mjs` failed because `apps/desktop/electron/update-policy.mjs:34` calls bare `fetch(...)` without a `// loopback-fetch:` marker (bypassing Chromium's cert-trust/proxy path — though the URL targets `${server.baseUrl}`, it fails the repo's own rule).
- **Missing dependencies / host tools (not product bugs):** `updater.test.mjs` failed 1 test expecting installed `electron-updater` 6.8.3; `connect-link-branding.test.mjs`, `update-grace.test.mjs`, `sandbox-feature-origin.test.mjs`, and `sidecar-layout.test.mjs` failed on missing workspace package `@openwork/paths`; 5 `scripts/` guardrail tests failed on missing `typescript`; `packaging/helm/openwork-ee/tests/node-runtime.mjs` failed with `spawnSync helm ENOENT`.
- **Unisolated / helper test failures:** `computer-diagnostics` (2 tests) and `system-proxy-relay` (1 test) failed inside the offline sandbox without full workspace/helper setup.

## Safety Gate code audit

**Safety Gate verdict: `PASS WITH CAVEATS`** — strong security engineering overall (enterprise air-gap isolation, redacted Sentry gated to signed-in sessions, fail-closed computer-use policy, browser `fill_from` secret interception, strict system-CA keychain handling), with four concrete caveats to review before adopting:

1. **License split (`LICENSE`, `REUSE.toml`, `ee/LICENSE`) — why GitHub shows `NOASSERTION`:**
   - Everything **outside `ee/`** (`apps/app`, `apps/desktop`, `apps/server`, `packages/*`) is **MIT** (`LICENSES/MIT.txt`).
   - Everything **under `ee/`** (OpenWork Den control plane, MCP gateway, `mobile-ios`, `workbot`, `gateway`, `headless-runner`) is **OpenWork Enterprise Edition (EE) License** (`LicenseRef-OpenWork-EE`), source-available: requires a paid subscription for production use **except** (a) organizations with **≤5 users** (excluding Enterprise Features: analytics, SCIM, desktop policies, white-labeling), (b) **30-day internal evaluation** at any size, and (c) development/testing. Modifications/patches must stay under the EE License. Each `ee/` release converts to **MIT two years after publication**; prior `ee/` releases remain under **FSL-1.1-MIT**.
   - Client-side static assets/JS served from `ee/` are explicitly granted under MIT (`ee/LICENSE`).
   - Per ADR-0005 license governance: **only the MIT desktop/core (`apps/`, `packages/`) is permissively licensed**; `ee/` is source-available and cannot be adopted unrestricted beyond its 5-user/eval grants.

2. **Default-ON PostHog product analytics in production builds (`apps/app/src/app/lib/analytics-key.ts`, `analytics.ts`, `local-provider.tsx:76`, `desktop-analytics.mjs`):**
   - Ships a hardcoded production PostHog key (`DEFAULT_POSTHOG_KEY = "phc_4YnPTlDVYPjgwKvLuNxhbHjV5kadgvd7XLzVHWnCXAI"`, disabled in dev and `VITE_OPENWORK_RESTRICTED_BUILD`).
   - `analyticsEnabled` defaults to **`true`** (`parsed.analyticsEnabled !== false`), sending batches (up to 500 queued events, 7-day TTL, `0600` `analytics.v1.json`) to `https://us.i.posthog.com/batch/` with a random `distinctId`. Opt-out via Settings → Preferences toggle (which clears queued events). **Enterprise distribution** hard-disables all PostHog and Sentry calls before and after activation (`outbound-network-access.mdx`).
   - **Sentry (`apps/desktop/electron/sentry.mjs`)** is notably stricter: `sendDefaultPii: false`, strips minidump/session integrations, redacts home/workspace paths, and drops all events in `beforeSend` unless a signed-in session (`userId` + `orgId`) is active. Disabled on `enterprise` or with `OPENWORK_DESKTOP_SENTRY_DISABLED=1`.

3. **Bundled binaries, sidecars, and runtime downloads (`electron-builder.base.yml`, `prepare-sidecar.mjs`, `outbound-network-access.mdx`):**
   - Bundles `opencode` and `opencode2` sidecars (fetched from GitHub Releases by `prepare-sidecar.mjs`, recording SHA-256 in `versions.json`), `OpenWork Computer Use.app` (macOS Swift helper) / `openwork-dictation` (`.exe` on Windows), `@superradcompany/microsandbox-*/bin/msb` (signed with Hypervisor entitlement on macOS), and `alpine.oci.tar`.
   - Packaged desktop builds invoke `npx -y openwork-ui-mcp` against `registry.npmjs.org` (`outbound-network-access.mdx`) and fetch model catalogs from `models.openworklabs.com` / free "Auto" inference from `inference.openworklabs.com`.
   - `README.md` also encourages pasting a prompt into an AI agent pointing at a remote URL (`https://openworklabs.com/start.md?v=hero`) to install/configure the app — treat remote agent-install instructions as untrusted supply-chain input.

4. **Auto-updater, Electron sandbox, server defaults, and credentials:**
   - **Auto-updater (`apps/desktop/electron/updater.mjs`):** `electron-updater` / Squirrel.Mac pulls from GitHub Releases (`different-ai/openwork/releases/latest/download` or `alpha-macos-latest`). `autoDownload = false` (manual download; `autoInstallOnAppQuit` armed once staged). Enterprise/managed update policy blocks loading `electron-updater` completely; `apps/server/src/selfhost-web.ts` honors `OPENWORK_NO_UPDATE_CHECK=1`. `enableSquirrelDirectContentsWrite` enables in-place macOS bundle `Contents` replacement.
   - **Electron posture:** Main window (`main.mjs:3179`) uses `contextIsolation: true`, `nodeIntegration: false`, **`sandbox: false`**, `plugins: true` (PDF viewer). Embedded browser panel (`browser-panel.mjs:43`) uses `sandbox: true`, `contextIsolation: true`, `nodeIntegration: false`, `nodeIntegrationInWorker: false`, `nodeIntegrationInSubFrames: true` (for isolated preload inside iframes while sandboxing keeps Node off in web JS), `webSecurity: true`, `allowRunningInsecureContent: false`, `webviewTag: false`. Packaged builds leave CDP remote-debug port closed (`0`) unless requested (`remote-debug-port.mjs`). Local UI-control bridge (`ui-control-server.mjs`) is loopback-only with a random 32-byte hex bearer token.
   - **macOS entitlements (`build/entitlements.mac.plist`):** `allow-jit`, `allow-unsigned-executable-memory`, `disable-library-validation`, `device.audio-input`, `automation.apple-events` (plus `NSBluetoothAlwaysUsageDescription` for optional phone passkeys, default off in HEAD `2610bed`).
   - **Server defaults (`apps/server/src/config.ts`):** Binds `127.0.0.1`, generates bearer/host tokens if unset, **defaults `--approval auto`** and **`corsOrigins: ["*"]`** (`config.ts:209,324`) unless overridden via CLI/env/config (`headless-web` explicitly restricts CORS to the web app origin).
   - **Credential reads:** `secure-vault-key.mjs` lazily uses OS keychain via Electron `safeStorage` (`0600`, refuses Linux `basic_text`), `system-ca.mjs` reads only admin-controlled `/Library/Keychains/System.keychain` and `SystemRootCertificates.keychain` (explicitly avoiding user-writable login keychain), and `main.mjs:251` supports `OPENWORK_ELECTRON_USE_MOCK_KEYCHAIN=1` for isolated dev worktrees. Reads `~/.claude/skills`, `$CLAUDE_CONFIG_DIR` / `~/.claude` (Claude Cowork import), `~/.config/opencode/mcp-auth.json`, and `<opencodeDataDir>/auth.json`. Computer-use permissions (`computer-agent-permissions.mjs`) fail closed until rules are verified and recheck every boundary.

## Test design

- **Task/corpus:** Static audit of `LICENSE`, `REUSE.toml`, `ee/LICENSE`, `apps/desktop/electron/*`, `apps/desktop/electron-builder.base.yml`, `apps/app/src/app/lib/analytics*`, `apps/server/src/config.ts`, `packages/docs/start-here/{outbound-network-access,pricing-and-licensing,connect-openwork-mcp}.mdx`, plus offline `node --test` and `node --check` runs.
- **Baseline:** Peer evaluations (`opencode`, `orca`, `herdr-app`) and the repo's own checked-in test expectations.
- **Harness(es) tested:** Standalone offline `node --test` / `node --check` (Node `v22.22.3`); no agent harness executed the app.
- **Metric:** Pass/fail test counts and static code findings.
- **Reproduce:** Commands recorded in `## How we tested it` against commit `2610bed`.

## What worked

- **Exceptionally mature offline-testable Electron module structure:** 315/331 desktop unit tests and 44/45 `test:node-runtime` checks ran in isolated `HOME` without `node_modules` or network, verifying analytics consent clearing, distribution gating, remote-debug port closure, managed update blocking, and Node runtime baseline validation.
- **Thoughtful security architecture:** Enterprise builds genuinely air-gap before activation (no outbound calls, no PostHog/Sentry), Sentry requires an active signed-in session and redacts paths, `system-ca.mjs` rejects the user-writable login keychain, `computer-agent-permissions.mjs` fails closed, and `fill_from` keeps secrets out of LLM context.
- **Clear machine-readable licensing & outbound network docs:** `REUSE.toml` + `docs/enterprise/outbound-access.json` + `scripts/check-outbound-access.mjs` make license scope and firewall rules directly auditable.

## What didn't work or surprised us

- **GitHub `NOASSERTION` hides a real split license:** `apps/` and `packages/` are MIT, while the entire `ee/` org control plane (including OpenWork Den, MCP gateway, `workbot`, and `mobile-ios`) is source-available under the OpenWork EE License (free ≤5 users excl. Enterprise Features; converts to MIT after 2 years).
- **Default-ON PostHog analytics** with a hardcoded key in production public/cloud builds (opt-out toggle rather than opt-in, though Enterprise disables it completely).
- **Heavy runtime footprint & `npx -y` dependency:** Requires Node `>=24.24.0 <25`, Electron 45, bundled `opencode`/`opencode2` sidecars, Swift/Windows helpers, `microsandbox`, and runs `npx -y openwork-ui-mcp` from `registry.npmjs.org` for UI-control MCP.
- **Server default `--approval auto` + `corsOrigins: ["*"]`** in `apps/server/src/config.ts` (safe only when paired with loopback binding and token auth / tighter CORS overrides as `dev-headless-web` does).
- **Own guardrail regression caught:** `apps/desktop/electron/no-bare-external-fetch.test.mjs` fails on `apps/desktop/electron/update-policy.mjs:34` (unmarked bare `fetch`).
- **Main Electron window has `sandbox: false`** (with `contextIsolation: true`, `nodeIntegration: false`), whereas the embedded browser panel enables `sandbox: true`.
- **Not exercised:** The Electron app, `openwork-server`, `opencode` sidecars, OpenWork Den, and remote MCP gateway were not launched or tested inside any agent harness.

## Agent / harness compatibility

> Per [ADR-0007](https://github.com/mattbutlerengineering/ai-tooling/blob/main/docs/adr/0007-multi-agent-harness-evaluations.md). All `Tested here?` cells are `no` because only offline Node unit/syntax checks were run (the desktop app and MCP gateway were not launched).

| Agent / harness | Support | Integration / lock-in | Tested here? |
|-----------------|---------|-----------------------|--------------|
| Claude Code (`claude`) | partial | Remote HTTP MCP (`api.openworklabs.com/mcp/agent` or self-hosted Den) + imports `~/.claude/skills` and Claude-compatible plugins/history (`routes/claude-import.ts`). Docs list MCP as setup-only (not verified E2E). | no |
| Codex (`codex`) | partial | Remote HTTP MCP (`codex mcp add openwork --url ...`, OAuth). Docs list setup-only (not verified E2E). | no |
| Antigravity (`agy`) | partial | No first-party guide or native plugin; usable only via generic remote MCP client support (`api.openworklabs.com/mcp/agent`) if OAuth HTTP MCP is configured. | no |
| OpenCode (`opencode`) | native | Built-in engine (`opencode`/`opencode2` sidecars) + official remote MCP (`opencode mcp add openwork`) — docs state OpenCode is the only client verified end to end. | no |
| OMP (`omp`) | none | No dedicated integration, extension, or documented MCP flow; generic remote HTTP MCP only in theory. | no |
| Other agents | partial | Cursor, VS Code, Gemini CLI, Claude Desktop, ChatGPT, Windsurf, Zed documented as remote HTTP MCP clients (OAuth, setup-only). | no |

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | neutral (unmeasured) | 315/331 desktop electron unit tests and 44/45 `test:node-runtime` checks passed offline, but the app, sidecars, and agent workflows were not executed end to end. |
| Speed | neutral (unmeasured) | Electron 45 + bundled `opencode` sidecars + local HTTP server is heavier than raw `opencode` or GPUI `herdr-app`; no latency benchmarks run. |
| Maintainability | + | Clean monorepo boundaries (`REUSE.toml`, `check-package-names`, `outbound-access.json`), strict Node 24 baseline tests, and active development — though huge scope (`apps/`, 45 `packages/`, `ee/`). |
| Safety | mixed | Strong enterprise/Sentry/vault/CA/computer-permission engineering; caveats: default-ON PostHog analytics in public/cloud builds, `sandbox: false` on main window, `npx -y openwork-ui-mcp`, `approval: auto` + wildcard CORS default in `apps/server/src/config.ts`, remote `start.md` agent-install prompt, and unmarked bare `fetch` in `update-policy.mjs:34`. |
| Cost Efficiency | neutral | Core desktop app is free MIT (BYOK); `ee/` team features are free ≤5 users (excl. Enterprise Features) then $10–$25/user/mo; optional OpenWork models/cloud computers cost extra. |
| Verifiability | + | Public source with explicit `REUSE.toml` license split, machine-readable `docs/enterprise/outbound-access.json`, audit-friendly `node --test` suites runnable offline, and checked-in E2E/parity harnesses (`evals/`). |

## Verdict

**CONDITIONAL** — `adopt-if:` you want an **MIT-licensed desktop Cowork-style workspace** wrapping OpenCode for local file/browser/skill workflows (and opt out of PostHog analytics in Preferences, or restrict yourself to the MIT `apps/`/`packages/` boundary or `ee/`'s ≤5-user free tier).

For a coding-focused multi-agent fleet (`claude`, `codex`, `agy`, `opencode`, `omp`), raw **`opencode`** stays the cleaner, lighter, pure-MIT choice (with a scriptable HTTP `serve` surface), **`orca`** covers parallel multi-agent git worktrees across harnesses, and **`herdr-app`** covers native GPUI multi-agent terminal multiplexing on `herdr-core`. Revisit OpenWork with a hands-on Node 24 desktop build + MCP test if you need non-technical team onboarding or Claude Cowork migration — and keep `ee/`'s source-available subscription boundary explicit.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [openwork](https://github.com/different-ai/openwork) | platform | Open-source Claude Cowork desktop alternative (split license: MIT desktop/core + source-available `ee/` Den control plane, converts to MIT after 2y) built on `opencode` — local file workspace, 50+ providers, built-in browser with secret injection, Claude skill/plugin import, and remote MCP gateway | Non-technical or team users want a Cowork-style desktop workspace and shared skills/MCPs on top of OpenCode without vendor lock-in or terminal-only tooling | opencode, orca, herdr-app, cindy, egent |
