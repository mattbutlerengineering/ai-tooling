# Evaluation: TokenEconomizer

**Repo:** [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer)
**Stars:** 9,666 | **Last updated:** 2026-12-18 (pushed) | **License:** MIT
**Last verified:** 2026-12-23
**Dev loop stage:** Implement / Verify (cross-session learning and per-call loop guard across the inner loop)
**Layer:** Infrastructure
**Agents / harnesses:** claude, codex, agy, opencode, omp, other

---

## What it does

Experience-driven black-box cost control plugin (MIT, Python 3.10+ stdlib-only, zero runtime dependencies) from UC Berkeley and Microsoft Research/Security that learns across sessions in a repository to cut coding-agent waste without modifying the agent itself.

Rather than compressing tool output inline (like `headroom`, `rtk`, or `context-mode`), TokenEconomizer operates across sessions through each agent's existing hook/extension surface and settings files using three independently toggleable mechanisms:

1. **Micro-skills** (default `off`; modes `envfacts` / `on`): extracts recurring repository environment facts (e.g., `pytest` missing → `python -m pytest`) from repeated failures across sessions (`envfacts`, LLM-free) and optionally a periodic model proposer (`microskills_propose_every=3`), injecting confirmed facts at `SessionStart` via `additionalContext` (or system-prompt section) and dropping contradicted ones.
2. **Tool pruning** (default `auto`; also `propose` / `off`): tracks tool usage across sessions using a machine-wide catalog (`refresh-catalog`) and removes never-used, non-protected tools after `toolprune_evidence=10` prompts across `toolprune_min_sessions=2` sessions (or `toolprune_sessions=5` sessions of any length), waiting `toolprune_quiet_minutes=60` idle before writing so warm prompt caches are not invalidated. Writes per-project entries only to `.claude/settings.local.json` (single tools on Claude Code), `.codex/config.toml` (capability packages on Codex), or `.github/copilot/settings.local.json` (`disabledMcpServers` on Copilot CLI), adds newly created files to `.git/info/exclude`, and supports `toolprune restore` so restored tools are never re-pruned.
3. **Failure-loop intervention / loop guard** (default `nudge`; or `off`): tracks per-turn tool calls and errors against a per-repository envelope learned from turns that "ended green" (`envelope_min_samples=5`). When a turn repeats failures or hits dense errors, a detached side call runs a judge model through the user's own agent CLI (or Apple's on-device `fm` model if `local_model=fm` on macOS 27). At confidence ≥ `0.7`, it injects a mid-turn redirect (`loopguard_nudges=1`); if still stuck, it notifies the user how to stop the turn rather than killing it.

All state stays local under `~/.tokeneconomizer` (`TOKENECONOMIZER_HOME`), created with `umask 0o077` / `0o700`. Every hook fails open (returns `{}` and appends to `errors.log`).

## How we tested it

**Evidence:** RUN

Hands-on offline evaluation in a fully isolated environment (`HOME=/tmp/eval-sandbox/home-tokeneconomizer`, isolated `XDG_*` vars, dedicated `TOKENECONOMIZER_HOME`). We did **not** install the plugin into a live agent harness (`claude`, `codex`, `agy`, `opencode`, or `omp`), did **not** touch real user config directories, and made **no** live LLM/API calls. Accordingly, the paper's headline claims (18.4–30.9% lower mean cost across 5 agent–model combos on 277 SWE-Bench tasks, cheaper in 30/30 repo × combo cells, Pass@1 up in 4/5, Web-Bench 16–21% lower, CredData/ReposVul 6–20% lower) are the **authors' reported results**, not measured here.

What we executed hands-on:

1. **Safety Gate source audit** before running code: inspected `README.md`, `pyproject.toml`, `docs/PLUGIN.md`, `docs/ARCHITECTURE.md`, `.claude-plugin/marketplace.json`, `plugin/.antigravity-plugin/plugin.json`, `plugin/package.json`, `plugin/hooks/hooks.json`, `plugin/scripts/{te,te-hook,te-hook.cmd,te_bootstrap.py}`, `tokeneconomizer/plugin/{config,denylist,feedback,hosts,paths,sidecall,toolcheck}.py`, and `tokeneconomizer/toolprune/tools.py`, plus repo-wide greps for network/credential/subprocess calls.
   - Confirmed **zero external runtime dependencies** (`dependencies = []` in `pyproject.toml`).
   - Confirmed **only one outbound HTTP call** in `tokeneconomizer/`, `plugin/`, and `scripts/`: `tokeneconomizer/plugin/feedback.py:210` (`urllib.request.urlopen`), strictly gated behind explicit user opt-in (`te feedback --send` or choosing Share), counts-only payload, disableable via `config set feedback=off --global`.
   - Confirmed **no credential reads or API keys** handled by the plugin; side calls shell out to the user's own signed-in agent CLI with `TE_SIDECALL=1` (recursion guard) and stripped tools/MCP/hooks where supported (`--tools "" --strict-mcp-config --safe-mode` on Claude Code, `--no-tools` on Pi and `omp >= 19.2.0`, read-only `--only-tools Read` on Droid, etc.).
   - Confirmed **symlink and parse-safety guards** in `denylist.py`: uses `O_NOFOLLOW`, `O_EXCL` temp files, refuses symlinked `.claude`/`.codex`/`.github` dirs or settings files, refuses invalid JSON, refuses git-tracked `.codex/config.toml`, validates TOML via `codex features list` before keeping edits, and guards `.git/info/exclude` against symlinked paths or redirected `.git` files.
2. **Offline test suite** (`pytest -q tests`): **2,314 passed, 40 skipped, 1 failed** out of 2,355 tests in ~63s on Python 3.14.6. The sole failure (`tests/test_feedback.py::test_send_posts_to_the_form_as_its_page_does`) failed with `[Errno 1] Operation not permitted` because the evaluation sandbox blocks loopback TCP to the test's `127.0.0.1` stub HTTP server.
3. **Standalone plugin bundle build** (`python3 scripts/build_plugin.py --out /tmp/eval-sandbox/te-dist`): succeeded cleanly and emitted a self-contained bundle with copied `lib/` and root `hooks.json` for `agy`.
4. **End-to-end `te` CLI and `te-hook` lifecycle test** in an isolated git repo with synthetic Claude Code JSONL transcripts:
   - Configured `microskills=envfacts`, `toolprune=propose`, `loopguard=off`.
   - Drove `SessionStart` → `UserPromptSubmit` → `PostToolUseFailure` (`pytest: command not found`, exit 127) → `PostToolUse` (`python -m pytest`, passing) → `Stop` → `te fold --session` across 4 sessions (`s1`–`s4`).
   - On `SessionStart` of session 5 (`s5`), `te-hook` emitted:
     ```json
     {"hookSpecificOutput": {"hookEventName": "SessionStart", "additionalContext": "# environment facts learned from earlier sessions in this repository\n- `pytest …` fails here with command not found; `python -m pytest …` works.\n"}, "systemMessage": "TokenEconomizer: added 1 learned fact(s) about demo-repo to this session's context (review with `/tokeneconomizer:microskills`)."}
     ```
   - `te microskills` reported `ACTIVE fire= 4/4 INJECTED form_repair:run_tests:pytest`.
   - `te status` priced the 4 sessions at `26.1k effective tokens, plugin overhead 0 (0.0%)`.
   - `te feedback --useful yes` (without `--send`) printed the exact counts-only line (`v1 agent=claude te=0.1.0 os=macos model=claude-sonnet-4-5 stack=other repos=1 days=1 sessions=4 prompts=4 tokens_per_session=6520 overhead_pct=0.0 microskills=envfacts toolprune=propose loopguard=off repomap=off shadow=0 facts_now=1 facts_sessions=0 facts_forgotten=0 tools_removed=0 tools_restored=0 tools_waiting=0 redirects=0 stuck=0 history_sessions=0`) and pre-filled Google Form URL.
5. **End-to-end `toolprune` propose → apply → restore test** with a seeded machine catalog at `hosts/claude/catalog.json` containing `["Bash", "Read", "Edit", "NotebookEdit", "TodoWrite", "WebSearch", "mcp__unused__search"]` and 2 synthetic sessions × 6 prompts using only `Read`:
   - Protected built-in/user-facing tools (`Bash`, `Edit`, `NotebookEdit`, `TodoWrite`, `WebSearch`) were **not** proposed despite going unused for 2 sessions / 12 prompts.
   - `mcp__unused__search` **was** proposed, written to `.claude/settings.local.json` (`{"permissions": {"deny": ["mcp__unused__search"]}}`) with `/.claude/settings.local.json` appended to `.git/info/exclude`, and cleanly removed back to `{}` by `te toolprune restore`.

## Test design

- **Task/corpus:** Full repo offline test suite (`tests/`, 2,355 tests) plus two synthetic git repositories driven with Claude Code-shaped hook payloads and JSONL transcripts (4-session `pytest` → `python -m pytest` micro-skills scenario; 2-session × 6-prompt unused-MCP tool-pruning scenario).
- **Baseline:** N/A for live LLM cost (no paid API calls executed; `RUN`, not `MEASURED`). For behavioral assertions: empty state before folding vs. post-fold `SessionStart` output, `settings.local.json`, and `.git/info/exclude`.
- **Harness(es) tested:** Standalone `plugin/scripts/te` and `plugin/scripts/te-hook` (Claude-format payload) under isolated `HOME` / `TOKENECONOMIZER_HOME` on macOS, Python 3.14.6. Not run inside a live agent harness.
- **Metric:** Offline test pass count (2,314/2,355, 40 skipped, 1 sandbox loopback error), bundle build exit code, exact hook JSON emitted, exact `settings.local.json` and `.git/info/exclude` mutations and restoration.
- **Reproduce:**
  ```sh
  git clone https://github.com/microsoft/TokenEconomizer
  cd TokenEconomizer
  python3 -m pytest -q tests
  python3 scripts/build_plugin.py --out dist/marketplace
  ```

### Test design — skills (required when Type is skill or plugin)

- **Triggering:** Not applicable in the skill-description sense for the runtime mechanisms: TokenEconomizer acts deterministically via lifecycle hooks (`SessionStart`, `UserPromptSubmit`, `PostToolUse`, `PostToolUseFailure`, `Stop`, `SessionEnd` on Claude-format hosts; `PreInvocation` on `agy`; extension events on Pi/`omp`/opencode/Hermes/dsh). Its slash commands / Codex skills (`status`, `microskills`, `toolprune`, `config`, `repos`, `feedback`) are explicitly invoked by name; the authors themselves note in `docs/PLUGIN.md` that natural-language triggering on Codex `gpt-5.4-mini` fired 0/6 times (so guides instruct using `$tokeneconomizer:status`). We did **not** run a live should/shouldn't-trigger eval inside any agent harness.
- **Output A/B:** Not run against a live LLM — no with/without token-cost or Pass@1 A/B delta was measured here. Deterministically, we verified `SessionStart` injects the exact learned fact (`additionalContext` added after 4 synthetic sessions vs. `{}` before folding) and `toolprune apply` adds/removes `mcp__unused__search` in `.claude/settings.local.json` cleanly.

## What worked

- **Cleanest security and dependency posture in its category.** Pure Python 3.10+ stdlib (`dependencies = []`), zero credential handling, `umask 0o077` private state root, symlink/TOCTOU-resistant writes (`O_NOFOLLOW`, `O_EXCL` temp files), fail-open hooks, and only one outbound HTTP call (`feedback.py`), strictly opt-in behind explicit Share/`--send`.
- **Real cross-session mechanism verified end-to-end offline.** Driving `te-hook` and `te fold` across 4 synthetic sessions learned `form_repair:run_tests:pytest` with zero LLM calls (`microskills=envfacts`) and injected it via `SessionStart` `additionalContext` on session 5.
- **Conservative, reversible tool pruning.** Protected built-ins and user-facing tools were left untouched even after 12 unused prompts; `mcp__unused__search` was proposed, applied cleanly to `.claude/settings.local.json` and `.git/info/exclude`, and fully reverted by `te toolprune restore`.
- **Honest cost accounting & self-overhead transparency.** Counts cache reads/writes separately, includes plugin side-call overhead in the session ledger, waits `toolprune_quiet_minutes=60` before modifying tool lists to avoid busting warm prompt caches, and separates `imported` history sessions from live ones.
- **Exceptional test coverage and cross-harness documentation.** 2,314/2,355 offline tests passed out of the box (1 sandbox loopback failure, 40 skipped), and `docs/PLUGIN.md` documents verified per-host quirks and limitations candidly instead of hiding them.

## What didn't work or surprised us

- **Highly asymmetric harness capability.** Tool pruning works only on Claude Code (single tools), Codex (capability packages), and Copilot CLI (whole MCP servers). Pi/`omp`, opencode, Cursor, Grok Build, Hermes, `agy`, Factory Droid, and dsh get **no tool pruning**. On `agy`, TokenEconomizer makes **zero** side calls (`agy` has no tool-less CLI mode), so both the paid proposer and the loop guard are disabled—only LLM-free `envfacts` works.
- **Hidden side-call quota risk when enabled.** While `microskills` defaults `off`, `loopguard` defaults `nudge` (on) and runs detached model calls through the user's own agent CLI whenever a turn looks stuck. On Codex, `docs/PLUGIN.md` notes each side call carries Codex's ~25k-token base prompt (mostly cached). Users on tight subscription quotas should watch `te status` overhead or set `loopguard=off` / `microskills=envfacts`.
- **`te feedback --useful yes` calls macOS `open` without checking if headless/non-interactive.** In our local CLI run it printed `(opened in your browser)` even though no interactive browser flow was requested (only `SSH_CONNECTION`/`SSH_TTY` suppresses `open`).
- **Feedback ask uses `Stop` hook continuation by default (`feedback=ask`).** After 10 sessions (3 acted, 7+ days), it continues a completed turn once so the model asks the user 3 questions (spending a turn unless disabled via `config set feedback=off --global`). No data is sent unless the user chooses Share, and the payload is counts-only, but quota-conscious users may want to disable it.
- **No independent live-session cost verification yet.** Paper results (18.4–30.9% on SWE-Bench) were measured on sequential benchmark tasks starting from empty state; real interactive developer sessions already split work into shorter turns and often reuse warm caches and existing `CLAUDE.md`/`AGENTS.md` instructions, which may shrink marginal gains.

## Agent / harness compatibility

| Agent / harness | Support | Integration / lock-in | Tested here? |
|-----------------|---------|-----------------------|--------------|
| Claude Code (`claude`) | native | Plugin marketplace + 6 hooks (`hooks/hooks.json`), slash commands, per-tool `permissions.deny` in `.claude/settings.local.json`, side calls via `claude -p --safe-mode` | no |
| Codex (`codex`) | native | Plugin marketplace + `hooks/codex-hooks.json` (trust-gated), `$tokeneconomizer:*` skills, capability toggles in `.codex/config.toml` (trusted projects only), side calls via `codex exec` (~25k base prompt) | no |
| Antigravity (`agy`) | partial | Experimental: root `hooks.json` (`SessionStart`, `PreInvocation`, `Stop`), bundle via `scripts/build_plugin.py`. LLM-free `envfacts` only; no loop guard, no tool pruning, no slash commands, no side calls | no |
| OpenCode (`opencode`) | partial | Experimental TS plugin (`plugin/opencode/tokeneconomizer.ts`) for 1.x/2.x; micro-skills + loop guard + side calls (`--pure`/`--standalone`), no tool pruning; slash commands on 2.x only | no |
| OMP (`omp`) | partial | Loads the Pi extension (`plugin/pi/tokeneconomizer.ts`); side calls supported only on `omp >= 19.2.0` (earlier builds leak MCP tools under `--no-tools`); no tool pruning | no |
| Other agents | partial | Native: Copilot CLI (MCP-server pruning only), Pi (no tool pruning). Experimental: Cursor Agent (macOS/Linux only, usage unavailable), Grok Build, Hermes Agent, Factory Droid (side calls opt-in), DeepSeek Harness (`dsh`, side calls opt-in) | no |

*(All `Tested here?` entries are `no` because we ran the standalone `te` CLI and `te-hook` dispatcher with synthetic Claude-format payloads in an isolated `HOME`, not inside any live agent binary.)*

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | + / neutral | Paper reports Pass@1 up in 4/5 agent–model combos (and −1.0 on Opus 4.8); conservative fact firing (≥3 sessions), protected work tools, and redirect-never-abort guard reduce regression risk, though unverified live here. |
| Speed | neutral | Detached `SessionEnd` folding and detached `te judge` keep hooks non-blocking; fewer failing loops and unused schemas may reduce turn latency, offset slightly by per-hook Python startup and occasional `SessionStart` context. |
| Maintainability | + | Zero runtime dependencies, clean `trace`/`ledger`/`domain`/`stage` separation, symlink-safe atomic config edits with `.git/info/exclude` hygiene, and 2,314 passing offline tests. |
| Safety | + | Strictly local state (`umask 0o077`), no credential handling, fail-open hooks, no tool-less bypass on `agy`/`omp <19.2.0`, and opt-in-only counts-only feedback POST. Main caveat: `microskills` derives injected context from command output a repo controls (hence default `off`). |
| Cost Efficiency | + | Core pitch, complementary to output compressors (`headroom`, `rtk`, `context-mode`, `caveman`): cuts unused tool schemas, repeated repo rediscovery, and failing loops. Paper claims 18.4–30.9% lower cost (not independently measured here); watch `loopguard`/proposer side-call spend on quota-limited plans. |
| Verifiability | + | Every action is inspectable and reversible via `te status`, `te microskills`, `te toolprune`, `te doctor`, and `errors.log`, with plugin side-call overhead accounted for in `ledger.jsonl`. |

## Verdict

**CONDITIONAL**

`adopt-if:` you work repeatedly across multiple sessions in the same repositories on **Claude Code**, **Codex**, or **Copilot CLI** and want fail-open, zero-dependency, reversible cost control (unused-tool/MCP pruning, failure-loop redirects, and optional repo micro-skills) that complements inline compressors like `headroom`, `rtk`, `caveman`, and `context-mode`. Start conservatively (`toolprune=propose`, `microskills=envfacts`, and `feedback=off` if you don't want `Stop`-hook prompts), then measure overhead via `te status` before enabling `toolprune=auto` or the paid `microskills` proposer.

Across a multi-agent fleet, single-harness lock-in is modest for `microskills=envfacts` and the loop guard, but tool pruning is limited to Claude Code, Codex, and Copilot CLI, and `agy` currently gets LLM-free `envfacts` only. Skip it if you mostly do one-off tasks in fresh repos (where cross-session learning cannot amortize) or rely strictly on `agy`.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | plugin | Experience-driven black-box cost-control plugin (MIT, Python stdlib-only) from UC Berkeley/Microsoft cutting coding-agent waste across sessions via repo micro-skills, unused-tool pruning, and a failure-loop guard | Agents repeatedly rediscover repo quirks, send unused tool schemas every turn, and burn tokens in failing loops across sessions in the same repo | headroom, context-mode, rtk, caveman, lean-ctx, claw-compactor, token-diet, claude-context-optimizer |
