# Evaluation: agentaudit

**Repo:** [abdelrahmanwesamgad/agentaudit](https://github.com/abdelrahmanwesamgad/agentaudit)
**Stars:** 247 | **Last updated:** 2026-12-25 (pushed) | **License:** none specified
**Last verified:** 2026-12-24
**Last triaged:** 2026-12-24  <!-- triaged: bulk -->
**Dev loop stage:** Review
**Layer:** Tooling

---

## What it does

A read-only, dependency-free Rust CLI that checks a repository *before you open it in a
coding agent* — scanning for hidden auto-run tasks, disguised malware, risky hooks,
risky MCP server declarations, agent-permission grants, and exposed keys.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only — the
GitHub description, topics, and repo metadata. GitHub reports no SPDX-detected license
(`NOASSERTION`); we did not check the repo for a README-declared or package-manifest
license beyond what GitHub's own detector reports, so "no declared license" here is
GitHub's licensee read, not a confirmed absence.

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
| Safety | + (plausible, unverified) | Pre-open repo scanning for hidden auto-run/malware/risky-MCP risk is a real class of supply-chain risk; not independently measured here |
| Cost Efficiency | neutral | Not exercised |
| Verifiability | neutral | Not exercised |

## Triage note

Left at `discovery-log` (P3 backlog) — newly catalogued today, not archived, and
`tool` Type (not a vendored skill/plugin), so the P4 mechanical-skip band (which
disposes vendored artifacts on a disqualifying license) does not apply here even though
no license is declared — the license bar matters for what is copied into a consuming
repo, and a CLI you run is a different question from a skill's text you vendor. The
missing license is still worth a human's attention before any adoption call, since
"no declared license" means no redistribution/modification grant at all, not merely a
copyleft term. Its closest catalogued peers (`SkillSpector`, `skill-scanner`,
`skilldoctor`) scan *skills*, not whole repos before opening — different enough in
scope that this is not a P2 redundancy call. Not examined further in this pass.

_Triaged 2026-12-24 by the P3 backlog band._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [agentaudit](https://github.com/abdelrahmanwesamgad/agentaudit) | tool | ⚠️ no declared license — read-only Rust CLI checking a repo for hidden auto-run tasks, disguised malware, risky MCP servers, and exposed keys before you open it | Opening an unfamiliar repo in a coding agent can trigger hidden auto-run tasks, malicious hooks, or risky MCP servers before anyone has looked at anything | SkillSpector, skill-scanner, skilldoctor |
