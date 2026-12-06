# Evaluation: cos-topconf-skill

**Repo:** [OrrrGE/cos-topconf-skill](https://github.com/OrrrGE/cos-topconf-skill)
**Stars:** 100 | **Last updated:** 2026-12-04 (pushed) | **License:** MIT
**Last verified:** 2026-12-06
**Last triaged:** 2026-12-06  <!-- triaged: bulk -->
**Dev loop stage:** Research & Discovery
**Layer:** Process

---

## What it does

A meta-skill that distills a research domain's top-venue papers or study materials into
a mechanically verified Agent Skill — for Antigravity, Claude Code, Codex, and opencode —
rather than a fixed collection of pre-written skills.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: it
rests on the repo's own description, license, and star count. That is sufficient for a
first-pass catalog placement and overlap check, not for a behavioral verdict.

## Triage note

Brand new. Its own "Overlaps with" cell cites `agent-skills` and `documentation-and-adrs`
(both STACK picks), which puts it in the P2 challenger band — but it does a different job:
generating a *new* skill from a body of research papers, not shipping a fixed skill
collection or writing docs. SKIPping a two-day-old tool as "redundant" on an
auto-detected overlap citation, with no hands-on comparison, would be a premature
judgment call this lane isn't equipped to make (same reasoning as `cluede`'s triage
note). Left at `discovery-log`; stamped as examined today.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [cos-topconf-skill](https://github.com/OrrrGE/cos-topconf-skill) | skill | Meta-skill (MIT) distilling a research domain's top-venue papers into a mechanically verified Agent Skill | Turning a body of research papers or study material into a usable, verified Agent Skill is manual and ad hoc | skillland-io/skills, autoprompt-skill, agent-skills |
