# Evaluation: OpenFactory

**Repo:** [AgentlyLabs/OpenFactory](https://github.com/AgentlyLabs/OpenFactory)
**Stars:** 273 | **Last updated:** 2026-12-26 (pushed) | **License:** MIT
**Last verified:** 2026-12-27
**Last triaged:** 2026-12-27  <!-- triaged: bulk -->
**Dev loop stage:** Implement
**Layer:** Tooling

---

## What it does

A terminal tool that connects existing coding agents (Claude Code, Codex, Grok) so one AI builds, another reviews, and the human decides. Distributed as an npm package (`npm install -g @agentlylabs/openfactory`).

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This lead is source-grounded only: repo page metadata read via web fetch (the sandbox cannot call the GitHub API for repos outside this one). It would not support an ADOPT, and this eval offers none.

## Verdict

**discovery-log — tentative read** — catalogued as a lead on 2026-12-27; never exercised, no verdict.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [OpenFactory](https://github.com/AgentlyLabs/OpenFactory) | tool | Terminal harness (MIT) wiring Claude Code, Codex and others so one agent builds, another reviews | Cross-agent build-then-review loops are manual; no single terminal coordinates several coding agents | claude-squad, claude-octopus, gastown |
