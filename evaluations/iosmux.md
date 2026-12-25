# Evaluation: iosmux

**Repo:** [minpeter/iosmux](https://github.com/minpeter/iosmux)
**Stars:** 119 | **Last updated:** 2026-12-25 (pushed) | **License:** MIT
**Last verified:** 2026-12-25
**Last triaged:** 2026-12-25  <!-- triaged: bulk -->
**Dev loop stage:** Implement
**Layer:** Tooling

---

## What it does

A Linux-first Apple dev toolkit for coding agents: one Rust binary and MCP server covering x86 simulator, remote xcodebuild, USB/RSD devices, a virtual phone, QA and shipping.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only — the GitHub description and repo metadata from the daily discovery scan (repo created 2026-12-20).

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

Left at \`discovery-log\` (P3). Newly catalogued, MIT, not archived. Overlaps in purpose with \`xq\` (a build queue and simulator lender for one Mac) but targets Linux-hosted agents driving remote Apple builds, so this is not a redundancy call. Not examined further.

_Triaged 2026-12-25 by the daily discovery pass (bulk)._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [iosmux](https://github.com/minpeter/iosmux) | MCP server | MIT Rust binary and MCP server giving Linux-hosted coding agents x86 simulator, remote xcodebuild, USB device and shipping tools | Coding agents on Linux cannot build, test or ship Apple-platform apps without a Mac-side toolchain | xq, mobile-mcp (ext.) |
