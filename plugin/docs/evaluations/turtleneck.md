# Evaluation: turtleneck

**Repo:** [zooperfun/turtleneck](https://github.com/zooperfun/turtleneck)
**Stars:** 74 | **Last updated:** 2026-12-18 (pushed) | **License:** MIT
**Last verified:** 2026-12-19
**Last triaged:** 2026-12-19  <!-- triaged: bulk -->
**Dev loop stage:** Verify
**Layer:** Tooling

---

## What it does

Three design-review skills for AI coding agents (Codex, Claude Code, Antigravity):
`turtleneck` (usability review — flows, copy, basic accessibility), `turtleneck-ui`
(visual-polish check — spacing, alignment, typography, responsive layout), and
`turtleneck-deslop` (flags generic template elements and suggests what to cut). Takes a
Figma frame, screenshot, source file, or preview URL as input; findings come back
numbered with a location, fix, and "done when" condition. Collects no telemetry.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: repo
metadata and a README read. Sufficient to place it against catalogued peers, not to
confirm review quality against a real design.

## Triage note

Overlaps `gridlines` (alignment-pass skill), `pixelpact` (numeric contract-testing CLI for
UI vs. a reference), and `design-system-audit` (plugin auditing hard-coded design-system
values) — all design-review peers, none an exact match: this one is the only one framed as
three distinct review lenses (usability / visual polish / generic-template "deslop") rather
than a single mechanical check. No STACK incumbent cited, no disqualifying license. Left at
`discovery-log` for a real hands-on eval.

_Triaged 2026-12-19 by the P3 backlog band._
