# Evaluation: hallmark

**Repo:** [Nutlope/hallmark](https://github.com/Nutlope/hallmark)
**Stars:** 72,357 | **Last updated:** 2026-11-11 (pushed) | **License:** MIT
**Last verified:** 2026-12-23
**Dev loop stage:** Implement (build/redesign web pages & components) + Review (static & rendered slop audit)
**Layer:** Process (50 material themes + job-driven anatomy + gates) with a Tooling component (zero-binary Node 18+ `sloplint.mjs` + `theme.mjs` + Claude Code edit hook)
**Agents / harnesses:** claude, codex, opencode, other (Cursor, GitHub Copilot)

---

## What it does

A v2.0.0 web design and anti-slop skill (`7.08 MB` under `skills/hallmark/`, commit `04977e1`, Together AI / Nutlope) that forces generated pages through a tiered gate system (**Floor** non-waivable, **Reflex** waivable on the record, **Finish** non-blocking), deals three curated "material" themes from a validated **50-theme catalog** (`editorial` 20, `modern-minimal` 12, `playful` 9, `atmospheric` 9; each ≤8 KB with screenshot, `tokens.css`/`base.css` scaffold, and rotation log), and draws page anatomy from **21 macrostructures** and visitor job (subscribe, book, buy, sign up, etc.).

Unlike `impeccable` (a theme-free refinement layer backed by a downloaded Rust binary), Hallmark ships pure Node 18+ stdlib scripts (`sloplint.mjs` `4,426` lines / `231.6 KB`, `theme.mjs` `59.5 KB`, `refcheck.mjs` `24.5 KB`, `sloplint-render.mjs` `100.0 KB`, `capture.mjs`, `picture.mjs`, `lint-hook.mjs`, `install-hook.mjs`, `install.mjs`, `imagegen.mjs`), **755 Wikimedia Commons photo entries** (`photos.json`, metadata only, credited on the page), a CSS header decision stamp (`/* Hallmark · ... */`) with waiver tracking, and an explicit redesign preservation mode (`sloplint --before` / `--kept`) that fails a redesign if any existing link, field, handler, or heading disappears.

## Safety Gate audit (2026-12-23, `04977e1`)

- **License:** Root `LICENSE` and `skills/hallmark/LICENSE` are standard **MIT** (`Copyright (c) 2026 Hallmark contributors`). `skills/hallmark/scripts/photos.json` stores URL metadata only for 755 Wikimedia Commons photographs (CC0, public domain, CC BY, CC BY-SA) — no bundled image files, and explicitly excludes stock sites (Unsplash, Pexels, Pixabay) whose terms restrict AI selection.
- **Core runtime scripts (`skills/hallmark/scripts/`):** Pure Node 18+ stdlib with **zero telemetry, zero accounts, zero auto-downloaded binaries**. Static linting (`sloplint.mjs`), theme dealing/validation (`theme.mjs`), and reference checks (`refcheck.mjs`) perform local filesystem I/O only.
- **Opt-in external network paths (two total):**
  1. `imagegen.mjs`: POSTs to `https://api.together.xyz/v1/images/generations` **only** when `TOGETHER_API_KEY` is explicitly set (exits code 3 with placeholder fallback otherwise). Writes provenance JSON alongside cached PNGs in `.hallmark/img-cache/`.
  2. `theme.mjs photos --save`: downloads images **only** from `https://upload.wikimedia.org/` (enforced by hardcoded prefix check) with `User-Agent: Hallmark/2.0`.
- **Optional browser automation:** `capture.mjs`, `picture.mjs`, and `sloplint-render.mjs` use user-installed `puppeteer-core` (`HALLMARK_PUPPETEER` or `npm root -g`) and local Chrome/Chromium (`CHROME_PATH` or standard OS paths); `capture.mjs` connects to `127.0.0.1:<port>` when attaching to an existing DevTools endpoint. No browser is downloaded automatically.
- **Edit-time hook (`lint-hook.mjs` / `install-hook.mjs`):** Installs a **Claude Code-only** `PostToolUse` hook (`Write|Edit|MultiEdit`, 10s timeout) using `execFileSync` with an explicit arg array (no shell string). Advisory only — never blocks edits; skips files without a `/* Hallmark` comment (`.html`/`.css`) or outside a `.hallmark` project (`.jsx`/`.tsx`/`.vue`/`.svelte`/`.astro`). Writes `settings.json` atomically via temp file + rename while preserving symlinks.
- **Unused benchmark scripts (`eval/`):** Offline research harness referencing Anthropic, Together AI, Moonshot, and Z.AI endpoints — not bundled in `files: ["skills"]` and never invoked by the skill.
- **Verdict on Safety Gate:** **PASS WITH CONDITIONS** — no telemetry, no hidden exfiltration, no binary supply-chain downloads, and stricter hook scoping than typical plugins. Teams in air-gapped or strict environments should keep `TOGETHER_API_KEY` unset (avoiding `imagegen.mjs`), skip `--save` on `theme.mjs photos`, and review `install-hook.mjs` before wiring `.claude/settings.json`.

## How we tested it

**Evidence:** MEASURED

Combined (1) **full offline CI verification** (`refcheck.mjs`, `theme.mjs validate` on all 50 themes, `node --test` offline suite), (2) **deterministic `theme.mjs` deal/draw latency & domain-fit check** on Wave 2's `"healthcare patient portal"` prompt, and (3) **direct `sloplint.mjs` benchmark** (zero-network static tier, Node 18+ stdlib) run across BOTH a planted 9-tell `slop.html` fixture AND all three Wave 2 `codex exec` outputs (`baseline`, `impeccable`, `uiux` in `/tmp/eval-sandbox/fx-ui/`).

*Disclosure:* We did **not** run a new live `codex exec` generation arm for Hallmark, and the **render tier** (`sloplint --render`, `capture.mjs`, `picture.mjs`) did **not** run because `puppeteer-core` is not installed in this environment (Chrome is present at `/Applications/Google Chrome.app/Contents/MacOS/Google Chrome`).

## Test design

- **Task/corpus:** (a) Hallmark's own CI suite (`refcheck.mjs`, 50 theme files, 33 `node --test` cases); (b) planted `/tmp/eval-sandbox/fx-w3/slop.html` (9 tells mirroring Wave 2: `Inter`, purple-blue gradient text, eyebrow pill + tracked uppercase, hero metric `99.9%`, `Trusted by 10,000+`, nested card, `32px` radius, side-stripe border, low-contrast muted/tiny text, plus `transition: all`, missing `:focus-visible`, arrow-glued CTA, `h1→h3` skip); (c) Wave 2's 3 real `codex exec` Northbridge Care outputs (`/tmp/eval-sandbox/fx-ui/{baseline,impeccable,uiux}/index.html`).
- **Baseline:** Wave 2's `impeccable` (63-rule Rust detector, post-draft craft 5/8, core a11y 10/12), `ui-ux-pro-max` (zero-dep Python generator, core a11y 12/12, 25 CSS vars, `Neumorphism (risk:high)` on healthcare), and `web-quality-skills` (WCAG 2.2/CWV/SEO/security).
- **Harness(es) tested:** Standalone Node CLI (`refcheck.mjs`, `theme.mjs`, `sloplint.mjs`, `node --test`); no live `claude`/`codex`/`agy`/`opencode`/`omp` generation arm run.
- **Metric:** CI pass/fail, `sloplint.mjs` findings by grade/gate & latency (ms), theme-deal fit/latency (ms), lexical triggering hit rate (6 positive / 6 negative prompts).
- **Reproduce:** Commands below inside `/tmp/eval-sandbox/hallmark`.

```text
$ node skills/hallmark/scripts/refcheck.mjs
refcheck: clean across 101 reference files

$ node skills/hallmark/scripts/theme.mjs validate skills/hallmark/references/themes/*.md
# 50/50 themes ok (6,880 B to 7,995 B each)

$ node --test skills/hallmark/scripts/*.test.mjs skills/hallmark/scripts/fixtures/*/*.test.mjs
# tests 33 | pass 16 | fail 0 | skipped 17 (browser tests require HALLMARK_PUPPETEER + CHROME_PATH)

$ node skills/hallmark/scripts/theme.mjs deal --genre modern-minimal --prompt "healthcare patient portal"
# 82.8 ms -> 1. Dose (light/grotesk-sans/chromatic-green, warm morning paper, Schibsted Grotesk/Instrument Sans/DM Mono · fits: patients)
#            2. Vantage (dark/grotesk-sans/chromatic-lime)
#            3. Furrow (light/grotesk-sans/warm)

$ node skills/hallmark/scripts/theme.mjs draw --material product --job "sign up" --theme cobalt
# -> shape: Narrative Workflow · hero: Corridor · nav: floating pill · footer: colophon block · leave out: Steps and Grid

$ node skills/hallmark/scripts/sloplint.mjs /tmp/eval-sandbox/fx-w3/slop.html --json
# rc=1, total=39: caught gradient text (2a), pure #fff (7a), transition:all (10a), missing stamp (20),
#   no :focus-visible (26a), no overflow-x:clip (34), literals (48 x19 incl. font-family Inter),
#   eyebrow (54), arrow-glued CTA (63), tracked-caps label (67), :active missing (26b REFLEX),
#   side-stripe (3 WARN), 2.27:1 & 2.13:1 contrast (40 WARN), 99.9% & 10,000+ (46a WARN),
#   h1->h3 skip (F21 WARN), ghost card border+shadow (F24 WARN).
#   Missed: nested card (.card .inner), 32px radius, Inter as a named overused-font rule (0 mentions of "Inter" in sloplint.mjs).
```

### `sloplint.mjs` across Wave 2's 3 real Codex outputs (159–328 ms each)

| Output arm (`fx-ui/*/index.html`) | Latency | Total | FAIL | REFLEX | WARN | Notable unique catches beyond Wave 2 oracle |
|---|---:|---:|---:|---:|---:|---|
| `baseline` | 159.0 ms | 123 | 60 | 57 | 6 | `33` (`<svg>` unlabeled ×1), `38i` (`<em>` in `<h2>` ×3), `48` (44 color literals), `70` (fake form success msg WARN), `F5` (icon-in-circle coin) |
| `impeccable` | 327.8 ms | 95 | 46 | 46 | 3 | `39a` (disabled via opacity alone on `button:disabled`), `38i` (`<em>` in `<h2>` ×3), `48` (34 color literals); **no** `F16` / `F6` warnings (impeccable themed browser surfaces & `tabular-nums`) |
| `ui-ux-pro-max` | 215.1 ms | 84 | 37 | 37 | 10 | `33` (**9× `<svg>` missing `aria-hidden`/`aria-label`**), `41` (`--color-accent-ink` undefined), `74` (Tailwind default `#0F172A`), `F6` (missing `tabular-nums`), `F16` (unthemed `::selection`/`scrollbar-color`/`caret-color`), `F1` (straight quote), `48` (23 color literals) |

*(Note: `--scope app` and `--scope page` produced identical counts — 123/95/84 — because the skipped app-mode gates (`1, 6, 8, 9, 32, 42, 44, 46b, 58, 59, 66, 68, 77–79, 81–83, 85, F8, F15, F20`) were not the ones firing on these single-file dashboards. Noise is dominated by `gate 48` (23–44 color literals), `gate 24b` (30–55 off-4px spacing hits), `gate 7a` (pure `#fff`), `gate 19` (en-dash `–`), and `gate 20` (missing Hallmark stamp).)*

### Test design — skills

- **Triggering:** Lexical word-overlap proxy over `skills/hallmark/SKILL.md`'s `description:` (no `claude -p` triggering harness run). Positive set (6 UI prompts): **3/6** matched (`build landing page`, `dashboard redesign`, `native mobile`); missed `polish spacing`, `low contrast fix`, and `modal a11y`. Negative set (6 backend prompts): **2/6** false hits (`rest schema` matched `design`, `rust parser` matched `build`). `negative_clause_in_desc: True` — explicitly says `"Never use it on an existing design unless the user names Hallmark, as in /hallmark redesign <path>."`
- **Output A/B:** Not run live in `codex exec` (see disclosure above). Instead, deterministic `sloplint.mjs` + `theme.mjs` execution directly quantified what Hallmark adds over Wave 2's three actual outputs and tool corpora (e.g., `tabular-nums`/`tabular numerals`: **48** mentions in Hallmark refs vs `1` in `impeccable` and `0` in `ui-ux-pro-max`).

## What worked

- **Best-in-class theme curation & anti-convergence mechanism.** Dealing 3 validated material themes with a rotation log (`82.8 ms`) beat `ui-ux-pro-max` on healthcare domain fit: **`Dose`** (warm morning paper, pharmacy green, `Schibsted Grotesk` / `Instrument Sans` / `DM Mono`, `fits: patients`) vs `ui-ux-pro-max`'s `Neumorphism (risk:high)`.
- **Zero-binary static slop engine with real catches on Wave 2's outputs.** `sloplint.mjs` (pure Node 18+, **159–328 ms**, no Rust toolchain or release download) caught `button:disabled` opacity-only (`39a`) on `impeccable`, **9 unlabeled `<svg>` elements (`33`)**, Tailwind default `#0F172A` (`74`), missing `tabular-nums` (`F6`), and unthemed browser surfaces (`F16`) on `ui-ux-pro-max`, plus gradient text, eyebrows, tracked-caps labels, `transition: all`, contrast failures, invented metrics, and ghost cards on `slop.html`.
- **Cleanest redesign safety contract in the cluster.** `--before` / `--kept` snapshots existing links, fields, handlers, and headings and fails a redesign if any are dropped; default invocation refuses to touch existing designs unless Hallmark is named.
- **Zero telemetry, zero accounts, zero auto-downloaded binaries, MIT license.** Substantially lighter governance surface than `impeccable`'s SHA-pinned Rust binary + optional OAuth account crate + opt-in telemetry API.
- **Internal consistency is CI-enforced.** `refcheck.mjs` passed across 101 reference files, 50/50 themes validated (≤8 KB each), and 16/16 offline tests passed (0 failed).

## What didn't work or surprised us

- **Very noisy on non-Hallmark stylesheets.** Running `sloplint.mjs` on Wave 2's clean dashboards emitted **123 / 95 / 84** findings — heavily padded by `gate 48` (23–44 color literals outside `:root`), `gate 24b` (30–55 off-4px spacing rules), `gate 7a` (pure `#fff`), `gate 19` (en-dash `–` in copy), and `gate 20` (missing `/* Hallmark */` stamp). Practically, it works best as a gate on Hallmark-built files (or filtered by rule), not as a drop-in linter on legacy apps.
- **Missed three classic slop tells in `slop.html`.** No dedicated `overused-font` rule for `Inter` (**0 mentions of `Inter`** in `sloplint.mjs`; only caught as a literal font outside `:root` under `gate 48`), missed nested cards (`.card .inner`), and missed `32px` radius.
- **Heavy skill footprint (`7.08 MB`).** `references/themes/` alone is `5.72 MB` (theme JPEGs + 50 markdown files); only one theme is read per build, which keeps runtime context reasonable, but repo/install footprint is 17× larger than `emilkowalski/skills`.
- **Edit-time hook is Claude Code-only.** Unlike `impeccable` (hooks wired across 6 harnesses), `install-hook.mjs` only configures `.claude/settings.json` / `~/.claude/settings.json`.
- **Render tier requires global `puppeteer-core` + Chrome.** Without it, 17/33 test cases skip and visual/layout-overflow/computed-contrast checks don't run.
- **Web pages only — no native mobile/desktop or web-ops spec depth.** Zero coverage of SwiftUI/Compose/Flutter/WPF/WinUI (vs `ui-ux-pro-max`'s 23 stacks), and zero coverage of WCAG 2.2 criteria 2.5.7/2.5.8/3.3.7/3.3.8, Core Web Vitals internals, SEO, or CSP/Trusted Types security headers (vs `web-quality-skills`). Also sparse on touch/gesture/motion depth (`0` mentions of `tap-highlight-color`, `touch-action`, `interrupt`, `layout-shift`, `Reanimated`).

## Agent / harness compatibility

| Agent / harness | Support | Integration / lock-in | Tested here? |
|---|---|---|---|
| Claude Code (`claude`) | native | Plugin (`.claude-plugin/plugin.json` v2.0.0), skill (`~/.claude/skills/hallmark`), **only harness with `PostToolUse` edit hook** (`install-hook.mjs`), subagent fresh-context reviews | no |
| Codex (`codex`) | native | Skill (`~/.agents/skills/hallmark`, `agents/openai.yaml`), Node scripts run in-sandbox; no edit hook, no subagents (runs fresh-context review in-thread) | no |
| Antigravity (`agy`) | partial | Standard `SKILL.md` portable format; no documented harness table entry or hook | no |
| OpenCode (`opencode`) | native | Skill (`opencode/slash: "true"`), subagents (`@general`); no edit hook | no |
| OMP (`omp`) | partial | No native manifest documented | no |
| Other agents | partial | Cursor and GitHub Copilot documented via `npx skills add`; Node CLI (`sloplint.mjs`, `theme.mjs`, `refcheck.mjs`) is harness-agnostic | yes (standalone Node CLI only) |

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | + | `sloplint.mjs` caught 7+/9 tells on `slop.html` plus real defects on Wave 2's outputs (`39a`, `33` ×9 unlabeled SVGs, `F16`, `F6`, `74`); `theme.mjs deal` picked `Dose` (patient-appropriate) over `ui-ux-pro-max`'s `Neumorphism (risk:high)`; offset by false-positive noise (`19` en-dash, `7a` pure `#fff`, `38i` `<em>` in `<h2>`) on non-Hallmark pages |
| Speed | neutral | Static CLI is fast (`theme.mjs deal` **82.8 ms**, `sloplint.mjs` **159–328 ms**); full workflow adds hero-first build + subagent review rounds (no live wall-clock measured) |
| Maintainability | + | `tokens.css` / `base.css` scaffolding, `/* Hallmark */` decision stamp + waiver record, `design.md` locking, and `--before`/`--kept` redesign regression checks |
| Safety | + | MIT license, zero telemetry, zero accounts, zero auto-downloaded binaries, Wikimedia-only photo downloads, opt-in `TOGETHER_API_KEY` image generation, non-blocking scoped Claude hook |
| Cost Efficiency | neutral | No live token A/B run; 7.08 MB on disk (progressive loading reads 1 theme ≤8 KB + required refs, though `SKILL.md` itself is 18.2 KB + `gates.md` 39.0 KB) |
| Verifiability | + | 101-ref `refcheck.mjs`, 50/50 schema-validated themes, 16/16 offline tests passing, deterministic JSON gate reports (`sloplint.mjs`), and `--kept` structural diff verification; 17/33 render tests require `puppeteer-core` |

## Verdict

**CONDITIONAL** — `adopt-if:` **you build greenfield marketing, editorial, or brand web pages (or run full page redesigns needing `--before`/`--kept` preservation) and prefer zero-binary Node 18+ slop linting + 50 curated anti-convergence material themes over `impeccable`'s downloaded Rust binary — and do not stack both Hallmark and `impeccable` edit hooks on the same repo.**

**How it compares to Wave 2 (`impeccable`, `ui-ux-pro-max`, `web-quality-skills`):**
- **vs `impeccable`:** Hallmark wins on **greenfield visual diversity** (50 curated themes + rotation log vs theme-free refinement), **setup simplicity/governance** (pure Node 18+ vs downloaded Rust binary + optional OAuth/telemetry), and **redesign safety** (`--before`/`--kept`). `impeccable` wins on **multi-harness edit hooks** (6 harnesses vs Claude-only), **post-draft refinement commands** (24 steer verbs + SARIF/GitHub/GitLab CI outputs), **lower noise on existing apps**, and **named `Inter`/nested-card rules**.
- **vs `ui-ux-pro-max`:** Hallmark wins on **material cohesion** (`Dose` vs `Neumorphism (risk:high)`), **built-in static slop linter**, and **editorial/brand page anatomy** (`82.8 ms` vs `301 ms`). `ui-ux-pro-max` wins on **platform breadth** (23 stacks incl. native mobile & desktop vs web-only), **W3C DTCG token export**, **measured 12/12 core a11y/UX**, and **zero-network Python cleanliness**.
- **vs `web-quality-skills`:** Orthogonal — Hallmark covers zero SEO, Core Web Vitals internals, Trusted Types/SRI/CSP security headers, or WCAG 2.2 cognitive/dragging criteria (2.5.7, 2.5.8, 3.3.7, 3.3.8). Keep `web-quality-skills` alongside whichever design tool you pick.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [hallmark](https://github.com/Nutlope/hallmark) | skill | Web design skill with 50 material themes, job-driven anatomy, 755 Wikimedia photos, redesign `--before`/`--kept` checks, and zero-binary Node `sloplint.mjs` | AI-built web pages converge on generic slop with no theme rotation, redesign preservation, or dependency-free static slop gate | impeccable, ui-ux-pro-max, taste-skill, frontend-design plugin |
