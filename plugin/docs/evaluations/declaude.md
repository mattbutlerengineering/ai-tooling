# Evaluation: declaude

**Repo:** [tornikeo/declaude](https://github.com/tornikeo/declaude)
**Stars:** 67 | **Last updated:** 2026-11-28 (pushed) | **License:** MIT
**Last verified:** 2026-11-30
**Last triaged:** 2026-11-30  <!-- triaged: bulk -->
**Dev loop stage:** Verify
**Layer:** Tooling

---

## What it does

A read-only forensic scanner finding silent overrides, planted rules, hidden denials, ML
sabotage, and secret leaks a coding-agent session (specifically Claude's) may have left behind
in a repo's configuration — explicitly meant to be run with a *different* model (Gemini, Codex,
or an open model), not with Claude, so the agent that may have caused the issue isn't the one
auditing for it.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the CATALOG
one-liner and repo metadata. Not sufficient to support an ADOPT, which this eval does not offer.

## Triage note

Newly discovered and catalogued today (daily discovery pass; 67 stars, pushed 2 days ago).
`geiger` inventories what's installed; `agentshield`/`AIVault` scan configs and pin approved
permissions — none specifically hunts for *planted* rules or silent overrides left behind by a
prior agent session, cross-checked by a different model. Differentiated niche. Left at
`discovery-log` for a later pass.
