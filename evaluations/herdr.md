# Evaluation: herdr

**Repo:** [herdrdev/herdr](https://github.com/herdrdev/herdr)
**Stars:** 56,289 | **Last updated:** 2026-12-05 (pushed) | **License:** Apache-2.0
**Last verified:** 2026-12-23
**Dev loop stage:** Implement (Agent Orchestration)
**Layer:** Tooling
**Agents / harnesses:** Agent-agnostic (22 bundled screen-detection manifests, 5 self-reporting agents, optional session-restore integrations, and `skills/herdr/SKILL.md`)

---

## What it does

**Herdr 1 (`v0.9.5` stable, 2026-10-14; preview `2026-12-05-47171967debc`, HEAD `fc0f99a`)** is a single-binary **Rust** terminal workspace manager and agent runtime built with vendored `libghostty-vt` and `ratatui` — no Electron, no GUI wrapper. It keeps real agent terminals alive in a background server across client detaches and SSH disconnects, restores saved layouts (plus supported agent sessions via resume integrations) after reboots, and renders `idle` / `working` / `blocked` / `done` status across workspaces, tabs, and mouse- and keyboard-native split panes.

Since the stale 2026-06-22 evaluation (which read `ogulcancelik/herdr` at `NOASSERTION` license and described it as "supervision, not orchestration"), Herdr 1 has expanded materially:

- **Native Git worktrees:** `herdr worktree create/open/list/remove` creates worktree checkouts as grouped workspaces with `--branch`, `--base`, `--path`, and per-request `--trust-repository`.
- **Agent-to-agent control:** `herdr agent start/prompt/wait/read/send-keys` (plus `skills/herdr/SKILL.md`) lets agents spawn sibling panes, submit prompts with `--wait`, and block until `idle`, `done`, or `blocked` over the Unix socket / named pipe JSON API.
- **Multi-machine SSH:** `herdr machine add/status/reconnect` and `herdr --machine <label-or-id>` manage local and remote SSH hosts in one window with independent reconnects and forwarded API commands.
- **Plugins:** Unreviewed GitHub plugins (`herdr-plugin.toml`, `herdr plugin install/update`) add workflow panes, link handlers, and hooks (e.g., diff/review plugins) outside the core binary.
- **Still missing vs `claude-squad`:** No built-in diff preview or one-key GitHub PR/push flow in core — those live in third-party plugins.

## Head-to-head: `claude-squad` vs `herdr` (Herdr 1) vs Herdr 2 (`herdr-core` + `herdr-app`)

`herdrdev` now maintains **two separate, incompatible product lines**: Herdr 1 (`herdr`) and the fresh Rust rewrite **Herdr 2** ([`herdr-core`](https://github.com/herdrdev/herdr-core) + [`herdr-app`](https://github.com/herdrdev/herdr-app)). Neither Herdr 1's CLI nor its `herdr-plugin.toml` plugins carry over to Herdr 2.

| Dimension | `claude-squad` (`STACK.md`, `RUN`) | `herdr` (Herdr 1, `REVIEW`) | Herdr 2: `herdr-core` (`REVIEW`) + `herdr-app` (`RUN`) |
|-----------|------------------------------------|-----------------------------|--------------------------------------------------------|
| Role | Go Bubble Tea TUI over `tmux` + worktrees | All-in-one Rust TUI multiplexer + server + SSH | Split headless runtime (`hc`) + GPUI desktop app |
| License | **AGPL-3.0-only** | **Apache-2.0** | **Apache-2.0** |
| Stars / latest push | 7,890 / 2026-06-17 | **56,289** / 2026-12-05 (stable `v0.9.5` 2026-10-14) | 1,396 (pushed 2026-12-23) + 4,330 (pushed 2026-12-21) |
| Worktree isolation | Built-in | Built-in (`herdr worktree`) | Via `herdr-app` `worktree` mod (not in `hc`) |
| Diff preview / push | **Built-in live diff preview + one-key push** | None in core (plugins only) | Read-only `changes` mod in `herdr-app` (no comment/push) |
| Agent status detection | None (manual peek) | 22 screen manifests + 5 self-reporting + OSC 7501 | **OSC 7501 only** (zero screen guessing) |
| Agent delegation API | None | `herdr agent start/prompt/wait` + socket API | First-class parent/child tree (`hc run/send/wait`) + OpenRPC |
| Multi-machine SSH | None | Built-in (`herdr machine`, `--machine`) | SSH + opt-in `iroh` E2EE relay mesh |
| Telemetry | None | **None** (background version/manifest checks ON by default) | None in `hc`; **ON by default** in `herdr-app` (opt-out) |
| External dep | Requires `tmux` | Single Rust binary (`libghostty-vt` vendored) | `hc` binary (+ optional desktop app) |
| Active momentum | Slower (last push June 2026) | Mature `v0.9.5` + preview builds; ~18d quiet vs Herdr 2 | Fastest active development (pushed Dec 21–23, 2026) |

### Recommendation for `STACK.md`

**Do not replace `claude-squad` in `STACK.md` yet — keep `claude-squad` as Tier 1 (`RUN`) until a hands-on TTY run settles the Herdr 1 vs Herdr 2 choice.** Why:

1. **Evidence gap:** `claude-squad` is `RUN` in this repo (installed and exercised non-interactively); `herdr` is `REVIEW` here because `cargo` is unavailable and no live TTY multiplexer run was performed. Promoting a `REVIEW` tool into Tier 1 would weaken `STACK.md`'s evidence bar.
2. **Active v1 → v2 transition risk:** `herdr`'s last stable tag was `v0.9.5` (2026-10-14) and latest push was 2026-12-05, while `herdr-core` (2026-12-23) and `herdr-app` (2026-12-21) are shipping rapid releases as a fresh, **breaking** rewrite (`hc` instead of `herdr`; OSC 7501 instead of screen scraping; QuickJS mods instead of `herdr-plugin.toml`). Replacing `claude-squad` with Herdr 1 today risks a double migration if `herdr` enters maintenance mode behind Herdr 2.
3. **Feature parity is nearly complete, minus diff/push:** On **license (Apache-2.0 vs AGPL-3.0-only)**, **adoption (★56,289 vs ★7,890)**, **worktrees**, **agent status**, **SSH**, and **zero `tmux` dependency**, Herdr 1 clearly beats `claude-squad`. The only built-in `claude-squad` workflow Herdr 1 lacks out of the box is the live diff preview + one-key GitHub push flow (plugins or `git` CLI fill that gap).
4. **Recommended decision rule:**
   - **If you want a terminal-only replacement now:** run a real TTY smoke test of Herdr 1 (`v0.9.5`) with 3+ parallel `herdr worktree` agent panes, disable `[update] manifest_check = false` if you don't want hot-reloaded remote TOML rules, and swap `claude-squad` → `herdr` in `STACK.md` once it reaches `RUN`.
   - **If you are willing to move straight to Herdr 2:** keep `claude-squad` temporarily, skip investing in Herdr 1 plugins, and target `herdr-core` (`hc`) + `herdr-app` (with `"telemetry": false` / `DO_NOT_TRACK=1`) as the eventual Apache-2.0 replacement once `herdr-core` matures and passes a hands-on `RUN` pass.

## How we tested it

**Evidence:** REVIEW

**Source-grounded Safety Gate code audit + offline script syntax and Python unit tests — not built, not installed, and not run hands-on (`cargo` is not installed on this host; the `herdr` binary was not executed and real `~/.herdr` / `~/.claude` were never touched).** Audited `README.md`, `Cargo.toml`, `LICENSE`, `CHANGELOG.md`, `AGENTS.md`, `distribution/install.sh`, `distribution/latest.json`, `distribution/preview.json`, `distribution/agent-detection/index.toml`, `src/update.rs`, `src/detect/manifest_update.rs`, `src/config/model.rs`, `src/server/socket_paths.rs`, `src/api/server.rs`, `src/ipc.rs`, `src/cli/plugin.rs`, `src/product_announcements.rs`, `src/worktree.rs`, `skills/herdr/SKILL.md`, and docs (`agents.mdx`, `cli-reference.mdx`, `plugins.mdx`, `marketplace.mdx`).

```text
HOME=/tmp/eval-drain/home-herdr sh -n distribution/install.sh                                          # exit 0
HOME=/tmp/eval-drain/home-herdr python3 -m py_compile scripts/agent_detection_manifest_check.py \
  scripts/config_reference_check.py scripts/release.py                                                 # exit 0
HOME=/tmp/eval-drain/home-herdr python3 -m unittest discover -s scripts -p 'test_unix_installer.py'    # Ran 5 tests in 2.258s — OK
python3 -m unittest discover -s scripts -t . -p 'test_agent_detection_manifest_check.py'               # Ran 13 tests in 0.012s — OK
python3 -m unittest discover -s scripts -t . -p 'test_ui_hot_path_architecture.py'                     # Ran 6 tests in 0.436s — OK
(cd /tmp/eval-drain/herdr && HOME=/tmp/eval-drain/home-herdr python3 -m unittest \
  scripts.test_config_reference_check scripts.test_changelog)                                            # Ran 47 tests in 0.024s — OK
```

Total verified offline checks: **71/71 Python unit tests passed** across 5 non-`cargo` test modules (a broad discovery sweep of all `scripts/test_*.py` ran 156 tests with 29 `FileNotFoundError: 'cargo'` errors and 1 path-relative failure when invoked outside repo root, which passed when run from repo root above).

**Not exercised (disclosed):** Did not compile or execute the Rust `herdr` binary, did not drive the interactive TUI or mouse/pane UX, did not test `herdr worktree` / `herdr machine` SSH flows, and did not test live agent detection against running agents.

## Safety Gate code audit

**Safety Gate verdict: `PASS WITH CAVEATS`** — Apache-2.0 source, zero usage telemetry, owner-only Unix sockets, and delegated OpenSSH auth; caveats center on default-on background manifest/version checks, unattested installer/update manifests, and unsandboxed plugins.

- **Installer (`distribution/install.sh`):** Downloads `https://herdr.dev/latest.json` via `curl`, extracts the platform asset URL and a 64-hex SHA-256 checksum, and verifies the checksum with `sha256sum`/`shasum`/`openssl` before installing to `$HOME/.local/bin` (override `HERDR_INSTALL_DIR`). **Caveat:** Manifest and checksum share the same HTTPS origin (`herdr.dev`) with no independent signature (GPG/Sigstore) and no macOS `codesign` verification in `install.sh` (unlike `herdr-core`'s installer, which checks Apple Developer ID `codesign` on non-root macOS installs).
- **Update checks (`src/update.rs`, `src/detect/manifest_update.rs`, `src/config/model.rs`):**
  - **Two background network checks are ON by default:** `[update] version_check = true` (fetches `herdr.dev/latest.json`, `preview.json` on preview channel, or `formulae.brew.sh/api/formula/herdr.json` for Homebrew installs) and `[update] manifest_check = true` (fetches `herdr.dev/agent-detection/index.toml` plus per-agent TOML rules, capped at `256 KiB` via `--max-filesize`).
  - Binary update checks only notify and save release notes — they do **not** self-replace the binary without manual `herdr update`. On the stable channel, `release_info_from_manifest` requires a SHA-256 checksum; on the preview manifest, `asset.sha256` is typed `Option<String>`.
  - **Caveat:** Remote agent-detection manifests are **auto-applied and hot-reloaded** into the running server without restart (guarded against schema mismatch, path traversal, version downgrade, and same-version content mutation, but unauthenticated beyond HTTPS on `herdr.dev`). Disable both with `[update] version_check = false` and `manifest_check = false`.
  - `latest.json` can also carry an optional `announcement` payload (`src/product_announcements.rs`), stored locally (`docs/next/product-announcement.json` is currently `null`).
- **Socket permissions (`src/api/server.rs`, `src/server/socket_paths.rs`, `src/ipc.rs`, `src/server/handoff.rs`):** On Unix, API, client, and handoff sockets are explicitly restricted to mode `0o600` (owner read/write only) inside `0o700` directories. On Windows (v0.9.4+), elevated servers reject unelevated clients by default unless `[server] allow_unelevated_clients = true` or `--allow-unelevated-clients`; SDDL descriptors protect named pipes. Like `herdr-core`, this is a single-account trust model — any process under your user can drive the full CLI/socket API.
- **Telemetry:** **None found** across `src/` and `distribution/` (in contrast to `herdr-app`, which enables daily usage telemetry by default in release builds).
- **Credential reads:** **None found.** SSH credentials and key material remain owned by OpenSSH (`src/cli/machine.rs:25`), embedded passwords in SSH targets are rejected (`src/client/endpoint/catalog.rs:67`), and v0.9.2 strips inherited terminal/Claude session IDs from new panes.
- **Plugin trust model (`src/cli/plugin.rs`, `docs/next/website/src/content/docs/plugins.mdx`):** `herdr plugin install` clones unreviewed public repos tagged `herdr-plugin`, previews source/commands interactively before confirmation (unless `--yes`), verifies `herdr-plugin.toml` did not mutate during `[[build]]`, and then runs build and runtime commands **unsandboxed** as your user with full CLI/socket access. Treat third-party plugins like shell scripts.

## Agent / harness compatibility

| Agent / harness | Status | Notes |
|-----------------|--------|-------|
| claude | Compatible | Bundled `claude.toml` manifest + optional `claude` session-restore integration; hooks ignore Cursor's Claude-compatible events; `skills/herdr/SKILL.md` control skill. |
| codex | Compatible | Bundled `codex.toml` manifest + `codex` integration (v0.9.5 removed Codex turn hooks in favor of screen detection to avoid timeout warnings). |
| agy | Compatible | Bundled `antigravity.toml` manifest + `antigravity-cli` integration; counts as `idle` at prompt even while background tasks/subagents run. |
| opencode | Compatible | Bundled `opencode.toml` manifest + `opencode` integration (also self-reports state; V1 & V2 supported). |
| omp | Compatible | Optional `omp` integration required for state reporting; Windows npm launches supported. |
| Other agents | Compatible | 18 additional bundled manifests (amp, cline, copilot, cursor, devin, droid, gemini, grok, hermes, kilo, kimi, kiro, letta, maki, muse, pi, qodercli, qwen) plus 5 self-reporting agents (Command Code, Crush, Kiro CLI, Muse Code, Prime Agent) and arbitrary shell panes. |

## What worked

- **Apache-2.0 license and massive adoption resolve the old blocker:** Earlier eval assumed `NOASSERTION` at 6.4K stars; live source confirms `Apache-2.0` at ★56,289 with a clean, single-binary Rust + `libghostty-vt` architecture and zero `tmux` dependency.
- **No longer just passive supervision:** Native `herdr worktree`, multi-machine SSH (`--machine`), session restore, `agent start/prompt/wait` API, and `skills/herdr/SKILL.md` cover (and exceed) `claude-squad`'s orchestration primitives.
- **Strong privacy & Unix socket hygiene:** Zero telemetry, delegated OpenSSH credentials, `0o600` sockets / `0o700` dirs, Windows elevated-client isolation, and scrubbed inherited agent session env vars.
- **Thorough test & installer hygiene verified offline:** All 71 non-`cargo` Python unit tests (installer, manifest validation, UI hot-path architecture, config reference, changelog) passed cleanly in isolated `HOME`.

## What didn't work or surprised us

- **Could not build/run the Rust binary here** (`cargo` unavailable), so TUI ergonomics, real-fleet scaling, and `herdr worktree` UX remain unverified hands-on.
- **No built-in diff preview or one-key push flow** — `claude-squad`'s cleanest review convenience requires installing an unreviewed plugin or using `git` directly.
- **Default-on background manifest auto-updates:** `[update] manifest_check = true` silently fetches and hot-reloads TOML detection rules from `herdr.dev` without restart (disabling is a one-line config change).
- **Herdr 1 vs Herdr 2 fork in the road:** Maintainer's active rewrite (`herdr-core` + `herdr-app`) breaks CLI and plugin compatibility with Herdr 1, making right now a careful moment for team standardization.
- **Unattested installer/update manifests** (HTTPS-only trust, no GPG/Sigstore or `install.sh` `codesign` check) and **unsandboxed plugins**.

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | + (untested live) | Strict AND/OR bottom-buffer manifests, `agent prompt --wait` activity gate, atomic session saves, and 71/71 offline Python checks; live TUI/binary not run. |
| Speed | + (unbenchmarked) | Single Rust binary with vendored `libghostty-vt`, delta-encoded remote scrolling, and `agent wait` event blocking instead of polling. |
| Maintainability | mixed | Clean Rust architecture and Apache-2.0 source, but Herdr 1 (`v0.9.5`, last push 2026-12-05) now sits beside a breaking Herdr 2 rewrite (`herdr-core`, pushed 2026-12-23). |
| Safety | mixed | Zero telemetry, `0o600` Unix sockets, OpenSSH-owned keys, and no credential reads; caveats: default-on `version_check` + hot-reloaded `manifest_check`, unattested manifest checksums, preview `sha256` optional in type, and unsandboxed plugins. |
| Cost Efficiency | neutral | Free Apache-2.0 binary; `agent wait` avoids polling turns (unmeasured). |
| Verifiability | + | Public Apache-2.0 source, JSON API schema (`docs/next/api/herdr-api.schema.json`), `herdr agent explain`, and runnable offline script test suites. |

## Verdict

**CONDITIONAL** — `adopt-if:` you want an Apache-2.0, Electron-free, `tmux`-free Rust terminal multiplexer with built-in Git worktrees, agent status (`idle`/`working`/`blocked`), and multi-machine SSH today — after running a hands-on TTY smoke test (and setting `[update] manifest_check = false` if you do not want auto-reloaded remote rules). Against `claude-squad` (`AGPL-3.0-only`, `RUN` in `STACK.md`), Herdr 1 is the stronger codebase and license, but **keep `claude-squad` in `STACK.md` for now** until either (a) Herdr 1 passes a live `RUN` pass with acceptable diff/review workflow, or (b) Herdr 2 (`herdr-core` + `herdr-app`, with `"telemetry": false`) reaches v1/stable so you skip a v1→v2 migration.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [herdr](https://github.com/herdrdev/herdr) | tool | Single-binary Rust terminal workspace manager & agent runtime (Herdr 1, Apache-2.0) — workspaces/tabs/panes, `herdr worktree`, 22 agent manifests, agent CLI/socket API, and SSH remote machines; no Electron or `tmux` | Supervising and coordinating many coding agents across repos and SSH hosts in real terminals without Electron wrappers, `tmux` fragility, or AGPL-3.0 licensing | claude-squad, herdr-core, herdr-app, dmux, rmux, orca, agent-of-empires |
