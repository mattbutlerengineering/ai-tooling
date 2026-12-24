# Evaluation: google/elephant-goldfish-model

**Repo:** [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model)
**Stars:** 28,088 | **Last updated:** 2026-12-22 (pushed) | **License:** Apache-2.0
**Last verified:** 2026-12-23
**Dev loop stage:** Plan (also touches Review via `egm-drift-report` and `egm-lite`)
**Layer:** Tooling
**Agents / harnesses:** claude, codex, agy, opencode, omp, other

---

## What it does

Open-source plugin (`v0.2.0`, commit `b60338c`) from Google (disclaimer: *"not an officially supported Google product"*) implementing the **Elephant-Goldfish Model** for **specification/design-document authoring and adversarial fresh-context review**. **Elephant** holds conversation/project context and drafts the spec; **Goldfish** reviewers read only the document and explicit source references without prior conversation history to expose unstated assumptions and blind spots.

It ships **9 skills** (`skills/*/SKILL.md`, all marked `disable-model-invocation: true`), **10 agent personas** (`agents/*.md`, with Claude adapters under `.claude-plugin/agents/`), and **5 document standards** (`resources/document_standards/`):

- **Skills:** `/egm` (router), `egm-brainstorm`, `egm-draft`, `egm-review` (5-stage sequential Goldfish protocol: Stage 5 Initial Zoom Out -> Stage 6 Comprehension Test -> Stage 7 Critic Review -> Stage 8 Intermediate Zoom Out -> Stage 9 Implementation Readiness), `egm-review-loop`, `egm-resolve`, `egm-drift-report` (doc-vs-code drift check), `egm-bootstrap` (directory README generator), and `egm-lite` (5-step lightweight protocol for small refactors/bug fixes).
- **Personas:** `egm-zoom-out`, `egm-inventive-catalyst`, `egm-comprehension`, `egm-design`, `egm-structural`, `egm-style`, `egm-implementation-readiness`, `egm-codebase-details`, plus orchestrators `egm-synthesizer` and `egm-bootstrap-orchestrator`.
- **Standards:** `zoom-out-standard.md`, `feature-spec-standard.md`, `implementation-readiness-standard.md`, `heilmeier-standard.md`, and `re-implementation-standard.md`.
- **Formats:** Default `classic` mode (single-file Markdown under `docs/designs/`, zero external CLI). Optional `openspec` mode works in place on OpenSpec Change bundles when `@fission-ai/openspec` (`>= 1.2.0, < 2.0.0`) is installed.

**Install note:** Install the **complete plugin** (skill-only installers break runtime lookups into `agents/` and `resources/`). Local checkout command: `git clone https://github.com/google/elephant-goldfish-model`.

## Safety Gate audit

Static source audit of `plugin.json`, `.claude-plugin/`, `.codex-plugin/`, `.cursor-plugin/`, `.plugin/`, `.agents/`, `skills/`, `agents/`, `resources/`, `adapters/`, `scripts/`, `tools/`, and `docs/privacy.md` at commit `b60338c` (`v0.2.0`):

- **Credentials & telemetry:** Zero reads of `~/.ssh`, `~/.aws`, `~/.gnupg`, `~/.codex/auth`, or `~/.claude/.credentials`. Zero runtime analytics/telemetry clients (`posthog`, `sentry`, `mixpanel`, `amplitude`). Matches `docs/privacy.md`. Hits for `telemetry` in `skills/` and `agents/` refer strictly to *reviewing* whether a design doc covers observability/telemetry metrics.
- **Hooks & MCP servers:** **Zero** MCP servers declared and **zero** permission-approval hooks installed for Claude Code, Codex, or Antigravity. (No `*hook*` files in the repo.)
- **External CLI invocation (`openspec`):** Only invoked in optional OpenSpec Change mode from the parent session (checked outside repo root), explicitly setting `OPENSPEC_TELEMETRY=0`, `NO_COLOR=1`, and `CI=1`. `classic` mode and `egm-drift-report` never invoke `openspec`.
- **Experimental OpenCode V2 guard (`adapters/opencode/plugin/index.ts`):** Security-hardened rather than risky — strips injected `AGENTS.md` / synthetic instruction messages from reviewers, blocks reads of `*.env` / `*.env.*` (allowing `*.env.example`) and `AGENTS.md` (symlink-resolved via `realpathSync`), restricts reviewers to `read` + `glob` inside project + bundle roots, and fails closed on incomplete reads. `adapters/opencode/install.py` refuses to overwrite existing paths and uses `shutil.rmtree` only to clean up its own newly created directory on failure.
- **Release/packaging scripts (`scripts/pack_plugin.py`, `scripts/prepare_release.py`):** Local-only build scripts using `shutil.rmtree` strictly on output staging directories.
- **Dev-only eval harness (`tools/managed_agents_eval/`):** Excluded from runtime packages (per `docs/privacy.md` and `pack_plugin.py`). Uses `urllib`/`http.client` against GCP Managed Agents (`https://claude.googleapis.com` only, no `ANTHROPIC_API_KEY` support), checks `CLOUDSDK_AUTH_ACCESS_TOKEN_FILE` / `GOOGLE_OAUTH_ACCESS_TOKEN` / `gcloud` / GCE metadata server without logging tokens, enforces out-of-band ZDR attestation (`--zdr-verified`), and tears down remote resources in `finally`.
- **Config mutations:** None. Does not modify `~/.bashrc`, `~/.zshrc`, or global harness settings.

**Safety Gate result:** **PASS** (clean runtime plugin; zero credential exfiltration, zero telemetry, zero unrequested hooks or MCP servers).

## Overlap check

Checked against `CATALOG.md` and `COMPARISON.md` (no existing entry for `elephant-goldfish-model`; only the unrelated `hoist-the-elephant` session re-anchor skill matched "elephant"):

- **vs `code-review` / `pr-review-toolkit` (KEEP, MEASURED):** **Complementary, not duplicate.** Both target **code diffs / PRs** (bugs, tests, types, silent failures). EGM targets **pre-build design documents / specs** and doc-vs-code drift (`egm-drift-report`). Even EGM's README notes: *"An EGM review does not replace code review or tests."*
- **vs `agent-skills` (`addyosmani/agent-skills`, ADOPT, MEASURED):** **Partial overlap.** `agent-skills` includes `spec-driven-development` and `doubt-driven-development` (fresh-context adversarial review). EGM goes much deeper on multi-persona document review (8 distinct personas, 5 standards, mandatory paraphrase-first Stage 6, drift reports), while `agent-skills` covers the full 6-phase coding lifecycle including security hardening, testing, and shipping.
- **vs `GSD (Get Shit Done)` (KEEP, MEASURED) & `OpenSpec` (CONDITIONAL, MEASURED):** **Complementary.** GSD drives Discuss -> Plan -> Execute -> Verify -> Ship implementation loops; EGM explicitly *integrates* with OpenSpec Change bundles and focuses on rigorous multi-perspective spec scrutiny before implementation.
- **vs `mattpocock/skills` (ADOPT, MEASURED):** **Low overlap.** `mattpocock/skills` focuses on domain modeling (`CONTEXT.md` glossaries, ADRs) and grilling; EGM focuses on adversarial post-draft review of specs and implementation readiness.

## How we tested it

**Evidence:** MEASURED

**Hands-on** — ran the repository's offline unit test suites (`pytest` + `node --test`) plus a **MEASURED** `codex exec` (`codex-cli 0.177.4`, `--ephemeral --ignore-user-config --sandbox read-only`) evaluation: a 12-prompt triggering/routing test across all 9 skills plus a paired baseline vs EGM-rules design-review A/B on a throwaway repository (`/tmp/eval-sandbox/fx-egm`) with **8 planted design/readiness/codebase-fit defects**.

```text
pytest tests/unit          # -> 613 passed, 6 skipped (non-loopback)
node --test tests/unit/opencode_v2_dispatch.test.mjs  # -> 17 passed, 0 failed
codex exec (triggering)    # -> 12/12 exact routing (6/6 should-fire, 0/6 false positives)
codex exec (design review) # -> EGM 7.5/8 (94%), 4/4 protocol vs Baseline 5.5/8 (69%), 1/4 protocol
```

> **Scope disclosure:** The A/B test ran EGM's 4 core reviewer personas (`zoom_out.md`, `comprehension.md`, `design_critic.md`, `implementation_readiness.md`) and 3 standards (`zoom-out-standard.md`, `feature-spec-standard.md`, `implementation-readiness-standard.md`) verbatim in a **single read-only Codex pass**, not full multi-turn nested fresh-context subagent spawning. It therefore measures the uplift of EGM's **rubrics, standards, and paraphrase/citation protocol** — not multi-agent Goldfish context isolation (which EGM tracks separately, including host-instruction leak issue `#237`).

### Test design — skills

- **Triggering:** 12 balanced prompts (6 should-fire targeting `egm-review`, `egm-drift-report`, `egm-brainstorm`, `egm-draft`, `egm-lite`, and `egm-bootstrap`, plus 6 confusable near-misses: PR code-diff review, typo fix, git merge conflict, unit test authoring, Cloud Run deploy, local variable rename) routed against the exact YAML frontmatter (`name` + `description`) of all 9 skills using `codex exec --ephemeral --ignore-user-config --sandbox read-only --json`. Evaluated semantic routing ignoring `disable-model-invocation: true` (noted below as a native-host caveat).
- **Output A/B:** Throwaway git repo `/tmp/eval-sandbox/fx-egm` (`Makefile`, `src/signing.py`, `src/db.py`, `src/server.py`, `src/worker.py`, `tests/test_server.py`, `tests/test_worker.py`, and `docs/designs/webhook-retries.md`) containing 8 planted defects:
  1. `make check` omits `test-worker` (codebase-fit verification gap).
  2. Proposes new `src/hmac_util.py` despite existing `src/signing.py::sign_payload()` + `src/worker.py::build_headers()`.
  3. Undefined project-specific terms (`"DPQ ledger"`, `"epoch pinning"`).
  4. Missing mandatory **Alternatives Considered** evaluation (`feature-spec-standard`).
  5. **Zero-Decision Rule** violation: `"pick an appropriate dead-letter storage format and schema"`.
  6. Unspecified duplicate `event_id` edge cases (conflicting payloads, invalid signatures, timestamps).
  7. Premature optimization / YAGNI: 3-node Redis Streams cluster + Redlock for ~50 events/day.
  8. Non-nullable `tenant_key TEXT NOT NULL` column with no migration, backfill, or rollback plan.

### Measured results

**1. Offline repository tests (local sandbox):**
```bash
pytest tests/unit --ignore=tests/unit/test_managed_agents_eval_client.py \
  --ignore=tests/unit/test_managed_agents_eval_runner.py
# 35 files, 619 collected -> 613 passed, 6 skipped (optional openspec/copilot/cursor probes), 0 failed

node --test tests/unit/opencode_v2_dispatch.test.mjs
# 17 passed, 0 failed (38ms)
```
*(In the full `pytest tests/unit` run, 9 tests in `test_managed_agents_eval_client.py` and `test_managed_agents_eval_runner.py` failed solely due to sandbox loopback socket restriction: `<urlopen error [Errno 1] Operation not permitted>` against `127.0.0.1`.)*

**2. Triggering test (`codex exec`, 10s, 15,962 in [9,472 cached] / 279 out = 16,241 total tokens):**
- **Routing accuracy:** **12/12 (100%)** — **6/6** should-fire recall (`egm-review`, `egm-drift-report`, `egm-brainstorm`, `egm-draft`, `egm-lite`, `egm-bootstrap`) and **0/6** false positives (PR code-diff review, typo fix, merge conflict, unit test authoring, Cloud Run deploy, and variable rename all routed to `NONE`).
- **Native-host caveat:** All 9 skills ship `disable-model-invocation: true`, so in Claude Code / Antigravity / Codex they require explicit slash/picker invocation rather than automatic discovery.

**3. Output A/B — Design Document & Codebase-Fit Review:**

| Metric | Arm A: Baseline (no EGM rules) | Arm B: With EGM rules (single pass) | Delta |
|---|---|---|---|
| Wall-clock | 28s | 51s | +23s (+82%) |
| Input tokens (cached) | 46,323 (39,449) | 64,173 (50,932) | +17,850 (+39%) |
| Output tokens | 869 | 2,101 | +1,232 (+142%) |
| Total tokens | 47,192 | 66,274 | +19,082 (+40%) |
| Findings emitted | 6 (3 Blocker, 3 High) | 12 (5 Blocker, 6 Major, 1 Nit) | +6 findings |
| Planted defect recall (1=full, 0.5=partial) | **5.5 / 8 (69%)** | **7.5 / 8 (94%)** | **+2.0 (+25 pp)** |
| Protocol compliance (4 checks) | **1 / 4 (25%)** | **4 / 4 (100%)** | **+3 (+75 pp)** |
| Banned sycophancy words | 0 | 0 | 0 |

**Per-defect breakdown:**

| # | Planted defect | Arm A (Baseline) | Arm B (EGM rules) |
|---|---|---|---|
| 1 | `make check` omits `test-worker` | PASS (`Makefile:14`) | PASS (M5, `Makefile:4-14`) |
| 2 | Duplicated `src/signing.py` / `build_headers` | PASS (`src/signing.py:6-8`) | PASS (M3, cites all 3 files) |
| 3 | Undefined `DPQ ledger` / `epoch pinning` | PASS (Blocker) | PASS (B1, lines 9, 19-20) |
| 4 | Missing Alternatives Considered | **MISS** | **PASS** (B5, cites Alternatives Rule) |
| 5 | Zero-Decision Rule (`pick an appropriate dead-letter...`) | PARTIAL (did not flag delegated choice) | **PASS** (B3, quotes line 26 + Zero-Decision Rule) |
| 6 | Duplicate `event_id` edge cases (conflicting/invalid sig/ts) | PARTIAL (conflicting payloads only) | PARTIAL (conflicting payloads + dup response; omitted invalid-sig ordering) |
| 7 | YAGNI Redis Streams + Redlock for 50 events/day | PASS (High) | PASS (M1, computes ~864,000 polls/day) |
| 8 | `tenant_key NOT NULL` missing migration/backfill/rollback | PARTIAL (no rollback) | **PASS** (B2, includes rollback + ingestion + fixtures) |

**Protocol compliance breakdown (4 checks):**
- **Paraphrase-first (`What this proposes` + `How the existing system works, per this document`):** Arm A 0/1 vs Arm B **1/1**.
- **Checkable file + line/section citations on every Blocker/Major:** Arm A 0/1 (missing line refs on DPQ and Redis findings) vs Arm B **1/1** (11/11 Blocker+Major cited).
- **Explicit `unverified` labeling:** Arm A 0/1 vs Arm B **1/1** (explicitly flagged missing `README.md`/`context.md` alignment as `unverified`).
- **Zero banned sycophancy words:** Arm A 1/1 vs Arm B 1/1 (0 hits each).

Arm B also surfaced 3 extra substantive catches absent from Arm A: missing write allowlist / phased checkpoints (M6), oversimplified `"delivers pending rows once"` failure path (N1), and asking whether `tenant_key` is an identifier or credential (M4).

## What worked

- **Unusually disciplined, self-testing Google repo:** 613/613 non-loopback unit tests and 17/17 OpenCode V2 guard tests pass offline; explicit `docs/privacy.md`, honest `docs/harnesses.md` gap tracking, and zero runtime telemetry/MCP bloat.
- **Measurable rubric uplift even against a strong baseline:** Against a baseline that already caught 5.5/8 defects, EGM's standards closed the exact specification-quality gaps engineers miss (Alternatives Rule, Zero-Decision Rule, rollback planning, checkable citations, explicit `unverified` markers, and paraphrase-first verification), reaching **7.5/8 (94%)** and **4/4** protocol compliance.
- **Crisp skill descriptions:** 12/12 routing accuracy with 0/6 false positives on code-diff PR review, coding, testing, git, and deploy tasks.
- **Clean safety posture on experimental OpenCode V2 adapter:** The guard plugin actively enforces symlink-safe `.env` / `AGENTS.md` exclusion and complete-read verification.

## What didn't work or surprised us

- **Real token/latency multiplier:** Even in single-pass mode, EGM rules added **+40% total tokens** (66,274 vs 47,192), **+142% output tokens** (2,101 vs 869), and **+82% wall-clock** (51s vs 28s). Full multi-agent `/egm-review` spawns 6-8 separate subagents across 5 sequential stages, multiplying spend further.
- **Documented host-instruction leaks (`#237`):** EGM's own `docs/harnesses.md` warns that `fork_context: false` / `fork_turns: "none"` on Codex CLI and Antigravity CLI isolate parent *turns* but do **not** establish exclusion of project/user `AGENTS.md` or `GEMINI.md` files. Only Claude Code >= 2.1.271 exposes `omitClaudeMd: true`.
- **Fresh-context subagent gate & whole-plugin lock-in:** Reviews halt cleanly on hosts lacking fresh-context subagents (e.g., standalone Antigravity IDE is unsupported). Skill-only installers break lookups into `agents/` and `resources/`.
- **Manual invocation friction:** All 9 skills set `disable-model-invocation: true`, and Claude Code requires explicit `Read(...)` allow rules for the plugin cache folders.
- **Loopback test caveat:** Managed-agents eval tests fail inside no-loopback sandboxes and require `pyyaml` (not installed in default Python 3.14).

## Agent / harness compatibility

> Required for new evaluations ([ADR-0007](https://github.com/mattbutlerengineering/ai-tooling/blob/main/docs/adr/0007-multi-agent-harness-evaluations.md)); distinguishes what the tool *supports* from what we *actually tested*.

| Agent / harness | Support | Integration / lock-in | Tested here? |
|---|---|---|---|
| Claude Code (`claude`) | native | `.claude-plugin/plugin.json` + 10 read-only adapters (`omitClaudeMd: true` on >= 2.1.271); needs manual `Read(...)` rules | no |
| Codex (`codex`) | native | `.codex-plugin/plugin.json` + `.agents/plugins/marketplace.json`; general-purpose subagent fallback; `#237` instruction leak caveat | yes (`codex exec` 0.177.4, single-pass) |
| Antigravity (`agy`) | native | Root `plugin.json` + `agents/` default; direct dispatch only (no `egm-synthesizer` nesting); standalone IDE unsupported | no |
| OpenCode (`opencode`) | partial | Experimental V1/V2 Python installer + TS guard plugin (`adapters/opencode/`) | partial (17/17 guard unit tests) |
| OMP (`omp`) | partial | Claude-compatible fallback; `/skill:egm-*` commands; `#455` `skill://` traversal limit for plugin-root assets | no |
| Other agents | partial | ChatGPT/Cowork (verified gaps), Muse (1.4.14 fallback), ZCode (unverified report), Windsurf/Devin (experimental rules) | no |

## Quality signals affected

| Signal | Impact | Evidence |
|---|---|---|
| Correctness | + | Arm B raised planted spec/codebase-fit defect recall from 5.5/8 (69%) to 7.5/8 (94%) and added 3 substantive catches (write allowlist/phasing, exception path, `tenant_key` ambiguity). |
| Speed | - | +82% wall-clock (51s vs 28s) in single-pass mode; 5-stage sequential review with human gates adds meaningful pre-build latency. |
| Maintainability | + | `egm-drift-report` detects doc-vs-code drift, `egm-bootstrap` documents directory READMEs, and `zoom-out-standard` catches YAGNI and duplicated helpers (`src/signing.py`). |
| Safety | + | Clean Safety Gate pass (zero credential reads, zero telemetry, zero MCP/hooks); OpenCode V2 guard blocks `.env` and `AGENTS.md` reads with symlink checks. |
| Cost Efficiency | - | +40% total tokens (+142% output tokens) even in single-pass mode; full multi-agent 5-stage runs spawn 6-8 subagents. |
| Verifiability | + | 100% (4/4) protocol compliance (paraphrase-first, checkable file+line citations on all 11 Blocker/Major findings, explicit `unverified` markers); 613/613 offline unit tests + 17/17 Node guard tests pass. |

## Verdict

**CONDITIONAL**

**adopt-if:** you author non-trivial Markdown design specs (or OpenSpec Change bundles) before coding, run a host with fresh-context subagents (Claude Code >= 2.1.271 with `omitClaudeMd: true`, Codex CLI, or `agy` CLI), and accept higher token/latency spend on pre-build reviews in exchange for rigorous spec-quality gates.

EGM fills a genuinely distinct niche compared to PR diff reviewers (`code-review`, `pr-review-toolkit`): it passed our Safety Gate cleanly, passed 613/613 non-loopback unit tests and 17/17 OpenCode guard tests, scored **12/12** on semantic skill routing, and improved planted design-defect recall (**5.5/8 -> 7.5/8**, **+25 pp**) and protocol compliance (**1/4 -> 4/4**) over a strong baseline. Hold off if your work is mostly small changes already well covered by `agent-skills` (`spec-driven-development` / `doubt-driven-development`) + `code-review`, or if your host lacks fresh-context subagents.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|---|---|---|---|---|
| [elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) | plugin | Google's Apache-2.0 plugin (★28K) for drafting specs with context ("Elephant") and reviewing them with fresh-context read-only personas ("Goldfish") across 5 stages + drift reports | Authors and same-context agents miss unstated assumptions, YAGNI bloat, and doc-vs-code mismatches in design specs before implementation | agent-skills, OpenSpec, GSD, code-review, pr-review-toolkit |
