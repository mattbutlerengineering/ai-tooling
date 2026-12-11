# Evaluation: claude-skills-installer

**Repo:** [LarkIncrease/claude-skills-installer](https://github.com/LarkIncrease/claude-skills-installer)
**Stars:** n/a (repo gone) | **Last updated:** n/a | **License:** n/a
**Last verified:** 2026-12-11
**Last triaged:** 2026-12-11  <!-- triaged: bulk -->
**Dev loop stage:** Skills & Plugins
**Layer:** Tooling

---

## What it does

Per the CATALOG.md one-liner at cataloguing time: a CLI (MIT) installing Claude Code Agent
Skills straight from a GitHub repo.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. Checking the repo today, `github.com/LarkIncrease/claude-skills-installer`
returns no result via the GitHub search API (`repo:LarkIncrease/claude-skills-installer` → `total_count: 0`),
and the GitHub user `LarkIncrease` itself does not resolve either — the account or repo has been
deleted or renamed since this lead was catalogued. This evaluation rests entirely on that fact,
not on the tool's behaviour.

## Verdict

**SKIP** — the repo no longer exists on GitHub (404, owner/repo gone; no successor found via
GitHub search). There is nothing left to install or evaluate.

_Triaged 2026-12-11 by the P2 challenger band. Link rot of this kind is normally detector C's
job to flag, but since this lead was already up for triage, the 404 is the whole disposition —
no redundancy judgement was needed or made._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [claude-skills-installer](https://github.com/LarkIncrease/claude-skills-installer) | tool | CLI (MIT) installing Claude Code Agent Skills straight from a GitHub repo | Installing a skill from a GitHub repo into Claude Code is a manual copy/symlink with no one-command installer | openskills, vercel-labs/skills, skill-creator |
