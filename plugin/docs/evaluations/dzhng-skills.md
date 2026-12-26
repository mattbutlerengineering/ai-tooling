# Evaluation: dzhng/skills

**Repo:** [dzhng/skills](https://github.com/dzhng/skills)
**Stars:** 1,556 | **Last updated:** 2026-12-24 (pushed) | **License:** MIT
**Last verified:** 2026-12-26
**Last triaged:** 2026-12-26  <!-- triaged: bulk -->
**Dev loop stage:** Implement
**Layer:** Process
**Agents / harnesses:** agnostic

---

## What it does

Reusable agent skills for growing "software farms": explore ideas, write specs, let agents build unattended, then curate what grew (weed, prune, review). Works with Claude Code, Codex, and other skill-compatible agents.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only — the GitHub description and repo metadata from today's daily discovery scan.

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

Left at `discovery-log` (new lead). MIT, actively pushed, distinct "explore/spec/unattended-build/curate" framing vs the already-catalogued `coleam00/skills` (PIV loop) and `godmode` (full-lifecycle skill pack) — not clearly dominated by either, so a mechanical SKIP would be premature.

_Triaged 2026-12-26 by the daily discovery pass (bulk)._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [dzhng/skills](https://github.com/dzhng/skills) | skill | Reusable agent skills (MIT) for growing "software farms" — explore, spec, unattended build, then curate (weed/prune/review) | Letting agents build unattended with no structured explore→spec→build→curate loop means output needs manual curation from scratch | coleam00/skills, godmode, agent-skills |
