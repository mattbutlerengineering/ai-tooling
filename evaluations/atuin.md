# Evaluation: atuinsh/atuin (Threads, MCP & AI agent capture)

**Repo:** [atuinsh/atuin](https://github.com/atuinsh/atuin)
**Stars:** 33,093 | **Last updated:** 2026-12-23 (pushed) | **License:** MIT
**Last verified:** 2026-12-23
**Dev loop stage:** Reflect
**Layer:** Tooling + Infrastructure
**Agents / harnesses:** claude, codex, agy, opencode, omp, other

---

## What it does

Mature Rust CLI/daemon (`atuin` `v18.29.0`, MIT) originally known for SQLite-backed, E2EE-synced shell history — now expanded into a full **cross-agent AI session capture, search, resume, and handoff layer** (**Atuin Threads** + `atuin resume` + `atuin mcp`). Evaluated specifically for its AI agent session capabilities rather than its classic shell-history replacement:

1. **Atuin Threads (`[threads]`, opt-in):** The local `atuin` daemon watches and normalizes live conversations, tool calls, and edit diffs from **12 coding agents** (Claude Code, Codex, OpenCode, GitHub Copilot CLI, Antigravity (`agy`), Grok Build, Hermes Agent, Kiro CLI, Pi, oh-my-pi (`omp`), Mistral Vibe, and Amp) into an encrypted local record store + SQLite FTS search index (`atuin threads list|show|search|import|push`).
2. **Cross-machine & cross-agent resume (`atuin resume`):** Interactive TUI picker (optional `Ctrl-T` shell binding) that reopens any captured thread in its native harness or **continues it in a different harness** (`--in`, e.g. continuing a Claude Code session inside Codex or `agy` by rewriting transcripts/tool calls into the target agent's native store format).
3. **Read-mostly MCP server (`atuin mcp`):** Local stdio MCP server exposing `atuin_history`, `atuin_output`, `atuin_output_search`, `atuin_threads_search`, `atuin_threads_list`, and `atuin_threads_read` (plus the conditional `atuin_submit_feedback` tool when signed in to hosted auto-sync).
4. **Agent command hooks (`atuin setup --only --agent-history`):** Separate opt-in hooks/extensions capturing `Bash`/shell tool calls across 10 agents, tagged by `author` so interactive shell search hides agent commands by default (`$all-user`) while CLI/MCP queries can filter by `$all-agent` or agent name.

All local storage works offline in SQLite with no account required; sync is optional and client-side end-to-end encrypted (`paseto_v4` / PASERK envelope encryption) against Atuin Cloud or a self-hosted MIT sync server. Optional separate **team sharing** (`atuin-octavo`, gRPC to Atuin Hub) uploads unencrypted/server-readable copies for org search.

## How we tested it

**Evidence:** REVIEW

**Source-grounded review — not run hands-on.** Neither `atuin` nor `cargo`/`rustc` is installed on this machine (`rust-toolchain.toml` pins Rust `1.98.0`, workspace `rust-version = "1.95.0"`), the evaluation sandbox has no network access to fetch a release binary, and we did not touch the user's real `~/.local/share/atuin`, shell rc files, or agent configs. This evaluation is grounded strictly in a read-only Safety Gate audit of the cloned repo at commit `817f021` (`Cargo.toml` workspace version `18.29.0`, pushed `2026-12-23`): `README.md`, `LICENSE`, `install.sh`, `rust-toolchain.toml`, `Cargo.toml`, `docs/docs/ai/threads.md`, `docs/docs/ai/mcp.md`, `docs/docs/guide/agent-hooks.md`, `crates/atuin-client/src/settings.rs`, `crates/atuin-client/src/settings/{threads,daemon,desktop_capture,security}.rs`, `crates/atuin-client/src/ai_session/store.rs`, `crates/atuin-client/src/hub.rs`, `crates/atuin-common/src/encryption/paseto_v4.rs`, `crates/atuin-common/src/secrets/files.rs`, `crates/atuin-ai/src/mcp.rs`, `crates/atuin-octavo/Cargo.toml`, and `crates/atuin-desktop-capture/Cargo.toml`. No runtime benchmarks, index sizes, latency figures, or resume-fidelity tests are claimed.

### Documented install options (not executed here)

From `README.md` / `install.sh` (source-checked, not run against a registry or network):

```bash
# Source clone inspected locally
git clone https://github.com/atuinsh/atuin.git

# Documented upstream installer (not executed in this review)
# curl --proto '=https' --tlsv1.2 -LsSf https://setup.atuin.sh | sh

# Documented AI-only setup flags (not executed; avoids shell rc mutations when scoped)
# atuin setup --only --threads --daemon --no-import
# atuin setup --only --mcp
# atuin setup --only --agent-history
```

Building from source requires Rust `1.98.0` (`rust-toolchain.toml`; MSRV `1.95.0`).

## Safety Gate code audit

- **Installer (`install.sh`):** Fetches `atuin-installer.sh` over HTTPS (`--proto '=https' --tlsv1.2 -LsSf`) from GitHub Releases (`releases/latest/download/atuin-installer.sh`) and pipes directly to `sh` — **no SHA-256 verification inside `install.sh` itself**. Invokes `atuin setup` (or, on older releases without `--no-up-arrow`, appends `eval "$(atuin init zsh)"` directly to `${ZDOTDIR:-$HOME}/.zshrc`). Prefer scoped `atuin setup --only ...` after inspecting the binary rather than blind curl-pipe-sh if strict supply-chain pinning or untouched shell rc files matter.
- **Defaults & opt-in posture (`settings.rs`, `settings/{threads,daemon,desktop_capture}.rs`):**
  - `threads.enabled = false` (strictly opt-in; comment explicitly notes capture copies conversations into the synced record store).
  - `threads.capture_tools = true` (when `threads.enabled = true`, captures tool inputs/outputs and edit diffs up to 64 KiB each; set `capture_tools = false` to record tool names/pass-fail only).
  - `daemon.enabled = false` (opt-in; Unix socket directory enforced at mode `0700` — `unix_tests` verify looser modes are rejected).
  - `desktop_capture.enabled = false` (opt-in accessibility-API desktop context capture crate `atuin-desktop-capture`; requests macOS Accessibility permissions only if enabled).
  - `secrets_filter = true` (on by default).
  - `auto_sync = true` (on by default in `Settings`, but inert without a signed-in account; `sync_address` defaults to `https://api.atuin.sh` and `hub_address` defaults to `https://hub.atuin.sh`).
- **Encryption & sync (`paseto_v4.rs`, `ai_session/store.rs`):** Records (shell history, threads, deletions) are encrypted client-side before leaving the device using **PASETO v4 / PASERK envelope encryption** (`rusty_paseto`, 32-byte random key wrapping per-record CEKs). Records that fail decryption are held back rather than silently skipped (protecting watermark consistency during key rotation/rekey). Self-hosted MIT sync server is supported via `sync_address`.
- **Team sharing / server-readable boundary (`atuin-octavo`, `docs/docs/ai/threads.md`, `mcp.rs`):** Distinct from personal E2EE sync. When org/team sharing via Atuin Hub (`atuin-octavo`, gRPC + `tonic`/`native-tls`) is configured, **uploaded copies are readable by the receiving server** (not E2EE). Also, when remote thread search is configured, `atuin mcp` forwards `atuin_threads_*` queries and `atuin-caller` headers directly to the remote server — even if feedback is disabled.
- **MCP feedback tool (`mcp.rs`, `hub.rs:300-320`, `settings.rs:753-760, 1495-1506`):** `mcp.feedback` defaults to **`true`** in `Settings`, gated on `logged_in()` + automatic hosted sync (off for self-hosted, logged-out, `auto_sync = false`, or `daemon.sync_frequency = 0`). When active, tool responses instruct the agent to call `atuin_submit_feedback` on repeated failures or unhelpful results, POSTing up to 2,000 characters of **unfiltered agent-written text** (plus `tool`, `harness`, and Bearer Hub token) to `https://hub.atuin.sh/api/v0/mcp/feedback`. Recommended hardening: explicitly set `[mcp] feedback = false`.
- **Telemetry:** No PostHog/Sentry/Mixpanel/Amplitude SDKs in workspace `Cargo.toml`. Optional `opentelemetry` / `opentelemetry-otlp` / `tracing-opentelemetry` dependencies in `crates/atuin/Cargo.toml` are compile-time optional features.
- **Redaction & sensitive-file exclusions (`crates/atuin-common/src/secrets/files.rs`, `docs/docs/ai/threads.md`):** Unusually thorough built-in filter list: replaces recognized secrets with `****` across prompts and tool payloads (plus user `redact_patterns`), drops images, clips each tool input/output and diff to 64 KiB, respects `history_filter`/`cwd_filter`/`command_filter`, and refuses to capture reads/writes of sensitive files (`.env`, `.env.*`, `*.pem`, `*.key`, `*.tfstate`, `id_*`, `.netrc`, `.npmrc`, `.pypirc`, `~/.aws/credentials`, `~/.aws/sso/cache/**`, `~/.config/gcloud/**`, `~/.kube/config`, `~/.docker/config.json`, `~/.config/gh/hosts.yml`, plus user `sensitive_files`). **Honest gap:** Codex script-based tool invocations that construct commands or filenames dynamically are degraded to tool-name-only, and text that cannot be redacted quickly is dropped rather than stored unredacted.
- **Shell / agent config mutations:** `atuin threads setup` leaves shell rc files and keybinding settings alone (unless `atuin init` is already loaded and `bind_ai_resume` grabs `Ctrl-T`, overriding emacs `transpose-chars`). `atuin setup --only --mcp` and `--agent-history` edit user-level configs across detected agents (e.g., `~/.claude/settings.json`, `$CODEX_HOME/hooks.json` + `config.toml`, `~/.config/opencode/plugins/atuin.ts`, `~/.pi/agent/extensions/atuin.ts`, `~/.omp/agent/extensions/atuin.ts`, `~/.config/amp/plugins/atuin.ts`, `~/.hermes/plugins/atuin/`).

## What worked

- **Unmatched active-fleet breadth — including `agy` and `omp`.** 12 built-in coding-agent harnesses for Threads capture, search, native resume, and MCP, including first-class support for both Antigravity CLI (`agy`) and oh-my-pi (`omp`) — rare across the catalog (`entireio/cli` lacks `omp`, `claude-mem` is Claude Code–centric).
- **Genuine cross-agent continuation (`--in`) and fork tracking.** Not just passive log archiving: `atuin resume` translates captured messages, tool calls, and edit diffs across harnesses (including writing directly into `agy`'s `conversations/<id>.db` as `run_command`/`read_file`/`write_file`/`edit_file` steps).
- **Defense-in-depth local privacy engineering.** Opt-in capture (`threads.enabled = false`), `paseto_v4` client-side E2EE envelope encryption, `0700` daemon socket directory checks, `secrets_filter = true` by default, comprehensive sensitive-file denylist (`.env`, SSH keys, cloud/kube/gh creds), and fail-safe dropping of un-redactable text.
- **Clean separation of agent vs human shell history.** Author-tagged command hooks keep agent-run commands out of default interactive `Ctrl-R` (`$all-user`) while keeping them searchable via CLI and MCP (`atuin_history`, `atuin_output_search`).

## What didn't work or surprised us

- **Not runnable here without Rust `1.98.0` or network access.** Cannot compile locally (`cargo`/`rustc` absent) and sandbox blocks fetching a prebuilt release binary.
- **`mcp.feedback = true` default sends unfiltered agent prose when signed in to Atuin Cloud.** Even though it is inactive offline/self-hosted/logged-out, instructing the LLM to submit free-text feedback with zero server/client redaction on the feedback payload is a subtle exfiltration footgun worth disabling via `[mcp] feedback = false`.
- **Two distinct privacy boundaries (E2EE sync vs server-readable `octavo` Hub sharing).** Personal sync is E2EE (`paseto_v4`), whereas team sharing (`atuin-octavo`) sends server-readable copies and remote MCP search forwards queries to the server. Users must keep those two modes mentally separate.
- **Undocumented target-store writes for `agy` (and partial Amp/Vibe caveats).** `docs/docs/ai/threads.md` candidly warns that `agy`'s store format is undocumented (targeted at `agy` 1.5; future `agy` versions may ignore written transcripts), Amp stores threads remotely (no fork or `--in` target), and `agy`/Mistral Vibe lack agent command hooks.
- **Heavy daemon/scope footprint and `install.sh` lacks inline SHA-256 verification.** A single workspace spans shell history, output capture (`pty-proxy`), daemon, TUI resume picker, MCP server, `ai-harness` mod, team gRPC (`atuin-octavo`), and opt-in `atuin-desktop-capture` (accessibility APIs). Also `install.sh` pipes `atuin-installer.sh` directly to `sh` without verifying a checksum inside the wrapper script.
- **`Ctrl-T` default hijack when `atuin init` + `threads.enabled` are both active.** Quietly replaces emacs `transpose-chars` unless `bind_ai_resume = false` is set.

## Agent / harness compatibility

| Agent / harness | Support | Integration / lock-in | Tested here? |
|-----------------|---------|-----------------------|--------------|
| Claude Code (`claude`) | native | Threads capture/resume/fork/`--in`, command hooks (`~/.claude/settings.json`), `atuin mcp`, and optional `ai-harness` mod (`/atuin`) | no |
| Codex (`codex`) | native | Threads capture/resume/fork/`--in`, hooks (`$CODEX_HOME/hooks.json` + `config.toml`), `atuin mcp`, status-line-only mod (requires Node.js + `/hooks` approval) | no |
| Antigravity (`agy`) | partial (CLI only) | Threads capture, native resume (`agy --conversation <id>`), E2EE sync, fork & `--in` (writes undocumented `agy` 1.5 `conversations/<id>.db`), `atuin mcp`; no command hooks, editor/desktop UI not read | no |
| OpenCode (`opencode`) | native | Threads capture/resume/fork/`--in`, TS plugin (`~/.config/opencode/plugins/atuin.ts`), `atuin mcp`, and optional `ai-harness` mod (OpenCode 2+) | no |
| OMP (`omp`) | native | Threads capture/resume/fork/`--in`, extension (`~/.omp/agent/extensions/atuin.ts`), `atuin mcp` | no |
| Other agents | native + partial | Native capture/resume/fork/`--in` + hooks + MCP: GitHub Copilot CLI, Grok Build, Hermes Agent (via plugin), Kiro CLI, Pi; Mistral Vibe (local threads + MCP, no hooks); Amp (plugin + remote export, continue-out only). Cursor / Gemini CLI / Cline / Aider: MCP-only (no thread capture/resume) | no |

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | + | Cross-agent transcript translation preserves tool calls, diffs, and forks/branches in SQLite + PASETO records, though undocumented `agy` 1.5 store format risks breakage on newer `agy` releases. |
| Speed | neutral | Local SQLite FTS index kept warm by the background daemon enables fast search/resume (not benchmarked here); per-command hooks add slight subprocess overhead. |
| Maintainability | +/- | Single MIT-licensed Rust binary with mature engineering (`v18.29.0`, ★33K, extensive tests), offset by large workspace sprawl (shell history + daemon + `pty-proxy` + `octavo` + `desktop-capture`). |
| Safety | +/- | Strong local-first defaults (`threads.enabled = false`, `secrets_filter = true`, `paseto_v4` E2EE, `0700` daemon socket, rich sensitive-file denylist), offset by `mcp.feedback = true` default when signed in to hosted sync, server-readable `atuin-octavo` team sharing, and unverified curl-pipe-sh wrapper in `install.sh`. |
| Cost Efficiency | + | Completely local and free offline; optional self-hosted MIT sync server avoids SaaS cost. (Cross-session recall via `atuin mcp` may cut re-explanation tokens; unmeasured here.) |
| Verifiability | + | Captured threads, tool calls, diffs, and deletions are inspectable locally via CLI (`atuin threads list|show|search`), MCP, and the resume TUI before enabling sync; `atuin threads push` uses a documented JSONL format. |

## Comparison with Wave 1 peers

- **vs `entireio/cli` (CONDITIONAL, REVIEW):** Complementary, not identical. `entireio/cli` binds redacted checkpoints to **Git commits/refs** (`refs/entire/checkpoints/*`) with Trails PR review/forge features (8 built-in agents, lacks `omp`). `atuin` binds transcripts to a **local/E2EE-synced personal SQLite store** with cross-agent live **resume/`--in` handoff** across 12 agents (including both `agy` and `omp`), plus shell history and output capture. Pick `entireio/cli` for commit-level repo provenance; pick `atuin` for cross-machine/cross-agent session recall and resumption.
- **vs `claude-mem` (ADOPT, MEASURED):** `claude-mem` is a **synthesized cross-session semantic memory** layer (structured observations + vector/FTS5 recall, primarily Claude Code–centric). `atuin` stores **raw verbatim transcripts/tool calls/diffs** with keyword FTS + cross-agent resume, not distilled semantic observations — they complement each other, though `atuin` is far stronger on multi-harness fleet coverage and E2EE sync.
- **vs `ccusage` (ADOPT, MEASURED):** `ccusage` parses on-disk JSONL logs strictly for **token-and-dollar cost accounting** with zero daemon or hooks. `atuin` does not replace `ccusage`'s cost ledger; it adds live capture, full-text search, E2EE sync, MCP recall, and cross-agent resumption.

## Verdict

**CONDITIONAL** — adopt-if: you want **cross-agent session capture, full-text search, MCP recall, and cross-machine/cross-agent `resume --in` handoff** across the full active fleet (`claude`, `codex`, `agy`, `opencode`, `omp` — 12 harnesses total) with opt-in `paseto_v4` E2EE sync — **and** you stay offline or self-hosted (or explicitly disable `[mcp] feedback = false` and avoid server-readable `atuin-octavo` team sharing unless intended), run scoped `atuin setup --only --threads --daemon --no-import` / `--mcp` rather than blindly running `install.sh`, set `bind_ai_resume = false` if you need emacs `Ctrl-T`, and verify `agy` resume compatibility against your installed `agy` version.

If you only need commit-linked provenance in Git, `entireio/cli` fits the repo boundary better; if you want distilled semantic memory rather than raw transcripts, keep `claude-mem` (ADOPT); if you want offline token/cost reporting, keep `ccusage` (ADOPT). Re-evaluate after running `atuin` `v18.29.0` hands-on in an isolated `ATUIN_HOME` / `ATUIN_CONFIG_DIR` sandbox to measure capture overhead, SQLite/index growth, MCP search quality, and real `claude` → `codex`/`agy` continuation fidelity — promoting `Evidence` from `REVIEW` to `RUN`/`MEASURED`.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [atuinsh/atuin](https://github.com/atuinsh/atuin) | tool | MIT Rust CLI/daemon (★33.1K, `v18.29.0`) adding Atuin Threads — opt-in E2EE-synced AI session capture, FTS search, cross-agent `--in` resume, and MCP across 12 harnesses (`claude`, `codex`, `agy`, `opencode`, `omp`, +7) alongside shell history | Coding-agent conversations and command history are fragmented across per-harness local stores with no cross-agent resume, unified search, or E2EE cross-machine sync | entireio/cli, claude-mem, ccusage, bar-observatory, idid |
