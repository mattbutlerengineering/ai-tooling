# Evaluation: mlflow

**Repo:** [mlflow/mlflow](https://github.com/mlflow/mlflow)
**Stars:** 29,692 | **Last updated:** 2026-12-24 (pushed) | **License:** Apache-2.0
**Last verified:** 2026-12-23
**Dev loop stage:** Outer Loop (Observability & Evals)
**Layer:** Infrastructure
**Agents / harnesses:** claude, codex, opencode, other (agnostic via OTLP/CLI/SDK)

---

## What it does

Apache-2.0 MLOps and AI engineering platform (by Databricks, `v3.19.1.dev0` at HEAD `d7fa590`) that now ships a substantial **AI agent tracing, evaluation, prompt/skill registry, and MCP observability** stack alongside classic ML experiment tracking.

For this evaluation we focused specifically on **AI agent tracing, evals, and observability** (`mlflow/tracing/`, `mlflow/genai/`, `mlflow/mcp/`, `mlflow/server/otel_api.py`, and `libs/typescript/integrations/`) compared against `langfuse` and `opik`. Mechanically, MLflow splits the surface into:
- A lightweight tracing SDK (`libs/tracing/pyproject.toml`, package `mlflow-tracing`, no heavy ML deps — only `cachetools`, `databricks-sdk`, `opentelemetry-{api,proto,sdk}`, `packaging`, `protobuf`, `pydantic`).
- An OTLP/HTTP trace ingestion endpoint (`mlflow/server/otel_api.py`) backed by 12 modular translators (`mlflow/tracing/otel/translation/`), including `OpenInferenceTranslator`, `LangfuseTranslator`, `ClaudeCodeTranslator`, `GeminiCliTranslator`, `GenAiTranslator`, `TraceloopTranslator`, `VercelAITranslator`, and `VoltAgentTranslator`.
- GenAI evaluation, judges, scorers, prompt/agent optimization (`dspy`, `gepa`, `simba`, `memalign`), online scoring, and datasets under `mlflow/genai/`, plus wrappers for `ragas`, `deepeval`, `phoenix`, `trulens`, `guardrails`, and `google_adk`.
- Single-process tracking server defaulting to local SQLite (`sqlite:///mlflow.db`) and `./mlartifacts` — lighter self-hosting than multi-service stacks (`langfuse`, `opik`).
- First-party coding-agent TypeScript integration packages in `libs/typescript/integrations/` (`@mlflow/claude-code`, `@mlflow/codex`, `@mlflow/opencode`, `@mlflow/gemini`, `@mlflow/qwen-code`, `@mlflow/mlflow-openclaw`), a Claude Code plugin marketplace descriptor (`.claude-plugin/marketplace.json`), and an optional MCP server (`mlflow/mcp/`, `/mcp` over Streamable HTTP).

## How we tested it

**Evidence:** REVIEW

**Source-grounded review — not run hands-on.** We cloned `mlflow/mlflow` at `/tmp/eval-drain/mlflow` (commit `d7fa590`, shallow/grafted HEAD) and audited its source code, package manifests, security middleware, telemetry client, auth defaults, and coding-agent integrations. We did **not** start the MLflow tracking server, ingest live OTLP spans, run LLM-as-a-judge scorers, or install packages from PyPI/npm (offline sandbox Python 3.14.6 lacks `opentelemetry`, `pydantic`, `fastapi`, `sqlalchemy`, `packaging`, `flask`, `click`, `fastmcp`, and `pytest`; only `requests 2.34.2` is present).

Offline syntax check executed in an isolated `HOME=/tmp/eval-drain/home-mlflow`:

```bash
HOME=/tmp/eval-drain/home-mlflow python3 --version
# Python 3.14.6

HOME=/tmp/eval-drain/home-mlflow python3 -c "
import py_compile, pathlib
base = pathlib.Path('/tmp/eval-drain/mlflow/mlflow')
ok = fail = 0
for sub in ['tracing', 'genai', 'mcp', 'telemetry', 'assistant']:
    for p in (base / sub).rglob('*.py'):
        try:
            py_compile.compile(str(p), doraise=True)
            ok += 1
        except Exception as e:
            fail += 1
            print('FAIL:', p, e)
print(f'total compiled: ok={ok} fail={fail}')
"
# total compiled: ok=349 fail=0
```

We also checked targeted module compilation (`14/14` core tracing/telemetry/server/MCP/credentials files passed `py_compile`). No runtime tests or benchmarks were executed, so latency, memory, UI usability, and judge accuracy are **unmeasured**. Note that `pyproject.toml` declares `requires-python = ">=3.11"` (we only syntax-checked under 3.14.6).

## Safety Gate audit

1. **Telemetry defaults — OPT-OUT (enabled by default on releases):**
   - `mlflow/telemetry/utils.py` (`is_telemetry_disabled()`) enables telemetry by default on released versions. It disables only when `MLFLOW_DISABLE_TELEMETRY=true`, `DO_NOT_TRACK=true|1`, a CI env var is set (`CI`, `GITHUB_ACTIONS`, `PYTEST_CURRENT_TEST`, etc.), or `Version(VERSION).is_devrelease` is true.
   - `mlflow/telemetry/installation_id.py` persists a UUID `installation_id` atomically to `$XDG_CONFIG_HOME/mlflow/telemetry.json` (default `~/.config/mlflow/telemetry.json`; `%APPDATA%\mlflow\telemetry.json` on Windows).
   - `mlflow/telemetry/utils.py` (`_detect_agent()`) inspects environment variables to record which coding agent drives the process (`AI_AGENT`, `CODEX_*`, `GEMINI_CLI`, `COPILOT_CLI`, `OPENCODE`, `CLINE_*`, `CLAUDECODE`/`CLAUDE_CODE`, `CURSOR_*`, `KIRO_AGENT_PATH`, `PI_CODING_AGENT`; skips Amp and `CLAUDE_CODE_IS_COWORK`).
   - `mlflow/telemetry/constant.py` fetches remote config from `https://config.mlflow-telemetry.io` (and CloudFront UI config endpoints). `mlflow/telemetry/client.py` forwards telemetry to the workspace endpoint when the tracking URI uses `databricks://`, `databricks-uc://`, or `uc://`.
   - Mitigation: set `MLFLOW_DISABLE_TELEMETRY=true` or `DO_NOT_TRACK=1` in any privacy-sensitive setup.

2. **Tracking server bind & auth defaults:**
   - Default network bind is `127.0.0.1:5000` (`mlflow/utils/cli_args.py`), safe for local single-user dev.
   - Security middleware (`mlflow/server/fastapi_security.py`, `mlflow/server/security_utils.py`) is **on by default**: `HostValidationMiddleware` (localhost, private RFC1918/4193 IP patterns, and `*.svc.cluster.local`), `CORSBlockingMiddleware` (blocks cross-origin state-changing API calls unless allowlisted), and `SecurityHeadersMiddleware` (`X-Content-Type-Options: nosniff`, configurable `X-Frame-Options`). Opting out requires `MLFLOW_SERVER_DISABLE_SECURITY_MIDDLEWARE=true`.
   - **Authentication is OFF by default**: `mlflow server` serves anonymously unless started with `--app-name basic-auth`. Positively, `mlflow/server/auth/basic_auth.ini` ships **no default admin password** and refuses to start against an empty auth DB unless `admin_password` or `MLFLOW_AUTH_ADMIN_PASSWORD` is supplied.
   - OTLP endpoint (`mlflow/server/otel_api.py`) enforces `MLFLOW_OTLP_MAX_SPANS_PER_REQUEST` (default `10000`), requires the `x-mlflow-experiment-id` header, and restricts stored client service names to `_KNOWN_SERVICE_NAMES` (`claude-code`, `codex_cli_rs`, `codex_vscode`, `gemini-cli`, `qwen-code`).

3. **SQLite & artifact storage:**
   - Default backend store is `sqlite:///mlflow.db` (falling back to `./mlruns` if an existing file store is present; `mlflow/cli/__init__.py`, `mlflow/store/tracking/__init__.py`). Default artifact destination is `./mlartifacts` (`mlflow/utils/cli_args.py`).
   - No encryption-at-rest for local SQLite or artifact directories. Traces capture function inputs/outputs by default (same caveat as `langfuse` and `opik`).

4. **Credential handling:**
   - `mlflow/utils/credentials.py` reads plaintext INI `~/.mlflow/credentials` (`username`/`password`) without checking or enforcing `0o600` file permissions.
   - `mlflow.login()` currently supports `backend="databricks"` only and writes plaintext `token` or `username`/`password` to `~/.databrickscfg` via `open(file_name, "w")` without setting restrictive `0o600` permissions.

5. **MCP & coding-agent integrations (`mlflow/genai/`, `mlflow/mcp/`, `mlflow/assistant/`):**
   - Server `/mcp` endpoint (`mlflow/mcp/http_server.py`) is **disabled by default** (`MLFLOW_SERVER_ENABLE_MCP=false`), restricts RPCs to an explicit `_ALLOWED_OPERATIONS` allowlist, validates path segments (`_path_id`), and strips `_RESERVED_HEADERS` (`cookie`, `origin`, `host`, `x-mlflow-internal-gateway-token`, `ASSISTANT_DELEGATION_HEADER`).
   - `mlflow/genai/mcp_tool_discovery.py` is **enabled by default** (`MLFLOW_ENABLE_MCP_TOOL_DISCOVERY=true`): registering an MCP server without explicit `tools` attempts an outbound HTTP/SSE/Streamable-HTTP scrape of the first URL in `server_json.remotes[]` (10 s timeout). No private/loopback/link-local IP SSRF blocklist was found in this module.
   - `mlflow/genai/skill_content/` ZIP fetching (`fetchers/zip.py`, `sources.py`, `archive.py`) enforces `http`/`https` only, rejects URL userinfo and credential query params, strips `~/.netrc` auth across redirects, closes redirect bodies before following, and caps download bytes, archive entry count (`10_000`), and decompression work (`64x` multiplier). No private/loopback/metadata (`169.254.169.254`) IP blocklist was found in `zip.py`/`sources.py` (`fetchers/oci.py` does implement `_is_loopback` for HTTPS enforcement).
   - Server Assistant (`mlflow/server/assistant/`, `mlflow/assistant/providers/`) has remote access **disabled by default** (`MLFLOW_ENABLE_REMOTE_ASSISTANT=false`). Both `ClaudeCodeProvider` and `CodexProvider` explicitly set `allows_remote_access = False` because they rely on host-side CLI credentials. When remote assistant is enabled and `docker` is on `PATH`, `assistant_sandbox_enabled()` defaults to Docker sandboxing; locally it spawns host subprocesses. When `basic-auth` is active, `identity.py` rejects anonymous Assistant requests with HTTP 401.

## What worked (source-grounded)

- **Clean Apache-2.0 license with real governance** (`LICENSE.txt`, Databricks copyright), avoiding `langfuse`'s unresolved `NOASSERTION` mixed-license question.
- **Lightweight tracing SDK split** (`libs/tracing/pyproject.toml`, `mlflow-tracing`) avoids pulling `scikit-learn`/`scipy`/`pandas`/`matplotlib` into instrumented apps.
- **Best-in-tree OTel interoperability:** 12 built-in span translators including `OpenInferenceTranslator` (layering directly atop `openinference`), `LangfuseTranslator` (accepts `langfuse.observation.*` attributes), `ClaudeCodeTranslator`, `GeminiCliTranslator`, `TraceloopTranslator`, `VercelAITranslator`, and `VoltAgentTranslator`.
- **Single-process self-hosting option:** `sqlite:///mlflow.db` + `127.0.0.1:5000` with security middleware enabled by default, vs. multi-container backends for `langfuse` and `opik`.
- **Rich GenAI eval surface:** built-in scorers, custom/structured judges, judge optimizers (`dspy`, `gepa`, `simba`, `memalign`), online scoring, and first-party adapters for `ragas`, `deepeval`, `phoenix`, and `trulens`.
- **First-party coding-agent packages** in-tree for Claude Code, Codex, OpenCode, Gemini, Qwen Code, and OpenClaw, plus `mlflow traces` CLI (`search`, `get`, `delete`, `log-feedback`, `log-expectation`) and `/mcp` Streamable HTTP.
- **Clean Python syntax check:** 349/349 `.py` files across `tracing`, `genai`, `mcp`, `telemetry`, and `assistant` passed `py_compile` under Python 3.14.6.

## What didn't work or surprised us

- **Opt-out telemetry enabled by default on releases**, including coding-agent env-var detection and a persistent `~/.config/mlflow/telemetry.json` installation ID — requires explicit `MLFLOW_DISABLE_TELEMETRY=true` or `DO_NOT_TRACK=1` for strict local-only workflows.
- **Auth is off by default on `mlflow server`** (safe while bound to `127.0.0.1`, dangerous if someone passes `--host 0.0.0.0` without `--app-name basic-auth`).
- **Plaintext credential files without `0o600` enforcement** (`~/.mlflow/credentials`, `~/.databrickscfg` written by `mlflow.login()`).
- **No SSRF IP blocklist** found in `mlflow/genai/mcp_tool_discovery.py` (enabled by default on `register_mcp_server`) or `mlflow/genai/skill_content/fetchers/zip.py`.
- **Heavy full-package dependency footprint:** `pyproject.toml` for `mlflow` still pulls `scikit-learn`, `scipy`, `pandas`, `matplotlib`, `pyarrow`, `docker`, `databricks-sdk`, `Flask`, `FastAPI`, `SQLAlchemy`, and `alembic` together — you must deliberately target the `mlflow-tracing` package (not full `mlflow`) when you only want tracing.
- **Overlap positioning vs. catalog peers:**
  - vs. **`langfuse`** (`discovery-log`, `RUN`, `NOASSERTION` license): MLflow is Apache-2.0, simpler to self-host locally (SQLite), ships native coding-agent integrations and a `LangfuseTranslator`, and includes ML experiment tracking + prompt/judge optimization. `langfuse` remains a more focused LLM-engineering UI, though its runtime server and license are not yet resolved here.
  - vs. **`opik`** (`discovery-log`, `RUN`, Apache-2.0): Both are Apache-2.0 with tracing + evals + optimization. MLflow wins on ecosystem breadth, OpenInference/Langfuse/coding-agent translators, and SQLite local server; Opik is focused purely on GenAI apps without classic-ML baggage.
  - vs. **`openinference`** (`discovery-log`, `SOURCE-ONLY`, Apache-2.0): Complementary, not competing — MLflow consumes OpenInference spans directly via `OpenInferenceTranslator`.
  - vs. **`ccusage`** (`ADOPT`, `MEASURED`) and **`abtop`** (`CONDITIONAL`, `MEASURED`): Different layer — zero-server local coding-agent cost/session monitoring. MLflow requires running a server or backend store and is overkill if you only want local CLI token/cost tracking.
- **Not exercised at runtime:** no install from PyPI/npm was performed or verified in this offline sandbox, and no live tracing/UI/eval run was conducted.

## Agent / harness compatibility

| Agent / harness | Support | Integration / lock-in | Tested here? |
|-----------------|---------|-----------------------|--------------|
| Claude Code (`claude`) | native | First-party TS package `libs/typescript/integrations/claude-code` (`@mlflow/claude-code`), `.claude-plugin/marketplace.json`, `ClaudeCodeTranslator` for `claude_code.*` OTel spans, `ClaudeCodeProvider` (local-only) in `mlflow/assistant/`, plus optional `/mcp` server | no |
| Codex (`codex`) | native | First-party TS package `libs/typescript/integrations/codex` (`@mlflow/codex`), `_KNOWN_SERVICE_NAMES` (`codex_cli_rs`, `codex_vscode`), `CodexProvider` (local-only) in `mlflow/assistant/`, plus optional `/mcp` server | no |
| Antigravity (`agy`) | partial | No first-party `agy` package or translator found in-tree; works via generic OTLP/HTTP (`x-mlflow-experiment-id`), `mlflow traces` CLI, or optional `/mcp` server | no |
| OpenCode (`opencode`) | native | First-party TS package `libs/typescript/integrations/opencode` (`@mlflow/opencode`), `_detect_agent()` recognizes `OPENCODE`, plus optional `/mcp` server | no |
| OMP (`omp`) | partial | No first-party `omp` package or translator found in-tree; works via generic OTLP/HTTP, `mlflow traces` CLI, or optional `/mcp` server | no |
| Other agents | native / agnostic | First-party TS packages for `gemini` (`GeminiCliTranslator`), `qwen-code`, and `openclaw`; Python autolog for 17+ agent/LLM frameworks; vendor-neutral OTLP/OpenInference/Langfuse span ingestion and standalone `mlflow traces` CLI | no |

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | + | Eval harness, built-in/custom judges, datasets, and `ragas`/`deepeval`/`phoenix`/`trulens` adapters support systematic regression checks on agent outputs (unmeasured at runtime). |
| Speed | neutral | Full `mlflow` install is heavy; `mlflow-tracing` trims deps, and async export queue batches spans, but runtime overhead was not measured here. |
| Maintainability | + | Single Apache-2.0 platform with SQLite local default, `OpenInferenceTranslator`, and `LangfuseTranslator` avoids vendor lock-in and reduces multi-container ops vs. `langfuse`/`opik`. |
| Safety | neutral | Strong defaults on localhost bind, security middleware, no default admin password, disabled `/mcp` & remote assistant, and hardened ZIP extraction — offset by opt-out telemetry, auth-off default, unhardened `~/.mlflow/credentials`/`~/.databrickscfg` file modes, and missing SSRF IP blocklists on MCP tool discovery and ZIP fetching. |
| Cost Efficiency | + | Apache-2.0 self-hostable on local SQLite with no cloud seat fees and built-in token/cost span tracking (`CostKey`, `TokenUsageKey`); runtime cost savings unmeasured. |
| Verifiability | + | Structured traces, assessments, expectations, `mlflow traces` CLI (JSON/JSONL output), and `/mcp` query tools make agent runs inspectable and machine-checkable after the fact (UI not exercised). |

## Verdict

**CONDITIONAL** — `adopt-if: permissive-license-required-or-already-running-mlflow`

Prefer **`mlflow`** (specifically `mlflow-tracing` + local SQLite tracking server, with `MLFLOW_DISABLE_TELEMETRY=true`) over **`langfuse`** when you need an **Apache-2.0-verified**, single-process self-hosted agent tracing/eval backend without Docker/Postgres/ClickHouse ops, already use MLflow for ML experiments, or want first-party in-tree integrations for `claude`, `codex`, and `opencode` plus OpenInference and Langfuse span translators. It avoids single-harness lock-in across our multi-agent fleet via generic OTLP, `OpenInferenceTranslator`, the `mlflow traces` CLI, and optional `/mcp`.

Do **not** replace `ccusage` (`ADOPT`) or `abtop` (`CONDITIONAL`) with MLflow for zero-server local coding-agent cost/session monitoring. Because this is a `REVIEW`-only source audit (not exercised live), a follow-up hands-on comparison running `mlflow` vs. `langfuse` and `opik` (with `MLFLOW_DISABLE_TELEMETRY=true` and `mlflow-tracing` + SQLite server) is needed before promoting any member of the self-hosted agent observability cluster to `ADOPT`.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [mlflow](https://github.com/mlflow/mlflow) | platform | Apache-2.0 ML and AI engineering platform with lightweight `mlflow-tracing` SDK, OTLP/OpenInference/Langfuse span translators, GenAI evals/judges/optimizers, SQLite local server, optional `/mcp`, and first-party coding-agent integrations (`claude`, `codex`, `opencode`, `gemini`, `qwen-code`) | Need self-hostable, permissively licensed agent tracing, evals, and observability without multi-container infra or vendor lock-in | langfuse, opik, openinference, abtop, ccusage |
