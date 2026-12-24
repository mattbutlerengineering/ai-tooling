# Evaluation: crit

**Repo:** [tomasz-tomczyk/crit](https://github.com/tomasz-tomczyk/crit)
**Stars:** 1,455 | **Last updated:** 2026-12-22 (pushed) | **License:** MIT
**Last verified:** 2026-12-23
**Dev loop stage:** Review
**Layer:** Tooling
**Agents / harnesses:** `claude`, `codex`, `agy`, `opencode`, `omp`, `other` (standalone Go CLI + browser UI; bundled integrations for 17+ harnesses including plugin hooks for Claude Code and Codex)

---

## What it does

A single-binary Go CLI (`HEAD 4e86760`, 2026-12-22, Go 1.26) with an embedded browser UI for reviewing AI coding agents' **plans, git/jj/sl diffs, static HTML previews, Excalidraw canvases, and running web apps** (`crit live <url>`). Reviewers click lines, drag ranges, or pin DOM/shape elements, leave inline comments, and send structured feedback back to the agent either through a blocking `/crit` CLI loop, `crit comment` programmatic writes, or optional real-time `agent_cmd` replies ("Send to agent").

Additional surfaces include round-to-round diffs, chaptered LLM-authored PR overviews (`crit story`), optional async sharing via [crit.md](https://crit.md) or self-hosted `crit-web` (`share_targets`, including `proxy_auth` relay and `crit share --wait`), and bidirectional GitHub PR / GitLab MR comment + viewed-file sync via `gh` / `glab`.

## How we tested it

**Evidence:** REVIEW

**Static Safety Gate code audit + offline JS/Python unit tests and shell syntax checks — Go binary not built or run (`go` not installed on this host).** Shallow-cloned `tomasz-tomczyk/crit` to `/tmp/eval-sandbox/crit` and audited `README.md`, `SECURITY.md`, `go.mod`, `package.json`, `Makefile`, `integrations/README.md`, `integrations/claude-code/hooks/hooks.json`, `integrations/opencode/plugin/crit.ts`, `cmd/crit/cli_serve.go`, `cmd/crit/cli_handlers_story.go`, `internal/config/config.go`, `internal/config/network.go`, `internal/config/public_url.go`, `internal/server/server.go`, `internal/server/csp.go`, `internal/server/preview_handlers.go`, `internal/live/live.go`, `internal/live/live_cookie.go`, `internal/live/live_cdp.go`, `internal/live/proxy.go`, `internal/hooks/run.go`, `internal/prompt/trust.go`, `internal/browser/browser.go`, `internal/github/github.go`, `internal/gitlab/push.go`, `internal/vcs/`, and `web/` DOMPurify call sites. Did **not** install the binary, touch global agent configs, run `npm install`, or execute Playwright/live-server tests.

```text
node --test web/__tests__/*.test.js
# ℹ tests 789 | pass 775 | fail 13 | skipped 1 (1052.8ms)
# All 13 failures failed to resolve absent node_modules packages
# (shiki, @pierre/diffs, esbuild, and markdown-it test files).

pytest scripts/bench-compare_test.py
# 20 passed in 0.48s

python3 -m py_compile scripts/bench-compare.py scripts/bench-compare_test.py  # exit 0
bash -n scripts/*.sh test/shell/*.sh                                         # exit 0

# Go & E2E test surfaces present in repo (not executed; no go / node_modules):
# 3,224 `func Test` definitions across cmd/ and internal/
# 150 Playwright `.spec.ts` files under test/e2e/tests/
```

### Test design

- **Triggering:** Primarily user- or hook-invoked (`crit`, `/crit`, `$crit`, `/crit-story`). Claude Code (`ExitPlanMode` `PermissionRequest` hook -> `crit plan-hook`) and Codex (`Stop` hook for `<proposed_plan>`) add automatic plan-review interception. `crit-cli` is model-discoverable for headless `crit comment` and PR/MR sync.
- **Harness(es) tested:** None executed live (`go` absent on host; no agent harness ran Crit end-to-end). Compatibility below is verified from `integrations/` source files and docs.
- **Output A/B:** Not executed live. A live run should measure review-fix cycle latency and paste/feedback fidelity against `herdr-reviewr` (terminal diff pane), `code-review`, and `pr-review-toolkit` on a multi-file change and a markdown plan.

## Safety Gate code audit

**Safety Gate verdict: `PASS WITH CAVEATS`** — unusually disciplined local-server and browser security engineering for a Go/JS review tool, with clear global-vs-project trust boundaries, loopback-by-default binding, DNS-rebinding/CSRF guards, strict CSP, and opaque-origin preview sandboxing. Caveats below center on project-scoped live cookie config, live-proxy header stripping, default startup update check, and unauthenticated opt-in network exposure.

- **Server binding & network auth:** Binds to `127.0.0.1` by default (`internal/config/config.go:187,596`). Non-loopback `--host` and any `--public-url` are refused unless `--allow-unauthenticated-network` or `CRIT_ALLOW_UNAUTHENTICATED_NETWORK=1` is passed (`internal/config/network.go`, `internal/config/public_url.go`). `checkHost` (`internal/server/server.go:292-301`) and `checkProxyHost` (`internal/live/proxy.go:460-470`) enforce loopback (or configured `public_url` host) against DNS rebinding. `checkSecFetchSite` (`internal/server/server.go:346-355`) rejects non-`same-origin` state-changing browser requests while allowing missing `Sec-Fetch-Site` for CLI/curl callers.
- **Global-only config isolation & trust gate:** `mergeConfigs` (`internal/config/config.go:356-425`) refuses to merge `host`, `public_url`, `agent_cmd`, `open_cmd`, `share_url`, `share_targets`, `auth_token`, `proxy_auth`, `plan_approve_mode`, `close_on_approve_after_ms`, `stale_review_days`, and `remote_images` from repo-level `.crit.config.json`. Project prompts **and** project finish hooks (including `.crit/hooks/on_finish_*.sh`) are fingerprinted together via SHA-256 in `EvaluateTrust` (`internal/prompt/trust.go`) and gated by explicit user trust persisted in global config with `0600` atomic writes (`SaveGlobalConfig` / `AtomicWriteFile`, `internal/config/config.go:745-789`).
- **Shell & command execution:**
  - `agent_cmd` (global-only) splits on whitespace (`strings.Fields`) and invokes `exec.CommandContext(ctx, parts[0], parts[1:]...)` with no shell wrapper (`internal/server/server.go:3490`, `cmd/crit/cli_handlers_story.go:710`).
  - `open_cmd` (global-only) passes the URL as a single argv element; default opener invokes `open` / `xdg-open` / `rundll32`, with quote-escaped `powershell.exe` / `cmd.exe` fallbacks only on WSL (`internal/browser/browser.go`).
  - Finish hooks (`internal/hooks/run.go:61-65,98-103`) execute `file:` hooks directly and `inline:` hooks via `sh -c` (`cmd /c` on Windows), bounded by a 60s default timeout and gated by `EvaluateTrust`.
- **Browser, CSP, preview & DOM sanitization:**
  - Review pages emit a strict CSP (`internal/server/csp.go`) blocking remote images and media unless allowlisted in global `remote_images`, plus `Referrer-Policy: no-referrer`, `X-DNS-Prefetch-Control: off`, `X-Content-Type-Options: nosniff`, `frame-ancestors 'self'`, and hash-pinned inline scripts. Blocked remote images render as click-to-load placeholders inside a sandboxed `/remote-image` iframe (`sandbox allow-scripts`, opaque origin).
  - Markdown/comments pass through isolated `DOMPurify` instances (`web/comment-html.js`, `web/document-html.js`).
  - Static HTML/SVG previews under `/preview-content` send `Content-Security-Policy: sandbox allow-scripts allow-forms allow-modals allow-popups` (explicitly omitting `allow-same-origin`) so untrusted HTML cannot call `/api`, read repo files, or grant trust; `resolvePreviewAsset` (`internal/server/preview_handlers.go:88-115`) blocks dotfiles (`.env`, `.git/`) and re-checks containment after `filepath.EvalSymlinks`.
- **File / git / forge mutations:** `internal/vcs/` (`git`, `jj`, `sl`) is strictly read-only — zero mutating `exec.Command` calls found. Review state is stored under XDG state dir (`~/.local/state/crit/` or legacy `~/.crit/`), not inside the repo unless `--output .crit` is passed. Forge writes (`gh api` POST/PATCH/DELETE, `glab api` POST/PUT/DELETE) run only on explicit `crit push` / sync actions.
- **Telemetry & outbound network:** Zero telemetry/analytics code found. Default outbound traffic is limited to (1) a single startup release check to `https://api.github.com/repos/tomasz-tomczyk/crit/releases/latest` (`internal/server/server.go:484-490`, disable with `CRIT_NO_UPDATE_CHECK=1` or `no_update_check: true`), (2) Google Fonts allowed in review-page CSP (`fonts.googleapis.com` / `fonts.gstatic.com`), (3) user-triggered `crit share` / `crit auth` against `crit.md` or configured `share_targets`, and (4) user-triggered `gh`/`glab` sync.
- **Caveats:**
  1. **Project `.crit.config.json` merges live-mode cookie keys:** `live_cookie`, `live_cookie_file`, and `live_cdp_url` *are* merged from project config (`internal/config/config.go:385-391`), and `resolveCookieFilePath` / `readLiveCookieFile` (`internal/live/live_cookie.go`) do not confine `live_cookie_file` to the repo root. A malicious repo could point `live_cookie_file` at an arbitrary readable file or set `live_cdp_url` to read cookies from an open local Chrome DevTools port when a user runs `crit live <url>`. (Mitigated partially by `checkLiveCookiesExposure`, which refuses cookies on non-loopback or `--public-url` listeners.)
  2. **Live reverse-proxy relaxation:** For `crit live`, `makeModifyResponse` (`internal/live/proxy.go:177-178, 397-419`) intentionally strips upstream `Content-Security-Policy` and `X-Frame-Options`, drops `Domain` and `Secure` cookie attributes, and downgrades `SameSite=None` to `Lax`. Embedded agent JS/CSS and `/fonts/` also emit `Access-Control-Allow-Origin: *` (`internal/server/server.go:807,825,842,861`). Fine for trusted local dev servers on loopback; unsafe for untrusted upstreams or exposed hosts.
  3. **Startup update check on by default:** Calls GitHub Releases API unless `CRIT_NO_UPDATE_CHECK=1` or `no_update_check: true` is configured.
  4. **Unauthenticated when network-exposed:** If a user overrides the safety refusal with `--allow-unauthenticated-network`, anyone reaching the port can read review/repo files and post comments (including `agent_cmd` triggers).
  5. **Binary installs not audited here:** Upstream docs reference Homebrew, Go, Nix, AUR, and GitHub Releases; none were executed or attested in this review.

## Agent / harness compatibility

| Agent / harness | Support | Integration / lock-in | Tested? | Notes |
|-----------------|---------|-----------------------|---------|-------|
| `claude` | Compatible (full) | Plugin marketplace (`integrations/claude-code/`): `/crit`, `crit-cli`, `/crit-story` + `ExitPlanMode` `PermissionRequest` hook (`crit plan-hook`). Also `crit install claude-code` (skills only). | no | Only harness (with `codex`) that ships an automatic plan-mode hook; supports global-only `plan_approve_mode`. |
| `codex` | Compatible (full) | `integrations/codex/plugin/crit/`: `$crit`, `crit-cli`, `$crit-story` + `Stop` hook capturing `<proposed_plan>`. Also `crit install codex` (skills only). | no | Automatic proposed-plan hook mirrors Claude Code's plan review loop. |
| `agy` | Compatible (skills) | `integrations/antigravity/skills/{crit,crit-cli,crit-story}/` (`crit install antigravity`). | no | Skills-only integration; no automatic plan-mode hook. |
| `opencode` | Compatible (plugin + skills) | `integrations/opencode/`: commands, skills, and `plugin/crit.ts` (`experimental.chat.system.transform` + `tool.execute.before` toast/timeout). | no | TypeScript plugin shells out to `crit config` to conditionally inject sharing instructions only when `share_url` is set. |
| `omp` | Compatible (skills) | `integrations/omp/skills/{crit,crit-cli,crit-story}/` (`crit install omp`). | no | Skills-only integration; no automatic plan-mode hook. |
| Other agents | Compatible (CLI + skills) | Bundled integrations for Cursor, GitHub Copilot, Pi, OMO, Qwen, Hermes, Windsurf, Cline, Aider, Gemini CLI, Grok, Amp (`integrations/`), plus Docker bridge recipe. | no | Any agent able to run `crit` / `crit comment` and read stdout works via the standalone CLI. |

## Comparison vs Wave 1 & existing Review tools

- **vs `herdr-reviewr` (Wave 1, `persiyanov/herdr-reviewr`, ★1,070, MIT, `CONDITIONAL`, `REVIEW`):** Complementary rather than drop-in replacements. `herdr-reviewr` is a **terminal-native Rust TUI** locked into **Herdr 1** for live `Send` / `last turn` diffs — fast keyboard-only code review beside agent chat with zero browser hop, zero outbound update check, and no HTTP server surface, but diffs/markdown/files only. `crit` is a **browser-based Go server** covering **plans, multi-VCS diffs (`git`/`jj`/`sl`), static HTML previews, Excalidraw canvases, and live proxied web apps**, with persistent cross-round state, async `crit-web` sharing, bidirectional GitHub/GitLab sync, and first-class integrations across 17+ harnesses (no Herdr 1 dependency). `crit` brings a larger attack surface (local HTTP + reverse proxy + optional `agent_cmd`), which it defends thoughtfully.
- **vs `code-review` (Anthropic official plugin, `KEEP`, `MEASURED`):** Different layer entirely. `code-review` is an **automated LLM reviewer** (5 parallel agents + ≥80 confidence gate) that inspects an existing GitHub PR and posts a PR comment — token-heavy, GitHub-PR-only, no local working tree or human-comment loop. `crit` is a **human-in-the-loop review workbench** with zero LLM cost for normal review (only optional `crit story` spends tokens); they compose cleanly (`code-review` flags bugs on a PR, `crit` lets a human review plans, local diffs, and running apps before pushing).
- **vs `pr-review-toolkit` (Anthropic official plugin, `KEEP`, `MEASURED`):** Same distinction. `pr-review-toolkit` ships 6 LLM subagents (`code-reviewer`, `silent-failure-hunter`, `comment-analyzer`, `pr-test-analyzer`, `type-design-analyzer`, `code-simplifier`) that generate prose findings against a git diff. `crit` provides the visual surface and structured feedback loop for *humans* reviewing agent output across plans, diffs, diagrams, and live apps.

## What worked

- **Broadest review surface in the catalog:** Single local binary adapts its UI to markdown plans, code diffs (`git`/`jj`/`sl`), static HTML, Excalidraw scenes, and live dev servers (`crit live`).
- **Exceptionally thorough web/local-daemon security design:** Loopback default + explicit unauth-network refusal, DNS-rebinding & `Sec-Fetch-Site` CSRF checks, global-only dangerous config keys, combined SHA-256 trust gate for project prompts + hooks, opaque-origin preview sandboxing with symlink-resolved dotfile blocking, DOMPurify, and strict review-page CSP with click-to-load remote images.
- **Genuine multi-agent portability:** 17+ bundled integrations across `claude`, `codex`, `agy`, `opencode`, `omp`, and others, plus headless `crit comment` CLI.
- **Strong offline testability signal:** 775/789 frontend unit tests and 20/20 Python bench-compare tests ran cleanly offline in ~1.5s without installing anything, alongside 3,224 Go tests and 150 Playwright `.spec.ts` files in the repo.

## What didn't work or surprised us

- **Go binary not exercised here:** Without `go` on the host (and without downloading prebuilt binaries), `crit` CLI behavior, live-proxy rewriting, daemon reconnect, and plugin hooks were not tested end-to-end; 13/789 frontend tests also require `node_modules` (`shiki`, `@pierre/diffs`, `esbuild`, `markdown-it`).
- **Project config allows `live_cookie_file` / `live_cdp_url`:** Unlike `agent_cmd`, `remote_images`, and `share_targets`, the three live-cookie keys merge from repo-level `.crit.config.json` without confining `live_cookie_file` to the repo root.
- **Default startup update check** phones `api.github.com` unless opted out (`CRIT_NO_UPDATE_CHECK=1`).
- **Large surface & optional hosted coupling:** 3,759-line `internal/server/server.go`, optional `crit.md` sharing service (disable via `"share_targets": []`), and optional paid `crit story` CLI mode ($1–$1.40 self-reported on complex PRs with Opus).

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | + | 3,224 Go tests, 789 JS tests (775 passed offline), 20/20 Python tests passed, 150 Playwright `.spec.ts` files; round-to-round diffs and `crit comment` IDs avoid line drift. |
| Speed | neutral | Local binary avoids cloud round trips, though switching to a browser tab adds context-switch friction vs an in-terminal pane (`herdr-reviewr`). |
| Maintainability | + / mixed | Active maintenance (push 2026-12-22, ★1,455), modular `internal/` packages, thorough security comments; large `server.go` (3,759 LOC) and wide feature surface raise complexity. |
| Safety | + / mixed | Strong loopback, CSRF, DNS-rebinding, global-only config, SHA-256 prompt/hook trust gate, CSP, and opaque-origin preview sandbox; caveats on project-merged `live_cookie_file`/`live_cdp_url`, live-proxy header stripping, and default update check. |
| Cost Efficiency | + | Zero LLM spend for core plan/diff/live/preview review (unlike multi-agent `code-review` / `pr-review-toolkit`). Optional `crit story` CLI mode incurs separate LLM cost. |
| Verifiability | + | Full MIT source, explicit security comments in code, inspectable XDG review files, and reproducible offline JS/Python unit tests. |

## Verdict

**CONDITIONAL** — `adopt-if:` you want a **browser-based human review workbench** that covers plans, diffs (`git`/`jj`/`sl`), HTML previews, Excalidraw diagrams, and running dev apps across a multi-agent fleet (`claude`, `codex`, `agy`, `opencode`, `omp`, etc.) — and you are comfortable reviewing untrusted repos' `.crit.config.json` (or setting `CRIT_NO_UPDATE_CHECK=1`).

Well-engineered and clearly differentiated from both `herdr-reviewr` (Herdr 1 terminal diff pane, zero HTTP surface) and `code-review` / `pr-review-toolkit` (automated LLM PR reviewers). Held at `CONDITIONAL` (not `ADOPT`) because (1) evidence is `REVIEW` only — the Go binary, hooks, and live proxy were not built or run locally, (2) project `.crit.config.json` merges `live_cookie_file` and `live_cdp_url` without repo-root path confinement, and (3) the startup update check is enabled by default. Revisit for `ADOPT` after building/running the binary against a real plan + diff + live-mode loop (and verify `live_cookie_file` handling is tightened or scoped globally).

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [crit](https://github.com/tomasz-tomczyk/crit) | tool | Local single-binary Go review UI in the browser (MIT) — inline comments on plans, `git`/`jj`/`sl` diffs, HTML previews, Excalidraw scenes, and proxied live apps across 17+ agent harnesses | Human review of agent plans, diffs, diagrams, and running apps lacks a unified, structured inline-comment loop back to any coding agent | herdr-reviewr, herdr-hunk-diff, planrelay, code-review, pr-review-toolkit |
