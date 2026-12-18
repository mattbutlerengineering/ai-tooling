# Evaluation: future-agi-omega

**Repo:** [future-agi/omega](https://github.com/future-agi/omega)
**Stars:** 1,962 | **Last updated:** 2026-12-18 (pushed) | **License:** Apache-2.0
**Last verified:** 2026-12-18
**Last triaged:** 2026-12-18  <!-- triaged: bulk -->
**Dev loop stage:** Implement
**Layer:** Tooling

---

## What it does

A TypeScript framework from Future AGI for long-running, proactive agent teams that plan, act on schedules and events, and persist across crashes. Installs via `npm i -g @future-agi/omega` (also Homebrew, Docker, source build; Python client `omega-client`). Ships an interactive terminal chat and coding-agent tutorials, and can attach its docs to Claude Code as an MCP server. A general agent framework rather than a coding assistant.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the
repo's description, license and star metadata from the GitHub search API and a README
read. Sufficient to place it against catalogued peers, not to confirm any claim it makes.

## Verdict

**discovery-log — tentative read** — not exercised; overlaps `crewAI`/`autogen`, general agent-team frameworks, none a STACK pick; relevance to our dev workflow is the build-your-own-agents side WORKFLOW.md excludes unless it clears the bar.

_Triaged 2026-12-18 by the daily discovery pass. Left at `discovery-log`: no disqualifying
license or archival signal, and no redundancy case strong enough to SKIP without a run._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [future-agi-omega](https://github.com/future-agi/omega) | framework | Open-source TypeScript framework (Apache-2.0) for long-running, scheduled, crash-persistent agent teams, with coding-agent tutorials and a Claude Code MCP docs hook | Building agent teams that run proactively and survive crashes needs bespoke scheduling and persistence; want one framework that provides both | crewAI, autogen, Archon |
