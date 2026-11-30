# Evaluation: skillland-io/skills

**Repo:** [skillland-io/skills](https://github.com/skillland-io/skills)
**Stars:** 156 | **Last updated:** 2026-11-27 (pushed) | **License:** MIT
**Last verified:** 2026-11-30
**Last triaged:** 2026-11-30  <!-- triaged: bulk -->
**Dev loop stage:** Review
**Layer:** Tooling

---

## What it does

Agent skills that validate, fix, and build `SKILL.md` files using the Skillland validator, for
Claude Code, Codex, and Cursor — a skill-authoring quality-control pack rather than a
security/malice scanner.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the CATALOG
one-liner and repo metadata. Not sufficient to support an ADOPT, which this eval does not offer.

## Triage note

Newly discovered and catalogued today (daily discovery pass; 156 stars, pushed 3 days ago).
`skilldoctor` and `agent-plugin-lint` both lint/validate skill and plugin manifests, but
`skillland-io/skills` frames itself as authoring tooling (validate, fix, *build*) rather than a
pre-install security/compatibility gate — plausibly a different job, too thin a signal to call
redundant. Left at `discovery-log` for a later pass.
