# Evaluation: entireio/cli

**Repo:** [entireio/cli](https://github.com/entireio/cli)
**Stars:** 5,432 | **Last updated:** 2026-12-23 (pushed) | **License:** MIT
**Last verified:** 2026-12-23
**Dev loop stage:** Ship
**Layer:** Infrastructure
**Agents / harnesses:** claude, codex, agy, opencode, other

---

## What it does

Open-source Go CLI (`entire` + `git-remote-entire` remote helper, latest changelog release `v0.14.1`) for [Entire](https://entire.com) — a Git forge and collaboration layer built around agent–human workflows. It combines three capabilities in one binary: (1) **local-first agent session capture** that links commits to redacted prompt/transcript **checkpoints** stored on dedicated Git refs (`refs/entire/checkpoints/<shard>/<id>`) with an `Entire-Checkpoint` commit trailer (no account required), (2) **Trails** (a change HUD with preset/custom eval agents, findings, comments, auto-merge, and review reruns on Entire-hosted or GitHub-mirrored repos), and (3) **distributed Git hosting/mirroring** via `entire://` URLs plus hybrid semantic/keyword search (`entire search`), activity summaries, and an extensible `entire-<name>` plugin mechanism.

## How we tested it

**Evidence:** REVIEW

**Source-grounded review — not run hands-on.** We could not build or execute `entire` locally: `go` is not installed on this machine (`go.mod` requires `go 1.27.5`), no prebuilt `entire` binary is present on `PATH` or in Homebrew Caskroom, the evaluation sandbox has no network access to download a release tarball, and we did not mutate `/usr/local/bin` or real `~`. This evaluation is grounded strictly in a read-only Safety Gate audit of the cloned repo at commit `360fff1` (`CHANGELOG.md` top entry `0.14.1` dated `2026-12-15`): `README.md`, `go.mod`, `mise.toml`, `.goreleaser.yaml`, `CLAUDE.md`, `SECURITY.md`, `docs/security-and-privacy.md`, `docs/KNOWN_LIMITATIONS.md`, `docs/architecture/ref-checkpoint-backend.md`, `docs/architecture/external-agent-protocol.md`, `scripts/install.sh`, `cmd/entire/cli/telemetry/`, `cmd/entire/cli/root.go`, `cmd/entire/cli/setup.go`, `cmd/entire/cli/strategy/hooks.go`, `cmd/entire/cli/plugin_fetch.go`, and the built-in agent integration packages (`claudecode/`, `codex/`, `antigravity/`, `opencode/`, `pi/`, `cursor/`, `copilotcli/`, `factoryaidroid/`). No runtime benchmarks, latency numbers, or test passes are claimed.

### Documented install options (not executed here)

From `README.md` / `scripts/install.sh` (source-checked, not run against a registry or network):

```bash
# Source clone inspected locally
git clone https://github.com/entireio/cli.git

# Documented upstream binary installs (not executed in this review)
# brew install --cask entireio/tap/entire
# curl -fsSL https://entire.com/install.sh | bash
```

Note: `go.mod` pins `go 1.27.5` (building from source requires Go 1.27.5 and builds both `./cmd/entire` and `./cmd/git-remote-entire`).

## Safety Gate code audit

- **Installer (`scripts/install.sh`):** Clean Bash script supporting macOS/Linux (`darwin`/`linux`, `amd64`/`arm64`). Fetches from `https://install.entire.com` first with automatic fallback to GitHub Releases. Downloads archive and `checksums.txt` from the **same** origin and aborts on SHA-256 mismatch without falling back. Installs `entire` and `git-remote-entire` to `$HOME/.local/bin`, invokes `entire curl-bash-post-install` for shell completion, and prints shell PATH instructions rather than silently rewriting `~/.zshrc` or `~/.bashrc`.
- **Telemetry (`cmd/entire/cli/telemetry/detached.go`, `machine_id.go`, `root.go:389-393`, `settings/settings.go:2223-2229`, `setup.go:3085`):** Integrates `github.com/posthog/posthog-go` targeting `https://eu.i.posthog.com` with `DisableGeoIP: true` and `machineid.ProtectedID("entire-cli")` as `distinct_id` (spawned detached via hidden `__send_analytics`). Captures command name, agent name, `isEntireEnabled`, CLI/git version, OS/arch, and flag **names** (never values, prompts, transcripts, file paths, or repo identifiers). **Doc-vs-code discrepancy:** `docs/security-and-privacy.md` states telemetry is on by default, whereas `settings.go:2223-2229` and `root.go:389-393` actually gate `TrackCommandDetached` opt-in (`settings.Telemetry != nil && *settings.Telemetry`). However, the interactive consent prompt (`setup.go:3085`) defaults `consent := true` ("Yes"). `ENTIRE_TELEMETRY_OPTOUT=1` disables all telemetry unconditionally.
- **Credential reads & auth (`cmd/entire/cli/auth.go`, `cmd/git-remote-entire/main.go`):** Uses `github.com/entireio/auth-go`, `github.com/zalando/go-keyring` (OS keychain, or `ENTIRE_TOKEN` env var), and `SSH_AUTH_SOCK` for object signing. `git-remote-entire` explicitly refuses to attach credentials to requests not classified as recognized Git smart-HTTP endpoints. No opportunistic reads of `~/.ssh`, `~/.aws`, or `.env` files were found in non-test CLI code.
- **Network & transcript exposure (`docs/security-and-privacy.md`):**
  - **Public-repo leak risk:** By default, checkpoints (prompts, redacted transcripts, touched files) are pushed alongside code to your Git remote as `refs/entire/checkpoints/<shard>/<id>`. In a public repo, anyone fetching `refs/entire/checkpoints/*` can read them. Mitigations exist: `entire configure --local --checkpoint-remote github:<owner>/<repo>` or `entire configure --local --skip-push-sessions`.
  - **Redaction layers:** Seven secret-detection passes (entropy > 4.5, pattern matching via Betterleaks [default on] and/or goredact [default off, fail-closed if sole scanner errors], provider token shapes, credentialed URIs, DB DSNs, shell-stdin literals, bounded KV) plus optional custom rules/packs (`user_redaction` in `0.14.1`) and opt-in PII redaction.
  - **Honest redaction gaps:** Pasted images/screenshots are stored **unredacted** inline by default on Claude Code, Codex, and Pi (no OCR/vision scan; opt into `redaction.drop_images: true` to replace with 1×1 placeholders). Entire's local copy `.entire/metadata/<session>/full.jsonl` is mode `0600` and **not redacted**. Redaction is best-effort.
  - **Session intent (on by default):** Unless `disable_session_intent: true` is set, Entire injects an instruction into Claude Code, Codex, OpenCode, and Pi prompts asking the agent to run `echo "Entire-Session-Intent: <goal>"`, captures it, and sends it over HTTPS to the repo's Entire cell (for GitHub/Entire repos when logged in). `overlap_check` (injecting teammates' active intents) is off by default.
- **Git config & hook mutations (`cmd/entire/cli/strategy/hooks.go`):**
  - Does **not** mutate global `~/.gitconfig`.
  - Installs 5 repo-local Git hooks (`prepare-commit-msg`, `commit-msg`, `post-commit`, `post-rewrite`, `pre-push`) inside the active hooks dir (respecting `core.hooksPath`, refusing symlinked hook dirs on install) and chains pre-existing hooks via `.pre-entire` backups. Note: `pre-push` intentionally does not swallow exit codes (privacy-filter rewrite failures abort the push).
  - `entire repo clone --nearest` writes cluster/remote settings to repo-local `.git/config`.
- **Machine-global mutations:**
  - **Antigravity (`agy`):** `entire enable --agent antigravity` installs `entire hooks antigravity title-tee` into `~/.gemini/antigravity-cli/settings.json`'s single global `title` slot (wrapping any pre-existing command). It runs on every `agy` state change machine-wide — even in repos where Entire is disabled — persisting only conversation ID and `context_window` token counts to Entire's local cache (14-day TTL). Only `entire agent remove antigravity` uninstalls it; per-repo `entire disable` does not.
  - **Global enable (opt-in):** `entire enable --global` writes `~/.config/entire/settings.json` and installs user-level hooks for Claude Code, Codex, Pi, and OpenCode only (pinned by absolute binary path; refuses to run from detected agent sessions).
- **Supply-chain & trust boundaries:**
  - `external_agents` (`$PATH` scan for `entire-agent-*`) and review instruction fields (`prompt`/`task` passed to approvals-disabled agents) are strictly gated to **untracked** `.entire/settings.local.json` — committed `.entire/settings.json` cannot turn them on.
  - `entire plugin install` requires SHA-256 verification against release `checksums.txt` (releases without checksums are refused).
  - `osroot` anchors all filesystem operations to prevent symlink traversal inside `.entire/`, git hooks, and agent config trees.

## What worked

- **Exceptionally disciplined security engineering for a CLI tool.** Explicit trust-boundary gates (`external_agents` and review prompts local-only), `osroot` symlink-safe I/O, fail-closed scanner rules, mandatory `checksums.txt` verification for both installers and plugins, and thorough honest documentation of redaction gaps (including pasted images and unredacted local `full.jsonl`).
- **Clean Git-native checkpoint storage.** The `git-refs` backend (`refs/entire/checkpoints/<shard>/<id>`) avoids working-branch pollution and avoids contention on a single shared branch tip (`entire/checkpoints/v1`), while `Entire-Checkpoint` trailers keep commit-to-transcript links verifiable with plain Git.
- **Broad, deep multi-agent integration.** Eight built-in integrations (Claude Code, Codex, Antigravity, OpenCode, Pi, Cursor, Copilot CLI, Factory AI Droid) plus a stateless JSON stdin/stdout external-agent protocol (`entire-agent-*`), all backed by extensive captured-payload tests and documented wire quirks (e.g., `agy`'s late transcript write and double-encoded tool args, Codex's linked-worktree `hooks.json` discovery, OpenCode 1 vs 2 dual-export plugin).
- **Graceful hook coexistence.** Existing Git hooks are backed up and chained (`*.pre-entire`) rather than overwritten, and per-repo `entire enable` requires no account or cloud dependency for session capture.

## What didn't work or surprised us

- **Not runnable here without Go 1.27.5 or network access.** Unlike Python/Node/local-Rust repos, source builds need Go 1.27.5 (not installed here) and release binaries require downloading from `install.entire.com` or GitHub Releases.
- **Aggressive defaults on `session_intent` and public-repo pushes.** Prompt injection asking the agent to run `echo "Entire-Session-Intent: ..."` is **on by default** (and posts to Entire's cell when logged in), and checkpoint refs push to the repo's remote by default — risky for public repos unless explicitly rerouted (`--checkpoint-remote`) or disabled (`--skip-push-sessions`).
- **Doc-vs-code drift on telemetry default.** `docs/security-and-privacy.md` claims telemetry is captured by default, while `settings.go` / `root.go` actually implement it opt-in (with interactive setup defaulting the prompt to `Yes`).
- **Machine-global side effect for `agy` and known `git gc` caveat.** Enabling Antigravity modifies `~/.gemini/antigravity-cli/settings.json` globally and stays active even after `entire disable`. Also, `docs/KNOWN_LIMITATIONS.md` flags an open `git gc --auto` hazard in worktrees where `go-git`'s loose objects can lead to corrupt worktree indexes (`cache-tree` errors; workaround: `git config gc.auto 0`).
- **Heavy dual scope.** The repo bundles local checkpoint capture with a commercial/hosted Git forge (`entire.com`, Trails, cluster mirroring, preset/custom review agents with billing for custom agents), adding substantial complexity and surface area if you only want local session provenance.

## Agent / harness compatibility

| Agent / harness | Support | Integration / lock-in | Tested here? |
|-----------------|---------|-----------------------|--------------|
| Claude Code (`claude`) | native | Built-in (`cmd/entire/cli/agent/claudecode/`); project or user-level (`--global`) hooks, context injection, `session_intent`, subagent tracking | no |
| Codex (`codex`) | native | Built-in (`cmd/entire/cli/agent/codex/`); `.codex/hooks.json` or `~/.codex/hooks.json` (requires `/hooks` approval), context injection, linked-worktree discovery guard | no |
| Antigravity (`agy`) | partial (Preview) | Built-in (`cmd/entire/cli/agent/antigravity/`); workspace `.agents/hooks.json` (4 hooks) + machine-global `~/.gemini/antigravity-cli/settings.json` `title-tee` for token usage; no context injection | no |
| OpenCode (`opencode`) | native | Built-in (`cmd/entire/cli/agent/opencode/`); dual OpenCode 1 & 2 plugin (`.opencode/plugin/entire.ts` or user-level), native `task` subagent export/slicing | no |
| OMP (`omp`) | none | No built-in integration (`cmd/entire/cli/agent/pi/` targets `@earendil-works/pi-coding-agent`, not `omp`/oh-my-pi); would require an external `entire-agent-*` plugin implementing the v1 protocol | no |
| Other agents | native + protocol | Built-in: Cursor, GitHub Copilot CLI, Factory AI Droid, Pi (`@earendil-works/pi-coding-agent`); extensible via external `entire-agent-*` binaries (`external_agents` local-only gate) | no |

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | + | Commit-linked `Entire-Checkpoint` trailers and `git-refs` storage bind code diffs to exact prompts/transcripts, though `KNOWN_LIMITATIONS.md` notes spurious checkpoints under concurrent ACTIVE sessions in one worktree. |
| Speed | neutral | Turn-end writes go to local session state only (no Git object writes until commit); `entire` runs detached subprocesses for telemetry/intent, though hook invocations add per-event CLI overhead (not benchmarked here). |
| Maintainability | + | Dedicated per-checkpoint Git refs avoid branch-history clutter, existing hooks are chained, and repo-local settings isolate most state — offset by `git gc --auto` worktree caveat and `agy` global title-slot takeover. |
| Safety | +/- | Strong defensive engineering (7-layer + optional goredact fail-closed redaction, `osroot` symlink guards, local-only `external_agents`/review-prompt gates, SHA-256 checks), **offset by** default pushes to the repo remote, unredacted pasted images by default, unredacted local `full.jsonl`, and default-on `session_intent` prompt injection. |
| Cost Efficiency | neutral | Local checkpoint capture requires no account or API meter; `entire dispatch --local` reuses local agent CLIs. Hosted custom review agents on Trails require project billing. |
| Verifiability | + | Checkpoints are inspectable locally before push (`entire checkpoint list --outgoing`, `entire checkpoint explain <id>`) and live in standard Git refs (`git for-each-ref refs/entire/checkpoints`). |

## Comparison with catalogued peers

- **Session capture & memory (`claude-mem`, `getspecstory`, `ccusage`):** `claude-mem` (ADOPT) is persistent cross-session semantic memory; `ccusage` (ADOPT) reports local token/cost usage; `getspecstory` (SKIP) mines IDE chats into skills. `entireio/cli` solves a distinct **Git-native commit provenance** problem — attaching redacted transcripts directly to Git commits/refs — rather than replacing memory recall or token accounting.
- **Git provenance (`re_gent`, `h5i`, `cogit`, `trace-file-lineage`):** Closest conceptual peers in `CATALOG.md` (`Dev Workflow`). `entireio/cli` differentiates with 8 built-in agent integrations, a documented external-agent protocol, a hardened multi-layer redaction pipeline, and hosted Trails/mirroring, at the cost of a much larger codebase and optional SaaS coupling.
- **Session inspection (`bar-observatory`, `idid`, `agit`):** `bar-observatory`/`idid` are strictly local-only SQLite audit/work-log tools with zero network calls; `entireio/cli` adds Git-ref sharing, commit linking, and remote forge features, trading away strict zero-network locality by default.

## Verdict

**CONDITIONAL** — adopt-if: you want commit-linked, redacted agent session checkpoints stored in Git refs (`refs/entire/checkpoints/<shard>/<id>`) across a multi-agent fleet (`claude`, `codex`, `agy`, `opencode`, `pi`) without polluting your working-branch history — **and** you explicitly isolate checkpoint storage on public repos (`--checkpoint-remote` to a private repo or `--skip-push-sessions`), opt out of `session_intent` if you don't want prompt-injected `echo` instructions, enable `redaction.drop_images: true` if you paste screenshots, and accept `agy`'s machine-global `~/.gemini/antigravity-cli/settings.json` title-tee write (or omit `agy`).

For strictly local, zero-network session recall or cost tracking, the existing stack (`claude-mem` + `ccusage`) already covers those jobs without adding Git hooks, remote checkpoint refs, or hosted-forge surface area. Re-evaluate after running `entire` hands-on on a throwaway Git repo (once Go 1.27.5 or a release binary is installed in an isolated sandbox) to verify hook latency, checkpoint ref size, `git gc` behavior in worktrees, and actual `agy`/`claude`/`codex` capture — promoting `Evidence` from `REVIEW` to `RUN`/`MEASURED`.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [entireio/cli](https://github.com/entireio/cli) | tool | Open-source Go CLI (MIT, ★5.4K) linking Git commits to redacted AI agent session checkpoints on dedicated Git refs, plus Trails eval/review HUD and Git hosting/mirrors | Git tracks code changes but loses the prompts, transcripts, and reasoning behind commits across multiple coding agents; want commit-linked, redacted provenance with optional PR-review HUD and mirroring | re_gent, h5i, cogit, agit, bar-observatory, idid, claude-mem |
