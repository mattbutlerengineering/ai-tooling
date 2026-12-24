# Evaluation: redhat-et/ripwire

**Repo:** [redhat-et/ripwire](https://github.com/redhat-et/ripwire)
**Stars:** 2,639 | **Last updated:** 2026-12-23 (pushed) | **License:** Apache-2.0
**Last verified:** 2026-12-23
**Dev loop stage:** Plan / Implement (spans inner-loop orientation, lookup, doc recall, symbol-level editing, and post-edit verification)
**Layer:** Tooling + Infrastructure
**Agents / harnesses:** agnostic

---

## What it does

Zero-dependency C++23 CLI and MCP server (`ripwire` `v0.7.3`, Apache-2.0, Red Hat Emerging Technologies) billed as "the ripgrep of AI context." It vendors `tree-sitter` and 30+ language grammars (C/C++, ObjC, Metal, CUDA, Python, TS/JS, Go, Rust, Java, Ruby, PHP, Lua, Elixir, Dart, Kotlin, Clojure, Smali, Zig, Bash, Swift, C#, GDScript, JSON, TOML, YAML, Protobuf, Markdown; optional SystemVerilog), builds a deterministic call/dependency/doc graph with **zero embeddings, zero API keys, and zero external runtime libraries**, and streams compact minified XML/text maps to stdout or over MCP (stdio or opt-in Streamable HTTP).

Key surfaces:
- **Context lenses:** Default Personalized PageRank map (`--top-k`, `--max-tokens`), task-scoped lens (`--for=TASK`), section-granular Markdown recall (`--recall=TASK` with automatic generated-doc demotion), symbol body expansion (`--expand=SYM`), `--lego`, `--exemplar`, `--tree`, and interactive `--html`.
- **Graph & precision queries:** `--callers`, `--callees`, `--uses`, `--around`, `--graph-query`, `--impact`, `--affected`, `--external-surface` — every count explicitly annotated with `counts_floor="1"`, resolver ambiguity (`graph_ambiguous=`, `graph_unresolved=`, `graph_unindexed=`), and `unproven=` sites so the model sees what static analysis could *not* prove.
- **Quality, safety & editing:** `--edit-check` (contract checker), `--quality-delta` / `--quality-panel`, `--test-gate` (exit 4 when obligations remain), `--lint` (AST rules + SARIF), `--scan-skill` / `--scan-skills` (injection/exfiltration scanner for agent skills), and transactional `--replace-symbol-body` / `--edit-plan`.
- **MCP server (`--mcp`):** 33 tools by default (`--mcp-tools=full`), trimmable via `--mcp-tools=no-edit` (30 tools) or `--mcp-tools=core` (8 tools); secret redaction is **on by default** (`--no-redact` opts out).

## How we tested it

**Evidence:** MEASURED

**Hands-on** — built `ripwire v0.7.3` (commit `b9ee05807`) **offline from source** with AppleClang 21.0.0 (`arm64-apple-darwin25.5.0`) + CMake 4.3.3 + Ninja in `/tmp/eval-sandbox/build-ripwire` (duration ~6m18s, Release + ThinLTO). Confirmed zero non-system dynamic dependencies via `otool -L` (only `/usr/lib/libc++.1.dylib` and `/usr/lib/libSystem.B.dylib`; 66 MB self-contained arm64 binary). Executed a reproducible read-only A/B benchmark script (`/tmp/eval-sandbox/bench_ripwire.py`) against `/tmp/ai-tooling-goal` (3,412 document files plus Python automation scripts including `audit-evals.py` at 312,729 B and `test_automation.py` at 519,109 B), plus an MCP stdio `initialize` + `tools/list` probe across all three `--mcp-tools` profiles (`core`, `no-edit`, `full`). Confirmed `git -C /tmp/ai-tooling-goal status -s` remained completely empty before and after all runs (cache stays in `TMPDIR`, zero repo mutations).

```text
otool -L /tmp/eval-sandbox/build-ripwire/ripwire   # -> libc++.1.dylib, libSystem.B.dylib only
ripwire --top-k=20                                 # -> 7,781 B vs 385,668 B (98.0% reduction), 60.1 ms warm
ripwire --callers=comparison_verdict_rows          # -> 1,266 B vs 861,700 B (99.9% reduction), 256.1 ms
ripwire --recall="multi-agent harness compatibility ADR-0007"  # -> 13,042 B vs 339,510 B (96.2% reduction)
```

## Test design

- **Task/corpus:** `/tmp/ai-tooling-goal` (commit `4fa3c1b15`, read-only; Python tooling scripts + 3,412 Markdown docs/ADRs/evals).
- **Baseline:** `git grep -n` / `git grep -l` (`rg` is not installed on this machine) plus whole-file reads of the matched `.py` / `.md` files (what an agent pays when grepping then calling `read_file` on hits).
- **Harness(es) tested:** Standalone CLI (`ripwire 0.7.3`) + raw JSON-RPC stdio probe against `ripwire --mcp`. No LLM agent loop ran end-to-end; token counts are UTF-8 `bytes / 4` estimates (`tiktoken` not installed).
- **Metric:** Output UTF-8 bytes, lines, estimated tokens (`bytes / 4`), wall-clock latency (ms), caller/use-site precision vs `git grep` ground truth, MCP `tools/list` schema payload size.
- **Reproduce:**

```bash
# Build offline from source (AppleClang CLT 21 required explicit sysroot + libc++ path)
cmake -S /tmp/eval-sandbox/ripwire -B /tmp/eval-sandbox/build-ripwire -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_OSX_SYSROOT=/Library/Developer/CommandLineTools/SDKs/MacOSX.sdk \
  -DCMAKE_CXX_FLAGS="-isystem /Library/Developer/CommandLineTools/SDKs/MacOSX.sdk/usr/include/c++/v1"
cmake --build /tmp/eval-sandbox/build-ripwire -j

# Verify linkage & run benchmark
otool -L /tmp/eval-sandbox/build-ripwire/ripwire
/opt/homebrew/bin/python3 /tmp/eval-sandbox/bench_ripwire.py
```

### Measured results (`/tmp/ai-tooling-goal`, `bytes/4` token estimates)

| Task | `ripwire` output | `ripwire` ms | Baseline (`git grep` + whole-file reads) | Reduction vs whole files | Notes / accuracy |
|------|-----------------:|-------------:|-----------------------------------------:|-------------------------:|------------------|
| 1. Cold repo orientation (`--top-k=20`) | 7,781 B (~1,945 tok) | 2,628.4 ms | 385,668 B (~96,417 tok; 4 core scripts) | **98.0%** | Ranked PPR map over entire repo |
| 1b. Warm repeat (`--top-k=20`) | 7,781 B (~1,945 tok) | **60.1 ms** | — | — | **43.7× faster**, byte-identical to cold run |
| 2. Callers (`--callers=comparison_verdict_rows`) | 1,266 B (~316 tok) | 256.1 ms | 861,700 B (~215,425 tok; 3 files) · grep-only: 875 B (~219 tok, 28.3 ms) | **99.9%** | Found 1 direct caller (`audit-evals.py:1695`) and honestly flagged `why="declined:2" unproven="2"` |
| 2b. Uses (`--uses=comparison_verdict_rows`) | <1 KB | ~100 ms | 9 `git grep` lines (5 comment/docstring FPs) | — | **3/3 true call sites** (`audit-evals.py:1695`, `test_automation.py:266`, `331`), **0/5 false positives**, with enclosing line ranges |
| 3. Symbol expand (`--expand=audit_verdicts`) | 3,785 B (~946 tok) | 99.1 ms | 312,729 B (~78,182 tok; `audit-evals.py`) | **98.8%** | Full body + callee `verdict_pairs` + sibling index (`inc_total="20"`) |
| 4. Task lens (`--for="verdict evidence detector audit-evals" --signatures-only`) | 9,854 B (~2,464 tok) | 618.4 ms | 831,839 B (~207,960 tok; 2 matched files) | **98.8%** | Ranked `audit_verdict_evidence`, `stale_evals`, `DetectorContext.evidence_alias_map` first |
| 5. Doc recall (`--recall="multi-agent harness compatibility ADR-0007"`) | 13,042 B (~3,260 tok) | 371.3 ms | 339,510 B (~84,878 tok; 11 `.md` files) · grep-only: 97.6 ms | **96.2%** | Ranked `docs/adr/0007-multi-agent-harness-evaluations.md` #1 (section-granular `lines="1-7,57-70"`), **auto-demoted generated docs** (`WATCHLIST.md`, `NEXT-EVALS.md`, `plugin/docs/*`) |

### Measured MCP stdio `tools/list` schema overhead (`12.4 ms` handshake)

| Profile | Tools | `tools/list` JSON | Est. upfront tokens (`bytes/4`) | Write tools included? |
|---------|------:|------------------:|--------------------------------:|-----------------------|
| `--mcp-tools=core` | 8 | 12,286 B | ~3,072 tok | No (read-only) |
| `--mcp-tools=no-edit` | 30 | 37,222 B | ~9,306 tok | No (read-only) |
| `--mcp-tools=full` (default) | 33 | 40,799 B | ~10,200 tok | Yes (`replace_symbol_body`, `insert_before_symbol`, `insert_after_symbol`) |

*Vendor claims (not reproduced here):* README field report cites "~50% whole-phase token spend saved," "~25× doc-recall factor," and "30–40% fewer tool calls" across a 1,500-file C++/Metal multi-agent engagement.

## Safety Gate code audit

- **Zero external network calls / zero telemetry:** Source audit of `src/` found no `libcurl`, `openssl`, PostHog, Sentry, or analytics SDKs. The only `socket()` call is in `src/mcpserver.h` for the opt-in `--listen` HTTP MCP server. No opportunistic reads of `~/.ssh`, `~/.aws`, or `.env` (references to `.ssh`/`.env`/`curl` in `src/skillscan.h` are *detection patterns* for its own `--scan-skill` security scanner!).
- **Default-safe HTTP listener (`src/mcpserver.h`):** `--listen` binds `127.0.0.1` by default. Non-loopback binds **refuse to start** without an explicit host and shared bearer token (`RIPWIRE_MCP_TOKEN`, constant-time compare, loud banner warning there is no TLS). `--allow-remote-edits` forces a bearer token **even on loopback**; warns when token is passed on argv.
- **Installer (`scripts/install.sh`):** Requires explicit `RIPWIRE_REPO=redhat-et/ripwire` (refuses to guess), fetches release metadata from GitHub Releases, **aborts if `.sha256` checksum is missing or fails verification**, installs binary to `~/.local/bin/ripwire` without sudo, and never edits shell rc files. **Default hook note:** plain skill activation registers one Claude Code `SessionStart` hook (`hooks/ripwire-workflow.sh`); set `RIPWIRE_NO_WORKFLOW_HOOK=1` or `RIPWIRE_NO_ACTIVATE=1` to skip.
- **Output redaction & cache hygiene:** Redacts secrets by default (`--no-redact` opts out). Per-root cache lives in `TMPDIR` (never mutates target repo unless `--quality-baseline` or `--arch --baseline` is explicitly invoked); `--no-cache` disables caching.
- **Optional hooks:** Prompt/tool routing hooks (`ripwire-claude-route.sh`, `ripwire-codex-route.sh`, `ripwire-claude-toolroute.sh`) are **opt-in**, advisory-only, and never block or deny tool calls; the local routing meter writes hashed/metadata JSONL under `$RIPWIRE_HOME/routing.jsonl` (`RIPWIRE_ROUTE_METER=0` disables). Note: repo-root `install.sh` builds from source offline using vendored deps (`third_party/deps/`, pinned commits & licenses audited in `THIRD_PARTY.md`).

## What worked

- **Genuinely zero-dependency, deterministic, offline binary.** Builds offline with vendored `tree-sitter` grammars; links only `libc++` and `libSystem`; byte-identical output between cold (2.6 s) and warm (60 ms) runs over a 3,412-doc repo with zero files dropped into the repo.
- **Measured 96.2–99.9% byte/token reduction vs whole-file reads** across orientation, caller lookup, symbol expansion, task-scoped lens, and ADR doc recall — with exact ground-truth precision on `--uses=comparison_verdict_rows` (3/3 calls, 0/5 comment/docstring false positives).
- **Honest "floor & ambiguity" epistemic contract.** Instead of silently pretending static analysis is complete, `--callers` reports `counts_floor="1"`, `why="declined:2" unproven="2"`, and points directly to `next="--uses=comparison_verdict_rows"`, while `--recall` automatically demotes generated docs (`WATCHLIST.md`, `NEXT-EVALS.md`).
- **Best-in-class security posture for a context tool.** Zero telemetry, mandatory SHA-256 verification in `scripts/install.sh`, loopback + bearer-token gates on `--listen`, default-on output redaction, `--mcp-tools=core`/`no-edit` scoping, and a built-in `--scan-skill` / `--scan-skills` scanner.
- **Clean CLI-first & cross-harness portability.** Works from *any* agent via shell CLI or stdio MCP (12.4 ms handshake); ships `.codex-plugin/plugin.json`, OpenCode plugin (`hooks/opencode/ripwire-legend-seen.js`), Claude Code hooks/subagent, and Hermes skills.

## What didn't work or surprised us

- **Bare `cmake -S . -B build` failed on AppleClang CLT 21** (`fatal error: 'cstdint' file not found`). Required passing `-DCMAKE_OSX_SYSROOT=/Library/Developer/CommandLineTools/SDKs/MacOSX.sdk` and `-DCMAKE_CXX_FLAGS="-isystem .../usr/include/c++/v1"`, and the full Release+ThinLTO source build took **6m18s** producing a **66 MB** binary. (Intel macOS prebuilt binaries stopped at `v0.6.1`.)
- **Default MCP `tools/list` schema tax is ~10.2K tokens (40,799 B, 33 tools).** Without `--mcp-tools=core` (3,072 est tokens, 8 tools) or deferred tool loading (e.g., Claude Code tool search), connecting the default MCP server burns ~10K tokens upfront — offsetting savings on tiny tasks.
- **Raw `git grep -n` still beats `--callers` on latency and raw bytes for trivial exact-string lookups** (28.3 ms / 875 B vs 256.1 ms / 1,266 B), though `--uses` wins on precision (eliminating 5/5 comment/docstring false positives).
- **Pre-build hook/skill activation modifies Claude Code `settings.json` by default** (registers `SessionStart` workflow hook `ripwire-workflow.sh`) unless `RIPWIRE_NO_WORKFLOW_HOOK=1` or `RIPWIRE_NO_ACTIVATE=1` is passed.
- **No end-to-end LLM task-completion A/B was run.** Our measurement quantifies *context bytes/tokens and lookup accuracy/latency*, not whether an agent completes coding tasks with higher pass-rate or fewer turns. Also `tiktoken` was unavailable (`bytes / 4` used).

## Agent / harness compatibility

| Agent / harness | Support | Integration / lock-in | Tested here? |
|-----------------|---------|-----------------------|--------------|
| Claude Code (`claude`) | native | Standalone CLI, stdio/HTTP MCP (`.mcp.json`), skills, `ripwire-locator` subagent, default `SessionStart` workflow hook + opt-in routing/legend hooks | no |
| Codex (`codex`) | native | Standalone CLI, stdio MCP, `.codex-plugin/plugin.json`, skills, opt-in `ripwire-codex-route.sh` / `ripwire-codex-legend-seen.sh` hooks | no |
| Antigravity (`agy`) | agnostic | Standalone CLI + standard stdio MCP (`ripwire --mcp`); no `agy`-specific hooks/plugin shipped | no |
| OpenCode (`opencode`) | native | Standalone CLI, stdio MCP, OpenCode legend-seen JS plugin (`hooks/opencode/ripwire-legend-seen.js`) | no |
| OMP (`omp`) | agnostic | Standalone CLI + standard stdio MCP (`ripwire --mcp`); no `omp`-specific extension shipped | no |
| Other agents | agnostic + partial | Standard CLI/MCP works everywhere; Hermes gets initial skills (`skills/hermes/`, no hooks yet) | no |

*Note: Tested standalone CLI and raw MCP JSON-RPC stdio directly (`Tested here? = no` for each agent harness wrapper).*

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | + | `--uses=comparison_verdict_rows` matched 3/3 true call sites with 0/5 comment/docstring false positives; `--callers` explicitly flags `unproven="2"` rather than fabricating completeness; AST editing wasn't tested end-to-end. |
| Speed | + | 60.1 ms warm repeat over a 3,412-doc repo (2.63 s cold), 99.1 ms `--expand`, 12.4 ms MCP handshake — though `git grep` (28.3 ms) beats it on trivial literal string scans. |
| Maintainability | + | Single Apache-2.0 binary with zero runtime dependencies, pinned vendored grammars (`THIRD_PARTY.md`), deterministic output, and no repo pollution (`TMPDIR` cache). Offset by 66 MB binary size and 6m18s Release+LTO build time. |
| Safety | + | Zero telemetry/outbound calls, mandatory `.sha256` verification in `scripts/install.sh`, loopback + constant-time bearer auth on `--listen`, default-on redaction, `--mcp-tools=no-edit`/`core` scoping, and built-in `--scan-skills`. |
| Cost Efficiency | + | Measured **96.2–99.9% byte/token reduction** vs whole-file reads across 5 lookup tasks; recommend `--mcp-tools=core` (3.1K est tokens) or CLI-first over default 33-tool MCP (10.2K est tokens) to avoid upfront schema bloat. |
| Verifiability | + | Strongest epistemic contract in its category: every graph response declares `counts_floor="1"`, `graph_ambiguous=`, `graph_unresolved=`, `unproven=`, `reason=`, and pasteable `next=` follow-ups, making static-analysis limits machine-checkable. |

## Comparison with catalogued peers

- **vs `codegraph` (ADOPT, MEASURED):** `codegraph` (MIT, Node/TS, SQLite DB in repo) excels at zero-compile auto-synced graph queries in Node-friendly projects. `ripwire` needs no Node runtime, no in-repo SQLite file, covers **30+ vendored tree-sitter grammars** including Markdown doc recall (`--recall`), adds **epistemic floor/ambiguity annotations**, secret redaction, `--quality-delta`/`--test-gate`, and `--scan-skills` — at the cost of a 66 MB C++ binary (or 6m+ source build) and a heavier default MCP schema (10.2K tok vs `core` 3.1K tok).
- **vs `serena` (ADOPT, MEASURED):** `serena` uses **real language servers (LSP)** for true type-aware cross-file rename/refactor (40+ languages) plus `execute_shell_command`. `ripwire` is faster, zero-LSP, zero-daemon, and safer (no arbitrary shell tool; honest `counts_floor="1"`), making it superior for **orientation, doc recall, and contract checks** — while `serena` stays stronger for **true LSP-backed semantic refactors**.
- **vs `headroom` (CONDITIONAL, MEASURED):** Orthogonal layer. `headroom` is a heavy Python/Rust/ONNX/HF **HTTP proxy** compressing arbitrary tool outputs and logs (CCR reversible). `ripwire` is a **proactive retrieval engine** that avoids dumping whole files in the first place — zero proxy on the critical path, zero model download, and deterministic.
- **vs `lean-ctx` (CONDITIONAL, REVIEW):** `lean-ctx` intercepts shell/file reads via hooks and bundles 77 MCP tools (compression + memory + property graph + LSP + web ingestion) at ~3 months old. `ripwire` is far more focused, **actually measured here** (96.2–99.9% vs whole-file reads), Red Hat–backed, and avoids risky shell-output rewriting hooks.

## Verdict

**ADOPT** — best-in-class zero-dependency **deterministic codebase-context & doc-recall CLI** across a multi-agent fleet (`claude`, `codex`, `agy`, `opencode`, `omp`). Measured hands-on against `/tmp/ai-tooling-goal`: **96.2–99.9% byte/token reduction** vs whole-file reads, **60.1 ms warm / 2.63 s cold** byte-identical maps over 3,412 docs, **3/3 exact `--uses` precision (0/5 comment FPs)**, zero runtime dependencies (`libc++` + `libSystem` only), zero network/telemetry, zero repo writes, and an unusually honest `counts_floor`/`unproven` contract that makes it directly verifiable.

Adopt **CLI-first** (or MCP with **`--mcp-tools=core` / `--mcp-tools=no-edit`** to avoid the default 33-tool ~10.2K-token schema tax, and `RIPWIRE_NO_WORKFLOW_HOOK=1` if you don't want the default Claude Code `SessionStart` hook). Keep **`serena`** for true LSP-backed semantic refactors/renames and **`codegraph`** if you prefer a lightweight Node/SQLite index; `ripwire` is the strongest general-purpose orientation, caller/uses, doc-recall, and change-safety tool in this cluster.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [redhat-et/ripwire](https://github.com/redhat-et/ripwire) | tool | Zero-dependency C++23 CLI + MCP server (Apache-2.0, ★2.6K, `v0.7.3`) delivering deterministic tree-sitter call graphs (30+ grammars), PPR maps, section-granular doc recall, quality/test gates, and skill scanning with honest `counts_floor`/`unproven` gauges | Coding agents burn tokens reading whole files and grepping noisy matches with no graph precision, ambiguity signals, or zero-dep offline recall | codegraph, serena, headroom, lean-ctx, codebase-memory-mcp |
