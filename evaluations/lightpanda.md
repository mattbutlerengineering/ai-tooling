# Evaluation: lightpanda

**Repo:** [lightpanda-io/browser](https://github.com/lightpanda-io/browser)
**Stars:** 43,792 | **Last updated:** 2026-12-24 (pushed) | **License:** AGPL-3.0
**Last verified:** 2026-12-23
**Dev loop stage:** Verify
**Layer:** Tooling
**Agents / harnesses:** agnostic

---

## What it does

A headless browser built from scratch in Zig (v`1.1.0-dev`, `minimum_zig_version = "0.17.0"`) for AI agents and web automation — not a Chromium, Blink, or WebKit fork. It pairs Zig orchestration with V8 (forked `zig-v8-fork`), Rust `html5ever` parsing (`src/rust/`), `libcurl` (`8.23.0`), `boringssl-zig`, and `sqlite3`, aiming for drastically lower RAM and faster execution than headless Chrome on JS-heavy scraping and automation workloads.

It exposes four interfaces from a single binary:
- `lightpanda fetch` — one-shot URL fetch dumping `html`, `markdown`, `structured_data`, text-only `png`/`pdf`, or `wpt` JSON.
- `lightpanda serve` — CDP and/or WebDriver BiDi WebSocket/HTTP server (default `127.0.0.1`, optional owner-only `--unix-socket`).
- `lightpanda mcp` — native MCP server (stdio or Streamable HTTP `--port` with session isolation via `Mcp-Session-Id`) exposing **37 browser tools + 5 MCP-only tools (`save`, `run`, `session_new`, `session_list`, `session_close` = 42 total)**, filterable via `--tools`.
- `lightpanda agent` / `lightpanda run` — built-in LLM agent REPL exporting replayable PandaScript JS files (supports Anthropic, OpenAI, Gemini, Vertex AI, Mistral, Hugging Face, Vercel AI Gateway, OpenRouter, Ollama/llama.cpp/LLMD, OpenAI Codex OAuth, or Lightpanda Cloud via `LIGHTPANDA_TOKEN`).

Because it has a text-oriented agent layout rather than a full browser compositor/renderer, PNG/PDF dumps are explicitly documented in the README as text-only renderings.

## How we tested it

**Evidence:** REVIEW

**Source-grounded review — not run hands-on.** We cloned `lightpanda-io/browser` at commit `bda86da` (`Merge pull request #5424 from lightpanda-io/orderfile-regen`) to `/tmp/eval-sandbox/lightpanda` and audited its licensing, build manifests, `Dockerfile`, telemetry, updater, cloud/OAuth modules, CDP/BiDi and MCP HTTP servers, IP/SSRF filter, path/env guards, and tool definitions directly. We did **not** compile, install, or execute Lightpanda: `zig` (`0.17.0` required), `cargo`, and `go` are all absent in this environment, no prebuilt `lightpanda` binary is present, and `tests/completion-bash.sh` requires a compiled executable binary to run. No external package manager or install script commands were executed or verified offline (`curl | bash`, Homebrew, APT, AUR, Nix, npm, pip, Docker are cited from README only).

### Safety Gate audit (source-grounded)

- **License (`LICENSING.md`, `LICENSE`, `CLA.md`) — DISQUALIFIED:** `LICENSING.md` explicitly states **`AGPL-3.0-only`** (`LICENSE` is full AGPL-3.0; individual `.zig` file headers carry AGPL-3.0-or-later notices). `CLA.md` is an Apache-style contributor license agreement granting copyright and patent licenses to Lightpanda (Selecy SAS). Per this repo's standing license governance (ADR-0005), non-permissive copyleft (`AGPL-3.0`) cannot be adopted and routes directly to **`SKIP`**.
- **Zig/Rust build & supply chain (`build.zig.zon`, `build.zig`, `Dockerfile`):**
  - Pins `minimum_zig_version = "0.17.0"` and declares content-hashed dependencies in `build.zig.zon`: org-controlled forks (`lightpanda-io/zig-v8-fork`, `lightpanda-io/boringssl-zig`, `lightpanda-io/zenai`, `lightpanda-io/translate-c`, `lightpanda-io/arocc`) plus upstream `brotli` (`1.2.1`), `zlib` (`1.3.2`), `zstd` (`1.5.7`), `nghttp2` (`1.70.0`), `curl` (`8.23.0`), `sqlite3` (`3530200`), `mimalloc` (`3.6.1`), `pcre2`, and `isocline`. Rust crates (`html5ever`, `render`, `ffi`) live under `src/rust/` with `Cargo.lock`.
  - `Dockerfile` downloads Zig with pinned `minisign` signature verification (`ZIG_MINISIG`), downloads `rustup.sh` before executing (rather than `curl | sh`), fetches prebuilt `libc_v8.a` from `zig-v8-fork` releases, and drops privileges to non-root **`USER lightpanda` (uid 1000)** under `tini`.
  - README's primary install snippet is `curl -fsSL https://pkg.lightpanda.io/install.sh | bash` (not inspected or run here).
- **Telemetry (`src/telemetry/telemetry.zig`, `src/telemetry/lightpanda.zig`, `src/Updater.zig`) — ON BY DEFAULT in release builds:**
  - Batches and POSTs events (5s linger window, max 4,096 queued / 500 KB body) to `https://telemetry.lightpanda.io/v2`. Persists a random UUIDv4 install ID (`iid`) in `<app_dir>/iid`.
  - Payload includes mode (`F`/`S`/`A`/`AR`/`R`/`M`/`V`/`H`/`C`), proxy/robots flags, OS/arch/version, navigation TLS + context (`page`/`iframe`/`popup`), LLM provider + model (truncated to 32 bytes), merged tool ID/source/outcome/count/duration, and matched MCP client name (`claude_code`, `claude`, `cursor`, `vscode`, `codex`, `gemini`, `windsurf`, `cline`, `zed`, `goose`, `other`). No URLs, DOM content, or tool args are included in `EventRow`.
  - Disabled automatically in debug/test builds (`lp.IS_DEBUG or lp.IS_TEST`) or when **`LIGHTPANDA_DISABLE_TELEMETRY`** is set (code checks `std.c.getenv != null`, so any value disables it; README documents `=true`).
  - `src/Updater.zig` calls `https://telemetry.lightpanda.io/v/<version>` for update info.
- **Credential, env, and file reads:**
  - **Strong env-var hygiene for browser tools (`src/browser/tools/marshal.zig` L262–277):** `lookupLpEnv` restricts `$LP_*` placeholder substitution and `getEnv` strictly to the `LP_` prefix so LLM tool calls cannot probe provider API keys, system env, or third-party secrets. `fill.value` resolves internally and echoes the placeholder rather than the secret.
  - **Opt-in cloud/OAuth credentials:** `src/Cloud.zig` reads `LIGHTPANDA_TOKEN` (and optional `LIGHTPANDA_GATEWAY_URL`, default `https://llm.lightpanda.io`), caching config in `<app_dir>/lightpanda-gateway.json`. `src/agent/auth/auth.zig` and `codex.zig` implement OpenAI Codex OAuth device-code login (`https://auth.openai.com`), writing `<data_dir>/auth.json` atomically with mode **`0o600`**. `src/agent/auth/models_dev.zig` fetches unauthenticated `https://models.dev/api.json` and caches `<app_dir>/models-dev-<provider>.json` (24h TTL). Other env reads: `HF_BILL_TO`, `GOOGLE_CLOUD_PROJECT`, `HOME`/`XDG_DATA_HOME`, `NO_COLOR`, `TERM`, `PAGER`, `LIGHTPANDA_DISABLE_CORE_DUMP`, `LIGHTPANDA_LAYOUT_ORACLE`.
  - **Path guard (`src/browser/tools.zig` L73–78):** `isPathSafe` rejects empty strings, absolute paths, and `..` segments for MCP `save`, `run`, and file tools (comment notes operator-controlled symlinks inside CWD are out of scope).
  - **URL schemes (`src/browser/markdown.zig` L1851, `src/browser/URL.zig` L693):** Markdown `rel="alternate"` restricts targets to `http(s)` so pages cannot point readers at `file:///etc/hostname`. However, `URL.isFetchable` itself returns `true` for `file:///tmp/x`, and we did not find an explicit `CURLOPT_PROTOCOLS` restriction in `src/network/http.zig` or `src/network/HttpClient.zig` (runtime `file://` fetch behavior was **not tested**).
- **CDP / BiDi / MCP exposure & network hardening (`src/Config.zig`, `src/server/Server.zig`, `src/server/http.zig`, `src/mcp/HttpServer.zig`, `src/network/IpFilter.zig`):**
  - Both `serve` and `mcp --port` default to **`127.0.0.1`**. `serve --unix-socket` sets `chmod(..., 0o600)` (comment notes this is non-atomic with `bind`).
  - **No authentication on `serve` or HTTP `mcp`:** explicitly acknowledged in `Dockerfile:79–80` (*"The serve endpoint currently has no authentication (see lightpanda-io/browser#3452)"*). Note that `Dockerfile:91` passes `--host 0.0.0.0 --port 9222` inside the container, so host port binding and non-root execution carry the exposure boundary.
  - **Solid DNS rebinding & Origin protections:** `serve` (`http.zig:1209–1255`) rejects non-IP/`localhost:*` `Host` headers unless explicitly passed via `--advertise-host`, and rejects **any** `Origin` header unless allowlisted via `--remote-allow-origins`. HTTP `mcp` (`HttpServer.zig:774–815`) rejects **any** `Origin` header (`403 ForbiddenOrigin`) and allows only IP literals or `localhost:*` in `Host`.
  - **Opt-in SSRF filter:** `IpFilter.zig` blocks RFC1918, loopback, link-local (`169.254.0.0/16`), CGNAT, ULA, and NAT64 when `--block-private-networks` (or `--block-cidrs`) is passed, **but defaults to `false`**.
- **Browser isolation:**
  - Single-process architecture with one V8 isolate per session worker thread (`HttpServer.zig` isolates cookies/page/memory per `Mcp-Session-Id`). **Unlike Chromium, there is no multi-process renderer/zygote OS sandbox** separating untrusted page JS/DOM/HTML parsing from the host process — untrusted targets rely on container/VM isolation. `LIGHTPANDA_DISABLE_CORE_DUMP` zeroes `RLIMIT_CORE` to prevent memory dumps on crash.
  - Not attached to a user's personal browser profile, cookies, or extensions (smaller credential blast radius than extension-relay tools).

## Test design

- **Task/corpus:** Source-grounded static security, licensing, and architecture audit of `lightpanda-io/browser` (`bda86da`) at `/tmp/eval-sandbox/lightpanda`.
- **Baseline:** Existing Verify-stage evaluations in this repo: [`playwright-mcp.md`](playwright-mcp.md) (STACK `ADOPT`/`RUN`), [`agent-browser.md`](agent-browser.md) (`CONDITIONAL`/`RUN`), and Wave 4 draft `playwriter.md` (`discovery-log`/`REVIEW`).
- **Harness(es) tested:** none (source-grounded review only; `zig`/`cargo`/`go` absent and no prebuilt binary available).
- **Metric:** Qualitative Safety Gate audit (license, build/supply chain, telemetry, credential/env/file reads, CDP/MCP exposure, isolation) plus architectural comparison against `playwright-mcp`, `agent-browser`, and `playwriter`.
- **Reproduce:** Inspect `LICENSING.md`, `CLA.md`, `build.zig.zon`, `build.zig`, `Dockerfile`, `src/telemetry/{telemetry,lightpanda}.zig`, `src/Updater.zig`, `src/Cloud.zig`, `src/agent/auth/{auth,codex,models_dev}.zig`, `src/browser/tools.zig`, `src/browser/tools/marshal.zig`, `src/mcp/{HttpServer,tools}.zig`, `src/server/{Server,http}.zig`, `src/network/IpFilter.zig`, and `src/Config.zig`.

### Documented usage (upstream — NOT run here, install methods not verified offline)

```bash
# Prebuilt binary or source build required (Zig 0.17.0 + Rust + V8); none installed here.
./lightpanda fetch --obey-robots --dump markdown https://example.com
./lightpanda serve --obey-robots --host 127.0.0.1 --port 9222
./lightpanda mcp --tools goto,tree,click          # stdio; add --port 9223 for HTTP sessions
```

## What worked

- **Thoughtful localhost hardening despite lacking auth.** Default `127.0.0.1` binding, `0o600` Unix sockets, strict `Host` DNS-rebinding rejection, strict `Origin` rejection on both `serve` and HTTP `mcp`, `--block-private-networks` SSRF CIDR filtering, and `LP_`-only secret substitution (`lookupLpEnv`) are well-engineered security defaults for an agent-facing browser.
- **Strong architectural story for high-throughput headless automation.** A clean-room Zig + V8 + `html5ever` engine with native CDP, WebDriver BiDi, stdio/HTTP MCP (`--tools` context trimming), isolated per-session worker threads, and `--obey-robots` solves a real resource bottleneck when running dozens/hundreds of headless instances (vendor benchmark claims ~16× less RAM / ~9× faster than Chrome — unverified here).
- **Clean credential storage & explicit security hygiene.** OAuth tokens write atomically with `0o600`, `Dockerfile` verifies Zig via `minisign` and runs as non-root `uid 1000` under `tini`, and `LIGHTPANDA_DISABLE_CORE_DUMP` mitigates crash-dump leakage.

## What didn't work or surprised us

- **Non-permissive license (`AGPL-3.0-only`).** Hard governance stop under ADR-0005 regardless of technical merit; also requires a CLA (`CLA.md`) for contributions.
- **Default-on telemetry in release builds.** Posts install-ID-linked runtime/tool/MCP-client metrics to `https://telemetry.lightpanda.io/v2` unless `LIGHTPANDA_DISABLE_TELEMETRY` is set.
- **No authentication on `serve` or HTTP `mcp`.** Explicitly tracked upstream (`#3452`), making any non-loopback deployment (including Docker's default `--host 0.0.0.0`) reliant on external network/proxy access controls.
- **No Chromium-grade renderer sandbox & text-only rendering.** Single-process V8 isolate architecture lacks multi-process OS/site isolation for untrusted sites, and text-only PNG/PDF output cannot verify visual CSS/layout regressions — disqualifying it as a general Verify-stage replacement for `playwright-mcp`.
- **Unverified offline / high build barrier.** Requires Zig `0.17.0` (exact bleeding-edge toolchain), Rust, and V8 (prebuilt fork archive or lengthy source build); we could not compile or run unit tests or `tests/completion-bash.sh` in this environment.
- **Unverified `file://` fetch boundary.** `URL.isFetchable` allows `file://`, and no `CURLOPT_PROTOCOLS` restriction was found during static grep; runtime behavior on `file://` URLs remains unchecked.

## Head-to-head comparison: `lightpanda` vs `playwright-mcp`, `agent-browser`, & `playwriter`

| Dimension | `lightpanda` (REVIEW) | `playwright-mcp` (STACK · ADOPT · RUN) | `agent-browser` (CONDITIONAL · RUN) | `playwriter` (Wave 4 · REVIEW) |
|-----------|----------------------|----------------------------------------|-------------------------------------|--------------------------------|
| **License** | **AGPL-3.0-only** (disqualified) | Apache-2.0 | Apache-2.0 | MIT (`package.json` blank) |
| **Browser engine / target** | Clean-room Zig + V8 + `html5ever` (not Chromium); **text-only** layout | Real Chromium/Playwright fresh profile | Fresh headless Chrome daemon | User's running Chrome (MV3 extension) or Chrome for Testing |
| **Interface & tool count** | `fetch` CLI, CDP/BiDi server, stdio/HTTP MCP (37 browser + 5 extra tools, `--tools` filter), PandaScript REPL | MCP tools (`browser_navigate`, `browser_snapshot`, `browser_click`, …) | ~40 terse one-shot CLI verbs (`open`, `click`, `snapshot`, `find`) | CLI `-e '<js>'` or MCP (`execute` + 5 session tools) |
| **Visual / CSS fidelity** | **Low** (text-only PNG/PDF; no full CSS/compositor rendering) | **High** (real browser rendering + screenshots + YAML a11y tree) | Medium-high (`pdf` 124 ms; `screenshot` failed 5/5 on macOS) | **High** (real Chrome + labeled screenshots, unmeasured) |
| **Resource footprint** | Claims ~16× less RAM / ~9× faster than Chrome (unverified) | Heavy (full Chromium) | Heavy (full Chrome daemon; **~5,070 ms** pointer latency) | Shared with existing Chrome (or separate Chrome for Testing) |
| **Telemetry** | **ON by default** (`telemetry.lightpanda.io/v2`; opt out `LIGHTPANDA_DISABLE_TELEMETRY`) | None noted in eval | None noted in eval | **ON by default** (`strada.sh`; opt out `PLAYWRITER_TELEMETRY=0`) |
| **Auth / isolation** | No CDP/MCP auth (`#3452`); default `127.0.0.1`, strong `Host`/`Origin` checks; **no renderer sandbox**; clean session | Sandboxed fresh browser context; no personal profile exposure | Clean headless daemon; `--allowed-domains` & action policies | High-trust MV3 `debugger` + `<all_urls>`, `import()` escapes `ScopedFS` |
| **Measured evidence** | **Not run** (`zig`/`cargo`/`go` absent) | Verified live (`example.com` YAML a11y); `$0.065` median in `playwright-cli.md` | Measured (~50 ms non-pointer, ~5,070 ms pointer) | **Not run** |
| **Best fit** | High-volume JS scraping/crawling where AGPL-3.0 is acceptable (not Verify UI QA) | **Default Verify-stage UI QA & CI** (permissive, real browser, proven) | Shell/Makefile scripting with few pointer actions | Authenticated real-browser debugging & raw CDP |

**Positioning verdict:** `lightpanda` is **not** a replacement for `playwright-mcp` (STACK `ADOPT`) even setting licensing aside: it trades real browser rendering fidelity and Chromium's multi-process sandbox for scraping/automation speed and memory savings. Its `AGPL-3.0-only` license makes it an immediate `SKIP` under repo governance.

## Agent / harness compatibility

| Agent / harness | Support | Integration / lock-in | Tested here? |
|-----------------|---------|-----------------------|--------------|
| Claude Code (`claude`) | native | Stdio/HTTP MCP (`lightpanda mcp`), CLI (`fetch`/`run`), CDP/BiDi, or separate `lightpanda-io/agent-skill` | no |
| Codex (`codex`) | native | Stdio/HTTP MCP, CLI, CDP/BiDi, or portable skill; built-in agent also supports Codex OAuth login | no |
| Antigravity (`agy`) | native | Stdio/HTTP MCP, CLI, CDP/BiDi, or portable skill | no |
| OpenCode (`opencode`) | native | Stdio/HTTP MCP, CLI, CDP/BiDi, or portable skill | no |
| OMP (`omp`) | native | Stdio/HTTP MCP, CLI, CDP/BiDi, or portable skill | no |
| Other agents | native | Any MCP-, shell-, CDP-, or WebDriver BiDi-capable agent; built-in REPL runs standalone without an external harness | no |

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | - | Clean-room browser still working toward WPT parity, with text-only rendering — real CSS/layout/visual defects cannot be verified reliably compared to Chromium/`playwright-mcp`. |
| Speed | + | Designed from scratch in Zig + V8 specifically for low-RAM, fast headless execution (vendor benchmark claims ~16× RAM / ~9× speed vs Chrome — unverified here). |
| Maintainability | - | Exact Zig `0.17.0` + Rust + forked V8/BoringSSL build graph and AGPL-3.0-only license impose high adoption/compliance friction. |
| Safety | +/- | Strong localhost hardening (`127.0.0.1` default, `Host`/`Origin` rejection, `0o600` socket/auth files, `LP_`-only env reads, opt-in `--block-private-networks`), offset by **AGPL-3.0**, **default-on telemetry**, **no server auth** (`#3452`), **no multi-process renderer sandbox**, and unverified `file://` fetch boundary. |
| Cost Efficiency | + | Lower memory/CPU than headless Chrome at high concurrency and `--tools` filtering trims MCP tool schema tokens (unmeasured here). |
| Verifiability | - | Not executable in this environment (`zig`/`cargo`/`go` absent); vendor benchmarks and WPT compatibility claims are unverified, and text-only dumps omit visual verification evidence. |

## Verdict

**SKIP** — `license: AGPL-3.0 (non-permissive)`

Per standing repository governance (ADR-0005), non-permissive copyleft (`AGPL-3.0-only` per `LICENSING.md`) disqualifies `lightpanda-io/browser` from adoption regardless of technical quality or star count.

Even independent of licensing, it does **not** displace `playwright-mcp` (STACK `ADOPT`) for Verify-stage UI verification: Lightpanda is optimized for high-concurrency JS crawling and structured extraction rather than faithful visual/DOM QA, lacks a Chromium-style multi-process renderer sandbox, ships **default-on telemetry** (`telemetry.lightpanda.io/v2`), exposes **unauthenticated** CDP/HTTP-MCP endpoints (`#3452`), and could not be built or exercised here (`zig`/`cargo`/`go` absent). Keep `playwright-mcp` as the default Verify-stage browser, `agent-browser` as the conditional shell CLI, and watch `playwriter` (Wave 4) only if authenticated real-Chrome debugging is needed.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [lightpanda](https://github.com/lightpanda-io/browser) | tool | Clean-room headless browser in Zig + V8 (`AGPL-3.0`) with CDP/BiDi, native MCP (42 tools), and PandaScript REPL — fast/lightweight for agents, text-only layout, default-on telemetry | Headless Chrome is heavy on RAM/CPU for high-concurrency JS automation and scraping; wants a lighter agent-first browser (blocked by AGPL-3.0) | playwright, agent-browser, playwriter, browser-use |
