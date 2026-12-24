# Evaluation: FreeHand

**Repo:** [microsoft/FreeHand](https://github.com/microsoft/FreeHand)
**Stars:** 14,395 | **Last updated:** 2026-12-23 (pushed) | **License:** MIT
**Last verified:** 2026-12-23
**Dev loop stage:** Implement
**Layer:** Tooling
**Agents / harnesses:** other

---

## What it does

FreeHand (package name `freehand-ai`, CLI `freehand`) is a minimal coding-agent harness from Microsoft Research that gives a frontier model a ~200-word descriptive runtime prompt, one `bash` tool, direct edit access to its own `transcript.json`, and a per-turn usage/cost/context meter — with no built-in sandbox, no approval prompts, and auto-compaction off by default.

It separates a tiny model-facing surface (`src/freehand/runtime/`, Python 3.9+ stdlib-only so it can be copied into task containers) from a full human-facing shell: terminal UI (`prompt_toolkit`/`rich`), local web UI (`freehand web`), beta Electron desktop app (`desktop/`), ACP v1 stdio server (`freehand acp`), MCP client plumbing, per-turn `/undo` git-style snapshots, and an out-of-band lossless call trace (`trace/<id>/{blobs,requests}.jsonl`) kept outside the session directory so the model cannot grep context it pruned.

**Relationship to `pi-freehand`:** [`evaluations/pi-freehand.md`](pi-freehand.md) covers a completely separate repository — [seandavi/pi-freehand](https://github.com/seandavi/pi-freehand) (★50, no license, `SOURCE-ONLY`, pushed 2026-12-05), which is a thin extension adding a bash-only freehand mode and nested-run meter on top of `pi` (`earendil-works/pi`). `microsoft/FreeHand` is unrelated to `seandavi/pi-freehand`, though it *does* adapt its opt-in rolling compaction module (`src/freehand/runtime/compaction.py`) from `badlogic/pi-mono` (MIT, cited in `THIRD_PARTY_NOTICES.md` §5).

## How we tested it

**Evidence:** RUN

We performed a source-level Safety Gate audit across `README.md`, `pyproject.toml`, `SECURITY.md`, `docs/security.md`, `docs/acp.md`, `install.sh`, `desktop/package.json`, `THIRD_PARTY_NOTICES.md`, `src/freehand/prompt.md`, `src/freehand/runtime/{agent,auth,calltrace,compaction,providers,shellenv}.py`, `src/freehand/{cli,hooks,meter,server,session,stats,acp}.py`, and executed the CLI and stdlib-only runtime hands-on inside an isolated `HOME` (`/tmp/eval-sandbox/home-freehand`) and `FREEHAND_HOME` (`/tmp/eval-sandbox/home-freehand/.freehand`) on Python 3.14.6.

**What was NOT run:** no live LLM turn (no paid API keys / offline sandbox), no PyPI/npm/uv registry install (dependencies not fetched), no `freehand web` or Electron desktop launch, no `freehand acp` handshake, and no full `pytest` run (`tests/conftest.py` and `freehand.acp` import `freehand.ui`/`freehand.control` → `prompt_toolkit`, which is not installed in the offline Python environment). Vendor benchmark claims in `README.md` (5 benchmarks across GPT-6-astra, Claude Opus 5.5, Gemini 4 Carbon) are quoted as vendor-reported, not measured here.

## Test design

- **Task/corpus:** Offline CLI subcommands (`--help`, `--version`, `doctor`, `models`, `status`, `skills`, `stats`, `sessions list`), direct `freehand.runtime.agent.Agent` loop primitives (`tool_bash`, `account`, `status_line`, `load_transcript_if_edited`, `pre_bash_hook`, `trace.dir`), `shellenv.filter_env()` policy matrix, `providers.key_env()` / `agent.plan_signs()` custom-URL isolation checks, and prompt/tool size estimation using FreeHand's own `compaction.estimate()`.
- **Baseline:** Source audit claims in `README.md` and `docs/security.md` (e.g., "~0.35K tokens and one tool", no sandbox, untrusted-folder skill exclusion, `0700` home dir, custom `api_base` key isolation).
- **Harness(es) tested:** Standalone Python 3.14.6 CLI and `freehand.runtime` library (`microsoft/FreeHand` commit `c735295`, v0.1.6).
- **Metric:** Exit codes, stdout/stderr behavior, filesystem permissions, estimated prompt/tool tokens (`chars/4`), and targeted unit-behavior assertions.
- **Reproduce:**

```bash
# Offline CLI checks (no registry install, running from checkout)
HOME=/tmp/eval-sandbox/home-freehand \
FREEHAND_HOME=/tmp/eval-sandbox/home-freehand/.freehand \
PYTHONPATH=/tmp/eval-sandbox/freehand/src \
python3 -m freehand --help
# Same env for: --version, doctor, models, status, skills, stats, sessions list

# Offline stdlib runtime & policy checks
HOME=/tmp/eval-sandbox/home-freehand \
FREEHAND_HOME=/tmp/eval-sandbox/home-freehand/.freehand \
PYTHONPATH=/tmp/eval-sandbox/freehand/src \
python3 -c "
import json, os, pathlib, tempfile
from freehand.runtime import agent, compaction, providers, shellenv
prompt = pathlib.Path('/tmp/eval-sandbox/freehand/src/freehand/prompt.md').read_text()
print('prompt words/chars/est:', len(prompt.split()), len(prompt), compaction.estimate(prompt))
print('headless tool est:', compaction.estimate(agent.tool_specs('user', interactive=False)))
print('interactive tool est:', compaction.estimate(agent.tool_specs('user', interactive=True)))
sample_env = {'PATH': '/usr/bin', 'HOME': '/tmp/h', 'OPENAI_API_KEY': 'sk-test', 'AWS_SECRET_ACCESS_KEY': 'sec', 'GITHUB_TOKEN': 'ghp', 'FOO': 'bar'}
print('default env:', sorted(shellenv.filter_env(sample_env, None)))
print('excludes=False:', sorted(shellenv.filter_env(sample_env, {'ignore_default_excludes': False})))
print('core+excludes=False:', sorted(shellenv.filter_env(sample_env, {'inherit': 'core', 'ignore_default_excludes': False})))
d = pathlib.Path(tempfile.mkdtemp(prefix='fh-test-'))
a = agent.Agent(d); a.log_to_stderr = False; a.cfg.update(workdir=str(d), model='claude-opus-5-5', context_window=200000)
a.load_prompt(); a.items = [a.provider.user([{'type': 'input_text', 'text': 'hello'}])]; a.save_transcript()
print('trace_inside_session:', a.trace.dir.is_relative_to(d))
print('bash:', a.tool_bash({'command': 'echo freehand-ok && pwd', 'timeout_s': 10}, 1))
a.account({'model': 'claude-opus-5-5', 'status': 'completed', 'usage': {'input_tokens': 1000, 'input_tokens_details': {'cached_tokens': 400, 'cache_write_tokens': 0}, 'output_tokens': 200}, '_latency_s': 1.2})
print('status_line:', a.status_line())
a.pre_bash_hook = lambda cmd: 'blocked by policy' if 'rm ' in cmd else None
print('hook_block:', a.tool_bash({'command': 'rm foo'}, 2))
print('FREEHAND_HOME mode:', oct(pathlib.Path(os.environ['FREEHAND_HOME']).stat().st_mode & 0o777))
"
```

### Observed output (excerpt)

- `freehand --version` → `freehand 0.1.6` (exit 0).
- `freehand doctor` → `git version 2.50.1`, `shell /bin/bash`, `✗ credentials not configured`, `proxy none`, `disk 0 B (empty)` (exit 1 due to missing credentials, expected offline).
- `freehand skills` → `This folder is not trusted, so its own skills are left out.` (exit 0).
- `freehand models` / `status` / `stats` / `sessions list` → all exit 0 offline.
- `prompt.md` → **202 words, 1,152 chars, ~288 est tokens**; headless `tool_specs` (1 `bash` tool) → **601 chars, ~98 est tokens** (**~386 est tokens total**, matching the README's "~0.35K tokens" claim); interactive `tool_specs` (adds required `description` param) → **1,675 chars, ~345 est tokens** (**~633 est tokens total**).
- `PRICING` built-in table → **52 models**; `DEFAULT_CONFIG["compaction"]` → `{'enabled': False, 'threshold_tokens': None, 'reserve_tokens': 16384, 'keep_recent_tokens': 20000}`; `cache_keepalive_s` → `240`.
- `trace_dir` → sibling `.fh-test-*.trace` (`trace_inside_session: False`).
- `tool_bash` → `'freehand-ok\n/private/var/folders/.../fh-test-...\n[exit 0, 0.0s]'`.
- `status_line` → `[harness] turn 0 | context 1,000 / 200,000 tokens | total in 1,000 (cached 400) out 200 | $0.01 | 0.0 min elapsed`.
- `load_transcript_if_edited(when='mid-turn')` → `transcript_edits: 1`, `edited_pending: True`, queued `[harness] loaded your edited transcript.json (1 -> 2 items).`
- `pre_bash_hook` → `'bash: blocked by hook: blocked by policy'`.
- `FREEHAND_HOME` mode → `0o700`.
- `shellenv.filter_env()` → default returns all 6 keys including `AWS_SECRET_ACCESS_KEY`, `GITHUB_TOKEN`, `OPENAI_API_KEY`; `ignore_default_excludes: False` drops those 3 (`['FOO', 'HOME', 'PATH']`); adding `inherit: 'core'` leaves `['HOME', 'PATH']`.
- `providers.key_env()` / `plan_signs()` → custom `api_base` returns `None` (no implicit inheritance of `OPENAI_API_KEY` or `ANTHROPIC_API_KEY`) and `plan_signs` returns `False` (never sends ChatGPT OAuth tokens to a custom URL).
- `pytest` (targeted 8 files) & `freehand acp` → failed at import with `ModuleNotFoundError: No module named 'prompt_toolkit'` in the offline environment without installing deps.

## Safety Gate code audit

- **No sandbox / no approval prompt (by design):** `tool_bash` runs `bash -lc` directly as the invoking user with full file/network/credential access. `SECURITY.md` explicitly declares prompt injection and model-issued commands out of scope; users must provide container/VM isolation for untrusted code (`docs/container.md`).
- **Default environment inheritance:** `src/freehand/runtime/shellenv.py` defaults to `inherit="all"` and `ignore_default_excludes=True`, passing `*KEY*`, `*SECRET*`, `*TOKEN*` into every `bash` command unless the user configures `shell_environment_policy`. Even with filtering enabled, `shellenv.py` notes it is not a security boundary because commands run as the user and could read `~/.freehand/auth.json` directly.
- **Credential & redirect hardening (strong):** `auth.home()` forces `0o700` on POSIX (`auth.json` documented as `0o600`, atomic writes under `auth.lock`). `auth.api_opener()` installs `_NoRedirect` so API/auth requests never follow HTTP redirects (CHANGELOG #803). `providers.key_env()` and `agent.plan_signs()` verified live to refuse sending `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, or ChatGPT tokens to a custom `api_base` (#498).
- **Untrusted repository boundary:** `session.py` gates `AGENTS.md`/`CLAUDE.md` and project skills behind explicit per-repo trust in `config.json` (confirmed live by `freehand skills`). Hooks (`src/freehand/hooks.py`) load only from `~/.freehand/config.json`, never from a repository. `pre_bash` hooks return non-zero to block commands (confirmed live).
- **Local web server (`src/freehand/server.py`):** binds to `127.0.0.1`, validates `Host` and `Origin` headers (DNS-rebinding/CSRF protection), requires JSON `Content-Type` on mutating requests, checks Bearer token via `hmac.compare_digest` (and uses short-lived path-scoped tickets for `EventSource`/downloads), and sends `Cache-Control: no-store`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer`.
- **Telemetry / outbound calls:** Zero analytics or telemetry code found in `src/freehand/`. Beyond configured model/gateway/MCP endpoints, grep confirmed only:
  1. `web/md.js:142` loads site favicons for public links in replies from `https://www.google.com/s2/favicons` (with `no-referrer`, excluding private hosts/IPs/major code hosts per `docs/security.md`).
  2. Optional `freehand models --sync` fetches `model_catalog_url` (default `https://models.dev/api.json`, disableable with `null`).
  3. Installed Electron desktop builds check GitHub Releases for updates (`desktop/package.json`).
- **Paid background keep-alive default:** `DEFAULT_CONFIG["cache_keepalive_s"]` is `240` — during long Anthropic commands, FreeHand sends paid prompt-cache refresh calls automatically unless set to `0` (`CHANGELOG.md` #715).
- **Local log reads:** `freehand stats` (`src/freehand/stats.py`) reads `~/.codex/sessions/**/rollout-*.jsonl` and `~/.claude/projects/*/*.jsonl` locally for token reporting (no upload).

## What worked

- Genuinely minimal, auditable stdlib runtime: `prompt.md` + headless `bash` tool totals ~386 estimated tokens and executes cleanly on bare Python with zero third-party packages.
- Thoughtful security hygiene *around* the deliberately unsandboxed loop: `0o700` home dir, `_NoRedirect` HTTP opener, custom `api_base` key isolation, repo-trust gating for `AGENTS.md`/skills, user-only `pre_bash` hooks, and hardened localhost web server (`Host`/`Origin`/`hmac.compare_digest`).
- Out-of-band lossless call trace (`trace/<id>/{blobs,requests}.jsonl`) keeps pruned context recoverable for human inspection without leaking it back to the model.
- First-class cost and context observability: built-in 52-model pricing table, exact cache-read/write accounting, `max_cost_usd` hard stop (refusing to guess when past spend is unknown), and explicit refusal handling (stops turn without retrying on another model).
- Clean transparency on limitations: `README.md` openly states FreeHand is Alpha, unsandboxed, and **loses** to first-party harnesses on weaker models (e.g., vendor-reported Terminal-Bench 4: GPT-6 Sol 29.2% vs Codex 34.9%; Claude Sonnet 5.5 34.9% vs Claude Code 41.6%).

## What didn't work or surprised us

- **No sandbox or approval layer at all:** Unlike Claude Code/Codex permission modes, every `bash` command executes immediately as the current user, and all env vars (including API keys/tokens) are inherited by default. Safe use requires wrapping FreeHand in a container or VM.
- **Hidden paid side-effect default:** `cache_keepalive_s: 240` triggers paid Anthropic cache-refresh calls during long-running bash commands by default (opt-out with `0`).
- **Two-tier dependency split affects ACP and tests:** While `src/freehand/runtime/` is stdlib-only, `freehand acp` and `tests/conftest.py` transitively import `prompt_toolkit` via `freehand.inputs`/`freehand.ui`, so they failed to start offline without installing the full CLI dependencies.
- **Stale comment & Alpha rough edges:** `install.sh` line 6 still says "it is not published on PyPI yet" even though `README.md` links `freehand-ai` 0.1.6 on PyPI; macOS/Linux desktop builds are unsigned preview releases; native Windows is source-only preview.
- **Model-owned context edits rely on frontier judgment:** Transcript editing is plain JSON manipulation via `bash`, and `session/transcript` files contain raw command outputs including any printed secrets.

## Agent / harness compatibility

FreeHand is itself a standalone coding-agent harness (an alternative to the active fleet rather than a plugin/skill inside them), plus an optional ACP v1 stdio server for editors.

| Agent / harness | Support | Integration / lock-in | Tested here? |
|-----------------|---------|-----------------------|--------------|
| Claude Code (`claude`) | none | Competing harness; `freehand stats` reads `~/.claude/projects/*/*.jsonl` read-only and `session.py` supports `CLAUDE.md` as an `AGENTS.md` fallback | no |
| Codex (`codex`) | none | Competing harness; `freehand stats` reads `~/.codex/sessions/**/rollout-*.jsonl` read-only | no |
| Antigravity (`agy`) | none | Competing harness; no native integration | no |
| OpenCode (`opencode`) | none | Competing harness; no native integration | no |
| OMP (`omp`) | none | Competing harness; no native integration | no |
| Other agents | partial | Standalone CLI/runtime (`src/freehand/runtime/`); exposes ACP v1 over stdio (`freehand acp`) for Zed/JetBrains/ACP clients; Harbor benchmark adapter (`integrations/harbor.py`); shares `AGENTS.md` / `SKILL.md` conventions | yes (CLI + runtime offline only; `acp` failed offline missing `prompt_toolkit`) |

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | neutral | Vendor reports higher scores on 5 benchmarks with frontier models (GPT-6-astra, Claude Opus 5.5, Gemini 4 Carbon) and *lower* scores on weaker models; not measured hands-on here (no live API key). |
| Speed | + | Tiny ~386-token headless system+tool surface reduces prompt overhead, and vendor reports 17–62% faster task completion in a controlled rerun (unverified here). |
| Maintainability | + | Clean, well-structured Python codebase; stdlib-only core runtime with explicit ADR-like docstrings and strong separation between human UI and model loop. |
| Safety | - | Zero built-in sandbox or approval prompts; commands run directly with user permissions and full env inheritance by default (mitigated only partly by `shell_environment_policy`, repo-trust gating, `_NoRedirect`, and `pre_bash` hooks). |
| Cost Efficiency | + | Built-in 52-model meter, cache accounting, `max_cost_usd` guard, and minimal prompt overhead; vendor reports 45% lower mean cost vs first-party harnesses (watch `cache_keepalive_s: 240` paid refreshes on long Anthropic commands). |
| Verifiability | + | Out-of-band lossless `trace/<id>/{blobs,requests}.jsonl`, per-turn `journal.jsonl`, saved full outputs in `log/outputs/`, and `freehand trace` make every prompt, context edit, and tool result inspectable post-hoc. |

## Verdict

**CONDITIONAL** — `adopt-if: containerized-frontier-model-harness`

`microsoft/FreeHand` is a remarkably clean, MIT-licensed reference implementation of the "minimal harness + model-managed context" idea, with strong security hygiene around credentials, redirects, repo trust, and localhost serving, plus excellent trace/cost observability. However, it is **Alpha (v0.1.6)**, has **zero built-in sandboxing or approval prompts** (inheriting all env secrets into `bash` by default), sends paid Anthropic cache-keepalive requests during long commands unless disabled, and only pays off with frontier models — so it should not replace `claude`, `codex`, `opencode`, or `omp` on the open host.

Adopt FreeHand **only if** you run it inside a container or VM with a frontier model, configure `shell_environment_policy` (e.g., `ignore_default_excludes: false`), and explicitly set `cache_keepalive_s` if cost-sensitive on Anthropic. It is also the clear MIT-licensed alternative to evaluate before considering the unmaintained, no-license [pi-freehand](https://github.com/seandavi/pi-freehand).

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [FreeHand](https://github.com/microsoft/FreeHand) | harness | Minimal MIT coding-agent harness from Microsoft Research — ~200-word prompt, single `bash` tool, model-edited `transcript.json`, per-turn cost/context meter, and lossless out-of-band trace (stdlib runtime + CLI/web/beta desktop/ACP v1; no sandbox) | Heavy harnesses prescribe prompts, 20+ tools, and auto-compaction before seeing the task, adding overhead and limiting frontier models' own execution and context strategies | pi, pi-freehand, aider, opencode, deepseek-harness, mini-harness |
