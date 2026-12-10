# Evaluation: mekiki

**Repo:** [sahenjp/mekiki](https://github.com/sahenjp/mekiki)
**Stars:** 129 | **Last updated:** n/a (not checked via API; this session's GitHub access is repo-scoped) | **License:** MIT
**Last verified:** 2026-12-10
**Last triaged:** 2026-12-10  <!-- triaged: bulk -->
**Dev loop stage:** Outer Loop
**Layer:** Tooling

---

## What it does

A Rust-based tool (server, CLI, or Agent Skill) that helps AI agents and developers
check open-source packages before installing them — read-only discovery, comparison,
and inspection aimed at catching "slopsquatted" (fake or AI-hallucinated) packages.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the
repo's own README (fetched over the web, since this session's GitHub API access is
scoped to this repository and does not extend to arbitrary repos) plus the CATALOG
"Overlaps with" cell. That is sufficient to place the lead against its closest catalog
peers, not to support any verdict, and none is offered here.

## Triage note

Cites `SkillSpector` in its "Overlaps with" cell, which bands this P2 challenger — but
`SkillSpector` (the STACK incumbent) scans third-party *agent skills* for prompt
injection before you install them. `mekiki`'s job is general package-supply-chain
verification — telling a real npm/PyPI/crates package from a typosquatted or
AI-hallucinated one, a dependency-confusion concern, not a skill-content-safety one.
Both are "check it before you install it" tools, but for different artifact classes
and different threat models, so a redundancy SKIP would be mechanical rather than a
real judgement. Left at `discovery-log` — a first-time hands-on eval would want to
confirm the slopsquatting-detection mechanism actually works before any verdict.

_Triaged 2026-12-10 by the daily discovery-and-triage routine (bulk, eliminate-only).
Left, not SKIPped._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [mekiki](https://github.com/sahenjp/mekiki) | MCP server | Read-only OSS discovery, comparison, and inspection with anti-slopsquatting verification (MIT) — server, CLI, and Agent Skill | Agents and devs can't quickly tell a real package from an AI-hallucinated or slopsquatted one before installing it | scorecard, SkillSpector |
