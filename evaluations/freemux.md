# Evaluation: freemux

**Repo:** [adam0307a/freemux](https://github.com/adam0307a/freemux)
**Stars:** 54 | **Last updated:** n/a (not checked via API; this session's GitHub access is repo-scoped) | **License:** MIT
**Last verified:** 2026-12-10
**Last triaged:** 2026-12-10  <!-- triaged: bulk -->
**Dev loop stage:** Implement
**Layer:** Tooling

---

## What it does

A small Rust MCP server, CLI, and TUI that lets you run and coordinate several coding
CLI agents (OpenCode, Kilo, Gemini CLI, Claude, Codex) from one place, so routine work
can be routed to a cheaper agent instead of spending premium-tier credits.

Catalogued here as `agentmux` ([adam0307a/agentmux](https://github.com/adam0307a/agentmux)),
but that slug now redirects on GitHub — the repo was renamed to `freemux`. The
`CATALOG.md`/`COMPARISON.md` rows were repointed to the new name and link in this pass
(this is a link-rot correction, not a verdict change).

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the
repo's own README (fetched over the web, since this session's GitHub API access is
scoped to this repository and does not extend to arbitrary repos) plus the CATALOG
"Overlaps with" cell. That is sufficient to place the lead against its closest catalog
peers, not to support any verdict, and none is offered here.

## Triage note

Cites `claude-squad` in its "Overlaps with" cell, which bands this P2 challenger — but
`claude-squad` (the STACK incumbent) is a TUI for managing *parallel sessions* of one
coding agent on worktrees. `freemux`'s job is *cost-based routing*: sending
simple/medium tasks to a cheaper CLI agent so a premium one isn't spending credits on
them. Session management and cross-agent cost routing are different problems that
happen to both show up as a multi-agent TUI, so a redundancy SKIP would be mechanical
rather than a real judgement. Left at `discovery-log` — a first-time hands-on eval
would want to check whether the routing logic (which tasks go where) is trustworthy
enough to rely on.

_Triaged 2026-12-10 by the daily discovery-and-triage routine (bulk, eliminate-only).
Left, not SKIPped._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [freemux](https://github.com/adam0307a/freemux) | tool | Rust MCP server, CLI, and TUI (MIT) offloading simple/medium tasks from a premium coding agent to OpenCode, Kilo, Gemini CLI, Claude, or Codex — renamed from `agentmux` (GitHub redirects the old slug) | Running every task on a premium-credit coding agent wastes spend when a cheaper agent could do it, with no built-in way to delegate | myco, OpenSwarm, claude-squad |
