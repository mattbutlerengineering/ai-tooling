# Evaluation: impeccable

**Repo:** [pbakaus/impeccable](https://github.com/pbakaus/impeccable)
**Stars:** 130,182 | **Last updated:** 2026-12-23 (pushed) | **License:** Apache-2.0
**Last verified:** 2026-12-23
**Dev loop stage:** Implement (build/refine frontend UI) + Review (critique/audit of design quality)
**Layer:** Process (design vocabulary + rules) with a Tooling component (Rust deterministic engine + edit hook)
**Agents / harnesses:** Claude Code, Codex CLI, Grok Build (Cursor), Gemini CLI, GitHub Copilot, OpenCode, Pi, Hermes Agent, DeepSeek Harness, Kiro, Trae, Rovo Dev, Qoder, Mistral Vibe, Replit Agent, Google Antigravity, Devin, Oh My Pi, Veto, Muse

---

## What it does

A design language, refinement workflow, and deterministic anti-slop engine for AI coding agents. It descends from Anthropic's `frontend-design` skill and targets the visual tells models repeatedly emit on frontend briefs (Inter everywhere, purple-to-blue gradients, cards-in-cards, gray text on tinted near-white, tracked uppercase eyebrows above every heading, hero-metric blocks, ghost border+shadow cards).

Between the 2026-10-16 check (`v3.7.1` / npm `v4.6.0`) and the 2026-12-23 push (`3c761b6`, package `4.13.20`, Rust engine `0.1.55`), the repo underwent a major architectural shift:

1. **One skill, 24 commands + progressive disclosure.** `skill/SKILL.src.md` (9.1 KB) routes into per-command playbooks in `skill/reference/` (`444K` total), plus `craft-floor.md` loaded immediately before any UI edit (including a harness-specific `<codex>` section). Commands cover steer (`bolder`, `quieter`, `distill`, `colorize`, `typeset`, `layout`, `animate`, `delight`, `overdrive`), review (`critique`, `audit`), finish (`polish`, `harden`, `clarify`, `adapt`, `optimize`, `onboard`), live iteration (`live`, `generate`), and setup (`shape`, `init`, `document`, `extract`, deprecated alias `craft`). `init` writes `PRODUCT.md` and `document` writes `DESIGN.md`.
2. **63 deterministic detector rules (up from 44) in a Rust workspace.** The runtime moved from Node scripts to a Cargo workspace (`crates/*`, `ENGINE_VERSION` `0.1.55`), compiling to one static binary per platform plus a WebAssembly bundle for browser/extension use. `crates/live/assets/antipatterns.json` lists **63 rules**: `slop:error` (22), `slop:advisory` (9), `quality:error` (25), and `quality:advisory` (7). CLI outputs include JSON, GitHub Actions annotations, SARIF 2.1.0, and GitLab Code Quality reports.
3. **Edit-time hook + account/Pro surface (new since Oct 2026).** Project hooks (`PostToolUse` + `Stop`) run the detector automatically on edits in Claude Code, Codex CLI, Grok Build, Hermes Agent, Pi, and DeepSeek Harness. The `4.13.20` tree also introduces an optional OAuth account crate (`crates/account/`), opt-in choice telemetry (`crates/context/src/telemetry.rs`), and a fail-closed release check for hosted Pro rules (`scripts/check-pro-rules.mjs`). The core skill and open-source engine require no account.

## Safety Gate audit (2026-12-23, `3c761b6`)

- **License:** Root `LICENSE` is Apache-2.0. Per `NOTICE.md`, `skill/reference/ios.md` and `android.md` are MIT-derived (from `ehmo/platform-design-skills`), extension fonts are SIL OFL 1.1, and `extension/walks/consent-rules.js` (DuckDuckGo autoconsent) is **MPL-2.0**.
- **Binary supply chain:** `cli/bin/cli.js` and `skill/scripts/impeccable` locate `$IMPECCABLE_BIN`, the optional `@impeccable/cli-<os>-<arch>` npm package, or download the pinned `engine-v0.1.55` binary from GitHub Releases into `~/.impeccable/bin/<version>/`. Downloads are **fail-closed SHA-256 verified** against `skill/scripts/engine-checksums.txt`. Everything in `crates/` is Apache-2.0 and builds offline from source (`docs/ENGINE.md`).
- **Telemetry:** `crates/context/src/telemetry.rs` posts choice pings to `https://impeccable.style/api` (`/api/roll`, `/api/chosen`) **only after explicit consent** (`"telemetry": true` with `"telemetryAnswered": 1`). Unanswered configs, `CI=1`, and legacy bare `{"telemetry": true}` do not send. Opt-outs are enforced via `DO_NOT_TRACK=1`, `IMPECCABLE_NO_TELEMETRY=1`, user `~/.impeccable/config.json`, or project `.impeccable/config.json`.
- **Accounts, credentials, and Pro rules:** `crates/account/` implements optional loopback PKCE OAuth (`impeccable login|logout|whoami`), storing credentials in OS Keychain or `~/.impeccable/account/<hash>/credentials.json` (never required for core skill or detector). `scripts/check-pro-rules.mjs` queries `https://api.impeccable.style/cli/v1/releases/<engine>` strictly as a fail-closed `prepublishOnly` release gate.
- **Local servers & hooks:** Per `docs/SECURITY-REVIEW.md` and code inspection, local servers (`live-server`, `serve-question`, `component-review`) bind `127.0.0.1` with session tokens / `Host` / `Origin` checks. Two prior CWE findings (`font-fetch` filename validation, `live-poll` port validation) are documented as fixed. Project hooks (`.codex/hooks.json`, `.claude/settings.json`) execute `.codex/skills/impeccable/scripts/impeccable hook` on `PostToolUse` (`Edit|Write|apply_patch`, 5s timeout) and `Stop` (30s timeout).
- **Verdict on Safety Gate:** **PASS WITH CONDITIONS** — no hidden exfiltration or default-on telemetry, and downloads are hash-pinned; however, teams in strict environments should pin `DO_NOT_TRACK=1` / `IMPECCABLE_NO_TELEMETRY=1`, build from source or verify checksums rather than auto-downloading binaries, and review `.codex/hooks.json` / `package.json`'s optional `impeccable:manual-edit-validate` before running live mode in untrusted repos.

## How we tested it

**Evidence:** MEASURED

Combined three layers of evidence: (1) **prior 2026-10-16 detector run** on npm `v4.6.0` (preserved below), (2) **2026-12-23 offline audit & Node tests** on `3c761b6` (`4.13.20` / engine `0.1.55`), and (3) **2026-12-23 live 3-arm `codex exec` A/B** (`codex-cli 0.177.4`, isolated fixture `/tmp/eval-sandbox/fx-ui`, never modifying `~/.codex`) comparing `baseline`, `codex + impeccable`, and `codex + ui-ux-pro-max` on the same patient-portal build brief, scored by a deterministic Python mechanical oracle (`score_ui.py`).

### Prior verified detector run (2026-10-16, npm `v4.6.0`)

Planted-defect HTML fixture (`slop.html`, 9 tells) vs `fixed.html` and clean pages:

```text
$ npx impeccable detect fx/slop.html     -> 11 anti-patterns + 1 advisory (12 in --json), exit 2
  --json rule counts: ai-color-palette 1, gradient-text 2, gray-on-color 1, hero-eyebrow-chip 1,
                      low-contrast 2, nested-cards 1, overused-font 1, side-tab 2, undersized-ui-text 1
$ npx impeccable detect fx/fixed.html    -> 0 findings
$ npx impeccable detect fx/clean2.html   -> 0 findings
$ npx impeccable detect fx/clean.html    -> 1 anti-pattern: cream-palette (rgb(246, 241, 231) page background)
wall-clock per file: 0.59s (slop), 0.54s (clean)
```

Caught **7 of 9** planted defects (missed 32px card radius and 99.9% hero-metric block; flagged cream background on a clean page).

### 2026-12-23 offline checks (`3c761b6`, engine `0.1.55`)

This evaluation machine has no Rust toolchain (`cargo`/`rustc` absent) and sandboxed tests run offline without downloading the prebuilt engine binary:

```text
$ HOME=/tmp/eval-sandbox/home-imp node cli/bin/cli.js --version
impeccable 4.13.20 (engine 0.1.55)
$ node scripts/check-pro-rules.mjs          # offline fail-closed check
Refusing to publish impeccable: could not verify production Pro rules for engine 0.1.55 (fetch failed).
$ node -e "...antipatterns.json..."
total: 63 { 'slop:error': 22, 'slop:advisory': 9, 'quality:error': 25, 'quality:advisory': 7 }
$ HOME=/tmp/eval-sandbox/home-imp node --test tests/cli-shim.test.mjs tests/check-pro-rules.test.mjs tests/bundle-signing.test.mjs
# tests 35 | pass 28 | fail 7 | skipped 0
$ HOME=/tmp/eval-sandbox/home-imp node --test tests/cli-shim.test.mjs tests/check-pro-rules.test.mjs tests/launcher-download.test.mjs tests/bundle-signing.test.mjs
# tests 97 | pass 60 | fail 31 | skipped 6
```

The offline failures concentrate in loopback HTTP/mock-download suites (`checkProRules`, `npm shim download verification`) blocked inside the no-network sandbox; launcher recursion guards, fail-closed `IMPECCABLE_BIN` handling, and platform path checks passed.

### Test design — skills

- **Triggering:** Lexical proxy over `skill/SKILL.src.md`'s `description:` (no `claude -p` triggering harness run). Positive set (6 UI prompts): **4/6** matched (`build landing page`, `dashboard redesign`, `native mobile`, `polish spacing`); missed `low contrast fix` and `modal a11y` (neither "contrast" nor "modal"/"focus" appears literally in the description, though "accessibility" does). Negative set (6 backend prompts): **1/6** false hit (`rest schema` matched `design` via "design a REST API OpenAPI schema"). `negative_clause_in_desc: True` — explicitly ends with `"Not for backend-only or non-UI tasks."` (stronger triggering hygiene than `ui-ux-pro-max`).
- **Output A/B:** Live 3-arm **`codex exec`** run (`--ephemeral --ignore-user-config --skip-git-repo-check -s workspace-write`, `codex-cli 0.177.4`) building a self-contained single-file `index.html` for **Northbridge Care** (healthcare patient portal: nav, care overview, upcoming appointments table, prescription refill form with validation, lab-results empty state, dismissible notice banner, footer, desktop 1280px + mobile 375px, keyboard navigation).
  - `baseline`: raw brief (`1,203` B).
  - `impeccable`: raw brief + `skill/SKILL.src.md` + `skill/reference/craft-floor.md` (`17,076` B; Rust launcher/hook unavailable offline, so skill-guidance effect is isolated without the edit hook).
  - `ui-ux-pro-max`: raw brief + `.claude/skills/ui-ux-pro-max/SKILL.md` + generated `search.py "healthcare patient portal" --design-system --tokens css` (`24,114` B).
  - Scored with deterministic `/tmp/eval-sandbox/fx-ui/score_ui.py` (HTML/CSS parser, WCAG 2.x luminance contrast across resolved CSS custom properties, landmarks, heading hierarchy, implicit+explicit form labels, button names, `:focus-visible`, `prefers-reduced-motion`, responsive `@media`, 44px touch targets, tiny fonts `<12px`, ghost cards, slop tells, and `craft-floor.md` browser-surface polish signals).

| Metric | Baseline (`codex`) | `codex + impeccable` | `codex + ui-ux-pro-max` |
|---|---:|---:|---:|
| Prompt size (bytes) | 1,203 | 17,076 | 24,114 |
| Wall-clock | 3m09s | 3m40s | 3m33s |
| Input / cached / output tokens | 214,960 / 199,963 / 7,489 | 366,797 / 346,912 / 7,600 | 355,615 / 334,388 / 8,102 |
| Reasoning tokens | 117 | 93 | 117 |
| Output size (bytes / lines) | 18,577 / 246 | 478,710 / 230 *(base64 WOFF2)* | 21,503 / 271 |
| Core a11y/UX checks (of 12) | **9/12** | **10/12** | **12/12** |
| Failed core checks | `reduced_motion`, `touch_target_44`, `no_tiny_fonts` | `reduced_motion` *(used `no-preference` instead)*, `no_tiny_fonts` | *none* |
| Contrast pairs ≥4.5:1 | 12/12 | 14/14 | 10/10 |
| Tiny fonts `<12px` | 2 (`11px`) | 1 (`.summary small: 11px`) | 0 |
| Browser-surface craft signals (of 8) | **0/8** | **5/8** (`tabular-nums`, `::selection`, `caret-color`, `scrollbar-color`, `text-underline-offset`) | **0/8** |
| CSS custom properties / raw hex outside `:root` | 2 / 44 | 4 / 34 | 25 / 23 |
| Body font declaration | `14px/1.45 "Inter"` | `14px/1.5 Inter` *(self-hosted WOFF2)* | `16px/1.5 Atkinson Hyperlegible` |
| Ghost card (`border:1px` + soft shadow) | Yes (`.card`) | **No** (shadow on `dialog` only) | Yes (soft dual Neumorphism shadow + `1px` border) |
| Inline SVGs | 2 | 1 | 22 |
| Responsive `@media` queries | 3 | 3 | 3 |
| Landmarks / unlabeled buttons / unlabeled inputs | 4/4 / 0 / 0 | 4/4 / 0 / 0 | 4/4 / 0 / 0 |

*Note on `impeccable`'s `reduced_motion` row:* it wrote `@media (prefers-reduced-motion: no-preference)` to gate its `dialog[open]` animation — a valid progressive-enhancement pattern, even though the strict `reduce` regex marked it false. *Note on `Inter`:* without the Rust detector hook running, Codex followed `craft-floor.md`'s self-host rule by embedding a base64 WOFF2 font (bloating the HTML to 479 KB) yet still labeled/selected `Inter` — directly demonstrating why the hook matters.

## What worked

- **Real, measured browser-surface craft uplift.** On the live Codex A/B, `impeccable` scored **5/8** browser-surface polish signals (`tabular-nums`, `::selection`, `caret-color`, `scrollbar-color`, `text-underline-offset`) where both baseline and `ui-ux-pro-max` scored **0/8**. It also eliminated ghost cards (no `1px` border + wide shadow) and added `≥44px` touch targets and `14/14` passing contrast pairs.
- **Concrete, refusable rules + 63-rule Rust detector.** Expanding from 44 to 63 rules (`slop` + `quality`, error vs advisory) with SARIF/GitHub/GitLab output turns taste guidance into a CI-grade feedback loop.
- **Strong triggering hygiene.** `SKILL.src.md`'s description explicitly includes `"Not for backend-only or non-UI tasks."` — 1/6 lexical false hit (generic verb `design`) vs 2/6 for `ui-ux-pro-max`.
- **Fail-closed binary verification and explicit telemetry consent.** SHA-256 checksum pinning (`engine-checksums.txt`), `DO_NOT_TRACK` / `IMPECCABLE_NO_TELEMETRY` opt-outs, and explicit `telemetryAnswered: 1` gating are well engineered compared to typical agent plugins.
- **Clean progressive disclosure.** `SKILL.src.md` (9.1 KB) + `craft-floor.md` (6.8 KB) loaded 17 KB total in our A/B — ~29% smaller than `ui-ux-pro-max` (`24.1` KB) — and `skill/reference/` loads on demand.

## What didn't work or surprised us

- **Prompt guidance alone did not catch `Inter` or an `11px` label.** Without the Rust edit hook active, `codex + impeccable` self-hosted a base64 WOFF2 font labeled `Inter` (ballooning `index.html` from ~19 KB to **478,710 B**) and emitted `.summary small: 11px`. That confirms the README's own claim: the edit hook is what actually closes the loop.
- **Lost to `ui-ux-pro-max` on core mechanical a11y/UX and token hygiene.** `impeccable` scored **10/12** checks with **4** CSS vars (`34` raw hex outside `:root`) and `14px` body copy, vs `ui-ux-pro-max`'s **12/12**, **25** CSS vars (`23` raw hex), `16px/1.5` `Atkinson Hyperlegible`, and **22** inline SVGs.
- **Significant new complexity and trust surface since v3.7.1.** A prebuilt Rust binary download, optional OAuth loopback PKCE account system (`crates/account/`), opt-in telemetry API (`impeccable.style/api`), and hosted Pro rules gate (`api.impeccable.style`) make it far heavier to audit and govern than a pure Markdown or stdlib-Python skill.
- **1.71× input token overhead.** `366,797` input tokens vs `214,960` baseline (+151.8K tokens, mostly cached) and +31s wall-clock on a single-file build.
- **Opinionated defaults & frontend-only scope.** Prior `cream-palette` hit on a clean cream page remains emblematic; irrelevant for backend/CLI repos.
- **Mixed license note.** Core repo is Apache-2.0, but `extension/walks/consent-rules.js` is MPL-2.0 (only affects the browser extension).

## Agent / harness compatibility

| Harness | Support | Notes |
|---|---|---|
| Claude Code | Full (Skill + Hook + Plugin) | `.claude-plugin/plugin.json` v4.13.20; `PostToolUse` hook in `.claude/settings.json` |
| Codex CLI | Full (Skill + Hook + Roles) | `.agents/skills/impeccable` + `.codex/hooks.json` (`PostToolUse`/`Stop`, requires `/hooks` trust); `<codex>` rules in `craft-floor.md` |
| Grok Build (Cursor) | Full (Skill + Hook) | `.cursor/hooks.json` (`postToolUse`, no `Stop`) |
| Hermes Agent | Full (Skill + Python plugin hook) | Opt-in `hermes plugins enable impeccable-design-hook` |
| Pi | Full (Skill + Extension hook) | Requires Pi ≥0.87.0 (`agent_before_settle`) |
| DeepSeek Harness | Full (Skill + DSH plugin hook) | Linux x64 verified; Windows unsupported |
| GitHub Copilot / Gemini CLI / OpenCode / Kiro / Trae / Rovo Dev / Qoder / Mistral Vibe / Replit / Antigravity / Devin / Oh My Pi / Veto / Muse | Skill only | Multi-harness directories emitted; no edit hook manifest wired today |

## Quality signals affected

| Signal | Impact | Evidence |
|---|---|---|
| Correctness | + | Prior v4.6.0 detector caught 7/9 planted defects (0 findings on fixed/clean-white pages); registry now at 63 rules. Live Codex A/B: **10/12** core checks (up from 9/12 baseline), 14/14 contrast ≥4.5:1, 0 ghost cards, `≥44px` touch targets, **5/8** browser-surface craft signals (vs 0/8 baseline) |
| Speed | - | Live Codex A/B took **3m40s** vs **3m09s** baseline (+31s, +16%); edit hooks add 5s/30s budgets per UI edit/stop, though catching slop in-loop avoids manual redesign rounds |
| Maintainability | + | `PRODUCT.md`/`DESIGN.md` persistence plus `extract` command and 63-rule CI checks (SARIF/GitHub/GitLab); note Codex arm emitted only 4 CSS custom properties vs 25 for `ui-ux-pro-max` |
| Safety | neutral | Fail-closed SHA-256 binary downloads, explicit telemetry consent (`telemetryAnswered: 1`), `DO_NOT_TRACK` honored, loopback-only local servers; offset by larger surface (prebuilt binary, optional OAuth/Keychain account crate, Pro rules API, MPL-2.0 extension file) |
| Verifiability | + | 63 deterministic rules produce rule IDs + matched values and SARIF/JSON output with no LLM or API key; our live A/B verified concrete DOM/CSS deltas (`5/8` craft signals, `14/14` contrast) |
| Cost Efficiency | - | **1.71×** input tokens on Codex A/B (`366,797` vs `214,960`, though 94.6% cached); output tokens roughly flat (`7,600` vs `7,489`). Detector itself is free (no LLM) |

## Verdict

**CONDITIONAL** — `adopt-if:` **you ship frontend web UIs and want an edit-time deterministic anti-slop detector + browser-surface craft refinement loop, and are comfortable with the Rust binary/hook setup (with `DO_NOT_TRACK=1` / `IMPECCABLE_NO_TELEMETRY=1` pinned and no Pro account required).**

**How it complements `web-quality-skills` (already in `STACK.md`) and `ui-ux-pro-max`:**
- **`web-quality-skills`** handles **measurable web-platform compliance & ops** (WCAG 2.2 criteria like 2.5.7/2.5.8/3.3.7/3.3.8, Core Web Vitals LCP/INP/CLS, `scheduler.yield()`, technical SEO, Trusted Types/SRI/CSP security headers). `impeccable` does **not** cover SEO, security headers, or deep CWV internals.
- **`ui-ux-pro-max`** handles **greenfield design-system & token generation across 23 stacks (incl. native mobile & desktop)** — it beat `impeccable` on core mechanical a11y/UX (**12/12 vs 10/12**) and CSS token hygiene (**25 vars vs 4**) in our live Codex A/B.
- **`impeccable`** is the **refinement & enforcement layer** (`critique`, `polish`, `quieter`, `bolder`, browser-surface craft, 63-rule edit hook + CI SARIF). Use `web-quality-skills` for spec/perf/security audits, `ui-ux-pro-max` to seed tokens on greenfield/native apps, and `impeccable` to police slop and sharpen visual craft on existing web UIs. Do **not** install for backend-only or CLI repos.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [impeccable](https://github.com/pbakaus/impeccable) | skill | Design language, 24 refinement commands, and 63-rule Rust anti-slop detector with edit-time hooks | AI generates generic/sloppy frontend UIs with no deterministic enforcement loop | ui-ux-pro-max, frontend-design plugin, web-quality-skills (partial a11y) |
