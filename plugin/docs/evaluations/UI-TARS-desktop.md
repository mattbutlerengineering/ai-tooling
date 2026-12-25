# Evaluation: UI-TARS-desktop

**Repo:** [bytedance/UI-TARS-desktop](https://github.com/bytedance/UI-TARS-desktop)
**Stars:** 38,435 | **Last updated:** 2026-10-09 (pushed) | **License:** Apache-2.0
**Last verified:** 2026-12-25
**Last triaged:** 2026-12-25  <!-- triaged: bulk -->
**Dev loop stage:** Implement
**Layer:** Tooling

---

## What it does

A multimodal GUI-agent stack from ByteDance: Agent TARS (terminal/computer/browser agent with MCP) and UI-TARS Desktop (a native GUI agent driven by a vision model).

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: repo metadata (`repo-metadata.json`) plus the CATALOG row. It would not support an ADOPT, and this eval offers none.

## What worked

- N/A — not run hands-on.

## What didn't work or surprised us

- N/A — not run hands-on.

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | neutral | Not exercised |
| Speed | neutral | Not exercised |
| Maintainability | neutral | Not exercised |
| Safety | neutral | Not exercised |
| Cost Efficiency | neutral | Not exercised |
| Verifiability | neutral | Not exercised |

## Triage note

Left at `discovery-log`. The repo is archived (read-only since 2026-10), so it is not an auto-SKIP: archived usually means moved. This pass could not read other repositories to look for a successor (GitHub access outside this repo returned 403), so the successor check is still open for a human. Not examined further.

_Triaged 2026-12-25 by the P1 successor-check band (bulk)._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [UI-TARS-desktop](https://github.com/bytedance/UI-TARS-desktop) | harness | Multimodal GUI-agent stack (Apache-2.0, ★37K, by ByteDance) — ships Agent TARS (a general multimodal agent for terminal/computer/browser via CLI + Web UI, integrating MCP tools) and UI-TARS Desktop (a native GUI agent driving local/remote computer and browser operators with the UI-TARS vision model) (⚠️ archived 2026-10 — upstream is read-only) | Text-only agents can't operate real GUIs; want a vision-driven agent that sees and controls computer/browser like a human | nanobrowser, agent-browser, chrome-devtools-mcp, eigent |
