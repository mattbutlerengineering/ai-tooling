# Evaluation: reverse-api-engineer

**Repo:** [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer)
**Stars:** 8,605 | **Last updated:** 2026-12-23 (pushed) | **License:** MIT
**Last verified:** 2026-12-23
**Dev loop stage:** Implement
**Layer:** Tooling
**Agents / harnesses:** claude, codex, agy, opencode, other

---

## What it does

CLI tool and portable agent skill (MIT, Python 3.11+, `v0.19.0`) that captures real browser network traffic (via Playwright MCP, Chrome DevTools MCP, Vercel `agent-browser`, or manual Playwright) and uses a configured LLM/coding-agent backend to synthesize a typed API client in 10 languages — with optional CLI and stdio MCP server generation.

Mechanically, `reverse-api-engineer` (`rae`) separates **capture** from **engineering**:

- **Capture (`agent` or `manual`):** Records browser traffic either to a HAR file (`auto` via pinned `rae-playwright-mcp@0.0.9`, `agent-browser` via pinned `agent-browser@0.45.1`, or `manual` via optional `playwright`/`playwright-stealth`) or live without a HAR (`chrome-mcp` via pinned `chrome-devtools-mcp@1.12.0`, default for new configs — attaches to the user's running Chrome 146+ via `--autoConnect` or `chrome_browser_url`). No `mitmproxy` or custom TLS interception CA is used.
- **Engineering (`engineer`):** Feeds the captured traffic and prompt into one of eight internal SDK/CLI backends (`claude`, `opencode`, `codex`, `cursor`, `copilot`, `hermes`, `agy`, `antigravity`) to write a typed client in Python, JavaScript, TypeScript, Go, Java, C#, PHP, Ruby, C, or PowerShell (plus optional `cli.<ext>` and read-only-by-default `mcp_server.<ext>`). An opt-in `isolated` mode (`--isolated` / `RAE_ISOLATED=1`) reduces HAR traffic structurally in `traffic.py` (replacing header, cookie, query, and body values with placeholders/types) and sends it in a single request to a local, non-cloud Ollama model only.
- **Post-generation & scripting:** Runs `secret_scan.py` over generated output directories to catch leaked `.env` values, JWTs, bearer tokens, provider API-key prefixes, and anti-bot cookies, and exposes `--json`, `--json-stream`, `--no-interactive`, `--dry-run`, `list`, `show`, and `run` for wrapper agents (documented in `skills/reverse-api-engineer/SKILL.md`).

## How we tested it

**Evidence:** REVIEW

**Source-grounded review — not run end-to-end.** Full runtime dependencies (`claude-agent-sdk`, `httpx2`, `prompt-toolkit`, `questionary`, `watchdog`, `setproctitle`) were not installed in this offline sandbox, and no paid API keys, Chrome 146+ auto-connect browser, or live websites were exercised. All architecture, security, and compatibility findings come from inspecting the cloned repository at `/tmp/eval-sandbox/reverse-api-engineer` (commit `2fdabfa`, `pyproject.toml` `0.19.0`, pushed `2026-12-23`), supplemented by offline Python unit tests and basic CLI smoke checks in an isolated `HOME` / `RAE_HOME`. No registry install commands (PyPI/npm) were queried or verified online.

**Offline checks executed locally** (Python `3.11.4` via `/opt/homebrew/bin/pytest`, isolated `HOME=/tmp/rae-eval-home`, `RAE_HOME=/tmp/rae-eval-home/.reverse-api`):

- `pytest --noconftest -q tests/test_traffic.py tests/test_pricing.py tests/test_init.py tests/test_messages.py` → **`233 passed, 1 warning in 0.54s`**
- `pytest --noconftest -q -k "not test_the_cli_fails_a_run_whose_client_leaks_a_secret" tests/test_secret_scan.py` → **`107 passed, 4 deselected, 1 warning in 1.07s`**
  - The 4 deselected subprocess tests (`test_the_cli_fails_a_run_whose_client_leaks_a_secret[...]`) fail offline because the CLI exits before emitting JSON (`setproctitle` not installed).
  - Remaining test modules (including `test_config.py`, `test_isolation.py` CLI refusal tests, `test_node_packages.py`, and `test_chrome_mcp.py`) were not run to completion because `tests/conftest.py` imports `claude_agent_sdk` and several modules need uninstalled runtime deps (`questionary`, `httpx2`, `pytest-asyncio`, loopback sockets).
- CLI smoke checks via `python3.11 -m reverse_api.cli` (with `PYTHONPATH=src`):
  - `--help` → exit `0`, lists `agent`, `engineer`, `list`, `run`, `show`.
  - `--version` → `python -m reverse_api.cli, version 0.0.0.dev` (editable/uninstalled source; `pyproject.toml` declares `0.19.0`).
  - `--json-schema-version` → `1`.
  - `list --json` → `[]`.
  - `agent --prompt "capture example api" --url https://example.com --dry-run` (both standard and `RAE_ISOLATED=1`) → failed with `ModuleNotFoundError: No module named 'setproctitle'` at `cli.py:92`.

Note: these checks validate the pure-Python HAR reducer (`traffic.py`), secret scanner (`secret_scan.py`), pricing/message helpers, and top-level CLI parsing — they do **not** exercise live browser capture, HAR generation, LLM client synthesis, or generated-client execution, so `Evidence` stays `REVIEW`.

### Safety Gate audit (source-grounded)

| Area | Finding | Risk / Posture |
|---|---|---|
| **License & platform constraints** | MIT (`LICENSE`, `Copyright (c) 2025 kalil0321`). `pyproject.toml` pins explicit security floors (`cryptography>=50.0.0`, `anyio>=4.14.2`, `certifi>=2026.10.19`, `PyJWT>=2.15.0`, `python-multipart>=0.0.31`, `starlette>=1.3.1`, `urllib3>=2.8.0`, `requests>=2.33.0`, `aiohttp>=3.14.4`). README notes `cryptography` v49+ dropped Intel macOS and 32-bit Windows wheels. | Low (permissive OSS with proactive dep security floors; Apple Silicon macOS / Linux / Win64 only) |
| **Proxy / HAR capture & stealth** | **No `mitmproxy` or custom CA/TLS interception.** Captures via browser-native HAR recording (`record_har_path`, `record_har_content="embed"` in `browser.py:320,395`, `rae-playwright-mcp@0.0.9`, or `agent-browser` CLI). Default `agent_provider` for new configs is `chrome-mcp` (`config.py:103`), which attaches to the user's real Chrome (reusing live logins/cookies) and keeps **no HAR**. Manual mode (`browser.py:306-416`) copies the Chrome profile into a temp dir (cleaned in `finally`), applies `playwright-stealth` + custom `STEALTH_JS`, and passes `--disable-blink-features=AutomationControlled`, `--disable-client-side-phishing-detection`, `--password-store=basic`, `--use-mock-keychain`, and `ignore_default_args=["--enable-automation", "--no-sandbox"]`. | Medium (raw HAR embeds full bodies/cookies/tokens; manual stealth mode disables Chrome phishing detection and uses `playwright-stealth`; `chrome-mcp` operates inside the user's real signed-in Chrome) |
| **Credential, cookie & secret handling** | Captured raw HARs sit under `~/.reverse-api/runs/` (unless `-o` is set) and live credentials for generated clients go into `.env`. `secret_scan.py` (491 lines) scans generated outputs (pruning symlinks/FIFOs with `O_NOFOLLOW`/`O_NONBLOCK`, 2 MiB cap) for `.env` leakage, JWTs, Bearer tokens, AWS/GitHub/Slack/Google/API-key prefixes, URL userinfo/query secrets, credential literals, and anti-bot cookies (`cf_clearance`, `datadome`, `_abck`, etc.), masking secret values in findings. Opt-in `isolated` mode (`isolation.py`, `traffic.py`, `isolated_engineer.py`) is **fail-closed** on unreadable or duplicate-key `config.json` (`config.py:168-174, 217-220`), blocks non-`engineer` modes, strips traffic down to structural schemas before calling local Ollama (`trust_env=False`, `follow_redirects=False`), refuses cloud Ollama tags, and runs `secret_scan` before writing. **Cross-tool auth touches:** `codex_engineer.py:55-90` symlinks `~/.reverse-api/codex/auth.json` → `~/.codex/auth.json` (`cli_auth_credentials_store="file"`); `agy_engineer.py:92-119` mutates the user's `agy` MCP config to add/remove `rae-browser-<run_id>-<token>` during agent runs (visible to concurrent `agy` sessions). | Low–Medium (unusually strong output secret scanning and isolated mode; raw HARs and `chrome-mcp` sessions still carry live credentials unless isolated) |
| **Permission bypass & host execution** | Every agent backend auto-approves tool calls without prompts: Claude `auto_engineer.py:25` sets `permission_mode = "bypassPermissions"` (`engineer.py:323` defaults to `"acceptEdits"`); `agy_engineer.py:283` passes `--dangerously-skip-permissions`; Copilot sets `PermissionHandler.approve_all` (`copilot_engineer.py:229`); OpenCode auto-approves (`opencode_engineer.py:996`); Codex runs unsandboxed. `rae run` (`run_command.py`) executes **model-generated code directly on the host**. Opt-in generated MCP servers default to read-only unless `<PREFIX>_MCP_ALLOW_WRITES=1`. | **Medium–High** (unattended agent execution + host execution of model-written clients; review generated code before `rae run`) |
| **Telemetry & outbound network calls** | Zero analytics/telemetry SDKs in `src/` or `skills/` (`posthog`, `sentry`, `segment`, `mixpanel`, `amplitude`, `gtag`, `plausible`, `umami` absent). **Exceptions:** (1) `utils.py:201-215` calls `https://pypi.org/pypi/reverse-api-engineer/json` (2 s timeout, silent failure) on interactive REPL startup (`repl/app.py:979`); (2) `src/reverse_api/cursor_bridge/package-lock.json` pulls `@statsig/client-core@3.31.0` and `@statsig/js-client@3.31.0` transitively via `@cursor/sdk@1.6.1` (only installed when `sdk: "cursor"`); (3) `prompts/partials/_language_c.md:5-6` instructs C-language codegen to fetch `cJSON` v1.7.18 via `curl -fsSL` from `raw.githubusercontent.com/DaveGamble/cJSON`. | Low (clean core; minor PyPI update check and Cursor-only transitive Statsig dep) |
| **npm/npx auto-installs & supply chain** | `node_packages.py:32,155` installs exact-pinned packages (`rae-playwright-mcp@0.0.9`, `chrome-devtools-mcp@1.12.0`, `@opencode/cli@2.6.6`) with `--ignore-scripts`, `trusted_which` (excludes CWD), `python -P`, and file locking. **Weaker paths:** `agent_browser.py:236` auto-runs `npm install -g --yes <pin>` (no `--ignore-scripts`, mutates global npm prefix) when `agent-browser` is missing from PATH; `cursor_engineer.py:80` runs `npm install --no-fund --no-audit` (no `--ignore-scripts`) in `src/reverse_api/cursor_bridge/`. CI (`.github/workflows/ci.yml`) pins action commit SHAs, sets `permissions: contents: read`, uses `uv sync --all-extras --locked`, and runs `ruff`, `mypy`, and `pytest` across Python 3.11–3.13 × Linux/macOS/Windows. | Low–Medium (strong pinning on MCP servers; two npm install paths omit `--ignore-scripts`) |

## Test design

- **Task/corpus:** Source-grounded audit of `/tmp/eval-sandbox/reverse-api-engineer` (`2fdabfa`, `v0.19.0`) + offline pure-Python unit tests and CLI smoke checks in isolated `HOME`/`RAE_HOME`.
- **Baseline:** Catalog peers [`opencli`](opencli.md) (`discovery-log`, `SOURCE-ONLY`, Apache-2.0) and [`web2cli`](web2cli.md) (`discovery-log`, `SOURCE-ONLY`, MIT), plus internal provider [`agent-browser`](agent-browser.md) (`CONDITIONAL`, `RUN`).
- **Harness(es) tested:** None (standalone Python CLI/unit tests only; no agent harness drove RAE).
- **Metric:** Qualitative Security Gate / architecture review + offline pytest counts (`233/233` + `107/107` deselected-4) and CLI exit codes.
- **Reproduce:**
  ```sh
  # Offline unit tests that run without claude-agent-sdk / questionary / httpx2:
  HOME=/tmp/rae-eval-home RAE_HOME=/tmp/rae-eval-home/.reverse-api \
    PYTHONPATH=/tmp/eval-sandbox/reverse-api-engineer/src \
    pytest --noconftest -q tests/test_traffic.py tests/test_pricing.py tests/test_init.py tests/test_messages.py
  HOME=/tmp/rae-eval-home RAE_HOME=/tmp/rae-eval-home/.reverse-api \
    PYTHONPATH=/tmp/eval-sandbox/reverse-api-engineer/src \
    pytest --noconftest -q -k "not test_the_cli_fails_a_run_whose_client_leaks_a_secret" tests/test_secret_scan.py
  # Top-level CLI smoke check (agent --dry-run requires setproctitle):
  HOME=/tmp/rae-eval-home RAE_HOME=/tmp/rae-eval-home/.reverse-api \
    PYTHONPATH=/tmp/eval-sandbox/reverse-api-engineer/src \
    python3.11 -m reverse_api.cli --help
  ```
  Documented source dev run (from README; **not executed** offline because `uv.lock` deps are uncached): `uv sync && uv run reverse-api-engineer`. Registry install commands (`uv tool install`, `pip install`, `npx skills add`) are documented upstream in `README.md` but were **not** queried or verified offline.

## What worked

- **Unusually mature security engineering for an agentic scraping/codegen tool.** Fail-closed `isolated` mode (`isolation.py`, `traffic.py`, `isolated_engineer.py`), 491-line symlink/FIFO-safe `secret_scan.py`, explicit security floors in `pyproject.toml`, exact-pinned MCP packages with `--ignore-scripts` and CWD-free `trusted_which`, zero analytics SDKs in `src/`, and SHA-pinned 3-OS × 3-Python CI.
- **Genuinely multi-harness architecture.** Supports eight internal SDK/CLI backends (`claude`, `opencode`, `codex`, `cursor`, `copilot`, `hermes`, `agy`, `antigravity`) *and* ships a clean, well-scoped `SKILL.md` (`skills/reverse-api-engineer/SKILL.md`) driving `--json` / `--json-stream` / `--dry-run`.
- **No `mitmproxy` or custom CA requirement.** Uses browser-native HAR recording or Chrome DevTools MCP instead of installing root certificates on the host.
- **340 offline unit tests passed in 1.6 s total**, directly exercising the HAR structural reducer (`traffic.py`, 233 tests across 4 files) and credential scanner (`secret_scan.py`, 107 tests).

## What didn't work or surprised us

- **Offline `agent --dry-run` fails immediately on `setproctitle`.** Even `--dry-run` calls `_set_process_title()` (`cli.py:344`) before running checks, failing on minimal environments missing `setproctitle`.
- **Default `chrome-mcp` provider trades away HAR re-engineering and touches the user's real Chrome.** New configs default to `chrome-mcp` (`config.py:103`), which keeps no HAR (so `engineer <run_id>` exits `2` on those runs) and operates inside the user's signed-in browser session.
- **Broad auto-approved agent permissions plus host code execution.** All internal backends bypass approval prompts (`bypassPermissions`, `--dangerously-skip-permissions`, `approve_all`), and `rae run` executes generated clients directly on the host — meaning prompt injection from captured web pages/responses is a live threat surface on untrusted sites.
- **Two npm install paths skip `--ignore-scripts`.** Unlike `node_packages.py`, `agent_browser.py:236` runs `npm install -g --yes` and `cursor_engineer.py:80` runs `npm install --no-fund --no-audit` without `--ignore-scripts`.
- **Transitive Statsig telemetry dependency in Cursor bridge** (`@statsig/client-core` / `@statsig/js-client` inside `cursor_bridge/package-lock.json` via `@cursor/sdk@1.6.1`).
- **Minor platform/runtime side effects:** `agy_engineer.py` temporarily edits global `agy` MCP configuration (visible to concurrent sessions); `codex_engineer.py` creates a symlink to `~/.codex/auth.json`; `cryptography>=50.0.0` drops Intel macOS and 32-bit Windows wheels.
- **Not exercised end-to-end:** Live browser capture, HAR generation, LLM client synthesis, and generated client quality remain unverified here.

## Agent / harness compatibility

Distinguishes source-documented integration (both as a *callable CLI/skill* and via RAE's *internal `sdk` backends*) from what we actually tested here. No harness executed RAE during this review.

| Agent / harness | Support | Integration / lock-in | Tested here? |
|-----------------|---------|-----------------------|--------------|
| Claude Code (`claude`) | native | Default internal SDK (`claude-agent-sdk`, isolated `setting_sources: []`), plus portable `SKILL.md` (`skills/reverse-api-engineer/SKILL.md`) driving `--json`/`--json-stream` CLI | no |
| Codex (`codex`) | native | Optional internal extra (`openai-codex`), symlinks `auth.json` into `~/.reverse-api/codex`, plus portable `SKILL.md` / CLI | no |
| Antigravity (`agy`) | native | Internal CLI backend (`agy` on user login, mutates MCP config temporarily during `agent` runs) + optional `antigravity` SDK extra (`GEMINI_API_KEY`) + CLI/skill | no |
| OpenCode (`opencode`) | native | Internal server backend (pinned `@opencode/cli@2.6.6`, also bridges local Ollama), plus portable `SKILL.md` / CLI | no |
| OMP (`omp`) | partial | No internal `sdk` backend in RAE; can still invoke standalone CLI (`--json` / `--json-stream`) or load portable `SKILL.md` | no |
| Other agents | native | Internal backends for `cursor`, `copilot`, and `hermes` (`engineer`-only); standalone CLI + `SKILL.md` works from any shell-capable agent (Cursor, Gemini CLI, Pi, Amp) | no |

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | + (unverified) | Grounding generated clients in captured real network traffic avoids hallucinated endpoints, though live codegen accuracy was not exercised here. |
| Speed | + (unverified) | Automating browser capture + client generation replaces manual DevTools "Copy as cURL" glue; end-to-end runtime and token cost were not measured. |
| Maintainability | neutral | Emits standalone typed clients (10 languages) + optional CLI/MCP server with `.env` separation, but private undocumented web APIs and captured cookies inherently drift and expire. |
| Safety | neutral / mixed | Strong output secret scanner (`secret_scan.py`), fail-closed `isolated` mode, zero core telemetry, and no `mitmproxy` CA; offset by auto-bypassed agent permissions, default real-Chrome attachment (`chrome-mcp`), two npm install paths without `--ignore-scripts`, and host execution of model-written clients. |
| Cost Efficiency | + (unverified) | Compiling a site's HTTP API once avoids re-running browser-automation LLM loops on every subsequent call (similar pitch to `web2cli`); capture-time LLM cost was not measured. |
| Verifiability | + | Captures inspectable HAR files (on `auto`/`agent-browser`/`manual`), emits typed client code + `README.md` + `secret_scan` results, exposes `--json` (`schema_version: 1`) and `list`/`show`, and ships a 62-file test suite with 3-OS CI — though `chrome-mcp` runs drop the HAR and live client correctness still requires human/runtime verification. |

## Verdict

**CONDITIONAL** — `adopt-if: undocumented-web-api-client-generation` (pilot on a public non-sensitive site first or use `--isolated` + local Ollama for authenticated captures; always review generated code before `rae run`, and avoid installing globally where `agent-browser` auto-install is unwanted).

`reverse-api-engineer` is the strongest-engineered repo in this catalog's website-to-API/CLI cluster (`opencli`, `web2cli`): MIT-licensed, actively maintained (`v0.19.0`), genuinely multi-harness (8 internal SDK backends + portable `SKILL.md`), no `mitmproxy` root-CA setup, and standout defensive code (`secret_scan.py`, fail-closed `isolated` mode, SHA-pinned CI, `--ignore-scripts` MCP installs). It does **not** belong in the default dev-loop stack — most projects should use official APIs/SDKs, and unattended capture carries real prompt-injection, cookie-exposure, and permission-bypass risk (`bypassPermissions`, `--dangerously-skip-permissions`, `approve_all`, host execution of model-generated code). Because full runtime dependencies and live browser/LLM capture were **not** exercised in this offline review (`Evidence: REVIEW`), treat it as a strong conditional candidate — pilot hands-on on a single public site before adopting for recurring private-API work.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) | tool | CLI + portable agent skill (MIT) that captures browser network traffic (Playwright MCP, Chrome DevTools MCP, `agent-browser`, or manual Playwright) and generates typed API clients in 10 languages (+ optional CLI/MCP server), with fail-closed local Ollama `isolated` mode and output secret scanning | Integrating with a site that lacks a public API means manually copying cURL requests from DevTools and gluing together a fragile client; want repeatable capture-to-client generation grounded in real traffic | opencli, web2cli, agent-browser, rea |
