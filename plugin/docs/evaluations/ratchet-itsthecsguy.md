# Evaluation: ratchet (itsthecsguy)

**Repo:** [itsthecsguy/ratchet](https://github.com/itsthecsguy/ratchet)
**Stars:** 155 | **Last updated:** 2026-11-30 (pushed) | **License:** MIT
**Last verified:** 2026-11-30
**Last triaged:** 2026-11-30  <!-- triaged: bulk -->
**Dev loop stage:** Plan (agent-instruction diagnostics)
**Layer:** Tooling

---

## What it does

Typechecks coding-agent guardrails — turns `CLAUDE.md`, `AGENTS.md`, and `SKILL.md` rules into
deterministic checks across coding-agent harnesses, so a rule stated in prose can be verified
mechanically instead of trusted to agent compliance alone.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the CATALOG
one-liner and repo metadata. Not sufficient to support an ADOPT, which this eval does not offer.

## Triage note

Newly discovered and catalogued today (daily discovery pass; 155 stars, brand new). Note the
display-name collision: this repo is **not** the `0xwilliamortiz/ratchet` git-hook compliance
monitor already in `CATALOG.md` (marked ⚠️ gone — repo and author 404 since 2026-08-15) — the two
are unrelated tools that happen to share a name, so the catalog row is disambiguated as
"ratchet (itsthecsguy)". `reporails/cli` diagnoses whether instructions are well-formed; this
tool goes further by compiling guardrails into deterministic rules — plausibly differentiated,
but too thin a signal at 155 stars (day of creation) to call redundant. Left at `discovery-log`
for a later pass.
