# Evaluation: agent-desktop

**Repo:** [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop)
**Stars:** 29,491 | **Last updated:** 2026-12-23 (pushed) | **License:** Apache-2.0
**Last verified:** 2026-12-23
**Dev loop stage:** Verify
**Layer:** Tooling
**Agents / harnesses:** agnostic

---

## What it does

Cross-platform computer-use CLI, stdio MCP server (`agent-desktop mcp`), and C library (`libagent_desktop_ffi`) that lets AI agents inspect and operate native desktop applications on macOS, Windows, and Linux through OS accessibility trees — **no embedded model, no screenshots or pixel matching required for the core loop**.

Mechanically, the Rust workspace (`Cargo.toml`, v`1.4.1`, commit `433a9ca`, edition `2024`, MSRV `1.89`) separates `agent-desktop-core` and the `agent-desktop` CLI/MCP binary from compile-time-selected platform adapters (`crates/macos` via AX API, `crates/windows` via UI Automation, `crates/linux` via AT-SPI) plus `crates/ffi` (`cdylib`/`rlib`). It exposes 61 command names (57 operational; `key-down`, `key-up`, `mouse-down`, `mouse-up` refuse to run until a daemon exists to release held inputs). Each command emits a single JSON envelope (`version: "2.7"`, `ok`, `command`, `data`/`error`) with snapshot-scoped refs (`@s8f3k2p9:e8`) so stale UI state returns `STALE_REF` or `AMBIGUOUS_TARGET` rather than clicking stale coordinates. Actions default to **headless** (accessibility API calls without moving the pointer or stealing focus); physical/foreground input requires `--headed`. It also ships version-matched agent skills (`skills/agent-desktop*`, callable via `agent-desktop skills get desktop|platform`), session tracing with key-based redaction, multi-agent cursor overlays, and an optional macOS Virtualization.framework sandbox provider (`providers/macos/`).

## How we tested it

**Evidence:** REVIEW

**Source-grounded review + offline packaging/policy/JS tests — binary not built or executed.** `cargo`/`rustc` are not installed on this host, and no prebuilt `agent-desktop` binary was downloaded or run. We deliberately did **not** trigger macOS Accessibility/Screen Recording/Automation prompts or control the real desktop. All security, architecture, and comparison findings come from inspecting `/tmp/eval-sandbox/agent-desktop` (commit `433a9ca`, v`1.4.1`, pushed `2026-12-23`) and running offline non-Cargo checks (`node v22.22.3`, `python3 3.14.6`):

- `node --test tests/npm/*.test.js tests/docs/*.test.js tests/release/*.test.js src/visual_debug/viewer_filter.test.js` → **`180 tests: 178 passed, 1 skipped (GNU tar on Linux), 1 failed under parallel load`** (`tests/npm/launcher-signals.test.js:84:3` `SIGHUP` assertion `native fixture started`).
- Isolated re-run: `node --test tests/npm/launcher-signals.test.js` → **`8/8 passed in 2.69s`** (parallel-load startup-wait flake, not a deterministic signal bug).
- `node scripts/check-npm-package.js` → **`OK: npm package contains 5 files, 28271 bytes unpacked`**
- `node scripts/check-docs-changelog.js` → **`workspace version is unchanged at 1.4.1, skipping`**
- `python3 scripts/check_ci_hygiene.py` → **`OK: CI hygiene checks passed across 7 workflow(s)`**
- `python3 -I scripts/check_rust_source.py` → **`OK: Rust source rules passed (<= 400 lines, doc comments only, stale_ref 3/3)`**
- `python3 -I scripts/check_policy_separation.py .` → **`policy separation check passed`**
- `python3 -I scripts/check_agent_docs.py` → **`agent docs check self-test passed` / `agent docs check passed`**
- `bash scripts/check-wayland-backend-features-selftest.sh` → **`OK: the Wayland backend feature gate fails each system feature and passes a clean tree`**
- Not runnable offline/on macOS: `scripts/check-release-consistency.sh` and `scripts/check_architecture.py` (require `cargo`); `scripts/check-elf-glibc-floor-selftest.sh` (requires Linux glibc 2.39+).

Note: these checks validate npm packaging, installer checksum/archive guards, signal forwarding, release notes logic, CI hygiene, Rust source lint rules, policy separation, and agent-doc consistency — they do **not** exercise the compiled desktop adapter, AX/UIA/AT-SPI calls, or MCP stdio server, so `Evidence` stays **`REVIEW`**.

### Safety Gate audit (source-grounded)

| Area | Finding | Risk / Posture |
|---|---|---|
| **License & dependencies** | `Apache-2.0` across workspace. `deny.toml` enforces `unknown-registry = "deny"`, `unknown-git = "deny"`, `yanked = "deny"`, permissive license allowlist, and only 4 documented unmaintained advisories (`RUSTSEC-2026-0370/0371/0372` on transitive `zbus 5.19`; `RUSTSEC-2026-0543` on `chrono` via Windows `uiautomation 0.25.1`). Zero HTTP client, analytics, or LLM SDK dependencies in `Cargo.toml` or any platform crate. | Low |
| **Install scripts & supply chain** | `npm/scripts/postinstall.js` (skipped with `AGENT_DESKTOP_SKIP_DOWNLOAD=1`) fetches platform tarball + `checksums.txt` from `vercel-labs/agent-desktop` GitHub Releases via `curl`, verifies SHA-256 fail-closed, validates exact archive member list (`validateArchive`) before/after extraction, checks regular files (rejects symlinks), writes a `.sha256` sidecar to detect tampering, and hardlinks the native binary over the Node launcher. `npm/bin/agent-desktop` forwards `SIGHUP`/`SIGINT`/`SIGQUIT`/`SIGTERM` cleanly when acting as fallback launcher. `.github/workflows/release.yml` publishes `checksums.txt` **and** keyless Sigstore provenance via `actions/attest-build-provenance@v4.2.2` (SHA-pinned). `.github/workflows/supply-chain.yml` runs SHA-pinned actions, `cargo-deny --locked`, SHA-256-verified `gitleaks` full-history scan, and `zizmor`. Note: npm/Homebrew registry listings documented by upstream were **not** queried offline. | Low (strongest release/install hygiene in this catalog category) |
| **OS permissions (macOS/Win/Linux)** | macOS (`crates/macos/src/system/permissions/mod.rs`) separates read-only preflights (`AXIsProcessTrusted`, `CGPreflightScreenCaptureAccess`, `AEDeterminePermissionToAutomateTarget(..., 0)` for `com.apple.systemevents`) from prompting calls (`kAXTrustedCheckOptionPrompt`, `CGRequestScreenCaptureAccess`, `ask_user_if_needed=1`), routed through an isolated helper. Physical input uses `CGEventPost`/`CGEventPostToPid`; screenshots invoke `/usr/sbin/screencapture` into a capped temp PNG (`64 MiB`, `100M px`); clipboard uses `NSPasteboard` (plus `agent-desktop-macos-helper`). Linux checks `socket_peercred` and blocks input when pending portal consent dialogs exist. Windows checks integrity/session levels. | Medium (inherent to OS accessibility, screen capture, clipboard, and input privileges; well-gated by design) |
| **Headless default & MCP policy** | Ref actions default to headless AX/UIA/AT-SPI calls; `src/command_policy/tool_policy.rs` classifies 12 commands (`double-click`, `triple-click`, `hover`, `drag`, `mouse-move`, `mouse-wheel`, `clipboard-set`, `clipboard-clear`, `focus-window`, `dismiss-notification`, `dismiss-all-notifications`, `notification-action`) as `needs_headed` — refused with `POLICY_DENIED` unless `--headed` (or MCP `--allow-headed`). `agent-desktop mcp --read-only` restricts tools to `CommandAccess::ReadOnly` (new unclassified commands default to `Mutating` fail-closed). Held-key/button primitives (`key-down`, `key-up`, `mouse-down`, `mouse-up`) refuse to run outright. | Low–Medium (well-enforced fail-closed defaults; still operates real apps when granted OS permissions) |
| **Network & telemetry** | No outbound telemetry, analytics, crash reporting, or phone-home code found in `src/` or `crates/`. Only socket usage in core/platform code is `127.0.0.1` loopback in `crates/core/src/system/cdp_endpoint.rs` (for `launch --cdp`), Unix sockets for the cursor overlay/helper, and Linux X11 socket timeouts. Only non-installer network call in the repo is `providers/macos/provider.sh` fetching Apple's macOS IPSW catalog/image from `mesu.apple.com` **only** when explicitly running `sandbox create --set ipsw=latest`. | Low |
| **Local `--cdp` exposure** | **Notable caveat:** `launch <program> --cdp [<port>]` opens an **unauthenticated** loopback Chrome DevTools port on a fresh Chromium-based process. `skills/agent-desktop/SKILL.md` explicitly warns that *any local process — including other accounts on the same machine — can control the app's web contents* until `close-app` ends it. | **Medium** (opt-in flag; avoid on shared hosts or close promptly) |
| **Credentials, clipboard & trace redaction** | `README.md` warns snapshots, clipboard reads, screenshots, and traces can hold private desktop content. `type`, `set-value`, and `clipboard-set` support `--stdin` to avoid leaking secrets in process argv (batch JSON puts text in argv and is explicitly warned against for secrets). `crates/core/src/trace/trace_sanitize.rs` recursively redacts sensitive keys (`password`, `passwd`, `secret`, `token`, `api_key`, `private_key`, `authorization`, `cookie`, `credential`, `jwt`, `bearer`, `text`, `value`, `title`, `url`, `dom`, `body`, etc.) before writing trace files or invoking FFI log callbacks; trace directories refuse symlinks. Linux/macOS password-role tests confirm password fields avoid value reads/echoes. | Low–Medium (strong hygiene, though screenshots and later snapshots still capture visible screen content) |
| **Sandbox VM isolation** | `providers/macos/` uses Apple `Virtualization.framework` (`com.apple.security.virtualization` entitlement only) with guest agent key approval (`agent_key`) required before host commands reach the guest. | Low (explicit approval boundary) |

## Test design

- **Task/corpus:** Source-grounded audit of `/tmp/eval-sandbox/agent-desktop` (commit `433a9ca`, v`1.4.1`) + offline Node/Python/shell test and policy scripts.
- **Baseline:** Existing catalog peers: [`agent-browser`](agent-browser.md) (`CONDITIONAL`, `RUN`), [`playwright-mcp`](playwright-mcp.md) (`ADOPT`, `RUN`), [`cua`](cua.md) (`discovery-log`, `REVIEW`), [`ui-tars-desktop`](ui-tars-desktop.md) (`discovery-log`, `REVIEW`, archived), [`desktopcommandermcp`](desktopcommandermcp.md) (`SKIP`, `REVIEW`).
- **Harness(es) tested:** None (Rust binary unavailable; `cargo` absent; macOS Accessibility permissions deliberately not triggered).
- **Metric:** Qualitative security/architecture review + offline test/check pass counts (`178/180` parallel, `1` skip, `1` startup-wait flake passing `8/8` isolated; `7/7` offline Node/Python/shell policy scripts passing).
- **Reproduce (offline checks only — does NOT run the desktop binary):**
  ```sh
  cd /tmp/eval-sandbox/agent-desktop
  node --test tests/npm/*.test.js tests/docs/*.test.js tests/release/*.test.js src/visual_debug/viewer_filter.test.js
  node scripts/check-npm-package.js
  node scripts/check-docs-changelog.js
  python3 scripts/check_ci_hygiene.py
  python3 -I scripts/check_rust_source.py
  python3 -I scripts/check_policy_separation.py .
  python3 -I scripts/check_agent_docs.py
  bash scripts/check-wayland-backend-features-selftest.sh
  ```
  Upstream documents prebuilt archives via GitHub Releases (with `checksums.txt` and `gh attestation verify <file> --repo vercel-labs/agent-desktop`), package-manager installs (unverified offline), and source builds with Rust `>= 1.89` (`cargo test -p agent-desktop-core -p agent-desktop-macos -p agent-desktop -p agent-desktop-ffi` on macOS). No unverified registry install commands are recommended here.

## Overlap with catalog peers

| Peer | Stage / Status | How `agent-desktop` compares |
|---|---|---|
| [`agent-browser`](agent-browser.md) (sibling `vercel-labs` repo) | Verify / `CONDITIONAL` (`RUN`) | Same vendor and design philosophy (snapshot refs, JSON envelope, zero embedded model; docs share `agent-browser.dev`). Complementary target: `agent-browser` drives web/DOM (and Electron via Chrome); `agent-desktop` drives native OS apps via AX/UIA/AT-SPI. |
| [`playwright-mcp`](playwright-mcp.md) | Verify / `ADOPT` (`RUN`) | Browser-only MCP server over Playwright (YAML a11y snapshots). No native OS desktop reach; keep for web testing. |
| [`cua`](cua.md) | Implement / `discovery-log` (`REVIEW`) | Closest conceptual peer: `cua` also offers background-capable native drivers + CLI/MCP + macOS VMs (Lume), plus training/eval infrastructure (`Cua Bench`) and agent SDKs. `agent-desktop` is a leaner, pure-Rust, zero-model automation primitive with strict headless/read-only policy gates, snapshot-scoped refs, C FFI, and Sigstore-attested releases — no training/benchmark suite. |
| [`ui-tars-desktop`](ui-tars-desktop.md) | Implement / `discovery-log` (`REVIEW`, archived 2026-10) | Opposite paradigm: vision-model/pixel GUI agent (now archived read-only). `agent-desktop` avoids vision tokens and model lock-in via OS accessibility trees. |
| [`ui-harness`](ui-harness.md) / [`nuphus-mcp`](nuphus-mcp.md) / `open-computeruse` / `lcu` / `typesafe-computer-use` / `icode-dive` | Verify/Implement/MCP / `discovery-log` (`SOURCE-ONLY`) | Smaller or single-platform/specialized desktop-control tools (Go Chrome+macOS MCP, general desktop MCP, Windows-only MCP, Codex-decoupled wrapper, OCR+Jev classifier, voice-first harness). `agent-desktop` covers all three OSes in one typed Rust core with much stronger release/security engineering. |
| [`desktopcommandermcp`](desktopcommandermcp.md) | MCP Servers / `SKIP` (`REVIEW`) | Despite the name, it provides terminal + filesystem control, not GUI accessibility automation. No real overlap. |
| [`agent-desktop-fleet`](agent-desktop-fleet.md) | Review / `discovery-log` (`SOURCE-ONLY`) | Name collision only: runs sandboxed Linux desktop microVMs via MCP (complementary isolation layer). |

## What worked

- **Best-in-class security and policy discipline for a computer-use tool.** Headless by default, fail-closed `CommandAccess` (`Mutating` unless allowlisted), `--read-only` MCP mode, explicit `needs_headed` refusals, symlink-refusing trace files, thorough key-token trace redaction (`trace_sanitize.rs`), `--stdin` secret handling, isolated permission helper, and zero outbound telemetry.
- **Serious release and supply-chain engineering.** SHA-pinned GitHub Actions, keyless Sigstore build provenance (`actions/attest-build-provenance`), fail-closed SHA-256 verification and strict archive-member validation in `postinstall.js`, `cargo-deny` lockdown, and full-history `gitleaks` + `zizmor` CI checks.
- **Clean snapshot-scoped ref model.** Refs bind to their snapshot (`@s8f3k2p9:e8`), preventing silent clicks on shifted UI; `complete: false` / `truncated` signals incomplete reads explicitly; `disposition.retry` gates safe retries.
- **Offline verification suite is mostly clean and well-built.** `178/180` Node tests passed on first run (1 Linux-only skip, 1 parallel-load flake that passed `8/8` isolated), plus `7/7` offline packaging, CI hygiene, Rust source lint, policy separation, agent-doc, and Wayland feature-gate scripts.

## What didn't work or surprised us

- **Not runnable hands-on on this host.** `cargo` is absent and no prebuilt binary was run, so real-world macOS AX tree fidelity, latency, Electron/Chromium app coverage, and MCP stdio ergonomics remain **unverified** (unlike `agent-browser`, where a `RUN` eval caught a surprising 5 s pointer-action stall and broken screenshots).
- **High-privilege threat model remains inherent.** Accessibility + Screen Recording + Automation + clipboard access is sensitive; `--headed`, `close-app --force`, and screenshots can cause real side effects or capture secrets. The opt-in `launch --cdp` flag exposes an **unauthenticated** loopback DevTools port readable by any local process/account until closed.
- **Partial feature maturity documented honestly.** Four held-input commands (`key-down`, `key-up`, `mouse-down`, `mouse-up`) intentionally refuse to run until a daemon exists; `focus-window` and several window/scroll actions require `--headed`; Linux Wayland cursor overlay is unsupported; and the macOS VM sandbox requires Apple Silicon + macOS 13+ + manual automatic-login setup.
- **Minor test timing flake under parallel load.** `tests/npm/launcher-signals.test.js` `SIGHUP` test timed out waiting for its fixture marker during the 180-test parallel run (`4.4s`), then passed `8/8` in `2.69s` isolated.
- **Docs live externally on `agent-browser.dev/desktop`.** While `skills/` and `CONCEPTS.md` are bundled in-repo (and verified by `check_agent_docs.py`), most command/platform reference links point to `agent-browser.dev`.

## Agent / harness compatibility

Distinguishes source/README-documented support from actual harness execution (none executed here).

| Agent / harness | Support | Integration / lock-in | Tested here? |
|-----------------|---------|-----------------------|--------------|
| Claude Code (`claude`) | native | CLI (`agent-desktop`) + stdio MCP (`agent-desktop mcp`, optional `--read-only`/`--compact`/`--allow-headed`) + bundled skill (`skills/agent-desktop*`) | no |
| Codex (`codex`) | native | CLI + stdio MCP + `AGENTS.md` / portable skill (`agent-desktop skills get desktop\|platform`) | no |
| Antigravity (`agy`) | native | CLI + stdio MCP (`desktop_<command>` tools) + portable skill | no |
| OpenCode (`opencode`) | native | CLI + stdio MCP + portable skill | no |
| OMP (`omp`) | native | CLI + stdio MCP + portable skill | no |
| Other agents | native | Any stdio MCP client, shell-capable agent, or C/Python host via `libagent_desktop_ffi` — zero harness lock-in | no |

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | + (unverified) | Snapshot-scoped refs, explicit `complete`/`truncated` flags, `STALE_REF`/`AMBIGUOUS_TARGET` guards, and echo-paced typing are strong design choices; real app behavior was not run here. |
| Speed | + (unverified) | Native Rust binary (hardlinked over Node launcher to save ~125 ms/call) and text accessibility trees avoid vision-model round trips; real action latency unmeasured. |
| Maintainability | + | Clean workspace split (core + per-OS adapters + FFI), strict `<= 400`-line Rust source rule enforced in CI, version-matched bundled skills, and zero embedded model dependencies. |
| Safety | neutral / mixed | Standout engineering controls (headless default, fail-closed `--read-only` MCP, trace redaction, Sigstore provenance, zero telemetry) offset by inherent OS accessibility/input/screen-capture privilege and unauthenticated opt-in `launch --cdp` loopback port. |
| Cost Efficiency | + (unverified) | Text accessibility trees with `--skeleton`/`--compact`/`--root` drill-down avoid image/vision tokens on every observation step; no token benchmark measured here. |
| Verifiability | + | Every command returns structured JSON with `disposition.retry`, `data.complete`, and delivery semantics; release artifacts carry SHA-256 + Sigstore provenance; `178/180` offline Node tests (+ `8/8` isolated) and `7/7` policy scripts ran locally — binary execution itself remains unverified (`REVIEW`). |

## Verdict

**CONDITIONAL** — `adopt-if: need-native-desktop-gui-automation-via-accessibility-trees` (pilot in a macOS VM sandbox or scoped test app before granting Accessibility to a primary host; keep `agent-browser` / `playwright-mcp` for web UIs).

`agent-desktop` is the best-engineered pure-accessibility computer-use primitive in this catalog: Apache-2.0, zero embedded model, zero outbound telemetry, cross-platform Rust core (macOS AX / Windows UIA / Linux AT-SPI) with CLI + stdio MCP + C FFI, strict headless and `--read-only` fail-closed policy enforcement, thorough trace redaction, and Sigstore-attested releases. It complements rather than replaces `agent-browser` (web/DOM) and `playwright-mcp` (browser MCP), and offers a far leaner alternative to `cua` when you do not need a benchmark/training stack or archived vision agents like `UI-TARS-desktop`.

It is held at **CONDITIONAL** (`REVIEW` evidence) rather than `ADOPT` for two concrete reasons: (1) we did **not** build or execute the native binary against real desktop apps — so macOS AX latency, Electron fidelity, and failure modes remain unmeasured — and (2) OS accessibility/screen-capture/input permissions carry an inherently high blast radius, compounded if `launch --cdp` (unauthenticated loopback port) or `--headed` is enabled.

**Next step to promote toward `ADOPT`:** run a verified GitHub Release binary (checking `checksums.txt` and `gh attestation verify`) inside an isolated macOS VM sandbox or against a dedicated test fixture app (not your daily desktop), measure snapshot/click/type latency and error recovery across native and Electron targets, and confirm `agent-desktop mcp --read-only` blocks mutating calls end-to-end.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [agent-desktop](https://github.com/vercel-labs/agent-desktop) | tool | Cross-platform Rust computer-use CLI, stdio MCP server, and C library (Apache-2.0, ★29.5K) operating native desktop apps on macOS/Windows/Linux via OS accessibility trees — headless by default, snapshot-scoped refs, zero embedded model | Agents can't inspect or operate native desktop GUIs without fragile screenshots, pixel matching, or vision-model lock-in | agent-browser, cua, UI-TARS-desktop, playwright-mcp, ui-harness, nuphus-mcp |
