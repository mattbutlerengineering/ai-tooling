# Evaluation: design-system-audit

**Repo:** [strongeron/design-system-audit](https://github.com/strongeron/design-system-audit)
**Stars:** 13 | **Last updated:** 2026-12-11 (pushed; created 2026-12-07) | **License:** MIT
**Last verified:** 2026-12-13
**Last triaged:** 2026-12-13  <!-- triaged: bulk -->
**Dev loop stage:** Verify
**Layer:** Tooling

---

## What it does

A Claude Code/Codex plugin that audits React, Astro, Svelte, and Vue apps for design-system
drift — hard-coded colors and sizes, unused components, and missing hover/focus states — with
file:line evidence and a CI count guard.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the repo's
own description and its "Overlaps with" cell (`pixelpact`, `gridlines`, `oa-design`). That is
sufficient to place it in the catalog and check for a named STACK redundancy; none of those
peers is a STACK pick, so there is no mechanical SKIP here.

## Verdict

**discovery-log — tentative read** — a narrow, concrete design-system lint/audit plugin with a
CI guard, distinct from the broader "UI looks AI-generated" skill cluster (`unslopovich`,
`taste-skill`) in that it targets design-token/component drift specifically rather than
general AI-slop patterns.

## Triage note

Left at `discovery-log` for a future hands-on eval. Worth checking whether it meaningfully
differs from `pixelpact`'s contract-testing approach once exercised.

_Triaged 2026-12-13 by the daily discovery-and-triage routine._
