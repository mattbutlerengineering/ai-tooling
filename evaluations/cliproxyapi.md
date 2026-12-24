# Evaluation: CLIProxyAPI

**Repo:** [router-for-me/CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI)
**Stars:** 61,209 | **Last updated:** 2026-12-23 (pushed) | **License:** MIT
**Last verified:** 2026-12-23
**Dev loop stage:** Implement (Dev Workflow)
**Layer:** Infrastructure
**Agents / harnesses:** claude, codex, agy, opencode, other

---

## What it does

Self-hosted Go proxy server (`v8.1.37`, commit `8dbe34f`, MIT) exposing OpenAI (including Responses and WebSocket/Realtime), Anthropic Messages, Gemini (including Interactions), Codex, and Grok-compatible HTTP endpoints backed by multiple OAuth CLI accounts or API keys with round-robin load balancing, failover, and quota cooldowns.

Mechanically, `./CLIProxyAPI` (built from `cmd/server/`) serves all API surfaces on a single listener (default port `8317`) with an optional Management API (`/v8/management`, with `/v0/management` deprecated for removal on 2027-01-01 UTC), a local `bbolt` KV store (`kv.db`) for thought-signature/session persistence (plus optional Postgres/Git/Object storage backends and a Home cluster mode), a dynamic C-shared plugin host (`sdk/pluginabi`, `sdk/pluginstore`), and an embeddable Go SDK (`sdk/cliproxy`). Unlike `free-claude-code`, it does **not** ship per-harness CLI launchers or messaging bots; clients point directly at the proxy's HTTP endpoints (or use third-party GUIs listed in the README such as EasyCLIProxyAPI, Quotio, VibeProxy, or CCS).

## How we tested it

**Evidence:** REVIEW

We did **not** compile, install, or run `CLIProxyAPI` (`go` is absent in this offline evaluation environment, and `go.mod` targets `go 1.26.10` with `CGO_ENABLED=1` and ~120 direct/indirect dependencies). No live OAuth flows, API keys, Docker builds, or network requests were exercised.

What we **did** perform locally (read-only against `/tmp/eval-drain/cliproxyapi`, without touching `~`):
- HIGH-RISK Safety Gate source audit covering `LICENSE`, `README.md`, `go.mod`, `config.example.yaml`, `Dockerfile`, `docker-compose.yml`, `internal/safemode/example_api_keys.go`, `internal/access/config_access/provider.go`, `sdk/access/manager.go`, `internal/api/server_middleware.go`, `internal/api/server_management.go`, `internal/api/handlers/management/{handler,api_tools}.go`, `internal/auth/{antigravity,claude,codex,xai,meta,kimi,googleultra,devin,copilot}/`, `sdk/auth/filestore.go`, `internal/logging/{request_logger_writer,request_logger_format}.go`, `internal/util/{provider,secret_redaction}.go`, `internal/pluginstore/`, and `internal/managementasset/updater.go`.
- Offline config, compose, shell, and Python script validation using `yq`, `shellcheck`, and `python3 -m py_compile`.
- Source inventory: 1,149 non-test `.go` files and 1,933 `*_test.go` files across `cmd/`, `internal/`, and `sdk/`.

```bash
git -C /tmp/eval-drain/cliproxyapi log -n 1 --oneline   # 8dbe34f (tag: v8.1.37) fix(antigravity,gemini): avoid sibling bypass signatures and tag stream diagnostics
which go || echo "no go"                                # no go (go.mod requires go 1.26.10)
yq eval '.' /tmp/eval-drain/cliproxyapi/config.example.yaml > /dev/null          # CONFIG_YAML_OK
yq eval '.' /tmp/eval-drain/cliproxyapi/docker-compose.yml > /dev/null           # COMPOSE_YAML_OK
yq eval '.' /tmp/eval-drain/cliproxyapi/docker-compose.cluster.yml > /dev/null   # CLUSTER_YAML_OK
shellcheck -S warning /tmp/eval-drain/cliproxyapi/docker-build.sh /tmp/eval-drain/cliproxyapi/.github/scripts/refresh-model-catalogs.sh   # 0 warnings
python3 -m py_compile /tmp/eval-drain/cliproxyapi/examples/plugin/scripts/*.py   # PY_COMPILE_OK
```

## Safety Gate audit

- **License:** Clean standard **MIT** (`LICENSE`, 22 lines; dual copyright notices for Luis Pater and Router-For.ME). Permissive for local, modified, and hosted use.
- **OAuth token storage, locking, and file permissions (strong):**
  - Across `internal/auth/{claude,codex,googleultra,kimi,meta,xai,vertex}/` and `sdk/auth/filestore.go`, credential directories are created with `0o700` and token JSON files are written atomically with `0o600` (`misc.WriteFileAtomic` or `os.CreateTemp` + `Chmod(0o600)` + `Sync`).
  - Codex refresh uses both an in-process mutex, an inter-process lockfile (`WithFileLock` in `internal/auth/codex/token.go:44`), singleflight dedup, and a file-backed refresh journal (`refresh_journal_file.go`) to prevent refresh-token races.
  - The repo does **not** silently harvest credentials from existing `~/.claude`, `~/.codex`, or `~/.gemini` directories; credentials are obtained through its own explicit `--*-login` OAuth flows or imported/uploaded via Management API.
- **Upstream OAuth credential extraction, cloaking, and TLS fingerprint spoofing (HIGH RISK):**
  - **Embedded OAuth client IDs and secrets:** Source embeds vendor CLI OAuth identifiers across six providers:
    - **Antigravity (`agy`):** `internal/auth/antigravity/constants.go:12-18` embeds **both** legacy consumer `ClientID`/`ClientSecret` (`1071006060591-...` / `GOCSPX-...`) and Unified `UnifiedClientID`/`UnifiedClientSecret` (`884354919052-...` / `GOCSPX-...`), plus `X-Aicode-Account-Track: consumer` for Cloud Code `v1internal` / `aicode.googleapis.com` endpoints.
    - **Claude (`claude`):** `internal/auth/claude/anthropic_auth.go:34-40` embeds Claude Code's public `ClientID` (`9d1c250a-e61b-44d9-88ed-5944d1962f5e`), redirect URI `http://localhost:54545/callback`, and defaults new OAuth logins (`oauth-include-create-api-key` nil → `true` in `config_types.go:175`) to request `org:create_api_key` alongside `user:profile user:inference user:sessions:claude_code user:mcp_servers user:file_upload`.
    - **Codex (`codex`):** `internal/auth/codex/openai_auth.go:29` embeds OpenAI Codex CLI's public `ClientID` (`app_EMoamEEZ73f0CkXaXp7hrann`) with `codex_cli_simplified_flow=true`.
    - **Others:** Grok CLI (`internal/auth/xai/types.go:19`), Meta (`internal/auth/meta/meta.go:35`), and Kimi (`internal/auth/kimi/kimi.go:28`). (`google-ultra` instead requires user-supplied client ID/secret.)
  - **Active client impersonation / anti-detection:** Unlike a plain OAuth client, `CLIProxyAPI` actively impersonates first-party CLI clients:
    - `internal/auth/claude/utls_transport.go` uses `github.com/refraction-networking/utls v1.8.2` with a `HelloCustom` TLS ClientHello spec engineered to be *"byte-identical to the captured native handshake"* of Claude Code 2.1.351 (Bun 1.5.0, BoringSSL), including manual ML-DSA TLS 1.3 signature scheme codepoints (`0x0904`–`0x0906`) and exact header ordering (`claudeOAuthInspectHeaderOrder`).
    - `internal/config/config_types.go:142-222` exposes `claude.cloak` and `ClaudeHeaderDefaults` (identity prompt, `cc_entrypoint` billing tag, User-Agent, `Anthropic-Beta` overrides, `stabilize-device-profile` OS/Arch pinning, `session-date-pin-days`).
    - Even the audited `HEAD` commit (`8dbe34f`) reads `fix(antigravity,gemini): avoid sibling bypass signatures and tag stream diagnostics`.
  - **Provider ToS implication:** Reusing personal/interactive CLI-subscription OAuth tokens to serve general-purpose OpenAI/Anthropic/Gemini API traffic — combined with hardcoded vendor client secrets, `org:create_api_key` scope expansion, and `uTLS` fingerprint spoofing — carries **elevated account-suspension and Terms-of-Service enforcement risk** across `claude`, `codex`, and `agy`.
- **Proxy bind, CORS, and auth defaults (HIGH RISK if misconfigured):**
  - **All-interface bind:** `config.example.yaml:31` defaults `server.host: ""` (binds IPv4 + IPv6 all interfaces on port `8317`).
  - **Fail-open empty `api-keys`:** `internal/access/config_access/provider.go:21-24` unregisters the provider when `api-keys` is empty, and `sdk/access/manager.go:47-51` / `internal/api/server_middleware.go:476-481` allow **all requests unauthenticated** ("legacy behaviour") when zero providers exist. Positively, `internal/safemode/example_api_keys.go` *does* block proxy routes (`403 unsafe_example_api_key`) if template keys (`your-api-key-1..3`) remain in config — though it does **not** catch empty `api-keys`.
  - **Constant-time auth mismatch:** Management key comparison uses `subtle.ConstantTimeCompare` (`handler.go:477,484`), whereas proxy client API key lookup uses a Go map lookup (`provider.go:93`).
  - **Permissive global CORS:** `internal/api/server.go:231` registers `corsMiddleware()` globally across the entire Gin engine, emitting `Access-Control-Allow-Origin: *` and echoing `Access-Control-Request-Headers` (`server_middleware.go:435-470`). There is no loopback `Host`/`Origin` CSRF guard like `free-claude-code`'s `admin_security.py`.
  - **Management API auth & silent remote override:** Disabled (`404`) when `management.secret-key` is empty and `MANAGEMENT_PASSWORD` is unset; `allow-remote: false` restricts access to `127.0.0.1`/`::1` with a 5-failure / 30-minute IP ban. **Subtle footgun:** setting the `MANAGEMENT_PASSWORD` env var sets `allowRemoteOverride = true` (`handler.go:88,424`), silently overriding `allow-remote: false`.
  - **Management API SSRF relay:** `POST /v0/management/api-call` (`internal/api/handlers/management/api_tools.go:100-258`) performs arbitrary server-side HTTP requests (`method`, `url`, `header`, `data`, `proxy_url`) with `$TOKEN$` substitution from any stored credential (`access_token`, `api_key`, `token`, `id_token`, `cookie`). No loopback/private/link-local IP blocklist or DNS pinning is applied (requires management key, but turns a leaked management key into both full credential exfiltration and SSRF).
- **Logging & secret redaction (mixed):**
  - Default `request-log: false` and `logging-to-file: false` (`config.example.yaml:1492,1503`), though error logs are force-written up to `error-logs-max-files: 10`.
  - Headers are masked via `util.MaskSensitiveHeaderValue` (`internal/util/provider.go:232`) and query params via `MaskSensitiveQuery`. `util.RedactCredentialSecrets` (`internal/util/secret_redaction.go`) scrubs `ya29.*`, `1//*`, `sk-*`, and `plt=*` in Antigravity auth/executor error paths and diagnostics.
  - **Gap:** When `request-log: true` (or on forced error logs), `request_logger_writer.go:258,322,333` creates the `logs/` directory as **`0755`** and writes request/error log files as **`0644` (world-readable)** containing unredacted request/response bodies (prompts, code, pasted secrets) from `writeNonStreamingLogInput`.
- **Telemetry, background network fetches, plugins, and containers:**
  - **Telemetry:** No third-party analytics/crash-reporting SDKs (`posthog`, `sentry`, `mixpanel`, `amplitude`, `segment`) were found in `internal/`; `"telemetry"` hits are internal Home cluster latency/heartbeat RPCs (`internal/home/cluster_latency.go`).
  - **Background remote fetches:** By default, remote model catalogs are fetched and refreshed every 3 hours unless `--local-model` is passed (`config.example.yaml:11-17`), and the management control panel asset auto-updates from GitHub (`disable-auto-update-panel: false`, `internal/managementasset/updater.go:30`).
  - **Dynamic plugins:** Disabled by default (`config.example.yaml:1520`). The plugin store (`internal/pluginstore/checksum.go`) verifies SHA-256 checksums, which catches corruption/mismatch, but plugins are **unsigned in-process C-shared native libraries** with full access to memory and auth tokens.
  - **Docker posture:** `Dockerfile` runs as **`root`** (no `USER` directive) with `TZ=Asia/Shanghai`; `docker-compose.yml` uses mutable `:latest` with `pull_policy: always` and publishes all 6 ports (`8317`, `8085`, `1455`, `54545`, `51121`, `11451`) on all host interfaces (no `127.0.0.1:` binding).
  - **Commercial sponsor surface:** `README.md` prominently displays 13+ sponsored third-party API relay services and residential-proxy providers with affiliate/referral links. That does not affect code integrity on its own, but underscores the gray-area commercial relay ecosystem around the repo.

## Comparison vs. `free-claude-code` and `claude-code-router`

| Dimension | `CLIProxyAPI` (`v8.1.37`) | `free-claude-code` (`v6.20.1`, Batch 1) | `claude-code-router` (`3.1.3`) |
|-----------|---------------------------|----------------------------------------|--------------------------------|
| License | **MIT** | `AGPL-3.0-only` (GitHub `NOASSERTION`) | **MIT** |
| Runtime / stack | Go 1.26 (`CGO_ENABLED=1`), bbolt / Postgres / Redis | Python 3.14.10 (`uv`), FastAPI, SQLite | Node.js / npm package |
| Primary role | Multi-account OAuth + API-key proxy & embeddable Go SDK | Local proxy + 11 native per-harness launchers + Admin UI + bots | Rule-based gateway & transformers for Claude Code / multi-agent |
| Evidence level here | `REVIEW` (source only; `go` absent) | `REVIEW` (source + `compileall` + `--dry-run`) | `RUN` (20/20 mock fixture, 9.1 ms median) |
| Default bind / auth | `host: ""` (all interfaces); empty `api-keys` fails open; global CORS `*`; `safemode` blocks template keys | `127.0.0.1:8082`; `PROXY_AUTH_ENABLED=false` default with `"freecc"` token; loopback-only Admin CSRF guard | `127.0.0.1:3456`; rejects missing/wrong key with `401` |
| SSRF / egress defense | None on `POST /v0/management/api-call` (arbitrary URL + `$TOKEN$`) | DNS-pinned SSRF egress guard on `web_fetch` | Not audited for SSRF in prior run |
| OAuth / anti-detection | **High:** 6 hardcoded client IDs (incl. Google client secrets), `org:create_api_key` default scope, `claude.cloak` + `uTLS` fingerprint spoofing | **Moderate:** Codex CLI public client ID + Copilot SDK; no Claude subscription OAuth or `uTLS` spoofing | Not central (API-key provider config) |
| Log / secret hygiene | `0700`/`0600` auth files, header masking, `ya29.`/`sk-` error redaction; **but `0644` world-readable raw request/error logs** | `0700`/`0600` creds + `.env`, active child telemetry suppression | Provider keys kept in CCR; client holds CCR key |
| Unique risks | `uTLS` impersonation, ToS suspension risk, root Docker, `MANAGEMENT_PASSWORD` remote override, unsigned C-ABI plugins | Unconditional `--dangerously-skip-permissions` in Discord/Telegram bots; unchecksummed upstream agent installers | Breaking 2.x → 3.x config migration (old `Router` keys silently fail with 400); no default route |
| Verdict | `CONDITIONAL` (`adopt-if:`) | `CONDITIONAL` (`adopt-if:`) | `discovery-log` (needs real-model eval) |

## What worked (source-grounded)

- **Mature Go engineering & storage hygiene:** 1,149 non-test `.go` files backed by 1,933 `*_test.go` files, clean `0700`/`0600` atomic credential persistence, inter-process file locking and refresh journaling for Codex token rotation, and a well-structured embeddable Go SDK (`sdk/cliproxy`).
- **Thoughtful template-key guard:** `internal/safemode/example_api_keys.go` refuses to serve proxy routes when default `your-api-key-1..3` values are left in `config.yaml`.
- **Clean offline config/script validation:** `config.example.yaml`, `docker-compose.yml`, `docker-compose.cluster.yml`, shell scripts (`shellcheck` 0 warnings), and plugin example Python scripts all validate cleanly offline.
- **No analytics/phone-home SDKs** and SHA-256 verification for plugin store downloads.

## What didn't work or surprised us

- **Client-impersonation depth is far beyond a normal proxy:** Hardcoded Antigravity Google OAuth client secrets, default `org:create_api_key` scope on Claude OAuth, `claude.cloak` device-profile stabilization, and custom BoringSSL/Bun `uTLS` TLS ClientHello impersonation go well past standard API routing.
- **Insecure defaults compound easily:** `server.host: ""` + fail-open empty `api-keys` + global CORS `*` + `MANAGEMENT_PASSWORD` silently overriding `allow-remote: false` + `docker-compose.yml` publishing 6 ports as `root`.
- **World-readable request/error logs (`0644`):** Full prompts/responses hit disk unprotected on multi-user hosts when `request-log: true` or on upstream errors.
- **No SSRF guard on `POST /v0/management/api-call`:** A compromised management key grants arbitrary outbound HTTP requests with injected `$TOKEN$` values.
- **Unverified at runtime here:** Without `go 1.26.10` or live credentials, latency, streaming translation, tool-call fidelity, and refresh recovery were not executed.

## Agent / harness compatibility

| Agent / harness | Support | Integration / lock-in | Tested here? |
|-----------------|---------|-----------------------|--------------|
| Claude Code (`claude`) | adapter | Point `ANTHROPIC_BASE_URL` at proxy `/v1/messages` (no bundled launcher); also consumes Claude OAuth credentials with cloaking/`uTLS` impersonation | no |
| Codex (`codex`) | adapter | OpenAI Responses & WebSocket endpoints + `examples/claude-code-codex` recipe; consumes Codex OAuth credentials (`app_EMoamEEZ73f0CkXaXp7hrann`) | no |
| Antigravity (`agy`) | adapter | Gemini `generateContent` / `v1beta` / Interactions endpoints; consumes Antigravity OAuth credentials via hardcoded Google client IDs/secrets (`--antigravity-login`) | no |
| OpenCode (`opencode`) | adapter | Standard OpenAI / Anthropic / Gemini HTTP endpoints (no native launcher; external tools like Quotio/EasyCLIProxyAPI wire configs) | no |
| OMP (`omp`) | none | No OMP references or adapters found; would require manual raw HTTP endpoint configuration | no |
| Other agents | adapter | Compatible with any OpenAI/Anthropic/Gemini/Grok SDK or CLI via HTTP; Go SDK (`sdk/cliproxy`) for embedding; external wrappers (CCS, VibeProxy, Quotio, ProxyPal) | no |

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | neutral | Not built or executed (`go` absent); 1,933 `*_test.go` files exist, but runtime translation, streaming, and tool-call fidelity are unverified |
| Speed | neutral | Compiled Go proxy avoids Python GIL overhead and supports response compression and high-concurrency `commercial-mode`, but zero latency benchmarks were run here |
| Maintainability | + | Permissive MIT license, 1,933 test files, modular Go SDK (`sdk/cliproxy`), and clean offline YAML/shell/Python validation — though v0→v8 migration churn and 1,149 source files are substantial |
| Safety | - | Strong `0700`/`0600` token files, `safemode` template-key block, and zero analytics SDKs are outweighed by embedded vendor OAuth client secrets, `uTLS` fingerprint spoofing/`claude.cloak` ToS risk, fail-open empty `api-keys`, `host: ""` all-interface bind, global CORS `*`, `MANAGEMENT_PASSWORD` remote override, unguarded `api-call` SSRF relay, `0644` raw request/error logs, and root Docker |
| Cost Efficiency | neutral | Multi-account quota pooling and API-key routing mechanically support failover/spend distribution, but subscription-OAuth reuse is a ToS risk and no real cost data was measured |
| Verifiability | + | Full inspectable MIT source with 1,933 unit/integration test files, explicit config schema (`config.example.yaml`), and locally verifiable loopback HTTP traffic once compiled with Go 1.26.10 |

## Verdict

**CONDITIONAL** — `adopt-if:` you specifically need a high-concurrency Go multi-provider API-key proxy or embeddable Go SDK (`sdk/cliproxy`) **and** you harden it to official API-key / Vertex / OpenAI-compatible upstreams only:
1. Do **not** use the embedded CLI-subscription OAuth flows (`claude`, `codex`, `agy`, `xai`, `meta`, `kimi`), `claude.cloak`, or `uTLS` fingerprint spoofing on production or primary vendor accounts (high ToS / suspension risk).
2. Set `server.host: "127.0.0.1"`, configure strong random `access.api-keys` (never empty), keep `management.secret-key` empty or strictly local without `MANAGEMENT_PASSWORD` env override (to avoid exposing the unguarded `api-call` SSRF relay), pass `--local-model`, set `disable-auto-update-panel: true`, leave `request-log: false` and plugins disabled, and run non-root with `127.0.0.1:` port bindings if containerized.

If you want standard local API-key routing without OAuth-impersonation baggage, prefer **`claude-code-router`** (MIT, already `RUN` here on mock upstreams) or **`litellm`** (MIT); if you want bundled per-harness launchers with stronger local CSRF/SSRF defenses and can accept `AGPL-3.0-only`, compare **`free-claude-code`**. Promote this evaluation to `RUN` or `MEASURED` only after compiling `v8.1.37` with `go 1.26.10` and exercising API-key-only routes against local mock upstreams.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) | tool | Go proxy and SDK exposing OpenAI/Responses, Anthropic, Gemini, and Grok endpoints over API keys or multi-account CLI OAuth (⚠️ high-risk: embedded vendor client secrets, `uTLS`/cloaking ToS risk, `host: ""` / fail-open empty keys / `0644` logs defaults) | Need a fast, embeddable Go gateway or multi-account pool across OpenAI/Anthropic/Gemini protocols without per-harness Python wrappers | free-claude-code, claude-code-router, litellm, bifrost, 9routerx |
