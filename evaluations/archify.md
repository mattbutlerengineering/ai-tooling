# Evaluation: archify

**Repo:** [tt-a1i/archify](https://github.com/tt-a1i/archify)
**Stars:** 113,748 | **Last updated:** 2026-12-23 (pushed) | **License:** Apache-2.0
**Last verified:** 2026-12-23
**Dev loop stage:** Plan (Code Understanding)
**Layer:** Tooling
**Agents / harnesses:** claude, codex, opencode, other

---

## What it does

Agent skill (v3.4.0) turning an idea, plan, Mermaid draft, PR diff, or codebase into a validated, self-contained interactive HTML diagram (10 diagram types) or one-page explainer — plus built-in static Code Analysis, guided Story decks/video/PPTX exports, and a companion `archify-pr` skill.

Archify pairs a portable `SKILL.md` prompt layer with a standalone Node.js (`>=18`) CLI (`archify/bin/archify.mjs`) that requires no `npm install` inside the skill package. When asked to diagram a repository, the agent runs `draft <type> --repo-root <checkout>` to gather source excerpts into `EVIDENCE.md`, writes a typed JSON IR (`architecture`, `workflow`, `sequence`, `dataflow`, `lifecycle`, `erd`, `class`, `tree`, `timeline`, or `waterfall`), and invokes `deliver` or `finalize` to validate schema + geometric composition (orthogonal routing, label clearances, crossings, corridors, border runs, legend clearance) and embed the rendered SVG into a single offline HTML viewer with bundled fonts and interactive exploration (focus, reach tracing, route probing, semantic lens, offline direct edit). Separately, `code-analysis prepare` runs bundled language adapters (including bundled `typescript@5.9.3`) to emit an interactive dependency Atlas HTML report and surface import cycles, coupling hubs, and complexity hotspots.

> **License history note:** Archify transitioned from MIT to Apache-2.0 (`LICENSE`, `archify/package.json`, `SKILL.md`). Pre-transition commit `82c7e0f089a02a4d514714adf37dc2061682da5f` and the separately versioned `integrations/deepseek-harness` adapter remain MIT; historical notices are preserved in `NOTICE` and `LICENSE-MIT`.

## How we tested it

**Evidence:** RUN

**Hands-on** — executed offline on macOS (Node `v22.22.3`, zero `node_modules`) inside an isolated `HOME=/tmp/eval-drain/home-archify` with `ARCHIFY_UPDATE_CHECK_DISABLED=1`, against the cloned repository at `/tmp/eval-drain/archify` (v3.4.0) and a tiny 3-file TypeScript fixture Git repo (`/tmp/eval-drain/fixture-archify`) containing a planted module-scope import cycle (`src/cache.ts` ↔ `src/db.ts`) and a decoy `.env` secret file. **Not run:** live LLM skill authoring/triggering, headless-browser `browser-check` / visual screenshot review, Story video/PPTX export, and `archify-pr` GitHub/GitLab attachment (no live model session, no browser check, and no network access). No external registry install command was run or verified.

```bash
# 1. Runtime diagnostics (zero npm install needed)
HOME=/tmp/eval-drain/home-archify ARCHIFY_UPDATE_CHECK_DISABLED=1 \
  node /tmp/eval-drain/archify/archify/bin/archify.mjs doctor

# 2. Demo & standalone diagram delivery + provenance checks
HOME=/tmp/eval-drain/home-archify ARCHIFY_UPDATE_CHECK_DISABLED=1 \
  node /tmp/eval-drain/archify/archify/bin/archify.mjs demo /tmp/eval-drain/out-archify/demo
HOME=/tmp/eval-drain/home-archify ARCHIFY_UPDATE_CHECK_DISABLED=1 \
  node /tmp/eval-drain/archify/archify/bin/archify.mjs deliver architecture \
  /tmp/eval-drain/archify/archify/examples/web-app-auto.architecture.json \
  /tmp/eval-drain/out-archify/web-app.html --json
HOME=/tmp/eval-drain/home-archify ARCHIFY_UPDATE_CHECK_DISABLED=1 \
  node /tmp/eval-drain/archify/archify/bin/archify.mjs check \
  /tmp/eval-drain/out-archify/web-app.html --json
HOME=/tmp/eval-drain/home-archify ARCHIFY_UPDATE_CHECK_DISABLED=1 \
  node /tmp/eval-drain/archify/archify/bin/archify.mjs deliver sequence \
  /tmp/eval-drain/archify/archify/examples/cache-miss-request.sequence.json \
  /tmp/eval-drain/out-archify/cache-miss.html --json
HOME=/tmp/eval-drain/home-archify ARCHIFY_UPDATE_CHECK_DISABLED=1 \
  node /tmp/eval-drain/archify/archify/bin/archify.mjs deliver explainer \
  /tmp/eval-drain/archify/archify/examples/delivery.explainer.json \
  /tmp/eval-drain/out-archify/explainer.html --json

# 3. Repository draft & static Code Analysis on tiny fixture repo
cd /tmp/eval-drain/out-archify
HOME=/tmp/eval-drain/home-archify ARCHIFY_UPDATE_CHECK_DISABLED=1 \
  node /tmp/eval-drain/archify/archify/bin/archify.mjs draft architecture \
  --repo-root /tmp/eval-drain/fixture-archify \
  --brief "Map user lookup, cache miss, and audit flow" --json
HOME=/tmp/eval-drain/home-archify ARCHIFY_UPDATE_CHECK_DISABLED=1 \
  node /tmp/eval-drain/archify/archify/bin/archify.mjs code-analysis prepare \
  /tmp/eval-drain/fixture-archify --out /tmp/eval-drain/out-archify/analysis \
  --language ts --locale en

# 4. Offline unit tests
HOME=/tmp/eval-drain/home-archify ARCHIFY_UPDATE_CHECK_DISABLED=1 \
  node /tmp/eval-drain/archify/scripts/run-tests.mjs test/core-smoke.test.mjs
cd /tmp/eval-drain/archify/archify/modules/code-analysis && \
  node --test test/go-module.test.mjs test/python-calls.test.mjs
```

### Observed results

| Surface | Result | Notes |
|---------|--------|-------|
| `doctor` | **29/29 `[ok]`** | Standalone validators, all 10 diagram types, explainer, and story runtimes ready on Node `v22.22.3` with zero `node_modules` |
| `demo` | **PASS** | Generated `archify-demo.html` (`1.2 MB`) |
| `deliver` + `check` (`architecture`) | **9/9 checks pass** | `web-app.html` (`1,210,716` bytes), `compositionStatus: pass`, 0 errors / 0 warnings, `provenance: current`, SHA-256 receipt verified; `update.reason: "disabled"` honored env flag |
| `deliver` (`sequence`) | **9/9 checks pass** | `cache-miss.html` (`1,211,017` bytes), 0 errors / 0 warnings |
| `deliver` (`explainer`) | **4/4 checks pass** | `explainer.html` (`216,656` bytes), 1 non-fatal warning (`explainer/writing-scope-length` on the bundled example) |
| `draft architecture` (fixture repo) | **PASS** | Extracted 3 clauses (`Q1`: 4, `Q2`: 6, `Q3`: 3; `unresolved: []`); decoy `.env` excluded from `EVIDENCE.md` |
| `code-analysis prepare` (fixture repo) | **PASS** | Bundled `typescript@5.9.3` analyzed 3 files with 0 parse errors, caught planted `coupling/import-cycle` (`src/cache.ts → src/db.ts → src/cache.ts`, severity `error`), emitted `repo.analysis.html` (`434 KB`); decoy `.env` excluded |
| XSS payload escaping probe | **6/6 escaped** | Injected `<script>alert(1)</script>`, `<img src=x onerror=alert(1)>`, and `safe"quote` into `meta.title`, `label`, and `sublabel`; all 6 occurrences emitted as `&lt;` / `&gt;` / `&quot;` across `<title>`, `<h1>`, SVG `<title>`, `data-node-label`, `aria-label`, `data-node-sublabel`, and `<tspan>` |
| `test/core-smoke.test.mjs` | **FAIL (missing devDeps)** | `ERR_MODULE_NOT_FOUND: Cannot find package 'parse5'` (repo root devDeps not installed offline) |
| `code-analysis` `node --test` (2 files) | **17/20 pass** | All 17 Python call-analysis tests passed; 3 Go module tests failed solely because `go` binary is not installed on this host |

## Safety gate audit

Static source audit across `archify/`, `archify-pr/`, `viewer/`, and `integrations/github-action/`, plus inspection of all three generated HTML artifacts (`web-app.html`, `repo.analysis.html`, `explainer.html`):

- **Generated HTML external CDN loads:** **PASS (clean).** Zero `<script src=...>`, zero external `<link href=...>`, and zero CDN/font/analytics URLs (`fonts.googleapis`, `jsdelivr`, `unpkg`, `cdnjs`, `googletagmanager`, `plausible`, `posthog`, `sentry`) in `archify/assets/template.html`, `viewer/fonts.css`, `web-app.html`, `repo.analysis.html`, and `explainer.html`. JetBrains Mono and Excalifont are bundled inline (`explainer.html` contains only a `data:image/svg+xml` favicon). The only `https://` strings in generated `web-app.html` are plain-text license/attribution notices and static links to `archify.si` / `github.com/tt-a1i/archify`.
- **Generated HTML/JS XSS & URL hygiene:** **PASS (clean).** Runtime injection probe escaped 6/6 payloads. Renderers use centralized `escapeHtml` / `esc` / `escapeXml` helpers (`archify/renderers/shared/i18n.mjs`, `svg-bake.mjs`, `explainer/inline.mjs`, `code-analysis/overlay/client/{overlay,atlas}.js`). `svg-bake.mjs` rejects `javascript:` URLs (`svg/javascript-url`), `overlay.js:1164` allowlists only `http:` / `https:` links, `explainer/check.mjs:2003` explicitly guards against `innerHTML` with `words.`, and `viewer/sketch-surface.js` only saves/restores SVG `<marker>` `innerHTML` from the local document. `code-analysis serve` binds strictly to `127.0.0.1` with a per-session `X-Analysis-Token` header. Story browser verification explicitly blocks all external HTTP/WS requests (`Network.setBlockedURLs` in `archify/story/cli.mjs:531`).
- **Telemetry & update checks:** **LOW-RISK / DISCLOSED.** No analytics or telemetry SDKs send repo data, prompts, or identifiers. **However**, `finalize` and `deliver` run a **default-on** background update check (`archify/bin/delivery-update.mjs` → `scripts/check-update.mjs`) that spawns a detached child process (`1s` wait, `6s` background deadline, `24h` TTL, `32 KB` response cap) to GET the fixed static manifest `https://archify.si/skill-updates/archify/stable.json`. It never auto-downloads or installs updates, and setting `ARCHIFY_UPDATE_CHECK_DISABLED=1` disables both networking and reminder-state writes (verified in our receipt: `"reason": "disabled"`). Note that generated explainer pages also include a static colophon menu linking to `https://github.com/tt-a1i/archify`, issues, and the maintainer's email (no automatic network calls).
- **Hooks & persistence:** **PASS (clean).** No `postinstall` / `preinstall` lifecycle scripts in root or `archify/package.json`. No auto-installed git hooks. `archify/SKILL.md` and `archify-pr/SKILL.md` instruct agents to write a mode line (`[archify explainer: ...]`, `[archify pr: ...]`) into `~/.claude/CLAUDE.md`, `~/.codex/AGENTS.md`, or `~/.config/devin/AGENTS.md` **only when explicitly asked by the user**.
- **Credential reads & secret exclusion:** **PASS (clean).** No reads of `~/.ssh`, `~/.aws`, `~/.npmrc`, cookies, or keychains. `GH_TOKEN`/`GITHUB_TOKEN` are read only inside the opt-in PR import/review modules (`modules/code-analysis/bin/import-review.mjs`, `lib/pull-request.mjs`) and `integrations/github-action/`. Both `bin/investigation/snapshot.mjs:54` and `explainer/sources.mjs:14` enforce explicit secret-file deny-lists (`.env*`, `.npmrc`, `.netrc`, `.ssh`, `.aws`, `.gnupg`, `.kube`, `id_rsa*`, `credentials*`, `secrets*`, `*.pem`, `*.key`, `*.p12`, `*.pfx`, `*.keystore`). Verified on our fixture repo: `.env` (`SECRET_KEY`) did not appear in either `EVIDENCE.md` or `analysis/`.
- **Commercial sponsor notice (non-security):** `README.md` prominently lists paid API-relay sponsors (Modelflare, OpenLux, Yuzuapi) alongside Devin. None of those services are wired into the runtime code audited here.

## Test design

- **Task/corpus:** (1) bundled examples (`web-app-auto.architecture.json`, `cache-miss-request.sequence.json`, `delivery.explainer.json`); (2) tiny 3-file TypeScript Git fixture (`/tmp/eval-drain/fixture-archify`) with a planted `src/cache.ts ↔ src/db.ts` import cycle and decoy `.env` file; (3) XSS injection copy of `web-app-auto.architecture.json`.
- **Baseline:** No with/without agent baseline was run (offline sandbox without a live LLM session).
- **Harness(es) tested:** Standalone Node.js CLI (`archify/bin/archify.mjs`), isolated `HOME=/tmp/eval-drain/home-archify`, no agent harness.
- **Metric:** Check pass counts (`k/N`), artifact byte size, defect detection (planted cycle found), secret exclusion (`0` leaks), XSS escaping (`6/6`), unit test pass counts (`17/20`).
- **Reproduce:** See commands under "How we tested it".

### Test design — skills

- **Triggering:** Not run — `archify` and `archify-pr` descriptions require a live model session to evaluate should-fire / shouldn't-fire prompts. From reading `SKILL.md`, note that both skills default to *proactive-offer* modes (`explainer: offer`, `archify-pr: ask`), which can add conversational suggestions unless opted out with `[archify explainer: on-demand]` and `[archify pr: on-demand]`.
- **Output A/B:** Not run — the deterministic CLI rendering, validation, `draft`, and `code-analysis` stages were executed directly; LLM-authored diagram quality, coordinate repair loops, and token cost vs. prose/Mermaid baselines are unmeasured.

## What worked

- **True zero-install, offline standalone runtime.** All 29 `doctor` checks passed on Node `v22.22.3` with no `node_modules`. Even `code-analysis` bundles `typescript@5.9.3` directly, enabling immediate static analysis without repo installs.
- **Machine-checkable geometric validation & provenance.** `deliver` and `check` verify 9 structural/aesthetic invariants (single finite SVG, orthogonal arrows, clearances, crossings, corridors, border runs, route rhythm, legend clearance) and bind HTML artifacts to input JSON via SHA-256 receipts.
- **Accurate planted-cycle detection and secret hygiene.** `code-analysis prepare` caught `src/cache.ts → src/db.ts → src/cache.ts` cleanly with zero parse errors, and both `draft` and `code-analysis` excluded the decoy `.env` file.
- **Strong offline/security posture.** Zero external CDN loads across all generated HTML artifacts, escaped 6/6 XSS payloads at runtime, `127.0.0.1` + token-protected local server, no telemetry payloads, and an explicit `ARCHIFY_UPDATE_CHECK_DISABLED=1` kill switch.

## What didn't work or surprised us

- **Default-on background update check phones home to `archify.si`.** Even though it fetches only a static manifest with no telemetry payload, `finalize` / `deliver` spawns a detached background Node process on every run unless `ARCHIFY_UPDATE_CHECK_DISABLED=1` is set — worth setting explicitly in air-gapped or strict-egress environments.
- **Heavy standalone HTML artifacts.** Single architecture/sequence diagrams weigh `~1.2 MB` each because fonts and the full interactive viewer runtime are embedded inline (vs. `~212 KB` for explainers and `~434 KB` for `repo.analysis.html`). Good for offline portability, bulky to commit directly to Git.
- **Full repository test suite needs devDependencies and language SDKs.** `test/core-smoke.test.mjs` fails offline without `parse5` (and root devDeps); `code-analysis` Go tests require a local `go` SDK (3/20 failed here because `go` is absent).
- **Default opt-out UX nags.** Both `archify` (explainer offers) and `archify-pr` (PR diagram offers) default to offering unsolicited follow-ups unless the user places opt-out tags in global rules files.
- **LLM authoring loop and visual rendering remain untested.** This run verified the deterministic engine and safety posture, not whether an agent reliably authors clean JSON IR in one pass or how the diagrams look in a real browser.

## Agent / harness compatibility

| Agent / harness | Support | Integration / lock-in | Tested here? |
|-----------------|---------|-----------------------|--------------|
| Claude Code (`claude`) | native | Portable `SKILL.md` (`archify`, `archify-pr`) + Node CLI; reads `~/.claude/CLAUDE.md` for mode rules | no |
| Codex (`codex`) | native | Portable `SKILL.md` + Node CLI; reads `~/.codex/AGENTS.md` for mode rules | no |
| Antigravity (`agy`) | partial | Portable `SKILL.md` + standalone Node CLI (not named in README switcher) | no |
| OpenCode (`opencode`) | native | Portable `SKILL.md` + Node CLI (named in README switcher) | no |
| OMP (`omp`) | partial | Portable `SKILL.md` + standalone Node CLI (not named in README switcher) | no |
| Other agents | native | Named support for Cursor, GitHub Copilot, Devin; adapters in `integrations/` for Hermes Agent (`plugin.yaml`), DeepSeek Harness, and GitHub Action (`archify-action`) | no |

*The standalone CLI (`archify/bin/archify.mjs`) was tested offline directly; no agent harness executed the skill end-to-end here.*

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | + | Deterministic schema + 9/9 geometric validation checks pass and `code-analysis` caught the planted import cycle; LLM-authored diagram faithfulness to complex repos is untested |
| Speed | neutral | Local CLI commands completed in seconds offline, but full agent authoring + repair loops + optional `browser-check` were not timed |
| Maintainability | + | Typed JSON IR, SHA-256 provenance receipts, and `archify-action` CI drift guard make diagrams reproducible and diffable rather than stale prose |
| Safety | + | Zero external CDNs, 6/6 XSS payloads escaped, `.env` decoy excluded, `127.0.0.1` token-gated server, no telemetry payloads; minor caveat for default-on static update check (`ARCHIFY_UPDATE_CHECK_DISABLED=1` disables it) |
| Cost Efficiency | neutral | Deterministic render/analysis uses zero tokens; LLM authoring/repair loop token cost was not measured |
| Verifiability | + | Every delivered HTML carries SHA-256 provenance linking back to its JSON IR and passes machine-checkable layout/clearance checks; `EVIDENCE.md` separates source excerpts from diagram claims |

## Verdict

**CONDITIONAL** — `adopt-if: human-facing-diagrams`

Archify solves a **different problem** from its nearest catalog peers and is best treated as complementary rather than a replacement:

- vs. **`codegraph` (STACK, `ADOPT`):** `codegraph` is an always-on, auto-syncing SQLite AST graph over MCP built for fast mid-loop *agent* queries (`callers`, `impact`, `explore`). Archify is a *human-facing* diagram, explainer, PR-diff visual, and static-diagnosis generator producing validated standalone HTML. Run both if you want live agent code navigation *and* polished human visuals.
- vs. **`graphify` (`CONDITIONAL`):** `graphify` builds cross-document knowledge graphs (code + prose + images + SQL) with community detection and surprising-connection discovery via subagent extraction. Archify focuses on curated, typed architecture/sequence/workflow diagrams and one-page explainers with strict geometric validation.
- vs. **`Understand-Anything` (`discovery-log`):** Closest overlap on `code-analysis` / visual onboarding, but Archify ships a zero-install Apache-2.0 CLI with 10 validated diagram types, CI drift guard (`archify-action`), Story exports, and passed our offline safety/XSS/cycle-detection checks — whereas `Understand-Anything` centers on a heavier multi-agent LLM + Tree-sitter web dashboard.

Worth adopting when you need shareable, self-contained, source-backed HTML diagrams, explainers, or PR change visuals across a multi-agent fleet (`claude`, `codex`, `opencode`, and portable-skill/CLI hosts). Set `ARCHIFY_UPDATE_CHECK_DISABLED=1` in restricted environments and `[archify explainer: on-demand]` / `[archify pr: on-demand]` if you prefer no unsolicited offers. Before promoting to `ADOPT`, run a live model-session A/B (triggering + authoring token cost + `browser-check` visual inspection) on a real repository.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [archify](https://github.com/tt-a1i/archify) | skill | Agent skill (Apache-2.0, ★113.7K) turning ideas, plans, PR diffs, or codebases into validated standalone interactive HTML diagrams, explainers, and static code analysis | Agents describe architecture in prose or static images; need verifiable, offline interactive visuals humans can explore and share | codegraph, graphify, Understand-Anything, excalidraw-diagram-skill, SeeCode, architecture-drawer |
