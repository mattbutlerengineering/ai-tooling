# Evaluation: playwriter

**Repo:** [remorses/playwriter](https://github.com/remorses/playwriter)
**Stars:** 4,212 | **Last updated:** 2026-12-23 (pushed) | **License:** MIT
**Last verified:** 2026-12-23
**Last triaged:** 2026-12-24  <!-- triaged: bulk -->
**Dev loop stage:** Verify
**Layer:** Tooling
**Agents / harnesses:** agnostic (CLI + MCP server + portable `SKILL.md` for `claude`, `codex`, `agy`, `opencode`, `omp`, and other agents)

---

## What it does

Chrome extension, local relay daemon, CLI, and MCP server (CLI `0.16.0`, extension `0.0.181`) that lets coding agents control the user's **existing, already-logged-in Chrome profile** by executing stateful Playwright JavaScript snippets against a shared tab session.

Instead of spawning a clean headless Chromium instance per session (or exposing 15–50 narrow action tools), Playwriter attaches via Chrome's `chrome.debugger` API to user-selected tabs (and new tabs an agent opens in a visible Chrome tab group, default `playwriter`) and bridges CDP commands through a local WebSocket relay (`127.0.0.1:19988`, configurable via `PLAYWRITER_PORT`). Agents run arbitrary Playwright snippets via `playwriter -s <id> -e '...'` (CLI + `skills/playwriter/SKILL.md`, upstream's recommended path) or the MCP `execute` tool (plus `reset`, `session_list`, `session_new`, `session_update`, `session_delete`). It also supports direct CDP (`--direct`), headless Chrome for Testing, paid/external cloud browsers (`cloud login` via `better-auth` device auth), and opt-in browser sharing over Cloudflare Durable Objects (`wss://playwriter.dev/tunnel/{id}/upstream`).

## How we tested it

**Evidence:** REVIEW

**Source-grounded review — not run hands-on.** We cloned `remorses/playwriter` to `/tmp/eval-sandbox/playwriter` and audited its manifests, extension permissions, relay server, remote-control tunnel, VM executor, telemetry module, MCP server, CLI, and skill files directly. We did **not** install npm dependencies, build the extension or CLI, install the Chrome Web Store extension, or run live browser commands: neither `node_modules/` nor `playwriter/dist/` is present in the clone, this environment has no browser extension host to attach to, and we made no external registry installs (`playwriter` / `@playwriter/install-mcp` were read from upstream manifests/docs only, not verified against npm offline). Upstream's unit test suite (`vitest run -u`) could not be executed offline without `node_modules`.

### Safety Gate audit (source-grounded)

- **Chrome extension permissions (`extension/manifest.json`, v`0.0.181`):** Manifest V3 requesting `debugger`, `scripting`, `tabGroups`, `contextMenus`, `offscreen`, `clipboardWrite`, `storage`, `identity`, `identity.email`, and `webNavigation`, plus `host_permissions: ["<all_urls>"]` and an **isolated-world content script injected into `<all_urls>` at `document_start`** (`extension/src/content-script.ts`). The content script only tracks the last right-clicked element (`__playwriterContextTarget`) and renders closed-shadow-root toasts; `debugger` only attaches after clicking the extension icon/menu or to agent-created tabs. `identity` / `identity.email` read the Chrome profile email/ID to disambiguate profiles on the local relay (`extension/permissions.md` states they are not sent through the remote tunnel). Note: this is a **broad, high-trust permission surface** — `debugger` + `<all_urls>` yields full access to authenticated tabs, cookies, storage, network traffic, and JS execution on any attached site.
- **WebSocket / HTTP relay binding & local security (`playwriter/src/start-relay-server.ts`, `playwriter/src/cdp-relay.ts`, `playwriter/src/cli.ts`):**
  - The auto-started daemon (`start-relay-server.ts`) binds to **`127.0.0.1:19988`** (`RELAY_PORT`). The explicit `playwriter serve` command defaults `--host` to `0.0.0.0`, **but refuses to start on any non-loopback host without `--token` or `PLAYWRITER_TOKEN`** (`cli.ts` L1006–1011).
  - `/extension` WebSocket requires loopback peer IP (`127.0.0.1` or `::1`) **and** `Origin: chrome-extension://<id>` matching `EXTENSION_IDS` (`cdp-relay.ts` L2255–2273).
  - Privileged HTTP routes (`/cli/*`, `/recorder/*`, `/mcp-log`) enforce three defenses: `Sec-Fetch-Site` rejection for cross-origin browser requests, `Content-Type: application/json` requirement on `POST`, and `Host` header allowlisting (`localhost`, `127.0.0.1`, `::1`, etc.) against DNS rebinding (`cdp-relay.ts` L1649–1750, L3170–3210). When `--token` is configured, it is required on **every** request including loopback (using `crypto.timingSafeEqual`), specifically closing the local tunnel-agent bypass.
  - **Local unauthenticated caveat:** in default local mode (no `PLAYWRITER_TOKEN`), any local non-browser process on the machine can call `http://127.0.0.1:19988/cli/*` or `ws://127.0.0.1:19988/cdp` without a token, gaining access to attached tabs and the executor.
  - **Quirk in `EXTENSION_IDS` (`playwriter/src/utils.ts`):** includes three hardcoded IDs — the production Web Store ID, the dev key ID, and a comment-documented machine-specific unpacked-folder path hash (`laceiahnielojmkjcfpcjhjnnmjobckf`). Not a remote exploit, just hygiene noise.
- **VM executor sandbox escape (`playwriter/src/executor.ts` L344–390, L2175–2240):** `require`, `importModule`, and `process.getBuiltinModule` are restricted to `ALLOWED_MODULES` (omits `child_process`, wraps `fs` in `ScopedFS` limited to `{sessionCwd, /tmp, os.tmpdir()}`), **and `http`/`https`/`http2` are allowed**. More importantly, `new vm.Script(..., { importModuleDynamically: vm.constants.USE_MAIN_CONTEXT_DEFAULT_LOADER })` explicitly leaves **native dynamic `import()` unrestricted** ("normal Node permissions and resolve from the session cwd"), bypassing both `ALLOWED_MODULES` and `ScopedFS`. Node's `node:vm` is also not a security boundary. Treat `execute` / `-e` as **full local code execution**, equivalent to giving the agent Bash.
- **Telemetry (`playwriter/src/telemetry.ts`) — ON BY DEFAULT:** The relay daemon initializes `@strada.sh/sdk` and flushes anonymous usage events every 10s (and hourly `usage` rollups) to `https://strada.sh` (`STRADA_PROJECT_ID = '01M3BT2HC9BZ9TB2Y2D8JTR7J6'`), persisting a random UUID in `~/.playwriter/telemetry-id`. Events include event name, `anon_id`, playwriter version, OS, arch, Node version, session kind, client kind, execute counts, extension version, and browser name (comment/source confirm no code, URLs, page content, emails, hostnames, or paths). Opt out via **`PLAYWRITER_TELEMETRY=0`** or **`DO_NOT_TRACK=1`** (note: a one-time notice prints to stderr before creating the ID, and env must be set before starting/restarting the relay).
- **Credentials & remote control (`playwriter/src/remote-control.ts`, `extension/src/remote-tunnel.ts`, `SECURITY.md`):**
  - Remote control is **off by default** and requires explicit user action (**Share browser…** + disclosure modal). It dials `wss://playwriter.dev/tunnel/{tunnelId}/upstream` using a 128-bit hex bearer ID (in the URL path so DNS/SNI don't see it). `SECURITY.md` is candid that it is **not a sandbox**: anyone holding the link gets browser-wide CDP access to attached tabs plus new tabs.
  - A 6-entry CDP denylist (`Network.clearBrowserCookies`, `Network.clearBrowserCache`, `Network.getAllCookies`, `Storage.clearCookies`, `Storage.getCookies`, `Storage.setCookies`) and non-CDP method guards (`closeTabsForKey`, `releaseTab`, `listAllTabs`, `closeTab`, `attachTab`) prevent accidental whole-profile cookie reads/wipes, though single-tab cookies/localStorage/DOM/authenticated fetches remain accessible.
  - `cloud login` uses `better-auth` OAuth device flow against `https://playwriter.dev` (overridable via `PLAYWRITER_CLOUD_URL`) and persists access tokens locally.
- **Network calls (other):** `browser-install.ts` fetches Chrome for Testing metadata from `googlechromelabs.github.io`; `mcp.ts` references `https://playwriter.dev/resources/<name>.md`; `remote-tunnel.ts` connects to `wss://playwriter.dev` only when user-enabled; Strada telemetry fires on relay start unless opted out.
- **License metadata discrepancy:** `LICENSE` is MIT (`Copyright (c) 2026 Tommy D. Rossi`), which passes the repo's permissive license policy, though root `package.json` and `playwriter/package.json` both leave `"license": ""` blank.

## Test design

- **Task/corpus:** Source-grounded static security and architecture audit of `remorses/playwriter` at `/tmp/eval-sandbox/playwriter` (`playwriter` v`0.16.0`, extension v`0.0.181`).
- **Baseline:** Existing Verify-stage evaluations in this repo: [`playwright-mcp.md`](playwright-mcp.md) (STACK `ADOPT`/`RUN`), [`agent-browser.md`](agent-browser.md) (`CONDITIONAL`/`RUN`), and [`playwright-cli.md`](playwright-cli.md) (`CONDITIONAL`/`MEASURED`).
- **Harness(es) tested:** none (source-grounded review only; no live agent or browser harness executed).
- **Metric:** Qualitative checklist across Safety Gate dimensions (extension permissions, port/WS binding, auth/CSRF/DNS-rebinding, sandbox integrity, telemetry, credentials, network egress) and architectural comparison vs `playwright-mcp` and `agent-browser`.
- **Reproduce:** Inspect `extension/manifest.json`, `extension/permissions.md`, `extension/src/content-script.ts`, `extension/src/remote-tunnel.ts`, `playwriter/src/cdp-relay.ts`, `playwriter/src/start-relay-server.ts`, `playwriter/src/executor.ts`, `playwriter/src/telemetry.ts`, `playwriter/src/remote-control.ts`, `playwriter/src/cli.ts`, and `SECURITY.md`.

### Documented usage (upstream — NOT run here, packages not verified offline)

```bash
# CLI + skill (upstream's recommended path; requires Chrome Web Store extension or Chrome for Testing)
# npm i -g playwriter        # manifest name: playwriter@0.16.0 (not verified against npm offline)
playwriter browser start
playwriter session new
playwriter -s 1 -e 'state.page = await context.newPage(); await state.page.goto("https://example.com")'
playwriter -s 1 -e 'console.log(await snapshot({ page: state.page }))'
```

## What worked

- **Thorough local relay hardening for a localhost daemon.** Defenses against DNS rebinding (`Host` allowlist), simple cross-origin browser POSTs (`Sec-Fetch-Site` + strict `application/json`), extension origin spoofing (`chrome-extension://<id>` + loopback check), and tunnel-agent loopback auth bypass (requiring `PLAYWRITER_TOKEN` even on `127.0.0.1` when configured, with `timingSafeEqual`) are materially better than typical local agent relays.
- **Candid security documentation.** Both `SECURITY.md` and `extension/permissions.md` clearly disclaim that Remote control is high-trust and not a sandbox, accurately retract false "nothing leaves your machine" claims, and explain why `debugger` + `<all_urls>` are needed.
- **Strong architectural fit for stateful, authenticated debugging.** Exposing a single `execute` surface (or `-e`) with persistent `state`, full Playwright API, raw CDP (`createDebugger`, `createEditor`), Vimium-style accessibility labels, and tab groups solves real gaps that clean-profile headless MCP servers cannot (existing logins, extensions, OAuth popups, live JS breakpoints).
- **Minimal, clean content script.** `extension/src/content-script.ts` stays in Chrome's `ISOLATED` world, adds no page globals, makes no network calls, and uses a closed shadow root for toasts.

## What didn't work or surprised us

- **Opt-out telemetry is enabled by default in the relay daemon.** Unlike `playwright-mcp` and `agent-browser` (no default telemetry SaaS noted in their evals), Playwriter sends install-ID-linked usage metrics to `https://strada.sh` unless `PLAYWRITER_TELEMETRY=0` or `DO_NOT_TRACK=1` is set before daemon start.
- **Partial "sandbox" creates false-comfort risk.** `executor.ts` carefully blocks `child_process` in `ALLOWED_MODULES`, proxies `process.getBuiltinModule`, and wraps `fs` in `ScopedFS` — yet explicitly enables `importModuleDynamically: vm.constants.USE_MAIN_CONTEXT_DEFAULT_LOADER`, letting native dynamic `import()` bypass both restrictions with full Node permissions.
- **Attaching to your real Chrome profile expands blast radius drastically for automated Verify loops.** For CI or agentic UI verification of a local dev server, inheriting personal logins, cookies, extensions, and payment sessions is a liability, not a feature. (Upstream's `playwriter browser start` launches a separate Chrome for Testing, which mitigates this when used instead of your daily profile.)
- **Upstream skill encourages a large per-session doc read.** `skills/playwriter/SKILL.md` explicitly instructs agents to run `playwriter skill` **in full without truncation** before the first command (`playwriter/src/skill.md` is **78.6 KB**!). As our [`playwright-cli.md`](playwright-cli.md) benchmark showed (where even a ~6K-token `SKILL.md` erased the CLI's 20% payload saving and raised total cost +54%), mandatory loading of a 78.6 KB doc is likely a substantial token overhead — unmeasured here, needs a head-to-head A/B.
- **Unverified / unavailable offline.** No `node_modules` or built `dist/`, and empty `"license": ""` fields in both `package.json` files despite MIT `LICENSE`.
- **Direct CDP / Playwright comparison caveats:** Upstream's README comparison table claims Playwriter video recording is "100x more efficient" than Playwright's — unverified vendor claim, not reproduced here.

## Head-to-head comparison: `playwriter` vs `playwright-mcp` (STACK) & `agent-browser`

| Dimension | `playwriter` (REVIEW) | `playwright-mcp` (STACK · ADOPT · RUN) | `agent-browser` (CONDITIONAL · RUN) |
|-----------|------------------------|----------------------------------------|-------------------------------------|
| **Primary browser target** | User's running Chrome (existing logins/extensions) via MV3 extension; optional Chrome for Testing / direct CDP / cloud | Fresh managed browser profile (default); optional `--extension` | Fresh headless Chrome daemon; optional `connect`/CDP |
| **Interface & tool count** | CLI `-e '<js>'` (recommended) or MCP (`execute` + 5 session tools); full Playwright API + raw CDP | MCP tools (`browser_navigate`, `browser_snapshot`, `browser_click`, …) | ~40 terse one-shot CLI commands (`open`, `click`, `fill`, `snapshot`, `find`); optional NL `chat` (API key) |
| **State persistence across turns** | Persistent JS `state` object in relay VM | Browser session persists; no persistent JS variables | Persistent daemon browser session; shell-scripted steps |
| **Accessibility / readout** | `snapshot()` + Vimium-style labeled screenshots (`screenshotWithAccessibilityLabels`) — unmeasured here | Compact YAML accessibility tree with `[ref=eN]` — verified | YAML-ish a11y tree with `[ref=eN]` (53 ms) + markdown `read` (53 ms) — measured |
| **Security & blast radius** | High-trust: MV3 `debugger` + `<all_urls>`, unauthenticated localhost relay by default, `import()` bypasses `ScopedFS`, **default-on Strada telemetry** | Low-trust default: sandboxed headless browser context, no extension `<all_urls>` or persistent personal cookies | Low-trust default: local headless daemon, `--allowed-domains` & action policies exist |
| **Measured latency / cost** | **Not measured** (78.6 KB `playwriter skill` doc load mandated by `SKILL.md` is a likely token risk) | Measured in [`playwright-cli.md`](playwright-cli.md): $0.065 median, 20.7 s, 39/40 recall | Measured in [`agent-browser.md`](agent-browser.md): ~50 ms non-pointer, **~5,070 ms pointer**, `screenshot` failed 5/5 on macOS |
| **Best fit** | Interactive debugging & verification on **authenticated real-browser apps**, OAuth/extension flows, live JS breakpoints | **Default UI verification & CI-safe automated testing** (low blast radius, zero personal profile exposure, proven recall/cost) | Shell/Makefile-scripted browser checks with few pointer actions (no MCP session required) |

**Positioning verdict:** `playwriter` is **not a drop-in replacement** for `playwright-mcp` (STACK). It optimizes for a different job — controlling a user's real, authenticated Chrome with full Playwright + CDP scripting — at the cost of a much wider security blast radius, default-on telemetry, and a heavy 78.6 KB skill manual. For routine Verify-stage checks of local dev servers and CI apps, `playwright-mcp` remains the safer, proven default.

## Agent / harness compatibility

| Agent / harness | Support | Integration / lock-in | Tested here? |
|-----------------|---------|-----------------------|--------------|
| Claude Code (`claude`) | native | CLI (`playwriter -e`), MCP server (`npx playwriter`), or `skills/playwriter/SKILL.md`; no Claude-only hook lock-in | no |
| Codex (`codex`) | native | CLI via shell, MCP server, or portable `SKILL.md` | no |
| Antigravity (`agy`) | native | CLI via shell, MCP server, or portable `SKILL.md` | no |
| OpenCode (`opencode`) | native | CLI via shell, MCP server, or portable `SKILL.md` | no |
| OMP (`omp`) | native | CLI via shell, MCP server, or portable `SKILL.md` | no |
| Other agents | native | Any shell- or MCP-capable agent (Cursor, Pi, Gemini CLI, Amp); Chrome extension required for real-profile mode | no |

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | neutral | Full Playwright API and raw CDP breakpoints should match Playwright fidelity, but not run hands-on here to verify defect recall. |
| Speed | neutral | Single `execute` tool lets agents batch loops/conditions in one turn; cold/warm action latency and skill-load overhead were not measured. |
| Maintainability | + | Reusing Playwright's standard API and persistent `state` avoids learning 40+ custom CLI verbs or losing context between commands. |
| Safety | - | MV3 `debugger` + `<all_urls>`, default-on Strada telemetry (`PLAYWRITER_TELEMETRY=0` required to opt out), unauthenticated local relay without `PLAYWRITER_TOKEN`, and native `import()` bypassing `ScopedFS`/`ALLOWED_MODULES` substantially widen blast radius versus headless `playwright-mcp`. |
| Cost Efficiency | - | Single-tool schema keeps MCP tool definitions small, **but** `SKILL.md` mandates reading the entire 78.6 KB `playwriter skill` output before first use — a likely heavy context tax (unmeasured). |
| Verifiability | +/- | Tab groups, visible Chrome debugger banner, and `handoff()` aid human oversight, but stateful JS snippets against a live personal profile are harder to reproduce cleanly than isolated headless `playwright-mcp` checks. |

## Verdict

**discovery-log — tentative read**

Do **not** promote over `playwright-mcp` (STACK `ADOPT`) on source review alone. Playwriter is a well-engineered, actively maintained MIT tool with thoughtful local relay hardening (DNS rebinding, `Sec-Fetch-Site`, `timingSafeEqual` token enforcement, explicit `SECURITY.md` candor), and it solves a genuine niche `playwright-mcp` does not cover cleanly by default: driving an already-authenticated Chrome profile with full Playwright JS + raw CDP access. However, its security trade-offs are real — **default-on Strada telemetry**, a **`ScopedFS`/`ALLOWED_MODULES` bypass via native dynamic `import()`**, broad MV3 `debugger` + `<all_urls>` permissions, and an unauthenticated localhost relay when no token is set — and `SKILL.md` mandates loading a 78.6 KB doc per session, which is an unmeasured token risk.

**Path to real verdict (`adopt-if:` candidate):** promote to `CONDITIONAL` (secondary alongside `playwright-mcp`, never replacing it) only after running a hands-on evaluation with `PLAYWRITER_TELEMETRY=0` (preferably against `playwriter browser start` isolated Chrome for Testing first) measuring: (1) recall, cost, and wall-clock on the 8-defect Acme Shop fixture from [`playwright-cli.md`](playwright-cli.md) — specifically isolating the cost of the 78.6 KB `playwriter skill` dump — and (2) an authenticated-app / raw-CDP task that `playwright-mcp` cannot perform as cleanly.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [playwriter](https://github.com/remorses/playwriter) | tool | Chrome extension, CLI, and MCP server (MIT) running stateful Playwright JS snippets in your existing logged-in browser | Headless browser MCPs lose logins, extensions, and cookies; need full Playwright + CDP control in your running Chrome (with opt-out telemetry and high-trust blast radius) | playwright, agent-browser, playwright-cli, chrome-devtools-mcp |
