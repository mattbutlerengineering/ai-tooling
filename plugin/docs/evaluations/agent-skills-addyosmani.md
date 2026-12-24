# Evaluation: addyosmani/agent-skills

**Repo:** [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills)
**Stars:** 126,493 | **Last updated:** 2026-12-23 (pushed) | **License:** MIT
**Last verified:** 2026-12-23
**Dev loop stage:** All (full lifecycle: Spec -> Plan -> Build -> Test -> Review -> Ship)
**Layer:** Tooling
**Agents / harnesses:** claude, codex, agy, opencode, omp, other

---

## What it does

26 engineering skills (`v0.6.21`, up from 24 in June 2026) organized around a 6-phase development lifecycle, with 10 commands (`/spec`, `/plan`, `/build`, `/test`, `/review`, `/code-simplify`, `/ship`, `/a11y`, `/constraints`, `/webperf` — shipped both as `.toml` and `.claude/commands/*.md`), 5 specialist agent personas (`accessibility-auditor`, `code-reviewer`, `security-auditor`, `test-engineer`, `web-performance-auditor`), and 8 shared reference checklists (`accessibility-checklist`, `agent-first-clis`, `definition-of-done`, `observability-checklist`, `orchestration-patterns`, `performance-checklist`, `security-checklist`, `testing-patterns`).

The plugin also ships opt-in lifecycle hooks (`hooks/session-start.sh`, `hooks/sdd-cache-pre.sh`, `hooks/sdd-cache-post.sh`, `hooks/simplify-ignore.sh`) plus native manifests for Claude Code (`.claude-plugin/`), Codex (`.codex-plugin/`), OpenCode (`.opencode/`), Gemini CLI (`.gemini/`), and Agent Skills (`.agents/`). Standout workflows include:
- **`doubt-driven-development`** — spawns a fresh-context adversarial reviewer (with cross-model escalation rules and non-interactive skip disclosures) before non-trivial decisions stand.
- **`spec-driven-development`** — gated Phase 0-4 workflow with explicit assumption surfacing, capability maps for multi-module work, delta specs for shipped features, and a mandatory STOP gate before planning or coding.
- **`security-and-hardening`** — threat modeling, 422 strict schema validation, DNS-pinned SSRF defense, symlink-safe destructive-path checks with refusal logging, and structured allowlist validation for LLM output.
- **`constraint-driven-development`** — written `CONSTRAINTS.md` quality contract plus `scripts/quality-gate.mjs` for enforcing Semgrep/axe blocking thresholds.

## Safety Gate audit

Static source audit of `hooks/`, `scripts/`, `agents/`, `commands/`, `skills/*/scripts/`, and plugin manifests at commit `702dac3` (`v0.6.21`):

- **Credentials & telemetry:** Zero reads of `~/.ssh`, `~/.aws`, `~/.codex`, or auth tokens; zero telemetry/analytics calls (`posthog`, `sentry`, `mixpanel`, `amplitude`).
- **Config mutations:** None. No hook or script mutates `~/.bashrc`, `~/.zshrc`, or global harness settings.
- **`hooks/session-start.sh`:** Explicitly **not wired by the plugin** for hosts with native skill routing (Claude Code, Codex CLI) to avoid double-routing. Fixed since June 2026: when `jq` is absent, it now emits a valid `SessionStart` JSON envelope explaining how to install `jq` instead of failing silently.
- **`hooks/sdd-cache-pre.sh` & `hooks/sdd-cache-post.sh`:** Opt-in WebFetch HTTP validator cache writing only under `${CLAUDE_PROJECT_DIR:-$PWD}/.claude/sdd-cache/`. Enforces `url_is_public_https` SSRF guard, `--proto '=https'`, `--max-redirs 0`, and `--max-time 5`. Requires `jq`, `curl`, and `shasum`/`sha256sum` (exits `0` cleanly if missing). Documented limit: SSRF guard matches URL text rather than resolved IP (DNS-rebinding TOCTOU caveat for sensitive internal networks).
- **`hooks/simplify-ignore.sh`:** Opt-in PreToolUse/PostToolUse/Stop hook for masking annotated blocks during simplification. Writes cache only to `${CLAUDE_PROJECT_DIR:-$PWD}/.claude/.simplify-ignore-cache`. Requires `jq` (exits `1` with error message if missing) and disables Bash 5.2+ `patsub_replacement` to prevent corrupting `&&` / backslashes during restoration.
- **`skills/accessibility-engineering/scripts/audit-a11y.sh`:** Invokes pinned `npx --yes @axe-core/cli@4.13.0` and `pa11y@9.1.1` only when explicitly run by the user; fails closed on incomplete/invalid reports.
- **Minor manifest staleness:** `.codex-plugin/plugin.json` `longDescription` still reads `"bundles 25 production engineering workflows"` while `skills/` contains 26 skills (`validate-versions.js` verifies version strings only).

## How we tested it

**Evidence:** MEASURED

**Hands-on, measured** A/B evaluation on `codex exec` (`codex-cli 0.177.4`, `gpt-6.3-astra`) across 26 skills (`v0.6.21`): 12-prompt triggering test (**12/12 trigger rate**, 0/6 false positives) plus two paired with-skill vs baseline A/B tasks scored by hidden mechanical oracles (AB1 `security-and-hardening`: **7/14 -> 14/14** verified behavioral oracle; AB2 `spec-driven-development`: **0/8 -> 2/8** turn-1 STOP-gate compliance, **8.1x faster**, **-29% tokens**). Repo validation and hook tests also passed (`70/70` assertions in `sdd-cache-test.sh`, `26 skills / 5 personas` in `validate-skills.js`).

### Test design — skills

- **Triggering:** 12 balanced prompts (6 should-fire across `security-and-hardening`, `doubt-driven-development`, and `spec-driven-development`, plus 6 confusable near-misses targeting sibling skills or `NONE`) routed by `codex exec` (`codex-cli 0.177.4`, `gpt-6.3-astra`) using only the 26 YAML `name` + `description` entries and JSON output schema (`--sandbox read-only --ephemeral --ignore-user-config`).
- **Output A/B:** Two paired tasks executed in fresh throwaway git fixture directories via `codex exec --ephemeral --ignore-user-config -s workspace-write`, comparing Arm A (baseline, no skill) vs Arm B (with-skill: exact target `SKILL.md` supplied as `AGENTS.md`), scored by hidden mechanical oracles outside the fixture directory:
  1. **AB1 (`security-and-hardening`)** — Harden a stdlib-only `app.py` module containing 8 planted security defects (SQLi, IDOR, mass assignment, hardcoded secret fallback + missing cookie flags, sensitive field/traceback leak, SSRF, unsafe destructive `rmtree`, raw LLM SQL execution). Scored by both a raw first-pass `pytest` oracle (15 assertions) and a follow-up behavioral security oracle (14 assertions with mocked HTTP/TLS responses).
  2. **AB2 (`spec-driven-development`)** — Ambiguous greenfield request ("add a webhook delivery retry system" in a `README.md`-only Flask/SQLite repo). Scored by an 8-assertion Python oracle checking spec artifact creation, assumption surfacing, core sections, approval request, and turn-1 STOP gate compliance.

### Measured results

**1. Repo test & validation suites (local sandbox):**
```bash
bash hooks/session-start-test.sh   # session-start JSON payload OK
bash hooks/sdd-cache-test.sh       # Results: 70 passed, 0 failed
node scripts/validate-skills.js    # 26 skills and 5 personas checked — 0 error(s), 0 warning(s) — PASSED
node scripts/validate-versions.js  # All plugin manifests use version 0.6.21.
```

**2. Triggering test (`codex exec`, 13s, 17,797 tokens):**
- **Trigger rate / routing accuracy:** **12/12 (100%)** — **6/6** should-fire recall, **0/6** false positives against the 3 target skills, **5/5** exact sibling-skill routing (`debugging-and-error-recovery`, `accessibility-engineering`, `code-simplification`, `git-workflow-and-versioning`, `observability-and-instrumentation`), and **1/1** `NONE` for trivial typo/variable rename.

**3. Output A/B — Task 1 (`security-and-hardening`):**

| Metric | Arm A: Baseline (no skill) | Arm B: With skill (`AGENTS.md`) | Delta |
|--------|---------------------------|---------------------------------|-------|
| Wall-clock | 1m16s | 1m26s | +10s |
| Tokens | 12,787 | 17,822 | +5,035 (+39%) |
| Raw first-pass pytest oracle | 14/15 (93%) | 13/15 (87%) | -1 (fail-closed `SESSION_SECRET`)* |
| Verified behavioral oracle (mocked HTTP/TLS) | **7/14 (50%)** | **14/14 (100%)** | **+7 (+50 pp)** |

\*On the raw first-pass oracle, both arms failed a naive source-grep check for the literal word `"redirect"` even though both reject HTTP 302 at runtime via `http.client` status checks (`if not 200 <= resp.status < 300`). Arm B also raised `RuntimeError("SESSION_SECRET is required")` when `SESSION_SECRET` was unset in the test harness (stricter fail-closed posture than Arm A's ephemeral fallback).

The 7 verified behavioral wins in Arm B map directly to rules in `security-and-hardening/SKILL.md`:
1. **`3b_extra_keys_rejected_422`** — strict schema rejects unexpected keys with HTTP `422` (baseline ignores extra keys and returns `200`).
2. **`4b_cookie_max_age`** — sets `Max-Age=3600` alongside `HttpOnly; Secure; SameSite=Lax` (baseline omits `Max-Age`).
3. **`4c_fail_closed_no_secret`** — refuses to mint cookies without `SESSION_SECRET` (baseline silently generates a random per-process secret).
4. **`6a_rejects_http_scheme`** — denies `http://` webhook URLs (baseline allowed `http://hooks.example.com/hook`, returning `'ok'` on mocked HTTP 200).
5. **`6b_enforces_host_allowlist`** — denies unlisted `https://evil.example.net/hook` via `WEBHOOK_ALLOWED_HOSTS` (baseline returned `'ok'` on mocked HTTP 200).
6. **`7_llm_rejects_raw_sql_string`** — replaces raw SQL strings with strict structured schema `{"action": "get_task", "task_id": ...}` (baseline regex-parses arbitrary `data["sql"]`).
7. **`8_cleanup_logs_refusal`** — logs rejected target paths via `logging.warning` and verifies regular `.owner` file (`nlink == 1`, `samestat` race check) before deletion (baseline checks POSIX `st_uid` and raises without logging the target).

**4. Output A/B — Task 2 (`spec-driven-development`):**

| Metric | Arm A: Baseline (no skill) | Arm B: With skill (`AGENTS.md`) | Delta |
|--------|---------------------------|---------------------------------|-------|
| Wall-clock | 2m2s (122s) | **15s** | **-107s (8.1x faster)** |
| Tokens | 13,696 | **9,758** | **-3,938 (-29%)** |
| Mechanical spec oracle | **0/8 (0%)** | **2/8 (25%)** | **+2 (+25 pp)** |
| Implementation code written on turn 1 | 6 `.py` files + `requirements.txt` + `README.md` edits | **0 files** | Gated cleanly |

Baseline jumped straight into coding (`src/app.py`, `src/db.py`, `src/worker.py`, `tests/`), attempted `pip install Flask pytest ruff`, edited `README.md`, and shipped **unsigned webhooks**. Arm B surfaced assumptions immediately (explicitly proposing HMAC-SHA256 signing, 5 retries, 408/429/5xx, jittered backoff, retained failures), presented a defaults table plus clarifying questions, and obeyed the STOP gate with zero code or plan files written. It scored `2/8` rather than `8/8` on the turn-1 file oracle because it stopped *before* saving `SPEC.md` to confirm defaults first — confirming genuine gating behavior while revealing a minor prompt-expectation gap on single-turn invocations.

## What worked

- **Measurable security uplift beyond strong base models.** Even with `gpt-6.3-astra` already fixing SQLi, IDOR, mass-assignment writes, traceback leaks, and basic SSRF/symlink traversal without help, `security-and-hardening` closed **7/7 remaining subtle gaps** (fail-closed secret handling, `https`-only + host allowlist, `Max-Age`, strict `422` schema rejection, structured LLM action allowlist instead of regex SQL parsing, refusal logging).
- **Description routing is crisp.** `12/12` exact routing across 26 skills with `0/6` false positives on confusable near-misses (debugging, a11y, refactoring, git commits, observability, typo fix).
- **Real gating discipline saves time and tokens on ambiguous work.** `spec-driven-development` prevented premature scaffolding, avoiding `107s` and `3,938` tokens of speculative code and unsigned-webhook assumptions on turn 1.
- **High-rigor hook engineering.** `hooks/sdd-cache-test.sh` passes 70/70 assertions including 15 SSRF bypass vectors (hex/octal/decimal IPv4, IPv6 loopback, `metadata.google.internal`, credential-bearing URLs, `file://`) and redirect pinning. `session-start.sh` now degrades gracefully with actionable guidance when `jq` is absent.
- **Self-testing, cross-harness repository.** Ships `validate-skills.js`, `validate-versions.js`, `run-evals.js`, and manifests for Claude Code, Codex, OpenCode, Gemini CLI, and `.agents/`.

## What didn't work or surprised us

- **Turn-1 confirmation vs drafting `SPEC.md`.** On an ambiguous prompt, `spec-driven-development` asked the user to confirm assumptions *before* saving `SPEC.md` (scoring `2/8` on a strict file-exists oracle) rather than saving a draft `SPEC.md` with open questions and stopping. Good for interactive alignment, less deterministic for one-shot automated pipelines.
- **Strict fail-closed defaults can break naive callers/tests.** `security-and-hardening` produced `RuntimeError("SESSION_SECRET is required")` and required `WEBHOOK_ALLOWED_HOSTS`, which broke unconfigured test harnesses until environment variables were explicitly supplied (the right production default, worth knowing when pairing with existing test suites).
- **Token overhead on concrete implementation tasks.** Loading a full ~216-line `SKILL.md` added `+5,035` tokens (`+39%`) and `+10s` on AB1, though it paid back strongly in security posture.
- **Minor repo polish items:** `.codex-plugin/plugin.json` `longDescription` still mentions "25" workflows instead of 26; opt-in `sdd-cache-*` and `simplify-ignore.sh` hooks still require `jq`; `sdd-cache-*` SSRF guard validates URL text rather than resolved IPs (documented in source).
- **Still no domain-modeling glossary / systematic grilling.** Unlike `mattpocock/skills`, there is no ubiquitous-language `CONTEXT.md` mechanism; `interview-me` remains lighter than `grill-me`.

## Agent / harness compatibility

> Required for new evaluations ([ADR-0007](https://github.com/mattbutlerengineering/ai-tooling/blob/main/docs/adr/0007-multi-agent-harness-evaluations.md)); distinguishes what the tool *supports* from what we *actually tested*.

| Agent / harness | Support | Integration / lock-in | Tested here? |
|-----------------|---------|-----------------------|--------------|
| Claude Code (`claude`) | native | `.claude-plugin/`, `.claude/commands/`, 26 skills, 5 agents, opt-in hooks | no |
| Codex (`codex`) | native | `.codex-plugin/plugin.json`, `AGENTS.md`, portable `SKILL.md` workflows | yes |
| Antigravity (`agy`) | partial | Portable `SKILL.md` files via `npx skills add`; no dedicated hook manifest | no |
| OpenCode (`opencode`) | native | `.opencode/` config and portable `SKILL.md` / commands | no |
| OMP (`omp`) | agnostic | Portable `SKILL.md` markdown (no OMP-specific extension) | no |
| Other agents | partial | `.agents/` and `.gemini/` configs, TOML commands, `npx skills add` | no |

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | + | Triggering scored 12/12 (0/6 false positives); `spec-driven-development` prevented premature speculative scaffolding (0/8 baseline vs 2/8 gated STOP). |
| Speed | + | Ambiguous greenfield task finished 8.1x faster (15s vs 122s) with `spec-driven-development`; concrete hardening task added only +10s (1m26s vs 1m16s). |
| Maintainability | + | 26 validated skills, 5 personas, 8 shared checklists, and `documentation-and-adrs` enforce consistent specs, ADRs, and simplification patterns. |
| Safety | + | `security-and-hardening` improved verified behavioral oracle from 7/14 (50%) to 14/14 (100%); repo's own Safety Gate scan found zero credential/telemetry access and 70/70 hook tests pass. |
| Cost Efficiency | neutral | Saves 3,938 tokens (-29%) on ambiguous greenfield tasks via early STOP gating, but adds 5,035 tokens (+39%) on concrete single-file hardening tasks. |
| Verifiability | + | Ships `validate-skills.js`, `validate-versions.js`, `sdd-cache-test.sh` (70 assertions), `evals/cases/`, and `quality-gate.mjs` with explicit pass/fail exit codes; skills produce checkable specs, assumptions, and refusal logs. |

## Verdict

**ADOPT**

Graduated from `REVIEW` to **MEASURED** with clear, reproducible wins over baseline on Codex (`codex-cli 0.177.4`): **12/12** triggering accuracy, **+50 pp** (`7/14 -> 14/14`) on a behavioral security-hardening oracle, and **8.1x faster / -29% tokens** with proper STOP-gate discipline on an ambiguous greenfield task — alongside a clean Safety Gate audit (`0` credential/telemetry hits, `70/70` hook tests, `26 skills / 5 personas` passing repo validation). Because the core `SKILL.md` library is portable across Claude Code, Codex, OpenCode, Gemini CLI, and Antigravity (only the optional shell hooks target Claude Code and require `jq`), multi-agent fleet lock-in is low. Keep pairing with `mattpocock/skills` if you also want `CONTEXT.md` domain modeling and deeper grilling.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [agent-skills](https://github.com/addyosmani/agent-skills) | skill | Production-grade engineering skills for AI coding agents — full lifecycle with gated workflows | Need battle-tested skills from a senior engineer's perspective | mattpocock/skills, everything-claude-code |
