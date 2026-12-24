# Evaluation: CodexBar

**Repo:** [steipete/CodexBar](https://github.com/steipete/CodexBar)
**Stars:** 23,884 | **Last updated:** 2026-12-24 (pushed) | **License:** MIT
**Last verified:** 2026-12-23
**Dev loop stage:** Outer Loop (Observability)
**Layer:** Tooling
**Agents / harnesses:** agnostic (monitors claude, codex, agy, opencode, omp, other)

---

## What it does

Native macOS 14+ menu-bar app, Linux Qt 6 desktop app (plus Omarchy widget), WidgetKit extensions, and bundled CLI (`codexbar`) tracking live quota windows, reset countdowns, credit balances, provider status incidents, and local cost history across 120 registered AI providers (143 directories under `Sources/CodexBarCore/Providers/`, 89 bundled QuickJS `.js` provider plugins).

Unlike `abtop` (local live process/context monitor) and `ccusage` (offline JSONL cost accounting), CodexBar focuses primarily on **remote subscription quota windows and reset times** alongside local cost scans. It fetches usage via provider OAuth APIs, browser cookies/localStorage, API keys, local app SQLite databases, provider CLI subprocesses (e.g., `agy usage --json`, `hermes`/`omp`, Claude/Codex CLIs), or sandboxed QuickJS provider plugins, and stores local Codex cost history in a WAL-enabled SQLite database (capped at 25,000 sessions / 256 MiB). The CLI also exposes `codexbar serve` — a loopback-default (`127.0.0.1`) HTTP JSON/dashboard server with bearer-token auth for non-loopback binds and dashboard routes.

## How we tested it

**Evidence:** REVIEW

**Source-grounded review — app/CLI not built or run hands-on.** Shallow-cloned `steipete/CodexBar` (commit `785de55`, `MARKETING_VERSION=0.88.3`, `BUILD_NUMBER=184`, MIT) to `/tmp/eval-drain/codexbar` and performed a targeted static Safety Gate audit across Keychain access, browser cookie/localStorage extraction, SQLite DB reads, local credential file paths, outbound HTTP endpoints, Sparkle auto-update config, plugin sandboxing, hook execution, and `codexbar serve` HTTP security. Did **not** build the SwiftPM macOS app/CLI (avoids pulling remote SwiftPM dependencies into an offline evaluation sandbox), did **not** install into `/Applications` or Homebrew, and did **not** execute `codexbar` against live credentials, browser cookies, Keychain items, or provider endpoints.

We **did** run CodexBar's offline Node and Python validation/unit scripts directly from the repo checkout (all passed cleanly):

```text
# Offline repo integrity & script checks (executed in sandbox, no network, no SwiftPM build)
node Scripts/check-package-resolved.mjs          # -> Package.resolved pins OK: 8 packages
node Scripts/check-app-locales.mjs               # -> App locales OK: Checked 23 catalogs against 2524 English keys.
node Scripts/test_localization_formats.mjs       # -> 8 passed, 0 failed (8.491 ms)
node Scripts/check-documentation-links.mjs       # -> documentation links OK: 510 local links
python3 -m unittest Scripts/test_acknowledgements.py          # -> Ran 4 tests in 0.010s — OK
python3 -m unittest Scripts/test_check_release_assets.py      # -> Ran 9 tests in 7.013s — OK
cd Scripts && python3 -m unittest test_fast_runner.py test_direct_swift_test_groups.py
# -> Ran 48 tests in 16.774s — OK
```

Documented install paths in the README (not executed or registry-verified here): Homebrew cask/formula, Arch AUR (`codexbar-cli`), GitHub Release tarballs/DMGs, and source builds (`./Scripts/package_app.sh` requiring macOS 14+ and Swift 6.2+). Note a minor bug spotted in `bin/install-codexbar-cli.sh`: lines 19–20 symlink `/usr/local/bin/codexbar` twice instead of also linking `/opt/homebrew/bin/codexbar`.

## Test design

- **Task/corpus:** Static Safety Gate code audit of `steipete/CodexBar` (`785de55`, v0.88.3) focused on credential/cookie/Keychain/SQLite reads, outbound HTTP endpoints, auto-update, plugin/hook boundaries, and `codexbar serve`, plus offline Node/Python script checks in `Scripts/`.
- **Baseline:** Existing catalogued observability tools — `abtop` (MEASURED, `CONDITIONAL`, local live process/context TUI), `ccusage` (MEASURED, `ADOPT`, offline JSONL cost CLI), and `herdr-over9k` (MEASURED, `CONDITIONAL`, local-only Herdr layout/mods).
- **Harness(es) tested:** None executed live; static audit + offline script tests ran on macOS arm64 (Node v22.22.3, Python 3.14.6).
- **Metric:** Static enumeration of trust/credential boundaries, offline script test pass counts, and cross-harness integration inspection (`claude`, `codex`, `agy`, `opencode`, `omp`, `other`).
- **Reproduce:** Clone `https://github.com/steipete/CodexBar` at `785de55` and run the 7 offline commands listed above; inspect the cited files under `Sources/CodexBarCore/` and `Sources/CodexBarCLI/`.

## Safety Gate code audit

**Safety Gate verdict: `PASS WITH SIGNIFICANT CREDENTIAL SURFACE (BY DESIGN)`** — No malicious code, hidden exfiltration, analytics SDK, or phone-home telemetry found (greps for Sentry, PostHog, Amplitude, Mixpanel, Crashlytics, Google Analytics, Plausible, Umami, and Segment returned zero hits; `CodexModelsTelemetry` is strictly local `os_log`/signpost instrumentation). However, because CodexBar's core feature is reusing existing provider sessions across 120 providers, its **credential, Keychain, browser-cookie, SQLite, and outbound-endpoint surface is vastly wider** than local-only tools like `ccusage`, `abtop`, or `herdr-over9k`. Every sensitive surface below is directly source-verified.

### 1. macOS Keychain items accessed
- **Chromium/Electron Safe Storage (foreign items):** `ChromiumSafeStorage.swift` and `SweetCookieKit` decrypt browser cookies and app `v10` AES-128-CBC tokens using browser/app Safe Storage secrets (`Chrome Safe Storage`, `Brave Safe Storage`, `Microsoft Edge Safe Storage`, plus `Cursor Safe Storage` in `CursorAppAuth.swift:260` and `Devin Safe Storage` in `DevinAppSessionImporter.swift:18`). All reads go through `KeychainAccessGate.isDisabled`, `KeychainAccessPreflight.checkGenericPassword` (no-UI ACL preflight), and `BrowserCookieAccessGate.claimCredentialRead` (shared manual prompt budget + 6-hour denial cooldown).
- **Claude Code foreign item:** `ClaudeOAuthCredentials.swift:16` targets `Claude Code-credentials` (or `Claude Code-credentials-<sha256[:8]>` when `CLAUDE_CONFIG_DIR` / secure-storage override is set). Direct access is documented as opt-in and gated by `ClaudeOAuthDirectKeychainReadConsent`. An experimental `/usr/bin/security find-generic-password` reader (`ClaudeOAuthCredentials+SecurityCLIReader.swift:13,259`) is also guarded by `keychainAccessAllowed` and the stored prompt preference.
- **Zed foreign item:** `ZedStatusProbe.swift:123` reads Zed's generic-password Keychain entry keyed by server URL (blocked when `KeychainAccessGate.isDisabled`).
- **Muse foreign item:** `MuseCredentials.swift:9` reads `ai.meta.dev.credentials` with ACL preflight and denial cooldown (falls back to `muse usage --json` CLI when unavailable).
- **CodexBar-owned cache items:** `KeychainCacheStore.swift` and `KeychainStringStore.swift` cache tokens/cookies in Keychain.
- **Kill switch:** `CODEXBAR_DISABLE_KEYCHAIN_ACCESS=1` (CLI) or **Settings → Advanced → Disable Keychain access** (app) blocks all CodexBar-owned `Security.framework` reads/writes and Safe Storage decryption — though it cannot constrain provider-owned CLIs spawned as child processes (e.g., `claude`, `hermes`, `omp`).

### 2. Browser cookies, localStorage, and Full Disk Access
- **Chromium family (Chrome, Beta, Canary, Dev, Brave, Edge, etc.)** via `SweetCookieKit` (`BrowserCookieImportSupport.swift`, `BrowserCookieImportOrder.swift`) — reads cookie stores and `Local Storage/leveldb` (e.g., `DevinSessionImporter.swift`).
- **Safari (optional Full Disk Access):** reads `Cookies.binarycookies` (`ProviderBrowserProfile.swift:96`) and Safari LocalStorage SQLite files (`~/Library/Containers/com.apple.Safari/Data/Library/WebKit/WebsiteData/Default/.../localstorage.sqlite3`, `FactoryLocalStorageImporter.swift:71-94`).

### 3. Local SQLite databases read (and written)
Read-only unless noted:
- **Cursor:** `~/Library/Application Support/Cursor/User/globalStorage/state.vscdb` (`CursorAppAuth.swift:203`; decrypts `cursor-safe-storage:v1:` tokens).
- **Windsurf:** `~/Library/Application Support/Windsurf/User/globalStorage/state.vscdb` (`WindsurfStatusProbe.swift:61-62`).
- **Devin desktop:** `User/globalStorage/state.vscdb` copied to a `0o700` temp directory and opened `SQLITE_OPEN_READWRITE` on the disposable copy only (`DevinAppSessionImporter.swift:22,186-202`).
- **Kimi desktop:** `~/Library/Application Support/kimi-desktop/Cookies` (`KimiDesktopAuthToken.swift:17-20`).
- **Kiro CLI:** `~/Library/Application Support/kiro-cli/data.sqlite3` or `~/.local/share/kiro-cli/data.sqlite3` (`KiroUsageLimitsAPI.swift:126-142`).
- **OpenCode / OpenCode Go:** `~/.local/share/opencode/opencode.db` (or `OPENCODE_DB`, `OpenCodeGoLocalUsageReader.swift:40,628`, `OpenCodeLocalHistoryAdapter.swift:894`).
- **Antigravity:** offline local SQLite history reader with strict `SQLITE_OPEN_READONLY`, payload limits, and progress handler (`AntigravityLocalSQLite.swift:134-200`).
- **CodexBar's own stores (read/write):** WAL-enabled cost-usage SQLite store (`CostUsageStore.swift`, `OpenCodexUsageStore.swift`), plus Codex thread metadata/catalog sidecars (`CodexThreadMetadataReader*.swift`, `CodexThreadCatalogReader.swift`, `CodexWorkspaceUsageSidecar.swift`).

### 4. Local credential & session files read/written
- **CodexBar config:** `~/.config/codexbar/config.json` (or legacy `~/.codexbar/config.json`), written with `0o600` (`CodexBarConfigStore.swift:166`, `CredentialFileWriter.swift:48-56`).
- **Claude:** `~/.claude/.credentials.json` / `credentials.json` (`ClaudeOAuthCredentials.swift:222,2878`) and local JSONL cost transcripts.
- **Codex:** `~/.codex/auth.json`, `~/.codex/config.toml`, legacy `~/.config/codex/auth.json`, and **OpenCode's `~/.local/share/opencode/auth.json`** (`openai` OAuth entry, `CodexOAuthCredentials.swift:327,361`). Writes refreshed credentials via `CredentialFileWriter.writePrivate` (`0o600`).
- **Antigravity:** does **not** read Google/agy credentials directly; invokes `agy usage --json` or reads its own owner-only `~/.codexbar/antigravity/statusline.json` (`AntigravityStatusLine.swift:91`). On app launch it deletes retired CodexBar-owned `~/.codexbar/antigravity/oauth_creds.json` (`AntigravityCredentialRetirement.swift:13`).
- **Other providers:** `~/.local/share/kilo/auth.json`, `~/.config/manicode/credentials.json` (Codebuff), Google Cloud `application_default_credentials.json` (Vertex AI), `~/.pi/agent/sessions` & OMP profile/session stores (Pi/OMP local transcripts), Grok/Nous/Higgsfield/Kimi auth/config JSONs.
- **Process inspection:** Plain Adaptive refresh does not scan processes; opt-in Adaptive (agent-aware) inspects running process lists/command lines, and Pi/OMP transcript discovery reads running Pi/OMP process env/cwd/args (skipping unreadable environments).

### 5. Outbound HTTP endpoints
- **Provider APIs & web dashboards (when enabled):** e.g., `api.anthropic.com/api/oauth/usage`, `api.anthropic.com/v1/organizations/{cost_report,usage_report/messages}`, `platform.claude.com/v1/oauth/token`, `claude.ai/api/organizations/...`, `chatgpt.com/backend-api/wham/usage`, `chatgpt.com/backend-api/subscriptions`, `chatgpt.com/api/auth/session`, `opencode.ai/console/api/...`, plus each enabled provider's own billing/usage endpoint.
- **Provider status feeds:** `ProviderStatusFetcher.swift` polls provider statuspage.io (`api/v2/summary.json`), incident.io (`/proxy/<host>`), and `https://www.google.com/appsstatus/dashboard/incidents.json`.
- **Pricing & FX catalogs (non-credential):** `ModelsDevPricing.swift:725` fetches `https://models.dev/api.json` (ETag-cached, no credential); `CurrencyExchange.swift:128` fetches `https://open.er-api.com/v6/latest/USD` (only when a non-USD currency is selected and cache > 24h).
- **Auto-updates (Sparkle, non-Homebrew builds):** `Scripts/package_app.sh:279,386-387` sets `SUFeedURL` to `https://raw.githubusercontent.com/steipete/CodexBar/main/appcast.xml` with Ed25519 signature verification (`SUPublicEDKey`). Both auto-check and auto-install default **on** in non-Homebrew builds (`docs/sparkle.md`). Homebrew builds disable Sparkle.
- **No telemetry:** Zero analytics/crash-reporting/phone-home endpoints observed in `Sources/`.

### 6. Execution surfaces (QuickJS plugins, hooks, local HTTP server)
- **QuickJS plugin engine (`QuickJSProviderPluginEngine.swift`, `UserProviderPlugins.swift`):** 89 bundled plugins + user plugins loaded from `~/Library/Caches/CodexBar/plugins` run inside a dedicated QuickJS worker with stack limits, watchdog interrupt, manifest-declared endpoint allowlists, and `0o600`/`0o700` storage (`ProviderPluginStorage.swift`).
- **Hooks (`HookRunner.swift`):** executes configured binaries directly (no shell), filters the environment to 10 safe base keys (`PATH`, `HOME`, `USER`, `LOGNAME`, `SHELL`, `LANG`, `LC_ALL`, `LC_CTYPE`, `TERM`, `TMPDIR`) plus `CODEXBAR_*` event vars (never forwards provider API keys), caps stdin payload at 4 KiB, and redacts hook stderr.
- **Local HTTP server (`CLIServeCommand.swift`, `CLIServeAuth.swift`, `CLILocalHTTPServer.swift`):** binds `127.0.0.1` by default, enforces `Host`-header allowlisting (`loopbackOnly` for loopback binds), uses constant-time SHA-256 `Authorization: Bearer` validation (no query-string tokens), and **refuses** non-loopback binds unless both `--dashboard-token` and `--allow-plain-http` are explicitly supplied.

### Caveats to review before adopting
1. **Large foreign-credential attack/blast-radius surface:** enabling browser cookie auto-import or foreign Keychain providers grants a single app broad read access to session cookies and OAuth tokens across browsers/apps (mitigated by `CODEXBAR_DISABLE_KEYCHAIN_ACCESS=1`, manual API keys/cookies, and enabling only providers you use).
2. **Default-on Sparkle auto-download-and-install** on non-Homebrew macOS builds (Ed25519-verified, non-sandboxed app).
3. **Unverified runtime behavior & third-party endpoint coupling:** web-cookie/dashboard scrapers break silently when providers change private endpoints; we did not build or run CodexBar live.
4. **Minor `bin/install-codexbar-cli.sh` bug:** duplicates the `/usr/local/bin/codexbar` symlink line instead of linking `/opt/homebrew/bin/codexbar`.
5. **macOS Keychain ACL churn:** ad-hoc builds or upstream Chrome/Claude Code updates reset ACL grants (6-hour denial cooldown mitigates prompt storms).

## What worked

- **Exceptionally disciplined security engineering for its credential surface.** Strict no-UI ACL preflight (`KeychainAccessPreflight`), 6-hour denial cooldown, `CODEXBAR_DISABLE_KEYCHAIN_ACCESS=1` kill switch, `0o600`/`0o700` file permissions across config/plugin/credential writers, sanitized `HookRunner` environment, sandboxed QuickJS plugin runtime with watchdog/endpoint allowlists, and fail-closed `codexbar serve` bearer auth + Host validation.
- **Zero telemetry verified in source.** No analytics SDKs or phone-home beacons; non-provider calls are limited to documented `models.dev` pricing, opt-in FX rates, provider status feeds, and Ed25519-signed Sparkle updates.
- **Thoughtful Antigravity ToS compliance.** Uses documented `agy usage --json` and opt-in `statusLine` snapshots rather than scraping Google OAuth tokens or internal RPCs, and cleans up its retired `~/.codexbar/antigravity/oauth_creds.json`.
- **Clean offline repo hygiene.** All 7 Node/Python validation & script unit suites we executed passed (including 23 localization catalogs / 2,524 keys, 510 doc links, 8 pinned SwiftPM packages, and 61 unit tests).

## What didn't work or surprised us

- **Much heavier trust footprint than `abtop`, `ccusage`, or `herdr-over9k`.** CodexBar reads browser cookies, foreign Keychain items (`Safe Storage`, `Claude Code-credentials`, Zed, Muse), and multiple third-party app SQLite DBs — a qualitatively different risk profile from local JSONL/process readers.
- **Not built or run hands-on here.** SwiftPM build and live provider polling were skipped in this offline evaluation sandbox; runtime UX, memory footprint, and quota accuracy remain unverified.
- **Cross-app credential reuse is subtle:** e.g., Codex OAuth falls back to reading OpenCode's `~/.local/share/opencode/auth.json`, and Cursor/Devin decrypt Electron `state.vscdb` / `Local Storage` tokens via Safe Storage.
- **Private web endpoints and `agy`/CLI versions create maintenance churn** — reflected in the repo's massive velocity (0.88.3, 188 docs, 536 KB `CHANGELOG.md`).

## Agent / harness compatibility

> Per [ADR-0007](https://github.com/mattbutlerengineering/ai-tooling/blob/main/docs/adr/0007-multi-agent-harness-evaluations.md). Distinguishes what CodexBar *supports/monitors* from what we *actually tested* — none marked `yes` because the app/CLI binary was not built or run live here.

| Agent / harness | Support | Integration / lock-in | Tested here? |
|-----------------|---------|-----------------------|--------------|
| Claude Code (`claude`) | native | OAuth API / `Claude Code-credentials` Keychain (opt-in) / browser cookies / CLI PTY fallback / local JSONL cost scans | no |
| Codex (`codex`) | native | OAuth (`~/.codex/auth.json`, `~/.local/share/opencode/auth.json` fallback) / Codex CLI / optional `chatgpt.com` web cookies / local cost & SQLite history | no |
| Antigravity (`agy`) | native (documented CLI) | `agy usage --json` (v1.5.22+), opt-in `statusLine` snapshot (`~/.codexbar/antigravity/statusline.json`), read-only offline SQLite history; no Google OAuth reuse | no |
| OpenCode (`opencode`) | native | Browser cookies (`opencode.ai`), usage API (`OpenCode Go`), read-only `~/.local/share/opencode/opencode.db` | no |
| OMP (`omp`) | native | Local OMP session transcripts (via `pi` provider) and `omp usage --provider google-ai-ultra --json --no-extensions` (v19.6.0+) | no |
| Other agents | native (120 providers) | Standalone app + CLI + `codexbar serve` HTTP API; tracks Pi, Gemini CLI, Cursor, Windsurf, Devin, Zed, Kiro, Grok, Droid, Copilot, etc. | no |

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | neutral | Observer tool; source logic is heavily tested in-repo, but runtime quota accuracy against live providers was not exercised here. |
| Speed | + | Menu-bar/CLI glanceable quota windows and reset countdowns avoid guessing or opening web billing dashboards before starting long runs (unmeasured live). |
| Maintainability | mixed | Well-modularized Swift 6 strict-concurrency architecture with strong offline checks (all 7 run suites passed), offset by heavy churn across 120 provider integrations and private web endpoints. |
| Safety | mixed | Zero telemetry, strong Keychain/hook/serve/QuickJS hardening, and `CODEXBAR_DISABLE_KEYCHAIN_ACCESS=1` kill switch — offset by a broad opt-in credential surface (browser cookies, foreign Keychain items, third-party SQLite DBs) and default-on Sparkle auto-update. |
| Cost Efficiency | + | Surfaces remote subscription rate-limit resets, credits, and API-rate spend across 120 providers (complements `ccusage`'s offline JSONL dollar accounting); unmeasured live. |
| Verifiability | + | Transparent MIT source with clear per-provider docs (188 files), explicit `Source` labels, `models.dev` pricing caching, and auditable `config.json` / `statusline.json` files. |

## Verdict

**CONDITIONAL** — `adopt-if:` you need live remote subscription quota-window and reset-countdown visibility across multiple AI providers (beyond local-only `abtop`, `ccusage`, and `herdr-over9k`) and accept its broader credential/Keychain surface — ideally with `CODEXBAR_DISABLE_KEYCHAIN_ACCESS=1` and manual/API-key/CLI sources where possible.

CodexBar is a remarkably well-engineered, zero-telemetry MIT tool (★23.8K) that directly fills the **remote quota-window** gap left by `ccusage` (ADOPT — best-in-class offline JSONL cost accounting), `abtop` (CONDITIONAL — live local process/context TUI), and `herdr-over9k` (CONDITIONAL — zero-network Herdr layout/mods). Our Safety Gate audit found thoughtful hardening across Keychain preflighting, QuickJS sandboxing, `HookRunner`, and `codexbar serve`, plus clean compliance on Antigravity. We keep it `CONDITIONAL` (not `ADOPT`) because (1) its `Evidence` is `REVIEW` (app/CLI not built or run live here), (2) its opt-in browser-cookie/foreign-Keychain/SQLite surface is materially riskier than local-only monitors, and (3) non-Homebrew builds enable Sparkle auto-install by default.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [CodexBar](https://github.com/steipete/CodexBar) | tool | Native macOS 14+ menu-bar app, Linux Qt 6 app, and bundled CLI (MIT) tracking quota windows, reset countdowns, balances, and local cost scans across 120 AI providers | No single menu-bar/CLI view of remaining subscription quota windows and reset times across Claude, Codex, Antigravity, OpenCode, OMP, and 100+ other AI providers | abtop, ccusage, herdr-over9k |
