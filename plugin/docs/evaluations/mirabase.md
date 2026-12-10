# Evaluation: mirabase

**Repo:** [mirabase/mirabase](https://github.com/mirabase/mirabase)
**Stars:** 81 | **Last updated:** n/a (not checked via API; this session's GitHub access is repo-scoped) | **License:** Apache-2.0
**Last verified:** 2026-12-10
**Last triaged:** 2026-12-10  <!-- triaged: bulk -->
**Dev loop stage:** Memory & Context
**Layer:** Tooling

---

## What it does

An open-source engine giving AI agents versioned file storage, a searchable
knowledge base, and long-term memory that cites its sources — a shared store where
both people and agents drop files in and each agent gets precise, scoped context
back out.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only:
the repo's own README (fetched over the web, since this session's GitHub API access
is scoped to this repository and does not extend to arbitrary repos) plus the
CATALOG "Overlaps with" cell. That is sufficient to place the lead against its
closest catalog peers, not to support any verdict, and none is offered here.

## Triage note

Cites `claude-mem` in its "Overlaps with" cell, which bands this P2 challenger — but
`claude-mem` (the STACK incumbent) is per-developer session memory: semantic search
and knowledge-graph recall across *one agent's* own sessions. `mirabase`'s pitch is a
*shared*, versioned file/knowledge store that people and multiple agents drop
material into together, with citation-sourced recall — a team knowledge base, not a
single agent's private memory. That is a meaningfully different scope (shared,
multi-agent/multi-person store vs. single-session recall), so a redundancy SKIP would
be mechanical rather than a real judgement. Left at `discovery-log` — a first-time
hands-on comparison against `claude-mem`/`capsa`/`OMEGA` on actual day-to-day use
would need a real eval, not a mechanical SKIP.

_Triaged 2026-12-10 by the daily discovery-and-triage routine (bulk, eliminate-only).
Left, not SKIPped._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [mirabase](https://github.com/mirabase/mirabase) | MCP server | Shared file and memory store (Apache-2.0) where people and AI agents drop files in and each agent gets precise context back out | Agents and teammates sharing files and knowledge have no common place to put them that also gives each agent precise, scoped context | capsa, claude-mem, OMEGA |
