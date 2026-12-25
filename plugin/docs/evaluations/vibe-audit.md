# Evaluation: vibe-audit

**Repo:** [Barrierpacut/vibe-audit](https://github.com/Barrierpacut/vibe-audit)
**Stars:** 101 | **Last updated:** 2026-12-24 (pushed) | **License:** MIT
**Last verified:** 2026-12-24
**Last triaged:** 2026-12-24  <!-- triaged: bulk -->
**Dev loop stage:** Review
**Layer:** Tooling

---

## What it does

A local-first, single-binary AI code security scanner aimed at vibe-coded apps. It
checks for missing auth middleware, IDOR (insecure direct object reference), hardcoded
secrets, and logic bugs, with a SQLite cache and no Docker dependency.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only — the
GitHub description, topics, and repo metadata.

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
| Safety | + (plausible, unverified) | Targets IDOR/auth/secret-handling bugs specific to vibe-coded apps; not independently measured |
| Cost Efficiency | neutral | Not exercised |
| Verifiability | neutral | Not exercised |

## Triage note

Left at `discovery-log` (P3 backlog) — newly catalogued today. Its closest catalogued
peers (`vibe-preflight`, `vibe-breakpoint`, `prod-readiness`) are not STACK picks, so
this does not trigger the P2 challenger band. MIT, not archived, not vendored under a
disqualifying license. Not examined further in this pass.

_Triaged 2026-12-24 by the P3 backlog band._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [vibe-audit](https://github.com/Barrierpacut/vibe-audit) | tool | Local-first AI code security scanner (MIT, single binary, SQLite cache) catching missing auth middleware, IDOR, and hardcoded secrets in vibe-coded apps | Vibe-coded apps ship with auth, IDOR, and secret-handling bugs that nobody scanned for before shipping | vibe-preflight, vibe-breakpoint, prod-readiness |
