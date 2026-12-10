# Evaluation: agent-plugins

**Repo:** [mortitech/agent-plugins](https://github.com/mortitech/agent-plugins)
**Stars:** 22 | **Last updated:** n/a (not checked via API; this session's GitHub access is repo-scoped) | **License:** MIT
**Last verified:** 2026-12-10
**Last triaged:** 2026-12-10  <!-- triaged: bulk -->
**Dev loop stage:** Outer Loop
**Layer:** Tooling

---

## What it does

A plugin catalog for AI coding agents; its first plugin, "cockpit", gives Claude Code a
live view of the prompt cache, context window, plan usage, and the agents it runs
(Codex included).

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the
repo's own README (fetched over the web, since this session's GitHub API access is
scoped to this repository and does not extend to arbitrary repos) plus the CATALOG
"Overlaps with" cell. That is sufficient to place the lead against its closest catalog
peers, not to support any verdict, and none is offered here.

## Triage note

Cites `ccusage` in its "Overlaps with" cell, which bands this P2 challenger — but
`ccusage` (the STACK incumbent) is a retrospective tool: it parses local session logs
into daily/monthly/session/model cost reports after the fact. `agent-plugins`' cockpit
is a *live* operational dashboard — cache state, context window, plan usage, and
spawned-subagent activity as it happens, across Claude Code and Codex. Those are
different jobs (point-in-time cost accounting vs. live multi-agent monitoring), not two
tools competing for the same slot, so a redundancy SKIP would be mechanical rather than
a real judgement. Left at `discovery-log` — a first-time hands-on eval of the cockpit
view, not a mechanical SKIP, is what would settle whether it earns a spot alongside (or
instead of) `ccusage`/`peek`/`claude-code-agent-monitor`.

_Triaged 2026-12-10 by the daily discovery-and-triage routine (bulk, eliminate-only).
Left, not SKIPped._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [agent-plugins](https://github.com/mortitech/agent-plugins) | plugin | Cockpit plugin for Claude Code (MIT) — a live view of the prompt cache, context, plan usage, and every agent Claude runs (Codex included) | Running Claude Code and its subagents gives no at-a-glance live view of cache state, context, plan usage, or spawned-agent activity | ccusage, peek, claude-code-agent-monitor |
