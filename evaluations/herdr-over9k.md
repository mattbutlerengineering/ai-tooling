# Evaluation: herdr-over9k

**Repo:** [herunan/herdr-over9k](https://github.com/herunan/herdr-over9k)
**Stars:** 66 | **Last updated:** 2026-12-22 (pushed) | **License:** MIT
**Last verified:** 2026-12-23
**Dev loop stage:** Agent Orchestration
**Layer:** Tooling

---

## What it does

A Herdr layout (`herdr` 0.1.12+, MIT; local machine has `herdr 0.8.2`) plus seven standalone mods (23 bundled mod directories): multi-project/multi-agent Sidebar with Chat-or-CLI pane toggle, Launcher (`over9k-new-menu`), Simulator & Web Preview (`over9k-preview`), Agentic To-do (`over9k-todos` + `todo` CLI), prompt-by-prompt Timeline (`over9k-prompts`), local usage-limit display (`over9k-usage`), and Extensions manager (`over9k-extensions`). Targets Claude Code, Codex, Pi, Kimi Code, Antigravity, and local models.

## How we tested it

**Evidence:** MEASURED

**Full static Safety Gate code audit + isolated macOS standalone execution (never installed into real `~/.herdr` or `~/.claude`).** Shallow-cloned `herunan/herdr-over9k` to `/tmp/eval-herdr-over9k`, read every executable and config file (`install.sh`, `install.ps1`, `tools/*`, `tests/*`, all `*.sh`, `*.py`, `*.mjs`, `*.c`, `mod.json`, `servers.json`, `RECIPE.md`, and relevant `*.js`), then ran safe standalone scripts inside an isolated temp `HOME`/`XDG_DATA_HOME`/`XDG_CACHE_HOME` with synthetic fixtures. Did **not** touch live `~/.herdr`, `~/.claude`, or `~/.codex`, did **not** invoke live `hc` / `herdr-app`, and did **not** measure end-to-end token savings of the recap flow against a real expired-cache Claude session.

```text
# Unit tests
node --test tests/todo-core.test.js   # -> 19 passed, 0 failed (159.5 ms)

# Isolated install (no real ~/.herdr or ~/.claude touched)
sh install.sh --home $ISO/herdr-home --no-claude --yes
# -> Mods: 23 copied | Layout: over9k | Key bindings: added

# Isolated todo.sh on macOS (checking BSD sed `\|` BRE compatibility)
todo.sh add "Fix macOS sed bug"  # -> Added to .../proj: Fix macOS sed bug
todo.sh log on                   # -> Request logging: on
todo.sh log                      # -> Request logging: on  (worked on this macOS sed)

# prompts.py on synthetic 2-prompt Claude JSONL
prompts.py sess1.jsonl           # -> valid JSON with 2 prompts, reply, context/size fields

# claude-statusline.sh on synthetic JSON stdin (epoch resets_at)
claude-statusline.sh             # -> "Sonnet 4   context 42% (0/null)   5h 18% · 1h 57m   week 35% · 4d 1h"
```

## Test design

- **Safety gate (mandatory pre-install):** read every script/mod to enumerate external binaries, file reads/writes, network calls, credential reads, and macOS compatibility risks.
- **Standalone execution baseline:** run `tests/todo-core.test.js`, isolated `install.sh --home ... --no-claude --yes`, `todo.sh` (`add`, `log on`, `log`, list), `prompts.py`, and `claude-statusline.sh` on synthetic fixtures in a throwaway `HOME`.
- **Recap mechanism inspection:** trace the actual implementation of "token-saving recaps" in source rather than relying on README claims.

### Test design — skills (required when Type is skill or plugin)

- **Triggering:** not applicable as a skill-triggering pack — Over9k is a Herdr UI layout/mod bundle, not a model-invoked skill pack (its opt-in `CLAUDE.md`/`AGENTS.md` marker blocks are deterministic rules inserted only when enabled).
- **Output A/B:** unit/CLI checks ran deterministically on synthetic fixtures; end-to-end recap token-savings A/B against a live expired-cache session was not exercised here.

## Safety Gate code audit

**Safety Gate verdict: `PASS WITH CAVEATS`** — no malicious code, backdoors, hidden exfiltration, keylogging, or credential theft found. Verified `~/.claude/.credentials.json` and `~/.codex/auth.json` are **never read** anywhere in the repo. `prs.py` constrains GraphQL slug/number via regex; `agy-title.sh` sanitizes SQLite IDs with `tr -cd '0-9a-f-'`; `extensions.py` enforces an allowlist on `claude`/`codex` subcommands; `side.c`/`side.py` read only the modifier bitmask (`CGEventSourceFlagsState`) for push-to-talk.

**Files written/modified (opt-in unless noted):**
- `<herdrHome>/{mods/over9k*,layouts/over9k.{json,svg},keys.json}` (backups kept), plus `<herdrHome>/layouts/<name>.json` if Translucent is toggled.
- `~/.local/share/over9k/` (`source.json`, `todos/*.md`, `handoff.sh`, `resume.sh`, etc.) and `~/.local/bin/todo`.
- `~/.cache/over9k/` (`agents/*.json`, `usage/*.json`, `prs/`, `chat/*.pickle`, `preview-chrome/`, compiled `side`, etc.).
- `~/.claude/settings.json` (`hooks.UserPromptSubmit`, optional `statusLine`, `env.CLAUDE_HOOK`, `skillOverrides`, `permissions.defaultMode`), `~/.claude.json` (`projects[cwd].disabledMcpServers`), `~/.gemini/antigravity-cli/settings.json` (optional `statusLine`/`title`), `~/.claude/CLAUDE.md`, `~/.codex/AGENTS.md`, `~/.pi/agent/AGENTS.md`, `~/.kimi-code/AGENTS.md` (marker-delimited blocks).
- `<project>/TODO.md` & `.git/info/exclude` (when Sync is enabled).

**External binaries:** `git`, `jq`, `python3`/`python`, `claude`, `codex`, `pi`, `agy`, `kimi`, `gh`, `glab`, `herdr-app`/`hc`, `curl` (localhost only), `npx` (`serve-sim@0.1.49`), `node`, `adb`/`emulator`, `xcrun`, `sqlite3` (read-only), `ssh` (via `GIT_SSH_COMMAND` `BatchMode=yes`), `ps`/`pgrep`/`lsof`/`nc`, `osascript`/`defaults`/`plutil`/`cc`, clipboard/opener tools.

**Network calls:** no telemetry, no usage-limit API calls (usage is read strictly from local hook files and Codex session JSONL). External network calls are only `git fetch` (6h update check + 5m repo fetch), `gh`/`glab` CLI calls, `npx --yes serve-sim@0.1.49` (iOS preview only), `claude`/`codex` plugin/MCP commands, and whatever URL the user opens in Web Preview.

**Caveats to review before adopting:**
1. **Silent auto-hook mutation on startup:** `over9k/mods/over9k/main.js:368-375` automatically runs `setup.sh voice on` (setting `env.CLAUDE_HOOK` in `~/.claude/settings.json`) without asking if `/Applications/superwhisper.app/Contents/Resources/claude-hook` exists.
2. **Remote npm exec on iOS preview:** `over9k-preview/serve-sim.js:11` runs `npx --yes serve-sim@0.1.49` through a login shell.
3. **Arbitrary shell commands in `servers.json`:** `resume.sh:56` and `over9k-server-stop/main.js:20` run `sh -c "$start"` / `sh -c "$stop"` (ships empty `{}`).
4. **Local hygiene nits:** `chat.py:783` uses `pickle` for its local cache; `web.js:33` opens unauthenticated Chrome CDP on `127.0.0.1:19339`; `over9k-extensions/extensions.py:678` allows arbitrary extra args for `mcp add`; `over9k/main.js:569` runs `rm -rf "$HOME/.local/share/over9k"` on connected remote machines when toggling `handoffRule` off.
5. **macOS gaps (untested by author):** Linux `/proc`-based helpers (`codex.sh`, `SSH_PROCS`, `getent ahostsv4`, `agy-subagents.py` live check, `over9k-new-menu` Antigravity open-lock check) degrade or skip silently on macOS. Static inspection flagged BRE `\|` in `todo.sh:79-80`, though it passed on this macOS host's `sed`.

## What worked

- **Clean Safety Gate & zero credential theft.** Full read of all scripts/mods found no malicious behavior, no phone-home telemetry, and no reads of `~/.claude/.credentials.json` or `~/.codex/auth.json`.
- **Standalone architecture is genuinely modular.** The installer cleanly accepted `--home <iso> --no-claude --yes` (23 mods copied, zero writes outside the target dir); `todo-core.test.js` passed 19/19 in 159.5 ms; `prompts.py`, `todo.sh`, and `claude-statusline.sh` worked on macOS with synthetic fixtures.
- **Usage-limit visibility is zero-network.** Reads strictly from local statusline hook output and Codex JSONL `rate_limits`, avoiding API-key handling or polling endpoints.
- **Transparent "recap" mechanism.** Double-clicking the expired-cache badge (`freshStart()` in `over9k/mods/over9k/main.js:1039-1072`) sends `/rename [Cleared]`, `/clear`, waits for a new transcript, and instructs the fresh Claude session to read the tail of the old JSONL — simple and inspectable, no extra background LLM service required.

## What didn't work or surprised us

- **Silent `~/.claude/settings.json` hook mutation when Superwhisper is installed.** Surprising default behavior for a UI mod.
- **Recap is a session restart prompt, not a precomputed summary or deterministic extractor.** Token savings come from resetting expired prompt cache and asking the fresh session to read the tail of the JSONL; actual savings are unmeasured here and depend on how much of the old transcript the model reads.
- **Several Linux-only `/proc` code paths degrade silently on macOS.** Codex/SSH process discovery and Antigravity active-session filtering are reduced compared to Linux.
- **`claude-statusline.sh` expects numeric epoch `resets_at`.** ISO timestamps trigger a `jq` type error (minor — real Claude Code statusline payloads supply epochs).
- **Small repo (66 stars), single author, untested on macOS/Windows.** Complements rather than replaces `herdr` (Apache-2.0, ★24.4K), `herdr-gpui` (native GUI client), `herdr-kanso` (fixed-width row layout), and `herdr-hunk-diff` (inline hunk review).

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | neutral | `todo-core.test.js` 19/19 pass, isolated `install.sh` + `todo.sh` + `prompts.py` + `claude-statusline.sh` verified; Linux `/proc` paths degrade on macOS. |
| Speed | neutral | Unit tests ran in 159.5 ms; live multi-agent UI overhead not measured. |
| Maintainability | + / mixed | Modular 7-package split with clean `--home --no-claude` isolation and marker-delimited config edits, offset by 66-star single-maintainer bus factor and untested macOS/Windows paths. |
| Safety | mixed | Static audit `PASS WITH CAVEATS` — zero credential theft/exfiltration, but silent Superwhisper hook mutation (`main.js:368`), `npx --yes serve-sim@0.1.49`, unauthenticated local CDP (`19339`), `pickle` cache, and remote `rm -rf` on toggle-off. |
| Cost Efficiency | + (unmeasured) | `freshStart()` resets expired prompt caches by clearing and reading the old JSONL tail once; actual token savings vs manual hand-off were not benchmarked live. |
| Verifiability | + | Pure JS/sh/Python source with zero obfuscation, local-only usage files, and explicit marker blocks in modified config files. |

## Verdict

**CONDITIONAL** — `adopt-if:` you adopt `herdr` as your multiplexer, want standalone usage/timeline/sidebar visibility without telemetry, and disable or audit the Superwhisper auto-hook (`main.js:368`) and `npx --yes serve-sim@0.1.49` preview path before installing.

Full Safety Gate code read passed with caveats (zero credential theft, zero phone-home telemetry, clean `--home --no-claude` isolated install, 19/19 unit tests pass, standalone helpers verified on macOS). Complements rather than replaces `herdr`, `herdr-gpui`, `herdr-kanso`, and `herdr-hunk-diff`; keep `over9k-usage` / `over9k-prompts` / `over9k-todos` as the lowest-risk standalone trial before adopting the full layout. Not promoted to `STACK.md` because `herdr` itself is not yet in `STACK.md`, macOS `/proc` paths degrade silently, and recap token savings remain unmeasured live.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [herdr-over9k](https://github.com/herunan/herdr-over9k) | plugin | Herdr layout + 7 standalone mods (MIT) — multi-agent sidebar, chat-or-CLI view, simulator/web preview, agentic to-dos, prompt Timeline, usage limits, and cache-expiry recap restart | Running many coding agents across projects/machines lacks unified status, context/limit visibility, and cheap restart after prompt-cache expiry | herdr, herdr-gpui, herdr-kanso, herdr-hunk-diff |
