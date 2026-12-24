# Evaluation: Shift

**Repo:** [chen9965/shift](https://github.com/chen9965/shift)
**Stars:** 1,411 | **Last updated:** 2026-12-22 (pushed) | **License:** MIT
**Last verified:** 2026-12-23
**Dev loop stage:** Implement (also touches Verify via blind spec tests and Review via judge scoring)
**Layer:** Tooling
**Agents / harnesses:** claude, codex, agy, opencode, other

---

## What it does

Open-source coding-agent harness and parallel orchestration engine (MIT, `v0.4.0`, commit `3b5af3bd`) that runs **competing patches in parallel Git worktrees**, writes **independent tests from the contract alone** without seeing candidate patches, and uses a judge to compare diffs and test evidence before you apply a winning patch.

Mechanism:
- **Arena tiers (`src/server/team-plan.ts`, `src/server/team-arena.ts`, `src/server/teams.ts`):** After read-only scouting, **Arena Fast** (`--tier fast`, 5 seats / 3 waves / 2 isolated worktrees) pairs two competing patch strategies (minimal fix vs. edge-case fix) with an independent spec-test author and a judge. **Arena Full** (`--tier full`, 12 seats / 4 waves / 3 worktrees) adds a third candidate and a differential test author to surface inputs where candidates disagree. Supports resuming paused runs (`arena --resume RUN_ID`).
- **Four integration surfaces:** (1) stdio MCP server (`src/mcp/server.ts`: `shift_arena_solve`, `shift_parallel_run`, `shift_run_status`, `shift_connections`) backed by `node:sqlite`; (2) 3 portable `SKILL.md` skills (`skills/shift-arena/`, `skills/shift-parallel/`, `skills/shift-worktree-review/`); (3) local web workspace (`127.0.0.1`, Vue 3 bilingual EN/中文 UI); and (4) Electron desktop app (`desktop/electron/main.cts`) with OS credential storage.
- **Native CLI & 4-protocol model gateway:** Reuses signed-in Claude Code (`claude`), Codex (`codex app-server`), OpenCode (`opencode acp`), and Google Antigravity (`agy acp --sandbox`) clients (`src/server/runners.ts`, `src/server/connections.ts`), plus direct API routing (`openai-compatible`, `openai-responses`, `anthropic-messages`, `google-generative`) and local runtimes (Ollama, LM Studio, Magpie).
- **Employee-based Skill Market (`src/server/market*.ts`):** Discovers, commit-pins, and hires skill packs from `skills.sh`, GitHub repos, or local folders into a parallel team roster.

## Safety Gate audit

Static source audit of `package.json`, `SECURITY.md`, `scripts/{Install-Shift,Connect-Shift}.ps1`, `src/core/worktree.ts`, `src/mcp/{runtime,server}.ts`, `src/server/{approval-policy,api-model,connections,git,index,market-network,market-sources,provider-endpoints,runners,tools}.ts`, and `desktop/electron/main.cts` at commit `3b5af3bd` (`v0.4.0`):

- **Telemetry:** **Zero** external analytics/telemetry clients (`posthog`, `sentry`, `mixpanel`, `amplitude`). The only grep hits for `telemetry` in `src/` are internal per-hour commit timeline data (`src/core/state.ts`, `src/core/worktree.ts`) and explicit `telemetry: false` passed in `market-local.ts` / `market-sources.ts`.
- **Credentials & redaction:** Desktop Electron uses OS-encrypted `safeStorage.encryptString` / `decryptString` (`desktop/electron/main.cts:585-592`). Automated Windows setup (`scripts/Connect-Shift.ps1`) sends API keys via `--connect-stdin` rather than argv and zeroes the byte buffer in `finally`. Child commands run through `scrubCommandEnv()` (`src/server/approval-policy.ts:1078`, invoked at `src/server/tools.ts:326`), stripping keys matching `SENSITIVE_ENV_RE` (`_API_KEY`, `_SECRET`, `_TOKEN`, `_PASSWORD`, `OPENAI_*`, `ANTHROPIC_*`, `GEMINI_*`, `DEEPSEEK_*`, `GITHUB_TOKEN`, `AWS_SECRET`, `NPM_TOKEN`, etc.). `runnerEnv()` (`src/server/connections.ts:23`) deletes `CLAUDECODE` and stray API keys before spawning native subscriptions. `sameOriginFetch()` (`src/server/provider-endpoints.ts:127`) aborts cross-origin redirects (`redirect: 'manual'`). `api-model.ts:269` scrubs the active key literal from error messages.
- **Local web & Electron hardening:** Web server binds strictly to `127.0.0.1` (`src/server/index.ts:707`), enforces exact `Host` and `Origin` header matches (`:183, :187, :675-676`), issues `HttpOnly; SameSite=Strict` session cookies via one-time bootstrap tickets (`:214-216, :724`), and renders inline HTML previews inside an opaque-origin iframe (`:197-202`). Electron sets `sandbox: true`, `contextIsolation: true`, and `nodeIntegration: false` (`desktop/electron/main.cts:405-407`).
- **Approval policy vs. sandbox boundary:** `approval-policy.ts` enforces strict `Deny > Ask > Allow` precedence with non-bypassable `dangerous` guardrails (`rm -rf`, `git push --force`, `git reset --hard`, `git clean -f`, `sudo`, `curl | sh`, `chmod 777`, `~/.ssh`/`~/.aws`, `.env`/private-key writes, workspace escapes). **Important limit:** Shift has **no OS/container sandbox** (`bwrap`/`seatbelt`/Docker) — approved commands execute with the invoking user's full permissions (native `agy` is invoked with `--sandbox`).
- **Worktrees & isolation (`src/core/worktree.ts`, `src/server/git.ts`):** Validates worker IDs against traversal/Windows reserved names (`worktree.ts:47`), rejects symlinks via `lstat` (`:55-58`), verifies `refs/worktree/shift-owner` and admin `gitdir` backlinks (`:87-99`), and refuses dirty trees by default (`git.ts:40-49`, `worktree.ts:33`). Note: linked Git worktrees still share `.git/` metadata and object store.
- **Skill Market archive safety (`src/server/market-network.ts`):** Uses `credentials: 'omit'`, caps JSON at 4 MB, compressed tarballs at 64 MB, and unpacked output at 256 MB, and filters out non-regular/symlink entries, `.git`, traversal segments, and Windows reserved filenames before extraction.
- **Install scripts & registry discrepancy:** `scripts/Install-Shift.ps1` verifies `SHA256SUMS` before running the silent NSIS Windows installer (`/S /D=`). No `curl | sh` macOS/Linux installer exists. **Doc mismatch flagged:** `skills/shift-arena/SKILL.md` references the scoped package `@shift-run/cli` (via `npx`, **confirmed 404 on npm** by Detector A on 2026-12-23), whereas `README.md` uses the GitHub release tarball URL (`shift-run-cli-0.4.0.tgz`).
- **Config mutations:** Stores runtime state, worktrees, and SQLite DBs (`shift.sqlite`, `runtime-lock.sqlite`) under `SHIFT_DATA_DIR` (Windows default `%APPDATA%\Shift\data\mcp-runtime\`). Does not mutate `~/.bashrc`, `~/.zshrc`, or global harness configs unless the user explicitly runs `setup --install-skills` or adds MCP config.
- **Stale security doc:** `SECURITY.md` header still says `0.2.0 桌面 Harness` (behind `v0.4.0`).

**Safety Gate result:** **PASS** (clean security engineering for an unsandboxed desktop/MCP harness; zero telemetry, strong credential/env/redirect/CSRF/archive hygiene; callers must remember there is no OS/container sandbox for approved commands).

## How we tested it

**Evidence:** REVIEW

> **Source-grounded review — not run end-to-end hands-on.** The clone at `/tmp/eval-sandbox/shift` has no `node_modules/` and no built `dist/`, and this sandbox has no network access to fetch npm dependencies (`ai`, `@ai-sdk/*`, `tar`, `skills`, `ws`, `yaml`, `zod`, `typescript`, `esbuild`). In addition, `package.json` requires `node >=24.0.0`, whereas this host runs **Node v22.22.3** (where `node:sqlite` emits `ExperimentalWarning`). Therefore, the `v0.4.0` product CLI, MCP server, web UI, Electron app, and 13/15 test files were **not** executed. We *did* run the 1 dist-free/dep-free research test file and both offline benchmark-ledger recount scripts inside an isolated `HOME=/tmp/eval-sandbox/home-shift`.

```bash
# Offline research-harness unit test (no dist/ or node_modules/ required)
HOME=/tmp/eval-sandbox/home-shift node --test /tmp/eval-sandbox/shift/tests/swebench-pro.test.mjs
# -> 6 pass, 0 fail (71.95 ms)

# Offline historical ledger recounts (read-only verification of published tables)
HOME=/tmp/eval-sandbox/home-shift node /tmp/eval-sandbox/shift/experiments/swebench-pro/ledger.mjs
# -> Published rows: 48/51 94.12% | API list $32.53 total, $0.64/task | Go allowance $19.52 total, $0.38/task

HOME=/tmp/eval-sandbox/home-shift node /tmp/eval-sandbox/shift/experiments/terminal-bench-4.1/recount.mjs
# -> single 0/3 ($0.0718 list) | v5 2/3 ($1.0884 list) | v7 2/3 ($0.6100 list)

# Confirmed blocked offline (missing dist/ and npm deps):
HOME=/tmp/eval-sandbox/home-shift node --test /tmp/eval-sandbox/shift/tests/skill-market-ranking.test.mjs
# -> ERR_MODULE_NOT_FOUND: dist/server/market.js
HOME=/tmp/eval-sandbox/home-shift node --test /tmp/eval-sandbox/shift/tests/parallel-eval.test.mjs
# -> ERR_MODULE_NOT_FOUND: Cannot find package 'ws'
```

**Vendor benchmarks (NOT measured here):** `README.md` reports a historical **Arena v5** run on SWE-bench Pro V2 **HARD-51** (DeepSeek V4.1 Flash `1017`): **48/51 (94.12%)** at `$0.38`/attempt OpenCode Go allowance (`$0.64`/attempt API list), vs. a historical single-agent reference of **45/51 (88.24%)** (+3 tasks / +5.88 pp), plus a 3-task **Terminal-Bench 4.1** pilot (Flash `1214`): V5/V7 **2/3** vs. single agent **0/3**. Per Shift's own README: **neither benchmark was rerun on `v0.4.0`, raw patches and verifier logs are absent for HARD-51, and worker budgets differed on the Terminal-Bench pilot.**

## Test design

- **Task/corpus:** Full source checkout of `chen9965/shift` at commit `3b5af3bd` (`v0.4.0`, 92 `.ts`/`.cts`/`.vue` files across `src/` and `desktop/`, 15 test files under `tests/`, 3 `SKILL.md` packs).
- **Baseline:** N/A for `REVIEW` (no live multi-agent task A/B executed).
- **Harness(es) tested:** Standalone Node `v22.22.3` on 1 offline research test file (`tests/swebench-pro.test.mjs`) and 2 ledger recount scripts; no live agent harness (`claude`, `codex`, `agy`, `opencode`, `omp`) executed through Shift.
- **Metric:** Static Safety Gate checklist, exit codes/pass counts of offline scripts, and comparison against catalog incumbents.
- **Reproduce:** Clone `chen9965/shift` at `3b5af3bd` and run the three offline `node` commands above. For the full product build/test suite (unverified here; requires Node 24+ and network): `npm ci && npm test`.

## Overlap check vs. incumbents

- **vs `FreeHand` (`CONDITIONAL`, `RUN`, MIT):** Different layer and goal. FreeHand is a minimal *single-agent* Python harness (`~386`-token prompt, 1 `bash` tool, model-edited `transcript.json`, zero approval prompts). Shift is a *multi-agent competing-patch Arena* with blind spec tests, a `Deny > Ask > Allow` approval engine, `scrubCommandEnv()`, MCP server, and desktop/web UI.
- **vs `claude-squad` (`KEEP` in eval / `CONDITIONAL` in `COMPARISON.md`, `RUN`, AGPL-3.0-only):** `claude-squad` is an interactive Go/tmux Bubble Tea TUI for juggling *separate* tasks side by side — no headless mode, no competing patches on one bug, no blind test writer or judge, and copyleft AGPL-3.0. Shift is MIT, headless-capable (`arena` / `mcp`), built for ambiguous single-bug races, and supports `agy` natively via ACP.
- **vs `sandcastle` (`CONDITIONAL`, `RUN`, MIT):** **Complementary on isolation vs. turnkey workflow.** `sandcastle` delivers far stronger OS/container sandboxing (`seatbelt()`, `bwrap()`, Docker/Podman, 6 cloud providers, read-only git control overlays, host-git config neutralization) and a programmatic TypeScript loop library — but lacks built-in `agy`/`omp` providers and leaves loop design to you. Shift ships **no OS/container sandbox**, but gives you a turnkey competing-patch Arena + blind spec tester + judge + MCP server with native `claude`, `codex`, `opencode`, and `agy` support.

## What worked

- **Unusually thoughtful security engineering for a desktop/MCP harness:** `scrubCommandEnv()`, `runnerEnv()` subscription hygiene, `sameOriginFetch()` redirect blocking, `safeStorage` OS vault, `Host`/`Origin` + `HttpOnly; SameSite=Strict` localhost auth, opaque-origin preview iframe, symlink-safe `market-network.ts` extraction, `refs/worktree/shift-owner` ownership checks, and strict `Deny > Ask > Allow` guardrails.
- **Distinct, high-signal verification mechanism:** Separating the *blind spec-test author* (sees only the contract) from competing patch authors directly targets the failure mode where one agent writes tests tailored to its own buggy patch.
- **Transparent benchmark caveats:** Shift's README explicitly notes HARD-51 raw patches/logs are missing, `v0.4.0` has not been re-benchmarked, and Terminal-Bench worker budgets differed — rare honesty alongside published recount scripts (`6/6` deterministic harness tests pass).
- **Strong multi-harness reach:** First-class runners for `claude`, `codex`, `opencode`, and `agy` (`acp --sandbox`) plus a standard stdio MCP server and 3 portable `SKILL.md` packs.

## What didn't work or surprised us

- **No OS/container sandbox:** Approved commands run with the invoking user's full filesystem/network permissions (unlike `sandcastle`'s `seatbelt()`/`bwrap()`/Docker). Git worktrees isolate *branches*, not processes or host files.
- **Node >=24 requirement blocked full offline verification:** Host Node `v22.22.3` emits `ExperimentalWarning` on `node:sqlite`, and missing `node_modules/`/`dist/` prevented running 13/15 tests, the CLI, MCP server, web UI, or Electron app.
- **Install-command drift & stale `SECURITY.md`:** `skills/shift-arena/SKILL.md` references `@shift-run/cli` (**confirmed 404 on npm**) while `README.md` uses a pinned GitHub Release `.tgz` URL; `SECURITY.md` still references `0.2.0`.
- **Single-data-dir lock & cost multiplier:** `arena` and `mcp` share `mcp-runtime` by default and cannot run concurrently without separate `--data-dir` paths; running 2–3 rival candidates + scouts + test authors + judge multiplies token/quota spend (`3–12` seats).
- **No `omp` runner** and **unverified `v0.4.0` product code:** No live end-to-end run against a real repo/model was possible offline.

## Agent / harness compatibility

> Per [ADR-0007](https://github.com/mattbutlerengineering/ai-tooling/blob/main/docs/adr/0007-multi-agent-harness-evaluations.md); distinguishes documented/source support from what was actually tested here.

| Agent / harness | Support | Integration / lock-in | Tested here? |
|-----------------|---------|-----------------------|--------------|
| Claude Code (`claude`) | native | Native runner (`-p --input-format stream-json --permission-prompt-tool stdio`), MCP server, `SKILL.md` pack | no |
| Codex (`codex`) | native | Native runner (`codex app-server`), `SKILL.md` pack, MCP client | no |
| Antigravity (`agy`) | native | Native runner (`agy acp --sandbox`), `SKILL.md` pack | no |
| OpenCode (`opencode`) | native | Native runner (`opencode acp`, no read-only plan mode — `runners.ts:448`) | no |
| OMP (`omp`) | none | No built-in runner or extension in `src/server/connections.ts` | no |
| Other agents | partial | Stdio MCP server (`src/mcp/server.ts`) + portable `skills/` (`shift-arena`, `shift-parallel`, `shift-worktree-review`) + 4-protocol API gateway (Ollama/LM Studio/Magpie) | no (only 1 offline research test + 2 recount scripts) |

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | + (design) | Competing patches + blind contract tests + differential tester target edge-case bugs; `swebench-pro.test.mjs` verifies deterministic arena orchestration (`6/6`). Vendor HARD-51 `+5.88 pp` is historical/unreproduced on `v0.4.0`. |
| Speed | - | Multi-wave `5–12` seat DAG adds latency vs. single-agent patching; vendor Terminal-Bench pilot took ~5–6× longer wall-clock than solo (`5,315–6,888 s` vs. `1,065 s` in `recount.mjs`). |
| Maintainability | + | Clean TypeScript architecture (`src/core`, `src/server`, `src/mcp`, `src/shared`) and explicit ownership refs, though `SECURITY.md` and `SKILL.md` install strings lag `v0.4.0`. |
| Safety | + (no OS sandbox) | Clean Safety Gate pass: zero telemetry, `scrubCommandEnv()`, `sameOriginFetch()`, `safeStorage`, strict localhost CSRF/Host/Origin checks, symlink-safe tar unpacking, `Deny > Ask > Allow` redlines; **caveat:** no OS/container sandbox for approved commands. |
| Cost Efficiency | - | Parallel candidates multiply tokens (Terminal-Bench pilot: `16.2M–24.8M` tokens vs. `1.4M` solo in `recount.mjs`); vendor offsets this by routing workers to cheap models (`DeepSeek V4.1 Flash`). |
| Verifiability | + | Core strength: blind spec tests, differential matrices, saved receipts/diffs, worktree isolation, and offline ledger recount scripts make candidate selection auditable; raw HARD-51 patches/logs are absent. |

## Verdict

**CONDITIONAL** — `adopt-if: competing-patch-arena-with-blind-tests`

Shift (`v0.4.0`) earns a genuine niche distinct from `FreeHand` (single-agent minimal loop), `claude-squad` (interactive AGPL-3.0 tmux TUI for independent tasks), and `sandcastle` (OS/container sandboxing library with DIY orchestration): it is MIT-licensed, passed our Safety Gate cleanly (zero telemetry, strong credential/env/CSRF/archive hygiene), covers `claude`, `codex`, `opencode`, and `agy` natively, and operationalizes **competing patches + blind contract tests** behind one MCP server and desktop/web UI.

Keep it at **CONDITIONAL** (not `ADOPT`) because this is a **`REVIEW`** evaluation (`v0.4.0` product code was not built or run offline, Node 24+ is required), it provides **no OS/container sandbox** (pair with a container/VM on untrusted repos, or prefer `sandcastle` when hard isolation matters most), its `3–12` seat fan-out multiplies token spend, `omp` is unsupported, and its published benchmarks are historical research-runner records not rerun on `v0.4.0`. Adopt only when tackling ambiguous/high-stakes bugs where competing patches plus blind tests justify the overhead — and verify the install source directly before registering MCP.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [shift](https://github.com/chen9965/shift) | harness | MIT parallel coding-agent harness (`v0.4.0`) — runs competing patches in isolated Git worktrees, writes blind spec/differential tests, and judges diffs via MCP, CLI, web, or Electron desktop (`claude`/`codex`/`agy`/`opencode`) | Single-agent patches pass shallow tests while missing edge cases; parallel competing implementations separated by contract-only blind tests catch subtle defects | FreeHand, claude-squad, sandcastle, orca |
