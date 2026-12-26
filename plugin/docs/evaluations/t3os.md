# Evaluation: t3os

**Repo:** [pingdotgg/t3os](https://github.com/pingdotgg/t3os)
**Stars:** 1,136 | **Last updated:** 2026-12-26 (pushed) | **License:** MIT
**Last verified:** 2026-12-26
**Last triaged:** 2026-12-26  <!-- triaged: bulk -->
**Dev loop stage:** Implement
**Layer:** Infrastructure
**Agents / harnesses:** agnostic

---

## What it does

An early-alpha "OS for your agents" — the repo's own description reads "Pretty sloppy. Early alpha. Be careful." The README frames it as an OS-level layer for running a fleet of coding agents, but the maturity disclaimer is the maintainer's own.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only — the GitHub description and repo metadata from today's daily discovery scan. The maintainer's own "pretty sloppy, early alpha, be careful" framing is quoted verbatim above rather than softened.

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

Left at `discovery-log` (new lead). From a known maintainer team (ping.gg/t3), but the repo's own description is an explicit maturity warning ("pretty sloppy, early alpha, be careful") — a human should weigh that before any hands-on run, not just the star count. Overlaps the same control-plane cluster as `paperclip`, `orca`, `claude-squad`.

_Triaged 2026-12-26 by the daily discovery pass (bulk)._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [t3os](https://github.com/pingdotgg/t3os) | platform | Early-alpha OS for running a fleet of coding agents (MIT) | Running several coding agents has no dedicated OS-level layer coordinating them, only separate terminals | paperclip, orca, claude-squad |
