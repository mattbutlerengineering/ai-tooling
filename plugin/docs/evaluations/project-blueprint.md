# Evaluation: project-blueprint

**Repo:** [ZeeMaicee/project-blueprint](https://github.com/ZeeMaicee/project-blueprint)
**Stars:** 90 | **Last updated:** 2026-12-18 (pushed) | **License:** MIT
**Last verified:** 2026-12-18
**Last triaged:** 2026-12-18  <!-- triaged: bulk -->
**Dev loop stage:** Plan
**Layer:** Tooling

---

## What it does

A portable Agent Skill (single SKILL.md) for OpenCode, Claude Code, Codex, Cursor and Copilot that generates 14 project documents, an AGENTS.md, a 21-document agent pack and a phased execution plan with security gates before any code is written. Installed by cloning into the harness skills folder; needs only bash and perl.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the
repo's description, license and star metadata from the GitHub search API and a README
read. Sufficient to place it against catalogued peers, not to confirm any claim it makes.

## Verdict

**discovery-log — tentative read** — not exercised; overlaps `spec-kit` and `GSD`, the incumbent Plan-stage spec-driven tools (GSD is a STACK pick); a redundancy call needs a side-by-side run.

_Triaged 2026-12-18 by the daily discovery pass. Left at `discovery-log`: no disqualifying
license or archival signal, and no redundancy case strong enough to SKIP without a run._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [project-blueprint](https://github.com/ZeeMaicee/project-blueprint) | skill | Portable SKILL.md (MIT) that turns an idea or codebase into 14 project docs, AGENTS.md, a phased plan and security gates before code is written | Agents start coding from a vague idea with no spec, plan or security gates; want a documented plan generated first | spec-kit, BMAD-METHOD, GSD (Get Shit Done) |
