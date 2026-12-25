# Evaluation: ego-lite

**Repo:** [citrolabs/ego-lite](https://github.com/citrolabs/ego-lite)
**Stars:** 29,552 | **Last updated:** 2026-12-24 (pushed) | **License:** MIT
**Last verified:** 2026-12-23
**Last triaged:** 2026-12-24  <!-- triaged: bulk -->
**Dev loop stage:** Verify
**Layer:** Tooling
**Agents / harnesses:** agnostic (portable `SKILL.md` + 10 host plugin packages incl. `claude`, `codex`, `cursor`, `opencode`, `pi`, GitHub Copilot, Grok Build, WorkBuddy, QwenWork, DeepSeek Harness; requires closed-source `ego lite` browser app on macOS/Windows)

---

## What it does

A code-driven browser automation SDK (`ego-browser`), portable `SKILL.md`, and 10-host plugin bundle (MIT) that drives a **separate, closed-source desktop Chromium browser (`ego lite`)** on macOS and Windows via an injected native bridge (`globalThis.ego`) and raw CDP.

Rather than running one CLI command or MCP tool call per click, the agent submits a Node.js JavaScript script (heredoc via `ego-browser nodejs <<'EOF'`) that calls a custom `TaskSpace` / `Page` / `mouse` / `keyboard` API (`createTaskSpace`, `useTaskSpace`, `page.snapshot`, `page.click`, `page.fill`, `page.evaluate`, `page.fetch`, `page.cdp`, `task.handOff`, `task.finish`) in a single pass. `ego lite` provides isolated visual workspaces ("Spaces") inside the user's browser so agents can run tasks in parallel alongside the user's tabs and optionally inherit Chrome logins, cookies, extensions, and bookmarks during first-run onboarding. The repository ships only the client harness (`package/ego-browser`, v`0.1.0`), thin bootstrap skill (`skills/ego-browser/SKILL.md`, v`2.3.0`), versioned usage guide (`package/ego-browser/skill-body/SKILL.md`, v`2.3.1`, 25.8 KB), and pure-Skill plugins (`plugins/ego`, v`2.3.0`); the browser binary itself is a separate free download from `cdn.ego.app`, with Linux still on the roadmap.

## How we tested it

**Evidence:** REVIEW

**Source-grounded review — not run hands-on.** We did **not** install or run this tool (neither the `ego lite` desktop browser app nor the `ego-browser` browser runtime) and did **not** touch any real browser profile. We cloned `citrolabs/ego-lite` at commit `2240a0a` to `/tmp/eval-drain/ego-lite`, audited its licensing, installers (`install.sh`, `install.ps1`), skill instructions, clearing-state policy, native bindings spec, CDP/runtime code, clipboard host, and plugin packaging, and ran offline zero-dependency plugin tests and syntax checks under an isolated `HOME=/tmp/eval-drain/home-ego-lite`.

**Not exercised:** downloading/installing/launching the closed-source `ego lite` DMG/EXE, installing `package/ego-browser`'s npm dependencies (`node_modules/` absent), building/running the 30 `package/ego-browser/src/*.test.mjs` unit tests (which import `../dist/src/*.js`), running live `ego-browser nodejs` automation or snapshots, and reproducing the vendor's Real-World Bench (31-task) numbers. No external registry packages (`@ego-lite/*`, `npx skills add ...`) were installed or verified offline.

```text
# Offline checks executed (isolated HOME=/tmp/eval-drain/home-ego-lite, Node v22.22.3, npm 10.9.8)
HOME=/tmp/eval-drain/home-ego-lite npm --prefix /tmp/eval-drain/ego-lite/plugins/ego test
  -> 40 tests, 40 pass, 0 fail (43,406 ms)
     (verifies manifests, pure-Skill isolation, OpenCode & DSH adapters, symlink checks,
      and full 10-host archive packaging into isolated temp dirs)

sh -n /tmp/eval-drain/ego-lite/skills/ego-browser/scripts/install.sh
  -> exit 0 (install.sh syntax OK)

HOME=/tmp/eval-drain/home-ego-lite node --check /tmp/eval-drain/ego-lite/plugins/ego/index.js
  -> exit 0 (plugins/ego/index.js syntax OK)

HOME=/tmp/eval-drain/home-ego-lite node --check /tmp/eval-drain/ego-lite/plugins/ego/dsh/src/index.js
  -> exit 0 (plugins/ego/dsh/src/index.js syntax OK)

HOME=/tmp/eval-drain/home-ego-lite node /tmp/eval-drain/ego-lite/package/ego-browser/scripts/check-skill-translation.mjs
  -> exit 0
```

### Safety Gate audit (source-grounded)

- **Closed-source browser binary / partial MIT scope (`LICENSE`, `README.md`, `docs/native-bindings-api.md`):** While `citrolabs/ego-lite` itself is MIT-licensed, `README.md` states explicitly: *"The contents of this repository are released under the MIT License. The ego lite browser is a separate, free download."* The actual Chromium fork, its native `globalThis.ego` bridge, its auto-updater, and its telemetry code are **not** in this repository and cannot be audited here. `docs/native-bindings-api.md` also notes an unexposed *"internal Ego authentication profile"* inside the binary.
- **macOS installer hygiene (`skills/ego-browser/scripts/install.sh`, `install-macos.md`) — HIGH CONCERN:**
  - Downloads a DMG from `https://cdn.ego.app/setup/macos/{arm64,x64}/egolite-fHoqgZ74bOEM.dmg` with **no SHA-256 checksum and no `codesign` / `spctl` verification**.
  - **Strips macOS Gatekeeper quarantine** (`xattr -dr com.apple.quarantine "$staged_app"`, and again on the installed app) — bypassing macOS's download trust prompt on an unverified binary.
  - Falls back to **`sudo`** for `rm -rf /Applications/ego lite.app`, `mv` into `/Applications`, `installer -pkg ... -target /`, and `xattr -dr`. Note also a doc/code mismatch: `install-macos.md` claims fallback to `~/Applications`, which `install.sh` never implements.
  - **Three different installer URLs across repo files:** `README.md` links `egolite-Y7MbxKIuhzFB.dmg` (and `egoliteSetup-Y7MbxKIuhzFB.exe`), `install.sh` fetches `egolite-fHoqgZ74bOEM.dmg`, and `install.ps1` fetches `egoliteSetup.exe` — opaque, unversioned CDN filenames with no checksum pinned in Git.
- **Windows installer hygiene (`skills/ego-browser/scripts/install.ps1`, `install-windows.md`):** Better than macOS — `install.ps1` verifies `Get-AuthenticodeSignature` status `Valid` and publisher `O="CITRO LABS PTE. LIMITED"`, refuses `SYSTEM`, and passes `--silent=allow-uac`. However, `install-windows.md:76` tells users *"If SmartScreen blocks the installer, have the user choose 'More info' and then 'Run anyway'"*.
- **Cookie, storage & profile isolation (`skills/ego-browser/references/clearing-state.md`, `package/ego-browser/src/cdp-eval.ts`) — OVERSTATED "ISOLATION":**
  - Despite README marketing (*"each agent its own fully isolated Space"*), **`clearing-state.md` explicitly admits Spaces share the browser profile's cookie jar and HTTP cache**: *"Measured from inside an agent space on a default profile: the current page saw 1 cookie, the profile held 3478 across 1161 domains."*
  - **No runtime CDP denylist:** unlike `playwriter` (which blocks `Network.clearBrowserCookies`, `Network.clearBrowserCache`, `Network.getAllCookies`, `Storage.clearCookies`, `Storage.getCookies`, and `Storage.setCookies` in code), `ego-browser`'s `cdp()` (`src/cdp-eval.ts`) forwards raw CDP commands directly through `browserCdp()`/`sendCDPMessage()`. Preventing whole-profile reads/wipes relies entirely on **prose instructions** in `clearing-state.md` telling the LLM not to run them without approval.
  - `page.fetch()` executes `window.fetch()` inside the page context with the user's real cookies and Service Workers; `serverFetch()` (`src/http.ts`) runs Node `fetch()` with a spoofed `User-Agent: Mozilla/5.0`.
- **Anti-detection hook enabled by default (`package/ego-browser/src/browser-runtime.ts:1204`, `skill-body/SKILL.md:606`):** Every attached session automatically sends `rawCdp("egoAutomated.enable", {}, sessionId)`. Per `SKILL.md`, this *"hides page console messages from CDP by default, so sites cannot detect automation"* — requiring explicit `await page.cdp("egoAutomated.disable")` before `Runtime.consoleAPICalled` works for debugging.
- **No localhost TCP relay / auth surface in repo:** Unlike `playwriter` (`127.0.0.1:19988`) or `lightpanda` (`127.0.0.1:9222`), `ego-browser` does not bind a localhost HTTP/WebSocket port in the open-source client; it speaks via an injected native `globalThis.ego.sendCDPMessage` bridge inside the browser process. (The binary's internal IPC/security model is closed-source and unaudited.)
- **Host clipboard & process execution (`package/ego-browser/src/clipboard.ts`, `src/run.ts`):**
  - `ego-browser nodejs` executes arbitrary agent-authored JavaScript in Node.js (with full host access, equivalent to Bash — no VM sandbox). `env.ts` reads `.env` from `REPO_ROOT` and `agentWorkspace()` via `loadNodeEnvFile`.
  - `page.keyboard.paste()` spawns `/usr/bin/osascript -l JavaScript` (macOS) or `powershell.exe -NoProfile -NonInteractive -Sta -InputFormat None -EncodedCommand` (Windows) to snapshot, overwrite, and restore the system clipboard. Uses a lock file in temp dir (`ego-browser-clipboard.lock` / `Local\ego-browser-clipboard`).
- **Telemetry & outbound network calls (`README.md`, `src/update-notice.ts`, `plugins/ego/.codex-plugin/plugin.json`):**
  - No third-party telemetry SDK (Strada/Sentry/PostHog/etc.) appears in the open-source `package/ego-browser` or `plugins/ego` code; `update-notice.ts` only invokes the native `ego.getBrowserVersion()` probe.
  - **However, the closed-source browser itself collects product telemetry** — `README.md:89` states: *"ego lite keeps its data collection deliberately narrow: simple product signals, like whether you've set ego lite as your default browser."* No opt-out env var or full payload schema is documented in the repository (privacy policy linked externally at `https://lite.ego.app/privacy`).
  - Only outbound URLs in client/skill/plugin code point to `https://cdn.ego.app/setup/...` (installers) and `https://lite.ego.app/...` (docs/privacy/terms).
- **Plugin permissions:** `plugins/ego` is strictly pure-Skill (zero MCP servers, zero background daemons, zero runtime hooks) — confirmed by the 40 passing offline tests.

## Test design

- **Task/corpus:** Source-grounded static security, licensing, and architecture audit of `citrolabs/ego-lite` (`2240a0a`) at `/tmp/eval-drain/ego-lite`, plus offline execution of `plugins/ego` test suite and syntax checks.
- **Baseline:** Existing Verify-stage evaluations: [`playwright-mcp.md`](playwright-mcp.md) (STACK `ADOPT`/`RUN`), [`agent-browser.md`](agent-browser.md) (`CONDITIONAL`/`RUN`), and Wave 4 draft `playwriter.md` (`discovery-log`/`REVIEW`).
- **Harness(es) tested:** none live (offline Node v22.22.3 test runner only; no browser binary installed).
- **Metric:** Safety Gate audit (license/source availability, installer verification, CDP/cookie isolation, telemetry, stealth hooks, clipboard/host exec, network egress), offline plugin test pass count, and side-by-side comparison vs `playwright-mcp`, `agent-browser`, and `playwriter`.
- **Reproduce:** Clone and inspect without running any installer:

```bash
git clone https://github.com/citrolabs/ego-lite
HOME=/tmp/eval-drain/home-ego-lite npm --prefix ego-lite/plugins/ego test
sh -n ego-lite/skills/ego-browser/scripts/install.sh
```

### Documented usage (upstream — NOT run here, binary/registry installs unverified)

```bash
# Upstream skill runs against a running ego lite app (NOT installed or tested here):
ego-browser skill
ego-browser nodejs <<'EOF'
const task = await createTaskSpace("inspect example page");
const page = task.page("p1");
await page.goto("https://example.com");
console.log(await page.snapshot());
EOF
```

## What worked

- **Clean, well-tested pure-Skill plugin architecture.** All **40/40** tests in `plugins/ego` passed offline in 43.4 s, cleanly generating 10 host-specific packages (Claude Code, Codex, Cursor, GitHub Copilot, Grok Build, WorkBuddy, QwenWork, OpenCode 1/2, DeepSeek Harness, Pi) with zero MCP bloat, zero hooks, and strict symlink/canonical-copy verification.
- **Compact bootstrap skill design.** The always-loaded `skills/ego-browser/SKILL.md` is only **1.7 KB (35 lines)**, deferring the full **25.8 KB (607 lines)** usage guide to `ego-browser skill` on demand — roughly **3× smaller** than `playwriter`'s mandatory 78.6 KB `skill.md` dump.
- **Strong local harness engineering.** `NativeOperationGate` (`src/native-gate.ts`) cleanly serializes space switches and exclusive actions while allowing parallel shared reads; `clearing-state.md` is unusually candid about profile-wide cookie reach; `clipboard.ts` keeps original pasteboard bytes inside the short-lived OS host process rather than the Node heap; and `update-notice.ts` stays strictly non-fatal (500 ms timeout).
- **No localhost relay port exposed by the client.** Talking through the browser's injected native bridge avoids the unauthenticated `127.0.0.1` HTTP/WebSocket exposure pattern seen in `playwriter` (default mode) and `lightpanda`.
- **Well-structured code-batching model.** Letting agents compose multi-step `goto`/`fill`/`click`/`wait`/`snapshot` flows in one Node.js round reduces turn overhead compared to one-tool-call-per-click MCP/CLI loops (note: vendor's 47–63% faster Real-World Bench claim is **unverified** here).

## What didn't work or surprised us

- **Closed-source browser binary behind an MIT-badged repo.** Only the client wrapper, skill, and plugins are MIT; the browser binary, native bridge, telemetry, and auto-updater are proprietary freeware from `cdn.ego.app`. That prevents independent verification of the security, privacy, and "strongest snapshot" claims.
- **macOS `install.sh` skips verification and strips Gatekeeper quarantine.** Downloads an unversioned DMG with no SHA-256/signature check, runs `xattr -dr com.apple.quarantine`, falls back to `sudo` for `/Applications` replacement (contradicting `install-macos.md`), and uses a different random CDN filename from `README.md`.
- **Spaces do not isolate cookies or storage.** `clearing-state.md` confirms an agent Space shares the full profile cookie jar (e.g., 3,478 cookies / 1,161 domains in the vendor's own measurement), and `ego-browser` enforces **no runtime CDP denylist** on `Network.getAllCookies` or `Network.clearBrowserCookies` — unlike `playwriter`.
- **Closed-source product telemetry with no repo-documented opt-out.** `README.md` discloses collecting *"simple product signals, like whether you've set ego lite as your default browser"*, without an env-var opt-out or schema in git.
- **Built-in stealth hook interferes with Verify-stage console debugging.** `browser-runtime.ts:1204` auto-sends `egoAutomated.enable`, suppressing `Runtime.consoleAPICalled` to hide automation from sites until `egoAutomated.disable` is called manually.
- **Platform gap & API mismatch.** macOS and Windows only (no Linux/CI headless story); `SKILL.md` explicitly warns *"This is not Playwright"* (`locator()`, `getByRole()`, `context()`, `expect()`, `route()` do not exist), increasing agent hallucination risk vs real Playwright APIs.

## Head-to-head comparison: `ego-lite` vs `playwright-mcp` (STACK), `agent-browser`, & `playwriter`

| Dimension | `ego-lite` (REVIEW) | `playwright-mcp` (STACK · ADOPT · RUN) | `agent-browser` (CONDITIONAL · RUN) | `playwriter` (Wave 4 · REVIEW) |
|-----------|---------------------|----------------------------------------|-------------------------------------|--------------------------------|
| **Source / license** | Client/skills **MIT**; **browser binary closed-source** | Apache-2.0 (open source) | Apache-2.0 (open source) | MIT (extension + relay + CLI) |
| **Platform / CI fit** | macOS & Windows desktop app only (no Linux yet) | Cross-platform incl. headless Linux/CI | Cross-platform headless Chrome daemon | Cross-platform Chrome + Chrome for Testing |
| **Browser target** | Custom Chromium fork; optional Chrome import on onboarding | Fresh managed profile (default) | Fresh headless Chrome daemon | User's running Chrome via MV3 extension |
| **Interface & scriptability** | Custom `TaskSpace`/`Page` JS heredoc (`ego-browser nodejs`), not Playwright | MCP tool calls (`browser_navigate`, `browser_snapshot`, …) | ~40 terse one-shot CLI commands + `--json` | Full Playwright JS `-e` / MCP `execute` + persistent `state` |
| **Profile / cookie isolation** | Spaces share profile cookie jar (**3,478 cookies** in doc example); **no CDP denylist** | Isolated browser context by default | Isolated headless daemon by default | Real Chrome profile; **6-entry CDP cookie denylist** |
| **Stealth / console events** | Auto-enables `egoAutomated.enable` (hides console from CDP until disabled) | Standard Playwright/CDP | Standard Chrome CDP | Standard Chrome `chrome.debugger` |
| **Telemetry & installer** | Binary telemetry disclosed (no opt-out in repo); macOS `install.sh` **unsigned + strips quarantine** | No SaaS telemetry noted | No SaaS telemetry noted | Default-on Strada telemetry (opt-out `PLAYWRITER_TELEMETRY=0`) |
| **Localhost port** | None in open-source client (native `globalThis.ego` bridge) | Stdio MCP default | Local daemon socket | `127.0.0.1:19988` (no token by default) |
| **Skill / doc payload** | 1.7 KB bootstrap + 25.8 KB on-demand guide | Tool schemas only | CLI `--help` / skill | 78.6 KB mandated `playwriter skill` read |
| **Measured latency / cost** | **Not measured** (vendor 31-task bench unverified) | $0.065 median, 20.7 s, 39/40 recall (per `playwright-cli.md`) | ~50 ms non-pointer, **~5,070 ms pointer**, `screenshot` 5/5 fail on macOS | **Not measured** |
| **Best fit** | Logged-in parallel desktop tasks if you trust a closed-source Chromium binary | **Default Verify-stage UI QA & CI** (open, isolated, proven recall/cost) | Shell/Makefile scripts with few pointer actions | Open-source authenticated real-Chrome debugging & full Playwright API |

## Agent / harness compatibility

| Agent / harness | Support | Integration / lock-in | Tested here? |
|-----------------|---------|-----------------------|--------------|
| Claude Code (`claude`) | native | `.claude-plugin` pure-Skill plugin (`ego@ego-agent-skills`) + `SKILL.md`; requires `ego lite` app | partial (40/40 packaging tests; not live) |
| Codex (`codex`) | native | `.codex-plugin` / `.agents/plugins/marketplace.json` pure-Skill plugin + `SKILL.md` | partial (packaging tests only) |
| Antigravity (`agy`) | compatible | Portable `SKILL.md` + shell `ego-browser nodejs` (no dedicated plugin manifest) | no |
| OpenCode (`opencode`) | native | `@ego-lite/opencode-plugin` adapter supporting OpenCode 1 & 2 | partial (adapter unit test; not live) |
| Pi (`pi`) | native | `@ego-lite/pi-plugin` package manifest (`pi-package`) | partial (packaging tests only) |
| Cursor / Copilot / Grok / WorkBuddy / QwenWork / DSH | native | Dedicated manifests/archives generated by `plugins/ego` | partial (40/40 packaging tests; not live) |

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | neutral | `TaskSpace`/`Page` API and `NativeOperationGate` are carefully engineered (40/40 plugin tests pass), but the browser engine, snapshot fidelity, and console-event suppression (`egoAutomated.enable`) were not tested live. |
| Speed | neutral | Single-round JS batching plausibly cuts tool-call latency vs one-action-per-call loops, but the vendor's 47–63% faster Real-World Bench claim is unverified here. |
| Maintainability | mixed | Compact 1.7 KB bootstrap skill and unified 10-host pure-Skill plugin packaging are strong; however, a non-Playwright custom API plus closed-source browser dependency increases lock-in and API-mismatch risk. |
| Safety | - | Closed-source Chromium binary (telemetry without documented opt-out), macOS `install.sh` downloading an unverified DMG and running `xattr -dr com.apple.quarantine` with `sudo` fallback, shared profile cookie jars with **no runtime CDP denylist**, and host-level Node.js execution offset the lack of a localhost TCP relay. |
| Cost Efficiency | neutral | Code-batching and the 1.7 KB bootstrap + 25.8 KB guide (vs `playwriter`'s 78.6 KB) should reduce token overhead, though no live token delta was measured here. |
| Verifiability | - | The core browser, snapshot generator, auto-updater, and telemetry are closed-source, `egoAutomated.enable` hides `Runtime.consoleAPICalled` by default, and vendor benchmarks could not be reproduced offline — limiting independent verification. |

## Verdict

**discovery-log — tentative read**

Do **not** replace `playwright-mcp` (STACK `ADOPT`) with `ego-lite` for Verify-stage UI checks. While the open-source client (`ego-browser`), `NativeOperationGate`, 1.7 KB bootstrap skill, and 10-host pure-Skill plugin packaging are well engineered (40/40 offline plugin tests passed), the actual `ego lite` browser is a **closed-source, macOS/Windows-only binary** with disclosed product telemetry (no repo-documented opt-out), an **unsigned macOS installer that strips Gatekeeper quarantine with `sudo` fallback**, **shared profile cookie jars with no runtime CDP denylist**, and an automatic **`egoAutomated.enable` stealth hook** that suppresses CDP console events. It also lacks Linux/CI support and exposes a non-Playwright API. Re-evaluate only if you specifically need parallel logged-in desktop browser tasks on macOS/Windows and accept a closed-source Chromium binary (or if the browser engine and macOS install verification are fixed/opened upstream); for general Verify-stage QA, keep `playwright-mcp` as default, `agent-browser` as conditional shell CLI, and `playwriter` as the open-source option for real-profile debugging.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [ego-lite](https://github.com/citrolabs/ego-lite) | tool | Code-driven browser harness, portable `SKILL.md`, and 10-host plugins (MIT) driving a separate closed-source macOS/Windows Chromium app with parallel Spaces (no runtime CDP cookie denylist; unsigned macOS installer strips quarantine) | One-call-per-click browser MCP/CLIs are slow and lose logins; wants batched JS scripts against parallel workspaces sharing user logins (caveat: closed-source binary + telemetry) | playwright, agent-browser, playwriter, browser-use |
