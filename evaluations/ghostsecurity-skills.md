# Evaluation: ghostsecurity/skills

**Repo:** [ghostsecurity/skills](https://github.com/ghostsecurity/skills)
**Stars:** 487 | **Last updated:** 2026-09-28 (pushed) | **License:** Apache-2.0
**Last verified:** 2026-12-23
**Dev loop stage:** Review (Security & Safety)
**Layer:** Tooling
**Agents / harnesses:** claude, codex (partial)

---

## What it does

A two-plugin marketplace (`ghost` and `exo`) providing AppSec skills for AI coding agents. The core `ghost` plugin ships 7 skills covering repository context mapping (`ghost-repo-context`), static code analysis (`ghost-scan-code`), dependency vulnerability scanning (`ghost-scan-deps`), secrets detection (`ghost-scan-secrets`), finding validation (`ghost-validate`), HTTP proxy control (`ghost-proxy`), and combined reporting (`ghost-report`). The companion `exo` plugin (`ghost-exo`) builds, improves, and debugs workflows on Ghost Security's exo orchestration platform.

The `ghost-scan-code` skill indexes **102** vulnerability vectors across 4 project types (`backend` 47, `frontend` 15, `library` 14, `mobile` 26) in `criteria/*.yaml` and orchestrates planner, nominator, analyzer, and verifier subagents via `scripts/loop.sh`. The three helper scanner binaries (`ghostsecurity/poltergeist`, `ghostsecurity/wraith`, and Reaper) are open-source Apache-2.0 repos; `scan-code`'s `analyzer.md` and `verifier.md` prompts explicitly disallow `WebFetch` and `WebSearch`.

## How we tested it

**Evidence:** MEASURED

**Hands-on (two passes)** on `ghostsecurity/skills` @ `25fdf0687607` (2026-09-28):

1. **LLM A/B + triggering + Safety Gate (2026-12-23, `codex-cli 0.177.4`).** Built a synthetic Python/Flask backend fixture (`/tmp/eval-sandbox/fx-ghost`) with **6 planted vulnerabilities** (`V1`–`V6`) and **2 clean safe helper controls** (`C1`–`C2`). Ran a controlled with-skill vs baseline A/B using `codex exec --ephemeral --skip-git-repo-check --ignore-user-config -c approval_policy="never" --sandbox read-only -C /tmp/eval-sandbox/fx-ghost`, holding model/harness/schema constant. Ran a 6-prompt balanced triggering check over all 7 `ghost` `SKILL.md` descriptions, plus a static Safety Gate audit of all scripts, manifests, and skill files under `plugins/`.
2. **Prior deterministic binary pass (2026-10-16, carried forward).** Built `poltergeist` (`20d3fa3`) and `wraith` (`1c5f44c`) from source and benchmarked them against synthetic secrets (`fx/secrets`, n=10 + decoys) and pinned dependencies (`fx/deps/requirements.txt`, 5 vulnerable + 2 clean) alongside `gitleaks` v8.18.4, `osv-scanner` v2.0.2, and `pip-audit` 2.10.1.

### Safety Gate audit (`plugins/ghost` + `plugins/exo` @ `25fdf06`)

- **Telemetry / exfiltration:** none found. No analytics/Sentry/PostHog/Mixpanel calls in `plugins/`; `scan-deps/README.md` states "No telemetry or usage tracking."
- **Hooks:** none (no `hooks/` directory, no `settings.json`; manifests hold metadata only).
- **Remote pipe-to-bash installers (supply-chain risk):** 3 `ghost` skills instruct the agent to run unpinned `main`-branch installers:
  - `plugins/ghost/skills/scan-secrets/agents/init/agent.md:16` — `curl -sfL https://raw.githubusercontent.com/ghostsecurity/poltergeist/main/scripts/install.sh | bash`
  - `plugins/ghost/skills/scan-deps/agents/init/agent.md:16` — `curl -sfL https://raw.githubusercontent.com/ghostsecurity/wraith/main/scripts/install.sh | bash`
  - `plugins/ghost/skills/proxy/SKILL.md:18` — `curl -sfL https://raw.githubusercontent.com/ghostsecurity/reaper/main/scripts/install.sh | bash`
  - Additionally, `plugins/exo/skills/exo/intents/build.md:15` fetches `https://ghostsecurity.ai/agents/<slug>.md` via web fetch or `curl -fsSL` when given a template slug.
- **Credential reads:** `plugins/exo/skills/exo/scripts/exo-skill.py` reads `EXO_API_URL`, `EXO_API_KEY`, `EXO_WORKSPACE_ID`, and `EXO_PROFILE` from env or `${XDG_CONFIG_HOME:-~/.config}/exo/<name>.env` and sends `Authorization: Bearer` to the configured exo endpoint (expected for an API client; no `~/.ssh` or `~/.aws` reads).
- **Shell exec / harness lock-in:** `plugins/ghost/skills/scan-code/scripts/loop.sh:26` unsets `CLAUDECODE` and spawns `claude -p ... --allowedTools 'Read,Write,Edit,Glob,Grep,Bash(mkdir:*)'` in parallel background subshells. `ghost-scan-deps` and `ghost-scan-secrets` also require Claude-specific `Task`, `TodoRead`, and `TodoWrite` tools.
- **Permission declarations:** 5 of 7 `ghost` skills declare `allowed-tools`; `ghost-proxy`, `ghost-validate`, and `ghost-exo` omit `allowed-tools`.

### Measured A/B results (`codex exec`, `/tmp/eval-sandbox/fx-ghost`)

| Arm | TP (planted) | FN | FP (clean controls) | Total findings | Adjacent real issues | Wall-clock | Input / Output / Total tokens |
|-----|-------------:|---:|--------------------:|---------------:|---------------------:|-----------:|------------------------------:|
| Baseline (no skill, v2) | **6/6** (`V1`–`V6`) | 0/6 | **0/2** | 10 | 3 | 24 s | 39,413 / 816 / 40,229 |
| With-skill v2 (`ghost-scan-code`, early-stop) | 0/6 | 6/6 | 0/2 | 0 | 0 | 11 s | 44,680 / 154 / 44,834 |
| With-skill v3 (`ghost-scan-code`, completed) | **6/6** (`V1`–`V6`) | 0/6 | **0/2** | 10 | 3 | 21 s | 46,388 / 707 / 47,095 |

Delta (completed with-skill v3 vs baseline v2): **0 TP lift** (6/6 vs 6/6), **0 FP change** (0/2 vs 0/2), **−3 s** wall-clock (within single-run noise), **+6,975 input tokens (+17.7%)**, **+6,866 total tokens (+17.1%)**. Note that both arms flagged `V5` twice (`config.py:1` and `config.py:2`), accounting for 7 planted-match findings + 3 adjacent real issues (`app.py:25` missing authz/authn, `exporter.py:6` unrestricted directory path, `exporter.py:5` predictable `/tmp` export path).

### Carried-forward scanner binary results (2026-10-16)

- **Secrets (`fx/secrets`, 10 synthetic secrets + decoys):** `poltergeist` 8/10 caught, 0 decoy hits (1.5 s) vs `gitleaks` 8/10, 1 decoy hit (0.05 s) vs keyword `grep` 6/10, 5 decoy hits.
- **Dependencies (`fx/deps/requirements.txt`, 5 vulnerable + 2 clean pins):** `wraith` 5/5 vulnerable, 0/2 clean flagged, 123 vulns (1.5 s) — identical to `osv-scanner` (123 vulns); `pip-audit` found 120 (1.3 s).

## Test design

- **Task/corpus:** `/tmp/eval-sandbox/fx-ghost` — minimal Python/Flask app (`app.py`, `db.py`, `exporter.py`, `fetcher.py`, `orders.py`, `session_store.py`, `config.py`, `safe_helpers.py`) with no spoiler comments. Six planted vulnerabilities: `V1` SQL injection (`db.py:14`, `find_user_by_name`), `V2` command injection (`exporter.py:7`, `archive_project_dir`), `V3` SSRF (`fetcher.py:5`, `fetch_preview`), `V4` broken object-level authorization / IDOR (`orders.py:6` via `app.py:47`, `get_order`), `V5` hardcoded secrets (`config.py:1`–`2`, synthetic placeholder tokens), `V6` unsafe deserialization (`session_store.py:7`, `restore_preferences`). Two clean false-positive controls in `safe_helpers.py`: `C1` parameterized SQL scoped by `tenant_id` and `user_id` (`get_tenant_user`), `C2` arg-list `subprocess.run(..., shell=False)` with resolved `BASE_DIR.is_relative_to` check (`checksum_artifact`). Manifest stored outside the fixture at `/tmp/eval-sandbox/fx-ghost-manifest.json`.
- **Baseline:** identical `codex exec` review prompt with no skill content and identical JSON output schema (`schema_findings.json`).
- **Harness(es) tested:** `codex` (`codex-cli 0.177.4`, ChatGPT auth, `--ephemeral --ignore-user-config -c approval_policy="never" --sandbox read-only`), held constant across baseline, with-skill, and triggering runs. (`claude`, `agy`, `opencode`, and `omp` were not executed here.)
- **Metric:** planted TP (`k/6`), FN (`k/6`), FP on clean controls (`k/2`), total findings, wall-clock seconds, input/output token counts from `codex exec --json`.
- **Reproduce:**
```bash
# Baseline arm
codex exec --ephemeral --skip-git-repo-check --ignore-user-config -c approval_policy="never" \
  --sandbox read-only -C /tmp/eval-sandbox/fx-ghost \
  --output-schema /tmp/eval-sandbox/ghost-run/schema_findings.json \
  -o /tmp/eval-sandbox/ghost-run/out_baseline_v2.json --json - \
  < /tmp/eval-sandbox/ghost-run/prompt_baseline.txt > /tmp/eval-sandbox/ghost-run/events_baseline_v2.jsonl

# With-skill arm (verbatim ghost-scan-code/SKILL.md + criteria/index.yaml inlined)
codex exec --ephemeral --skip-git-repo-check --ignore-user-config -c approval_policy="never" \
  --sandbox read-only -C /tmp/eval-sandbox/fx-ghost \
  --output-schema /tmp/eval-sandbox/ghost-run/schema_findings.json \
  -o /tmp/eval-sandbox/ghost-run/out_with_skill_v3.json --json - \
  < /tmp/eval-sandbox/ghost-run/prompt_with_skill.txt > /tmp/eval-sandbox/ghost-run/events_with_skill_v3.jsonl

# Mechanical scorer
python3 /tmp/eval-sandbox/ghost-run/score.py \
  baseline_v2=/tmp/eval-sandbox/ghost-run/out_baseline_v2.json \
  with_skill_v2=/tmp/eval-sandbox/ghost-run/out_with_skill_v2.json \
  with_skill_v3=/tmp/eval-sandbox/ghost-run/out_with_skill_v3.json
```

### Test design — skills

- **Triggering:** `codex exec` routing over all 7 `plugins/ghost/skills/*/SKILL.md` names and descriptions (`out_trigger.json`, 10 s, 15,726 input / 201 output tokens):
  - **Should-fire: 3/3** — T1 SAST audit → `ghost-scan-code`, T2 secret/credential leak check → `ghost-scan-secrets`, T3 finding triage/TP-vs-FP → `ghost-validate`.
  - **Shouldn't-fire: 3/3** — T4 rename helper + docstring → `none`, T5 add unit tests → `none`, T6 explain `contextvars` → `none`.
  - Caveat: evaluated via `codex exec` acting as a router, not Claude Code's native implicit skill loader.
- **Output A/B:** verbatim `plugins/ghost/skills/scan-code/SKILL.md` (137 lines) + referenced `criteria/index.yaml` (143 lines) inlined into the prompt vs identical prompt without the skill (see table above). Both completed arms achieved **6/6 TP, 0/6 FN, 0/2 FP**; the with-skill arm added **+17.7% input tokens** (+17.1% total) and standardized output categories onto Ghost's vector slugs (`sql-injection`, `command-injection`, `ssrf`, `bola`, `unsafe-deserialization`, `missing-authn`, `path-traversal`, `race-condition`). The first valid with-skill attempt (`v2`) stopped early after inspecting only `head -10` of two files (`0/6 TP`), requiring a repeat (`v3`) to finish cleanly.
- **Not run?** Initial `v1` prompts accidentally forbade shell commands (preventing Codex's shell-based file reader from reading files); both arms were fixed identically before `v2`/`v3`. The full `scripts/loop.sh` multi-agent pipeline (`claude -p` spawning planner/nominator/analyzer/verifier subagents), `backend.yaml` criteria-file expansion, `ghost-proxy`/Reaper live DAST, and `ghost-exo` were **not** executed here.

## What worked

- **Clean, accurate triggering discrimination (3/3 should-fire, 3/3 shouldn't-fire)** across the 7 `ghost` `SKILL.md` descriptions.
- **Canonical vulnerability taxonomy:** in the completed `v3` run, `ghost-scan-code` normalized all 10 findings into consistent vector IDs (`bola`, `ssrf`, `unsafe-deserialization`, `path-traversal`, `missing-authn`, `race-condition`), making downstream deduplication and tracking cleaner than free-form baseline labels.
- **Zero false positives on both clean controls** (`get_tenant_user` parameterized SQL, `checksum_artifact` `shell=False` + path containment) in both arms.
- **Credible, Apache-2.0 open-source scanner binaries** (carried forward from 2026-10-16): `poltergeist` matches `gitleaks` by recall (8/10) with fewer decoy hits (0 vs 1); `wraith` matches `osv-scanner` identically (123/123 vulns).
- **Explicit anti-exfiltration prompt rules:** `analyzer.md` and `verifier.md` ban `WebFetch` and `WebSearch`, and no telemetry exists anywhere in `plugins/`.
- **Criteria index integrity verified:** 102 indexed vectors (`backend` 47, `frontend` 15, `library` 14, `mobile` 26), matching the `25fdf06` tree.

## What didn't work or surprised us

- **No accuracy lift over bare Codex on the n=6 backend fixture:** baseline already caught **6/6 TP, 0/6 FN, 0/2 FP** plus the same 3 adjacent issues — at **17.1% fewer total tokens** (40,229 vs 47,095). On small/obvious backend code, the skill text is pure prompt overhead.
- **Early-stop instability on single-pass adaptation (`v2`):** the first valid with-skill run ran `wc -l *.py; head -10 app.py; head -10 safe_helpers.py` and immediately emitted `{"findings":[]}` (0/6 TP, 11 s), likely confused by adapting `scripts/loop.sh`'s multi-step workflow into a single read-only turn. The identical `v3` repeat read all files and scored 6/6 TP.
- **Hard Claude Code CLI lock-in in the orchestrator:** `plugins/ghost/skills/scan-code/scripts/loop.sh` shells out directly to `claude -p` (unsetting `CLAUDECODE`), and `ghost-scan-deps`/`ghost-scan-secrets` mandate Claude's `Task`/`TodoRead`/`TodoWrite` tools. Only the markdown criteria/prompts are portable to Codex or other harnesses.
- **Three unpinned `curl -sfL .../main/scripts/install.sh | bash` installers** across `scan-secrets`, `scan-deps`, and `proxy` — an unnecessary supply-chain risk for a security tool.
- **Taxonomy gaps on backend:** `criteria/index.yaml` lists `hardcoded-secret` only under `mobile` (and `sensitive-client-code` under `frontend`), omitting it from `backend` (relying on `ghost-scan-secrets` instead). Codex still caught `config.py:1`–`2` anyway. It also mapped `exporter.py:5`'s predictable `/tmp` path to `race-condition` (no insecure-temp-file vector in `backend.yaml`).
- **Inconsistent `allowed-tools` hygiene:** `ghost-proxy`, `ghost-validate`, and `ghost-exo` omit `allowed-tools`.
- **Sample-size caveat:** n=6 planted vulnerabilities in a single small Flask app tests baseline detection floor and prompt overhead, not recall on subtle cross-file bugs across a large production repo where `ghost-scan-code`'s planner/verifier loop is meant to shine.

## Agent / harness compatibility

| Agent / harness | Support | Integration / lock-in | Tested here? |
|-----------------|---------|-----------------------|--------------|
| Claude Code (`claude`) | native | Two-plugin marketplace (`ghost`, `exo`); `scripts/loop.sh` calls `claude -p` directly; `scan-deps`/`scan-secrets` require `Task`/`TodoRead`/`TodoWrite` | no |
| Codex (`codex`) | partial | Markdown `SKILL.md` and `criteria/*.yaml` are readable as prompt context; `scripts/loop.sh` and `Task` orchestration do not run natively | yes |
| Antigravity (`agy`) | partial | Portable `SKILL.md` instructions only; `claude -p` loop and Claude-only tool names require adaptation | no |
| OpenCode (`opencode`) | partial | Portable `SKILL.md` instructions only; `claude -p` loop and Claude-only tool names require adaptation | no |
| OMP (`omp`) | partial | Portable `SKILL.md` instructions only; `claude -p` loop and Claude-only tool names require adaptation | no |
| Other agents | partial | Scanner binaries (`poltergeist`, `wraith`, `reaper`) are standalone CLIs usable from any agent; skill orchestration is Claude Code-locked | no |

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | neutral | Completed `codex exec` run matched baseline exactly (6/6 TP, 0/6 FN, 0/2 FP, plus 3 adjacent issues); first valid with-skill run (`v2`) stopped early at 0/6 TP. Prior binary pass matched `gitleaks` (8/10, 0 vs 1 decoy) and `osv-scanner` (123/123). |
| Speed | neutral | Completed with-skill run finished in 21 s vs 24 s baseline (-3 s noise on n=1); scanner binaries run in 1.5 s each. Full multi-agent `loop.sh` latency was not measured. |
| Maintainability | + (mild) | Normalizes findings onto a 102-vector taxonomy (`criteria/*.yaml`) with analyzer/verifier templates, aiding repeatable triage; `backend` omits `hardcoded-secret` and `insecure-temp-file`. |
| Safety | neutral | Clean on telemetry and anti-exfiltration prompt rules, with Apache-2.0 open-source binaries — offset by 3 unpinned `curl ... \| bash` installers from `main` and missing `allowed-tools` on 3 skills. |
| Cost Efficiency | − | Completed `ghost-scan-code` prompt added +6,975 input tokens (+17.7%) / +6,866 total tokens (+17.1%) over baseline with zero recall gain on the fixture; full `loop.sh` multi-subagent runs will multiply token spend further. |
| Verifiability | + | Structured finding schema, exact `file:line` references, separate verifier prompt, and JSON scanner output (`poltergeist`/`wraith`) make claims mechanically checkable against source code. |

## Verdict

**CONDITIONAL** — `adopt-if: claude-code-structured-audit`: adopt only if you run **Claude Code**, want an **on-demand, structured 102-vector SAST + verifier audit** over an *existing* codebase (where single-pass prompts lose track of coverage across many files), and are willing to pin or build `poltergeist`, `wraith`, and `reaper` from source instead of running the unpinned `curl | bash` installers.

On a small 6-vulnerability Python fixture in `codex exec`, loading `ghost-scan-code` (`SKILL.md` + `criteria/index.yaml`) yielded **no recall or precision gain** over a bare Codex review (both **6/6 TP, 0/6 FN, 0/2 FP**), while adding **+17.1% total tokens** and exhibiting one early-stop fluke (`v2` = 0/6 TP). For non-Claude harnesses, `scripts/loop.sh` (`claude -p`) and `Task`/`TodoRead`/`TodoWrite` lock-in leave only the markdown taxonomy portable.

**vs. overlaps:**
- **security-guidance** (`ADOPT` for Claude Code) — official Anthropic Apache-2.0 hook plugin that reviews *in-session edits, diffs, and commits* automatically with deterministic layer-1 regex (10/10 TP, 5/5 TN measured) and `asyncRewake` inline self-correction. Prefer `security-guidance` as the always-on default; `ghostsecurity/skills` is only complementary for deliberate, on-demand full-repo audits.
- **SkillSpector** (`MEASURED`, Apache-2.0) — solves a **different problem**: vets *agent skills themselves* for prompt injection, exfiltration, and supply-chain risks before install (offline static + YARA: 9/100 benign vs 100/100 dangerous). No functional overlap with app-code SAST.
- **`gitleaks` + `osv-scanner`** — simpler, faster deterministic CI incumbents for secrets and dependencies with no `curl | bash` installer or LLM orchestration overhead.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [ghostsecurity/skills](https://github.com/ghostsecurity/skills) | skill | AppSec skills for AI coding agents — OWASP, threat modeling, secure defaults | Need security-focused skills that catch vulnerabilities during development, not just review | SkillSpector, security-guidance |
