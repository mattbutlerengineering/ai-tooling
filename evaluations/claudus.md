# Evaluation: claudus

**Repo:** [HHAKOBIAN/claudus](https://github.com/HHAKOBIAN/claudus)
**Stars:** 341 | **Last updated:** 2026-12-31 (pushed) | **License:** MIT
**Last verified:** 2026-12-31
**Last triaged:** 2026-12-31  <!-- triaged: bulk -->
**Dev loop stage:** Implement
**Layer:** Tooling

---

## What it does

Electron desktop editor (v0.1.22, MIT, source in repo) that wraps an existing Claude Code install: follow each step, agent and subagent, review every change, answer questions and queue the next task. Independent project; macOS/Windows/Linux; README discloses the Windows installer is unsigned.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This lead is source-grounded only: repo metadata from `gh search` and the README (and `package.json` where noted) read over raw HTTP on 2026-12-31 (the sandbox cannot call the GitHub repo API outside this repo). It would not support an ADOPT, and this eval offers none.

## Verdict

**discovery-log — tentative read** — catalogued as a lead on 2026-12-31; never exercised, no verdict. Created within the last week, so stars and activity are too young to read as a maintenance signal.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [Claudus](https://github.com/HHAKOBIAN/claudus) | tool | Open-source desktop editor (MIT) showing each Claude Code step, agent and subagent with change review | Hard to follow what Claude Code and its subagents are doing in a terminal | claude-super-sidebar, claude-squad, abtop |
