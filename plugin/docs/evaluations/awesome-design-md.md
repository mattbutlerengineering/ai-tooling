# Evaluation: awesome-design-md

**Repo:** [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md)
**Stars:** 145,080 | **Last updated:** 2026-12-21 (pushed) | **License:** MIT
**Last verified:** 2026-12-23
**Dev loop stage:** Skills & Plugins (Reference)
**Layer:** Process
**Agents / harnesses:** agnostic

---

## What it does

A **pure-Markdown reference collection** of **134 brand-extracted `DESIGN.md` documents** (`4.08 MB` across `design-md/*/DESIGN.md`, commit `990a5dc`) curated by VoltAgent to let developers drop a public website's visual language (colors, typography, spacing, border radii, components, elevation, shapes, do's/don'ts) into a project root for AI coding agents or design tools to read. Unlike installable skills or linters in this cluster, it ships **no `SKILL.md`, no plugin manifest, no CLI, no scripts, and no rules engine** — it is static reference content paired with a commercial funnel to `getdesign.md` (`DESIGN.md Pro` and paid priority generation requests).

## Safety Gate audit (2026-12-23, `990a5dc`)

- **Zero code / executable footprint:** Across the entire working tree (excluding `.git`): **219 `.md`**, **2 `.yml`**, **1 `.svg`** (`assets/design-md-pro.svg`, `41,490 B` — verified **no `<script>`**, **no `<foreignObject>`**, only `w3.org` XML namespaces), and **2 extensionless** (`LICENSE`, `.gitignore`). **0 executable files, 0 scripts, 0 hooks, 0 telemetry, 0 external image/tracking pixels** in any `DESIGN.md` (`0/134`).
- **Prompt-injection & command scan (all 219 `.md` files):** **0 hits** for `ignore prior/previous instructions`, `rm -rf`, `pip install`, `<script>`, or `eval(`/`exec(`.
  - **2 benign `curl | sh/bash` documentation hits:** `design-md/opencode.ai/DESIGN.md:409` and `design-md/ollama/DESIGN.md:420` quote each site's homepage install-snippet UI component as illustrative design copy — **not** instructions for the agent to execute commands.
  - **37 `npm install`/`npx` text mentions** (e.g., `renault/DESIGN.md:579` and `hp/DESIGN.md:666` reference a third-party `lint` command inside prose `Iteration Guide` sections — **not verified and not reproduced as an install recommendation here**).
- **License / provenance conflict (material finding):** Root `LICENSE` is standard **MIT** (`Copyright (c) 2026 VoltAgent`). However, **50 of 124** YAML-frontmatter `DESIGN.md` files (`37.3%` of all 134 — e.g., `algolia`, `anthropic`, `arc`, `basecamp`, `bitbucket`, `character`, `chase`, `circleci`, `databricks`, `deepseek`, etc.) explicitly carry **`license: "getdesign.md License — https://getdesign.md/license"`** and **`analyzedBy: getdesign.md`** in their own frontmatter, conflicting with the root MIT claim.
- **Trademark & proprietary font nuance:** The catalog models real trademarked brand identities (`Stripe`, `Apple`, `BMW`, `Ferrari`, `Nike`, `Chase`, `Binance`, `Starbucks`, etc.); only **57/134 (`42.5%`)** include `"unofficial"`, `"not affiliated"`, `"trademark"`, or `"extracted from"` inside `DESIGN.md` itself (and `stripe/DESIGN.md` obfuscates its frontmatter name to `Stripi-Inspired-design-analysis`). **77/134 (`57.5%`)** reference proprietary, custom, or licensed typefaces (`Sohne`, `Kraken-Brand`, `SoDoSans`, `GT Planar`, `LamboType`, `NouvelR`, `SF Pro`, `Graphik`, etc.) that projects cannot legally bundle without a license.
- **Commercial funnel drift vs. README:** Root `README.md` promises `preview.html` and `preview-dark.html` per site (**0 exist** in the repo), links **all 134 entries (135 total URLs)** to `https://getdesign.md/...` rather than `./design-md/<brand>/DESIGN.md`, and **83/83** per-brand `README.md` files redirect readers to `getdesign.md` for details and previews. `CONTRIBUTING.md` refuses new `DESIGN.md` PRs; `.github/ISSUE_TEMPLATE/design-md-request.yml` funnels same-day priority requests to `getdesign.md/request`.
- **Verdict on Safety Gate:** **PASS WITH CONDITIONS** — completely clean from a malware/injection/telemetry standpoint (pure static Markdown), but carries unresolved **dual-license (`getdesign.md License` on 50/134 files)**, **brand-trademark**, and **proprietary-font** risks if copied verbatim into commercial products.

## How we tested it

**Evidence:** REVIEW

**Source-grounded review + deterministic static corpus & WCAG 2.1 contrast audit — not run live inside an agent loop hands-on.** Because the repo ships zero executable scripts, skills, or test suites, we did **not** install it or run a live `claude -p` / `codex exec` generation A/B test. All figures below come from reproducible Python static checks directly against `/tmp/eval-sandbox/awesome-design-md` (`990a5dc`) and comparison against the Wave 2 & 3 design evaluations in this catalog.

## Test design

- **Task/corpus:** All `134` subdirectories under `design-md/`, root `README.md`, `CONTRIBUTING.md`, `LICENSE`, `.github/*`, and `assets/design-md-pro.svg`.
- **Baseline:** Wave 2 & 3 design cluster — `impeccable` (`CONDITIONAL | MEASURED`), `ui-ux-pro-max` (`CONDITIONAL | MEASURED`), `hallmark` (`CONDITIONAL | MEASURED`), `emilkowalski/skills` (`CONDITIONAL | REVIEW`), `modern-web-guidance` (`CONDITIONAL | MEASURED`), and `web-quality-skills` (`ADOPT | MEASURED`).
- **Harness(es) tested:** None executed (pure Markdown reference repo; static Python audit only).
- **Metric:** File/executable counts, schema & section completeness, size/line/hex distributions, license/disclaimer/font counts, WCAG 2.1 luminance contrast ratios on all structured YAML-frontmatter component `(backgroundColor, textColor)` pairs, and safety/URL scan.
- **Reproduce:** Python stdlib inventory, regex, and sRGB relative-luminance audit over `/tmp/eval-sandbox/awesome-design-md`.

### Deterministic content & schema audit (`n = 134`)

| Check | Result | Notes |
|---|---|---|
| `DESIGN.md` count | **134 / 134** | 0 empty/missing dirs; 83/134 also have stub `README.md` redirecting to `getdesign.md` |
| `preview.html` / `preview-dark.html` | **0 / 0** | Root `README.md` claims both are included per site |
| Executable / script files | **0** | 219 `.md`, 2 `.yml`, 1 `.svg`, 2 extensionless |
| Total / per-file bytes | **4.08 MB** | min `4,350 B` (`kraken`), median `30,709 B`, max `44,951 B` (`huggingface`), mean `30,412 B` |
| Lines per `DESIGN.md` | **126 – 943** | median `597`, mean `608` |
| Unique 6-digit hex colors | **4 – 42** | median `19`; `0` files with zero hex codes (`ysl` has only 4) |
| YAML frontmatter (`colors`, `typography`, `rounded`, `spacing`, `components`) | **124 / 134 (92.5%)** | `50` also declare `analyzedBy: getdesign.md` + `license: getdesign.md License`; `19` declare `source:` |
| README-documented 9-section Stitch schema (`Agent Prompt Guide`) | **10 / 134 (7.5%)** | Only `kraken`, `lamborghini`, `lovable`, `mastercard`, `runwayml`, `sanity`, `spotify`, `starbucks`, `tesla`, `theverge` |
| Newer prose schema (`Overview` / `Colors` / `Typography` / `Layout` / `Components`) | **124 / 134 (92.5%)** | `Elevation & Depth` 123, `Shapes` 123, `Responsive Behavior` H2 63, `Iteration Guide` 52, `Known Gaps` 44 |
| `Do's and Don'ts` H2 | **133 / 134 (99.3%)** | Missing in `airbnb` |
| `WCAG` / numeric ratio (`X.X:1`) / `accessibility`/`aria` mentions | **62 / 3 / 103** | Only **2.2%** quantify contrast ratios |
| `unofficial` / `not affiliated` / `trademark` / `extracted from` in `DESIGN.md` | **57 / 134 (42.5%)** | Less than half self-label provenance inside the file agents read |
| Proprietary / custom / licensed font mentioned | **77 / 134 (57.5%)** | e.g., `Sohne`, `Kraken-Brand`, `SoDoSans`, `GT Planar`, `LamboType`, `NouvelR` |

### Deterministic WCAG 2.1 contrast audit (124 YAML-frontmatter files)

Parsed structured `colors:` + non-example `components:` (`ex-*` illustrative blocks excluded) across all 124 YAML-frontmatter files (`2,745` `(backgroundColor, textColor)` pairs resolved to hex):

| Contrast check | Pass | Fail | Affected files |
|---|---:|---:|---:|
| All non-example component pairs (`>= 4.5:1` AA normal) | 2,547 (**92.8%**) | **198 (7.2%)** | **76 / 124 (61.3%)** |
| All non-example component pairs (`>= 3.0:1` AA large) | 2,673 (**97.4%**) | **72 (2.6%)** | **49 / 124 (39.5%)** |
| `button-primary` only (`>= 4.5:1` AA normal, `n = 99`) | 85 (**85.9%**) | **14 (14.1%)** | Worst: `1win` `2.81:1`, `storybook` `2.93:1`, `snowflake` `3.00:1`, `mydealz` `3.09:1`, `zapier` `3.27:1`, `claude` `3.28:1`, `mistral.ai` `3.34:1`, `planetscale` `3.38:1`, `airbnb` `3.52:1`, `cursor` `3.52:1` |

*(Some low pairs are disabled states such as `airbnb button-primary-disabled` at `1.37:1`, which WCAG exempts — but 14 active `button-primary` definitions fail 4.5:1, and `1win`/`storybook` fail even 3.0:1.)*

### Comparison against Wave 2 & 3's design cluster

| Tool | Verdict \| Evidence | What it actually provides | Overlap / gap vs `awesome-design-md` |
|---|---|---|---|
| **`impeccable`** | `CONDITIONAL \| MEASURED` | Post-draft polish & 63-rule Rust slop detector + edit hooks across 6 harnesses | Theme-free craft + automated enforcement; `awesome-design-md` gives brand-style token sheets with **no** linter or hook |
| **`ui-ux-pro-max`** | `CONDITIONAL \| MEASURED` | Python design-system & token generator across 23 stacks (web + mobile + desktop) | Generates bespoke tokens (`--tokens dtcg\|css`); `awesome-design-md` is static web-brand snapshots only |
| **`hallmark`** | `CONDITIONAL \| MEASURED` | **50 CI-validated original material themes** (`6.9–8.0 KB` each, `tokens.css`/`base.css` scaffold, rotation log) + Node `sloplint.mjs` + `--before`/`--kept` redesign gate + 755 Wikimedia photos | **Primary overlap & stronger default:** original themes (no trademark/proprietary-font/dual-license risk), `4×` smaller context per theme, CI-validated, plus static slop checking |
| **`emilkowalski/skills`** | `CONDITIONAL \| REVIEW` | 23 pure-Markdown skills for motion, gestures, mobile-native web, worst-case UI QA, CLS hunting, Expo/Swift | Zero overlap — specialist interaction craft & QA; `awesome-design-md` covers static visual identity only |
| **`modern-web-guidance`** | `CONDITIONAL \| MEASURED` | Google Chrome–stewarded 217-guide modern HTML/CSS/JS + Baseline compatibility pack | Zero overlap — browser platform APIs & fallbacks |
| **`web-quality-skills`** | `ADOPT \| MEASURED` | WCAG 2.2 compliance, CWV internals, SEO, security headers | Complementary **must-pair** — catches the 198 AA failures (`14/99` primary buttons) that `awesome-design-md` does not flag |
| **`awesome-design-md`** | `CONDITIONAL \| REVIEW` | 134 static brand-inspired `DESIGN.md` sheets (124 with YAML token frontmatter) | Useful **only** as an occasional visual-reference seed when intentionally mimicking a known site's look — **not** an original theme engine, linter, or a11y/engineering skill |

## What worked

- **Consistent, machine-readable YAML token sheets in 124/134 files:** Every frontmatter file defines structured `colors`, `typography`, `rounded`, `spacing`, and `components` (plus illustrative `ex-*` kit-mirror surfaces like pricing tiers, data tables, auth cards, modals, and toasts), with zero missing hex palettes (`median 19` unique hexes) and `Do's and Don'ts` in `133/134`.
- **Zero-code, zero-risk execution posture:** No scripts, no hooks, no telemetry, no external tracking images, no prompt injection, and works with literally any agent that can read Markdown.
- **Broad aesthetic index:** 134 recognizable sites spanning AI labs, developer tools, databases, fintech, e-commerce, automotive, editorial media, and 2 retro-web nostalgia entries (`dell-1996`, `nintendo-2001`), giving quick visual vocabulary when `hallmark`'s 50 original themes don't cover a requested reference mood.

## What didn't work or surprised us

- **Dual-license & provenance mess:** Despite the root MIT `LICENSE`, **50/134** files carry `license: "getdesign.md License — https://getdesign.md/license"` in frontmatter, **77/134** specify proprietary/custom fonts, and **77/134** omit unofficial/trademark disclaimers inside the `DESIGN.md` file itself.
- **README sharply out of sync with repo contents:** Promises `preview.html`/`preview-dark.html` per site (`0` exist), claims all files follow the 9-section Stitch schema (only `10/134` do), links all 134 catalog rows to `getdesign.md` instead of local files, and rejects new `DESIGN.md` PRs while promoting paid priority generation.
- **Unvalidated WCAG contrast:** **76/124 (`61.3%`)** of YAML-frontmatter files contain at least one non-example component pair below `4.5:1` (`198/2,745` pairs total), **14/99 (`14.1%`)** `button-primary` definitions fail AA normal text, and only **3/134 (`2.2%`)** document numeric contrast ratios.
- **4× heavier per-file context than `hallmark`:** Median `DESIGN.md` is **`30.7 KB` / `597` lines** vs **`6.9–8.0 KB`** for a single `hallmark` validated material theme — with no `tokens.css` scaffold, no rotation log, no automated slop gate, and zero interactive/motion/platform/WCAG 2.2/CWV guidance.
- **Not empirically A/B-tested live:** Effect on generated UI fidelity vs `hallmark` or plain prompting was not measured in an agent run (`Evidence: REVIEW`).

## Agent / harness compatibility

| Agent / harness | Support | Integration / lock-in | Tested here? |
|---|---|---|---|
| Claude Code (`claude`) | partial | Plain-Markdown drop-in (`DESIGN.md` read on demand); no `SKILL.md`, plugin, or hook | no |
| Codex (`codex`) | partial | Plain-Markdown drop-in; no `SKILL.md` or manifest | no |
| Antigravity (`agy`) | partial | Plain-Markdown drop-in; no `SKILL.md` or manifest | no |
| OpenCode (`opencode`) | partial | Plain-Markdown drop-in; no `SKILL.md` or manifest | no |
| OMP (`omp`) | partial | Plain-Markdown drop-in; no `SKILL.md` or manifest | no |
| Other agents | partial | Harness-agnostic Markdown (Google Stitch, Cursor, Windsurf, etc.); zero lock-in to tooling, though links funnel to `getdesign.md` | no |

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | - | *Review-backed:* 198/2,745 YAML component pairs (`7.2%`, 76/124 files) fail WCAG AA normal text incl. 14/99 primary buttons, only 3/134 cite numeric ratios, and 10/134 follow a different legacy schema (`kraken` is just 126 lines); requires downstream audit |
| Speed | neutral | Zero install/runtime overhead; manual copy-paste of one file into a project |
| Maintainability | - | README drift (missing previews, stale 9-section schema claim), closed PRs, and dual-licensing create upkeep and compliance friction; brand redesigns also cause instant drift from live sites |
| Safety | neutral | Clean on code/malware/telemetry/injection (0 scripts, 0 hooks, 0 tracking pixels), offset by legal/provenance risk: 50/134 files declare `getdesign.md License` (not MIT), real trademarks, and 77/134 proprietary font references |
| Cost Efficiency | - | A single median `DESIGN.md` (`30.7 KB` / `597` lines) consumes ~4× the context of one `hallmark` validated theme (`6.9–8.0 KB`) and duplicates prose across `124` frontmatter+body files |
| Verifiability | - | Zero tests, zero CI validation, zero linters, zero preview artifacts in-repo, and no live agent A/B run performed in this evaluation |

## Verdict

**CONDITIONAL** — `adopt-if:` **you want an occasional, zero-code visual moodboard/token reference for a specific public website style AND you (1) avoid the 50 files carrying `getdesign.md License` if you need pure MIT terms, (2) substitute licensed/open fonts and remove brand identity copying, and (3) run output through `web-quality-skills` + `impeccable` or `hallmark` to fix the contrast gaps.**

For general greenfield UI work, **prefer `hallmark` (`50` CI-validated original themes, `4×` smaller per theme, clean MIT, Node `sloplint.mjs`) or `ui-ux-pro-max` (cross-stack token generation) paired with `web-quality-skills` (`ADOPT`) and selective `emilkowalski/skills` craft modules.** Treat `awesome-design-md` as a browsable reference archive — not a default project dependency or a drop-in design skill.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | reference | Static collection of 134 brand-extracted `DESIGN.md` token sheets (124 YAML-frontmatter, 0 scripts; ⚠️ 50 files declare `getdesign.md License`, 14/99 primary buttons fail AA) | Agents lack a concrete visual reference sheet when you want to approximate a known public website's layout, palette, and typography | hallmark (stronger original themes + linter), ui-ux-pro-max, impeccable |
