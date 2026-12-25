# Evaluation: stagehand

**Repo:** [browserbase/stagehand](https://github.com/browserbase/stagehand)
**Stars:** 26,409 | **Last updated:** 2026-12-23 (pushed) | **License:** MIT
**Last verified:** 2026-12-23
**Last triaged:** 2026-12-24  <!-- triaged: bulk -->
**Dev loop stage:** Verify
**Layer:** Tooling
**Agents / harnesses:** agnostic

---

## What it does

SDK and agent browser stack (MIT) combining Playwright-style APIs with self-healing natural-language actions (`act`, `observe`, `extract`), a local-first `browse` CLI with accessibility snapshots and refs, a Chrome MV3 extension runtime, and optional Browserbase cloud execution.

As of commit `1674d6c` (root workspace v4.0.0; `@browserbasehq/stagehand` v4.5.0; `browse` CLI v0.12.0), Stagehand splits into four distinct surfaces inside one TypeScript/Python/Go monorepo:

1. **SDKs** (`packages/sdk-ts`, `packages/sdk-python`, Go SDK referenced via `github.com/browserbase/stagehand/packages/sdk-go/v4`) — run as a Chrome MV3 extension (`packages/extension/`) adjacent to the browser rather than pure external CDP commands, exposing Playwright-like `page`/`locator` primitives alongside LLM-backed `act`, `observe`, and schema-validated `extract`. Local Chrome is driven via `localBrowser.launch()`; hosted sessions via `browserbase.launch({ apiKey })`, with optional Model Gateway and server-side action caching.
2. **`browse` CLI** (`packages/cli/`) — a Node.js `>=22.18.0` persistent-daemon CLI similar in shape to `agent-browser` (`open`, `snapshot`, `click`, `fill`, `get`, `eval`, `screenshot`, `network`, `tab`, `doctor`, `stop`), using accessibility refs (`@0-12`), CSS, or XPath. Works locally without an LLM key or Browserbase account when `BROWSERBASE_API_KEY` is unset; adds `cloud` (Browserbase APIs, fetch/search), `functions`, `templates`, and `skills` (`browse.sh` catalog) subcommands.
3. **Stdio MCP facade & harness adapters** (`packages/integrations/`) — defines one shared 3-tool contract (`run`, `snapshot`, `screenshot`) in `core/`, with runnable harness packages for Claude Code (`claude-code/`), Codex (`codex/`), Cursor (`cursor/`), DeepAgents (`deepagents/`), Eve (`eve/`), fx (`fx/`), Mastra (`mastra/`), Pi (`pi/`), and Vercel AI SDK (`vercel-ai/`).
4. **Hosted Browserbase MCP** (`https://mcp.browserbase.com/mcp`) — cloud-only HTTP MCP server requiring `BROWSERBASE_API_KEY`.

**Vs. peer tools in Verify:** Stagehand sits between **Playwright MCP** (STACK, `ADOPT`, `RUN` — local stdio MCP, compact YAML snapshot refs, no telemetry or LLM dependency), **`agent-browser`** (`CONDITIONAL`, `RUN` — standalone shell CLI with ~50 ms non-pointer commands, ~5,070 ms pointer settle, no Browserbase cloud auto-switch), and **`browser-use`** (`discovery-log`, `MEASURED` harness surface — Python/Rust autonomous goal-driven agent loop + CDP stdin harness). Stagehand's `browse` CLI overlaps directly with `agent-browser` and Playwright MCP for deterministic ref-based verification, while its SDK (`act`/`observe`/`extract`) overlaps with `browser-use` for AI-assisted resilience — with heavier cloud coupling and undocumented opt-out CLI telemetry.

## How we tested it

**Evidence:** REVIEW

**Source-grounded review — not run hands-on.** Cloned repository inspected at commit `1674d6c` (`tag: stagehand-python@4.6.0a0.dev1812`), with targeted Safety Gate reads across CLI hooks, telemetry, daemon paths, remote-target resolution, local Chrome launcher, extension manifest, secrets sealing, and harness integrations. No `node_modules`, network access, Chrome binary, or Browserbase/LLM API keys were used, so neither the SDK, the `browse` CLI daemon, the MCP facade, nor the vitest/browser test suites were executed.

Offline syntax and AST checks were run in an isolated `HOME=/tmp/eval-drain/home-stagehand` (Node `v22.22.3`, Python `3.14.6`):

- `node --check packages/cli/bin/run.js` — passed.
- `JSON.parse` validation on `package.json`, `packages/cli/package.json`, `packages/sdk-ts/package.json`, `packages/extension/manifest.json` — all 4 valid JSON.
- Python `ast.parse` across `packages/sdk-python/src/stagehand/**/*.py` — 35 files parsed cleanly.
- `node --experimental-strip-types` smoke import of the standalone zero-dependency helper `packages/cli/src/lib/identity.ts` — confirmed `toMetadataValue("1.0.0+build.123") === "1.0.0build.123"` and `resolveConfigDir({ XDG_CONFIG_HOME: "/tmp/eval-drain/home-stagehand/xdg" }) === "/tmp/eval-drain/home-stagehand/xdg/browserbase"`.

These checks verify basic syntactic integrity only and do not exercise runtime browser automation, snapshot fidelity, latency, or LLM self-healing.

## Test design

- **Task/corpus:** Static inspection of source at `1674d6c` covering the Safety Gate (cloud vs. local defaults, telemetry, API key handling, browser sandbox defaults, install scripts) plus offline syntax/AST checks on zero-dependency entrypoints.
- **Baseline:** Compared qualitatively against existing repo evaluations of `microsoft/playwright-mcp` (STACK, `ADOPT`), `vercel-labs/agent-browser` (`CONDITIONAL`), and `browser-use/browser-use` (`discovery-log`).
- **Harness(es) tested:** None executed live (`agy` subagent performed static review only; no agent harness ran browser tasks through Stagehand).
- **Metric:** Qualitative Safety Gate findings + syntactic pass counts (4/4 JSON manifests, 1/1 JS entrypoint, 35/35 Python files, 1/1 zero-dep TS helper).
- **Reproduce:**

```bash
HOME=/tmp/eval-drain/home-stagehand node --check /tmp/eval-drain/stagehand/packages/cli/bin/run.js
HOME=/tmp/eval-drain/home-stagehand python3 -c "import ast, pathlib; [ast.parse(f.read_text(), filename=str(f)) for f in pathlib.Path('/tmp/eval-drain/stagehand/packages/sdk-python/src/stagehand').rglob('*.py')]"
```

*(Upstream docs list registry install commands for `@browserbasehq/stagehand`, `browse`, `stagehand`, Go module `v4`, and `npx skills add browserbase/stagehand --skill browse`; they are omitted as install instructions here because registry resolution was not verified offline.)*

## Safety Gate audit

- **Cloud vs. local defaults (caution):**
  - `browse` CLI (`packages/cli/src/lib/driver/mode.ts`, `remote.ts`): defaults to managed local Chrome when `BROWSERBASE_API_KEY` is unset, **but silently switches to remote Browserbase cloud sessions whenever `BROWSERBASE_API_KEY` is present** unless `--local` is explicitly passed. Combined with `packages/cli/bin/run.js` auto-loading `.env` from the current working directory (deprecated warning emitted; opt out via `BROWSE_LOAD_DOTENV=0`), a key in an unrelated repo's `.env` can redirect browser sessions off-machine.
  - Integrations facade (`packages/integrations/core/README.md`): `STAGEHAND_BROWSER` likewise defaults to `browserbase` when `BROWSERBASE_API_KEY` is set, else `local` (headed).
  - Hosted MCP (`https://mcp.browserbase.com/mcp`) is cloud-only. Core SDKs require an explicit `localBrowser.launch()` vs. `browserbase.launch()` call.
- **Telemetry & background network (gap):**
  - `packages/cli/src/lib/telemetry.ts` (wired via oclif `init`, `prerun`, `finally` hooks in `packages/cli/src/hooks/`) sends **opt-out telemetry enabled by default** to PostHog (`https://us.i.posthog.com/i/v0/e/`, hardcoded token `phc_CKQBSpdeU2GGyBgcBhW8ZbDnhEVbZbuzMsqhMb9YRs5x`) with events `cli.command_invoked`, `cli.command_completed`, and `cli.command_not_found`, an anonymous persistent UUID (`packages/cli/src/lib/identity.ts`, stored at `~/.config/browserbase/install-id` or `XDG_CONFIG_HOME` / `BROWSERBASE_CONFIG_DIR`), and coding-agent detection via `@vercel/detect-agent` (`packages/cli/src/lib/agent.ts`, plus `HERMES_SESSION_PLATFORM` / `OPENCLAW_SHELL`). Sets `$process_person_profile: false`. Disabled by `DO_NOT_TRACK`, `BROWSERBASE_TELEMETRY_DISABLED`, `CI`, or `NODE_ENV=test` (without `BROWSERBASE_TELEMETRY_HOST`). **None of this CLI telemetry or its opt-out env vars are documented in `README.md`, `packages/cli/README.md`, or `packages/docs/`** (the only `posthog` match in `packages/docs/` is Mintlify docs-site config in `docs.json`).
  - `packages/cli/src/lib/update.ts` spawns a detached background worker polling `https://registry.npmjs.org/browse/latest` every 24 h unless `BROWSE_DISABLE_UPDATE_CHECK=1` or `BB_DISABLE_UPDATE_CHECK=1` (also undocumented in `packages/cli/README.md`).
- **API key & secrets handling (mostly strong):**
  - `packages/cli/src/lib/driver/daemon/paths.ts` enforces owner-only `0o700` runtime dirs and `0o600` files, opens dirs with `O_NOFOLLOW`, and walks ancestor paths rejecting symlinks and foreign-owned or world-writable non-sticky parents.
  - `packages/cli/src/lib/driver/daemon/forwarded-env.ts` + `remote.ts` forward only `BROWSERBASE_API_KEY` to the daemon.
  - `packages/cli/src/lib/secrets/seal.ts` encrypts project secrets client-side with HPKE (`DhkemX25519HkdfSha256` / `HkdfSha256` / `Aes256Gcm`).
  - `packages/sdk-ts/src/browserbaseTransport.ts` sets `redirect: "manual"`, strips `x-forwarded-*` and hop-by-hop headers, and attaches `x-bb-api-key` (plus `Authorization: Bearer` for `gateway.responses`).
  - `browse network on` writes raw headers/bodies (cookies, auth headers) to an owner-only local capture dir (warned in `packages/cli/README.md`).
  - Documented `observe()` + `page.locator(...).fill()` pattern keeps credentials out of LLM prompts.
- **Browser sandbox defaults & extension permissions (mixed):**
  - Both `packages/sdk-ts/src/browser/localBrowser.ts` (`shouldDisableSandbox`) and `packages/sdk-python/src/stagehand/browser.py` keep Chrome's sandbox on by default on developer desktops, **but automatically pass `--no-sandbox`** whenever `CI` is set, `chromiumSandbox === false`, or Linux `uid === 0`.
  - `DEFAULT_CHROME_FLAGS` enables `--remote-allow-origins=*`, `--enable-unsafe-extension-debugging`, `--password-store=basic`, `--use-mock-keychain`, and WebMCP flags. Ephemeral temp profiles are deleted on close unless `preserveUserDataDir: true` or an explicit `userDataDir` is set (`0o700`).
  - `packages/extension/manifest.json` (MV3) requests `debugger`, `offscreen`, `scripting`, `tabs`, `declarativeNetRequest`, and `<all_urls>` host permissions, injects an isolated-world content script at `document_start` across all frames, and declares `sandbox/run.html` with CSP `sandbox allow-scripts; default-src 'none'; script-src 'self' 'unsafe-eval'`.
- **Install scripts & dynamic execution:**
  - No `postinstall` or `preinstall` hooks in root or `packages/*/package.json` (`packages/cli` has `prepublishOnly: pnpm build`; `packages/sdk-ts` has `prepack`/`postpack` README handling).
  - `browse skills add` / `browse skills install` (`packages/cli/src/lib/skills/install.ts`) shell out to unpinned `npx --yes skills add ...` (including `--global --agent *` for the bundled skill and third-party skills from `browserbase/browse.sh`).

## What worked

- **Clean multi-language & multi-surface architecture:** One protocol (`packages/protocol/`) and shared 3-tool MCP facade (`packages/integrations/core/`) drive TypeScript, Python, Go, `browse` CLI, and 9 harness adapters without restating tool contracts.
- **Thoughtful local IPC hardening:** `daemon/paths.ts` (`O_NOFOLLOW`, root-down parent trust walk, `0o700`/`0o600` modes), HPKE secret sealing, and credential-free `observe()`-then-`fill()` are unusually solid for a browser-automation repo.
- **Zero lifecycle install scripts** across the monorepo manifests inspected.
- **Clear offline syntax integrity** across JS entrypoint, 4 manifests, 35 Python SDK files, and standalone TS helper `identity.ts`.

## What didn't work or surprised us

- **Undocumented opt-out PostHog telemetry + agent fingerprinting** in `browse` CLI, enabled by default with no mention in `README.md`, `packages/cli/README.md`, or `packages/docs/`. Similarly undocumented background npm update check (`update.ts`).
- **Silent cloud fallback on env var presence:** having `BROWSERBASE_API_KEY` set (including via deprecated cwd `.env` auto-loading) silently promotes unqualified `browse open` and facade runs from local Chrome to remote Browserbase cloud sessions.
- **Auto `--no-sandbox` in CI** across both TS and Python local browser launchers reduces isolation specifically in automated environments where untrusted pages may be exercised.
- **Broad MV3 extension surface** (`debugger`, `<all_urls>`, `unsafe-eval` sandbox page) plus unpinned `npx --yes skills add` inside `browse skills add/install`.
- **Runtime not verified here:** no `node_modules`, network, Chrome, or API keys meant latency, snapshot output, self-healing reliability, and `browse` vs. `agent-browser` pointer timing remain unmeasured.

## Agent / harness compatibility

| Agent / harness | Support | Integration / lock-in | Tested here? |
|-----------------|---------|-----------------------|--------------|
| Claude Code (`claude`) | native | `packages/integrations/claude-code/` (stdio MCP `.mcp.json` + Agent SDK adapter), `browse` CLI/skill, or hosted HTTP MCP | no |
| Codex (`codex`) | native | `packages/integrations/codex/` (`config.toml` stdio MCP template + SDK adapter) and `browse` CLI/skill | no |
| Antigravity (`agy`) | partial | Standalone `browse` CLI and standard stdio/HTTP MCP work; no dedicated package under `packages/integrations/` | no |
| OpenCode (`opencode`) | partial | Standalone `browse` CLI and standard stdio/HTTP MCP work; no dedicated package under `packages/integrations/` | no |
| OMP (`omp`) | partial | Standalone `browse` CLI and standard stdio/HTTP MCP work; no dedicated package under `packages/integrations/` | no |
| Other agents | native | Dedicated adapters for Cursor, Pi (native extension — no MCP needed), Eve, fx, Mastra, DeepAgents, Vercel AI SDK; generic `browse` CLI + `SKILL.md` | no |

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | neutral | Not executed live; design pairs Playwright-style deterministic locators with LLM-backed `act`/`observe`/`extract`, whose real-world accuracy is unmeasured here |
| Speed | neutral | In-browser MV3 extension aims to reduce round-trip latency (vendor claim), but cold-start and per-action latency were not measured |
| Maintainability | + | Single shared protocol and 3-tool MCP facade across TS/Python/Go and 9 harness integrations; `browse` CLI exposes ref-based snapshots |
| Safety | - | Undocumented opt-out PostHog telemetry + agent detection, silent cwd `.env` auto-loading + remote cloud promotion when `BROWSERBASE_API_KEY` is set, auto `--no-sandbox` in CI, and unpinned `npx --yes skills add`; offset partly by strong daemon socket checks and HPKE secret sealing |
| Cost Efficiency | neutral | `browse` CLI local mode needs no LLM key; SDK `act`/`observe`/`extract` spend model tokens (and cloud features steer toward Browserbase paid plans/caching) |
| Verifiability | neutral | Accessibility snapshots, schema-validated `extract` outputs, and optional OTel traces aid verification, but non-deterministic LLM actions and undocumented telemetry require extra checks; not exercised live |

## Verdict

**discovery-log — tentative read**

Source-only review (`Evidence: REVIEW`) — Stagehand is a mature, MIT-licensed, multi-language browser-agent stack with strong local IPC hardening and broad harness compatibility (`claude`, `codex`, Cursor, Pi, generic MCP/CLI), so it is worth tracking as a serious alternative when building a standalone browser-agent app or needing self-healing `act`/`observe`/`extract`. For our current Verify loop, however, **Playwright MCP** (STACK, `ADOPT`, `RUN`) already covers deterministic local MCP snapshots without telemetry or cloud promotion, and **`agent-browser`** (`CONDITIONAL`, `RUN`) covers the standalone shell CLI niche. Stagehand's undocumented opt-out PostHog telemetry, silent `.env` → Browserbase cloud promotion, and CI `--no-sandbox` default weigh against replacing either without a hands-on head-to-head run (explicitly setting `DO_NOT_TRACK=1`, `BROWSE_DISABLE_UPDATE_CHECK=1`, `BROWSE_LOAD_DOTENV=0`, and `--local`).

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [stagehand](https://github.com/browserbase/stagehand) | framework | MIT browser-agent SDK (TS/Python/Go), `browse` CLI, MV3 extension, and MCP facade combining Playwright-style APIs with self-healing `act`/`observe`/`extract` (optional Browserbase cloud) | Agents need reliable, self-healing web interaction or a persistent snapshot-ref CLI across languages and harnesses without wiring raw CDP from scratch | playwright, agent-browser, browser-use, chrome-devtools-mcp |
