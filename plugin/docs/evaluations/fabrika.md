# Evaluation: fabrika

**Repo:** [smixs/fabrika](https://github.com/smixs/fabrika)
**Stars:** 35 | **Last updated:** 2026-12-28 (pushed) | **License:** Apache-2.0
**Last verified:** 2026-12-29
**Last triaged:** 2026-12-29  <!-- triaged: bulk -->
**Dev loop stage:** Implement
**Layer:** Process

---

## What it does

A "Dark Factory" framework of runbooks, skills and hooks (hooks in one Python file, bin/df): agents write code, tests verify it, a second agent reviews, a human decides the release. Targets Claude Code, Codex and others. Very young (3 commits); claims are the author's own.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This lead is source-grounded only: repo page metadata and README read via web fetch (the sandbox cannot call the GitHub API for repos outside this one). It would not support an ADOPT, and this eval offers none.

## Verdict

**discovery-log — tentative read** — catalogued as a lead on 2026-12-29; never exercised, no verdict.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [fabrika](https://github.com/smixs/fabrika) | framework | "Dark Factory" runbooks, skills and hooks (Apache-2.0) — agents write code, tests and a second-agent review gate before a human release decision | Autonomous code generation lacks a verify-and-review gate before release | mstack, superpowers, agent-skills |
