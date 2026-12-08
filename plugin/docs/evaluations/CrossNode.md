# Evaluation: CrossNode

**Repo:** [ATtacK030130/CrossNode](https://github.com/ATtacK030130/CrossNode)
**Stars:** 30 | **Last updated:** 2026-12-08 (pushed) | **License:** MIT
**Last verified:** 2026-12-08
**Last triaged:** 2026-12-08  <!-- triaged: bulk -->
**Dev loop stage:** Implement
**Layer:** Tooling

---

## What it does

A multi-agent desktop workbench uniting Claude Code, Codex, DeepSeek, and Antigravity across
local and SSH nodes via MCP, with a Swarm mode, a live browser, and diffs.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the CATALOG
one-liner and repo metadata from today's discovery pass. That is sufficient to place the lead,
not to judge the swarm/SSH-node behavior hands-on — it would not support an ADOPT, and this eval
offers none.

## Triage note

Left at `discovery-log`. Newly catalogued today; zero overlap pressure against a STACK pick.
Closest catalogued peers (`godbot`, `agentaps`, `d-code`) cover similar cross-harness desktop
ground, but none of them is in STACK, so there is no incumbent to be redundant with — the P2
challenger disposition doesn't apply either.

_Triaged 2026-12-08 by the P3 backlog band (daily discovery pass)._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [CrossNode](https://github.com/ATtacK030130/CrossNode) | tool | Multi-agent desktop workbench (MIT) uniting Claude Code, Codex, DeepSeek, and Antigravity across local and SSH nodes via MCP, with Swarm mode, a live browser, and diffs | Running several coding-agent CLIs across local and remote nodes means separate terminals with no shared desktop view, swarm mode, or diff surface | godbot, agentaps, d-code |
