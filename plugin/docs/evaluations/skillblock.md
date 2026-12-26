# Evaluation: skillblock

**Repo:** [chen9965/skillblock](https://github.com/chen9965/skillblock)
**Stars:** 254 | **Last updated:** 2026-12-22 (pushed) | **License:** MIT
**Last verified:** 2026-12-26
**Last triaged:** 2026-12-26  <!-- triaged: bulk -->
**Dev loop stage:** Review
**Layer:** Tooling
**Agents / harnesses:** agnostic

---

## What it does

Uses your own AI agent to find and remove hidden ads, forced endorsements, and referral links in third-party skills, returning file and line evidence. No extra API key needed.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only — the GitHub description and repo metadata from today's daily discovery scan.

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

Left at `discovery-log` (new lead). MIT. The existing Security & Safety skill scanners (`skill-scanner`, `SkillSpector`, `skilldoctor`, `agent-scan`, etc.) focus on prompt injection, exfiltration, and tool poisoning; `skillblock` targets a different, narrower risk class — hidden monetization (ads, forced endorsements, referral links) — that none of the existing entries explicitly claim to catch. Not clearly redundant.

_Triaged 2026-12-26 by the daily discovery pass (bulk)._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [skillblock](https://github.com/chen9965/skillblock) | tool | Uses your own agent (MIT) to find and remove hidden ads, forced endorsements, and referral links in third-party skills, with file/line evidence | Third-party skills can carry hidden monetization (ads, forced endorsements, referral links) that existing scanners focused on prompt injection/exfiltration don't flag | skill-scanner, SkillSpector, skilldoctor |
