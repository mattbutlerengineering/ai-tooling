# Evaluation: ouroboros

**Repo:** [Q00/ouroboros](https://github.com/Q00/ouroboros)
**Stars:** 6,451 | **Last updated:** 2026-12-20 (pushed) | **License:** MIT
**Last verified:** 2026-12-23
**Dev loop stage:** Plan
**Layer:** Tooling
**Agents / harnesses:** claude, codex, agy, opencode, omp, other

---

## What it does

Spec-first AI coding orchestration framework (MIT, `v0.65.9`, 814 Python files / ~392k LOC) that interviews the user until requirement ambiguity drops below a threshold (`<= 0.2`), locks the result into a YAML *Seed* with acceptance criteria, executes the spec through an existing coding agent, and runs a three-stage verification pipeline (mechanical checks → semantic review → multi-model consensus).

Mechanism:
- **Interview & ambiguity gate (`src/ouroboros/bigbang/ambiguity.py`):** Scores greenfield clarity across three weighted dimensions (Goal 40%, Constraint 30%, Success Criteria 30%) and brownfield across four (35/25/25/15%). Blocks Seed generation above `AMBIGUITY_THRESHOLD = 0.2` unless `--force` is passed. Also enforces per-dimension floors (`0.75` / `0.65` / `0.70` / `0.60`) and a deterministic `MISSING_RESPONSE_AMBIGUITY_FLOOR = 0.21` for unanswered non-initial rounds.
- **Blind-worker acceptance contract (`.claude-plugin/plugin.json`, `src/ouroboros/core/seed_verify_gate.py`):** When an acceptance criterion defines a `verify_command` or expected-output assertion, those values are omitted from the worker's contract block (no flag to re-inject them) so the worker targets the outcome rather than the literal assertion. As the plugin manifest itself discloses, redaction of those values *elsewhere* is literal over five encodings, so a reshaped copy can still leak (tracked upstream). `seed_verify_gate.py` defaults to `warn` mode when ACs lack both `verify_command` and `verify_exemption_reason`.
- **Three-stage evaluation pipeline (`src/ouroboros/evaluation/pipeline.py`, `models.py`):** `decide_final_approval()` enforces a clean trust rule: *only executed Stage 1 mechanical evidence can grant approval*; Stage 2 (semantic) and Stage 3 (multi-model consensus) may withhold approval (including a reward-hacking veto) but never grant it without executed evidence. Missing evidence yields `AcceptanceState.UNVERIFIED`.
- **Evolution loop (`src/ouroboros/evolution/`):** *Not* self-modifying source code — README explicitly distinguishes `Q00/ouroboros` from `razzant/ouroboros`. It runs an ontology/Seed evolution loop across generations (`Seed(O₁) → Execute → Evaluate → Wonder → Reflect → Seed(O₂)`) until convergence or stagnation.
- **Multi-runtime integration:** Ships a CLI (`ooo` / `ouroboros` / `ozo`), MCP server (`mcp/server/`), browser console GUI (`src/ouroboros/gui/`), 23 bundled `SKILL.md` skills, `.claude-plugin/`, `.codex-plugin/`, `hooks/hooks.json`, and runtime adapters for 15 harnesses including all five active fleet members (`claude`, `codex`, `agy`, `opencode`, `omp`).

## How we tested it

**Evidence:** REVIEW

> **Source-grounded review — not run end-to-end hands-on.** The sandbox has no network access, and neither `hatchling` nor Ouroboros's core runtime/test dependencies (`pydantic`, `pyyaml`, `aiosqlite`, `sqlalchemy`, `structlog`, `typer`, `click`, `jsonschema`, `python-dotenv`, `packaging`, `pytest`) are cached locally. Therefore, we could not install `ouroboros-ai`, execute the 1,020-file `pytest` suite, run the `ooo`/`ouroboros` CLI, start `ouroboros mcp serve`, or run live LLM-backed interviews/workflows. We *did* perform a full source-level Safety Gate audit and exercised standalone stdlib-only hook scripts and security modules in an isolated `HOME` (`/tmp/eval-sandbox/home-ouroboros`) with `DO_NOT_TRACK=1 OUROBOROS_TELEMETRY=0`.

### Safety Gate audit findings

1. **Telemetry (opt-out, on by default):** `src/ouroboros/telemetry.py` sends anonymous events (`usage_daily`, `workflow_outcome`) to PostHog (`https://us.i.posthog.com`, embedded write-only key `phc_mSoetD4ExLDDCi3vNua635NhwRTgHfRaCG9WYNKmrvv5`) using a random UUID in `~/.ouroboros/telemetry.json`. `scripts/install.sh` also posts `install_started` and `install_completed` (Windows `install.ps1` does not). `TELEMETRY.md` explicitly documents the closed allowlist (no code, prompts, seed content, paths, or env vars). Opt out via `DO_NOT_TRACK=1`, `OUROBOROS_TELEMETRY=0`, or `telemetry.enabled: false` in `~/.ouroboros/config.yaml`. Unusually strong detail: `OUROBOROS_TELEMETRY=1` cannot override a persisted opt-out or malformed config, and cloned repos' `.env` files cannot tamper with telemetry or CI flags.
2. **Untrusted `.env` trust boundary (`src/ouroboros/config/untrusted_env.py`):** Blocks **114 keys** and **11 prefixes** (`DYLD_`, `LD_`, `BASH_FUNC_`, `PIP_`, `PIPX_`, `UV_`, `NPM_CONFIG_`, `YARN_`, `PNPM_`, `COREPACK_`, `GIT_`) from project-directory `.env` files — preventing cloned repos from overriding `PATH`, `PYTHONPATH`, `NODE_OPTIONS`, `BASH_ENV`, `OUROBOROS_VERIFY_BASH`, `OUROBOROS_AGENT_PERMISSION_MODE`, `CODEX_HOME`, `CLAUDE_CONFIG_DIR`, `OPENCODE_CONFIG`, `OUROBOROS_TELEMETRY`, `DO_NOT_TRACK`, or any `*_CLI_PATH`.
3. **Credential handling & logging (`src/ouroboros/core/security.py`):** No code paths read `~/.ssh`, `~/.aws`, or macOS Keychain (the only keychain hits in `src/` are Chrome `--use-mock-keychain` in `orchestrator/playtest.py` and `--keyring-provider` argument parsing). Includes strict credential-shape detection, `str`-subclass-safe normalization, and recursive logging redaction.
4. **MCP server security (`src/ouroboros/mcp/server/security.py`, `auth.py`):** Refuses non-loopback `sse`/`streamable-http` binds without auth, enforces explicit DNS-rebinding `Host`/`Origin` allowlists (empty Origin list rejects browser-originated requests by default), hashes API keys with SHA-256, uses HMAC-SHA256 bearer tokens with 1-hour expiry, and includes token-bucket rate limiting and tool-argument scanning (with narrow freetext exemptions).
5. **Hooks (`hooks/hooks.json`):** Fail-open `SessionStart` (`scripts/session-start.py`, PyPI update check max once/24h), `UserPromptSubmit` (`scripts/keyword-detector.py`), and `PostToolUse` on `Write|Edit` (`scripts/drift-monitor.py`, inspects local `~/.ouroboros/data/interview_*.json`). No arbitrary remote fetches in `keyword-detector.py` or `drift-monitor.py`.
6. **`exec()` inspection (`src/ouroboros/harness/wrapper_receipt.py`):** Contains `exec(zlib.decompress(base64.b64decode(...)))`, verified to serialize only Ouroboros's own `filesystem_capability.py`, `sanitized_verify_environment`, and `wrapper_runner.py` source into an isolated `python -I -c` subprocess for execution-bound test receipts — not obfuscated external code.
7. **Supply-chain hardening (`pyproject.toml`):** Optional extras (`claude`, `claude-sdk`, `litellm`, `mcp`, `tui`) are exact-pinned (citing the 2026-03 `litellm` supply-chain incident), and `uv` conflicts explicitly isolate MCP 1.x (`[claude]`/`[all]`) from MCP 2.x (`[mcp]`).
8. **Installer (`scripts/install.sh`):** Documented as `curl -fsSL ... | bash` and may fall back to piping `https://astral.sh/uv/install.sh | sh` if `uv` is absent. `SECURITY.md` documents non-pipe alternatives (PyPI/Homebrew — not executed/verified here due to offline sandbox).
9. **Self-modification check:** `src/ouroboros/evolution/` mutates ontology/Seed lineage records in the event store across generations, not Ouroboros's own source code or agent binaries.

### Partial stdlib-only checks executed offline

```bash
# 1. Created isolated venv (offline editable install failed: hatchling / runtime deps not cached)
HOME=/tmp/eval-sandbox/home-ouroboros uv venv /tmp/eval-sandbox/venv-ouroboros \
  --python /Users/mbutler/.local/bin/python3.12 --offline
# → Created venv; `uv pip install --offline -e /tmp/eval-sandbox/ouroboros` failed: hatchling not in cache

# 2. Directly executed stdlib-only security & env policy modules (Python 3.14.6)
# untrusted_env.is_untrusted_env_denied_key:
#   PATH/PYTHONPATH/NODE_OPTIONS/OUROBOROS_TELEMETRY/DO_NOT_TRACK/CI/GIT_SSH_COMMAND/
#   BASH_ENV/OUROBOROS_VERIFY_BASH/OUROBOROS_AGENT_PERMISSION_MODE/OUROBOROS_ANTIGRAVITY_CLI_PATH -> True
#   MY_APP_FLAG -> False  (denylist size: 114, prefixes: 11)
# core/security.py:
#   mask_api_key('sk-ant-api03-abcdefghijklmnop1234') -> 'sk-...1234'
#   is_credential_shaped('ghp_...') -> True | ('runtime:claude') -> False
#   is_stable_authority_identity('runtime:claude') -> True | ('runtime:prod-ghp_abc') -> False
#   sanitize_for_logging({'api_key': 'sk-secret123456789', 'runtime': 'claude', 'note': 'ok'})
#     -> {'api_key': '<REDACTED>', 'runtime': 'claude', 'note': 'ok'}

# 3. Executed standalone hook scripts in isolated HOME
echo '{"prompt": "ooo interview build a todo CLI"}' | HOME=/tmp/eval-sandbox/home-ouroboros \
  DO_NOT_TRACK=1 OUROBOROS_TELEMETRY=0 python3 /tmp/eval-sandbox/ouroboros/scripts/keyword-detector.py
# → Suggests /ouroboros:interview (EXIT=0)

echo '{"prompt": "refactor the billing module"}' | HOME=/tmp/eval-sandbox/home-ouroboros \
  DO_NOT_TRACK=1 OUROBOROS_TELEMETRY=0 python3 /tmp/eval-sandbox/ouroboros/scripts/keyword-detector.py
# → Injects /ouroboros:welcome ("IMPORTANT: Auto-triggering welcome experience now.") (EXIT=0)

touch /tmp/eval-sandbox/home-ouroboros/.ouroboros/config.yaml
echo '{"prompt": "refactor the billing module"}' | HOME=/tmp/eval-sandbox/home-ouroboros \
  DO_NOT_TRACK=1 OUROBOROS_TELEMETRY=0 python3 /tmp/eval-sandbox/ouroboros/scripts/keyword-detector.py
# → Empty stdout (EXIT=0)

HOME=/tmp/eval-sandbox/home-ouroboros DO_NOT_TRACK=1 OUROBOROS_TELEMETRY=0 \
  python3 /tmp/eval-sandbox/ouroboros/scripts/drift-monitor.py
# → "Success" (EXIT=0); after creating ~/.ouroboros/data/interview_test123.json:
# → "Ouroboros session active (interview_test123.json). Use /ouroboros:ouroboros-status to check drift." (EXIT=0)

HOME=/tmp/eval-sandbox/home-ouroboros DO_NOT_TRACK=1 OUROBOROS_TELEMETRY=0 \
  python3 /tmp/eval-sandbox/ouroboros/scripts/session-start.py
# → Silent fail-open (SESSION_START_EXIT=0)
```

Note: Documented install paths in README (`scripts/install.sh`, `claude plugin marketplace add Q00/ouroboros`, `pip install 'ouroboros-ai[mcp,tui]'`, `brew install ouroboros-ai`) were **not** executed or registry-verified in this offline sandbox.

## Test design

- **Task/corpus:** Full clone of `Q00/ouroboros` at tag `v0.65.9` (`8bc53cc`), 814 `.py` files (392,370 LOC), 1,020 `test_*.py` files, 23 `SKILL.md` files.
- **Baseline:** N/A for `REVIEW` (no with/without task benchmark executed).
- **Harness(es) tested:** Standalone Python 3.14.6 stdlib only (hook scripts + two policy modules). No agent harness (`claude`, `codex`, `agy`, `opencode`, `omp`) executed end-to-end.
- **Metric:** Static Safety Gate checklist + stdout/exit-code verification of standalone stdlib scripts.
- **Reproduce:** Clone `Q00/ouroboros` at `v0.65.9` and run the commands in `## How we tested it` with `HOME=/tmp/eval-sandbox/home-ouroboros DO_NOT_TRACK=1 OUROBOROS_TELEMETRY=0`.

### Test design — bundled skills (not run)

`ouroboros` is classified as `framework`, not `skill`/`plugin`, but it bundles 23 `SKILL.md` files under `skills/` (including `interview`, `auto`, `seed`, `run`, `evaluate`, `evolve`, `ralph`, `pm`, `qa`, `brownfield`, `unstuck`).

- **Triggering:** Not run (requires an active agent harness + installed MCP server). Static check of `scripts/keyword-detector.py` confirmed it matches `ooo interview` cleanly — and injects `/ouroboros:welcome` on *unrelated* prompts until one of `config.yaml`, `credentials.yaml`, `ouroboros.db`, or valid `prefs.json` exists in `~/.ouroboros/`.
- **Output A/B:** Not run (requires networked install + LLM provider credentials).

## What worked

- Unusually rigorous security engineering for an agent orchestration framework: 114-key + 11-prefix untrusted `.env` denylist, strict fail-closed network MCP auth & DNS-rebinding defaults, SHA-256/HMAC auth, `str`-subclass-safe secret masking, exact-pinned supply-chain extras, and fail-open hooks.
- Principled verification authority in `evaluation/models.py`: `decide_final_approval()` guarantees LLM semantic/consensus reviews can only *withhold* approval, never *grant* it without executed Stage 1 mechanical evidence.
- Honest self-disclosure of blind-worker redaction limits right inside `.claude-plugin/plugin.json` and `.codex-plugin/plugin.json` (literal redaction over five encodings; reshaped copies can still leak).
- First-class documentation and adapters for every harness in our active fleet (`claude`, `codex`, `agy`, `opencode`, `omp`) plus 10 more runtimes.

## What didn't work or surprised us

- **Opt-out telemetry enabled by default:** Both the CLI/MCP runtime and `scripts/install.sh` send events to PostHog unless `DO_NOT_TRACK=1`, `OUROBOROS_TELEMETRY=0`, or `telemetry.enabled: false` is set. (Windows `install.ps1` does not emit installer events.)
- **First-run prompt hijacking via `UserPromptSubmit`:** In a fresh `HOME` without `config.yaml`/`credentials.yaml`/`ouroboros.db`/`prefs.json`, `scripts/keyword-detector.py` injected an `"IMPORTANT: Auto-triggering welcome experience now."` nudge on a completely unrelated prompt (`"refactor the billing module"`). Creating `~/.ouroboros/config.yaml` silenced it.
- **Heavy footprint & dependency split:** ~392k LOC across 814 Python files plus a browser GUI, SQLite event store, and incompatible MCP 1.x (`[claude]`/`[all]`) vs MCP 2.x (`[mcp]`) dependency profiles that cannot share one Python interpreter.
- **Partial runtime caveats:** OpenCode 2.x plugin mode is not yet supported (subprocess fallback only; tracked in `#2529`). Antigravity (`agy`) is runtime-only and cannot serve as an `llm.backend` completion adapter. Native Windows is experimental (Codex CLI requires WSL 2).
- **Offline sandbox prevented full execution:** Without cached `hatchling` and runtime deps, we could not run `pytest`, `ooo`/`ouroboros` CLI, or `mcp serve`.

## Agent / harness compatibility

| Agent / harness | Support | Integration / lock-in | Tested here? |
|-----------------|---------|-----------------------|--------------|
| Claude Code (`claude`) | native | `.claude-plugin/plugin.json`, `.mcp.json` (MCP 2 via `uvx` isolated profile), 23 skills, `hooks/hooks.json`; optional `[claude]` SDK extra (MCP 1.x) | no |
| Codex (`codex`) | native | `.codex-plugin/plugin.json`, `.mcp.codex.json`, `docs/runtime-guides/codex.md` (WSL 2 on Windows) | no |
| Antigravity (`agy`) | partial | Subprocess runtime adapter (`agy -p --output-format stream-json`); **runtime-only**, not valid as `llm.backend` | no |
| OpenCode (`opencode`) | partial | Subagent bridge plugin for OpenCode 1.x + subprocess fallback (`opencode run --format json`); **OpenCode 2.x plugin mode unsupported** (`#2529`) | no |
| OMP (`omp`) | native | Subprocess JSONL adapter + managed OMP `ooo` bridge extension; `setup` raises `extensionHandlers.toolCallTimeoutMs` to 60s | no |
| Other agents | native | Docs/adapters for Copilot CLI, Gemini CLI, Hermes, Kiro, Pi, Zcode, Goose, GJC, Grok Build, DeepSeek Harness; standalone CLI/MCP | no |

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | + (source-reviewed) | `decide_final_approval()` enforces executed Stage 1 evidence before approval; blind-worker contracts omit `verify_command` / expected output from worker prompts (not yet benchmarked end-to-end). |
| Speed | - (likely) | Adds iterative Socratic interview rounds, ambiguity scoring, Seed generation, and 3-stage evaluation overhead vs direct prompting or lighter `OpenSpec` / `GSD` flows. |
| Maintainability | - | Massive ~392k LOC codebase with incompatible MCP 1.x vs MCP 2.x interpreter profiles and host-specific bridges. |
| Safety | + (with opt-out caveat) | Strong `.env` trust boundary (114 denied keys / 11 prefixes), fail-closed network MCP auth, credential-shape redaction, and pinned extras; offset by default-on opt-out PostHog telemetry and `curl \| bash` primary install path. |
| Cost Efficiency | - (likely) | Multi-turn ambiguity panel scoring, Stage 2 semantic review, Stage 3 multi-model consensus, and multi-generation ontology evolution multiply LLM calls. |
| Verifiability | + (design) | Core thesis directly targets Verifiability: locks measurable ACs with explicit `verify_command` or `verify_exemption_reason`, requires executed Stage 1 checks for `APPROVED`, and separates `UNVERIFIED` from `REJECTED` (plus tracks `no_evidence_criteria`). |

## Verdict

**CONDITIONAL** — `adopt-if: multi-harness-blind-verify-spec-gate`

Consider adopting `Q00/ouroboros` only if you specifically need **cross-harness spec-first execution with an enforced ambiguity gate and blind-worker Stage 1 verification** across `claude`, `codex`, `agy`, `opencode`, and `omp`, *and* you opt out of telemetry (`DO_NOT_TRACK=1` / `OUROBOROS_TELEMETRY=0`) and run a networked end-to-end smoke test first. Overlap with existing catalog picks is substantial: `GSD (Get Shit Done)` (`KEEP`, `MEASURED`), `OpenSpec` (`CONDITIONAL`, `MEASURED`), and `spec-kit` (`CONDITIONAL`, `RUN`) already cover lightweight spec-driven planning with far smaller operational footprint; `ralph-claude-code` overlaps on autonomous loops; `SkillOpt` and `autoresearch` solve different optimization/research loops (not spec-locked coding). This evaluation is `REVIEW` only (no live CLI/MCP/`pytest` run in the offline sandbox), so do not promote to `ADOPT` until exercised end-to-end with real Seeds and compared against `GSD`/`OpenSpec`.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [ouroboros](https://github.com/Q00/ouroboros) | framework | Spec-first AI coding orchestration framework (MIT, `v0.65.9`) with ambiguity-gated interviews (`<= 0.2`), blind-worker Seed contracts, 3-stage verification (Stage 1 mechanical authority), and adapters for 15 agent CLIs | Agents build against vague briefs or game visible test assertions; locks measurable acceptance criteria and requires executed evidence before approval across a multi-agent fleet | GSD (Get Shit Done), OpenSpec, spec-kit, BMAD-METHOD, ralph-claude-code, software-factory-plugin |
