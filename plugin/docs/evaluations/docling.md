# Evaluation: docling

**Repo:** [docling-project/docling](https://github.com/docling-project/docling)
**Stars:** 72,380 | **Last updated:** 2026-12-23 (pushed) | **License:** MIT
**Last verified:** 2026-12-23
**Dev loop stage:** Plan
**Layer:** Tooling
**Agents / harnesses:** agnostic

---

## What it does

Parses complex PDFs (layout, reading order, tables, formulas, charts, OCR), Office/ODF/iWork/HTML/email/calendar/EPUB/audio/video/XML (JATS, USPTO, XBRL) into a unified `DoclingDocument` JSON/Markdown/HTML/DocTags representation, with optional VLMs, RAG chunking, remote `docling-serve` client, and a bundled portable agent skill.

Built by IBM Research Zurich and hosted in the LF AI & Data Foundation, Docling (`v2.159.2`, cloned at commit `1e2a394`) targets high-fidelity structural document understanding rather than lightweight text extraction. Unlike `markitdown` — which converts documents directly to Markdown for fast LLM ingestion with minimal overhead — Docling normalizes inputs from 35 backend modules (`docling/backend/`) into a typed `DoclingDocument` schema (`docling-core`), runs optional layout, table-structure, OCR, code/formula, picture-classification, VLM, and ASR pipelines locally or via remote services, and exports to Markdown, HTML, WebVTT, DocLang, DocTags, or lossless JSON. The repository ships a workspace of three wheels: `docling-slim` (modular core with 9 base dependencies and fine-grained extras), `docling` (meta-package pinning `docling-slim[standard]`), and `docling-client` (lightweight HTTP/WebSocket client for a remote `docling-serve` endpoint). It also embeds an agent usage skill directly inside the Python package at `docling/.agents/skills/docling/`.

## How we tested it

**Evidence:** REVIEW

**Source-grounded review — not run hands-on end-to-end.** The `docling` CLI and `DocumentConverter` were **not** executed against real documents because the offline sandbox has no network access and lacks core runtime dependencies (`docling-core`, `langcodes`, `filetype`, `pypdfium2`, `torch`, and Hugging Face model weights). All install/usage references below use `git clone https://github.com/docling-project/docling`; PyPI/registry install commands from upstream docs were **not** verified here.

We audited the cloned repository (`1e2a394`, tag `v2.159.2`) across `README.md`, `LICENSE`, `AGENTS.md`, `pyproject.toml`, `packages/docling/pyproject.toml`, `packages/docling-client/pyproject.toml`, `uv.lock`, `docling/.agents/skills/docling/`, `docs/usage/mcp.md`, and security-sensitive modules (`pipeline_options.py`, `backend_options.py`, `settings.py`, `model_downloader.py`, `hf_model_download.py`, `image_resource_loader.py`, `xbrl_web_cache.py`, and `utils.py`). We also ran the subset of upstream pytest files importable without `docling_core`, `langcodes`, `marko`, or socket access, under isolated `HOME=/tmp/eval-drain/home-docling` using `/opt/homebrew/opt/python@3.11/bin/python3.11` (`pytest 9.0.2`).

## Test design

- **Task/corpus:** Cloned repo `/tmp/eval-drain/docling` (`1e2a394`, `v2.159.2`); static safety/dependency audit + offline pytest runs on pure-Python unit test modules (`test_chunkify.py`, `test_text_quality.py`, `test_font_style.py`, `test_hf_model_download_security.py`, `test_markdown_math.py`, `test_download_url.py`).
- **Baseline:** `markitdown` (already in `STACK.md`, `ADOPT`, `MEASURED`, `0.1.6` — lightweight doc→Markdown converter verified hands-on across HTML, XLSX, PPTX).
- **Harness(es) tested:** Standalone Python/pytest (`python3.11`, `HOME=/tmp/eval-drain/home-docling`); no agent harness exercised end-to-end.
- **Metric:** Static safety findings, dependency count / footprint comparison, and offline pytest pass/fail counts.
- **Reproduce:**

```bash
git clone https://github.com/docling-project/docling
HOME=/tmp/eval-drain/home-docling PYTHONPATH=/tmp/eval-drain/docling \
  /opt/homebrew/bin/pytest --noconftest -q \
  /tmp/eval-drain/docling/tests/test_chunkify.py \
  /tmp/eval-drain/docling/tests/test_text_quality.py \
  /tmp/eval-drain/docling/tests/test_font_style.py
# Result: 79 passed in 0.20s

HOME=/tmp/eval-drain/home-docling PYTHONPATH=/tmp/eval-drain/docling \
  /opt/homebrew/bin/pytest --noconftest -v \
  /tmp/eval-drain/docling/tests/test_hf_model_download_security.py
# Result: 25 passed, 11 failed (all 11 failed with ModuleNotFoundError: docling_core)
```

Other offline attempts blocked by missing deps or sandbox policy:
- `test_markdown_math.py`: 12 failed (`ImportError` — requires `marko` / `format-markdown`).
- `test_download_url.py`: 3 failed (`PermissionError: [Errno 1] Operation not permitted` — sandbox blocks loopback `127.0.0.1` sockets).
- `test_backend_archive_limits.py`, `test_otsl_utils.py`, `test_code_language_detection.py`, `test_stop_reason.py`: collection errors (`ModuleNotFoundError: docling_core`).
- `test_text_decoding.py`: collection error (`ModuleNotFoundError: langcodes`).

## Safety gate audit

- **License:** MIT (`LICENSE`, LF AI & Data Foundation / IBM Research Zurich). Note that `README.md` properly disclaims that individual downloaded ML models carry their own upstream licenses.
- **Telemetry:** No third-party analytics/telemetry SDKs found (`posthog`, `sentry`, `mixpanel`, `amplitude`, `gtag`, `matomo`, `scarf` returned zero hits in `docling/` and `packages/`). The only `telemetry` occurrence in `docling/datamodel/extraction.py:145` refers to local backend inference metadata (`input_tokens`, stop reason).
- **Safe-by-default flags:**
  - `PipelineOptions.enable_remote_services = False` (`docling/datamodel/pipeline_options.py:1550-1559`)
  - `PipelineOptions.allow_external_plugins = False` (`docling/datamodel/pipeline_options.py:1560-1569`)
  - `BaseBackendOptions.enable_remote_fetch = False` and `enable_local_fetch = False` (`docling/datamodel/backend_options.py:33-38`)
  - `AGENTS.md` codifies explicit untrusted-document security invariants (archive limits, `max_image_pixels = 89_478_485`, `resolve_entities=False, load_dtd=False, no_network=True` XML parsing, opt-in subprocesses with no shell and timeouts, refusing to send configured credentials to document-named hosts).
- **SSRF / URL handling:** `docling/backend/utils/image_resource_loader.py` implements `validate_url_safety()` and `resolve_public_addresses()` blocking non-global, private, loopback, link-local, reserved, multicast, unspecified, IPv4-mapped/6to4/NAT64-embedded, and RFC 8215 (`64:ff9b:1::/48`) addresses. `docling/backend/xml/xbrl_web_cache.py` reuses these checks across redirects via custom socket connectors (`_PublicHTTPConnection` / `_PublicHTTPSConnection`). By contrast, `download_url_with_progress()` (`docling/utils/utils.py:69-90`) performs raw `requests.get(..., allow_redirects=True, timeout=(5, 30))` without SSRF IP filtering, though grep confirmed it is only called by OCR model downloaders (`easyocr_model.py:296`, `rapid_ocr_model.py:772`) rather than document-supplied URLs.
- **Model downloads & remote code execution:** Default `docling` pipelines download ML model weights on first use into `settings.cache_dir / "models"` (`~/.cache/docling/models`, configurable via `DOCLING_CACHE_DIR` / `artifacts_path` for air-gapped use). `docling/models/utils/hf_model_download.py` provides `is_pinned_revision()` (strict 40-char lowercase hex SHA check) and `warn_on_unpinned_trust_remote_code()`, which warns — or raises `ValueError` when `DOCLING_SECURITY_REFUSE_UNPINNED_REMOTE_CODE=1` — when `trust_remote_code=True` uses a moving ref. Verified live in `test_hf_model_download_security.py` (25/25 pure-Python guard tests passed; the 11 spec-pinning checks could not import `docling_core`).
- **Subprocess surface:** Optional `subprocess` calls exist only for ASR/ffmpeg (`asr_transcriber.py`, `asr_mlx_audio.py`, `video_frame_sampling.py`), LaTeX (`tectonic.py`), DrawingML (`soffice` in `backend/docx/drawingml/utils.py`), and Tesseract CLI (`tesseract_ocr_cli_model.py`). No `eval(`/`exec(` code-injection sinks found in `docling/` (matches are PyTorch `model.eval()`).
- **Dependency footprint vs `markitdown`:**
  - `markitdown` is a lightweight converter with optional per-format extras (`[pdf]`, `[docx]`, `[pptx]`, etc.) and no mandatory ML stack for HTML/Office conversion (verified in `evaluations/markitdown.md`: pure-local, zero API keys, near-instant).
  - `docling` (`packages/docling/pyproject.toml`) pulls `docling-slim[standard]`, which bundles `models-local` (`torch>=2.2.2`, `torchvision`, `docling-ibm-models`, `accelerate`, `huggingface_hub`, `defusedxml`), `feat-ocr-rapidocr`, `format-pdf` (`pypdfium2`, `docling-parse`), `format-office`, `format-web`, `format-latex`, `format-email`, `format-iwork`, `feat-chunking`, `extract-core`, `service-client`, and `cli` — plus runtime Hugging Face weight downloads. `uv.lock` spans 2.5 MB and **459 resolved packages** across the workspace/groups.
  - `docling-slim` narrows the footprint: its base table declares 9 dependencies (`pydantic`, `docling-core`, `pydantic-settings`, `filetype`, `requests`, `certifi`, `pluggy`, `tqdm`, `langcodes` — the comment at `pyproject.toml:50` still says "8 packages - ~50MB"), and `docling-slim[format-pdf,cli]` avoids `torch` for non-ML PDF parsing. Still materially heavier than `markitdown` when all you want is clean Markdown from everyday docs.

## What worked

- **Unusually mature untrusted-input security posture.** Default-off toggles (`enable_remote_services`, `allow_external_plugins`, `enable_local_fetch`, `enable_remote_fetch`), full IPv4/IPv6/NAT64 SSRF filtering in `image_resource_loader.py` and `xbrl_web_cache.py`, archive/pixel caps, and explicit `trust_remote_code` commit-SHA enforcement (`hf_model_download.py`) go well beyond typical LLM document converters (and `markitdown`'s permissive `convert()`).
- **Zero telemetry and real air-gapped support.** No analytics SDKs detected; `artifacts_path` plus `docling-tools models download` supports pre-fetched offline model directories.
- **Modular packaging path (`docling-slim`).** Splitting `docling-slim`, `docling`, and `docling-client` keeps remote-service clients and non-ML PDF pipelines separable from `torch`, VLMs, and OCR engines.
- **Clean, verifiable unit-test discipline.** 104 pure-Python unit tests executed cleanly offline in <0.5s total (`79/79` utility tests + `25/25` `hf_model_download` security guard tests), and `tach.toml` enforces architectural layering (`foundation` below `datamodel`).
- **Richer structural target than `markitdown`.** `DoclingDocument` (typed lossless JSON, DocTags, heading/page-provenance RAG chunking, chart/formula/table extraction, JATS/USPTO/XBRL XML) solves real failure modes where naive Markdown conversion drops layout or multi-column reading order.

## What didn't work or surprised us

- **Heavy default footprint and runtime model fetches.** The standard `docling` meta-package unconditionally pulls `torch`, `torchvision`, `docling-ibm-models`, `accelerate`, `huggingface_hub`, and `rapidocr`, and downloads model weights at runtime — orders of magnitude heavier than `markitdown` for simple HTML/DOCX/XLSX/PPTX ingestion.
- **Could not verify core conversion end-to-end offline.** Missing `docling_core` and `langcodes` blocked 11/36 tests in `test_hf_model_download_security.py` (specifically verifying that shipped model presets are SHA-pinned!) and prevented running `DocumentConverter` or any format backend tests.
- **MCP server lives in a separate repo.** Unlike `markitdown` (which bundles `packages/markitdown-mcp` in the monorepo), Docling's MCP server is documented in `docs/usage/mcp.md` as an external repository (`docling-project/docling-mcp`), not evaluated here.
- **Minor doc/code drift.** `pyproject.toml:50` comments "MINIMAL BASE (8 packages)" while declaring 9 dependencies (`langcodes` was added). Also `download_url_with_progress()` lacks SSRF filtering, though its current callers only pass model registry URLs.
- **Per-model license check required.** MIT covers the codebase only; individual HF/OCR/VLM checkpoints carry separate licenses that adopters must audit before commercial use.

## Agent / harness compatibility

| Agent / harness | Support | Integration / lock-in | Tested here? |
|-----------------|---------|-----------------------|--------------|
| Claude Code (`claude`) | native | Standalone CLI/SDK (`docling`); repo bundles portable usage skill (`docling/.agents/skills/docling/`) and dev-skill symlinks (`.claude/skills/`); external `docling-mcp` server | no |
| Codex (`codex`) | native | Standalone CLI/SDK; repo includes `AGENTS.md` and dev-skill symlinks (`.codex/skills/`); portable usage skill; external `docling-mcp` | no |
| Antigravity (`agy`) | agnostic | Standalone CLI/SDK + portable `SKILL.md` (`docling/.agents/skills/docling/`); external `docling-mcp` | no |
| OpenCode (`opencode`) | native | Standalone CLI/SDK; repo includes `.opencode/skills/` symlinks; portable usage skill; external `docling-mcp` | no |
| OMP (`omp`) | agnostic | Standalone CLI/SDK + portable `SKILL.md` (`docling/.agents/skills/docling/`); external `docling-mcp` | no |
| Other agents | agnostic | Any agent with shell/Python/MCP access (external `docling-mcp`, `docling-serve` REST/WebSocket API via `docling-client`) | no |

No single-harness lock-in: Docling is primarily a Python SDK/CLI (`agnostic`), with optional portable `SKILL.md` instructions and an external MCP server.

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | + (unverified e2e) | Architecture targets layout, reading order, tables, formulas, charts, OCR, and lossless `DoclingDocument` JSON where `markitdown` is explicitly lossy; format output accuracy not verified hands-on here. |
| Speed | − / neutral | Heavy ML pipeline (`torch`, layout/OCR/VLM inference) and first-run model downloads are much slower than `markitdown`'s local string/XML converters; `docling-slim` / remote `docling-serve` mitigate local latency. |
| Maintainability | + | Typed Pydantic v2 contracts, `tach.toml` module layering, active LF AI & Data maintenance (`v2.159.2`, 295 test files, 35 backends), and explicit contributor security rules in `AGENTS.md`. |
| Safety | + | Zero telemetry; default-off `enable_remote_services`, `allow_external_plugins`, `enable_local_fetch`, and `enable_remote_fetch`; IPv4/IPv6/NAT64 SSRF validation; `trust_remote_code` SHA-pinning enforcement (`25/25` guard unit tests passed); caveat: individual model weights carry separate licenses. |
| Cost Efficiency | − / + | Heavy local compute/disk (`torch` + model weights; 459 packages in `uv.lock`) vs. `markitdown` for simple docs; local execution avoids per-page cloud OCR/Document Intelligence fees on complex/sensitive PDFs. |
| Verifiability | + | Lossless `DoclingDocument` JSON with provenance/page/bbox structure, structured inference metadata, explicit `AGENTS.md` security invariants paired with hostile-input test convention, and offline-runnable unit test slices (`104` passed here); caveat: shipped-preset SHA-pinning tests require `docling_core`. |

## Verdict

**CONDITIONAL** — `adopt-if: complex-pdf-or-structured-doc-layout`

Do **not** replace `markitdown` (`STACK.md`, `ADOPT`, `MEASURED`) as the default doc→Markdown front door: `docling`'s standard wheel pulls `torch`, `docling-ibm-models`, `accelerate`, `huggingface_hub`, and `rapidocr` plus runtime HF model downloads (`459` packages in `uv.lock`), which is unjustified for everyday HTML/DOCX/XLSX/PPTX ingestion. Keep `markitdown` as the lightweight baseline, and adopt `docling` conditionally when converting complex/scanned PDFs, multi-column layouts, tables, formulas, charts, academic/patent/XBRL XML, or when a lossless `DoclingDocument` JSON + heading-aware RAG chunking pipeline is required — preferring `docling-slim` extras (or remote `docling-client`) and auditing individual model licenses before use. Upgrading this verdict from `REVIEW` to `MEASURED`/`ADOPT` requires installing dependencies in an isolated env and benchmarking PDF/table fidelity head-to-head against `markitdown` on real multi-column/scanned PDFs (plus verifying `TestShippedSpecsArePinned` passes with `docling_core` installed).

## Catalog entry

Target category: **Code Understanding** (alongside `markitdown`)

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [docling](https://github.com/docling-project/docling) | tool | Parses complex PDFs (layout, tables, OCR, formulas, charts), Office/ODF/iWork/HTML/XML/audio into unified `DoclingDocument` JSON/Markdown (MIT, LF AI & Data); heavy ML stack vs. `markitdown` | Simple doc→Markdown converters lose layout, reading order, and complex tables on scanned/multi-column PDFs and lack a lossless structured representation for RAG/extraction | markitdown (lightweight default in `STACK.md`), MinerU |
