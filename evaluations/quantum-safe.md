# Evaluation: quantum-safe

**Repo:** [DrCintas/quantum-safe](https://github.com/DrCintas/quantum-safe)
**Stars:** 267 | **Last updated:** 2026-12-07 (pushed) | **License:** MIT
**Last verified:** 2026-12-08
**Last triaged:** 2026-12-08  <!-- triaged: bulk -->
**Dev loop stage:** Review
**Layer:** Process

---

## What it does

An agent skill that migrates a codebase to post-quantum cryptography (hybrid ML-KEM, ML-DSA,
SLH-DSA) — finds weak/classical crypto, fixes it, and verifies the migration with tests and
TLS checks.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the CATALOG
one-liner and repo metadata from today's discovery pass. That is sufficient to place the lead,
not to judge whether the migration is actually correct on a real codebase — it would not support
an ADOPT, and this eval offers none.

## Triage note

Left at `discovery-log`. Newly catalogued today; zero overlap pressure against a STACK pick. No
catalogued incumbent does crypto-migration specifically — `cdmx-in/security-review` and `garak`
scan for vulnerabilities/misconfiguration rather than rewriting cryptographic primitives, so this
is a narrower, differentiated job rather than a redundancy.

_Triaged 2026-12-08 by the P3 backlog band (daily discovery pass)._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [quantum-safe](https://github.com/DrCintas/quantum-safe) | skill | Agent skill (MIT) migrating any codebase to post-quantum cryptography (hybrid ML-KEM, ML-DSA, SLH-DSA) — finds and fixes weak crypto, verified with tests and TLS checks | Codebases carry crypto that won't survive the post-quantum transition, with no agent skill finding, fixing, and verifying the migration | cdmx-in/security-review, garak, paranoid |
