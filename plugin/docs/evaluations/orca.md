# Evaluation: Orca

**Repo:** [stablyai/orca](https://github.com/stablyai/orca)
**Stars:** 208,642 | **Last updated:** 2026-12-24 (pushed) | **License:** MIT
**Last verified:** 2026-12-23
**Dev loop stage:** Implement (Agent Orchestration)
**Layer:** Tooling
**Agents / harnesses:** `claude`, `codex`, `agy`, `opencode`, `omp` (plus 30+ other CLI agents via managed hooks, plugins/extensions, and OSC 7501)

---

## What it does

**Orca** (MIT, desktop macOS/Windows/Linux + iOS/Android companion + `orca serve`/`orcad` headless runtime; HEAD `2216aa2b`, `package.json` `1.4.214`) is an all-in-one **Agent Development Environment (ADE)** for running fleets of parallel coding agents in isolated git worktrees. Since the earlier August 2026 evaluation, Orca expanded beyond parallel worktrees, WebGL split terminals, click-to-context Design Mode, and native GitHub/Linear/Jira views to include **Orca Bots** (Slack/Linear/GitHub triggers with `SOUL.md`/`MEMORY.md`), unified **Chat UI or raw terminal** switching, **agent-to-agent orchestration** (`orca` CLI + bundled skills), **Remote Orca Server / SSH / cloud VM** hosts, **plugins**, **dictation**, **iOS/Android simulator control**, **computer use**, and **multi-account switching** for Claude Code and Codex.

### How it compares to `claude-squad`, `herdr-app`, `cmux`, and `worktrunk`

| Tool | Model & Runtime | License | Scope & Key Trade-off |
|------|-----------------|---------|-----------------------|
| [`claude-squad`](claude-squad.md) (STACK) | Go TUI + `tmux` + git worktrees (`RUN`) | AGPL-3.0-only | Minimalist parallel agent runner with diff preview; requires TTY + tmux, zero telemetry, tiny trust surface, no GUI/browser/mobile/relay. |
| [`worktrunk`](worktrunk.md) | Rust CLI (`wt`) wrapping `git worktree` (`CONDITIONAL` \| `MEASURED`) | Dual MIT / Apache-2.0 (`NOASSERTION` on GitHub) | Half the commands of raw git (12 vs 24, 3/3 runs), dirty-worktree guard, zero telemetry or daemon; worktree lifecycle only. |
| [`herdr-app`](herdr-app.md) | Native GPUI desktop app on `herdr-core` (`hc`) (`CONDITIONAL` \| `RUN`) | Apache-2.0 | Cross-platform GUI with spaces/tabs/panes, SSH/WSL, and 24 QuickJS mods (read-only `changes` diff); opt-out telemetry, unsandboxed mods. |
| [`cmux`](cmux.md) | Native Swift/AppKit macOS terminal (`libghostty`) + iOS + Rust TUI (`CONDITIONAL` \| `RUN`) | Split: GPL-3.0-or-later + BUSL-1.1 server dirs | macOS-first Ghostty replacement with notification rings, embedded scriptable browser, `claude-teams`, and 19-agent hook wrappers; default-on PostHog + Sentry, broad entitlements, BUSL-1.1 server dirs. |
| **Orca** (this eval) | Electron ADE + `orcad` headless server + CLI + mobile + cloud relay (`RUN`) | **MIT** | Broadest orchestration scope (worktree fan-out, native chat/terminal switch, bots, remote/SSH/WSL, diff annotations, Design Mode, plugins, 23 managed hook targets, OSC 7501, multi-account auth); pure MIT license, but largest trust/surface area (Electron, default-on PostHog telemetry for new installs, default-on agent hooks, broad entitlements, optional cloud relay & browser password import). |

**Key distinction:** `worktrunk` is the minimal git-worktree CLI; `claude-squad` is the minimal `tmux` + worktree TUI (still the STACK default for low-overhead parallel sessions). `herdr-app` and `cmux` stay terminal/multiplexer-centric. **Orca** is the full **MIT-licensed ADE + scriptable headless orchestrator** — choose it only when you actually want worktree fan-out, headless `orca serve` scripting, diff annotations, or cross-machine/mobile orchestration and are willing to tune its telemetry and hook defaults.

## How we tested it

**Evidence:** RUN

**Hands-on** — combines (1) the prior **2026-10-16 headless runtime run** on `v1.4.214` (preserved below verbatim in substance) and (2) a **2026-12-23 Safety Gate source audit + offline static/unit checks** on updated HEAD `2216aa2b` in an isolated `HOME=/tmp/eval-drain/home-orca`.

### 2026-12-23 update: Safety Gate audit + offline checks (HEAD `2216aa2b`)

Did **not** install npm dependencies (`node_modules` absent), did **not** build/launch the Electron GUI, did **not** run live agent CLIs (`claude`, `codex`, etc.), and did **not** exercise mobile pairing, cloud relay, bots, or browser password import.

```text
HOME=/tmp/eval-drain/home-orca sh -n resources/icon-source/generate.sh                  # exit 0
HOME=/tmp/eval-drain/home-orca ast-grep test --config config/sgconfig.yml --skip-snapshot-tests
# test result: ok. 20 passed; 0 failed;
HOME=/tmp/eval-drain/home-orca bun test \
  src/main/network/public-ip-address.test.ts \
  src/main/claude-accounts/runtime-auth/environment.test.ts
# 22 pass, 0 fail, 25 expect() calls [507.00ms]
```

*(Note: 4 other targeted `bun test` files — `worktree-removal-safety.test.ts`, `consent.test.ts`, `keychain.test.ts`, and `updater-generic-feed-options.test.ts` — errored offline because `node_modules` / workspace packages `zod`, `semver`, and `@orca/process-host` were not installed. `/tmp/eval-drain/home-orca` was removed after the run.)*

### 2026-10-16 prior verified headless runtime run (`v1.4.214`)

Cloned `stablyai/orca` v1.4.214 (`--depth 1`), installed with `pnpm install --ignore-scripts` (after removing a blocked dev dependency `oxlint-plugin-anti-slop`), built CLI and Electron bundle (`pnpm run build:cli`, `pnpm run build:electron-vite`), rebuilt `node-pty` via `ensure-native-runtime.mjs --runtime=electron`, started headless `orca serve` under `xvfb-run`, and drove it from a second shell with `orca --pairing-code <orca://pair…>` on a 3-file planted-defect git repo (`calc.py: add() returns a - b`, 2 unittest cases, 1 failing; 3 scripted candidate patches: correct fix, wrong fix, no-op).

```text
$ orca status            # no server
runtimeState: not_running
$ orca --pairing-code … status
runtimeState: ready   runtimeReachable: true   graphState: ready
$ orca repo add --path /tmp/eval-orca/fx/repo      -> ok
# treatment: 5x orca worktree create --repo path:… --name orca-N
orca_total_ms=2772      # all rc=0; git worktree list shows 5 new worktrees on branches t/orca-N
# baseline: 5x git worktree add -b raw-N
git_total_ms=61
# fan-out: worktree create fan-1..3, terminal create, terminal send, terminal read
fan-1 (correct fix): terminal tail "OK"                    oracle=OK
fan-2 (wrong fix):   terminal tail "FAILED (failures=1)"   oracle=FAILED (failures=1)
fan-3 (no-op):       terminal tail "FAILED (failures=1)"   oracle=FAILED (failures=1)
# merge winner outside Orca: git merge t/fan-1 -> master unittest: OK
# master's calc.py stayed `a - b` until the merge (isolation held)
$ orca worktree rm --worktree name:fan-2 --force   -> {"removed": true}
```

Worktrees also persisted across a runtime kill + restart. Note: n=1 per timing arm, so timing (~554 ms vs ~12 ms per worktree) is indicative rather than a distribution.

## Safety Gate code audit

**Safety Gate verdict: `PASS WITH CAVEATS`** — pure MIT license, candid `.github/SECURITY.md` threat model, strong worktree-deletion safety guards, loopback-default desktop listener, signed update checks, and a documented `cloud/docs/relay-security-2026-10-21.md` scan report — paired with **six concrete caveats** to configure or understand before adopting:

1. **Telemetry defaults ON for fresh installs (opt-out):**
   - `src/shared/telemetry/telemetry-settings-types.ts:34-35` and `src/main/persistence/loading-store/profile-loading/loaded-cohort-migrations.ts:316-320` initialize `optedIn: true` for new installs (`existedBeforeTelemetryRelease: false`) and `null` (banner) for pre-existing profiles. Dismissing the first-launch banner calls `persistBannerAcknowledgeWithoutEmitting()`, which **persists silent opt-in** (`src/main/telemetry/client.ts:316-331`).
   - Uses `posthog-node` `^5.52.5` posting to `https://us.i.posthog.com` with `disableGeoip: true`, `credentials: 'omit'`, and `$process_person_profile: false` (`src/main/telemetry/posthog-transport.ts:94-106`), including daily `agent_token_usage_daily` rows (`src/main/telemetry/agent-token-usage-capture.ts`).
   - **Only official CI builds transmit** (`ORCA_BUILD_IDENTITY` `'stable'|'rc'` + non-empty `ORCA_POSTHOG_WRITE_KEY`); contributor builds fail closed (`client.ts:51-62`).
   - **Opt-out:** Settings → Privacy, `DO_NOT_TRACK=1`/`true`, `ORCA_TELEMETRY_DISABLED=1`/`true`, any non-empty CI var (`CI`, `GITHUB_ACTIONS`, etc.), or managed/team policy `disableTelemetry: true` (`src/main/telemetry/consent.ts:50-80`).
2. **Managed agent hooks default ON across 23 targets:**
   - `AGENT_HOOK_CONSENT_ACTIVE = false` (`src/shared/agent-hook-listener/configuration/agent-hook-consent.ts:35`), and `isAgentStatusHooksEnabled()` defaults `true` unless `agentStatusHooksEnabled === false` (`agent-status-hooks-setting.ts:27-31`).
   - On startup, `managed-agent-hook-registry.ts` installs/refreshes hooks, plugins, or extensions across 23 agent targets (`claude`, `openclaude`, `codex`, `gemini`, `qoder`, `qoder-cn`, `qwen-code`, `codebuddy`, `antigravity`, `amp`, `cursor`, `droid`, `command-code`, `grok`, `copilot`, `hermes`, `devin`, `kimi`, `muse`, `zcode`, `dsh`, `jcode`, `kiro`) posting state, prompt, tool name/input, assistant reply, model, and session id to the **loopback** hook server.
   - `claude` POSIX PreToolUse waits up to 8 s (Orca responds within 6 s) for plugin `deny`/`updatedInput` decisions (`src/main/agent-hooks/README.md:94-101`); failing/timing out emits `{}`. All other agents currently discard the reply (observe-only).
3. **Network & relay endpoints:**
   - **Desktop default narrowed to loopback:** `WS_BIND_HOST_LOOPBACK = '127.0.0.1'` on port `6768` (`src/main/runtime/rpc/server/runtime-rpc-pairing-types.ts:27-31`); desktop widens to `0.0.0.0` only on explicit network pairing.
   - **`orca serve` source filtering:** `src/cli/specs/serve.ts` and `src/main/runtime/rpc/server/serve-network-source-policy.ts` default to `local-only` (accepts localhost, LAN, and Tailscale IPs; refuses public IPs unless `--allow-public`, a non-local `--pairing-address`, or a prior public paired device). Note: paired devices created before the guard are **grandfathered** to allow public sources until removed (`--refuse-public` overrides). Web client URL puts the pairing credential in the URL `#fragment` (`createWebClientUrl`) to keep it out of proxy logs and `Referer` headers.
   - **Cloud / relay endpoints:** `wss://relay.orca.dev/v1/host/control`, `https://oidc.orca.dev`, `https://login.onorca.dev/`, and `https://orca.dev/v1/feedback` (all proxy-aware via `createRoutedWebSocketAgentSelector`). `cloud/docs/relay-security-2026-10-21.md` documents Trivy, OSV, Gitleaks, Semgrep, and Govulncheck scans (0 findings in relay/push container images and source Semgrep/Gitleaks; upstream unpatched Go advisories remain in Cloud SQL Auth Proxy and Terraform provider binaries).
4. **Worktree isolation & deletion safety (strong):**
   - `src/main/workspaces/removal/worktree-removal-safety.ts` and `worktree-removal-home-guard.ts` refuse deletion of unregistered paths, the main worktree, the repo path or any ancestor, filesystem roots, POSIX/Windows/WSL home directories, unknown execution-host homes, any worktree containing a nested registered worktree, or checkouts whose branch/HEAD changed after queueing. Orphan cleanup requires proof from `.git` file identity and Orca provenance metadata.
5. **Subscription auth handling & credential reads:**
   - **Claude accounts:** `src/main/claude-accounts/runtime-auth/keychain.ts` reads, writes, and deletes config-scoped macOS Keychain items (`Claude Code-credentials-<sha256[:8]>`) via `security -i`, strictly refusing fallback to system-default credentials on profile aliases. `environment.ts` drops only inherited `CLAUDE_CODE_OAUTH_TOKEN` on saved profiles (leaving API key/gateway/Bedrock env vars intact — verified by `bun test`).
   - **Codex accounts:** `src/main/codex-accounts/credentials/codex-auth-identity.ts` parses JWT `id_token` claims (`email`, `chatgpt_account_id`, `workspace_account_id`) and token expiry to prevent stale shared-home PTYs from overwriting another account's credentials in `~/.codex`.
   - **Browser password import:** `src/main/browser-passwords/browser-password-chromium-import.ts` reads Chromium `Login Data` / `Login Data For Account` SQLite stores (skipping `v20` app-bound encryption) using the OS keychain encryption key when user-initiated.
6. **Auto-updater & macOS entitlements:**
   - `electron-updater` `^6.8.12` checks `https://github.com/stablyai/orca/releases/latest/download` every 24 h (retry backoff 1 h → 6 h). `autoDownload = false`, `autoInstallOnAppQuit = false`, and an explicit comment warns against overriding `verifyUpdateCodeSignature` (`src/main/updater/lifecycle/updater-setup.ts:207-232`). `automaticUpdateMode` defaults to `'notify'` (`'auto'` only if legacy `automaticUpdates: true`; `'off'` disables checks). Note: `checkAgentCliUpdates` also defaults on when absent (`src/shared/updater/automatic-update-mode.ts:12-13`).
   - `resources/build/entitlements.mac.plist` requests broad macOS permissions: `automation.apple-events`, `audio-input`, `bluetooth`, `camera`, `usb`, `addressbook`, `calendars`, `location`, `cs.allow-jit`, and `cs.allow-unsigned-executable-memory` (note `entitlements.computer-use.mac.plist` is empty).
   - **License:** Pure root **MIT** (`Copyright (c) 2026 Lovecast Inc.`); no split `cloud/` or `mobile/` licenses found.

## Agent / harness compatibility

Verified from `README.md`, `src/main/agent-hooks/README.md`, and `src/main/agent-hooks/installation/managed-agent-hook-registry.ts` (live agent CLI launches were **not** exercised in this eval).

| Agent / harness | Support | Integration / lock-in mechanism | Tested? |
|-----------------|---------|---------------------------------|---------|
| `claude` | Native | Managed hooks (`PreToolUse`/`PostToolUse`; POSIX waits up to 8 s for optional plugin `deny`/`updatedInput`), OSC 7501 fallback (incl. subagents), native chat UI, multi-account Keychain routing. | yes (env-patch unit test only — `environment.test.ts` PASS) |
| `codex` | Native | Managed hooks + OSC 7501 fallback (state only), native chat UI, JWT-verified multi-account home routing (`~/.codex`). | no |
| `agy` | Native | Managed hook service (`antigravityHookService`) + icon/launch profile. | no |
| `opencode` | Native | Plugin hook integration (`opencode`, `opencode2`); does not send OSC 7501 yet. | no |
| `omp` | Native | Extension integration + OSC 7501 fallback (all 5 states, `permission`/`question` blocks). | no |
| Other agents | Native (catalog) + agnostic | 23 managed hook targets + plugin/extension targets (incl. `grok`, `pi`, `gemini`, `cursor`, `droid`, `devin`, `kimi`, `kiro`, `hermes`, `amp`, `muse`, `copilot`, `qoder`, `qwen-code`, `codebuddy`, `zcode`, `dsh`, `jcode`, `command-code`, `openclaude`). Any CLI agent runs in terminals/worktrees. | no |

## What worked

- **Headless runtime & worktree fan-out are real (prior `RUN`):** `orca serve` + `orca --pairing-code` drives repos, worktrees, and terminals over JSON CLI; 3-way fan-out kept the main checkout clean until merge and matched an independent unittest oracle across all 3 branches; state survived restart.
- **Mature safety engineering in key boundaries:** Worktree deletion guards (`worktree-removal-safety.ts` + `home-guard.ts`) are unusually thorough; desktop listener now defaults to `127.0.0.1`; `orca serve` refuses public sources by default; pairing credentials travel in URL `#fragment`; `electron-updater` defaults to `notify` with `autoDownload = false` and intact signature verification; `cloud/` publishes concrete multi-scanner security audits.
- **Pure MIT license across the full repo:** Unlike `cmux`'s split GPL-3.0 + BUSL-1.1 server dirs, Orca's root `MIT` license covers desktop, CLI, `orcad`, mobile, and `cloud/`.
- **Clean multi-account auth hygiene:** Claude Keychain lookups avoid falling back to system-default credentials; `environment.test.ts` confirmed selective `CLAUDE_CODE_OAUTH_TOKEN` stripping; Codex checks JWT account IDs/expiry before write-back.
- **Runnable offline policy/unit tests:** 20/20 `ast-grep` rule tests, `sh -n`, and 22/22 dep-free `bun test` assertions passed in isolated `HOME`.

## What didn't work or surprised us

- **Silent opt-in on banner dismissal & default-on telemetry for fresh installs:** New installs default `optedIn: true` in official builds, and dismissing the legacy first-launch banner silently opts existing profiles in. Must set `ORCA_TELEMETRY_DISABLED=1` / `DO_NOT_TRACK=1` or disable in Privacy settings for zero telemetry.
- **Managed agent hooks auto-install across 23 targets by default:** `AGENT_HOOK_CONSENT_ACTIVE = false` means Orca edits user agent configs on startup unless disabled in settings, and `claude` POSIX PreToolUse allows plugins to block/modify tool inputs.
- **Broad macOS entitlements + optional sensitive surfaces:** Hardened-runtime relaxations (`cs.allow-jit`, `cs.allow-unsigned-executable-memory`), Apple Events, camera/mic, Bluetooth/USB, contacts, calendars, location, plus user-triggered Chromium password import (`Login Data`) give Orca a much wider trust footprint than `claude-squad` or `worktrunk`.
- **Heavy footprint & unverified core pitches:** Full Electron + `node-pty` + native build setup previously required a proxy workaround (`oxlint-plugin-anti-slop` 403) and native rebuild; worktree creation was ~45x slower than raw git (~554 ms vs ~12 ms, n=1). Live `--agent` launches, Electron GUI, bots, Design Mode, mobile companion, and cloud relay remain untested here.
- **Grandfathered pre-guard pairings on `orca serve`:** Existing paired devices predating the public-address check allow public source connections until removed unless `--refuse-public` is passed.

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | + (narrow) | Prior `RUN` passed 3-way worktree fan-out oracle + restart persistence; 20/20 `ast-grep` rule tests + 22/22 dep-free `bun test` passed offline. Live agent launches, GUI, and bots were not exercised. |
| Speed | neutral | Worktree creation ~554 ms vs ~12 ms raw git (n=1, negligible beside agent runs); Electron footprint is heavier than `claude-squad`, `herdr-app`, or `cmux`. |
| Maintainability | + / neutral | Extremely active MIT repo (★208,642, pushed 2026-12-24), strong static-analysis ratchets (`ast-grep`, oxlint, security docs); offset by rapid daily churn and massive surface area (ADE + bots + mobile + cloud). |
| Safety | mixed | Pure MIT, strong worktree deletion/home guards, loopback desktop default, `local-only` `orca serve` default, intact updater signatures, published `cloud/` scan report. **Caveats:** default-on telemetry for fresh installs (+ silent opt-in on banner dismissal), default-on managed hooks (23 targets), broad macOS entitlements, optional Chromium password import, and grandfathered `orca serve` public pairings. |
| Cost Efficiency | neutral / − | MIT and bring-your-own subscription, but fanning prompts across N parallel agents multiplies token spend. |
| Verifiability | + | Public MIT source, JSON CLI with terminal read-back for oracle checks, explicit `DO_NOT_TRACK` / `ORCA_TELEMETRY_DISABLED` / `--refuse-public` controls, and committed `ast-grep` / `cloud/` security verification artifacts. |

## Verdict

**CONDITIONAL** — `adopt-if:` you want an **MIT-licensed**, all-in-one parallel-agent ADE or scriptable headless orchestrator (`orca serve` + JSON CLI + worktree fan-out + diff annotations + multi-machine/mobile workflows), **and** you are comfortable (a) opting out of default-on PostHog telemetry (`ORCA_TELEMETRY_DISABLED=1` / `DO_NOT_TRACK=1` or Privacy settings), (b) disabling managed agent hooks if you don't want 23 agent configs modified on startup, and (c) passing `--bind 127.0.0.1` / `--refuse-public` when running `orca serve`.

Not `ADOPT`: live `--agent` launches, GUI, Design Mode, Orca Bots, mobile companion, and cloud relay were not executed hands-on, and the trust/footprint surface is far larger than minimal alternatives. Keep **`claude-squad`** (`STACK`) for lightweight `tmux` + worktree parallel sessions, **`worktrunk`** for worktree-only CLI hygiene, **`herdr-app`** for a lighter Apache-2.0 GPUI client on `herdr-core`, or **`cmux`** if you specifically want a native macOS `libghostty` terminal replacement (noting `cmux`'s split GPL-3.0 + BUSL-1.1 server license).

*(Upstream README lists release downloads and a Homebrew tap cask, not verified or executed during this eval.)*

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [orca](https://github.com/stablyai/orca) | platform | MIT-licensed agent development environment (desktop, `orca serve`/CLI, mobile, bots, cloud relay) for parallel coding agents in isolated git worktrees — native chat/terminal switch, diff annotations, Design Mode, GitHub/Linear/Jira, multi-account auth, and hooks for 23 agents | Running, comparing, steering (desktop/phone/Slack), and orchestrating fleets of parallel coding agents across repos and remote hosts is fragmented without a unified worktree-isolated ADE and scriptable runtime | claude-squad, worktrunk, herdr-app, cmux, dmux |
