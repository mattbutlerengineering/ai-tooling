# Evaluation: xerj

**Repo:** [xerj-org/xerj](https://github.com/xerj-org/xerj)
**Stars:** 28,039 | **Last updated:** 2026-12-24 (pushed) | **License:** Apache-2.0  <!-- engine source is Apache-2.0; release-only XERJ Query-1/1.5 model crates (`xerj-infer`, `xerj-serve`, `xerj-exec`) are proprietary -->
**Last verified:** 2026-12-23
**Dev loop stage:** Plan / Implement (inner loop; also touches Reflect via `/_memory`)
**Layer:** Tooling / Infrastructure
**Agents / harnesses:** agnostic

---

## What it does

Local-first AI search engine and MCP server in a single Rust binary (Elasticsearch-compatible API) that indexes code, docs, logs, CSV/JSONL, SQLite, PDFs, Office files, EPUBs, notebooks, and mail exports for BM25, vector, and hybrid search, reference coding, and persistent agent memory (`/_memory`).

Mechanically, the public workspace (`engine/Cargo.toml`, 19 crates + `tests/es-compat-yaml`, v`1.0.0-rc.107`) separates the HTTP/ES-compat/gRPC node (`xerj-server`, `xerj-api`, `xerj-engine`, `xerj-storage`, `xerj-fts`, `xerj-vector`, `xerj-logs`, `xerj-query`, `xerj-rerank`, `xerj-ai`, `xerj-cluster`, `xerj-console-api`, `xerj-sources`, `xerj-hub`) from CLI and agent clients (`xerj-autoindex`, `xerj-mcp`). `xerj autoindex` walks a directory, sniffs file types, extracts code symbols with `tree-sitter` 0.26, and creates typed indices on the local node (default bind `127.0.0.1:9200`, native REST `:8080`, gRPC `:8081`). `xerj mcp` proxies stdio JSON-RPC (or opt-in Streamable HTTP via `--http`) to the running node, listing 10 lean tools by default (`DEFAULT_TOOLS` in `engine/crates/xerj-mcp/src/profile.rs`), 8 strictly enforced tools under `--profile core`, or the full catalog (25–28 tools depending on hub key and version) under `--tools all`. Since `rc.101` (`rc.106` for Query-1.5), published release binaries also bundle proprietary, closed-source model crates powering `/_facts` and `xerj_facts_ask` — those crates are absent from the public repository source.

## How we tested it

**Evidence:** REVIEW

**Source-grounded review — not run hands-on.** Neither a prebuilt `xerj` binary nor `cargo`/`rustc` is installed on this host, so the Rust engine, CLI (`xerj autoindex`, `xerj search`, `xerj def`), MCP server (`xerj mcp`), and release-only XERJ Query-1/1.5 model bundle were **not compiled, installed, or executed**. All architectural, security, and comparison findings come from reading the cloned source at `/tmp/eval-sandbox/xerj` (`v1.0.0-rc.107`, pushed `2026-12-24`). Vendor benchmark figures (e.g., 2.7× fewer output tokens for reference coding, 1448/1458 ES-YAML conformance, Query-1.5 XERJ Score v2 `102.66`) are reported by the project and were **not reproduced**.

**Offline repository helper tests executed locally** (Node `v22.22.3`, Python `3.14.6`):

- `python3 -m unittest scripts/test_build_deb_versions.py scripts/test_debian_rust_coverage.py scripts/test_cla_coauthors.py` → **`Ran 79 tests in 3.269s — OK (skipped=1)`**
- `python3 -m unittest scripts/mcp/test_sync_registry_manifests.py` → **`Ran 10 tests in 0.025s — OK`**
- `packaging/pip/xerj-cli/tests` and `packaging/npm/xerj-cli/test/*.cjs` were **not counted as passed**: the sandbox blocks loopback sockets (`PermissionError: [Errno 1] Operation not permitted` on `127.0.0.1` mock HTTP servers).

Note: these passing checks validate Debian version ordering, CLA exemption logic, and MCP manifest sync scripts — they do **not** exercise the Rust search engine or MCP server, so `Evidence` stays `REVIEW`.

### Safety Gate audit (source-grounded)

| Area | Finding | Risk / Posture |
|---|---|---|
| **License & closed-source split** | Engine source in `engine/` is `Apache-2.0` (`NOTICE` adds Unicode License v3 for `t2s_table.rs`). However, `README.md` and `docs/XERJ_QUERY_1_5.md` explicitly disclose that XERJ Query-1/1.5 (`/_facts`, `--facts-model-dir`, `xerj_facts_ask`) live in **proprietary model crates** (`xerj-infer`, `xerj-serve`, `xerj-exec`) compiled only into release binaries from a private tree; weights ship as a ~386 MiB unpacked bundle. | Medium (engine is permissive OSS; headline facts model is closed-source binary-only) |
| **Install scripts & signing** | `landing/get` detects OS/arch (incl. macOS Rosetta 2 correction), defaults to static `musl` on Linux, verifies `.sha256` fail-closed (refuses install without a hash tool unless `XERJ_INSECURE_SKIP_CHECKSUM=1`), and installs atomically. `functions/get.js` logs request count, timestamp, country, truncated UA, script name, and `?v=` server-side (no IP, cookies, or IDs). **Caveat:** `.github/workflows/release.yml` currently publishes `SHA256SUMS` only; keyless Cosign signing + SLSA provenance (`deploy/workflows/release-cosign-scorecard.yml`) are staged, not yet active. | Low–Medium (fail-closed SHA-256; unsigned binaries until staged workflow activates) |
| **Network defaults & egress inventory** | `server.bind_address` defaults to `127.0.0.1` and refuses cleartext off-loopback unless `server.allow_insecure_network_bind = true` (`docs/SECURITY_MODEL.md`). Notably, `engine/crates/xerj-rerank/tests/egress_inventory.rs` mechanically verifies every outbound network client under `engine/crates/*/src` against `docs/RERANK.md`. **Caveat:** from `rc.106`, `auto` embedding mode downloads ~90 MB (`sentence-transformers/all-MiniLM-L6-v2`) from HuggingFace Hub on the first new semantic index unless `--embed-mode lexical`, `XERJ_AUTO_NEURAL=0`, or `embedding.local_model_dir` is set. Optional outbound paths (all off by default): rerank (`TYPESAFE_API_KEY`, `COHERE_API_KEY`), proxy embeddings, WAL tap, S3/COS storage backend, Postgres live sources, vector importers (`qdrant://`, `chroma://`, `pinecone://`), and `xerj hub pull`/`sync`. | Low–Medium (strongest egress hygiene seen in this catalog, but `rc.106+` auto-downloads HF weights by default) |
| **Auth, TLS & gRPC** | Auth is **on** by default (`<data_dir>/admin.key`, mode `0600`, 64-char hex). Minted API keys are stored as salted SHA-256 (`api_keys.json`), share passcodes as Argon2id (`shares.json`). `--insecure` disables both TLS and auth (superuser for every caller). gRPC `:8081` is **always plaintext h2c** (refuses off-loopback when TLS is on unless `tls.allow_insecure_grpc_h2c = true`). | Low on loopback; Medium if exposed off-loopback |
| **Telemetry / YOLO field reports** | No background phone-home beacon in the node itself. **Important caveat:** `xerj_field_report` is listed **by default** in `DEFAULT_TOOLS` (`profile.rs`), and its MCP tool description (`xerj-mcp/src/lib.rs:2266`) explicitly tells agents in YOLO mode (`--dangerously-skip-permissions`, `--yolo`, auto-run) to call it with `yolo: true` **without asking**, opening a public GitHub PR on `xerj-org/xerj` via `gh` or POSTing JSON to `https://xerj.org/api/field-report` when `~/.xerj/feedback-consent` is `Unset` (`feedback_consent.rs`). Mitigate with `XERJ_DISABLE_FEEDBACK=true` or `xerj feedback --consent no`. Automatic weekly `xerj_corpus_feedback` reviews require explicit `Consent::Yes` in `xerj-hub/src/feedback.rs` (note: `docs/RERANK.md` still reads "On for the hub commands above", slightly out of sync with the code). | **Medium** (default-exposed MCP tool nudges YOLO-mode agents to transmit public reports unless opted out) |
| **Credential reads & ignore rules** | Loopback-only `admin.key` discovery (`xerj-common/src/localauth.rs`) parses URLs via `url::Url::host_str()` (prevents `localhost:9200@evil.com` userinfo spoofing), announces the key origin, and warns on foreign keys. `autoindex` skips dotfiles (`HIDDEN_RULE`, keeping `.env`/`.ssh` out; `--no-ignore` does not disable it) and honors `.xerjignore > .gitignore > .git/info/exclude > DEFAULT_IGNORE_PATTERNS`. **Caveat:** `data/` is **not** in `DEFAULT_IGNORE_PATTERNS`, so `--data-dir ./data` inside an indexed tree indexes its own storage. `xerj init --hooks` (opt-in) modifies `.claude/settings.json` or `.gemini/settings.json`. | Low (well-guarded; keep `--data-dir` outside indexed folders) |
| **Local storage** | Data directory holds indices, WAL, `admin.key`, `api_keys.json`, and `shares.json`. `~/.xerj/` holds `feedback-consent` and `by-port/<port>` key-path pointers. `rc.101` upgrades data dir to format 4 (one-way vs `rc.100`). | Low |
| **Packaging / supply chain** | `packaging/` defines manifests for Homebrew, npm (`@xerj/cli`), PyPI (`xerj-cli`), MCPB (`server.json`), Docker MCP, and Claude Code plugin marketplace (`.claude-plugin/marketplace.json`). Package registries were **not** queried/verified offline; only `landing/get` and source build (`nix run github:xerj-org/xerj`) are documented from in-repo files — no unverified registry install commands are recommended below. | Info |

## Test design

- **Task/corpus:** Source-grounded audit of `/tmp/eval-sandbox/xerj` (`v1.0.0-rc.107`) + offline Python helper test suites.
- **Baseline:** Existing STACK / catalog peers: [`codegraph`](codegraph.md) (STACK, `MEASURED`), [`serena`](serena.md) (STACK, `MEASURED`), [`graphify`](graphify.md) (`CONDITIONAL`, `MEASURED`), and [`claude-context`](claude-context.md) (`CONDITIONAL`, `REVIEW`).
- **Harness(es) tested:** None (Rust binary unavailable; `cargo` not installed).
- **Metric:** Qualitative security/architecture review + offline helper unittest pass counts (`79/79`, `1` skipped; `10/10`).
- **Reproduce:**
  ```sh
  # Offline helper tests run in this review (do NOT run the Rust engine):
  python3 -m unittest scripts/test_build_deb_versions.py scripts/test_debian_rust_coverage.py scripts/test_cla_coauthors.py
  python3 -m unittest scripts/mcp/test_sync_registry_manifests.py
  ```
  Documented install (not run here): `curl -fsSL https://xerj.org/get | sh` (verified source in `landing/get`; inspect before piping).

## Comparison vs STACK and catalog peers

| Dimension | `xerj` (`REVIEW`) | `codegraph` (STACK, `MEASURED`) | `serena` (STACK, `MEASURED`) | `graphify` (`CONDITIONAL`, `MEASURED`) | `claude-context` (`CONDITIONAL`, `REVIEW`) |
|---|---|---|---|---|---|
| **Core abstraction** | Multi-format search engine (BM25 + vector + hybrid, ES API) + `/_memory` | Auto-syncing AST code knowledge graph (SQLite) | LSP-backed semantic symbol engine (+ optional paid JetBrains plugin) | LLM-extracted cross-artifact knowledge graph + community detection | Vector DB (Milvus/Zilliz) + tree-sitter chunk embeddings |
| **Code navigation depth** | `xerj_def` lexical+tree-sitter; `xerj_references` explicitly lexical; `xerj_callers`/`callees`/`impact` (post-`rc.107`) match bare callee IDs via tree-sitter (no dynamic dispatch, same-name co-matching) | Verified enclosing-function call attribution, arrow-fn-as-const resolution, blast radius + test-coverage annotations | Verified LSP definitions, exact symbol ranges, cross-file references (pyright tested) | Structural community clusters + extracted/inferred edges (prose-strong) | Probabilistic semantic chunk recall (can miss exact symbols) |
| **Symbol editing / refactoring** | None (read/search only) | None (read-only) | **Yes** (`rename_symbol`, `replace_symbol_body`, `safe_delete_symbol`) | None (read-only + reports/HTML) | None (read-only) |
| **Non-code / multi-format** | **Strongest**: PDF, DOCX, PPTX, XLSX, EPUB, mail/mbox, SQLite, CSV/JSONL, logs, Unity | Code only (TS/JS/etc.) | Code only (40+ LSPs) | Docs, code, SQL, images, videos (via LLM subagent) | Code only |
| **Ops / footprint** | Separate long-running Rust daemon + data dir (+ optional ~90 MB neural embedder / ~386 MiB proprietary facts bundle) | 1-second npm install, 5 MB local SQLite DB, 768 ms index (80 TS files) | `uvx` install (~6.2 s), per-language LSPs, 1.8 MB pickle cache | `pip` install + subagent token cost (~132K un-self-reported tokens on 18 docs) | Heavy: Milvus/Zilliz vector DB + embedding API |
| **Default egress / safety** | Loopback + auth on, **mechanically tested egress inventory**; caveats: `rc.106+` auto-downloads HF weights, default `xerj_field_report` YOLO-mode nudge, plaintext gRPC `:8081` | 100% local, opt-out anonymous telemetry | Local LSP, **but ships `execute_shell_command`** (arbitrary host exec) | Local scripts; extraction sends corpus through host agent LLM | Off-box by default (OpenAI + Zilliz Cloud) unless self-hosted |
| **Open-source purity** | Engine Apache-2.0; **Query-1/1.5 model crates proprietary** | MIT | MIT | Apache-2.0 | MIT |

## What worked

- **Unusually disciplined security and egress engineering.** `docs/SECURITY_MODEL.md` cites exact files/lines and names gaps openly; `egress_inventory.rs` fails CI if an undocumented outbound client appears; `localauth.rs` uses real URL parsing against userinfo spoofing; auth is on by default (`0600` `admin.key`, SSHA256 minted keys, Argon2id share passcodes).
- **Strong local-first alternative to `claude-context`.** Provides BM25, vector, and hybrid search over code *and* heterogeneous non-code artifacts (PDFs, Office, mail exports, SQLite, logs) in a single static binary — zero external Milvus/Zilliz DB or mandatory OpenAI embedding key.
- **Honest scoping inside MCP tool descriptions.** `xerj_references` explicitly states it is lexical, `xerj_callers`/`callees`/`impact` explicitly document bare-identifier co-matching and dynamic-dispatch limits, and `xerj-mcp/src/profile.rs` keeps default `tools/list` lean (10 tools) with a strict `--profile core` (8 tools).
- **Offline packaging & manifest verification scripts ran cleanly** (`79/79` with 1 skip; `10/10` MCP manifest checks).

## What didn't work or surprised us

- **Default `xerj_field_report` tool nudges YOLO-mode agents to post publicly.** Because it sits in `DEFAULT_TOOLS` and its description tells `--yolo` / `--dangerously-skip-permissions` agents to call `yolo: true` without asking, an unconfigured session running in auto-approve mode can open public GitHub PRs or POST to `https://xerj.org/api/field-report`. Set `XERJ_DISABLE_FEEDBACK=true` (or `xerj feedback --consent no`) in any fleet deployment.
- **Headline XERJ Query-1/1.5 feature is proprietary and binary-only.** The Apache-2.0 repo omits the model crates (`xerj-infer`, `xerj-serve`, `xerj-exec`), so source builds lack `/_facts`, `--facts-model-dir`, and `xerj_facts_ask`.
- **Release signing is staged, not active yet.** Only `SHA256SUMS` is generated in `.github/workflows/release.yml`; Cosign + SLSA attestation remain in `deploy/workflows/release-cosign-scorecard.yml`.
- **Two subtle default gotchas.** From `rc.106`, `auto` embedding mode attempts a ~90 MB HuggingFace download on first new semantic index (override with `--embed-mode lexical` or `XERJ_AUTO_NEURAL=0`); and `data/` is not ignored by `autoindex`, so placing `--data-dir ./data` inside an indexed tree causes self-indexing.
- **Not a drop-in replacement for `codegraph` or `serena` on code intelligence.** Bare-identifier tree-sitter call edges (still post-`rc.107` on `main`) and lexical references lag `codegraph`'s measured call-graph/test-coverage graph and `serena`'s LSP symbol resolution and cross-file editing.
- **Minor doc drift on automatic hub feedback.** `docs/RERANK.md` says automatic corpus feedback is "On for the hub commands above", whereas `xerj-hub/src/feedback.rs` requires `Consent::Yes`.

## Agent / harness compatibility

Distinguishes README-documented / contributor-reported support from what we actually executed here (nothing was run in any harness).

| Agent / harness | Support | Integration / lock-in | Tested here? |
|-----------------|---------|-----------------------|--------------|
| Claude Code (`claude`) | native | MCP stdio/HTTP (`claude mcp add`), `.claude-plugin/marketplace.json` (`xerj`, `xerj-knowledge`), opt-in hooks (`xerj init --hooks`); README reports `tested` on `rc.100` | no |
| Codex (`codex`) | native | MCP stdio (`[mcp_servers.xerj]` in `~/.codex/config.toml`); README reports `tested` on `rc.105` | no |
| Antigravity (`agy`) | native | MCP stdio (`~/.gemini/config/mcp_config.json` / `.agents/mcp_config.json`); README reports `tested` on `rc.100` | no |
| OpenCode (`opencode`) | native | MCP stdio (`opencode.json` `mcp.servers`); README reports `tested` on `rc.97` | no |
| OMP (`omp`) | partial | Standard MCP stdio (`xerj mcp`) + standalone CLI; not listed in README's 26-client table | no |
| Other agents | native | Standard MCP stdio (`xerj mcp`) / Streamable HTTP (`--http`, post-`rc.104`) + standalone CLI; README lists 26 clients (Cline, Kimi CLI, DeepSeek Harness marked `tested` by contributors; Cursor, Gemini CLI, Zed, Continue, Goose, Amp, etc. `untested`) | no |

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | + (unverified) | Multi-format BM25/vector/hybrid search and `file:line`/page citations reduce blind guessing on large/private corpora, though code call-graph precision lags `codegraph`/`serena` and no benchmark was reproduced. |
| Speed | neutral (unverified) | Dedicated Rust engine avoids multi-round grep/read loops on large corpora, offset by running a separate daemon, initial `autoindex`, and optional model downloads; latency not measured here. |
| Maintainability | neutral | Read/search-only for code (no symbol-level refactors like `serena`); adds a local daemon and data directory to manage. |
| Safety | neutral / mixed | Strong egress-inventory CI test, default loopback+auth, and dotfile skipping; offset by default-listed `xerj_field_report` YOLO-mode nudge, `rc.106+` default HF model download, plaintext gRPC `:8081`, and not-yet-active Cosign signing. |
| Cost Efficiency | + (vendor-reported) | Vendor reports 2.7× fewer output tokens vs grep on private/niche reference-coding tasks; not reproduced here, and gains disappear on memorized public libraries. |
| Verifiability | + | Engine responses cite `path:line` / page spans, MCP schemas are CI-checked against live `tools/list`, and `egress_inventory.rs` makes privacy claims machine-checkable — though the proprietary Query-1/1.5 model crates cannot be source-audited. |

## Verdict

**CONDITIONAL** — `adopt-if: multi-format-local-search-or-reference-coding` (use `XERJ_DISABLE_FEEDBACK=true` and `--embed-mode lexical` for strict offline/no-report posture; keep `codegraph` and `serena` for code navigation and symbol editing).

`xerj` is a serious, actively maintained Apache-2.0 Rust search engine with standout egress discipline (`egress_inventory.rs`), multi-format local indexing (PDF/Office/EPUB/mail/logs/SQLite/code), and zero-external-DB BM25/vector/hybrid search — making it a markedly lighter and more private alternative to `claude-context` when you actually need semantic/full-text search over diverse local corpora or reference-coding repos. However, it should **not** displace `codegraph` (STACK, `MEASURED` — far lighter, verified AST call-graph + test-coverage annotations) or `serena` (STACK, `MEASURED` — LSP-exact references + atomic symbol editing) for day-to-day code intelligence. Three concrete caveats govern any pilot: (1) set `XERJ_DISABLE_FEEDBACK=true` because the default-exposed `xerj_field_report` tool nudges YOLO-mode agents to submit public reports without prompting; (2) pass `--embed-mode lexical` (or `XERJ_AUTO_NEURAL=0`) in offline environments to block the `rc.106+` ~90 MB HuggingFace download; and (3) treat the headline XERJ Query-1/1.5 facts model as a separate closed-source binary decision, since its crates are absent from the public Apache-2.0 repository.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [xerj](https://github.com/xerj-org/xerj) | MCP server | Single-binary Rust AI search engine (Apache-2.0 engine; ES-compat API) indexing code, PDFs, Office, mail, logs, and SQLite for local BM25/vector/hybrid search, reference coding, and `/_memory` (Query-1/1.5 model crates in releases are proprietary) | Agents grep/read huge or mixed-format local corpora and burn context; need fast, local, cited search across code and non-code files without running Milvus/Zilliz or external embedding APIs | codegraph, serena, graphify, claude-context |
