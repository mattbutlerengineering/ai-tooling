# Evaluation: revelix

**Repo:** [isneoz1/revelix](https://github.com/isneoz1/revelix)
**Stars:** 8 | **Last updated:** 2026-11-27 (pushed) | **License:** MIT
**Last verified:** 2026-11-29
**Last triaged:** 2026-11-29  <!-- triaged: bulk -->
**Dev loop stage:** Review
**Layer:** Tooling

---

## What it does

A 128-tool MCP server, CLI, and web UI for reverse engineering — a built-in Ghidra decompiler
(180 CPUs), support for Rust/.NET/Java/Android/iOS/Python/WebAssembly/Go/firmware across 300+
formats, YARA rule generation, IOC export (STIX/Suricata), and script deobfuscation.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the CATALOG
one-liner and repo metadata. Not sufficient to support an ADOPT, which this eval does not offer.

## Triage note

Newly discovered and catalogued today (daily discovery pass; 8 stars, brand new). `eleven` and
`ida-pro-mcp` both do agent-native reverse engineering but neither bundles Ghidra, YARA, and
IOC/deobfuscation in one 128-tool MCP surface the way revelix claims. No STACK overlap and no
license/archival issue. Left at `discovery-log` for a later pass.
