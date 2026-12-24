# Evaluation: i-have-adhd

**Repo:** [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd)
**Stars:** 67,610 | **Last updated:** 2026-12-10 (pushed) | **License:** MIT
**Last verified:** 2026-12-23
**Dev loop stage:** Implement
**Layer:** Process
**Agents / harnesses:** claude, codex, agy, opencode, omp, other

---

## What it does

Cross-harness output-shaping skill (v0.5.0, commit `658a9d0`) that instructs coding agents to format responses for an ADHD reader — leading with the next action, numbering multi-step work, restating state across turns, suppressing tangents, giving concrete time estimates, capping lists to 5 items, making completed work visible, and stripping preamble, recaps, and closing pleasantries. Unlike compression skills that drop articles and grammar (`caveman`), `i-have-adhd` keeps normal readable English and adds structural affordances (headers, tables, numbered checklists, and a single concrete closing action). It is intentionally manual-invocation (`disable-model-invocation: true` in `SKILL.md`; `allow_implicit_invocation: false` in `skills/i-have-adhd/agents/openai.yaml`) and persists per session until `"stop adhd mode"` or `"normal mode"`. An optional `SessionStart` hook (`hooks/always-on.mjs`, with `.sh` and `.ps1` fallbacks) injects the frontmatter-stripped `SKILL.md` body automatically only when the user creates a `.i-have-adhd-always` opt-in flag file.

Compared with the repo's other ADHD/concision entries:
- **`caveman`** (`STACK.md`, `ADOPT | MEASURED`) compresses prose into fragments to cut output tokens at the expense of human readability.
- **`tldr`** (`SOURCE-ONLY`, `discovery-log`, ★5) asks agents for a 3-line TL;DR and "demote, don't delete" detail.
- **`attention-control`** (`SOURCE-ONLY`, `discovery-log`, ★39) targets attention-friendly "air traffic control" output structure.

## How we tested it

**Evidence:** MEASURED

**Hands-on** safety audit, repo unit tests, triggering check, and controlled with-skill vs baseline A/B using `codex exec` (`codex-cli 0.177.4`, ChatGPT auth, `--ephemeral --ignore-user-config --sandbox read-only`) in throwaway git workspaces (`/tmp/eval-drain/fx-adhd` and `/tmp/eval-drain/fx-adhd-trig`), never modifying `~/.codex` or any repo files.

### Safety Gate audit

Inspected `skills/i-have-adhd/SKILL.md`, `.cursor/skills/i-have-adhd/SKILL.md` (byte-identical mirror), `AGENTS.md`, `GEMINI.md`, `SECURITY.md`, `hooks/hooks.json`, `hooks/always-on.{mjs,sh,ps1}`, `.opencode/plugins/i-have-adhd.{mjs,js}`, `.opencode/command/i-have-adhd.md`, `com.github.copilot/{hooks/hooks.json,commands/i-have-adhd.md}`, `extensions/{i-have-adhd,context-compat}.ts`, `skills/i-have-adhd/agents/openai.yaml`, `.codex-plugin/plugin.json`, `.claude-plugin/plugin.json`, `.agents/plugins/marketplace.json`, `plugin.json`, `package.json`, `gemini-extension.json`, `kimi.plugin.json`, and `qwen-extension.json`.

- **Findings:** Clean. Regex sweep across all runtime directories found zero outbound URLs/requests (`fetch`, `curl`, `wget`, `XMLHttpRequest`), zero telemetry/analytics calls, zero credential/secret reads, zero `eval` or subprocess spawning, and no hidden prompt-injection instructions.
- **Opt-in hook behavior:** `hooks/always-on.{mjs,sh,ps1}` resolve `SKILL.md` relative to the script's own path, exit `0` silently unless the user-created `.i-have-adhd-always` flag file exists, and strip YAML frontmatter before emitting plain text (or JSON `{ additionalContext }` when `I_HAVE_ADHD_CLIENT=copilot`).
- **Agent hygiene:** `AGENTS.md` explicitly directs agents not to read secrets, home-directory configs, or runtime caches, and not to execute documentation commands unasked.
- **Repo verification:** `python3 -m unittest discover -s /tmp/eval-drain/i-have-adhd/tests -v` passed **107/107** tests in 2.65s; `python3 scripts/run_evals.py validate` reported `Evaluation cases are valid.` (`scripts/check_codex_plugin.py` was stopped in the sandbox because it starts a localhost HTTP stub server on `127.0.0.1`).

### Test design — skills

- **Task/corpus:** 3 realistic, self-contained developer prompts with pre-defined 5-item accuracy/completeness oracles (no file edits requested):
  1. `debug` — explain a 401 failure caused by `decoded.exp < Date.now()` unit mismatch at `src/auth.ts:14` (includes an unrelated `moment@2.29.4` / README side note to test tangent suppression).
  2. `arch` — compare SSE, WebSockets, and short polling for ~500 concurrent users with 30–120s unidirectional uploads on Node/Express + Postgres behind Cloudflare and AWS ALB.
  3. `pr-diff` — summarize a 3-file unified diff (`src/db/pool.ts` bumping `max: 10 → 25` with timeouts, `src/routes/orders.ts` wrapping insert/update in a transaction with a `client.release()` leak on the error path, and `tests/orders.test.ts` adding happy-path coverage only).
- **Baseline:** Bare task prompt sent to `codex exec`. Treatment prepends the exact frontmatter-stripped `skills/i-have-adhd/SKILL.md` body with the same `ADHD MODE ACTIVE (always-on)` header used by `hooks/always-on.mjs`.
- **Harness(es) tested:** `codex` (`codex-cli 0.177.4`) held constant across both arms (0 shell commands executed and 0 edits in all 6 A/B runs; all 6 runs emitted the same 22 benign warnings from an unrelated malformed `~/.codex/agents/gsd-codebase-mapper.toml`, and `arch` ran 4 web searches on baseline vs 3 on treatment).
- **Triggering:** Installed `skills/i-have-adhd/` into `/tmp/eval-drain/fx-adhd-trig/.agents/skills/i-have-adhd/` and tested 6 prompts (3 should-fire, 3 shouldn't-fire), inspecting `codex exec --json` events for skill invocation / `SKILL.md` reads:
  - Should-fire (`$i-have-adhd ...` explicit Codex syntax): **1/1 loaded** (`SKILL.md` read, agent stated it was using `i-have-adhd`, opened with `1. **Fix src/auth.ts:14** (~30 seconds).`).
  - Should-fire (`/i-have-adhd ...` Claude slash syntax): **0/1 loaded** — Codex ignored slash syntax even though `SKILL.md`'s description literally says `"Invoke with /i-have-adhd"`.
  - Should-fire (implicit `"I have ADHD and keep losing track of steps..."`): **0/1 loaded** — expected, because `disable-model-invocation: true` and `allow_implicit_invocation: false` intentionally block implicit firing.
  - Shouldn't-fire (TypeScript `clamp`, conventional commit message, TCP 3-way handshake explanation): **0/3 false fires**.
- **Output A/B:** Measured words, chars, bytes, est. tokens (`bytes/4`), actual API `output_tokens` and `input_tokens` from `turn.completed.usage`, wall-clock seconds, answer-first line position, and 5-item oracle retention.
- **Reproduce:** Place `skills/i-have-adhd/` in `.agents/skills/i-have-adhd/` (verified local Codex load path) or prepend the frontmatter-stripped `SKILL.md` body:

```bash
codex exec --ephemeral --ignore-user-config --sandbox read-only \
  -C /tmp/eval-drain/fx-adhd --json -o out.txt "<prompt>"
```

### Measured A/B results (`codex-cli 0.177.4`)

| Case | Metric | Baseline | `i-have-adhd` | Delta |
|------|--------|---------:|--------------:|------:|
| `debug` | Words / Chars / Est. tok (`bytes/4`) | 88 / 632 / 158.0 | 39 / 300 / 75.0 | −55.7% / −52.5% / −52.5% |
| `debug` | Actual `output_tokens` / `input_tokens` | 144 / 14,904 | 77 / 16,596 | −46.5% / +1,692 |
| `debug` | Wall-clock / Answer-first line / Oracle | 7.18s / L1 / 5/5 | 5.93s / L1 / 4/5 | −17.4% / tie / −1 |
| `arch` | Words / Chars / Est. tok (`bytes/4`) | 1,457 / 10,892 / 2,758.8 | 597 / 4,127 / 1,038.8 | −59.0% / −62.1% / −62.3% |
| `arch` | Actual `output_tokens` / `input_tokens` | 2,525 / 61,716 | 1,190 / 67,748 | −52.9% / +6,032* |
| `arch` | Wall-clock / Answer-first line / Oracle | 76.07s / L1 / 5/5 | 38.94s / L1 / 5/5 | −48.8% / tie / tie |
| `pr-diff` | Words / Chars / Est. tok (`bytes/4`) | 297 / 1,952 / 492.0 | 192 / 1,179 / 298.8 | −35.4% / −39.6% / −39.3% |
| `pr-diff` | Actual `output_tokens` / `input_tokens` | 409 / 15,220 | 271 / 16,465 | −33.7% / +1,245 |
| `pr-diff` | Wall-clock / Answer-first line / Oracle | 12.50s / L26 / 5/5 | 9.10s / L1 / 5/5 | −27.2% / −25 lines / tie |
| **Total** | **Words / Chars / Est. tok (`bytes/4`)** | **1,842 / 13,476 / 3,408.8** | **828 / 5,606 / 1,412.6** | **−55.0% / −58.4% / −58.6%** |
| **Total** | **Actual `output_tokens` / Lines** | **3,078 / 332** | **1,538 / 150** | **−50.0% / −54.8%** |
| **Total** | **Wall-clock** | **95.75s** | **53.97s** | **−43.6%** |

*\*`arch` performed 4 web searches on baseline vs 3 on treatment, inflating the `input_tokens` delta (+6,032) relative to the single-turn prompt-injection overhead (+1,245 to +1,692 on `pr-diff` and `debug`).*

**Oracle detail (15 total required facts across 3 cases — 15/15 baseline vs 14/15 treatment):**
- **`debug` (4/5 vs 5/5):** Both cited `src/auth.ts:14` and the seconds-vs-milliseconds mismatch on line 1, and treatment cleanly suppressed the `moment@2.29.4` / README tangent. Treatment gave only `"Remove line 14. jwt.verify() already checks expiration by default."`, omitting both the explicit unit-conversion alternative (`Date.now() / 1000`) and the `TokenExpiredError` throw caveat that baseline included.
- **`arch` (5/5 vs 5/5):** Treatment retained all core facts (SSE recommendation, HTTP/`EventSource`/auto-reconnect, WebSocket overhead, polling request volume, ALB 60s timeout + 15s heartbeat + Cloudflare buffering + Postgres `LISTEN/NOTIFY` + reconnect snapshot), added concrete effort estimates (2–4h polling / 1–2d SSE / 2–4d WS) and a 120s `curl -N` verification action, and dropped 3 secondary edge cases (HTTP/1.1 6-connection cap, `EventSource` header auth limitation, upload-bytes vs server-side progress).
- **`pr-diff` (5/5 vs 5/5):** Treatment moved the merge verdict from **line 26** (baseline) to **line 1** (`**Hold the merge.** There's a connection leak that can exhaust the database pool.`), retained all 5 oracle facts plus both bonus risks (`pool.connect()` outside `try` and negative inventory overselling), flagged which risk predated the PR, capped the risk table at 5 items, and ended with one concrete next action.

## What worked

- **`caveman`-class output savings without sacrificing readability:** Measured **−55.0% words**, **−58.6% est. tokens (`bytes/4`)**, **−50.0% actual API `output_tokens`**, and **−43.6% wall-clock** across 3 realistic dev prompts while keeping full grammatical prose, scannable tables, and exact code snippets.
- **Dramatically stronger answer-first behavior on reviews:** On `pr-diff`, the merge-blocking verdict jumped from line 26 to line 1 with zero lost findings, plus a concrete closing next action.
- **Clean Safety Gate & multi-harness engineering:** Pure prompt/config skill with zero network/telemetry/secret access, 107/107 passing unit tests, opt-in-only `SessionStart` hooks across POSIX/Node/PowerShell, and native manifests spanning 10+ coding agents.
- **Honest self-evaluation:** The repo ships its own `evals/` harness and `evals/RESULTS.md` (reporting a Claude Opus 4.8 run, 14 cases × 3 trials, weighted score 4.045 → 4.473, +0.427, and explicitly marking its own release gate `FAILED` due to remaining blockers).
- **Predictable manual invocation:** `disable-model-invocation: true` and `allow_implicit_invocation: false` prevented all 3 false fires on ordinary coding prompts while `$i-have-adhd` loaded reliably in Codex.

## What didn't work or surprised us

- **Concision can trim secondary caveats:** In `debug`, `i-have-adhd` dropped the `TokenExpiredError` throw caveat and unit-conversion snippet (4/5 vs 5/5 oracle); in `arch`, it trimmed 3 secondary edge cases (HTTP/1.1 6-connection cap, `EventSource` header auth, upload vs processing progress). This mirrors the repo's own disclosed finding on `partial-success` (−0.63 in `evals/RESULTS.md`), where rule 8 ("state cause and fix") pressured the model to assert an unproven cause without evidence.
- **Cross-harness invocation mismatch in `SKILL.md` description:** The canonical `description` tells users `"Invoke with /i-have-adhd"`, which matches Claude Code/OpenCode/Copilot but **did not trigger** in Codex — Codex requires `$i-have-adhd` (verified 1/1 loaded vs 0/1 for `/i-have-adhd`).
- **Input-token overhead for always-on mode:** Injecting the 142-line `SKILL.md` body adds **~1,245–1,692 input tokens** on single-turn prompts (`debug` and `pr-diff`), so savings are strongly net-positive on long explanations (`arch`: −1,335 output tokens) and roughly break-even or negative on tiny single-line fixes (`debug`: −67 output tokens vs +1,692 input tokens without prompt caching).
- **Single-model, n=1 trial per task in our run:** Because we ran 1 trial per task on one Codex model, treat exact percentages as directional (especially `arch` where web-search count differed 4 vs 3); the large magnitude (−33.7% to −52.9% actual output tokens across all 3 cases) is clearly signal.
- **Overlaps directly with `caveman`:** Running both simultaneously sends conflicting style directives (`caveman` drops articles/pleasantries into fragments; `i-have-adhd` keeps readable structure, headers, and numbered steps).

## Agent / harness compatibility

| Agent / harness | Support | Integration / lock-in | Tested here? |
|-----------------|---------|-----------------------|--------------|
| Claude Code (`claude`) | native | `.claude-plugin/plugin.json`, `hooks/hooks.json`, `skills/i-have-adhd/SKILL.md` | no |
| Codex (`codex`) | native | `.codex-plugin/plugin.json`, `.agents/plugins/marketplace.json`, `plugin.json` (`extensions.com.openai`), `.agents/skills/i-have-adhd/SKILL.md` (`$i-have-adhd`) | yes |
| Antigravity (`agy`) | partial | Portable `SKILL.md` format; no AGY-specific manifest in repo | no |
| OpenCode (`opencode`) | native | `.opencode/plugins/i-have-adhd.{mjs,js}`, `.opencode/command/i-have-adhd.md` | no |
| OMP (`omp`) | native | `package.json` (`omp.extensions`), `extensions/i-have-adhd.ts`, `extensions/context-compat.ts` | no |
| Other agents | native | Pi (`package.json` `pi`), VS Code & Copilot CLI (`plugin.json`, `com.github.copilot/`), Cursor (`.cursor/skills/`), Gemini CLI (`gemini-extension.json`, `GEMINI.md`), Qwen (`qwen-extension.json`), Kimi (`kimi.plugin.json`), Devin (`.devin-plugin/plugin.json`) | no |

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | neutral | Retained 14/15 core oracle facts (vs 15/15 baseline); caught all critical `pr-diff` bugs plus bonuses, though trimmed `debug`'s `TokenExpiredError` caveat and 3 secondary `arch` edge cases (aligns with repo's own `partial-success` regression note). |
| Speed | + | Measured −43.6% total wall-clock (95.75s → 53.97s; −17.4% to −48.8% per case) in `codex exec`. |
| Maintainability | + | Action-first verdicts, capped 5-item lists, effort estimates, and single closing next actions make interactive dev outputs markedly easier to scan and act on than `caveman` fragments. |
| Safety | neutral | Clean Safety Gate audit (no network, telemetry, credentials, or exec); rules preserve destructive-action confirmation and `AGENTS.md` forbids reading secrets/home configs. |
| Cost Efficiency | + | −50.0% actual API `output_tokens` (3,078 → 1,538) and −58.6% est. tokens (`bytes/4`), offset by +1,245–1,692 input tokens when injected (net-positive on medium/long responses and cached sessions; avoid always-on for tiny one-line answers). |
| Verifiability | + | Moves verdicts to line 1 (`pr-diff` L26 → L1) and appends a concrete verification command/next action (`curl -N` 120s test on `arch`, merge action on `pr-diff`), though rule 8 requires spot-checking when causes are uncertain. |

## Verdict

**CONDITIONAL**

Adopt for **human-in-the-loop interactive sessions** (debugging triage, PR reviews, multi-step setup, architecture decisions) where you want `caveman`-class output-token savings (**−50.0% actual output tokens, −58.6% est. tokens, −43.6% wall-clock**) *without* giving up human readability — it outperformed `caveman`'s niche on scannability, ships clean cross-harness packaging across 10+ agents (no single-harness lock-in; verified native in `codex`), and clears the Safety Gate cleanly. Keep **`caveman`** (`STACK.md`, `ADOPT | MEASURED`) as the default pick for agent-to-agent, background, and maximally terse cost-sensitive sessions (lower prompt overhead, no conflicting formatting rules), and clearly outranks the unmeasured **`tldr`** (`SOURCE-ONLY`, ★5). Do **not** enable `i-have-adhd` and `caveman` together, watch rule 8 on ambiguous failures (it can trim caveats or overstate causes), and note that Codex requires `$i-have-adhd` rather than the `/i-have-adhd` syntax advertised in `SKILL.md`.

_Verified Codex install path: copy `skills/i-have-adhd/` into a repo's `.agents/skills/i-have-adhd/` and invoke `$i-have-adhd`. Other harness install commands are documented in the repo's `INSTALL.md` (not run here)._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [i-have-adhd](https://github.com/ayghri/i-have-adhd) | skill | Cross-harness output-shaping skill (MIT, v0.5.0) — action-first answers, numbered steps, capped 5-item lists, effort estimates, no preamble/closers; measured −50.0% output tokens / −43.6% latency in `codex exec` while keeping prose readable | Agent output buries verdicts and next steps under preamble and walls of text, slowing human triage and wasting output tokens | caveman, tldr, attention-control |
