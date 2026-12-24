# Evaluation: herdr-app

**Repo:** [herdrdev/herdr-app](https://github.com/herdrdev/herdr-app)
**Stars:** 4,330 | **Last updated:** 2026-12-21 (pushed) | **License:** Apache-2.0
**Last verified:** 2026-12-23
**Dev loop stage:** Implement
**Layer:** Tooling (native GPUI desktop client for `herdr-core`)
**Agents / harnesses:** Agent-agnostic via `herdr-core` (OSC 7501 status + `herdr-app --skill`); ships 24 built-in JS mods

---

## What it does

**Herdr 2's official native desktop app (`v0.1.21`, HEAD `3178841`, 2026-12-21)** — a cross-platform (macOS Apple Silicon, Linux Vulkan, Windows x64) GPUI client built on top of [`herdr-core`](https://github.com/herdrdev/herdr-core) (`hc`). Organizes `hc` terminals into **spaces** (per machine/repo), **tabs**, and **split panes**, with an agents sidebar (Working/Blocked/Done/Idle), peek view for worker agents, remote SSH + WSL machine support, command palette, and hot-reloading **layouts + QuickJS mods** (`defaults/mods/` ships 24 mods including `agents`, `changes`, `files`, `worktree`, `spaces`, `tabs`, `peek`).

### How it relates to `herdr` and `herdr-gpui`

| Repo | Maintainer | Architecture | Scope & Status |
|------|------------|--------------|----------------|
| `herdr` (`herdrdev/herdr`) | Can (`ogulcancelik`) | Herdr 1 terminal multiplexer (no GUI) | Original TUI/terminal multiplexer (Apache-2.0, ★24.4K) |
| `herdr-app` (`herdrdev/herdr-app`) | Can (`ogulcancelik`) | **Herdr 2** official GPUI desktop client on `herdr-core` (`hc`) | Cross-platform (macOS/Linux/Windows), QuickJS mod engine, 24 shipped mods, active (★4,330, pushed 2026-12-21) |
| `herdr-gpui` (`sheprd-labs/sheprd`) | Third-party (`sheprd-labs`) | Native **macOS** GPUI client for the **Herdr 1** daemon | Companion GUI for Herdr 1 (`SOURCE-ONLY`, ★109, pushed 2026-09-23) |

Notably, `herdr-app`'s built-in `changes` mod (`defaults/mods/changes/main.js`, 19 KB) is a **read-only diff preview**, not a full review/comment-send tool like `herdr-reviewr`.

## How we tested it

**Evidence:** RUN

**Static Safety Gate code audit + isolated JS/Python unit test execution (`HOME`/`XDG_*` pointed at `/tmp/eval-sandbox/home-herdr-app`).** Did **not** build/launch the Rust GPUI desktop binary (`cargo` not installed), did **not** invoke the host's installed `/Applications/Herdr.app` or `/Users/mbutler/.local/bin/herdr-app`, and did **not** touch `~/.config/herdr-app`.

```text
sh -n distribution/install.sh                                          # exit 0
HOME=$ISO bun test scripts/*.test.ts (13 test files from package.json) # 223 pass, 1 fail (missing `typescript` devDep in api-lock.test.ts), 2,132 expect() calls, 2.69s
HOME=$ISO python3 -m unittest discover -s scripts -p 'test_*.py'       # 14 pass, 1 skip, 1 fail (test_installer_marks_plain_release_downloads_for_the_counter saw existing /Applications/Herdr.app -> ?src=reinstall)
```

## Safety Gate code audit

**Safety Gate verdict: `PASS WITH CAVEATS`** — honest, explicit security & privacy docs (`docs/security.md`), with three concrete trust items worth checking before installing:

1. **Usage telemetry is ON by default in release builds** (`src/settings.rs:504`, `src/telemetry.rs:28`). Sends a daily report with a random install ID to `https://telemetry.herdr.dev/v1/report` (bucketed counts, OS/arch, versions, known agent names, built-in layout names, mod counts, command names; explicitly **no** terminal text, prompts, paths, or custom mod names). Opt out via Settings → Privacy, `"telemetry": false` in `settings.json` (also wipes ID/queue), or `DO_NOT_TRACK=1` / `HERDR_TELEMETRY=0`. Feedback (`https://telemetry.herdr.dev/v1/feedback`) is user-reviewed, not silent.
2. **Mods are unsandboxed trusted JS** (`docs/security.md`). QuickJS mods run with full user access — can execute arbitrary local or remote SSH programs and fetch URLs with no permission prompts. File API write-limiting to app home is not a security boundary because mods can shell out.
3. **Install & auto-update chain:** `distribution/install.sh` (and `install.ps1`) checks SHA-256 against `releases.herdr.dev` (unattested manifest), preserves Apple Developer ID signatures on signed macOS bundles (ad-hoc signs unsigned dev builds and injects `LSEnvironment:PATH`), and **auto-runs `curl -fsSL https://releases.herdr.dev/core/install.sh | sh`** if `herdr-core` is missing. In-app auto-updater defaults to hourly checks; disable with `HERDR_APP_NO_UPDATE=1` or `"updates": "off"` in `settings.json` (GUI launches don't inherit env vars).
- **Local control socket:** Exposes a socket inside `~/.config/herdr-app` (or `$HERDR_APP_HOME`) allowing agents to inspect/drive the window via `herdr-app --skill`. No encryption on app home data.

## Agent / harness compatibility

| Agent / harness | Status | Notes |
|-----------------|--------|-------|
| claude | Compatible | Runs via `herdr-core`; tab auto-titles follow renamed Claude Code sessions (CHANGELOG v0.1.x); status via OSC 7501. |
| codex | Compatible | Bundled icon + runs via `herdr-core`; OSC 7501 status; drives window via `herdr-app --skill`. |
| agy | Compatible | Bundled `antigravity.svg` icon + runs via `herdr-core`; OSC 7501 status. |
| opencode | Compatible | Runs via `herdr-core`; full-screen rendering fixes noted in v0.1.20 changelog. |
| omp | Compatible | Tab auto-title explicitly supports renamed `omp` sessions (CHANGELOG). |
| Other agents | Compatible | Any CLI/TUI agent running under `herdr-core`; 24+ shipped SVG icons and vendor-neutral mod API. |

## What worked

- **Strong automated JS/Python test coverage:** 223/224 `bun test` cases (2,132 assertions in 2.69s) passed cleanly in isolation, covering `changes`, `files`, `worktree`, `spaces`, `tabs`, `agents`, `machine-add`, `picker`, `palette`, `settings`, and `mod-storage` logic; 14/16 Python distribution/bench tests passed (the 1 failure was purely `/Applications/Herdr.app` already existing on this host).
- **Official cross-platform successor to `herdr-gpui`'s niche:** Replaces the need for a third-party macOS-only GPUI wrapper if moving to Herdr 2 (`herdr-core`), adding Linux Vulkan + Windows x64/WSL support and a locked TypeScript mod API (`api/released/`).
- **Clean separation from `herdr-core`:** Closing or updating the window leaves all terminals running in `hc`; remote SSH machines share live layout documents cleanly.
- **Transparent privacy/update controls:** Every telemetry field, env override (`DO_NOT_TRACK=1`, `HERDR_APP_NO_UPDATE=1`), and mod trust boundary is explicitly documented.

## What didn't work or surprised us

- **Telemetry defaults ON in release builds** — opt-out, not opt-in, though payload is well-scoped (no content/paths) and clean to disable.
- **Not a drop-in GUI for Herdr 1:** Targets `herdr-core` (`hc`), not `herdrdev/herdr` (unlike `herdr-gpui`), so Herdr 1 plugins (`herdr-reviewr`, `herdr-hunk-diff`, `herdr-kanso`, `herdr-over9k`) do not carry over directly.
- **`changes` mod lacks inline comment/send-back:** Unlike `herdr-reviewr` and `herdr-hunk-diff`, the built-in `changes` panel is a read-only diff preview.
- **Rust GPUI binary not built/run here** (`cargo` unavailable); `bun test` lacked `typescript` devDep (offline) for `api-lock.test.ts`.
- **Host note:** `/Applications/Herdr.app` and `~/.local/bin/herdr-app` are already present on this machine (untouched during eval).

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | + | 223/224 `bun test` pass (2,132 assertions) + 14/16 Python tests pass in isolated HOME; GUI binary itself not executed. |
| Speed | + (unbenchmarked) | Native GPUI + QuickJS JIT (patched vendored runtime for ~40% main-thread win noted in `Cargo.toml`); dedicated `scripts/bench.py` harness. |
| Maintainability | + | Official first-party Herdr 2 client, locked `api/released/` `.d.ts` contract, hot-reload mods/layouts, Apache-2.0, ★4,330. |
| Safety | mixed | Clear `docs/security.md` + signed macOS release path; caveats: **default-on telemetry** in releases, **unsandboxed JS mods**, unattested update manifests, and chained `curl \| sh` install of `herdr-core`. |
| Cost Efficiency | neutral | Free Apache-2.0 desktop app; no LLM token spend. |
| Verifiability | + | Public Apache-2.0 source, inspectable local telemetry queue, explicit opt-out & update controls, and runnable JS/Python test suites. |

## Verdict

**CONDITIONAL** — `adopt-if:` you want the official **Herdr 2** cross-platform GPUI desktop app paired with `herdr-core` (`hc`), set `"telemetry": false` (or `DO_NOT_TRACK=1`) if you prefer zero telemetry, and audit any third-party QuickJS mods like shell scripts before installing.

Sibling evaluation to `herdr` and `herdr-gpui`: `herdr-app` is Can's official Herdr 2 desktop UI (macOS/Linux/Windows + WSL) built on `herdr-core`, whereas `herdr-gpui` is a smaller third-party macOS-only client for the older Herdr 1 daemon. Because `herdr-app` is already installed on this host, decide whether to keep using it (and set `"telemetry": false` / `"updates": "off"` if desired) and pair it with a review workflow since its built-in `changes` mod is read-only.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [herdr-app](https://github.com/herdrdev/herdr-app) | tool | Herdr 2's official native GPUI desktop app (macOS/Linux/Windows, Apache-2.0) for `herdr-core` — spaces/tabs/panes, agents sidebar, remote SSH/WSL, and 24 hot-reload QuickJS mods | Managing `herdr-core` agents across repos and remote machines from CLI alone lacks a unified native GUI with status sidebar, peek view, and customizable layouts | herdr, herdr-gpui, VelaTerm, ThinkTerm |
