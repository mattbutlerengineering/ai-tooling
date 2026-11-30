# Evaluation: claude-ready

**Repo:** [shifulegend/claude-ready](https://github.com/shifulegend/claude-ready)
**Stars:** 106 | **Last updated:** 2026-11-29 (pushed) | **License:** MIT
**Last verified:** 2026-11-30
**Last triaged:** 2026-11-30  <!-- triaged: bulk -->
**Dev loop stage:** Plan (repo/agent-instruction scaffolding)
**Layer:** Tooling

---

## What it does

A one-command `/claude-ready` skill that audits any repo and scaffolds a lean `CLAUDE.md`,
scoped rules, permissions, and hooks — a quick-start for agent governance on a repo that has
none yet.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the CATALOG
one-liner and repo metadata. Not sufficient to support an ADOPT, which this eval does not offer.

## Triage note

Newly discovered and catalogued today (daily discovery pass; 106 stars, pushed yesterday).
Overlaps `model-citizen` (cross-harness control plane for rules/skills/hooks) and `tetriz-harness`
(recommends and rolls out harness changes), but both assume an existing checkout to project onto
or audit — `claude-ready` is scoped to bootstrapping a repo with none yet, closer to this repo's
own `setup-workflow` skill than to either. Differentiated enough to deserve a real look rather
than a mechanical SKIP. Left at `discovery-log` for a later pass.
