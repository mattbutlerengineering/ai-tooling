# Evaluation: cmux

**Repo:** [manaflow-ai/cmux](https://github.com/manaflow-ai/cmux)
**Stars:** 29,299 | **Last updated:** 2026-12-24 (pushed) | **License:** Split — GPL-3.0-or-later (macOS app, iOS app, CLI, `cmux-tui`, `coderouter`, core) + BUSL-1.1 (server directories: `web/`, `workers/ci-artifacts/`, `workers/iroh-v2/`, `workers/presence/`, `services/iroh-relay-minter/`, `cmux-tui/relays/cloudflare-do/`; Additional Use Grant: None; Change Date: 4 years → GPL-3.0-or-later; GitHub reports `NOASSERTION`)
**Last verified:** 2026-12-23
**Dev loop stage:** Agent Orchestration
**Layer:** Tooling
**Agents / harnesses:** `claude`, `codex`, `agy`, `opencode`, `omp` (plus 14+ other CLI agents via `cmux hooks` catalog and bundled wrappers)

---

## What it does

**cmux** (HEAD `3a02cb3a`, tagged `nightly`, commit date 2026-12-21) is a native macOS terminal built in Swift/AppKit on `libghostty` with vertical workspace tabs, split panes, an embedded scriptable browser (ported from `agent-browser`), SSH workspaces, notification rings/panel (OSC 9/99/777 + CLI `cmux notify`), and `cmux claude-teams` for running Claude Code teammates as native splits without tmux. It reads `~/.config/ghostty/config` for themes/fonts/colors and exposes a CLI + Unix control socket API for programmatic pane/browser automation. The repo also includes an iOS companion app (`ios/`), a Rust TUI client (`cmux-tui/`), a `coderouter/` (GPL-3.0-or-later), and hosted/relay server components (`web/`, `workers/`, `services/`).

### How it compares to `herdr`, `herdr-app`, and `claude-squad`

| Tool | Model & Runtime | License | Scope & Key Trade-off |
|------|-----------------|---------|-----------------------|
| [`claude-squad`](claude-squad.md) (STACK) | Go TUI + `tmux` + git worktrees (`RUN`) | AGPL-3.0-only | Minimalist parallel agent runner with git worktree isolation and live diff preview; requires TTY + tmux, no browser or remote relay. |
| [`herdr`](herdr.md) | Terminal multiplexer (no GUI/Electron) (`REVIEW`) | Apache-2.0 | Mouse-native workspaces/tabs/panes inside your existing terminal; cross-platform, supervision only, no native app or telemetry audit yet. |
| [`herdr-app`](herdr-app.md) | Native GPUI desktop app on `herdr-core` (`hc`) (`RUN`) | Apache-2.0 | Cross-platform (macOS/Linux/Windows+WSL) GUI with 24 QuickJS mods + read-only `changes` diff; opt-out telemetry, unsandboxed mods. |
| **cmux** (this eval) | Native Swift/AppKit macOS terminal (`libghostty`) + iOS + Rust TUI | **Split: GPL-3.0-or-later + BUSL-1.1 server** | Deepest per-agent hook catalog (19 agents incl. all 5 fleet harnesses), notification rings, embedded scriptable browser, SSH workspaces, and `claude-teams`; macOS-first, default-on PostHog + Sentry telemetry, mixed license blocks self-hosting server dirs without commercial terms. |

**Key distinction:** `claude-squad` owns the minimal worktree-isolation lane; `herdr` stays Electron- and GUI-free inside any terminal; `herdr-app` is the cross-platform Apache-2.0 GUI on `herdr-core` with QuickJS mods. `cmux` is a **full Ghostty-based macOS terminal replacement** combining agent notifications, an embedded browser, SSH routing, and first-class hook wrappers for almost every CLI coding agent — at the cost of a larger trust surface (default-on telemetry, broad entitlements, automatic wrapper hook installs, and BUSL-1.1 server code).

## How we tested it

**Evidence:** RUN

**Hands-on** — **static Safety Gate code audit + isolated offline script/syntax/unit test execution** with `HOME`, `XDG_CONFIG_HOME`, `XDG_DATA_HOME`, and `XDG_CACHE_HOME` redirected to a temporary sandbox directory (`/tmp/eval-sandbox-cmux`). Did **not** install the `.dmg` or cask, did **not** build/launch the Xcode/Swift macOS app or Rust `cmux-tui`, did **not** touch `~/.zshrc`, `~/.bashrc`, `~/.config/ghostty`, or any real agent config, and did **not** run live agent sessions.

```text
bash -n skills.sh Resources/shell-integration/cmux-bash-integration.bash                # exit 0
zsh -n Resources/shell-integration/cmux-zsh-integration.zsh                             # exit 0
sh -n scripts/build-agent-session-web.sh                                                # exit 0
bash -n Resources/bin/{cmux-claude-wrapper,cmux-codex-wrapper,agy,cmux-amp-wrapper,cmux-pi-wrapper}  # exit 0
python3 -m py_compile Resources/bin/{cmux-tmux-agent.py,cmux-hermes-sitecustomize.py}   # exit 0
HOME=$ISO ... python3 tests/test_shell_no_git_watch.py                                  # Ran 5 tests in 1.076s — OK
HOME=$ISO ... python3 tests/test_agy_wrapper_hooks.py                                   # PASS: agy wrapper installs hooks, captures metadata, and preserves custom executables
HOME=$ISO ... python3 tests/test_check_mcp_config_urls.py                               # Ran 4 tests in 4.793s — OK
HOME=$ISO ... bun test webviews/src/agent-session/shared/*.test.ts                      # 84 pass, 0 fail, 204 expect() calls, 12 files [232.00ms]
HOME=$ISO ... python3 tests/test_bash_integration_no_done_notifications.py              # FAIL/TIMEOUT waiting for prompt after 'gh pr merge 123' (interactive bash PTY test)
```

*(Note: `__pycache__` generated by `py_compile` and `/tmp/eval-sandbox-cmux` were removed afterward.)*

## Safety Gate code audit

**Safety Gate verdict: `PASS WITH CAVEATS`** — strong, unusually candid security documentation (`SECURITY.md`, `docs/security/threat-model.md`, `docs/shell-integration.md`), MDM policy support (`DisableTelemetry`), and well-scoped `SocketControlMode` defaults (`.cmuxOnly`), paired with **five concrete trust/licensing caveats** to evaluate before adoption:

1. **Split license (why GitHub shows `NOASSERTION`):**
   - Root `LICENSE` (and `coderouter/LICENSE`) licenses the **macOS app, iOS app, CLI, `cmux-tui`, `coderouter`, and all other directories** under **GPL-3.0-or-later**.
   - Six server directories each carry an identical **Business Source License 1.1 (`BUSL-1.1`)** file (`web/`, `workers/ci-artifacts/`, `workers/iroh-v2/`, `workers/presence/`, `services/iroh-relay-minter/`, `cmux-tui/relays/cloudflare-do/`): **Additional Use Grant: None** (commercial license from Manaflow required for production use, **including self-hosting**), **Change Date: 4 years** from publication, **Change License: GPL-3.0-or-later**. Note `web/data/cmux.schema.json`, generated files from outside those dirs, and third-party notices are explicitly excluded.
   - `CLA.md` is Manaflow's Individual CLA v2.2 (electronic PR comment signature), giving Manaflow broad relicensing rights for contributions.
2. **Telemetry & crash reporting are ON by default in Release builds:**
   - `AppCatalogSection.sendAnonymousTelemetry` defaults to **`true`** (`Packages/macOS/CmuxSettings/Sources/CmuxSettings/Keys/AppCatalogSection.swift:179-183`).
   - **PostHog Cloud US** (`Sources/PostHogAnalytics.swift:12-16`): embedded public project key (`phc_opOV...`) posting to `https://us.i.posthog.com` (`cmux_daily_active`, `cmux_hourly_active`, `$exception`, product analytics, and Cloud account identification when signed in). Disabled in `DEBUG` unless `CMUX_POSTHOG_ENABLE=1`.
   - **Sentry** (`Sources/AppDelegate.swift:1861-1886`, `CLI/CLISocketSentryTelemetry.swift:80`): hardcoded US Sentry DSN (`o4507547940749312.ingest.us.sentry.io/4510796264636416`), `sendDefaultPii = false`, `tracesSampleRate = 0.0` (comment explains root transaction traces bypass `beforeSend` scrubbing), `enableCaptureFailedRequests = false`. Guarded by `SentryBuildIdentityPolicy` so rebranded forks don't send to cmux's DSN (`Sources/App/MacSentryStartupPolicy.swift:32-39`).
   - **Opt-out:** Settings / `cmux.json` `"app.sendAnonymousTelemetry": false` (frozen per launch in `TelemetrySettings.swift`), MDM `DisableTelemetry`, or `DO_NOT_TRACK` (checked by `CLITelemetryConsent.swift:27-65`).
3. **Installer & auto-updater:**
   - `Resources/Info.plist:298-311` configures **Sparkle** with `SUEnableAutomaticChecks = true`, `SUAutomaticallyUpdate = false` (checks every 86,400 s / daily against `https://github.com/manaflow-ai/cmux/releases/latest/download/appcast.xml`, Ed25519 key via `$(SPARKLE_PUBLIC_KEY)`), `SUSendProfileInfo = false`.
   - Upstream docs list a macOS DMG download and a Homebrew cask tap (unverified here — not installed during this eval); `skills.sh` supports copying agent skills from a local checkout (`--source`) or downloading a GitHub tarball via `curl` when piped (not executed).
4. **Shell hook mutations & automatic agent wrapper hook installation:**
   - Local shells use `CMUX_SHELL_INTEGRATION_DIR` shims/bootstraps rather than overwriting your local `~/.zshrc` directly (`Resources/shell-integration/`). Only Cloud/Freestyle VM scripts (`CLI/FreestyleInteractiveShellScript.swift:21-22`, `CLI/cmux.swift:16324-16325`) write `~/.zshrc` if absent or already marked `cmux-managed zsh defaults`.
   - `CMUX_NO_GIT_WATCH=1` disables shell-driven Git/PR watchers (does not stop app-owned watchers; contract verified by `tests/test_shell_no_git_watch.py`).
   - **Notable side effect inside cmux:** bundled wrappers auto-install hooks when you run agents inside a cmux terminal — `Resources/bin/agy:151` (`hooks agy install --yes`), `grok:161`, `muse:145`, `cmux-amp-wrapper:125`, and `cmux-hermes-agent-wrapper:709`. By contrast, `cmux-claude-wrapper` merges hook settings per invocation (preserving user settings unchanged on failure) and can attach the `cmux-cua` MCP server; `cmux-codex-wrapper` reads `~/.codex/hooks.json` without modifying it and injects missing hooks per invocation (passing `--enable hooks --dangerously-bypass-hook-trust`); `opencode` uses a shadow dir `opencode.json`.
   - **Control socket default:** `SocketControlSettings.defaultMode` is `.cmuxOnly` (`SocketControlSettings.swift:82-84`). Modes include `off`, `cmuxOnly`, `automation`, `password`, and `allowAll` (world-accessible, flagged developer-only in `docs/security/threat-model.md`).
5. **Credential reads & macOS entitlements:**
   - `cmux.release.entitlements` requests broad macOS permissions for an all-in-one terminal/browser/CUA host: `automation.apple-events`, `cs.allow-jit`, `cs.allow-unsigned-executable-memory`, `cs.disable-library-validation`, `web-browser.public-key-credential`, `system-extension.install`, `networking.networkextension` (`packet-tunnel-provider-systemextension`), camera, audio-input, calendars, addressbook, location, and photos-library.
   - **Keychain:** used for app-scoped items (`com.cmuxterm.app.surface-resume-approvals`, `KeychainStackTokenStore`, optional socket password verification).
   - **Browser import:** explicit user/dialog-triggered (`TerminalController+BrowserImport.swift` exposes `v2BrowserImportDialog` with scopes `cookiesOnly`, `historyOnly`, `cookiesAndHistory`, `everything`).
   - **Agent account paths:** `cmux-claude-wrapper:620-621,805` inspects `$HOME/.claude`, `$HOME/.codex-accounts/claude/*`, and `$HOME/.subrouter/codex/claude/*` when resolving Claude wrapper context.

## Agent / harness compatibility

Verified from `CLI/CMUXCLI+AgentHookCatalog.swift`, `Resources/bin/`, and `Resources/shell-integration/` (19 agents in `agentDefs`; only `agy` wrapper test was executed offline — no live agent CLI sessions were run).

| Agent / harness | Support | Integration / lock-in mechanism | Tested? |
|-----------------|---------|---------------------------------|---------|
| `claude` | Native | Bundled `cmux-claude-wrapper` (per-invocation hook injection + optional `cmux-cua` MCP attach) + `cmux claude-teams` native splits (no tmux); disable via `CMUX_CLAUDE_INTEGRATION_DISABLED=1` / `CMUX_CLAUDE_HOOKS_DISABLED=1`. | no |
| `codex` | Native | Bundled `cmux-codex-wrapper` (per-invocation hook injection via `--enable hooks --dangerously-bypass-hook-trust`) + `cmux hooks codex` (`~/.codex/hooks.json` + `config.toml` post-install); disable via `CMUX_CODEX_HOOKS_DISABLED=1`. | no |
| `agy` | Native | Bundled `Resources/bin/agy` wrapper auto-runs `cmux hooks agy install --yes` (`~/.gemini/config/hooks.json`, alias `antigravity`); disable via `CMUX_ANTIGRAVITY_HOOKS_DISABLED=1`. | yes (wrapper unit test only — `tests/test_agy_wrapper_hooks.py` PASS) |
| `opencode` | Native | `cmux hooks opencode` plugin (`plugins/cmux-session.js`) + shadow-dir `opencode.json` injection; disable via `CMUX_OPENCODE_HOOKS_DISABLED=1`. | no |
| `omp` | Native | `cmux hooks omp` extension (`extensions/cmux-omp-session.ts` targeting `@oh-my-pi/pi-coding-agent` in `~/.omp/agent`); disable via `CMUX_OMP_HOOKS_DISABLED=1`. | no |
| Other agents | Native (catalog) + agnostic | `agentDefs` also covers `grok`, `pi`, `campfire`, `amp`, `cursor`, `gemini`, `kiro`, `rovodev`, `hermes-agent`, `copilot`, `codebuddy`, `factory`, `qoder`, `kimi`, `muse`. Any other CLI works via OSC 9/99/777 sequences or `cmux notify`. | no |

## What worked

- **Unmatched multi-agent hook coverage:** All 5 active fleet harnesses (`claude`, `codex`, `agy`, `opencode`, `omp`) plus 14 additional CLI agents have first-class hook definitions in `CLI/CMUXCLI+AgentHookCatalog.swift`, with consistent `CMUX_<AGENT>_HOOKS_DISABLED` opt-out env vars.
- **Fast, runnable offline checks:** 84/84 `bun test` cases (204 assertions in 232 ms), 5/5 `test_shell_no_git_watch.py`, `test_agy_wrapper_hooks.py` PASS, 4/4 `test_check_mcp_config_urls.py`, and all checked shell/Python syntax validations passed cleanly in an isolated temp `HOME`.
- **Serious security engineering posture:** Explicit threat model with trust-boundary diagram, `.cmuxOnly` socket default, `SentryBuildIdentityPolicy` preventing fork DSN leaks, `tracesSampleRate = 0.0` specifically to close an un-scrubbable egress path, and MDM `DisableTelemetry` support.
- **Native Swift/AppKit + `libghostty` architecture:** Avoids Electron overhead, reuses existing Ghostty configuration, and adds notification rings, embedded browser panes, SSH workspaces, and `cmux claude-teams` in one terminal.
- **Clean local shell opt-out:** `CMUX_NO_GIT_WATCH=1` is well-documented and source-tested without requiring edits to local `~/.zshrc`.

## What didn't work or surprised us

- **Split license masked as `NOASSERTION`:** Local client/CLI/TUI are GPL-3.0-or-later, but 6 server/relay directories are **BUSL-1.1 (Additional Use Grant: None)** — blocking self-hosting or production server deployment without a commercial license from Manaflow.
- **Default-on dual telemetry (PostHog + Sentry):** `sendAnonymousTelemetry` defaults to `true`, shipping usage events (and Cloud account identity if signed in) to PostHog Cloud US plus crash reports to Sentry US. Must be explicitly turned off if zero telemetry is required.
- **Silent wrapper hook auto-installation:** Running `agy`, `grok`, `muse`, `amp`, or `hermes-agent` inside cmux invokes `hooks <agent> install --yes` automatically unless the corresponding `CMUX_<AGENT>_HOOKS_DISABLED=1` env var is set; `cmux-codex-wrapper` passes `--dangerously-bypass-hook-trust`.
- **Very broad release entitlements:** Hardened runtime relaxations (`cs.disable-library-validation`, `cs.allow-unsigned-executable-memory`, `cs.allow-jit`), network extension, Apple Events, camera/mic, calendars, contacts, location, and photos library — reflecting its all-in-one browser/CUA/VPN scope, far broader than `claude-squad` or `herdr`.
- **macOS-only primary app & untested GUI binary:** Native macOS Swift/AppKit app was not built or launched here (no Xcode build performed), and `tests/test_bash_integration_no_done_notifications.py` timed out on `gh pr merge 123` inside the sandbox.

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | + | 84/84 `bun test` (204 assertions), 5/5 `test_shell_no_git_watch.py`, `test_agy_wrapper_hooks.py`, and 4/4 `test_check_mcp_config_urls.py` passed offline; macOS app binary itself not built/run, and 1 PTY bash test timed out in sandbox. |
| Speed | + (unbenchmarked) | Native Swift/AppKit + `libghostty` GPU rendering (no Electron); not benchmarked live here. |
| Maintainability | + | Very active development (★29,299, pushed 2026-12-24, extensive test suite: 1,335 Swift unit test dirs/files, 846 `tests/` entries), modular `Packages/` layout; offset by large surface area (macOS, iOS, TUI, server, browser, CUA). |
| Safety | mixed | Strong threat model, `.cmuxOnly` socket default, fork-safe Sentry guard, and `DisableTelemetry` MDM support; **caveats:** default-on PostHog + Sentry telemetry, BUSL-1.1 server dirs, broad macOS entitlements, automatic `hooks <agent> install --yes` in wrappers, and `--dangerously-bypass-hook-trust` in `cmux-codex-wrapper`. |
| Cost Efficiency | neutral | Free GPL-3.0-or-later client (server/self-hosting requires commercial license under BUSL-1.1); no direct token cost. |
| Verifiability | + | Public client source, transparent threat model, runnable offline Python/Bun contract tests, and explicit `CMUX_*_HOOKS_DISABLED` / `DO_NOT_TRACK` controls — though the large monolith (`CLI/cmux.swift` >45k lines, `AppDelegate.swift` >21k lines) raises audit cost. |

## Verdict

**CONDITIONAL** — `adopt-if:` you want a native macOS Ghostty-based terminal with notification rings, embedded scriptable browser, SSH workspaces, and first-class hook integration across all 5 fleet agents (`claude`, `codex`, `agy`, `opencode`, `omp`), **and** you are comfortable with (a) setting `"app.sendAnonymousTelemetry": false` (or `DO_NOT_TRACK=1`) on launch, (b) explicitly disabling auto-installed agent hooks via `CMUX_<AGENT>_HOOKS_DISABLED=1` where unwanted, and (c) using only the GPL-3.0-or-later client (not self-hosting the BUSL-1.1 server/relay directories without commercial licensing).

Keep **`claude-squad`** (STACK) if you want lightweight, cross-terminal `tmux` + git-worktree isolation with minimal entitlements and no telemetry. Prefer **`herdr`** if you want an Electron-free, Apache-2.0 terminal multiplexer across platforms, or **`herdr-app`** if you want an Apache-2.0 cross-platform GPUI desktop client on `herdr-core`. `cmux` wins strictly on macOS-native terminal UX + breadth of built-in CLI agent hooks + embedded browser.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [cmux](https://github.com/manaflow-ai/cmux) | tool | Native macOS Ghostty-based terminal (Swift/AppKit; split GPL-3.0-or-later client + BUSL-1.1 server dirs) with vertical tabs, notification rings, embedded scriptable browser, SSH workspaces, `claude-teams`, and hooks for 19 CLI agents | Running parallel coding agents across terminal tabs lacks actionable attention notifications, embedded browser verification, and unified per-agent status hooks without Electron overhead | herdr, herdr-app, claude-squad, orca, omux |
