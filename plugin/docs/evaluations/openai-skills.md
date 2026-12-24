# Evaluation: openai/skills

**Repo:** [openai/skills](https://github.com/openai/skills)
**Stars:** 30,743 | **Last updated:** 2026-10-28 (pushed) | **License:** None at repo root; per-skill: Apache-2.0 (31 dirs), MIT (5 dirs — 4 Notion Labs, 1 Vercel), custom non-OSS Figma Developer Terms (8 dirs)
**Last verified:** 2026-12-23
**Dev loop stage:** Skills & Plugins
**Layer:** Tooling
**Agents / harnesses:** codex, claude, agy, opencode, omp, other

---

## What it does

OpenAI's official (now **deprecated**) skills catalog for Codex — a flat collection of **44 skill directories** (43 unique skill names; `openai-docs` appears in both `.curated` and `.system` with minor drift) packaged under two directories:

- **`skills/.curated/` (39 skills):** domain integrations and operational workflows spanning Figma (8), Notion (4), deployment platforms (`cloudflare-deploy`, `netlify-deploy`, `render-deploy`, `vercel-deploy`), GitHub (`gh-address-comments`, `gh-fix-ci`, `yeet`), AppSec (`security-best-practices`, `security-ownership-map`, `security-threat-model`), media (`speech`, `transcribe`), browser/desktop automation (`playwright`, `playwright-interactive`, `screenshot`), apps/CLIs (`aspnet-core`, `chatgpt-apps`, `cli-creator`, `winui-app`, `jupyter-notebook`, `pdf`, `linear`, `sentry`), Codex meta-workflows (`define-goal`, `migrate-to-codex`, `openai-docs`), and `hatch-pet`.
- **`skills/.system/` (5 skills):** built-in Codex skills (`imagegen`, `openai-docs`, `plugin-creator`, `skill-creator`, `skill-installer`).
- **`skills/.experimental/`:** referenced in `README.md`, **absent at HEAD** (`49f948f`, shallow clone commit dated `2026-06-23`; repo metadata shows `pushed: 2026-10-28`).

The top of `README.md` carries a deprecation notice redirecting users to [openai/plugins](https://github.com/openai/plugins) and the Codex [Build plugins](https://developers.openai.com/codex/plugins/build) guide. Every skill ships a `SKILL.md` plus `agents/openai.yaml` metadata (44/44) and a per-skill license file.

## Safety Gate audit

Static audit of the full repo tree at commit `49f948f` (44 skill directories, 64 script/code files: 42 `.py`, 14 `.js`/`.mjs`, 4 `.sh`, 3 `.swift`, 1 `.ps1`; zero binary blobs, zero git/harness hooks):

- **Root & per-skill licensing:** **No root `LICENSE` file** (GitHub reports `none`). Per-skill breakdown across all 44 directories:
  - **Apache-2.0 — 31 directories:** 26 in `.curated/` (`aspnet-core`, `chatgpt-apps`, `cli-creator`, `cloudflare-deploy`, `define-goal`, `gh-address-comments`, `gh-fix-ci`, `hatch-pet`, `jupyter-notebook`, `linear`, `migrate-to-codex`, `netlify-deploy`, `openai-docs`, `pdf`, `playwright`, `playwright-interactive`, `render-deploy`, `screenshot`, `security-best-practices`, `security-ownership-map`, `security-threat-model`, `sentry`, `speech`, `transcribe`, `winui-app`, `yeet`) plus all 5 in `.system/`. Byte lengths vary (10,774–11,358 B across six text variants).
  - **MIT — 5 directories:** 4 Notion skills (`notion-knowledge-capture`, `notion-meeting-intelligence`, `notion-research-documentation`, `notion-spec-to-implementation`; Copyright 2025 Notion Labs, Inc.) and `vercel-deploy` (Copyright 2026 Vercel).
  - **Custom non-OSS — 8 directories:** `figma`, `figma-code-connect-components`, `figma-create-design-system-rules`, `figma-create-new-file`, `figma-generate-design`, `figma-generate-library`, `figma-implement-design`, `figma-use`. Each `LICENSE.txt`/`LICENSE.TXT` binds users (including automated systems and AI agents) to the **Figma Developer Terms** (`https://www.figma.com/legal/developer-terms/`) as a Beta feature modifiable or discontinuable at any time without notice. Wholesale vendoring of this repo is therefore **not** permissive-OSS compliant.
- **Executable files & hooks:** No repo-level lifecycle hooks (`hooks/`), CI workflows, or compiled binaries. Ten scripts carry the `+x` bit (`scaffold_node_ext_apps.mjs`, `normalize_node_id.py`, `check_agents_md.sh`, `inspect_pr_checks.py`, `resolve-latest-model-info.js` ×2, `playwright_cli.sh`, `create_basic_plugin.py`, `install-skill-from-github.py`, `list-skills.py`).
- **Credential reads & dotfiles:** Zero reads of `~/.ssh`, `~/.aws`, `~/.gnupg`, `~/.kube`, `~/.netrc`, macOS Keychain, or browser cookies. Env-var checks are limited to `OPENAI_API_KEY` (`speech/scripts/text_to_speech.py`, `transcribe/scripts/transcribe_diarize.py`, `imagegen/scripts/image_gen.py`) and optional `GITHUB_TOKEN`/`GH_TOKEN` (`skill-installer/scripts/github_utils.py`). Only `.system/skill-installer` scripts reference `$CODEX_HOME` / `~/.codex` (to list/install skills into `$CODEX_HOME/skills`).
- **Telemetry:** Zero analytics/telemetry SDK hits (`posthog`, `mixpanel`, `amplitude`, `segment`, `gtag`, `plausible`, `umami`).
- **Network calls & notable risk surface:**
  - `vercel-deploy/scripts/deploy.sh` tars the target directory — excluding `node_modules`, `.git`, `.env`, and `.env.*` — and uploads it via unauthenticated `curl -s -X POST` to `https://codex-deploy-skills.vercel.sh/api/deploy`, returning a `previewUrl` and `claimUrl`. Other secret filenames (`*.pem`, `credentials.json`, local SQLite files) are **not** excluded from the tarball.
  - `openai-docs/scripts/fetch-codex-manual.mjs` and `resolve-latest-model-info.js` fetch `https://developers.openai.com/...` via `fetch()` or `curl` (`execFile`).
  - `skill-installer/scripts/install-skill-from-github.py` downloads zipballs from `https://codeload.github.com/...` or runs `git` against `https://github.com/...` into a temp dir, then cleans up with `shutil.rmtree(tmp_dir)`.
- **Shell execution & config writes:** `subprocess` calls appear in `gh-address-comments`, `gh-fix-ci`, `screenshot` (incl. `osascript` / `xdotool`), `security-ownership-map` (`git`), and `skill-installer`. `migrate-to-codex/scripts/cli.py` can unlink orphan files and write `.codex/config.toml` when explicitly invoked to migrate `.claude/` configs. Zero automatic mutations of `~/.bashrc`, `~/.zshrc`, or global harness settings.

## How we tested it

**Evidence:** RUN

**Hands-on** triggering smoke test on `codex exec` (`codex-cli 0.177.4`, `gpt-6.3-astra`) plus offline structural validation and syntax checks across all 44 skill directories and 64 scripts. No paired with-skill vs baseline Output A/B tasks were run (untested on output quality because the repo is deprecated upstream and carries mixed non-OSS licensing).

### Test design — skills

- **Triggering:** 12 balanced prompts (7 should-fire across `security-best-practices`, `security-threat-model`, `security-ownership-map`, `gh-fix-ci`, `gh-address-comments`, `yeet`, and `migrate-to-codex`, plus 5 confusable/out-of-scope near-misses expecting `NONE`) routed by `codex exec --ephemeral --ignore-user-config --sandbox read-only --skip-git-repo-check` using only the 39 curated YAML `name` + `description` entries. Note: `codex exec` emitted read-only discovery warnings about malformed user agent TOMLs in `~/.codex/agents/gsd-*.toml` despite `--ignore-user-config`; no files under `~/.codex` were modified.
- **Output A/B:** Not run — skipped due to upstream deprecation notice and mixed licensing. Consequently `Evidence` is capped at `RUN`, not `MEASURED`.

### Measured / observed results

**1. Offline structural & syntax checks (local sandbox):**

| Check | Result | Notes |
|-------|--------|-------|
| YAML frontmatter present & valid (stdlib parser) | **44/44 (100%)** | Zero missing/bad names, zero name/dir mismatches, zero angle brackets, all descriptions ≤ 1,024 chars (min 94, median 305, max 703) |
| Unexpected frontmatter keys (outside `agentskills.io`) | **0** | Clean spec conformance (`name`, `description`, optional `metadata`) |
| `agents/openai.yaml` metadata files | **44/44 (100%)** | Every skill includes Codex UI metadata |
| Strict negative trigger clause in description | **4/44 (9.1%)** | Only `security-best-practices`, `security-ownership-map`, `security-threat-model`, `imagegen` (6/44 = 13.6% counting broader boundary phrasing in `figma-generate-design`, `yeet`) |
| `SKILL.md` line counts | min 25, median 144, max 693 | 3 exceed 500 lines: `figma-create-design-system-rules` (537), `hatch-pet` (539), `playwright-interactive` (693) |
| Real broken relative markdown links in `SKILL.md` | **0** | Cross-skill links (e.g. `figma-generate-design` → `../figma-use/references/*.md`) resolve cleanly |
| `python3 -m py_compile` (`.py`) | **42/42 OK** | Zero syntax errors |
| `node --check` (`.js`/`.mjs`) | **14/14 OK** | Zero syntax errors |
| `bash -n` (`.sh`) | **4/4 OK** | Zero syntax errors |
| Repo's own `quick_validate.py` | **0/44 (env gap)** | Fails with `ModuleNotFoundError: No module named 'yaml'` (requires PyYAML, not installed in system Python) |

**2. `.curated/openai-docs` vs `.system/openai-docs` drift:**
Two files differ (`SKILL.md` and `references/latest-model.md`): `.system` adds an `## API Key Setup` gate referencing `openai-platform-api-key`, while `.curated` lists `gpt-image-2` where `.system` still lists `gpt-image-1.5` as best quality.

**3. Triggering smoke test (`codex exec`, 12,909 tokens, single shot):**
- **Routing accuracy:** **12/12 (100%)** — **7/7** should-fire recall (`security-best-practices`, `security-threat-model`, `security-ownership-map`, `gh-fix-ci`, `gh-address-comments`, `yeet`, `migrate-to-codex`) and **0/5** false positives (`NONE` on rename/typo, SQL index explanation, pytest debugging, general PR diff review, and draft-only commit message).

## What worked

- **Clean `agentskills.io` packaging and script hygiene.** All 44 `SKILL.md` files pass frontmatter schema checks with zero broken relative markdown links, and all 60 Python/JS/shell scripts pass syntax checks with zero telemetry or credential-file reads.
- **Crisp routing on tested curated skills.** In the 12-prompt `codex exec` sample, the strict-negative-trigger AppSec skills (`security-best-practices`, `security-threat-model`, `security-ownership-map`) and explicit-only `yeet` avoided false positives on adjacent coding, debugging, and review prompts (12/12, 12,909 tokens).
- **Strong standalone Apache-2.0 utilities.** `gh-fix-ci`, `gh-address-comments`, `security-threat-model`, `security-best-practices`, and `security-ownership-map` (all Apache-2.0) fill operational niches not duplicated by `addyosmani/agent-skills`.

## What didn't work or surprised us

- **Explicitly deprecated upstream.** The top banner of `README.md` instructs users to move to `openai/plugins` and the Codex plugin build docs — new work should not depend on this repo.
- **No root license & 8 non-OSS Figma skills.** Mixing Apache-2.0 (31), MIT (5), and proprietary Figma Developer Terms (8) in a single repo with no root `LICENSE` makes wholesale adoption or redistribution a governance failure.
- **Missing `.experimental/` folder and duplicate-skill drift.** `README.md` still shows `$skill-installer` commands for `skills/.experimental/create-plan`, which does not exist at HEAD. Meanwhile `openai-docs` is duplicated across `.curated` and `.system` with diverging model tables (`gpt-image-2` vs `gpt-image-1.5`) and credential guidance.
- **Low negative-trigger coverage overall.** Only 4/44 (9.1%) descriptions include strict negative trigger clauses (6/44 = 13.6% broad); routing reliability outside the explicitly constrained AppSec/`yeet` subset was not tested.
- **No lifecycle/TDD depth vs `STACK.md` picks.** Unlike `addyosmani/agent-skills` (`ADOPT`/`MEASURED`, full `/spec` → `/ship` loop with hooks and tests) or `mattpocock/skills` (`ADOPT`/`MEASURED`), `openai/skills` is a vendor integration grab-bag with no unified engineering workflow. Compared to `anthropics/skills` (`discovery-log`/`REVIEW`), it leans heavily on SaaS/deploy wrappers and Codex migration rather than canonical skill-authoring patterns (and `skill-creator` in `anthropics/claude-plugins-official` is already our `ADOPT`/`MEASURED` pick in `STACK.md`).
- **Unauthenticated tarball upload surface in `vercel-deploy`.** Although `.env`/`.env.*` are excluded, non-`.env` secrets in a repo root would still be tarred and POSTed to `codex-deploy-skills.vercel.sh/api/deploy`.
- **`quick_validate.py` dependency gap.** Requires external `PyYAML` rather than stdlib-only parsing, so it fails out of the box in bare Python environments.

## Agent / harness compatibility

> Required for new evaluations ([ADR-0007](https://github.com/mattbutlerengineering/ai-tooling/blob/main/docs/adr/0007-multi-agent-harness-evaluations.md)); distinguishes what the tool *supports* from what we *actually tested*.

| Agent / harness | Support | Integration / lock-in | Tested here? |
|-----------------|---------|-----------------------|--------------|
| Claude Code (`claude`) | partial | Portable `SKILL.md` markdown only; `agents/openai.yaml`, `migrate-to-codex`, and `$skill-installer` (`$CODEX_HOME/skills`) are Codex-specific | no |
| Codex (`codex`) | native | Built-in `.system/` skills, `$skill-installer`, and `agents/openai.yaml` (44/44) | yes |
| Antigravity (`agy`) | partial | Portable `SKILL.md` subset; no Antigravity manifest; some skills assume Codex MCP tool names (`mcp__openaiDeveloperDocs__*`, Figma MCP) | no |
| OpenCode (`opencode`) | partial | Portable `SKILL.md` subset; no OpenCode plugin config | no |
| OMP (`omp`) | agnostic | Portable `SKILL.md` markdown only for non-MCP skills | no |
| Other agents | partial | Conforms to `agentskills.io` frontmatter (`name`, `description`), but operational scripts assume `gh`, `OPENAI_API_KEY`, or Codex MCP servers | no |

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | neutral | Triggering smoke test scored 12/12 (7/7 recall, 0/5 false positives) on the selected curated subset, but no output A/B was run and `openai-docs` drifts between `.curated/` and `.system/`. |
| Speed | neutral | Standalone operational helpers (`gh-fix-ci`, `gh-address-comments`, `yeet`) can save manual CLI steps, but no timing benchmark vs baseline was collected. |
| Maintainability | - | Deprecated upstream (redirecting to `openai/plugins`), stale README pointing to removed `.experimental/`, and diverging duplicate `openai-docs` copies. |
| Safety | - | No root `LICENSE`, 8 Figma skills under proprietary Developer Terms, and `vercel-deploy/scripts/deploy.sh` POSTs project tarballs (excluding `.env*`, `.git`, `node_modules`) to an external endpoint unauthenticated; static scan found zero credential-file reads or telemetry. |
| Cost Efficiency | neutral | Compact skill descriptions (median 305 chars) and 12,909-token routing sample, but no token-savings A/B run. |
| Verifiability | - | Ships `quick_validate.py` (blocked without PyYAML) and 60 syntactically valid scripts, but zero skill eval suites, zero CI checks, and no Output A/B benchmarks — unlike `addyosmani/agent-skills` (`validate-skills.js`, 70/70 hook tests) or `skill-creator` eval harnesses. |

## Verdict

**SKIP**

Do not install or vendor `openai/skills` as a repository: it is **officially deprecated** (redirecting to `openai/plugins`), ships **no root `LICENSE`**, and mixes **8 proprietary Figma Developer Terms skills** alongside Apache-2.0/MIT skills. Its engineering-workflow coverage is outclassed by our existing `STACK.md` picks — `addyosmani/agent-skills` (`ADOPT`/`MEASURED`) for full lifecycle workflows, `mattpocock/skills` (`ADOPT`/`MEASURED`) for engineering practices, and `skill-creator` (`ADOPT`/`MEASURED`, `anthropics/claude-plugins-official`) for skill authoring — while `anthropics/skills` (`discovery-log`/`REVIEW`) remains the stronger canonical reference for `SKILL.md` design and document engines. If you need individual Apache-2.0 operational skills (e.g., `gh-fix-ci`, `gh-address-comments`, `security-threat-model`, `security-best-practices`, `security-ownership-map`), evaluate their maintained successors in `openai/plugins` rather than installing from this deprecated repo.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [openai/skills](https://github.com/openai/skills) | reference | Deprecated official OpenAI Codex skills catalog (44 dirs; mixed Apache-2.0 / MIT / proprietary Figma Terms, no root LICENSE) — redirects to `openai/plugins` | Provides historical Codex-specific operational skills (GitHub CI/PRs, AppSec, deploy wrappers, Figma/Notion, `migrate-to-codex`) | anthropics/skills, agent-skills, skill-creator |
