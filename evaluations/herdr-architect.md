# Evaluation: herdr-architect

**Repo:** [jordyvanvorselen/herdr-architect](https://github.com/jordyvanvorselen/herdr-architect)
**Stars:** 59 | **Last updated:** 2026-12-23 (pushed) | **License:** MIT
**Last verified:** 2026-12-24
**Last triaged:** 2026-12-24  <!-- triaged: bulk -->
**Dev loop stage:** Plan
**Layer:** Tooling

---

## What it does

A mod for the Herdr desktop app (the already-catalogued terminal/agent multiplexer)
that renders a coding agent's plan as a reviewable diagram — built with D2 — before any
code is written, so a human can see and approve the shape of the change rather than
reading it as prose or skipping review entirely.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only — the
GitHub description, topics, and repo metadata. It requires the Herdr desktop app as a
host, which we did not set up here.

## What worked

- N/A — not run hands-on.

## What didn't work or surprised us

- N/A — not run hands-on.

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | neutral | Not exercised |
| Speed | neutral | Not exercised |
| Maintainability | + | A diagram review gate before code is written is plausibly cheaper to catch a bad plan on than reviewing the resulting diff, but unmeasured here |
| Safety | neutral | Not exercised |
| Cost Efficiency | neutral | Not exercised |
| Verifiability | neutral | Not exercised |

## Triage note

Left at `discovery-log` (P3 backlog) — newly catalogued today. It is a companion mod
for the already-catalogued `herdr` (not a component shipped inside the same repo — a
separate author, a separate install), the same relationship `herdr-gpui` and
`herdr-kanso` already have to `herdr`. `herdr` itself is not a STACK pick (the STACK
pick in this niche is `claude-squad`), so this does not overlap a STACK pick either.
MIT license, not archived. Not examined further in this pass.

_Triaged 2026-12-24 by the P3 backlog band._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [herdr-architect](https://github.com/jordyvanvorselen/herdr-architect) | tool | Herdr mod (MIT) rendering a coding agent's plan as reviewable diagrams before any code is written | A coding agent's plan is reviewed as prose or not at all, with no way to see and approve it as a diagram inside Herdr before it starts writing code | herdr, herdr-gpui, herdr-kanso, coordinator |
