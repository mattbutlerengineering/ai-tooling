# Evaluation: free-claude-code

**Repo:** [Alishahryar1/free-claude-code](https://github.com/Alishahryar1/free-claude-code)
**Stars:** 81,786 | **Last updated:** 2026-12-23 (pushed) | **License:** AGPL-3.0-only (⚠️ GitHub reports NOASSERTION due to 3-line header prepended above the standard AGPL-3.0 text in `LICENSE`)
**Last verified:** 2026-12-23
**Dev loop stage:** Implement
**Layer:** Infrastructure
**Agents / harnesses:** claude, codex, agy, opencode, other

---

## What it does

Self-hosted local Python proxy (`v6.20.1`, commit `7ac42fb`, AGPL-3.0-only) connecting 12 coding-agent harnesses and SDKs to 61 free, paid, subscription, and local LLM providers behind four unified API surfaces (`/v1/messages`, `/v1/chat/completions`, `/v1/responses`, and Gemini `generateContent`).

Mechanically, `fcc-server` runs a FastAPI/Uvicorn proxy on `127.0.0.1:8082` with a loopback-only Admin UI, SQLite session state (`~/.fcc/fcc.db`), and numbered multi-key/model fallback routing. Per-harness launchers (`fcc-claude`, `fcc-codex`, `fcc-agy`, `fcc-opencode`, `fcc-pi`, `fcc-cline`, `fcc-hermes`, `fcc-dsh`, `fcc-grok`, `fcc-muse`, `fcc-aider`) start the server if needed and launch the underlying CLI pointed at the local proxy using environment overrides or temporary session-only config files (`antigravity-settings.json`, `opencode.json`, `pi_extension.ts`). Optional components include IDE/desktop integrations (VS Code, Claude Desktop, Codex App, DeepSeek Desktop, JetBrains ACP), Discord/Telegram remote bots with local Whisper or NVIDIA NIM voice transcription, and optional RTK + Headroom token optimization.

## How we tested it

**Evidence:** REVIEW

We did **not** install or run this tool (`fcc-server`, the Admin UI, any harness launcher, or the 499-file pytest suite). In this offline evaluation sandbox, `pyproject.toml` pins `requires-python = "==3.14.10"`, `uv >= 0.13.7`, and 30+ runtime dependencies (including `fastapi`, `discord.py`, `python-telegram-bot`, `grpcio`, `nvidia-riva-client`, and `github-copilot-sdk`) that were not available offline; the local environment had Python 3.14.6, `uv` 0.11.6, and a Python 3.11 global `pytest` missing `pytest-asyncio`. No live API keys, OAuth flows, or network requests were exercised.

What we **did** perform locally (isolated `HOME=/tmp/eval-drain/home-free-claude-code`):
- Full Safety Gate source review of `LICENSE`, `README.md`, `pyproject.toml`, `scripts/install.sh` (2,065 lines), `scripts/uninstall.sh`, `api/admin_security.py`, `api/dependencies.py`, `runtime/web_tools/egress.py`, `config/settings.py`, `config/paths.py`, `harnesses/antigravity.py`, `cli/launchers/{claude,codex,agy,opencode,pi}.py`, `cli/managed/claude.py`, `providers/openai_codex/{login,auth,endpoint}.py`, `providers/github_copilot/{auth,login,sdk}.py`, and `messaging/platforms/telegram.py`.
- Static syntax compilation across all 467 Python source files (`compileall`) and POSIX shell syntax checks (`sh -n`) on install/uninstall/update scripts.
- Offline `--dry-run` invocations of `scripts/install.sh` and `scripts/uninstall.sh` inside the isolated `HOME`.

```bash
git clone https://github.com/Alishahryar1/free-claude-code
HOME=/tmp/eval-drain/home-free-claude-code python3.14 -m compileall -q /tmp/eval-drain/free-claude-code/src/free_claude_code   # COMPILEALL_OK (467 .py files; 499 test_*.py files present)
sh -n /tmp/eval-drain/free-claude-code/scripts/install.sh /tmp/eval-drain/free-claude-code/scripts/uninstall.sh /tmp/eval-drain/free-claude-code/scripts/update/fcc-update   # SH_SYNTAX_OK
HOME=/tmp/eval-drain/home-free-claude-code sh /tmp/eval-drain/free-claude-code/scripts/uninstall.sh --dry-run   # clean dry-run, no changes made
HOME=/tmp/eval-drain/home-free-claude-code sh /tmp/eval-drain/free-claude-code/scripts/install.sh --dry-run </dev/null   # printed plan; fetches unchecksummed upstream installers for selected absent agents
```

## Safety Gate audit

- **License (`NOASSERTION` resolved):** `LICENSE` contains the full GNU AGPL-3.0 text, matching `pyproject.toml` (`license = "AGPL-3.0-only"`) and `README.md`. GitHub flags it `NOASSERTION` because lines 1–3 prepend `Free Claude Code / Copyright (c) 2026 Ali Khokhar / SPDX-License-Identifier: AGPL-3.0-only` above the standard license preamble. Strong network-copyleft (`AGPL-3.0-only`) is fine for personal local use, but constrains modification/hosted redistribution.
- **Telemetry:** No analytics or phone-home SDKs (`posthog`, `sentry`, `mixpanel`, `amplitude`, etc.) appear in `src/` or `scripts/`. The code actively *disables* child telemetry: `DISABLE_TELEMETRY=1` for managed Claude (`cli/managed/claude.py:111`), `DSH_TELEMETRY_DISABLED=1` for DSH (`cli/launchers/dsh.py:104`), `enable_session_telemetry=False` for Copilot SDK (`providers/github_copilot/sdk.py:210`), and `RTK_TELEMETRY_DISABLED=1` in `scripts/install.sh`.
- **Strong local security primitives:**
  - `api/admin_security.py` enforces loopback client IP, loopback `Host` header, and loopback/empty `Origin` header on Admin routes (blocking DNS rebinding and cross-origin CSRF).
  - `runtime/web_tools/egress.py` guards `web_fetch` against SSRF by blocking `localhost`, `.local`, and non-global IPs, and pinning resolved `getaddrinfo` addresses to stop DNS rebinding.
  - `api/dependencies.py` compares proxy tokens in constant time via `secrets.compare_digest` (Bearer, `x-api-key`, `x-goog-api-key`, or `?key=`).
  - Credential files use restricted permissions: `env_migrations.py` chmods `.env` to `0o600`; `providers/openai_codex/auth.py` creates `~/.fcc/auth/` with `0o700` and writes `openai.json` atomically with `0o600`.
- **Key safety & ToS caveats found in source:**
  1. **Unconditional `--dangerously-skip-permissions` in managed bots:** `cli/managed/claude.py:142,154` passes `--dangerously-skip-permissions` to every managed Claude Code subprocess invoked by Discord/Telegram messaging bots. Access is gated by `ALLOWED_TELEGRAM_USER_ID` / `ALLOWED_DISCORD_CHANNELS` and scoped via `--add-dir` for `ALLOWED_DIR`, but any allowed remote message runs tool calls without interactive confirmation.
  2. **Proxy auth defaults off with a hardcoded default token:** `config/settings.py:439-446` defaults `PROXY_AUTH_ENABLED=false` and `ANTHROPIC_AUTH_TOKEN="freecc"`. While `HOST` defaults to `127.0.0.1`, there is no hard startup refusal if a user sets `HOST=0.0.0.0` without enabling `PROXY_AUTH_ENABLED=true` (Admin UI remains loopback-only).
  3. **OAuth / subscription ToS gray area:** Despite the README claiming "FCC follows provider TOS", `providers/openai_codex/login.py:19-20` embeds OpenAI's Codex CLI public OAuth client ID (`app_EMoamEEZ73f0CkXaXp7hrann`, originator `codex_cli_rs`) to obtain ChatGPT subscription tokens via PKCE and serve them through the proxy. `providers/github_copilot/` wraps Copilot CLI (`github-copilot-sdk>=1.0.34`, `mcp_oauth_token_storage="in-memory"`) for subscription models. The README also notes Kimi Code and QwenCloud Coding Plan are restricted to personal, interactive coding-agent use under vendor terms. Note that Anthropic is billed via a separate `ANTHROPIC_API_KEY` (not Claude subscription OAuth), and Antigravity (`fcc-agy`) redirects the CLI to FCC's local Gemini endpoint via session-only `--settings` and `GOOGLE_GEMINI_BASE_URL` (it does not extract Antigravity credentials for other tools).
  4. **Installer supply chain:** The README quick-start recommends `curl -fsSL ... | sh` from unpinned `main`. `scripts/install.sh` pins SHA-256 checksums for RTK release archives (good), but downloads and executes third-party agent installers (Claude, Codex, Pi, OpenCode, Hermes, Grok, Muse, Agy, `uv`) without checksum verification when absent.

## What worked (source-grounded)

- **Clean multi-harness architecture:** All 467 Python source files compile cleanly on Python 3.14.6, and the repo carries 499 `test_*.py` files plus `e2e/` and `smoke/` suites, `pyrefly` baseline checking, and `ruff` configuration.
- **Session-only, minimally invasive harness wiring:** `fcc-opencode` (`OPENCODE_CONFIG` + `OPENCODE_CONFIG_CONTENT`), `fcc-agy` (`--settings <temp>` + `GOOGLE_GEMINI_BASE_URL`), and `fcc-pi` (`-e pi_extension.ts`) avoid permanently overwriting user configs, and `fcc-claude` refuses to launch if existing `~/.claude/settings.json` or project `.claude/settings*.json` contain `ANTHROPIC_*` or `CLAUDE_CODE_USE_*` bypass keys.
- **Real defensive engineering:** Loopback-only Admin CSRF/DNS-rebinding guards, SSRF DNS-pinned egress validation, `0o600`/`0o700` credential storage, constant-time token comparison, and active telemetry suppression in child harnesses.

## What didn't work or surprised us

- **Strict runtime pinning blocks casual local testing:** `requires-python = "==3.14.10"` (exact patch pin) and `uv >= 0.13.7` reject slightly older Python 3.14.x / `uv` installs; dependency footprint is heavy for a local proxy (includes `discord.py`, `python-telegram-bot`, `grpcio`, `nvidia-riva-client`, `github-copilot-sdk`, plus optional PyTorch/Whisper extras).
- **Headline token/free-tier claims are unverified:** README claims "1.3B+ free tokens per month" and "up to 90% lower token usage" (via external tools RTK and Headroom, not FCC itself); neither is measured here, and free-tier quotas are vendor-controlled.
- **Crowded catalog overlap:** Overlaps directly with `claude-code-router` (MIT, already `RUN` on mock upstreams), `litellm` (MIT, `CONDITIONAL`), `bifrost` (Apache-2.0, `discovery-log`), `CLIProxyAPI` (MIT, ToS gray-area), `community-claude-code` (`NOASSERTION`), and `9routerx` (`NOASSERTION` / `SKIP`). FCC's differentiator is breadth of native per-harness launchers + built-in remote bots + local Admin UI, at the cost of AGPL-3.0-only licensing and a large Python surface.
- **License metadata quirk:** Prepending a 3-line header to `LICENSE` triggers GitHub `NOASSERTION`, even though the license is cleanly `AGPL-3.0-only`.
- **Managed bot risk:** Unconditional `--dangerously-skip-permissions` on Discord/Telegram-triggered Claude Code runs expands blast radius if a bot token or allowed channel is compromised.

## Agent / harness compatibility

| Agent / harness | Support | Integration / lock-in | Tested here? |
|-----------------|---------|-----------------------|--------------|
| Claude Code (`claude`) | native | `fcc-claude` launcher injects `ANTHROPIC_BASE_URL` / token; refuses conflicting `settings.json` keys; optional VS Code / Desktop / JetBrains ACP integrations | no |
| Codex (`codex`) | native | `fcc-codex` launcher writes temporary model catalog; optional VS Code / Codex App integration (`responses` view) | no |
| Antigravity (`agy`) | native | `fcc-agy` launcher passes session-only `--settings` JSON + `GOOGLE_GEMINI_BASE_URL` (requires `agy >= 1.5.9`); cleans up prior saved connections | no |
| OpenCode (`opencode`) | native | `fcc-opencode` launcher runs `--standalone` with temp `OPENCODE_CONFIG` + `OPENCODE_CONFIG_CONTENT` (requires OpenCode 2) | no |
| OMP (`omp`) | none | No `fcc-omp` launcher or OMP references found; would require manual raw HTTP endpoint pointing at `127.0.0.1:8082` | no |
| Other agents | native | Dedicated launchers for Pi (`pi >= 0.80.4` via bundled `pi_extension.ts`), Cline, Hermes, DeepSeek Harness, Grok Build, Muse Code, Aider, and VS Code Chat; raw `/v1/messages`, `/v1/chat/completions`, `/v1/responses`, and Gemini `generateContent` endpoints | no |

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | neutral | Not run against real or mock upstreams; 467 `.py` files compile cleanly and 499 test files exist, but runtime translation/tool-call fidelity is unverified |
| Speed | neutral | Python/FastAPI proxy adds an extra local hop and has no latency benchmarks measured here (unlike Go-based `bifrost` or `CLIProxyAPI`) |
| Maintainability | - | Heavy dependency graph (`discord.py`, `telegram`, `grpcio`, `github-copilot-sdk`), exact `python == 3.14.10` pin, and AGPL-3.0-only copyleft raise maintenance/compliance overhead versus smaller MIT gateways |
| Safety | neutral | Strong local protections (loopback Admin guard, SSRF egress pinning, `0o600` creds, `compare_digest`, zero telemetry) are offset by unconditional `--dangerously-skip-permissions` in messaging bots, `PROXY_AUTH_ENABLED=false` default with `"freecc"` token, unchecksummed upstream agent installers, and ChatGPT OAuth client-ID reuse |
| Cost Efficiency | neutral | Multi-provider fallback and free-tier routing can lower spend mechanically, but "1.3B+ free tokens/mo" and "90% lower tokens" (from external RTK/Headroom) are vendor/external claims not measured here |
| Verifiability | + | Source is inspectable, loopback proxy traffic and model fallbacks are easy to verify with local mock upstreams, and 499 unit/contract tests plus `e2e/` and `smoke/` suites are included |

## Verdict

**CONDITIONAL** — `adopt-if:` you want a single self-hosted multi-harness local proxy covering `claude`, `codex`, `agy`, `opencode`, and `pi` (plus fallback keys/models and a loopback Admin UI), can accept `AGPL-3.0-only` licensing and exact Python 3.14.10 / `uv >= 0.13.7` tooling, stick to API-key or local providers (avoiding ChatGPT/Codex OAuth client-ID reuse and interactive-only subscription terms), keep `HOST=127.0.0.1` (or enable `PROXY_AUTH_ENABLED=true` with a custom token), and leave Discord/Telegram managed `--dangerously-skip-permissions` bots disabled unless isolated in a sandbox.

If you only need API-key gateway routing without built-in per-harness launchers or bots, `litellm` (MIT) or `claude-code-router` (MIT, already `RUN` here on a mock fixture) have lighter licensing and fewer OAuth/bot caveats. Promote this review to `RUN` or `MEASURED` by installing in an isolated Python 3.14.10 environment and exercising `/v1/messages`, `/v1/responses`, and Gemini routes against local mock upstreams.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [free-claude-code](https://github.com/Alishahryar1/free-claude-code) | tool | Self-hosted Python/FastAPI proxy (AGPL-3.0-only; GitHub reports NOASSERTION from LICENSE header) routing 12 harnesses (`claude`, `codex`, `agy`, `opencode`, `pi`, …) to 61 free/paid/local/OAuth providers across Anthropic, OpenAI, Responses, and Gemini APIs, with Admin UI, fallbacks, and Discord/Telegram bots (⚠️ OAuth ToS gray-area on Codex/Copilot; bots pass `--dangerously-skip-permissions`) | Coding-agent CLIs are locked to vendor backends and break during outages; want one local proxy with session-only launchers, multi-key fallback, and cross-API translation | claude-code-router, CLIProxyAPI, litellm, bifrost, community-claude-code, 9routerx |
