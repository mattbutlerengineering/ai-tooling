# Evaluation: spec-kitty

**Repo:** [open-kitty/spec-kitty](https://github.com/open-kitty/spec-kitty)
**Stars:** 1,795 | **Last updated:** 2026-12-23 (pushed) | **License:** MIT
**Last verified:** 2026-12-23
**Dev loop stage:** Plan (spans `spec -> plan -> tasks -> next -> review -> accept -> merge` + retrospective)
**Layer:** Process (with a heavy Python CLI Tooling spine)
**Agents / harnesses:** claude, codex, agy, opencode, other

---

## What it does

Open-source Python CLI (`spec-kitty-cli`, MIT, `4.0.0rc10` in `pyproject.toml`, commit `e112af46`; README documents `4.0.0rc9`) for repo-native, spec-driven development and governed multi-agent workflows:

```text
spec -> plan -> tasks -> next -> review -> accept -> merge
```

Mechanism:
- **Repo-native mission artifacts (`kitty-specs/`):** Stores specs, plans, work packages (lifecycle lanes: `planned`, `in_progress`, `for_review`, `approved`, `done`), acceptance criteria, review decisions, and retrospective records (`retrospective.yaml`) in Git.
- **Lane-based Git worktree isolation (`.worktrees/`):** Allocates separate linked worktrees per execution lane (`src/specify_cli/lanes/worktree_allocator.py`) so parallel agents implement work packages without colliding on branches.
- **No bundled mission types:** `spec-kitty init` requires supplying external mission-type definitions (e.g., from `open-kitty/open-packs`) via repeatable `--mission-type`.
- **Optional Charter governance client:** Core does not author governance; optional `openkitty-charter-client==0.2.0rc8` extra connects to an external Charter service (`SPEC_KITTY_CHARTER_URL`, `SPEC_KITTY_CHARTER_TOKEN_FILE`). Hosted auth, sync, and tracker flows were removed from open-core (`#6164`).
- **17 agent surfaces (`docs/api/supported-agents.md`):** 12 slash-command/prompt-file hosts (including `claude`, `opencode`, `gemini`, `copilot`, `cursor`, `qwen`, `windsurf`, `kilocode`, `kiro`) installed into **user-global** directories (`~/.claude/commands/`, `~/.opencode/command/`, etc.), plus 5 project-local `.agents/skills/spec-kitty-<command>/` hosts (`codex`, `vibe`, `pi`, `letta`, `antigravity`).

## Safety Gate audit

Static source audit of `README.md`, `pyproject.toml`, `SECURITY-POSITION.md`, `docs/api/supported-agents.md`, `src/specify_cli/agent_utils/codex_home.py`, `src/specify_cli/compat/provider.py`, `src/specify_cli/core/{charter_provider,secret_redaction}.py`, `src/specify_cli/runtime/agent_commands.py`, `src/specify_cli/services/launcher.py`, and `src/specify_cli/lanes/` at commit `e112af46` (`4.0.0rc10`):

- **Telemetry:** **Zero** product telemetry or analytics clients (`posthog`, `sentry`, `mixpanel`, `amplitude`). `compat/provider.py:20` explicitly states `CHK048 No telemetry beyond the User-Agent string`. Only outbound check found is an upgrade-version lookup against `https://pypi.org/pypi/{package}/json` (`compat/provider.py:35`), using `httpx.Client(follow_redirects=False, timeout=...)` with TLS verification on (`:13, :200`) and opt-out via `SPEC_KITTY_NO_UPGRADE_CHECK=1` (`core/upgrade_notifier.py:47`).
- **Credentials & redaction:** `core/secret_redaction.py` implements an **allowlist-based, fail-closed** redactor (`_PRINTABLE_VARS`, 8 non-secret flags only) so any unknown or token-bearing `SPEC_KITTY_*` env var is redacted by default in diagnostics/logs. `services/launcher.py:140` strips JVM option env vars before launching child processes. No code reads `~/.ssh`, `~/.aws`, `~/.gnupg`, or OS Keychain.
- **Supply-chain / packaging caveat (notable):** `pyproject.toml` declares **15 runtime dependencies** including `spec-kitty-events>=12.0.0,<13`, which is **no longer published to PyPI** — it lives on a custom PEP 503 GitHub Pages index (`https://open-kitty.github.io/spec-kitty/simple/`). `README.md` candidly discloses an **interim supply-chain risk for `4.0.0rc9`**: pip/pipx commands use `--extra-index-url` merged with PyPI (because RC9 needs `spec-kitty-events` and `spec-kitty-tracker` builds only on PyPI), meaning pip would pick a higher version from PyPI if one appeared (dependency-confusion window). `uv --index` avoids that merge, though README notes it cannot install RC9 today. (No package installs were executed here.)
- **Global config mutations:** Unlike project-local tools (`OpenSpec`, `GSD` isolated `--config-dir`), `init`, `agent config add`, `agent config sync --create-missing`, and `upgrade` write slash-command files directly into **user-global** agent directories (`~/.claude/commands/`, `~/.opencode/command/`, `~/.gemini/commands/`, etc.; `runtime/agent_commands.py:1-14`, `docs/api/supported-agents.md:16, 367`). On CLI startup, `ensure_global_agent_commands()` refreshes already-installed command files under a lock.
- **Historical Codex credential footgun (fixed in `4.0.0rc9`):** `src/specify_cli/agent_utils/codex_home.py` documents that Spec Kitty *"once told users to `export CODEX_HOME=<project>/.codex`"* — risking committing `.codex/auth.json` and session SQLite DBs. It now lists 13 `CODEX_HOME_STATE_ENTRIES` for `.gitignore` and adds a clone-local upgrade step (`4.0.0rc9_exclude_project_local_codex_home`).
- **Worktrees & destructive ops:** `lanes/single_branch_landing.py` only deletes branches after confirming target checkout; grep across `src/specify_cli/lanes/` found zero `shutil.rmtree`, `reset --hard`, or `clean -fd`. Note: `cli/commands/init.py:1686, 1697` prints third-party `curl ... | bash/sh` instructions for installing Mistral Vibe and Pi (text only, not executed by Spec Kitty).
- **Regex / DoS hygiene:** Depends on `google-re2>=1.1` for linear-time regex (ReDoS prevention).
- **Version drift:** `pyproject.toml` reads `4.0.0rc10`, while `README.md` still directs users to `4.0.0rc9`.

**Safety Gate result:** **PASS with packaging caveat** (clean runtime security hygiene, zero telemetry, fail-closed redaction; watch the `4.0.0rc9` `--extra-index-url` interim risk and user-global `~/.claude/commands/` writes).

## How we tested it

**Evidence:** REVIEW

> **Source-grounded review — not run end-to-end hands-on.** Python `3.14.6` in this offline sandbox lacks Spec Kitty's required runtime dependencies (`typer`, `click`, `pydantic`, `yaml`, `ruamel.yaml`, `httpx`, `jsonschema`, `python-ulid`, `google-re2`, `spec-kitty-events`) and `src/specify_cli/__init__.py:29` imports `typer` eagerly, so neither the `spec-kitty` CLI nor the **3,273-file `pytest` suite** could be executed. No PyPI or GitHub Pages release-index installs were attempted. We *did* run a standalone `importlib` probe of `codex_home.py` inside an isolated `HOME=/tmp/eval-sandbox/home-spec-kitty`.

```bash
# Verified missing runtime deps in offline Python 3.14.6 (only `rich` present)
# Importing specify_cli.agent_utils.codex_home directly fails at specify_cli/__init__.py:29 (`import typer`)

# Standalone stdlib probe of src/specify_cli/agent_utils/codex_home.py
HOME=/tmp/eval-sandbox/home-spec-kitty python3 -c "
import importlib.util, pathlib, tempfile
spec = importlib.util.spec_from_file_location('codex_home', '/tmp/eval-sandbox/spec-kitty/src/specify_cli/agent_utils/codex_home.py')
mod = importlib.util.module_from_spec(spec); spec.loader.exec_module(mod)
with tempfile.TemporaryDirectory() as td:
    p = pathlib.Path(td)
    print('missing .codex:', mod.is_codex_home(p, {}))
    (p / '.codex').mkdir()
    (p / '.codex' / 'config.toml').write_text('model = \"x\"\n')
    print('team config.toml only:', mod.is_codex_home(p, {}))
    (p / '.codex' / 'auth.json').write_text('{}')
    print('with auth.json:', mod.is_codex_home(p, {}))
    print('state entries count:', len(mod.CODEX_HOME_STATE_ENTRIES))
"
# -> missing .codex: False
# -> team config.toml only: False
# -> with auth.json: True
# -> state entries count: 13
```

Documented install path (NOT executed or verified offline): pinned `pipx`/`uv` install from `https://open-kitty.github.io/spec-kitty/simple/` + separate mission-type definitions from `open-kitty/open-packs`.

## Test design

- **Task/corpus:** Full clone of `open-kitty/spec-kitty` at commit `e112af46` (`4.0.0rc10`, **963** `.py` files under `src/`, **3,273** `test_*.py` files under `tests/`).
- **Baseline:** N/A for `REVIEW` (no live workflow or CLI benchmark executed).
- **Harness(es) tested:** Standalone Python `3.14.6` on `codex_home.py` only; no agent harness (`claude`, `codex`, `agy`, `opencode`, `omp`) executed with Spec Kitty.
- **Metric:** Static Safety Gate checklist, codebase inventory counts, `codex_home.py` predicate behavior, and overlap comparison against 5 SDD incumbents.
- **Reproduce:** Clone `open-kitty/spec-kitty` at `e112af46` and run the `importlib` probe above. Upstream test suite (unverified here; requires networked env with `pip install -e ".[test]"`): `pytest`.

## Overlap check vs. incumbents

| Incumbent | Verdict / Evidence | How `spec-kitty` compares |
|-----------|--------------------|---------------------------|
| **GSD (`open-gsd/gsd-core`)** | `KEEP` / `MEASURED` | User's incumbent Discuss→Plan→Execute→Verify→Ship framework. Installs in ~2 s via npm, bundles its own 69 skills / 34 subagents / 64-command Node CLI, and avoids custom PEP 503 indexes and RC churn. |
| **OpenSpec (`Fission-AI/OpenSpec`)** | `CONDITIONAL` / `MEASURED` | Far lighter MIT brownfield delta-spec CLI (`openspec validate --strict`, atomic archive, Node/npm, zero user-global writes). Covers structured specs without 963 Python files. |
| **spec-kit (`github/spec-kit`)** | `CONDITIONAL` / `RUN` | GitHub's SDD toolkit (Specify→Plan→Tasks→Implement + `analyze` + constitution); already deemed largely redundant with `GSD`. `spec-kitty` adds lane worktrees and lifecycle state, but at a massive operational cost. |
| **ouroboros (`Q00/ouroboros`)** | `CONDITIONAL` / `REVIEW` | Heavy Python peer (~814 `.py` files), yet uniquely offers ambiguity-gated interviews (`<= 0.2`), blind-worker Seed contracts, Stage 1 mechanical approval authority, and **all 5 active fleet harnesses incl. `omp`**. |
| **elephant-goldfish-model (`google/elephant-goldfish-model`)** | `CONDITIONAL` / `MEASURED` | Zero-CLI plugin focused on adversarial fresh-context design-doc review (+25 pp defect recall measured) and drift reports — complementary to planning CLIs, unlike `spec-kitty`'s full runtime replacement. |

## What worked

- **Clean runtime security posture:** Zero analytics/telemetry, TLS-verified `follow_redirects=False` PyPI check with `SPEC_KITTY_NO_UPGRADE_CHECK=1`, fail-closed allowlist env-var redactor (`secret_redaction.py`), `google-re2` ReDoS defense, and clean removal of hosted auth/sync from open-core (`#6164`).
- **Explicit multi-harness design (17 surfaces):** Separates user-global slash-command hosts (`claude`, `opencode`, etc.) from shared `.agents/skills/spec-kitty-<command>/` hosts (`codex`, `agy`, `pi`, `vibe`, `letta`) with manifest ownership tracking (`.kittify/command-skills-manifest.json`).
- **Honest self-disclosure & active hygiene:** `README.md` clearly explains the `4.0.0rc9` `--extra-index-url` risk and removes ambiguity about hosted SaaS requirements; `codex_home.py` thoughtfully distinguishes shared `.codex/config.toml` from personal Codex home state (verified live).

## What didn't work or surprised us

- **Heavy footprint & complexity:** **963** `.py` files in `src/`, **3,273** test files, **15** runtime dependencies (including custom-index `spec-kitty-events`), and external `open-packs` mission-type supply — massive ceremony relative to `GSD` (`KEEP`) or `OpenSpec` (`CONDITIONAL`).
- **Pre-release packaging & supply-chain friction:** Currently in `4.0.0rc9`/`rc10` (`pyproject.toml` vs. `README.md` mismatch), non-PyPI release index (`open-kitty.github.io/spec-kitty/simple/`), and an explicitly accepted interim `--extra-index-url` dependency-confusion risk for RC9.
- **User-global config mutations:** Writing slash commands into `~/.claude/commands/` and `~/.opencode/command/` (and refreshing them on CLI startup) couples global agent roots to project tooling, unlike purely repo-local specs (`OpenSpec`).
- **Historical `CODEX_HOME` footgun:** Earlier guidance pointed `CODEX_HOME` at `<project>/.codex`, risking accidental commits of `.codex/auth.json` (now mitigated in `4.0.0rc9`).
- **No `omp` support** and **no end-to-end execution offline** (eager `import typer` in `__init__.py` blocks even pure-stdlib submodule imports).

## Agent / harness compatibility

> Per [ADR-0007](https://github.com/mattbutlerengineering/ai-tooling/blob/main/docs/adr/0007-multi-agent-harness-evaluations.md); distinguishes documented/source support from what was actually tested here.

| Agent / harness | Support | Integration / lock-in | Tested here? |
|-----------------|---------|-----------------------|--------------|
| Claude Code (`claude`) | native | User-global `~/.claude/commands/` (`/spec-kitty.*`), primary documented host | no |
| Codex (`codex`) | native | Project-local `.agents/skills/spec-kitty-<command>/` (`$spec-kitty-<command>`) | no (only standalone `codex_home.py` probe) |
| Antigravity (`agy`) | native | Project-local `.agents/skills/spec-kitty-<command>/` (`/spec-kitty-<command>`) | no |
| OpenCode (`opencode`) | native | User-global `~/.opencode/command/` (singular `command/`) | no |
| OMP (`omp`) | none | Not listed in `docs/api/supported-agents.md` | no |
| Other agents | native | 12 other hosts incl. Cursor, Gemini CLI, Copilot, Qwen, Windsurf, Kilocode, Kiro, Pi, Vibe, Letta, LLxprt, Amazon Q (legacy) | no |

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | neutral (unmeasured) | Structured `spec -> plan -> tasks -> review -> accept -> merge` gates and lane isolation are sound on paper; CLI/tests could not run offline. |
| Speed | - | Heavy Python lifecycle ceremony, separate `open-packs` mission supply, and multi-stage lanes add overhead compared to `GSD` or `OpenSpec`. |
| Maintainability | - | **963** `src/` `.py` files, custom PEP 503 release index, `4.0.0rc9`/`rc10` pre-release churn, external `open-packs` dependency, and user-global command writes increase upkeep. |
| Safety | + (with packaging caveat) | Zero telemetry, fail-closed `secret_redaction.py`, `google-re2`, no destructive lane ops, and `codex_home.py` fix (`4.0.0rc9`); offset by RC9 `--extra-index-url` interim risk and global config writes. |
| Cost Efficiency | neutral | MIT/free open-core with no required SaaS; multi-step spec/review/retrospective loops spend extra tokens (unmeasured). |
| Verifiability | + (design) | Git-stored `kitty-specs/`, lane worktrees, explicit lifecycle status (`--json`), and `retrospective.yaml` make progress auditable; unverified hands-on here. |

## Verdict

**SKIP**

`open-kitty/spec-kitty` is a well-intentioned, MIT-licensed, telemetry-free SDD CLI with strong security hygiene (`secret_redaction.py`, `google-re2`, `codex_home.py` fix) and broad agent support (`claude`, `codex`, `agy`, `opencode`). However, **it is redundant with our existing SDD incumbents at far higher operational cost**: `GSD` (`KEEP`, `MEASURED`) already anchors the Plan→Execute→Verify loop, `OpenSpec` (`CONDITIONAL`, `MEASURED`) covers lightweight brownfield delta specs without global directory writes, `spec-kit` (`CONDITIONAL`, `RUN`) covers GitHub-style phase specs, `ouroboros` (`CONDITIONAL`, `REVIEW`) owns ambiguity-gated blind-verification across all 5 fleet harnesses (including `omp`), and `elephant-goldfish-model` (`CONDITIONAL`, `MEASURED`) handles adversarial pre-build spec review.

Add in **963** Python source files, no bundled mission types (`open-packs` required), **4.0.0rc9/rc10** pre-release churn, a **custom PEP 503 release index** with an accepted RC9 `--extra-index-url` dependency-confusion risk, and **user-global writes** into `~/.claude/commands/` / `~/.opencode/command/`, and there is no compelling reason to adopt it today. Re-evaluate only if `4.0.0` reaches GA on a single clean index and you specifically need Charter-governed lane orchestration across teams.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [spec-kitty](https://github.com/open-kitty/spec-kitty) | framework | MIT Python CLI (`4.0.0rc10`, custom PEP 503 index) for repo-native spec-driven development (`spec->plan->tasks->next->review->accept->merge`), lane Git worktrees, optional Charter governance, and 17 agent surfaces | Keeping specs, work packages, reviews, and parallel agent worktrees versioned in Git rather than lost across chat sessions | GSD (Get Shit Done), OpenSpec, spec-kit, ouroboros, elephant-goldfish-model |
