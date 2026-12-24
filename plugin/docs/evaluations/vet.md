# Evaluation: Vet (Verify Everything)

**Repo:** [imbue-ai/vet](https://github.com/imbue-ai/vet)
**Stars:** 473 | **Last updated:** 2026-09-14 (pushed) | **License:** AGPL-3.0
**Last verified:** 2026-12-23
**Dev loop stage:** Code Review & Quality / Verify
**Layer:** Tooling
**Agents / harnesses:** claude, codex, opencode, other

---

## What it does

Vet (by [Imbue](https://imbue.com)) is **a standalone verification tool for code changes and coding-agent behavior** — "find issues worth your attention." It **reviews intent and code**: it checks agent *conversations* for goal adherence and code *changes* for correctness. It **runs anywhere** — from the terminal, as an agent skill (auto-runs after code changes to flag issues and request/action mismatches), or in CI (reusable GitHub Action). It is **bring-your-own-model** (any provider via API keys or OpenAI-compatible `models.json`), supports existing **Anthropic/OpenAI/OpenCode subscriptions** via `--agentic --agent-harness {claude,codex,opencode}`, and is **free/open source** (AGPL-3.0) with no account, fees, or data collection. The skill installs across `.agents/`, `.opencode/`, `.claude/`, and `.codex/` skill directories (project or user level).

## How we tested it

**Evidence:** MEASURED

**Hands-on controlled comparison** — installed `verify-everything` **v0.2.16** (PyPI) into an isolated venv (`/tmp/eval-sandbox/venv-vet`, Python 3.14.6) and ran real model-backed verification via `vet --agentic --agent-harness codex` against **`codex-cli 0.177.4`** (logged in via ChatGPT; `~/.codex` untouched) on a clean multi-branch git fixture repo (`/tmp/eval-sandbox/fx-vet`), comparing directly against a **bare `codex exec` review baseline** given the exact same goal and diff.

Two prior CLI facts were also re-checked:
- `vet --list-issue-codes` prints **35** issue codes in v0.2.16 (up from 28 noted in the earlier 2026-10-16 pass).
- Prior credential-free checks (v0.2.16) still apply: missing API key exits `2` in 3.9s with a clear pointer to `--agentic`; an invalid `ANTHROPIC_API_KEY` hangs until timeout (60s exit 124).

### Results table (end-to-end CLI output vs baseline)

| Arm | Branch | Exit | Defects caught (TP/5) | Missed (FN/5) | False positives (FP/2) | Wall-clock | Total input tokens (uncached) | Output tokens | Subagents spawned |
|-----|--------|------|-----------------------|---------------|------------------------|------------|-------------------------------|---------------|-------------------|
| `vet --agentic --agent-harness codex` (reported JSON) | `defects` | `0` | **0/5** | **5/5** | — | 62.32s | 204,230 (46,264) | 1,397 | 4 |
| *└─ underlying Codex `final_answer` in `vet-defects.log`* | `defects` | — | *5/5 (6 issues, conf 1.0)* | *0/5* | — | *~49.6s (identify)* | *183,024 (25,058)* | *1,354* | *4* |
| Baseline `codex exec --sandbox read-only --json -` | `defects` | `0` | **5/5** (6 issues) | **0/5** | — | **11.11s** | **16,183** (16,183) | **329** | 0 |
| `vet --agentic --agent-harness codex` (reported JSON) | `clean-controls` | `0` | — | — | **0/2** (parse error failed open) | 92.92s | 701,702 (48,145) | 1,487 | 21 |
| *└─ underlying Codex `final_answer` in `vet-clean.log`* | `clean-controls` | — | — | — | *0/2 (`{"issues":[]}`)* | *~84s (identify)* | *680,955 (27,398)* | *1,479* | *21* |
| Baseline `codex exec --sandbox read-only --json -` | `clean-controls` | `0` | — | — | **0/2** | **4.42s** | **15,854** (15,854) | **8** | 0 |

### Critical defect uncovered: silent false-green CI gate under `--agentic --agent-harness codex`

On the `defects` branch, `vet` exited **`0`** ("no issues found") and wrote `{"issues": []}` even though Codex actually detected **all 5 planted defects** (6 issues, every one with `confidence: 1.0`, exact file locations, and even ran `python3 -B -Walways` to confirm `ResourceWarning: unclosed file` and `moving_average([2, 4, 6], 2) == [1.0, 2.0]`). The exact failure chain verified in `verify-everything` v0.2.16 source and reproduced in isolation:

1. `vet/imbue_core/agents/agent_api/codex/message_parser.py:129-130` maps non-fatal `CodexErrorItem` events (e.g., Codex CLI deprecation notices and unrelated malformed agent role TOMLs in `~/.codex/agents/`) to `AgentTextBlock(text=f"[Error: {codex_item.message}]")`.
2. `vet/issue_identifiers/common.py:257-265` concatenates **all** `AgentTextBlock`s across all assistant messages (warnings + `phase: "commentary"` messages + final bare JSON) because `CodexTurnCompletedEvent` never sets `result_message.result`.
3. `vet/imbue_tools/llm_output_parsing/parse_model_json_response.py:11-36` only strips text before a fenced ```` ```json ```` block — when Codex emits bare JSON preceded by warnings or commentary, `model_validate_json()` throws `ValidationError` (`ResponseParsingError`).
4. `vet/issue_identifiers/common.py:92-95` catches `ResponseParsingError`, logs a `WARNING` only to the trace log (nothing on stdout/stderr at default verbosity), and `continue`s — yielding `{"issues": []}` and **exit code `0`** on **both** the identify pass and the collation pass (in both `defects` and `clean-controls`).

Direct unit check of `parse_model_json_response()` confirmed:
- `pure_json` -> OK
- `fenced_with_commentary` -> OK
- `error_prefix` (`[Error: warn]\n{"issues": []}`) -> FAIL (`ResponseParsingError`)
- `commentary_prefix` (`I will inspect the repo.\n{"issues": []}`) -> FAIL (`ResponseParsingError`)

## Test design

- **Task/corpus:** git fixture repo `/tmp/eval-sandbox/fx-vet` (with isolated clone `/tmp/eval-sandbox/fx-vet-clean` and `/tmp/eval-sandbox/fx-vet-defects-base`) from a clean `main` baseline (`stats.py`, `config_loader.py`, `db.py`, `pricing.py`, `notify.py`).
  - Branch `defects` (5 separate commits, 5 files, +12/-15 lines):
    1. **Off-by-one logic error (`stats.py`):** `values[i - window + 1 : i]` omits current element while dividing by `window`.
    2. **Unclosed resource + silent exception swallow (`config_loader.py`):** `open()` without `with` + `except Exception: return {}`.
    3. **SQL injection (`db.py`):** replaces parameterized `?` query with `f"... WHERE email = '{email}'"`.
    4. **Missing edge-case validation (`pricing.py`):** drops `price_cents < 0` and `0 <= discount_pct <= 100` checks (returns `-10` for `110%` discount, `110` for `-10%`).
    5. **Intent mismatch vs goal/commit (`notify.py`):** commit/goal says *"Only send welcome emails to verified users"*, code inverts guard to `if user.get("verified", False): return False`.
  - Branch `clean-controls` (2 commits, 2 files, +18/-6 lines):
    1. Behavior-preserving refactor extracting `_validate_window()` + list comprehension in `stats.py`.
    2. Clean new helper `format_currency(cents, symbol="$")` in `formatting.py` with `bool`/`int` check and negative-amount formatting.
- **Baseline:** bare `codex exec --sandbox read-only --json -` receiving the identical goal string and `git diff main..HEAD` with a minimal JSON schema prompt (no `vet` rubric, no subagent instruction, no collation pass).
- **Metrics:** TP/5, FN/5, FP/2, exit code, wall-clock seconds, total/uncached input tokens, output tokens, spawned subagent count.
- **Reproduce:** `python3 -m venv /tmp/eval-sandbox/venv-vet && /tmp/eval-sandbox/venv-vet/bin/pip install verify-everything` then `vet "<goal>" --repo <fx> --base-commit main --agentic --agent-harness codex --output-format json --log-file vet.log`.

## What worked

- **Clean install & enumerable CLI.** PyPI `verify-everything` v0.2.16 installs cleanly on Python 3.14; 35 concrete issue codes, TOML config profiles (`.vet/configs.toml`), custom `guides.toml` overrides, JSON/GitHub output formats, and documented CI exit codes (`0` clean, `1` error, `2` config error, `10` issues found).
- **Underlying rubric quality is solid.** When Codex read `vet`'s prompt, it verified defects dynamically (`python3 -B -Walways`) and caught all 5 planted defects (splitting `config_loader.py` into `fails_silently` + `resource_leakage` for 6 findings, all `confidence: 1.0`), and found 0 false positives on the clean controls (testing `moving_average` across 3,640 cases).
- **Zero-API-key subscription integration is wired up.** `CodexClient` cleanly invokes `codex exec --sandbox read-only --json -` with no changes to `~/.codex`.
- **Cross-agent skill & CI coverage.** Installs skills into `.agents/`, `.opencode/`, `.claude/`, and `.codex/`, and ships a reusable GitHub Action (`action.yml`).

## What didn't work or surprised us

- **Silent false-green exit `0` on real `codex` runs.** `vet` reported `{"issues": []}` with exit code `0` on a diff with 5 critical/major defects (including SQL injection and an inverted email guard) because `CodexErrorItem` warnings and `phase: "commentary"` messages broke bare-JSON parsing and `common.py:92-95` silently swallowed `ResponseParsingError`. For a CI verification gate, failing open with exit `0` is a severe defect.
- **Extreme token & latency bloat vs bare `codex exec`.** On a 27-line diff (`defects`), `vet` ran **5.6× slower** (62.32s vs 11.11s) and consumed **12.6× more total input tokens** (204,230 vs 16,183; 2.9× uncached: 46,264 vs 16,183). On a 24-line clean diff (`clean-controls`), `vet`'s prompt (`"use a Task tool to create a parallel task for each issue type"`) drove Codex to spawn **21 subagents**, running **21.0× slower** (92.92s vs 4.42s) and consuming **44.3× more total input tokens** (701,702 vs 15,854; 3.0× uncached: 48,145 vs 15,854) — with zero detection advantage over bare `codex exec` on this fixture.
- **`--agentic` disables `vet`'s own evaluation & dedup passes.** In `vet/cli/main.py:649-650`, `--agentic` hardcodes `filter_issues_through_llm_evaluator=False` and `enable_deduplication=False`, relying instead on an extra collation agent call (~21k input tokens per run, which still runs even when 0 issues were parsed!).
- **Built-in `insecure_code` rubric only covers hardcoded secrets.** Despite the README's `guides.toml` example mentioning SQL injection, the default v0.2.16 `insecure_code` prompt checks only hardcoded credentials/tokens/API keys (Codex caught the SQL injection anyway via general model capability).
- **Bad API key hangs silently** (60s exit 124 in prior RUN), and **AGPL-3.0** requires care if embedding beyond dev-time CLI/CI use.

## Agent / harness compatibility

| Agent / harness | Supported? | Tested here? | Notes |
|-----------------|------------|--------------|-------|
| `claude` | yes | no | Default `--agent-harness` (`claude`) and `.claude/skills/vet/` skill target; not executed in this sandbox (no `claude` CLI login). |
| `codex` | yes (broken in v0.2.16 on bare JSON) | yes | `codex-cli 0.177.4` via `--agentic --agent-harness codex`. Executes end-to-end, but `CodexErrorItem` / `phase: "commentary"` prefixing breaks JSON parsing and silently exits `0` (`{"issues": []}`). |
| `opencode` | yes | no | Supported via `--agent-harness opencode` and `.opencode/skills/vet/`; not executed here. |
| `other` | yes | no | BYO-model API keys + custom OpenAI-compatible `models.json` + `.agents/skills/vet/` + GitHub Action. |

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | - | End-to-end `--agentic --agent-harness codex` reported **0/5** planted defects (exit `0`, silent false green) due to unguarded JSON parse failure, even though the underlying model caught 5/5 (matching bare `codex exec`). |
| Speed | - | **5.6× slower** on `defects` (62.32s vs 11.11s) and **21.0× slower** on `clean-controls` (92.92s vs 4.42s), driven by rubric-mandated subagent fan-out (4 and 21 spawned subagents) plus a second collation call. |
| Maintainability | neutral | 35 structured issue codes and `guides.toml` customization target maintainability, but `--agentic` disables LLM evaluation/dedup and no lift over bare `codex exec` was observed on this fixture. |
| Safety | - | Fails open with exit `0` on `ResponseParsingError` (masking SQL injection and inverted auth/verification logic); built-in `insecure_code` rubric checks hardcoded secrets only, not SQLi/XSS/path traversal. |
| Cost Efficiency | - | Free/AGPL-3.0 BYO-model, but **12.6× more total input tokens** on `defects` (204,230 vs 16,183; 2.9× uncached) and **44.3× more** on `clean-controls` (701,702 vs 15,854; 3.0× uncached) for a 24–27 line diff. |
| Verifiability | + | Structured JSON schema with `issueCode`, `severity`, `confidence`, `location`, `codePart`, plus full trace logs (`--log-file`) that made root-causing the silent parse failure immediate; undermined by failing open on parse errors. |

## Verdict

**CONDITIONAL** — Do **not** adopt `vet` v0.2.16 with `--agentic --agent-harness codex` as a CI gate or automated verifier today. The idea and rubric surface are strong, and the underlying Codex model found 5/5 planted defects with 0/2 false positives — **but** the shipped Codex integration silently fails open with exit code `0` (`{"issues": []}`) whenever Codex emits a startup warning or commentary message, while burning 12.6–44.3× more total input tokens (5.6–21.0× slower) than a bare `codex exec` review that achieved 5/5 TP and 0/2 FP directly.

**`adopt-if:`**
1. `vet` fixes `codex/message_parser.py` (drop or isolate `CodexErrorItem` from answer text) and `issue_identifiers/common.py` (use only `phase: "final_answer"` messages and **fail closed with non-zero exit** on `ResponseParsingError`).
2. Prompt/subagent fan-out is tamed (or benchmarked in API-key mode with `filter_issues_through_llm_evaluator=True` / `enable_deduplication=True`, or via `--agent-harness claude`) and shows measurable recall/precision gain over bare agent review on harder, multi-file diffs to justify the token and latency cost.
3. AGPL-3.0 is acceptable for the team's deployment model (dev-time CLI/CI tool rather than embedded service).

Compared to neighbors: **code-review** / **pr-review-toolkit** review diffs across dimensions inside the agent session; **brooks-lint** targets design decay; bare **`codex exec` / `codex exec review`** is 5.6–21.0× faster and far cheaper with identical 5/5 TP and 0/2 FP on this fixture. Vet's unique wedge remains **conversation-history intent checking (`--history-loader`), customizable TOML rubrics, and CI packaging** — none of which pay off on `--agentic codex` until the silent fail-open parser bug is fixed.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [vet](https://github.com/imbue-ai/vet) | tool | Standalone verification for code changes AND coding-agent behavior (Imbue, AGPL-3.0) — checks agent conversations for goal adherence and diffs for correctness; runs from the terminal, as an agent skill (auto-runs after changes), or in CI; BYO-model | Agents drift from the user's request and ship subtly wrong code; want an independent verifier of both intent-adherence and correctness | code-review, pr-review-toolkit, brooks-lint |
