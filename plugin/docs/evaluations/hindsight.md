# Evaluation: Hindsight

**Repo:** [hindsightai/hindsight](https://github.com/hindsightai/hindsight)
**Stars:** 76,018 | **Last updated:** 2026-12-23 | **License:** MIT
**Last verified:** 2026-12-23
**Dev loop stage:** Reflect
**Layer:** Infrastructure

---

## What it does

Postgres-backed agent memory server (MIT) with retain/recall/reflect, knowledge pages, MCP, and a 24-harness coding-agent wrapper.

Hindsight (formerly Vectorize) runs as a self-hosted Docker/bare-metal/embedded-Postgres (`pg0` + `pgvector`) server or managed cloud service (`api.hindsight.ai`), exposing REST, Python/Node/Go SDKs, and per-bank Streamable HTTP MCP endpoints (`/mcp/{bank_id}/`). Its API centers on three operations: `retain` (stores content and, when an LLM provider is configured, extracts facts, entities, and temporal links), `recall` (parallel semantic + BM25 + graph + temporal retrieval with RRF merge and cross-encoder reranking under a token budget), and `reflect` (synthesizes consolidated observations and living Markdown "pages"). Its companion npm package (`@vectorize-io/hindsight-coding-agents`) installs native lifecycle hooks (`SessionStart`, `UserPromptSubmit`, `Stop`) and a 9-tool MCP server across 24 coding-agent harnesses, including Claude Code, Codex CLI, Antigravity CLI (`agy`), and OpenCode.

## How we tested it

**Evidence:** MEASURED

**Two isolated hands-on measured passes on macOS arm64 (never touching real user harness configs `~/.claude`, `~/.codex`, `~/.gemini`, or `~/.engram`):**

1. **Pass 1 — Chunk-only local retrieval (`llm_provider="none"`):** Installed `hindsight-all==1.4.1` into an isolated Python 3.13 venv (`/tmp/eval-hindsight/.venv`) and `@vectorize-io/hindsight-coding-agents@0.10.1` into `/tmp/eval-hindsight/npm`, isolated under `HOME=/tmp/eval-hindsight/fakehome`. Exercised embedded Postgres (`pg0` + `pgvector`), `BAAI/bge-small-en-v1.5` embeddings, and `hindsight-ai/hs-rerank-1` cross-encoder reranking with zero LLM calls (`HINDSIGHT_API_RETAIN_EXTRACTION_MODE=chunks`).
2. **Pass 2 — Keyed/subscription LLM bake-off (`#885`, `llm_provider="openai-codex"`, `llm_model="gpt-5.6-luna"`):** Installed fresh `hindsight-all==1.4.1` + `@vectorize-io/hindsight-coding-agents` into `/tmp/eval-hindsight-885` with isolated `HOME`/`CODEX_HOME`/`HF_HOME` and a read-only copy of `~/.codex/auth.json` (JWT valid for 77.1h, no token refresh/rotation). Ran the exact same 20-decision / 25-query fixture (10 Keyword, 10 Paraphrase, 5 Synonym) plus a planted contradiction update, 3 `reflect` synthesis prompts, and direct invocation of `codex-sessionstart-hook.js` against the live isolated server.

Scope disclosures: `claude-mem`'s live 20K-obs store was not re-run on the synthetic 20-fact fixture (Claude Code plugin is coupled to `~/.claude-mem/claude-mem.db`); `engram` numbers are from our earlier `MEASURED` run of `v1.20.0` on the same 20-decision / 25-query design. Vendor-published LongMemEval benchmarks are not verified here.

```text
=== Pass 1: Cold footprint & chunk-only (llm_provider="none") ===
/tmp/eval-hindsight/.venv  -> 2.1G (222 packages incl. claude-agent-sdk 144.5MiB, torch 119.2MiB,
                              mlx-metal 78.6MiB, litellm 44.2MiB, pg0-embedded 31.8MiB)
fakehome/hf                -> 391M (BAAI/bge-small-en-v1.5 + hindsight-ai/hs-rerank-1)
fakehome/.pg0              -> 135M (empty embedded PostgreSQL instance)
/tmp/eval-hindsight/npm    ->  21M (@vectorize-io/hindsight-coding-agents@0.10.1)
total cold footprint       -> ~2.65G

# First-boot timeout bug (default timeout=30.0s)
HindsightServer ERROR (RuntimeError): Server failed to start within 30.0 seconds  # downloading 391M HF models
# Warm start (HF_HUB_OFFLINE=1, timeout=120.0s): first migrated 10.36s | warm 6.17s
# Chunk-only retain: 0.10s + 0.70s (~37 ms/fact, 0 LLM tokens)
# Chunk-only recall: K 10/10 @1 (10/10 @3) | P 7/10 @1 (9/10 @3) | S 3/5 @1 (4/5 @3)
#   ALL: hit@1=20/25 hit@3=23/25 med=67.1ms max=115.2ms (bm25=0, graph=0)
#   Misses (@3): db-migrations (P), secrets-mgmt (S)
# Bank isolation: otherbank -> HTTP 404 (empty) / leaked_evalproj=0 (populated)
# Reflect (provider=none): HTTP 400 "Reflect requires an LLM provider..."
# coding-agents MCP tool surface (dist/mcp-server.js) -> 9 tools:
#   hindsight_capture_initiative, hindsight_diagnose, hindsight_ingest_document,
#   hindsight_list_pages, hindsight_read_page, hindsight_recall, hindsight_reflect,
#   hindsight_search_pages, hindsight_sync_status

=== Pass 2: Live LLM bake-off (openai-codex / gpt-5.6-luna, #885) ===
Codex LLM verified: gpt-5.6-luna | cold boot (incl. HF download): 34.21s
Retain 20 facts: total=75.8s | med=3.52s | max=6.64s (~95x slower than chunk-only)
Bank stats: total_nodes=40 (20 world, 20 observation), total_links=217 (190 temporal, 23 semantic, 4 entity)
Recall 4-way: K 10/10 @1 (10/10 @3) | P 9/10 @1 (9/10 @3) | S 3/5 @1 (5/5 @3)
  ALL: hit@1=22/25 (88%) hit@3=24/25 (96%) med=187.0ms max=209.2ms
  Component retrieval logs: semantic=40, bm25=1..11 (active on 23/25 queries), graph=0 (only 4 entity links)
  Misses (@3): feature-flags (P: "how do we turn off a broken release without redeploying")
Keyword baseline (Pass 2 run): K 10/10 @1 (10/10 @3) | P 5/10 @1 (6/10 @3) | S 1/5 @1 (2/5 @3)
  ALL: hit@1=16/25 hit@3=18/25 med=0.061ms

# Contradiction update ("migrated away from Redis sessions to stateless signed JWTs, 1-hour TTL")
retain: 4.19s
recall("how do we store user login sessions now"):
  #1 "Server-side sessions are stored in Redis."
  #2 "[redis-sessions] Use server-side sessions stored in Redis with a 24-hour sliding TTL..."
  #3 "Sessions were migrated away from Redis sessions to stateless signed JWTs with a 1-hour TTL..."

# Reflect (3 synthesis prompts, openai-codex / gpt-5.6-luna)
"How do we handle sessions right now? Are there any conflicting decisions?" -> 24.69s, 1784 chars
  (Explicitly detected conflict: "Yes. The two session-storage statements conflict directly...")
"Summarize our reliability and retry rules for outbound HTTP calls."       -> 15.73s, 1133 chars (grounded)
"What security controls apply to secrets, CORS, and file uploads?"         -> 15.05s,  576 chars (grounded)
Background queue at shutdown: 5 auto-queued refresh_mental_model tasks (knowledge:{feature-work,decision,component,concept,convention})

# Live SessionStart hook overhead (codex-sessionstart-hook.js against running server)
rc=0 | wall=331.2ms | stdout=4527 bytes (~1132 tokens est. at chars/4)
```

## Head-to-head comparison (`#885`)

| System | Corpus / Mode | `hit@1` (25q) | `hit@3` (25q) | Recall Latency | Retain / Write | MCP Tools | Footprint | Contradiction Handling |
|--------|---------------|---------------|---------------|----------------|----------------|-----------|-----------|------------------------|
| **Hindsight (LLM)** | `openai-codex` / `gpt-5.6-luna` | **22/25** (K10/P9/S3) | **24/25** (K10/P9/S5) | `187.0 ms` med (`209.2` max) | `3.52s` med/fact (`75.8s`/20) | 9 (24 harnesses) | ~2.65 GB cold | Recall kept old #1/#2 + new #3; **`reflect` explicitly flagged conflict** |
| **Hindsight (chunk-only)** | `llm_provider="none"` | 20/25 (K10/P7/S3) | 23/25 (K10/P9/S4) | `67.1 ms` med (`115.2` max) | `~37 ms`/fact (`0.8s`/20) | 9 (24 harnesses) | ~2.65 GB cold | None (`reflect` returns HTTP 400) |
| **Keyword baseline** | OR token overlap (Pass 2) | 16/25 (K10/P5/S1) | 18/25 (K10/P6/S2) | `0.061 ms` med | n/a | n/a | 0 | None |
| **engram (`v1.20.0`)** | Go binary, SQLite FTS5 (AND) | 10/25 (K10/P0/S0) | 10/25 (K10/P0/S0) | `~300 ms` CLI spawn | `~0.32s`/fact (`6.37s`/20) | 18 (agent profile) | Single binary | Save-time `contested by ... (pending)` flag |
| **claude-mem (`ADOPT`, STACK)** | Live DB (`20,772` obs, `103K` Chroma) | not run on 20q fixture | not run on 20q fixture | SQLite FTS5 + Chroma | Background bun worker | 20 (Claude Code) | ~575 MB populated | Not built in |

### `reflect` vs `skills`' `kb_harvest.py` (ADR-0078)

| Dimension | Hindsight `reflect` / knowledge pages | `kb_harvest.py` (ADR-0078) |
|-----------|---------------------------------------|----------------------------|
| Mechanism | LLM synthesis (`15.0–24.7s` per call + auto-queued `refresh_mental_model` background tasks) | Deterministic read-only JSONL transcript miner (fail→edit→pass arcs, recurring errors, human corrections) |
| Cost & speed | Burns LLM tokens on every retain/reflect/page refresh | Zero LLM tokens, sub-second |
| Signal & drift risk | Strong semantic conflict detection and readable prose summaries; unverified background pages can drift silently unless human-promoted | Narrower mechanical signal, zero hallucination risk, never writes files — human promotes every KB entry |

**Takeaway:** `reflect` complements rather than replaces `kb_harvest.py` — use `kb_harvest.py` as the zero-cost deterministic evidence source and treat `reflect` output strictly as reviewable candidates, not authoritative repo docs.

## Test design

- **Task/corpus:** 20 planted engineering decisions (auth tokens, retry policy, pagination, money-as-cents, deploy freeze, CI cache bug, Redis sessions, correlation ID, rate limit, soft delete, feature flags, DB migrations, idempotency, timeouts, observability, uploads, timezone, CORS, secrets, rollback) plus 1 contradiction update retained into an isolated bank. 25 recall queries: 10 keyword (`K`), 10 paraphrase (`P`), 5 synonym-only (`S`).
- **Baseline:** flat stopword-filtered keyword-overlap scan over the same 20 decisions (OR token intersection), plus Pass 1 chunk-only Hindsight and prior `engram v1.20.0` `MEASURED` results on the same design.
- **Metrics:** `hit@1` and `hit@3` by tier and overall, retain/recall/reflect wall-clock latency, active retrieval channels (`semantic`/`bm25`/`graph`), contradiction behavior, `codex-sessionstart-hook.js` stdout bytes and estimated tokens (`chars/4`), cold install disk footprint, and MCP tool count.
- **Reproduce:** `uv venv /tmp/eval-hindsight-885/.venv --python python3 && uv pip install --python /tmp/eval-hindsight-885/.venv/bin/python hindsight-all`; start `HindsightServer(llm_provider="openai-codex", llm_model="gpt-5.6-luna", db_url="pg0://eval-hindsight-885", mcp_enabled=True).start(timeout=180.0)` under isolated `HOME`/`CODEX_HOME`/`HF_HOME`; retain the 20 decisions, run the 25 queries with `trace=True`, retain the Redis→JWT contradiction, run 3 `reflect` calls, and pipe a synthetic `SessionStart` JSON payload into `node dist/codex-sessionstart-hook.js` with `HINDSIGHT_API_URL` and `HINDSIGHT_BANK_ID`. Scratch directory was removed completely afterward.

## What worked

- **Best measured recall in our catalog bake-offs:** LLM mode reached **22/25 `hit@1` (88%)** and **24/25 `hit@3` (96%)**, lifting paraphrase `hit@1` from `7/10 → 9/10` and synonym `hit@3` from `4/5 → 5/5` over chunk-only mode, and decisively beating both keyword scan (`16/25`, `18/25`) and `engram` (`10/25`, `10/25`).
- **`bm25` fusion activates under LLM mode:** `bm25=1..11` hits fired on 23/25 queries (vs `bm25=0` in chunk-only mode).
- **Subscription passthrough works cleanly with zero extra API key:** `openai-codex` / `gpt-5.6-luna` verified immediately from `auth.json` with no separate OpenAI Platform billing key required.
- **`reflect` caught the planted contradiction accurately:** all 3 synthesis responses were factually grounded with zero hallucinations observed, and the session-handling query explicitly flagged the direct conflict between Redis sessions and stateless JWTs.
- **Clean multi-bank isolation & compact multi-harness surface:** 9 MCP tools across 24 harnesses (vs 20 for `claude-mem`, 18 for `engram`), strict bank boundaries (`otherbank` leaked `0` facts).

## What didn't work or surprised us

- **Heavy cold footprint (~2.65 GB) and slow LLM ingestion/synthesis:** `retain` took `75.8s` for 20 facts (`3.52s` median, `6.64s` max — ~95× slower than chunk-only's `~37 ms/fact`); `reflect` took **`15.05–24.69s`** per call and automatically queued 5 background `refresh_mental_model` LLM tasks (`feature-work`, `decision`, `component`, `concept`, `convention`).
- **`SessionStart` hook injects ~1,132 tokens on every session start:** `codex-sessionstart-hook.js` exited `0` in `331.2 ms` emitting `4,527 bytes` (`~1,132` estimated tokens) of `<hindsight_pages>` instructions/context before the user types a prompt.
- **Recall did not suppress the superseded decision:** after retaining the Redis→JWT migration, `recall` ranked the old Redis statements at `#1` and `#2` and the newer JWT update at `#3` (requiring `reflect` to reconcile the contradiction).
- **Graph channel stayed empty on a small corpus:** `graph=0` across all 26 recall traces despite `217` links (`190 temporal`, `23 semantic`, `4 entity`).
- **First-boot timeout trap & local daemon requirement:** default `timeout=30.0s` fails while downloading the 391 MB HF models; embedded `pg0` also requires localhost TCP and warm startup takes `6.17s`.

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | + | Measured: `22/25` `hit@1` and `24/25` `hit@3` with `openai-codex` (vs `20/25`, `23/25` chunk-only; `16/25`, `18/25` keyword; `10/25`, `10/25` `engram`). `reflect` explicitly caught the Redis→JWT conflict; `recall` still ranked the old fact above the new one. |
| Speed | mixed | Recall is interactive (`187.0 ms` med LLM / `67.1 ms` chunk-only), `SessionStart` hook took `331.2 ms`, but LLM `retain` (`3.52s` med/fact), `reflect` (`15–25s`), and warm boot (`6.17s`) are slow. |
| Maintainability | mixed | Compact 9-tool MCP surface across 24 harnesses reduces per-harness wiring, but `hindsight-all` carries 222 Python deps (~2.65 GB cold) plus an embedded Postgres daemon and background mental-model refresh worker. |
| Safety | neutral | MIT licensed, strict bank isolation (`otherbank` leaked `0` facts), and works with subscription OAuth without extra API keys; ambient ingestion and LLM synthesis still send retained snippets to the configured LLM provider. |
| Cost Efficiency | mixed / − | Zero extra API key via `openai-codex`, yet `retain` triggers per-fact LLM extraction, `reflect` consumes 15–25s LLM calls + 5 auto-queued mental-model refreshes, and `codex-sessionstart-hook.js` adds `~1,132` tokens per session start. |
| Verifiability | mixed | Recalled facts preserve source statements and bank boundaries, and `reflect` flagged contradictions accurately; however, auto-refreshed knowledge pages are LLM-generated and not git-verified like `kb_harvest.py` (ADR-0078) human-promoted docs. |

## Verdict

**CONDITIONAL** — `adopt-if:` you need cross-harness persistent memory beyond Claude Code (`agy`, `codex`, `opencode`, etc.), can accept a `~2.65 GB` local footprint + embedded Postgres daemon + `~1,132` tokens per `SessionStart` hook + background LLM synthesis cost (`openai-codex` or API key), and keep `reflect` pages strictly subordinate to human-promoted `docs/kb/` docs.

Do **not** replace `claude-mem` in `STACK.md` yet: while Hindsight LLM (`22/25 @1`, `24/25 @3`) clearly beat keyword scan (`16/25`), `engram` (`10/25`), and its own chunk-only mode (`20/25`), its ~4.6× heavier cold footprint, `3.52s`/fact LLM ingestion latency, `15–25s` `reflect` synthesis, `~1,132`-token `SessionStart` tax, and stale-over-new contradiction ranking in `recall` make it a targeted cross-harness upgrade rather than an unconditional replacement for `claude-mem` or zero-cost `kb_harvest.py` (ADR-0078).

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [Hindsight](https://github.com/hindsightai/hindsight) | tool | Postgres-backed agent memory server (MIT) with retain/recall/reflect, knowledge pages, MCP, and a 24-harness coding-agent wrapper | Coding agents forget decisions across sessions and harnesses; want isolated per-repo memory with semantic+reranked recall and synthesized pages | claude-mem, mem0, engram |
