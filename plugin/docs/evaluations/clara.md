# Evaluation: clara

**Repo:** [sherwinvishesh/clara](https://github.com/sherwinvishesh/clara)
**Stars:** 408 | **Last updated:** 2026-11-30 (pushed) | **License:** Apache-2.0
**Last verified:** 2026-12-01
**Last triaged:** 2026-12-01  <!-- triaged: bulk -->
**Dev loop stage:** Implement (team coordination around agent work)
**Layer:** Tooling

---

## What it does

A project-management board for teams that work with coding agents. The board itself is
Markdown committed to the repo rather than a hosted database; people use a CLI and a web
UI to read and edit it, and agents read/write it over MCP — one shared, git-native source
of truth instead of a separate hosted tracker the agent has no direct access to.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the
CATALOG one-liner, the repo's own description, and the CATALOG "Overlaps with" cell. That
is sufficient to check whether a named incumbent covers the same job, not to assess the
tool's own behaviour. It would not support an ADOPT, and this eval offers none.

## Verdict

**discovery-log — tentative read** — brand-new lead (found in today's discovery pass),
never exercised.

## Triage note

The P3 backlog band carries this lead with zero overlap pressure — nothing in CATALOG.md
yet cites `clara` in an "Overlaps with" cell, so there is no named incumbent to weigh a
redundancy SKIP against. `vibe-kanban`/`tasktrooper`/`kanzo` are adjacent (agent task
boards), but none of them stores the board as Markdown-in-repo with MCP access for
agents, which is `clara`'s actual differentiator. Left at `discovery-log` for a real
hands-on eval later.

_Triaged 2026-12-01 by the P3 backlog band._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [clara](https://github.com/sherwinvishesh/clara) | tool | Markdown project board in your repo (Apache-2.0) with a CLI and web UI for people, MCP for agents | Coordinating a team of coding agents and humans against a task board means a hosted service or ad hoc files, not a git-native board both can use | vibe-kanban, tasktrooper, kanzo |
