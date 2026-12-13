# Evaluation: tandem

**Repo:** [kyros-software/tandem](https://github.com/kyros-software/tandem)
**Stars:** 11 | **Last updated:** 2026-12-11 (pushed; created 2026-12-09) | **License:** MIT
**Last verified:** 2026-12-13
**Last triaged:** 2026-12-13  <!-- triaged: bulk -->
**Dev loop stage:** Verify
**Layer:** Tooling

---

## What it does

A Chrome browser that a developer and Claude Code drive together, and that remembers how
each site works across sessions.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the repo's
own description and its "Overlaps with" cell (`browser-use`, `ui-harness`, `web2cli`). None of
those peers is a STACK pick (browser-use itself is still an un-adopted P0 lead), so there is no
named incumbent to call this redundant with.

## Verdict

**discovery-log — tentative read** — a newly-created shared-browser-plus-memory tool for
human/agent co-driving. Differentiator over plain browser-use/ui-harness is the persisted
per-site memory and human-in-the-loop driving; worth a hands-on look rather than a mechanical
SKIP.

## Triage note

Left at `discovery-log`. Low star count (11) and one week old — re-check growth before
investing eval time.

_Triaged 2026-12-13 by the daily discovery-and-triage routine._
