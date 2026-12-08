# Evaluation: go-anything

**Repo:** [boracomet/go-anything](https://github.com/boracomet/go-anything)
**Stars:** 284 | **Last updated:** 2026-12-07 (pushed) | **License:** MIT
**Last verified:** 2026-12-08
**Last triaged:** 2026-12-08  <!-- triaged: bulk -->
**Dev loop stage:** Review
**Layer:** Tooling

---

## What it does

Rewrites an application into Go piece by piece, checked against the original's behavior at
every step, from TypeScript, JavaScript, Python, Rust, Ruby, Java, C, PHP, C#, Kotlin,
PowerShell, or Swift.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the CATALOG
one-liner and repo metadata from today's discovery pass. That is sufficient to place the lead,
not to judge whether the step-by-step behavior check actually holds — it would not support an
ADOPT, and this eval offers none.

## Triage note

Left at `discovery-log`. Newly catalogued today; zero overlap pressure against a STACK pick.
Closest catalogued peer is `nanolize` (shrinks a repo while proving preserved behaviors still
hold) — a related but distinct job: nanolize reduces code size in place, go-anything migrates
to a different language entirely. Not a clear redundancy either way; a real read would check
whether the "checked at every step" claim holds on a non-trivial migration.

_Triaged 2026-12-08 by the P3 backlog band (daily discovery pass)._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [go-anything](https://github.com/boracomet/go-anything) | tool | Rewrites an app into Go piece by piece (MIT), checked against the original behavior at every step, from TS/JS/Python/Rust/Ruby/Java/C/PHP/C#/Kotlin/PowerShell/Swift | Migrating a codebase to Go by hand risks silent behavior drift, with no step-by-step check against the original | nanolize, shrink-anything, simplify-codebase |
