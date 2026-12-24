# Evaluation: ui-ux-pro-max

**Repo:** [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)
**Stars:** 168,536 | **Last updated:** 2026-12-23 (pushed) | **License:** MIT
**Last verified:** 2026-12-23
**Dev loop stage:** Implement (build/refine frontend UI) + Review (UI quality/a11y audit)
**Layer:** Process (design knowledge + rules) with a Tooling component (Python stdlib search/design-system engine + validators)
**Agents / harnesses:** Claude Code, Cursor, Windsurf, Antigravity, GitHub Copilot, Kiro, Roo Code, Codex CLI, Qoder, Gemini CLI, Trae, OpenCode, Continue, CodeBuddy, Droid, Kilo Code, Warp, Augment, CodeWhale, ZCode, Kimi, MiniMax, Amazon Q, OpenClaw, AutoClaw, Universal (26 platforms in CLI `types/index.ts`)

---

## What it does

A **searchable local design-knowledge database fronted by a zero-dependency Python 3 reasoning engine**, bundled as 7 skills under `.claude/skills/` (`ui-ux-pro-max` `3.9M`, `ui-styling` `5.8M`, `design` `412K`, `design-system` `288K`, `brand` `164K`, `slides` `32K`, `banner-design` `16K`). Version `2.15.0` (CLI `2.5.0`, commit `96cb393`) ships verified counts in `src/ui-ux-pro-max/data/catalog-summary.json` (`verifiedAt: 2026-12-21`):

- **89 styles** (`80` searchable, `51` active, `29` supplemental, `9` deprecated)
- **194 products, 194 color palettes, 194 reasoning profiles**
- **74 font pairings**, `1,934` Google Fonts, `105` curated icons (`1,512` upstream Phosphor)
- **141 UX guidelines**, `20` GSAP motion presets, `25` chart types
- **23 technology stacks** (`1,355` stack guidelines) — including **native mobile & desktop**: `swiftui`, `react-native`, `flutter`, `jetpack-compose`, `javafx`, `wpf`, `winui`, `avalonia`, `uno`, `uwp`, `pyside6-qss`, alongside web (`react`, `nextjs`, `vue`, `svelte`, `astro`, `nuxtjs`, `nuxt-ui`, `angular`, `laravel`, `html-tailwind`, `shadcn`, `threejs`).

From a short brief, `search.py "<brief>" --design-system [--tokens dtcg|css] [--persist] [--preview] [--variance/--motion/--density 1-10]` emits a pattern, style, WCAG-checked semantic color tokens, typography pairing, W3C DTCG JSON or `:root` CSS variables, optional GSAP snippet, anti-patterns, and a pre-delivery checklist.

## Safety Gate audit (2026-12-23, `96cb393`)

- **License:** Root `LICENSE` is standard **MIT** (`Copyright (c) 2024 Next Level Builder`). `SECURITY.md` documents scope and GitHub private vulnerability reporting.
- **Python runtime scripts (`src/ui-ux-pro-max/scripts/`):** Pure Python 3 stdlib only. **Zero network calls** (only `urllib.parse` in `validate_data.py`), **zero subprocess/shell calls**, **zero telemetry**, **zero credential reads** (only reads `COLORTERM` env var for terminal output). Writes files only when `--persist` or `--preview` is explicitly invoked.
- **CLI installer (`cli/src/`):** Fetches release ZIPs from `api.github.com` / `github.com` only on remote install/update; `cli/src/commands/update.ts` uses `execFileSync` with an explicit arg array (no shell string). **Minor hygiene note:** `cli/src/utils/extract.ts` has a fallback branch calling `execAsync(\`cp -r "${sourcePath}/." "${targetPath}"\`)` (and `xcopy` on Windows) if `fs.cp` fails — safe on normal paths but uses shell string interpolation.
- **Optional `stack/.mcp.json`:** References `@playwright/mcp@latest`, `chrome-devtools-mcp@latest`, and `shadcn@latest mcp` (unpinned `@latest`, opt-in template only — not active in the core skill).
- **Verdict on Safety Gate:** **PASS** — cleanest local execution profile in the UI/design cluster (zero telemetry, zero accounts, zero binary auto-downloads, zero network calls at runtime).

## How we tested it

**Evidence:** MEASURED

Combined (1) **prior 2026-10-16 engine run** (`56ea9cf`, 164 tests), (2) **2026-12-23 full offline validator, relevance, smoke, and unittest suite** + 12-brief benchmark on `96cb393` (`v2.15.0`, Python 3.14.6, isolated `HOME`), and (3) **2026-12-23 live 3-arm `codex exec` A/B** (`codex-cli 0.177.4`, isolated `/tmp/eval-sandbox/fx-ui`, never modifying `~/.codex`) scored by deterministic `/tmp/eval-sandbox/fx-ui/score_ui.py`.

### 2026-12-23 offline validators, tests & relevance eval (`96cb393`, `v2.15.0`)

```text
$ HOME=/tmp/eval-sandbox/home-uiux python3 scripts/validate-csv.py
CSV validation passed: 36 runtime CSV files checked.
$ HOME=/tmp/eval-sandbox/home-uiux python3 src/ui-ux-pro-max/scripts/validate_data.py
OK: validated 12 domain files, 23 stack files, and ui-reasoning.csv
$ HOME=/tmp/eval-sandbox/home-uiux python3 scripts/validate-agent-guide.py
Agent guide validation passed: 26 platforms and 3 locked examples checked.
$ HOME=/tmp/eval-sandbox/home-uiux python3 scripts/generate-catalog-summary.py --check
Catalog summary is current.
$ HOME=/tmp/eval-sandbox/home-uiux bash scripts/smoke-domains.sh
OK: 12/12 domains returned ≥1 result
$ HOME=/tmp/eval-sandbox/home-uiux bash scripts/smoke-stacks.sh
OK: 23/23 stacks returned ≥1 result
$ HOME=/tmp/eval-sandbox/home-uiux python3 -m unittest discover -s src/ui-ux-pro-max/scripts/tests -p "test_*.py"
Ran 307 tests in 32.391s   OK        # up from 164 tests in 13.4s (2026-10-16)
$ HOME=/tmp/eval-sandbox/home-uiux python3 scripts/evaluate-relevance.py
cases: 92 (calibration 47, held_out 45), negativeChecks: 210
  designSystemCoherence: 1.000   routingAccuracy: 1.000   typoRecoveryAt3: 1.000
  mrrAt3: 0.876 (held_out 0.816)  ndcgAt3: 0.866 (held_out 0.809)
  precisionAt1: 0.821 (held_out 0.737)  precisionAt3: 0.393 (held_out 0.377)
  negativeAbstention: 0.981 (held_out 0.962)
```

### 12-brief deterministic engine benchmark (2026-12-23 vs 2026-10-16)

Re-ran the same 12 fixed product briefs (each twice, `--design-system --json`) and recomputed WCAG 2.x contrast on all 7 token pairs per brief (`on_primary/primary`, `on_secondary/secondary`, `on_accent/accent`, `foreground/background`, `card_foreground/card`, `muted_foreground/muted`, `on_destructive/destructive`):

| Metric | 2026-10-16 (`56ea9cf`) | 2026-12-23 (`96cb393`, `v2.15.0`) |
|---|---:|---:|
| Contrast pairs ≥4.5:1 | 84/84 | **84/84** |
| Byte-identical re-runs | 12/12 | **12/12** |
| Distinct primaries | 11/12 | **9/12** (`#2563EB`, `#7C3AED`, `#1E3A8A` each shared twice) |
| Distinct font pairings | 12/12 | **11/12** (`Playfair Display SC / Karla` shared twice) |
| Median latency per call | 0.17s | **0.301s** |
| Backend brief refused? | No (`Hero + Features + CTA`) | **No** (exit 0, returns `Hero + Features + CTA`) |
| `healthcare patient portal` style | `Neumorphism` (`risk:high`) | **`Neumorphism` (`risk:high`)** *(font improved to `Atkinson Hyperlegible`!)* |
| `meditation wellness mobile app` style | `Neumorphism` (`risk:high`) | **`Neumorphism` (`risk:high`)** |
| `esports tournament platform` style | *(not noted)* | **`3D & Hyperrealism` (`risk:high`)** |

Baseline static generic default (from 2026-10-16): 1 palette, white-on-Tailwind-blue-500 (`#3B82F6`) = **3.68:1** (fails 4.5:1).

### Test design — skills

- **Triggering:** Lexical proxy over `.claude/skills/ui-ux-pro-max/SKILL.md`'s `description:` (no `claude -p` triggering harness run). Positive set (6 UI prompts): **5/6** matched (up from 4/6 in Oct 2026; only missed `modal a11y`). Negative set (6 backend prompts): **2/6** false hits (`ci workflow` matched `fix`, `rest schema` matched `design`). `negative_clause_in_desc: False` — the `"Skip it for pure backend logic"` rule still sits only in the `SKILL.md` body, after the skill fires.
- **Output A/B:** Live 3-arm **`codex exec`** run (`--ephemeral --ignore-user-config --skip-git-repo-check -s workspace-write`, `codex-cli 0.177.4`) building a self-contained single-file `index.html` for **Northbridge Care** (healthcare patient portal: nav, care overview, upcoming appointments table, prescription refill form with validation, lab-results empty state, dismissible notice banner, footer, desktop 1280px + mobile 375px, keyboard navigation).
  - `baseline`: raw brief (`1,203` B).
  - `impeccable`: raw brief + `skill/SKILL.src.md` + `skill/reference/craft-floor.md` (`17,076` B; Rust edit hook unavailable offline).
  - `ui-ux-pro-max`: raw brief + `.claude/skills/ui-ux-pro-max/SKILL.md` + generated `search.py "healthcare patient portal" --design-system --tokens css` (`24,114` B).
  - Scored with deterministic `/tmp/eval-sandbox/fx-ui/score_ui.py` (HTML/CSS parser, WCAG 2.x luminance contrast across resolved CSS vars, landmarks, heading hierarchy, implicit+explicit labels, button names, `:focus-visible`, `prefers-reduced-motion`, responsive `@media`, 44px touch targets, tiny fonts `<12px`, ghost cards, slop tells, and browser-surface craft signals).

| Metric | Baseline (`codex`) | `codex + impeccable` | `codex + ui-ux-pro-max` |
|---|---:|---:|---:|
| Prompt size (bytes) | 1,203 | 17,076 | 24,114 |
| Wall-clock | 3m09s | 3m40s | 3m33s |
| Input / cached / output tokens | 214,960 / 199,963 / 7,489 | 366,797 / 346,912 / 7,600 | 355,615 / 334,388 / 8,102 |
| Reasoning tokens | 117 | 93 | 117 |
| Output size (bytes / lines) | 18,577 / 246 | 478,710 / 230 *(base64 WOFF2)* | 21,503 / 271 |
| Core a11y/UX checks (of 12) | **9/12** | **10/12** | **12/12** |
| Failed core checks | `reduced_motion`, `touch_target_44`, `no_tiny_fonts` | `reduced_motion` *(used `no-preference`)*, `no_tiny_fonts` | *none* |
| Contrast pairs ≥4.5:1 | 12/12 | 14/14 | 10/10 |
| Tiny fonts `<12px` | 2 (`11px`) | 1 (`.summary small: 11px`) | **0** |
| Browser-surface craft signals (of 8) | **0/8** | **5/8** | **0/8** |
| CSS custom properties / raw hex outside `:root` | 2 / 44 | 4 / 34 | **25 / 23** |
| Body font declaration | `14px/1.45 "Inter"` | `14px/1.5 Inter` *(self-hosted WOFF2)* | **`16px/1.5 Atkinson Hyperlegible`** |
| Ghost card (`border:1px` + soft shadow) | Yes (`.card`) | No (shadow on `dialog` only) | Yes (`--shadow: -5px -5px 15px #ffffffd9, 5px 6px 15px #234c6812` + `1px` border) |
| Inline SVGs | 2 | 1 | **22** |
| Responsive `@media` queries | 3 | 3 | 3 |
| Landmarks / unlabeled buttons / unlabeled inputs | 4/4 / 0 / 0 | 4/4 / 0 / 0 | 4/4 / 0 / 0 |

## What worked

- **Won the live Codex A/B on core mechanical a11y/UX and token hygiene.** Passed **12/12** core checks (only arm with zero failures: explicit `@media (prefers-reduced-motion: reduce)`, `≥44px` touch targets, `0` tiny fonts `<12px`, `10/10` contrast ≥4.5:1), emitted **25 CSS custom properties** (vs 4 for `impeccable` and 2 for baseline), cut raw hex outside `:root` nearly in half (**23 vs 44**), applied `16px/1.5` **`Atkinson Hyperlegible`** for a healthcare portal, and drew **22 crisp inline SVGs** instead of emoji or bare links.
- **Unmatched platform breadth, zero network, zero telemetry.** Pure Python 3 stdlib, **307/307** unit tests passing, all 4 data/guide validators passing, 92-case relevance eval (`designSystemCoherence: 1.0`, `mrrAt3: 0.876`, `negativeAbstention: 0.981`), and **23 stacks** spanning web, native mobile (`swiftui`, `react-native`, `flutter`, `jetpack-compose`), and desktop (`wpf`, `winui`, `avalonia`, `uno`, `uwp`, `pyside6-qss`, `javafx`).
- **Accessible by construction.** **84/84** recomputed WCAG contrast pairs ≥4.5:1 and **12/12** byte-identical runs.
- **Codex smartly ignored the bad pattern pick.** Despite `search.py` returning `Hero + Testimonials + CTA`, Codex correctly built a dashboard portal and did not inject testimonials.
- **Clean catalog governance.** `catalog-summary.json` now tracks verified counts, SHA-256 dataset snapshots, and excluded unlicensed font families — resolving the Oct 2026 README/badge drift complaint.

## What didn't work or surprised us

- **Still recommends `risk:high` styles for healthcare and wellness.** Both `healthcare patient portal` and `meditation wellness mobile app` returned **`Neumorphism` (`risk:high`)**, and `esports tournament platform` returned **`3D & Hyperrealism` (`risk:high`)**. Even more glaring: `healthcare patient portal` returned pattern **`Hero + Testimonials + CTA`** (a marketing page) and Codex leaked Neumorphism's opposing dual shadow (`--shadow: -5px -5px 15px #ffffffd9, 5px 6px 15px #234c6812`) onto every section and stat card.
- **0/8 browser-surface craft signals.** Unlike `impeccable` (5/8), `ui-ux-pro-max` produced no `tabular-nums`, `::selection`, `caret-color`, `scrollbar-color`, `text-underline-offset`, `text-wrap: balance`, `65-75ch` measure, or skip link.
- **No deterministic anti-pattern detector or edit-time hook.** Guidance informs the first draft; nothing automatically re-scans edited UI files.
- **Still no negative clause in `SKILL.md` description or script refusal.** Backend query `"Rust CLI argument parser backend service"` still exits 0 and emits `Hero + Features + CTA`; lexical description false hits hit 2/6 (`fix`, `design`).
- **Reduced diversity & higher latency vs Oct 2026.** Distinct primaries dropped 11/12 → **9/12**, distinct fonts 12/12 → **11/12**, and median latency nearly doubled (`0.17s` → **`0.301s`**, still fast).
- **Heavy multi-skill footprint + 1.65× token overhead.** The full 7-skill bundle totals ~10.6 MB (`ui-styling` `5.8M` + `ui-ux-pro-max` `3.9M` alone); our Codex A/B prompt was **24,114 B** (41% larger than `impeccable`), consuming **355,615** input tokens vs **214,960** baseline (+140.7K tokens, +24s wall-clock).
- **Minor CLI hygiene note.** `cli/src/utils/extract.ts` fallback copy uses `execAsync(\`cp -r "${sourcePath}/." "${targetPath}"\`)` if `fs.cp` throws; irrelevant when invoking `search.py` directly.

## Agent / harness compatibility

| Harness | Support | Notes |
|---|---|---|
| Claude Code | Full (7-skill plugin) | `.claude-plugin/plugin.json` v2.15.0 + `.claude/skills/*` |
| Codex CLI | Full (Skill + Python CLI) | `.codex/skills/` via `uipro init --ai codex`; runs stdlib `search.py` cleanly |
| Cursor / Windsurf / Antigravity / Copilot / Kiro / Roo Code / Qoder / Gemini CLI / Trae / OpenCode / Continue / CodeBuddy / Droid / Kilo Code / Warp / Augment / CodeWhale / ZCode / Kimi / MiniMax / Amazon Q / OpenClaw / AutoClaw / Universal | Full (Skill + Python CLI) | All 26 platforms validated by `scripts/validate-agent-guide.py`; no edit hooks |

## Quality signals affected

| Signal | Impact | Evidence |
|---|---|---|
| Correctness | + | **84/84** engine contrast pairs ≥4.5:1; **307/307** unit tests pass; live Codex A/B passed **12/12** core a11y/UX checks (vs 9/12 baseline, 10/12 `impeccable`), `0` tiny fonts, `10/10` contrast, explicit `prefers-reduced-motion: reduce`, `≥44px` touch targets; offset by `risk:high` Neumorphism pick for healthcare |
| Speed | neutral | Engine calls return in **0.301s** median (fast greenfield token seeding); live Codex A/B took **3m33s** vs **3m09s** baseline (+24s, +13%) |
| Maintainability | + | Emits DTCG JSON / CSS tokens + `MASTER.md`/page overrides; live Codex A/B produced **25 CSS vars** (vs 4 `impeccable`, 2 baseline) and **23 raw hexes** outside `:root` (vs 44 baseline) |
| Safety | + | Pure Python 3 stdlib, zero network calls at runtime, zero telemetry, zero accounts, zero binary downloads, MIT license; only a minor fallback `execAsync` in the npm CLI installer |
| Verifiability | + | **307** unit tests, **4** validators, **92-case** relevance eval (`mrrAt3: 0.876`, `ndcgAt3: 0.866`), **12/12** byte-identical runs, and recomputable WCAG ratios; subjective style fit still needs human judgment (e.g., overriding Neumorphism) |
| Cost Efficiency | - | Largest prompt/footprint (**24.1 KB** core prompt, ~10.6 MB full bundle); **1.65×** input tokens on Codex A/B (`355,615` vs `214,960`, 94.0% cached) and slightly more output tokens (`8,102` vs `7,489`). Python searches themselves cost zero tokens |

## Verdict

**CONDITIONAL** — `adopt-if:` **you are building greenfield web, native-mobile (`swiftui`, `react-native`, `flutter`, `jetpack-compose`), or desktop (`wpf`, `winui`, `avalonia`, `pyside6-qss`) UIs and want deterministic, zero-network design-system & token generation (`--tokens dtcg|css`) with verified WCAG contrast — and you install only the `ui-ux-pro-max` core skill while reviewing `risk:high` style picks (e.g., Neumorphism on healthcare/wellness) before applying them.**

**How it complements `web-quality-skills` (already in `STACK.md`) and `impeccable`:**
- **`web-quality-skills`** handles **up-to-date web-platform compliance & ops** (WCAG 2.2 criteria such as 2.5.7/2.5.8/3.3.7/3.3.8, Core Web Vitals LCP/INP/CLS, `scheduler.yield()`, technical SEO, Trusted Types/SRI/CSP security headers). Note: the older `web-quality-skills.md` claim that `ui-ux-pro-max` has "no coverage of WCAG" is outdated as of `v2.15.0` (it covers 4.5:1 contrast, target size, reduced motion, and outcome searches), but `ui-ux-pro-max` still has **zero** SEO, robots.txt, CWV internals, or security-header coverage.
- **`impeccable`** handles **post-draft refinement & deterministic slop enforcement** (63-rule Rust detector, edit-time hooks, browser-surface craft where it beat `ui-ux-pro-max` **5/8 vs 0/8**).
- **`ui-ux-pro-max`** is the **greenfield knowledge & token layer** — lowest safety risk, broadest stack reach (23 stacks incl. native mobile/desktop), and winner on mechanical a11y/UX (**12/12**) + CSS tokens (**25 vars**). Do **not** install for backend/CLI repos, and skip the unrelated `slides`/`banner-design` skills unless needed.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [ui-ux-pro-max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | skill | Offline Python design-system & token generator across 23 stacks (web, native mobile, desktop) with 307-test verified data | AI generates generic or low-contrast UIs without structured palettes, typography, or platform guidelines | impeccable, taste-skill, frontend-design plugin, web-quality-skills (partial a11y) |
