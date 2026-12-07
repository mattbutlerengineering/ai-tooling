# Evaluation: codant

**Repo:** [devnomad-byte/codant](https://github.com/devnomad-byte/codant)
**Stars:** 15 | **Last updated:** 2026-12-06 (pushed) | **License:** Apache-2.0
**Last verified:** 2026-12-07
**Last triaged:** 2026-12-07  <!-- triaged: bulk -->
**Dev loop stage:** Implement
**Layer:** Tooling

---

## What it does

A terminal coding harness where a swarm of AI agents coordinates tasks through a
shared bus.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only:
repo metadata plus the CATALOG "Overlaps with" cell. That is sufficient to check
it against the STACK incumbent it cites, not to support an ADOPT.

## Triage note

P2 challenger — cites STACK pick `claude-squad` in "Overlaps with". Left at
`discovery-log` rather than SKIPped: `claude-squad` is a session manager for
several separate terminal-agent *processes* running in parallel (TUI-driven,
human-visible), while `codant`'s pitch is a shared message bus the agents
themselves coordinate through — a different coordination mechanism, not a clear
duplicate. It is also one day old at 15 stars, too early to call dominated
either way. Left for a real hands-on eval rather than a mechanical SKIP.

_Triaged 2026-12-07 by the P2 challenger band._
