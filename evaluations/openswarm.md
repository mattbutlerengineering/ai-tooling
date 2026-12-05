# Evaluation: OpenSwarm

**Repo:** [neumyor/OpenSwarm](https://github.com/neumyor/OpenSwarm)
**Stars:** 31 | **Last updated:** 2026-12-04 (pushed) | **License:** MIT
**Last verified:** 2026-12-05
**Last triaged:** 2026-12-05  <!-- triaged: bulk -->
**Dev loop stage:** Implement
**Layer:** Tooling

---

## What it does

Swarm mode turning any coding agent — Claude Code, Codex, DeepSeek Harness, Cursor, Gemini
CLI, or any MCP client — into a coordinated team working one task together, rather than a
single agent acting alone.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: it rests
on the repo's own description, license, and star count, caught two days after the repo was
created. It is sufficient for a first-pass catalog placement and overlap check, not for a
behavioral verdict.

## Triage note

Brand new (created 2026-12-03) and cites `claude-squad` — already in STACK at CONDITIONAL —
in its own "Overlaps with" cell, landing it in the P2 challenger band. "Swarm mode for every
MCP client" is a broader claim than claude-squad's terminal-agent management, and nothing
here has actually exercised the difference. SKIPping it as redundant this early would be a
coin flip, not a judgment. Left at `discovery-log`; stamped as examined today.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [OpenSwarm](https://github.com/neumyor/OpenSwarm) | tool | Swarm mode turning any coding agent into a coordinated team (MIT) | Running Claude Code, Codex, Cursor, or Gemini CLI as a single agent leaves no built-in way to coordinate them as a team on one task | claude-squad, orca, AgentsMesh |
