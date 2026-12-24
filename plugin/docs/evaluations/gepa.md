# Evaluation: gepa

**Repo:** [gepa-ai/gepa](https://github.com/gepa-ai/gepa)
**Stars:** 7,951 | **Last updated:** 2026-12-14 (pushed) | **License:** MIT
**Last verified:** 2026-12-23
**Dev loop stage:** Outer Loop (Reflect — offline optimization of prompts, configs, and agent skills)
**Layer:** Tooling
**Agents / harnesses:** agnostic (core Python library + portable Agent Skill; `autoresearch`, `meta_harness`, and `gskill` backends lock into `claude` CLI)

---

## What it does

Reflective evolutionary optimizer (`gepa` v0.1.4, MIT) that improves any scorable text parameter — prompts, configs, regexes, code, or agent skills/scaffolds — by reading execution traces (Actionable Side Information, ASI) with a reflection LLM, mutating candidates, and keeping a Pareto frontier gated on a validation split.

Mechanically, the repository ships four distinct surfaces:
1. **Zero-dependency core optimizer** (`gepa.optimize` / `GEPAEngine`, `dependencies = []` in `pyproject.toml`): implements Pareto-aware candidate selection, minibatch execution with trace capture, reflective mutation, system-aware merge, and held-out validation gating across pluggable `GEPAAdapter`s (built-in: `DefaultAdapter`, `ConfidenceAdapter`, `DSPy`, `Generic RAG`, `MCP`, `TerminalBench`, `AnyMaths`, `LangChain`).
2. **Universal `optimize_anything` API** (`gepa.optimize_anything` + `gepa.oa`): wraps single-task, multi-task, and generalization modes over a unified `EvalServer` (budget tracking + lazy `localhost` HTTP endpoint). Supports `engine="gepa"` (in-process reflection), `engine="best_of_n"` (baseline), plus two agentic subprocess engines (`autoresearch`, `meta_harness`) that spawn `claude --print`.
3. **Agent Skill & Claude Code marketplace plugin** (`.claude/skills/gepa-optimize-anything/`, `.claude-plugin/marketplace.json`): guides coding agents to author an evaluator and drive `optimize_anything`, with a `scripts/preflight.py` check.
4. **Optional `gepa.gskill` skill-learning harness** (`pip install "gepa[gskill]"`): Docker/SWE-smith pipeline that evolves coding-agent skills (`CLAUDE.md` / Claude Code skills, `mini_swe_agent`).

Note on install command: `pyproject.toml` declares `name="gepa"` (`version="0.1.4"`, `requires-python = ">=3.10, <3.16"`) and the README links to `https://pypi.org/project/gepa/`, but PyPI registry resolution was **not** verified from this offline sandbox.

## How we tested it

**Evidence:** RUN

Executed hands-on offline in an isolated clone (`/tmp/eval-sandbox/gepa`, commit `a1c0d03`), isolated `HOME` (`/tmp/eval-sandbox/home-gepa`), and isolated virtualenv (`/tmp/eval-sandbox/venv-gepa`, Python 3.14.6) using `PYTHONPATH=/tmp/eval-sandbox/gepa/src` (editable install skipped because `setuptools` is absent in the offline sandbox; core has `dependencies = []`). **No live LLM API calls were made**: both the unit-test suite and the two A/B optimization runs used deterministic mock callables, so optimization-loop *mechanics* were exercised and measured, while real LLM reflection *quality* (and every vendor benchmark claim in the README) was **not run** and remains **unverified**.

### 1. Offline unit tests & skill preflight

```bash
HOME=/tmp/eval-sandbox/home-gepa PYTHONPATH=/tmp/eval-sandbox/gepa/src \
  /opt/homebrew/bin/pytest -q -m "not llm_live and not extra" \
  /tmp/eval-sandbox/gepa/tests/test_optimize.py \
  /tmp/eval-sandbox/gepa/tests/test_acceptance_criterion.py \
  /tmp/eval-sandbox/gepa/tests/test_pareto_pruning.py \
  /tmp/eval-sandbox/gepa/tests/test_candidate_selector.py \
  /tmp/eval-sandbox/gepa/tests/test_optimize_anything_gepa_config.py \
  /tmp/eval-sandbox/gepa/tests/test_optimize_anything_eval_server.py \
  /tmp/eval-sandbox/gepa/tests/test_batch_sampler.py \
  /tmp/eval-sandbox/gepa/tests/test_evaluation_cache.py \
  /tmp/eval-sandbox/gepa/tests/test_result.py \
  /tmp/eval-sandbox/gepa/tests/test_state.py \
  /tmp/eval-sandbox/gepa/tests/test_import.py \
  /tmp/eval-sandbox/gepa/tests/test_code_execution.py \
  /tmp/eval-sandbox/gepa/tests/proposer/
```

Result (pytest on `/opt/homebrew/bin/python3.11`, 7.98 s): **185 passed, 10 failed, 1 skipped, 7 warnings, 4 subtests passed.** Every failure maps cleanly to the offline/core-only environment or a leaked global flag:
- **4 failures** in `test_optimize_anything_eval_server.py`: `PermissionError: [Errno 1] Operation not permitted` (sandbox blocks binding/connecting localhost sockets).
- **5 failures** (`test_evaluation_cache.py` × 4, `test_state.py::test_e2e_resume_run`): `ModuleNotFoundError: No module named 'datasets'` (optional `gepa[full]` extra).
- **1 failure** (`test_code_execution.py::test_subprocess_timeout_is_reported_as_failure`): `ModuleNotFoundError: No module named 'cloudpickle'` because an earlier test left module-level `_USE_CLOUDPICKLE = True` without `cloudpickle` installed.

`preflight.py` (run with Python 3.14.6 in `venv-gepa`, isolated `HOME`): exited `rc=1` as expected — `[OK] import gepa (?) + optimize_anything`, `[FAIL] LLM creds present for 'openai/gpt-5.1' — export OPENAI_API_KEY`.

### 2. Deterministic mock-reflector A/B runs (loop mechanics)

Both runs executed with `HOME=/tmp/eval-sandbox/home-gepa` and zero network access:

| Run | Task / Oracle | Seed (Baseline) | GEPA-Optimized | Budget (`max_metric_calls`) | Actual Metric Calls | Candidates Explored | Wall Clock |
|-----|---------------|-----------------|----------------|-----------------------------|---------------------|---------------------|------------|
| `gepa.optimize()` + `DefaultAdapter` | 4-rule JSON formatting (train 12 / val 8 / held-out test 12); deterministic weak `mock_task_lm` + ASI-reading `mock_reflector` | train **0/12**, val **0/8**, test **0/12** | train **12/12**, val **8/8**, test **12/12** | 80 | **84** (+4 overshoot) | 5 (`[0.0, 0.25, 0.5, 0.75, 1.0]`) | 5.3 ms |
| `optimize_anything(engine="gepa")` | Strict `YYYY-MM-DD` regex oracle (train 5 / val 4); deterministic 2-step `mock_reflector` | val **2/4** (`.*`) | val **4/4** (`\d{4}-\d{2}-\d{2}`) | 40 | **42** (+2 overshoot) | 3 (`[0.5, 0.75, 1.0]`) | 3.4 ms |

During the `gepa.optimize()` run, the acceptance gate correctly rejected a non-improving minibatch proposal (Iteration 3: `3.0` vs `3.0`) and skipped reflection when all minibatch examples scored `1.0` (Iteration 5). In `optimize_anything()`, Iteration 3 similarly rejected a tied proposal (`5.0` vs `5.0`).

## Test design

- **Task/corpus:** (1) 4-rule JSON output task (12 train, 8 val, 12 held-out test) driven via `DefaultAdapter` with a deterministic rule-obeying `mock_task_lm` and a rule-patching `mock_reflector` reading GEPA's reflection prompt; (2) strict `YYYY-MM-DD` regex task (5 train, 4 val) driven via `optimize_anything()`.
- **Baseline:** Unoptimized seed prompt (`"Answer the user request."`) and seed regex (`".*"`) scored against the exact same mechanical evaluators and splits.
- **Harness(es) tested:** Standalone Python CLI (`venv-gepa`, Python 3.14.6 for A/B; system `pytest` on Python 3.11.4 for unit tests). No coding-agent harness was executed.
- **Metric:** Exact pass count (`k/N`) on train/val/held-out test splits, `total_metric_calls` vs configured `max_metric_calls`, candidate count, wall-clock ms.
- **Reproduce:** Clone `gepa-ai/gepa` at `a1c0d03`, run the pytest command above and the two Python scripts with `PYTHONPATH=src` and custom callables for `task_lm`/`reflection_lm`. **Live LLM reflection was NOT tested** (no API keys configured).

## Safety Gate audit

Static audit of `src/gepa/` (excluding `.ipynb`), `.claude/`, and `.claude-plugin/`:

- **Telemetry / phone-home:** None found. Zero PostHog/Sentry/Mixpanel/Segment/analytics calls in `src/gepa/`. External network calls occur only when the user explicitly opts into `litellm` (`src/gepa/lm.py`), `wandb`/`mlflow` (`src/gepa/logging/experiment_tracker.py`), remote MCP/vector-store adapters, or browser rendering of `src/gepa/visualization.py:307` (loads `@viz-js/viz@3.11.0` from `cdn.jsdelivr.net`).
- **Credential reads:** `src/gepa/lm.py` forwards provider config to `litellm`. `.claude/skills/gepa-optimize-anything/scripts/preflight.py:34-46,72` checks existence (never prints values) of `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `AWS_BEARER_TOKEN_BEDROCK` / `AWS_ACCESS_KEY_ID` / `AWS_PROFILE`, and `GEPA_REFLECTION_LM`. `src/gepa/gskill/gskill/evaluate/claude_code.py:438` reads `ANTHROPIC_API_KEY` to forward into Docker. No reads of `~/.ssh` or `~/.aws` credentials files in core code.
- **Arbitrary code execution / sandboxing caveats (real findings):**
  - `src/gepa/utils/code_execution.py:22` claims `ExecutionMode.SUBPROCESS` is *"safe, for untrusted code"*, but line `473` runs `exec(_code, _context)` in an unsandboxed child `subprocess.Popen` with no OS jail, seccomp, Seatbelt, or resource limits, and passes arguments via `pickle.load` / `cloudpickle.load` (lines `439`, `538-541`). Do **not** feed untrusted LLM-generated code to it without your own container/jail.
  - `src/gepa/core/state.py:435,752` and `src/gepa/adapters/optimize_anything_adapter/optimize_anything_adapter.py:286,299` use `pickle` / `cloudpickle` for state and eval caching — standard unsafe-deserialization warning applies when loading external run artifacts.
  - `src/gepa/oa/engines/autoresearch.py` and `src/gepa/oa/engines/meta_harness.py` spawn `claude --print` with `src/gepa/oa/sandbox.py`: Linux uses `bwrap` + `--permission-mode bypassPermissions`; macOS falls back to Seatbelt JSON with `--permission-mode default` and `denyRead: ["~/"]` (forced to a `TMPDIR` `work_dir` to avoid the Seatbelt home-dir bug); `sandbox=False` runs `bypassPermissions` unsandboxed on either platform. Web tools are denied via `--disallowedTools=WebFetch,WebSearch`.
  - `src/gepa/gskill/gskill/evaluate/claude_code.py:533-540` runs `claude --print --dangerously-skip-permissions` inside Docker as non-root `claude_user` and interpolates `api_key` unescaped into a shell script (`printf '%s' '{api_key}' > /home/claude_user/.anthropic_key` — safe for typical keys, brittle if a key contains `'`).
  - `src/gepa/oa/eval_server.py:584` binds `ThreadingHTTPServer(("localhost", port), Handler)` lazily (only when external engines access `.url`/`.port`), and rejects `example_id`s outside the train+val pool (`lines 674-681, 706-713`).

## What worked

- **Genuinely zero-dependency core (`dependencies = []`).** Both `gepa.optimize()` and `gepa.optimize_anything()` import and execute cleanly on Python 3.14.6 with no `litellm`, `datasets`, `wandb`, or `mlflow` installed when you supply Python callables.
- **Optimization engine mechanics verified end-to-end.** 185/195 offline unit tests passed (all 10 failures are sandbox/optional-extra/test-isolation related). Both mock-reflector A/B runs progressed monotonically (`0/12 → 12/12` held-out test; `2/4 → 4/4` regex val), correctly rejected non-improving/tied proposals, and skipped reflection on perfect minibatches.
- **Clean held-out separation and ASI trace design.** `gepa.optimize()` and `optimize_anything(engine="gepa")` enforce separate `valset` selection, and `EvalServer` refuses to expose held-out test IDs over HTTP to agentic engines.
- **No hidden telemetry and strong ecosystem traction.** MIT license, active commits (pushed 2026-12-14), documented integrations across DSPy, MLflow, Opik, Pydantic AI, and Google ADK.
- **Portable core vs. opt-in agentic backends.** Default `gepa` engine is pure Python with no CLI lock-in; `autoresearch`/`meta_harness` thoughtfully add `bwrap` (Linux) and Seatbelt (macOS) jails plus `WebFetch`/`WebSearch` denial when spawning `claude`.

## What didn't work or surprised us

- **`max_metric_calls` is a soft cap, not a hard ceiling.** `gepa.optimize(max_metric_calls=80)` consumed **84** calls (+5%); `optimize_anything(max_metric_calls=40)` consumed **42** calls (+5%). Budget checks happen between iterations, so expensive rollouts can overshoot by a minibatch/eval cycle.
- **Misleading docstring on `code_execution.py`.** `ExecutionMode.SUBPROCESS` is documented as *"safe, for untrusted code"* (`src/gepa/utils/code_execution.py:22`), yet executes arbitrary `exec()` in a bare child process with `pickle` IPC and no OS sandbox.
- **Global mutable state bug (`_USE_CLOUDPICKLE`).** `set_use_cloudpickle(True)` mutates a module-level global in `src/gepa/utils/code_execution.py`; in a core-only install without `cloudpickle`, a prior test flipping it broke `test_subprocess_timeout_is_reported_as_failure` with `ModuleNotFoundError`.
- **Two agentic engines and `gskill` lock into `claude` CLI.** `autoresearch`, `meta_harness`, and `gskill` hardcode `claude --print` and cannot drive Codex, OpenCode, OMP, or Antigravity without custom adapters.
- **Valset isolation gap outside `engine="gepa"`.** As the shipped `SKILL.md` candidly discloses, `autoresearch` and `meta_harness` merge `valset` into the agent-visible pool rather than reserving it strictly for selection.
- **Live LLM reflection cost and quality are unverified here.** Like `SkillOpt`, real gains require an objectively scorable evaluator, a representative dataset, and non-trivial offline reflection + rollout token spend. The README's "90x cheaper" / "35x faster than RL" / "55% → 82% on Jinja" figures are vendor/paper claims not reproduced in this run.
- **Offline `preflight.py` prints `gepa (?)`** when running from `PYTHONPATH` without wheel metadata installed, and defaults reflection to `openai/gpt-5.1` (requiring `OPENAI_API_KEY` unless overridden).

## Agent / harness compatibility

| Agent / harness | Support | Integration / lock-in | Tested here? |
|-----------------|---------|-----------------------|--------------|
| Claude Code (`claude`) | native | Ships `.claude-plugin/marketplace.json` + `.claude/skills/gepa-optimize-anything/`; `autoresearch`, `meta_harness`, and `gskill` engines hardcode `claude --print` subprocesses | no (only `preflight.py` ran; `claude` CLI not invoked) |
| Codex (`codex`) | partial | Core Python library is harness-agnostic; repo ships `AGENTS.md` and `SKILL.md` (portable Agent Skill format), no native Codex engine for `autoresearch`/`meta_harness` | no |
| Antigravity (`agy`) | partial | Core Python library is harness-agnostic; `SKILL.md` can be read as a portable skill, no native `agy` backend in `gepa.oa` | no |
| OpenCode (`opencode`) | partial | Core Python library is harness-agnostic; portable `SKILL.md`, no native `opencode` backend in `gepa.oa` | no |
| OMP (`omp`) | partial | Core Python library is harness-agnostic; portable `SKILL.md`, no native `omp` backend in `gepa.oa` | no |
| Other agents | agnostic (core) / partial (skill) | Core `gepa.optimize()` and `optimize_anything(engine="gepa")` work from any agent/CLI via Python; built-in `MCP` adapter optimizes MCP tool descriptions | no (standalone Python CLI only) |

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | + | Verified engine mechanics (mock-reflector A/B: `0/12 → 12/12` held-out test, `2/4 → 4/4` regex val; 185/195 offline unit tests passed); held-out `valset` gate rejects ties and non-improvements (`engine="gepa"`). Live LLM reflection accuracy unverified. |
| Speed | neutral / - | Optimization engine overhead itself is negligible (3.4–5.3 ms mocked), but real runs require tens to hundreds of offline LLM rollouts + reflection calls before deployment; zero runtime overhead once the optimized artifact is deployed. |
| Maintainability | + | Zero-dependency core, clean `GEPAAdapter` protocol, active MIT maintenance (pushed 2026-12-14), and human-readable evolved text artifacts; watch the global `_USE_CLOUDPICKLE` flag and `autoresearch`/`meta_harness` `claude` CLI coupling. |
| Safety | neutral / caution | No telemetry or hidden exfiltration in `src/gepa/`; `autoresearch`/`meta_harness` apply `bwrap`/Seatbelt jails. However, `code_execution.py` mislabels bare `subprocess`+`exec()` as safe for untrusted code, state/cache rely on `pickle`/`cloudpickle`, and `gskill` interpolates `api_key` unescaped into a shell script inside Docker. |
| Cost Efficiency | + / - | Static deployed prompts/configs add zero inference overhead at runtime, and `engine="gepa"` targets 100–500 evals rather than RL's thousands (paper claim). However, `max_metric_calls` is a soft cap (overshot by +5% in both runs), and offline reflection tokens still require an upfront budget. |
| Verifiability | + | Every candidate acceptance is logged with per-example valset scores, Pareto front indices, full `candidates.jsonl`/`evals/*.json` traces, and a clean held-out split (`engine="gepa"`); human review can diff seed vs evolved text directly. |

## Verdict

**CONDITIONAL** — `adopt-if:` you have an objectively scorable **offline** text artifact (LLM-app prompt, MCP tool description, regex/config, or repeatedly invoked agent skill) with a train/val split and a budget for offline reflection tokens — and run untrusted candidate code only inside your own OS/container sandbox, not `gepa.utils.code_execution`.

Compared to catalog neighbors:
- **vs. [SkillOpt](skillopt.md) (`DEFER`, `REVIEW`)**: closest conceptual peer — both optimize text/skills against a held-out validation gate with zero runtime overhead. GEPA is more general (prompts, configs, code, MCP tool descriptions, `optimize_anything`, plus `gskill` for coding-agent skills), zero-dependency at the core, actively pushed (`2026-12-14`), and runs offline with custom callables. Still shares SkillOpt's core adoption gate: you must author a scored evaluator + dataset.
- **vs. [dspy](dspy.md) (`SKIP`, `SOURCE-ONLY`)**: `dspy` integrates GEPA as `dspy.GEPA`, and we previously skipped DSPy as an out-of-loop app framework. GEPA earns a `CONDITIONAL` (rather than `SKIP`) because it *does* have a concrete dev-loop bridge: the `gepa-optimize-anything` Agent Skill, `MCP` adapter, and `gskill` coding-agent skill optimizer.
- **vs. [textgrad](textgrad.md) (`SKIP`, `REVIEW`)**: GEPA effectively supersedes TextGrad in this niche — TextGrad has been unmaintained since 2025-07, while GEPA is actively maintained and replaces opaque scalar/gradient loops with Pareto selection over explicit execution traces.
- **vs. [promptfoo](promptfoo.md) (`CONDITIONAL`, `RUN`)**: complementary. Promptfoo *measures and CI-gates* prompts (assertions, regression exit codes); GEPA *searches and mutates* them using a metric/evaluator.
- **vs. [skill-creator](skill-creator.md) (`ADOPT`, `MEASURED`)**: complementary for skills. Use `skill-creator` for authoring, validation, packaging, and small trigger-eval loops; reach for GEPA only when you have an automated benchmark oracle big enough to justify evolutionary optimization.

Because `autoresearch`, `meta_harness`, and `gskill` lock into the `claude` CLI while core `gepa.optimize()` and `optimize_anything(engine="gepa")` are harness-agnostic Python, keep adoption scoped to the **core library** (or `claude`-only workflows if you intentionally use the subprocess engines).

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [gepa](https://github.com/gepa-ai/gepa) | framework | Reflective evolutionary optimizer (MIT, ★7.9K) with a zero-dep Python core and `optimize_anything` API that evolves prompts, configs, MCP descriptions, and agent skills against a scored evaluator and Pareto frontier | Hand-tuning prompts, configs, and skills is trial-and-error with no systematic search; want trace-driven optimization gated on a validation split (with offline reflection cost) | SkillOpt (skill optimization), dspy (integrates `dspy.GEPA`), textgrad (unmaintained peer), promptfoo (complementary: eval/gate vs optimize), skill-creator (practical skill authoring) |
