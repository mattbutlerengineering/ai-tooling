# Evaluation: agentcop

**Repo:** [ancker1/agentcop](https://github.com/ancker1/agentcop)
**Stars:** 7 | **Last updated:** 2026-12-09 (pushed; created 2026-12-07) | **License:** MIT
**Last verified:** 2026-12-13
**Last triaged:** 2026-12-13  <!-- triaged: bulk -->
**Dev loop stage:** Plan
**Layer:** Tooling

---

## What it does

An offline linter for AI agent instructions — finds broken skill references, frontmatter
typos, stale paths and scripts, and contradictions in CLAUDE.md, AGENTS.md, skills, subagents,
and Cursor rules. Zero config, with `--fix`.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the repo's
own description and its "Overlaps with" cell (`claude-md-doctor`, `agents-contract`,
`reporails/cli`). None of those peers is a STACK pick, so there is no named incumbent to call
this redundant with.

## Verdict

**discovery-log — tentative read** — this repo's own `CLAUDE.md` governance style (dozens of
detectors policing CLAUDE.md/evaluation drift) makes this exact niche directly relevant; a
dense cluster already exists (`claude-md-doctor`, `agents-contract`, `reporails/cli`,
`open-skill-sunset`, `deckhand`), so the differentiator (if any) needs a hands-on check before
concluding anything stronger.

## Triage note

Left at `discovery-log`. Worth comparing head-to-head against the existing instruction-linter
cluster in a real hands-on eval rather than guessing which one wins from descriptions alone.

_Triaged 2026-12-13 by the daily discovery-and-triage routine._
