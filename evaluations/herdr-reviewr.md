# Evaluation: herdr-reviewr

**Repo:** [persiyanov/herdr-reviewr](https://github.com/persiyanov/herdr-reviewr)
**Stars:** 1,070 | **Last updated:** 2026-12-19 (pushed) | **License:** MIT
**Last verified:** 2026-12-23
**Dev loop stage:** Review
**Layer:** Tooling (Herdr 1 plugin / standalone Rust TUI)
**Agents / harnesses:** Agent-agnostic inside Herdr 1 (`herdr >= 0.9.3`) — verified upstream against Claude Code 2.1.287; works with any agent Herdr 1 tracks (Codex, OpenCode, Pi, etc.)

---

## What it does

A Rust TUI code-review pane (`v0.52.2`, HEAD `bb71050`, 2026-11-15) for **Herdr 1** (`herdr >= 0.9.3`) that sits beside your agent chat, shows diffs (unified or split at ≥137 cols) across four scopes (`uncommitted`, `branch`, `last turn`, `commits`), lets you attach line/range comments, and pastes them back unsubmitted into the agent's input in one shot. Also includes a full worktree file viewer, `fff`-powered fuzzy file/content search, rendered markdown (`m`), 20 themes, and a read-only PR/MR tab (GitHub via `gh`, GitLab via `glab`, Azure DevOps via `az`). Can run standalone (`herdr-reviewr ~/repo`) without Herdr, losing only `Send` and `last turn` scope.

## How we tested it

**Evidence:** REVIEW

**Static Safety Gate code audit + script syntax/compile checks — not installed, Rust binary not built or run (`cargo`/`rustc` not installed on this host).** Shallow-cloned `persiyanov/herdr-reviewr` to `/tmp/eval-sandbox/herdr-reviewr` and audited `herdr-plugin.toml`, `herdr/install.sh`, `herdr/install.ps1`, `SECURITY.md`, `Cargo.toml`, `docs/herdr-api-notes.md`, `src/herdr.rs`, `src/herdr_socket.rs`, `src/export.rs`, `src/turn.rs`, `src/browser.rs`, `src/editor.rs`, `src/proc.rs`, `src/git.rs` (baseline refs), `src/forge.rs`, `src/gitlab.rs`, and `src/azure_devops.rs`. Did **not** touch `~/.herdr`, `~/.claude`, `~/.codex`, or run `herdr plugin install`.

```text
bash -n herdr/install.sh                    # exit 0
python3 -m py_compile scripts/bench_tui.py scripts/idle_check.py scripts/smoke_edit_file.py   # exit 0
# Repo test surface (not executed; no cargo): 1,381 #[test] entries across src/ and tests/
```

### Test design — skills

- **Triggering:** Not applicable as a model-invoked skill — `herdr-reviewr` is a deterministic Herdr 1 plugin binary (`[[panes]]`, `[[actions]]`, `[[events]]` on `worktree.created`/`worktree.opened`).
- **Output A/B:** Not executed live (`cargo` absent and no Herdr 1 test harness run). A live evaluation should compare review-fix cycle latency and paste fidelity against `herdr-hunk-diff` and manual `git diff` pasting on a real multi-file agent turn across Claude Code, Codex, OpenCode, and Pi.

## Safety Gate code audit

**Safety Gate verdict: `PASS WITH CAVEATS`** — remarkably disciplined Rust codebase (`unsafe_code = "deny"` in `Cargo.toml`, only 2 platform-specific `#[allow(unsafe_code)]` sites: Windows `CreateEventW`/`SetEvent`/`WaitForMultipleObjects` in `src/wake.rs` and `CancelIoEx` in `src/herdr.rs`). Zero credential file reads, zero telemetry, zero PR/MR mutations, and zero shell interpolation for editors or URLs.

- **How comments are sent back to agents:** Completely agent-agnostic. Calls `herdr agent list` to locate candidates in the workspace (auto-targets the sole agent in the workspace or tab; otherwise opens a picker), re-checks readiness right before sending and refuses `agent_status == "blocked"` (permission prompt, which silently drops pastes), then sends a single JSON line (`pane.send_text`) over `$HERDR_SOCKET_PATH` capped at 256 KiB. Text is wrapped in bracketed-paste markers (`\x1b[200~...\x1b[201~`) with **every inner `\x1b[201~` stripped in one pass** (`pasted()` in `src/herdr.rs:930-941`) to block bracketed-paste escape injection, and sent **unsubmitted** (no Enter).
- **Forge CLIs (read-only):** Only invokes `gh api graphql` (verified zero `mutation` operations in `src/forge.rs`), `glab api` GET endpoints, and `az` GET endpoints. No writes/comments/approvals posted to PRs or MRs.
- **File / git mutations:** Never edits worktree files. Only writes:
  - Its own log file (`src/log.rs`).
  - Two private git refs inside the repo (`refs/worktree/reviewr/base-pick` and `refs/worktree/reviewr/turn-base`, `src/git.rs:1608-1609, 2056-2067`) for `branch` base selection and `last turn` baseline snapshots.
  - Install step symlinks `bin/herdr-reviewr` into `~/.local/state/herdr/plugins/persiyanov.reviewr/bin` and `~/.local/bin` (if it exists and no non-symlink file collides).
- **External binaries / shell safety:** Uses `which::which_in` on an absolute-only `PATH` (never searches cwd), prepending common host bins on Unix. Editor (`src/editor.rs`) and URL opener (`src/browser.rs`) split templates without invoking a shell; `openable_url` rejects non-`http(s)` schemes and bidi/control characters.
- **Network calls:** None during normal diff review. External traffic is only: (1) `herdr/install.sh` / `install.ps1` downloading release binaries from GitHub Releases with SHA-256 sidecar verification, and (2) user-triggered PR tab reads through `gh`/`glab`/`az`.
- **Caveats:**
  1. **Install downloads unattested binary:** `herdr/install.sh` and `install.ps1` verify SHA-256 against the same GitHub release's `.sha256` sidecar (no independent cryptographic signature / SLSA attestation). Windows build also passes `-ExecutionPolicy Bypass`.
  2. **Non-atomic readiness check:** `agent list` readiness check and `pane.send_text` are two separate calls (documented Herdr 1 limitation), so a prompt appearing in the <10 ms gap could still drop a paste.
  3. **Herdr 1 only (`min_herdr_version = "0.9.3"`):** Depends on Herdr 1's `herdr-plugin.toml`, `HERDR_SOCKET_PATH`, `session.snapshot`, and `events.subscribe`. Does **not** integrate with Herdr 2 (`herdr-core` / `herdr-app`).

## Agent / harness compatibility

| Agent / harness | Status | Notes |
|-----------------|--------|-------|
| claude | Compatible (via Herdr 1) | Primary upstream target; bracketed-paste drop-at-prompt & mid-turn behavior verified on Claude Code 2.1.287 in `docs/herdr-api-notes.md`. No Claude-specific code path. |
| codex | Compatible (via Herdr 1) | Uses Herdr 1's agent-agnostic `agent list` + `pane.send_text` socket API; no Codex-specific verification recorded in repo. |
| agy | Untested (via Herdr 1) | Works only if Herdr 1 detects the pane as an agent in `agent list`; otherwise comments must be copied (`y`) and pasted manually. |
| opencode | Compatible (via Herdr 1) | Same agent-agnostic Herdr 1 socket path; not separately tested upstream. |
| omp | Untested (via Herdr 1) | Same agent-agnostic Herdr 1 socket path; no omp-specific hooks. |
| Other agents | Standalone / via Herdr 1 | Any agent tracked by Herdr 1 gets `Send` + `last turn`; any other terminal/agent can use standalone `herdr-reviewr ~/repo` + clipboard copy (`y`). |

## What worked

- **Best-in-class diff-review engineering in the Herdr ecosystem:** Unified + split views, 4 diff scopes (notably `last turn` tracked via Herdr 1 `events.subscribe` status edges + race-window detection in `src/turn.rs`), full file tree, `fff` fuzzy search, rendered markdown, and read-only PR/MR tab.
- **Thoughtful paste security:** Strips embedded `\x1b[201~` terminators before bracketing, enforces a 256 KiB socket cap, refuses `blocked` agents, never auto-submits, and keeps comments on any failure.
- **Strong contrast vs `herdr-hunk-diff`:** `herdr-hunk-diff` (★72, `SOURCE-ONLY`, `discovery-log`) focuses narrowly on lightweight mid-session hunk review inside Herdr. `herdr-reviewr` (★1,070, actively maintained, 1,381 Rust tests) is a full standalone-capable review workspace with `last turn` diffs, split view, fuzzy search, markdown rendering, worktree switching, cross-forge read-only PR view, and hardened socket-based bracketed paste.
- **Clean read-only posture:** Never modifies worktree files or PRs; even git mutations are confined to two private `refs/worktree/reviewr/*` refs.

## What didn't work or surprised us

- **Herdr 1 vs Herdr 2 split risk:** `herdr-reviewr` requires Herdr 1 (`herdr >= 0.9.3`). Meanwhile `herdrdev` has launched Herdr 2 as two separate repos (`herdr-core` + `herdr-app`), and `herdr-app` ships its own built-in (simpler, comment-free) `changes` mod. Adopting `herdr-reviewr` ties the live `Send` / `last turn` loop to Herdr 1 unless ported to `hc`.
- **No `cargo` on this machine** prevented executing the 1,381 unit/integration tests or benchmarking the TUI binary directly.
- **`last turn` race limitation:** If an agent writes immediately as its status transitions to `working`, the start snapshot races and `last turn` shows nothing (`LastTurn::Raced`) rather than a partial diff.
- **Ephemeral comments:** Comments live only in memory; closing the pane discards unsent comments.

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | + | 4 diff scopes, `last turn` race detection (`LastTurn::Raced`), stale-comment marking instead of silent drops, 1,381 `#[test]` cases (not run here). |
| Speed | + | In-pane review beside the agent avoids switching to a browser/editor; `fff` search and socket `pane.send_text` avoid CLI argv overhead and Windows 32K cap. |
| Maintainability | + | Clean Rust architecture, strict clippy pedantic + `unsafe_code = "deny"`, no shell-wrapped editors/openers; minor single-maintainer bus factor (sponsored OSS). |
| Safety | + / mixed | Zero credential reads, zero telemetry, read-only forge CLIs, bracketed-paste terminator stripping; caveat: SHA-256-only release binary download without independent signature. |
| Cost Efficiency | neutral | Zero LLM calls; local Rust TUI. Bundled comments may slightly reduce back-and-forth prompt turns (unmeasured). |
| Verifiability | + | Full MIT source with explicit `docs/herdr-api-notes.md` and `SECURITY.md`; private git refs are inspectable. |

## Verdict

**CONDITIONAL** — `adopt-if:` you run **Herdr 1** (`herdr >= 0.9.3`) as your multiplexer and want a full-featured, read-only, paste-hardened diff-review pane with `last turn` diffs and inline comments sent straight back to your agent.

Strongly supersedes `herdr-hunk-diff` in depth, maintenance, and safety engineering (★1,070 vs ★72, socket bracketed-paste escaping, `last turn`, split view, search, read-only PR tab). Held at `CONDITIONAL` (not `ADOPT`) because (1) evidence is `REVIEW` only (not built/run locally), (2) its live `Send` / `last turn` integration targets **Herdr 1** rather than the newer **Herdr 2** (`herdr-core`/`herdr-app`) split, and (3) release installs rely on unattested GitHub SHA-256 sidecars. If you move to `herdr-app` (Herdr 2), watch for a `herdr-core` port or use `herdr-reviewr` standalone with `y` copy.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [herdr-reviewr](https://github.com/persiyanov/herdr-reviewr) | plugin | Herdr 1 review pane / standalone Rust TUI (MIT) — unified/split diffs, 4 scopes incl. `last turn`, `fff` search, read-only PR/MR tab, and paste-hardened inline comments sent back to the agent | Reviewing agent diffs beside chat without leaving Herdr, with no safe structured loop for sending line comments back to any agent pane | herdr-hunk-diff, herdr, code-review, pr-review-toolkit |
