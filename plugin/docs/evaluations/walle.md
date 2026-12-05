# Evaluation: walle

**Repo:** [sidharthrajaram/walle](https://github.com/sidharthrajaram/walle)
**Stars:** 59 | **Last updated:** 2026-12-04 (pushed) | **License:** MIT
**Last verified:** 2026-12-05
**Last triaged:** 2026-12-05  <!-- triaged: bulk -->
**Dev loop stage:** Implement
**Layer:** Tooling

---

## What it does

A skill plus a local utility that cleans up after coding agents — reliably finding and
clearing the stray build output, logs, and temp files ("artifact exhaust") agent sessions
leave behind, to reclaim storage space.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: it rests
on the repo's own description, license, and star count, caught one day after the repo was
created. It is sufficient for a first-pass catalog placement, not for a behavioral verdict.

## Triage note

Nothing structural bands this lead — no catalogued STACK pick is cited in its own overlaps,
it is not archived, and it is not vendored under a disqualifying license. It targets a
different kind of mess than `poo` (which reclaims build/cache/simulator disk space generally)
— walle is scoped specifically to agent session exhaust — differentiated enough to deserve a
real hands-on look rather than a mechanical disposition. Left at `discovery-log`; stamped as
examined today.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [walle](https://github.com/sidharthrajaram/walle) | skill | Cleans up leftover artifact exhaust coding agents leave behind (MIT) | Coding-agent sessions accumulate stray build output, logs, and temp files that nothing reliably tracks or reclaims | poo, fireworks-branch-killer, worktrunk |
