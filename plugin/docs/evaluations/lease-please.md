# Evaluation: lease-please

**Repo:** [andykog/lease-please](https://github.com/andykog/lease-please)
**Stars:** 34 | **Last updated:** 2026-12-26 (pushed) | **License:** MIT
**Last verified:** 2026-12-28
**Last triaged:** 2026-12-28  <!-- triaged: bulk -->
**Dev loop stage:** tool
**Layer:** Tooling

---

## What it does

Concurrent agent sessions on one machine collide on ports and other shared resources

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This lead is source-grounded only: repo page metadata read via web fetch (the sandbox cannot call the GitHub API for repos outside this one). It would not support an ADOPT, and this eval offers none.

## Verdict

**discovery-log — tentative read** — catalogued as a lead on 2026-12-28; never exercised, no verdict.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [lease-please](https://github.com/andykog/lease-please) | x | Implement | Lets parallel coding-agent sessions (Claude Code, Codex, OpenCode, Pi) reserve shared resources like dev-server ports (MIT) | claude-squad, OpenFactory, gastown |
