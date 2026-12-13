# Evaluation: make-no-mistakes-twice

**Repo:** [kartikayverma56/make-no-mistakes-twice](https://github.com/kartikayverma56/make-no-mistakes-twice)
**Stars:** 6 | **Last updated:** 2026-12-10 (pushed; created 2026-12-09) | **License:** MIT
**Last verified:** 2026-12-13
**Last triaged:** 2026-12-13  <!-- triaged: bulk -->
**Dev loop stage:** Cross-cutting (Memory & Context)
**Layer:** Tooling

---

## What it does

Hooks for Claude Code, Codex, Gemini CLI, Cursor, and Copilot that learn recurring mistakes
from git history, so coding agents stop repeating bugs a team already fixed.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the repo's
own description and the CATALOG "Overlaps with" cell (`claude-reflect`, `AgentRecall-MCP`,
`pro-workflow`). That is sufficient for a SKIP that turns on *redundancy with a catalogued
incumbent*, not on the tool's behaviour — a question the overlap answers directly.

## Verdict

**SKIP** — redundant with `claude-reflect` (STACK ADOPT/MEASURED, installed — "turns session
corrections into persistent CLAUDE.md rules" because "agent keeps making the same mistakes;
doesn't learn from feedback"). That is the same job this tool does — surfacing recurring
mistakes so an agent stops repeating them — just sourced from git history via hooks instead of
session corrections. A brand-new (created 2026-12-09), 6-star repo with no benchmark or stated
capability gap against an incumbent already installed and validated in this stack does not
justify a second tool in an already-covered niche.

_Triaged 2026-12-13 by the P2 challenger band (daily discovery routine)._
