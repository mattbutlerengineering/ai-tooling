# Evaluation: context-shield

**Repo:** [bojieli/context-shield](https://github.com/bojieli/context-shield)
**Stars:** 42 | **Last updated:** 2026-12-28 (pushed) | **License:** MIT
**Last verified:** 2026-12-29
**Last triaged:** 2026-12-29  <!-- triaged: bulk -->
**Dev loop stage:** Review
**Layer:** Tooling

---

## What it does

Go hooks that screen tool output and subagent replies in Claude Code and Codex CLI by sending them to an external policy service (TypeSafe Jev) before they reach the main agent. Fails open when the service is unavailable; results leave the machine.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This lead is source-grounded only: repo page metadata and README read via web fetch (the sandbox cannot call the GitHub API for repos outside this one). It would not support an ADOPT, and this eval offers none.

## Verdict

**discovery-log — tentative read** — catalogued as a lead on 2026-12-29; never exercised, no verdict.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [context-shield](https://github.com/bojieli/context-shield) | tool | Go hooks (MIT) screening tool output and subagent replies in Claude Code and Codex CLI via an external policy service | Injected or unsafe tool output reaches the main agent unchecked | SkillSpector, cc-safety-net |
