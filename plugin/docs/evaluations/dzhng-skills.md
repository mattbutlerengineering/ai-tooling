# Evaluation: dzhng/skills

**Repo:** [dzhng/skills](https://github.com/dzhng/skills)
**Stars:** 1,600 | **Last updated:** 2026-12 (pushed) | **License:** MIT
**Last verified:** 2026-12-25
**Last triaged:** 2026-12-25  <!-- triaged: bulk -->
**Dev loop stage:** Skills & Plugins
**Layer:** Tooling

---

## What it does

Reusable agent skill pack (MIT) for Claude Code, Codex, and other skill-compatible agents,
covering an explore → write-spec → implement → review → curate loop ("growing software
farms": let agents build unattended, then weed/prune/curate what grew). ~30 skills grouped
as Plan, Implement, Review, Visual, Authoring, and Graphics. Installs via `npx skills add
dzhng/skills` or by copying a skill folder into `.claude/skills/`.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the repo's
own README and skill listing, license file, and commit/star counts, read via WebFetch (this
session's `gh` access is scoped to the ai-tooling repo only, so a direct API lookup of this
repo was not available).

## Triage note

New lead: a general-purpose practitioner skill pack, the same shape as `mattpocock/skills`
(ADOPT, MEASURED, in STACK) and `coleam00/skills` (discovery-log). Left at `discovery-log`:
a P2-style challenger to the incumbent rather than a novel gap, since this category already
holds an ADOPT pick, but this pack's specific build-then-curate framing hasn't been compared
against that incumbent hands-on, so a mechanical SKIP would be premature.

_Triaged 2026-12-25 by the daily discovery routine (today's new lead)._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [dzhng/skills](https://github.com/dzhng/skills) | skill | Reusable agent skill pack (MIT) for an explore → spec → build-unattended → curate loop | Growing code unattended with agents has no skill set for exploring, speccing, building, then curating what grew | mattpocock/skills, coleam00/skills, godmode |
