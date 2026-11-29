# Evaluation: VulnDog

**Repo:** [Keutonim/VulnDog](https://github.com/Keutonim/VulnDog)
**Stars:** 35 | **Last updated:** 2026-11-23 (pushed) | **License:** MIT
**Last verified:** 2026-11-29
**Last triaged:** 2026-11-29  <!-- triaged: bulk -->
**Dev loop stage:** Review
**Layer:** Tooling

---

## What it does

A local proxy companion for active vulnerability hunting — watches requests sent at a bug-bounty
or pentest target and highlights the ones matching known vuln patterns from a 456K CVE/CWE/exploit
offline knowledge base. Zero deps, stdlib Python, advisory candidates only, never findings.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the CATALOG
one-liner and repo metadata. Not sufficient to support an ADOPT, which this eval does not offer.

## Triage note

Newly discovered and catalogued today (daily discovery pass; 35 stars, brand new). `bounty-guard`
scans GitHub issues/repos for prompt-injection traps rather than live proxy traffic for CVE
pattern matches — a different job. No STACK overlap and no license/archival issue. Left at
`discovery-log` for a later pass.
