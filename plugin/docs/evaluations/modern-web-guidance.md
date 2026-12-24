# Evaluation: GoogleChrome/modern-web-guidance

**Repo:** [GoogleChrome/modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance)
**Stars:** 31,464 | **Last updated:** 2026-12-14 (pushed) | **License:** Apache-2.0
**Last verified:** 2026-12-23
**Dev loop stage:** Implement (build frontend HTML/CSS/JS) + Review (audit/modernize legacy web patterns)
**Layer:** Tooling (curated web-platform reference skills + offline-capable CLI)
**Agents / harnesses:** Claude Code, Codex CLI, Grok Build (Cursor), Gemini CLI, GitHub Copilot CLI, Kimi Code, Pi, Google Antigravity, Vercel Skills CLI

---

## What it does

A Google Chrome–stewarded (alongside Edge, Firefox, and MDN teams) agent-skill publish repo (`v1.0.5`, commit `f86bda7`) embedding **modern web platform expertise and Baseline browser-compatibility data** directly into coding agents. Unlike visual-taste skills (`impeccable`, `ui-ux-pro-max`), it targets *platform-API correctness and currency* — steering models away from bloated JS workarounds and legacy idioms toward native HTML/CSS/JS APIs with explicit fallback rules.

The repository ships **2 skills** (`244` Markdown files total, zero scripts, zero hooks, zero MCP servers):

1. **`modern-web-guidance`** (`SKILL.md` 8,956 B + `217` guides across `17` categories, `2.5M` total): covers `accessibility` (4), `built-in-ai` (5), `css` (18), `forms` (20), `html` (8), `js` (6), `performance` (29), `privacy` (1), `pwa` (2), `security` (17), `ui-atoms` (13), `ui-behaviors` (39), `ui-components` (25), `user-experience` (3), `visual-design` (23), `wasm` (1), and `webmcp` (3). README indexes `212` use-case guides and `284` web features. Guides embed live Baseline tiers (`53` mention `Widely available`, `126` mention `Limited availability`, `46` cite `Baseline since 2025`, `42` cite `Baseline since 2026`), plus **Origin Trial / volatile feature gates** controlled via `.mwgrc` (`allowOriginTrials`, `allowVolatileFeatures`).
2. **`chrome-extensions`** (`SKILL.md` 28 KB + `23` reference files, `168K` total): Manifest V3 rules, ephemeral service workers, offscreen documents, CSP/sandboxing, `chrome.userScripts` pitfalls, `Prompt API` wiring, and `CHROMEWEBSTORE.md` publishing/review guidance.

*Architecture note:* `GoogleChrome/modern-web-guidance` is a **publish target** (per `CONTRIBUTING.md`; source lives at `GoogleChrome/modern-web-guidance-src`). Its `SKILL.md` workflow instructs agents to call an npm CLI (`search`, `retrieve`, optional `legacy-scan` covering ~20% of the corpus) rather than reading the bundled `guides/` tree directly.

## Safety Gate audit (2026-12-23, `f86bda7` / `v1.0.5`)

- **License:** Mixed by content type — root `LICENSE` is **Apache-2.0** (software code), while `README.md` specifies **CC-BY 4.0** for documentation and guide content under `guides/`.
- **Repo contents (static check):** `273` non-`.git` files (`244` `.md`, `14` `.svg`, `11` `.json`, `1` `.toml`, `1` `.png`, `1` `LICENSE`, `1` `.gitignore`). **Zero** `.js`/`.mjs`/`.ts`/`.py`/`.sh` executables, **zero** hooks, **zero** MCP servers, **zero** credential/keychain/SSH/`.env` reads (the sole `.env` mention is a Chrome Web Store ZIP exclusion checklist line in `skills/chrome-extensions/SKILL.md:458`).
- **Gemini CLI policy:** `policies/modern-web-guidance.toml` sets `run_shell_command` matching `modern-web` to `decision = "ask_user"` in `plan` mode (`priority = 100`).
- **Supply-chain gap (CLI absent from publish repo):** `package.json` declares `"bin": { "modern-web-guidance": "skills/modern-web-guidance/modern-web.mjs" }`, but `skills/modern-web-guidance/modern-web.mjs` does **not** exist in this repo (only `SKILL.md` and `guides/`). At runtime, `SKILL.md` instructs agents to invoke unpinned `npx -y modern-web-guidance@latest` (and `79` markdown files embed `npx -y modern-web-guidance` cross-link commands). We did **not** execute any registry download or inspect the npm tarball in this offline audit.
- **Telemetry (DEFAULT-ON in the npm CLI):** Per `README.md` (lines 496–497, 654–668), when online the npm CLI sends **background anonymous usage telemetry by default**: installation counts, calling agent name, guide retrieval IDs, and **agent-generated CLI search queries** (e.g., `"dark mode scrollbar color-scheme"`); raw user prompts are reportedly not collected. Opt-out requires `--telemetry=false`, `"telemetry": false` in `.mwgrc` / `~/.mwgrc`, or `DISABLE_TELEMETRY=1` (note: `DO_NOT_TRACK=1` is **not** listed). `SKILL.md` does **not** pass `--telemetry=false` in its embedded `npx` commands, so installing without an explicit `.mwgrc` / env opt-out leaves telemetry enabled.
- **Verdict on Safety Gate:** **PASS WITH CONDITIONS** — the cloned content repo is completely clean pure Markdown + manifests, but adopting the `npx` CLI requires (1) accepting or explicitly opting out of default-on telemetry (`DISABLE_TELEMETRY=1` or `"telemetry": false` in `~/.mwgrc`/`.mwgrc`), and (2) reviewing/pinning the npm CLI fetched from `GoogleChrome/modern-web-guidance-src` rather than blindly running `@latest`.

## How we tested it

**Evidence:** MEASURED

Combined three layers of evidence (never modifying `~/.codex`, zero registry downloads, zero telemetry sent): (1) static audit of all `273` repo files and `11` plugin manifests, (2) lexical triggering check across both `SKILL.md` descriptions, and (3) **live 2-arm `codex exec` A/B** (`codex-cli 0.177.4`, isolated throwaway fixture `/tmp/eval-sandbox/fx-mwg`) comparing `baseline` vs `codex + modern-web-guidance` using the cloned **offline local `SKILL.md` + `guides/`** (simulating `search`/`retrieve` locally without `npx` network access), scored by a deterministic Python oracle (`score_mwg.py`).

### Test design — skills

- **Triggering:** Lexical proxy over `skills/modern-web-guidance/SKILL.md`'s `description:` (no `claude -p` harness run).
  - Positive set (6 web-platform prompts: light-dismiss modal dialog, responsive data table with container queries, auto-growing textarea and inline validation, dark mode scrollbar styling, improve LCP and INP Core Web Vitals, sanitize untrusted HTML input): **6/6** matched inside the trigger clause.
  - Negative set (6 non-web prompts: Postgres SQL migration, GitHub Actions Docker deploy, Python FastAPI ORM route, ESLint/tsconfig aliases, git rebase conflict, Vitest unit tests): **6/6** explicitly excluded in the `DO NOT trigger for:` clause.
  - `negative_clause_in_desc:` **`True`** for `modern-web-guidance` (includes `MANDATORY:` directive + explicit `DO NOT trigger for:` list). Note: `chrome-extensions/SKILL.md` has **`False`** (no negative clause; 879 chars of Chrome-extension terms).
- **Output A/B:** Live 2-arm **`codex exec`** run (`--ephemeral --ignore-user-config --skip-git-repo-check -s workspace-write --json`, `codex-cli 0.177.4`) building a self-contained single-file `index.html` for **Harbor Ops** (Release Notes & Feedback Portal). The prompt described **6 user-visible capabilities without naming any modern APIs**:
  1. Confirmation modal dialog (click-outside + Esc dismiss, animated open/close with backdrop + reduced motion, prevent background scroll).
  2. Contextual help popover (top-layer overlay, Esc/click-outside, no custom modal trap).
  3. Feedback form (post-interaction validation + synced screen-reader invalid state, vertically auto-growing textarea capped ~3–10 lines, `#0f766e` themed native checkbox/range).
  4. Release schedule table (container-width responsive stacked cards `<600px`, sticky column/row headers, keyboard-scrollable region).
  5. Mutually exclusive 3-item FAQ accordion (no headings inside `<summary>`).
  6. Client-side release utility script (non-mutating sort, group by `status`, deep-clone settings with `Date` + `Set`, safe DOM rendering).
  - `baseline`: raw brief (`2,918` B, empty workspace).
  - `with-skill`: identical brief + instruction to read `.mwg/SKILL.md` and search/retrieve from local `.mwg/guides/` offline instead of `npx` (`3,421` B; `.mwg/` holds the exact cloned `SKILL.md` + `217` guides). Both arms independently discovered an existing Playwright install in `~/.npm` to self-verify their generated HTML.
  - Scored with `/tmp/eval-sandbox/fx-mwg/score_mwg.py` (**24 deterministic modern-web checks** + **4 non-Widely-Baseline fallback checks** + legacy anti-pattern scan; every regex match was manually spot-checked against both HTML files).

| Metric | Baseline (`codex`) | `codex + modern-web-guidance` *(offline local)* |
|---|---:|---:|
| Prompt size (bytes) | 2,918 | 3,421 |
| Wall-clock | 3m19s | **2m54s** *(−25s)* |
| Input / cached / output tokens | 192,772 / 174,768 / 8,312 | 286,670 / 265,163 / **7,390** |
| Reasoning output tokens | 159 | **49** |
| Commands executed | 8 | 11 |
| Output size (bytes / lines) | 20,396 / 370 | **17,355 / 318** *(−15%)* |
| **Core modern-web checks (of 24)** | **15/24 (62.5%)** | **23/24 (95.8%, +33.3pp)** |
| **Fallback-hygiene checks (of 4)** | **1/4** | **3/4** |
| Legacy anti-patterns flagged | 1 (`html:has(dialog[open]) { overflow: hidden }`) | 1 (`html:has(dialog[open]) { overflow: hidden }`) |

**Exact 8 core deltas (`baseline` → `with-skill`):**
- `dialog_closedby_any`: `false` → **`true`** (`<dialog closedby="any">`)
- `dialog_overscroll_contain`: `false` → **`true`** (`dialog:modal` + `dialog::backdrop` `overscroll-behavior: contain`)
- `top_layer_starting_style`: `false` → **`true`** (`@starting-style`)
- `transition_allow_discrete`: `false` → **`true`** (`transition-behavior: allow-discrete` outside shorthand)
- `transition_overlay`: `false` → **`true`** (`overlay` transitioned for top-layer exit)
- `user_invalid_css`: `false` → **`true`** (`:user-invalid`)
- `field_sizing_content`: `false` → **`true`** (`field-sizing: content`)
- `textarea_lh_bounds`: `false` → **`true`** (`min-height: calc(3lh + 22px); max-height: calc(10lh + 22px)`)

**Exact 2 fallback deltas (`baseline` → `with-skill`):**
- `fb_closedby_feature_detect`: `false` → **`true`** (`if (!('closedBy' in modal))`)
- `fb_field_sizing_guard`: `false` → **`true`** (`if (!CSS.supports('field-sizing:content'))`)
- *(Both arms missed `fb_accent_color_supports` — `@supports not (accent-color: ...)` — even though `brand-consistent-forms.md` prescribes it.)*
- *(Both arms passed `native_dialog_showModal`, `dialog_no_redundant_aria_modal`, `reduced_motion`, `native_popover`, `aria_invalid_synced`, `accent_color`, `table_container_query`, `table_sticky_headers`, `table_region_keyboard_scroll`, `exclusive_details_name`, `details_no_heading_in_summary`, `toSorted()`, `Object.groupBy()`, `structuredClone()`, and zero `JSON.parse(JSON.stringify(...))`.)*

## What worked

- **Huge, clean measured uplift on newly-available / limited-availability platform APIs.** On the live Codex A/B, `with-skill` lifted core checks from **15/24 (62.5%) to 23/24 (95.8%, +33.3pp)** and fallback hygiene from **1/4 to 3/4**, while producing a **15% smaller** `index.html` (`17.4 KB` vs `20.4 KB`), **11% fewer output tokens** (`7,390` vs `8,312`), **69% fewer reasoning tokens** (`49` vs `159`), and finishing **25 seconds faster** (`2m54s` vs `3m19s`).
- **Exceptionally crisp Baseline & gotcha density.** Guides encode subtle real-world bugs models routinely miss — e.g., Firefox parsing `transition-behavior: allow-discrete` without actually transitioning `display`, `dialog::backdrop` needing `overflow: hidden` so `overscroll-behavior: contain` takes effect, `structuredClone` throwing on own enumerable functions/Proxies, `toSorted()` turning sparse holes dense, and Safari `accent-color` checkmark-inversion bugs.
- **Best-in-class triggering hygiene on the main skill.** `modern-web-guidance/SKILL.md` matched **6/6** web-platform prompts and explicitly excluded **6/6** backend/infra/tooling prompts in its `DO NOT trigger for:` clause.
- **Pure Markdown repo with broad multi-harness packaging.** Zero executable code, zero hooks, and first-class manifests for Claude Code, Codex, Cursor/Grok, Gemini CLI, GitHub Copilot, Kimi, and Pi.
- **Current through late 2026.** `42` guides cite `Baseline since 2026` dates (e.g., Trusted Types `2026-02-24`, Container style queries `2026-05-19`, `field-sizing` `2026-06-16`, `sibling-count()` `2026-08-18`, `progress()` `2026-09-01`, `autocorrect` `2026-09-11`, Scroll-driven animations `2026-10-27`).

## What didn't work or surprised us

- **Default-on telemetry & missing CLI source in the publish repo.** `SKILL.md` runs unpinned `npx -y modern-web-guidance@latest` without `--telemetry=false`, sending agent-generated search queries and guide IDs when online unless opted out via `DISABLE_TELEMETRY=1` or `.mwgrc` (`DO_NOT_TRACK=1` is not honored). Meanwhile `modern-web.mjs` isn't present in this repo — it ships only via npm from `modern-web-guidance-src`.
- **Internal inconsistency between overlapping dialog guides.** `guides/ui-behaviors/light-dismiss-a-dialog.md` (line 71) prescribes `if (event.target !== dialog)` on `click` as its `closedby` fallback, whereas `guides/ui-components/dialog.md` (line 158) explicitly warns *against* `event.target` (it fires on dialog padding/gaps) and prescribes `pointerdown`/`pointerup` bounds checks instead.
- **Prompt guidance alone still leaked 1 forbidden legacy pattern and missed 1 required fallback.** Even after reading `prevent-page-scroll-under-modal-dialog.md` (which forbids `overflow: hidden` on `html`/`body`), Codex still emitted `html:has(dialog[open]){overflow:hidden}` alongside `overscroll-behavior: contain`, and skipped the `@supports not (accent-color: ...)` fallback prescribed by `brand-consistent-forms.md`.
- **1.49× input token overhead.** `286,670` input tokens vs `192,772` baseline (+93.9K, 92.5% cached), though net wall-clock and output tokens were both *lower* because Codex spent less time thinking and re-deriving platform workarounds.
- **Mixed license & aggressive `MANDATORY:` framing.** Code is Apache-2.0 while `guides/` content is CC-BY 4.0. Also, `SKILL.md`'s `"MANDATORY: Execute FIRST for all HTML/CSS and clientside JS tasks"` can add network/latency overhead on trivial edits when invoked via `npx` online.
- **Baseline model already handled older 2023–2024 features well.** Without the skill, Codex already got `popover`, `<details name>`, `@container`, `toSorted()`, `Object.groupBy()`, `structuredClone()`, and `accent-color` right — confirming the skill's real ROI is concentrated in **2024–2026 APIs and subtle platform fallbacks**, not baseline HTML/JS.

## Agent / harness compatibility

| Harness | Support | Notes |
|---|---|---|
| Claude Code | Full (Skill + Plugin manifest) | `.claude-plugin/marketplace.json` + `plugin.json` v1.0.5 (note: README warns `claude-plugins-official` stopped updating at v0.0.194) |
| Codex CLI | Full (Skill + Plugin manifest) | `.codex-plugin/plugin.json` v1.0.5; verified offline with `codex-cli 0.177.4` |
| Grok Build / Cursor | Full (Skill + Plugin manifest) | `.cursor-plugin/plugin.json` + `.grok-plugin/marketplace.json` |
| Gemini CLI | Full (Extension + Policy TOML) | `gemini-extension.json` + `policies/modern-web-guidance.toml` (`ask_user` in plan mode) |
| GitHub Copilot CLI | Full (Plugin manifest) | `.github/plugin/plugin.json` |
| Kimi Code | Full (Plugin manifest) | `kimi.plugin.json` wiring both skills |
| Pi | Full (`package.json` `pi.skills`) | `"keywords": ["pi-package"]`, `"pi": { "skills": ["./skills"] }` |
| Google Antigravity / `.agents` | Full (Marketplace manifest) | `.agents/plugins/marketplace.json` |

*Note:* All plugin manifests ship pure skill content; none install hooks or MCP servers. Install commands documented in upstream `README.md` are **not** reproduced as verified here because offline evaluation did not execute registry installs.

## Quality signals affected

| Signal | Impact | Evidence |
|---|---|---|
| Correctness | + | **Measured:** live Codex A/B rose from **15/24 (62.5%)** to **23/24 (95.8%, +33.3pp)** on modern HTML/CSS/JS checks, and fallback hygiene rose from **1/4** to **3/4** (`closedby`, `@starting-style`, `allow-discrete`, `overlay`, `:user-invalid`, `field-sizing`, `lh` bounds, `overscroll-behavior: contain`) |
| Speed | + | **Measured:** `with-skill` finished in **2m54s** vs **3m19s** baseline (**−25s**), with reasoning tokens dropping **159 → 49** (−69%) — though online `npx` calls would add network latency on cold cache |
| Maintainability | + | **Measured:** output was **15% smaller** (`17.4 KB / 318 lines` vs `20.4 KB / 370 lines`), replacing brittle custom animation/validation workarounds with declarative platform primitives and explicit fallback guards |
| Safety | neutral | Cloned repo is pure Markdown + manifests (zero code/hooks/credentials); **offset** by default-on anonymous telemetry in the unpinned `@latest` npm CLI (absent from this publish repo) and `CC-BY 4.0` guide licensing |
| Verifiability | + | `24` objective DOM/CSS/JS checks + `4` fallback checks scored deterministically (`score_mwg.py`); upstream also publishes calibrated Playwright eval tables (self-reported, not re-run here); minor deduction for the `light-dismiss-a-dialog.md` vs `dialog.md` fallback discrepancy |
| Cost Efficiency | neutral | **1.49×** input tokens (`286,670` vs `192,772`, 92.5% cached) offset by **−11%** output tokens (`7,390` vs `8,312`) and **−69%** reasoning tokens (`49` vs `159`) |

## Verdict

**CONDITIONAL** — `adopt-if:` **you build frontend web UIs (or Chrome extensions) and either (a) vendor/read the local `guides/` Markdown offline, or (b) opt out of the npm CLI's default-on telemetry (`DISABLE_TELEMETRY=1` or `"telemetry": false` in `.mwgrc`/`~/.mwgrc`) and accept running a Node CLI fetched from `modern-web-guidance-src`.**

**How it compares against `web-quality-skills` (already in `STACK.md`), `impeccable`, and `ui-ux-pro-max`:**
- **`web-quality-skills`** (`ADOPT`, already in `STACK.md`) = **audit/ops layer** — WCAG 2.2 compliance (2.5.7/2.5.8/3.3.7/3.3.8), Core Web Vitals (LCP/INP/CLS) diagnostics, technical SEO, and security headers (CSP/SRI/Trusted Types). **Low overlap** except on CWV/security/a11y where both reference newer APIs; `modern-web-guidance` goes *much* deeper on **217 UI/CSS/DOM/JS implementation recipes** (`<dialog closedby>`, `@starting-style`, `field-sizing`, `:user-invalid`, WebMCP, Chrome MV3) that `web-quality-skills` does not cover.
- **`impeccable`** (`CONDITIONAL`) = **visual anti-slop & refinement layer** (`critique`, `polish`, 63-rule Rust detector + edit hook). Orthogonal axis: taste/craft vs platform APIs.
- **`ui-ux-pro-max`** (`CONDITIONAL`) = **greenfield design-system & token generator** across 23 stacks including native mobile/desktop. Orthogonal axis: palettes/typography/tokens vs browser-native APIs & Baseline fallbacks.
- Do **not** install for backend-only or CLI repos. For web teams already using `web-quality-skills`, `modern-web-guidance` is a **high-ROI complement during Implement** (especially via vendored local guides with zero telemetry), not a replacement.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance) | skill | Google Chrome–stewarded 217-guide modern web platform + Baseline compatibility skill pack plus Chrome Extensions MV3 skill | Agents emit legacy JS/CSS workarounds instead of modern 2024–2026 HTML/CSS/JS APIs and miss subtle browser fallbacks | web-quality-skills (partial CWV/a11y/security overlap), impeccable (orthogonal: visual craft), ui-ux-pro-max (orthogonal: design systems) |
