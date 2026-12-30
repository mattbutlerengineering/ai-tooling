# Evaluation: mobile-runner

**Repo:** [nassim-arifette/mobile-runner](https://github.com/nassim-arifette/mobile-runner)
**Stars:** 1,050 | **Last updated:** 2026-12-30 (pushed) | **License:** MIT OR Apache-2.0
**Last verified:** 2026-12-30
**Last triaged:** 2026-12-30  <!-- triaged: bulk -->
**Dev loop stage:** Verify
**Layer:** Tooling

---

## What it does

Rust tool running Android emulators and iPhone simulators side by side with a browser UI, CLI, and an MCP server (52 tools) so an AI agent can test a mobile app on both. README discloses experimental iPhone support on Windows/Linux.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This lead is source-grounded only: repo page metadata and README read via web fetch (the sandbox cannot call the GitHub API for repos outside this one). It would not support an ADOPT, and this eval offers none.

## Verdict

**discovery-log — tentative read** — catalogued as a lead on 2026-12-30; never exercised, no verdict.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [mobile-runner](https://github.com/nassim-arifette/mobile-runner) | MCP server | Rust tool (MIT/Apache-2.0) running Android emulators and iPhone simulators side by side, driven by CLI or a 52-tool MCP server | Agents testing a mobile app have no single local harness for both platforms; manual device juggling | playwright, offload-mcp-server |
