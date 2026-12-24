# Evaluation: t3code

**Repo:** [pingdotgg/t3code](https://github.com/pingdotgg/t3code)
**Stars:** 110,080 | **Last updated:** 2026-12-24 (pushed) | **License:** MIT
**Last verified:** 2026-12-23
**Dev loop stage:** Implement (Agent Orchestration)
**Layer:** Tooling
**Agents / harnesses:** claude, codex, agy, opencode, other

---

## What it does

An open-source (MIT) multi-surface control plane — Electron desktop, web (`app.t3.codes`), iOS/Android mobile apps, and headless `t3` server (`v0.1.17`, HEAD `efc86746`, grafted shallow clone) — for driving your own local coding-agent subscriptions remotely. It has grown far beyond the "very very early" prototype described in the October 2026 lead: the monorepo now spans 7 apps (`desktop`, `server`, `web`, `mobile`, `mobile-nitro`, `docs`, `marketing`), 35+ packages (10 built-in provider drivers plus ACP Registry, source-control integrations for GitHub/GitLab/Bitbucket/Forgejo/Azure DevOps, 1Password secret providers, SSH, Tailscale, Ghostty terminal), a Cloudflare Workers relay (`infra/relay`), a Rust resource monitor (`native/resource-monitor`), and enterprise managed-policy support.

Each thread runs on the host server as the server's OS user (optionally in its own git worktree) and syncs live over HTTP/WebSocket to desktop, web, and mobile clients. Built-in drivers (`apps/server/src/provider/builtInDrivers.ts`) cover **Claude Code**, **Codex**, **OpenCode**, **Antigravity**, **Cursor**, **fx**, **Kiro**, **Pi**, **Muse Code**, and any **ACP Registry** agent.

> **Trademark caveat:** Per `TRADEMARK.md`, MIT covers source code only; forks/redistributions must replace the T3 Code name, wordmark, logos, and icons.

## Comparison to catalog peers

| Dimension | `t3code` | `orca` | `herdr-app` | `claude-squad` (STACK) |
|-----------|----------|--------|-------------|------------------------|
| **License** | MIT (trademark policy on brand) | MIT | Apache-2.0 | AGPL-3.0-only |
| **Client surfaces** | Desktop (Electron) + web + iOS + Android + CLI | Desktop (Electron) + mobile + CLI | Native GPUI desktop (macOS/Linux/Windows) for `herdr-core` | Go Bubble Tea TUI (local terminal only) |
| **Agents** | 10 built-in (`claude`, `codex`, `agy`, `opencode`, `cursor`, `fx`, `kiro`, `pi`, `muse`) + ACP Registry | Codex, Claude Code, OpenCode, Pi | Agent-agnostic via `herdr-core` (OSC 7501) | Claude Code, Codex, Gemini CLI, Aider, Amp |
| **Remote / relay** | LAN, Tailscale HTTPS, SSH, or **T3 Connect** (Clerk + Cloudflare Tunnel + DPoP broker relay) | Pairing server on `ws://0.0.0.0:<port>` + mobile/cloud | Local socket + remote SSH/WSL machines (no hosted relay) | None (local `tmux` only) |
| **Telemetry default** | **ON (`minimal`)** → `ingest.t3.codes/v2/events` + Axiom traces | Not documented as default-on in eval | **ON** in release builds → `telemetry.herdr.dev/v1/report` | None |
| **Isolation / auth** | Scoped DPoP sessions, `linkOrigin` peer fences, `mcp-client` audience, managed policies, workspace write bounds (host still OS user) | Git worktrees; default pairing bound `0.0.0.0` | Unsandboxed QuickJS mods; local control socket | Git worktrees + `tmux` sessions; no remote auth surface |
| **Evidence / status** | `REVIEW` / `CONDITIONAL` (this eval) | `RUN` / `discovery-log` | `RUN` / `CONDITIONAL` | `RUN` / `KEEP` (STACK) |

**How it differs from `claude-squad` (STACK):** `claude-squad` is a tiny, zero-network local Go TUI over `tmux` + git worktrees — zero relay, zero telemetry, zero remote auth risk — though AGPL-3.0-only and TTY-only. `t3code` solves the *remote, cross-device, multi-agent control plane* job (`claude-squad` cannot). Compared to **`orca`**, `t3code` ships a far more deeply engineered auth/security/relay architecture (DPoP proof-key binding, scoped RPC authorization, managed policies, signed mint-key rotation) and broader agent coverage (including Antigravity and ACP Registry), at the cost of a much larger Electron/cloud surface and default-on telemetry. Compared to **`herdr-app`**, `t3code` is a full agent-aware orchestration server with native mobile apps and a cloud broker, whereas `herdr-app` is a lighter native GPUI terminal workspace on `herdr-core` with no hosted relay.

## How we tested it

**Evidence:** REVIEW

**Source-grounded review — product runtime not run hands-on.** We did **not** install or launch the `t3` server, desktop Electron app, web app, mobile app, or any live coding-agent session (`node_modules` is absent, no network access, and no display/agent credentials in this environment). What we **did** execute offline in an isolated environment (`env -i HOME=/tmp/eval-drain/iso-home-t3code`) was a static Safety Gate code audit of the source tree (`SECURITY.md`, `docs/internals/{04,05,06,07,08}_*.md`, `docs/user/{telemetry,updating,remote-access,managed-policy,providers-antigravity,providers-acp,mobile-notifications}.md`, and the backing TypeScript/shell sources) plus zero-dependency syntax checks and standalone CI/packaging unit tests:

```text
env -i HOME=/tmp/eval-drain/iso-home-t3code PATH="$PATH" sh -n scripts/install.sh
# exit 0

env -i HOME=/tmp/eval-drain/iso-home-t3code PATH="$PATH" python3 -m py_compile scripts/convert-device-model.py scripts/seed-issue-21397.py
# exit 0

env -i HOME=/tmp/eval-drain/iso-home-t3code PATH="$PATH" node --test .github/scripts/*.test.cjs .github/scripts/*.test.mjs
# 65 pass, 0 fail (301.6 ms) — release version checks, ASC build numbers, relay state/tracing config, Vercel token scoping, workflow credential audits

env -i HOME=/tmp/eval-drain/iso-home-t3code PATH="$PATH" python3 .github/scripts/stage-preview-bundle.test.py
# 6 pass, 0 fail (10 ms)

# Attempted (requires offline-unavailable npm devDependencies `vite-plus`/`jsdom`):
env -i HOME=/tmp/eval-drain/iso-home-t3code PATH="$PATH" node --test apps/desktop/gnome-extension/*.test.js apps/desktop/scripts/*.test.mjs
# 7 fail (ERR_MODULE_NOT_FOUND for `vite-plus` / `jsdom`)
```

These 71 passing checks validate release/packaging/CI-security helper scripts and shell/Python syntax — **not** runtime orchestration, auth enforcement, relay behavior, or UI. No external package-manager commands (`brew`, `winget`, `scoop`, `yay`, `nix`, `npx`, or `install.sh`) were executed or verified against live registries.

## Safety Gate code audit

**Safety Gate verdict: `PASS WITH CAVEATS`** — unusually thorough, candid threat modeling (`SECURITY.md` and `docs/internals/04..08`) backed by real cryptographic and authorization primitives in code, with five concrete operational caveats to configure or understand before adopting:

1. **Telemetry defaults ON (`minimal`)** — verified in `packages/contracts/src/settings.ts:437` (`DEFAULT_TELEMETRY_TIER: TelemetryTier = "minimal"`). Events post to `https://ingest.t3.codes/v2/events` (`apps/server/src/telemetry/AnalyticsService.ts:118`) with a SHA-256 hash of `~/.t3/userdata/anonymous-id` plus hashed client device/Connect-account IDs. Minimal omits prompts, responses, file contents, repository names, and custom model names (uses `custom:<driver>` for non-direct/custom endpoints); **however**, at Minimal and Full, T3 Connect connection diagnostics also go to Axiom via the relay, ingest may forward events to PostHog, usage events have a 5-year retention target (30 days for Axiom traces), and **mobile crash reports/traces use separate switches** unaffected by the host's tier. `publishAgentActivity` (sends project/thread titles & status to the relay for push notifications) defaults **`false`** (`apps/server/src/cloud/CloudLink.ts:1490-1492`). `agentFeedback.mode` defaults `"on-request"` (requires preview & approval). Opt out via `T3CODE_TELEMETRY_TIER=off`, `T3CODE_TELEMETRY_ENABLED=false`, `DO_NOT_TRACK=1`, or managed policy `"telemetry": false`. Desktop pauses telemetry until the user's login shell answers (`profileKnown`).
2. **Network & T3 Connect relay architecture** — T3 Connect (`https://relay.t3.codes` in `.env.example:22`) uses Clerk for cloud identity and Cloudflare Tunnels (post-quantum TLS mode by default in `ManagedEndpointRuntime.ts`). Regular HTTP/WebSocket traffic flows **directly** between client and environment tunnel hostname; the relay is **not** in the data path except for forwarded automation webhooks (`HookForwarder.ts`, opt-in offline holding in `HookInboxObject.ts`). **Important trust assumptions:**
   - A compromised relay signing key can mint credentials for linked environments until rotated out via signed key manifests (`apps/server/src/cloud/CloudMintKeys.ts`) or relinked.
   - `requireConnectDeviceApproval` defaults **`false`** (`packages/contracts/src/settings.ts:1574-1576`), meaning any device signed into your T3 Connect account can connect immediately unless you enable device approval.
   - While T3 Connect is active, `PrivateNetworkListener` (`apps/server/src/environment/PrivateNetworkListener.ts`) automatically binds the server port on LAN/tailnet interfaces (tailnet-only on Linux VMs) unless `T3CODE_HOST` is explicitly set. Plain HTTP is permitted on LAN/tailnet (DPoP protects credentials, not payload confidentiality).
   - `enablePreviewTunnel` defaults **`true`** (`packages/contracts/src/settings.ts:1580`), tunneling remote `localhost` through `/api/preview/tunnel`; on Linux/macOS listeners verify caller OS user ownership (`/proc/net/tcp`, `lsof`), but **Windows does not check the caller's OS user**.
3. **Authentication & credential forwarding** — Environment auth (`docs/internals/04_environment-auth.md`, `apps/server/src/auth/dpop.ts`, `RpcAuthorization.ts`) is strong: ES256 DPoP proof-key binding with replay markers, short-lived WebSocket tickets (never raw tokens in socket URLs), narrowing-only scope delegation, separate `mcp-client` audience confined to `/mcp`, HMAC guest links bound to one thread share (not sessions), and `linkOrigin` + `T3-Mode-Limit` fencing on non-full-access peer links. The relay never receives environment session tokens — it brokers one-time DPoP-bound bootstrap credentials. Default pairing grants include `access:write`, `terminal:operate`, and `orchestration:operate` (documented honestly as equivalent to an OS-user shell). Secret references require `providers:manage`.
4. **Remote command execution surface** — T3 Code explicitly states it is **not a sandbox**: agents and terminals run as the server's OS user, and `filesystem:read` covers anything that OS user can read (writes are workspace-bounded including symlinks). Defenses against lower-privilege escalation are thoughtful: `t3.json` worktree layout commands and Git push hooks (`pre-push`/`reference-transaction`) require explicit per-text / per-digest human approval for agents below Full access; desktop preview webviews enforce `contextIsolation=true,sandbox=true,nodeIntegration=false` (`apps/desktop/src/preview/WebviewPreferences.ts:2-3`); enterprise managed policy (`docs/user/managed-policy.md`) supports MDM/GPO/Ed25519-signed remote policies locking `maxRuntimeMode`, allowed clients, updates, and telemetry.
5. **Auto-updater & unattested CLI install checksums** — Desktop checks for updates 15 s after startup and hourly thereafter (`apps/desktop/src/updates/DesktopUpdates.ts:74-75`), with `autoDownload` / `autoInstallOnAppQuit` wired through `electron-updater` and background pre-downloads on always-on hosts. Disable via `T3CODE_DISABLE_AUTO_UPDATE` (`DesktopUpdates.ts:399`) or managed policy `updates.mode: "off"`. Server background updates use an immutable staged runtime, SQLite snapshot/WAL check, and rollback (`docs/internals/07_server-updates.md`). `autoUpdateProviders` defaults **`false`** (`enableProviderUpdateChecks` defaults **`true`**). **Caveat:** `scripts/install.sh` and `scripts/install.ps1` verify downloads against `SHA256SUMS` fetched from GitHub Releases over HTTPS, with **no** cosign, sigstore, minisign, or GPG signature verification (`grep` across `scripts/install.{sh,ps1}` and `.github/workflows/` found none).

## Agent / harness compatibility

| Agent / harness | Support | Integration / lock-in | Tested here? |
|-----------------|---------|-----------------------|--------------|
| Claude Code (`claude`) | native | Built-in `ClaudeDriver` (`apps/server/src/provider/ClaudeProvider.ts`), OAuth/subscription or API key, MCP elicitation approval bridge | no |
| Codex (`codex`) | native | Built-in `CodexDriver` (`effect-codex-app-server`), ChatGPT/API key auth, MCP elicitation approval bridge | no |
| Antigravity (`agy`) | native | Built-in `AntigravityDriver` (ACP 1.5.1+, managed runtime or `PATH` `agy`), Google/Enterprise/API key/Vertex auth | no |
| OpenCode (`opencode`) | native | Built-in `OpenCodeDriver` (`packages/provider-opencode`) | no |
| OMP (`omp`) | none | Not in `BUILT_IN_DRIVERS` or docs; no built-in references found (would require ACP adapter if compatible) | no |
| Other agents | native | Built-in `CursorDriver`, `FxDriver`, `KiroDriver`, `PiDriver`, `MuseDriver`, plus any agent via `AcpRegistryDriver`; outside agents connect via `/mcp` OAuth | no |

## What worked

- **Best-in-class security documentation and threat model:** `SECURITY.md` enumerates every principal, trust boundary, and non-vulnerability honestly, matching the underlying TypeScript implementations we spot-checked (`settings.ts`, `dpop.ts`, `CloudMintKeys.ts`, `PrivateNetworkListener.ts`, `WebviewPreferences.ts`, `AnalyticsService.ts`, `CloudLink.ts`).
- **Strong cryptographic & authorization primitives:** ES256 DPoP with replay protection, signed mint-key rotation manifests with Ed25519 (and ML-DSA-65 verification support ready), `linkOrigin` peer-link fencing, `mcp-client` audience isolation, and Ed25519-signed remote managed policies.
- **Clean CI/release security hygiene:** All 65/65 zero-dependency Node tests in `.github/scripts/` (including workflow credential scoping tests ensuring install/build jobs cannot push and Vercel tokens stay step-scoped) and 6/6 Python tests in `stage-preview-bundle.test.py` passed offline in isolated `HOME`.
- **Broad fleet coverage without vendor lock-in:** Native drivers for `claude`, `codex`, `agy`, and `opencode` plus 5 additional built-in agents and the open ACP Registry.

## What didn't work or surprised us

- **Telemetry is opt-out (`minimal`), not opt-in**, with separate mobile crash/trace switches and a 5-year retention window on usage events (and PostHog forwarding noted in docs).
- **`requireConnectDeviceApproval` defaults `false`** and **`PrivateNetworkListener` auto-opens LAN/tailnet sockets** when T3 Connect is enabled unless `T3CODE_HOST` is explicitly pinned.
- **No cryptographic signature attestation on CLI installer archives:** `scripts/install.sh` and `scripts/install.ps1` trust HTTPS + `SHA256SUMS` from GitHub Releases (no cosign/minisign/GPG).
- **Windows preview tunnel omits OS-user ownership verification** (unlike Linux `/proc/net/tcp` and macOS `lsof`).
- **Source-only trademark restriction:** MIT applies to source code only; branding is locked under `TRADEMARK.md`.
- **Not runnable offline here:** Core app/desktop/server test suites require `pnpm install` (`node_modules` with `vite-plus`, `jsdom`, Effect); 7 standalone desktop test files failed with `ERR_MODULE_NOT_FOUND`. Runtime behavior, mobile apps, and real agent execution remain unverified.
- **No built-in `omp` driver** (unlike `herdr-app`, which handles `omp` via `herdr-core`).

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | neutral (unverified runtime) | Strong static design + 71/71 CI/packaging helper tests passed offline (`65` Node + `6` Python); core server/desktop/web tests and live runtime were not executed. |
| Speed | neutral (unbenchmarked) | Repo includes dedicated wire/client/server benchmark scripts and Ghostty/Rust resource monitor, but no runtime measurements were collected here. |
| Maintainability | + | Exceptionally clear internal architecture docs, modular driver packages (`packages/provider-*`), managed policy support, and active release cadence (`v0.1.17`, ★110,080). |
| Safety | mixed | Strong DPoP/scoped-session/relay-broker design and honest `SECURITY.md`; caveats: default-on `minimal` telemetry, `requireConnectDeviceApproval: false`, auto-opened LAN/tailnet listener under T3 Connect, no cosign/GPG on `SHA256SUMS`, and Windows preview tunnel skipping owner check. |
| Cost Efficiency | neutral | MIT source, bring-your-own subscriptions (no token resale); free T3 Connect tier caps at 3 host machines (raises with paid T3 Chat link). |
| Verifiability | + | Public MIT source, explicit `SECURITY.md` boundaries, inspectable telemetry/policy settings (`t3 policy show`, `t3 feedback list`), and runnable CI/security script tests. |

## Verdict

**CONDITIONAL** — `adopt-if:` you need a multi-surface (desktop/web/iOS/Android) remote control plane for `claude`, `codex`, `agy`, and `opencode` over existing subscriptions and are willing to harden defaults on install: set `T3CODE_TELEMETRY_TIER=off` (or `DO_NOT_TRACK=1`), enable `requireConnectDeviceApproval` if using T3 Connect, pin `T3CODE_HOST` if you do not want automatic LAN/tailnet binding, and set `T3CODE_DISABLE_AUTO_UPDATE=1` if managing updates externally.

Compared to **`claude-squad` (STACK)**, `t3code` does not replace a zero-network, zero-telemetry local TUI — keep `claude-squad` when all you want is local parallel `tmux` + worktree sessions. Compared to **`orca`** and **`herdr-app`**, `t3code` has the strongest documented remote-auth architecture and widest built-in agent coverage (including Antigravity + ACP), making it the leading remote/mobile candidate once someone completes a live hands-on run (`t3` server + one real agent + remote pairing) to promote `Evidence` from `REVIEW` to `RUN`.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [t3code](https://github.com/pingdotgg/t3code) | platform | MIT remote control plane (desktop, web, iOS/Android, CLI) for driving Claude Code, Codex, Antigravity, OpenCode, Cursor, Pi, Kiro, fx, Muse, and ACP agents over existing subscriptions with DPoP-scoped sessions and optional T3 Connect relay | Monitoring, approving, and steering coding-agent sessions across machines and phones without SSH or token resale, with far stronger remote auth/policy controls than local TUIs | orca, herdr-app, claude-squad, codex-mobile-bridge |
