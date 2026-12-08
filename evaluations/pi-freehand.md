# Evaluation: pi-freehand

**Repo:** [seandavi/pi-freehand](https://github.com/seandavi/pi-freehand)
**Stars:** 50 | **Last updated:** 2026-12-05 (pushed) | **License:** ⚠️ no license (NOASSERTION)
**Last verified:** 2026-12-08
**Last triaged:** 2026-12-08  <!-- triaged: bulk -->
**Dev loop stage:** Implement
**Layer:** Tooling

---

## What it does

A freehand mode for the `pi` coding agent — one bash tool, a minimal prompt, and a meter that
rolls up usage from nested `pi` runs.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the CATALOG
one-liner and repo metadata from today's discovery pass. That is sufficient to place the lead,
not to judge the usage-meter accuracy hands-on — it would not support an ADOPT, and this eval
offers none.

## Triage note

Left at `discovery-log`, not SKIPped despite the no-license flag. It is not a vendored skill/plugin
Type (it's a tool/extension you run, not text copied into a consuming repo), so the P4
mechanical-skip license bar does not apply; a missing-license SKIP here would be the wrong band's
reasoning. It is a thin extension of `pi` (already catalogued), complementary rather than
redundant — no mechanical SKIP applies on overlap grounds either.

_Triaged 2026-12-08 by the P3 backlog band (daily discovery pass)._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [pi-freehand](https://github.com/seandavi/pi-freehand) | tool | Freehand mode for the pi coding agent (⚠️ no license) — one bash tool, a minimal prompt, and a meter rolling up usage from nested pi runs | pi's standard mode carries a heavier tool/prompt surface than a freehand session needs, with no usage view across nested runs | pi, pi-gpui, oh-my-pi |
