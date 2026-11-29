# Evaluation: agent-desktop-fleet

**Repo:** [CodeGeek04/agent-desktop-fleet](https://github.com/CodeGeek04/agent-desktop-fleet)
**Stars:** 188 | **Last updated:** 2026-11-28 (pushed) | **License:** Apache-2.0
**Last verified:** 2026-11-29
**Last triaged:** 2026-11-29  <!-- triaged: bulk -->
**Dev loop stage:** Cross-cutting / Safety (isolation substrate for running agents; touches Implement)
**Layer:** Infrastructure

---

## What it does

Runs many lightweight sandboxed Linux desktop microVMs for AI agents on your own computer, with
MCP tools and a live console for watching/driving them.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the CATALOG
one-liner and repo metadata. Not sufficient to support an ADOPT, which this eval does not offer.

## Triage note

Newly discovered and catalogued today (daily discovery pass; 188 stars, 2 days old). Cites
`code-on-incus` — a STACK pick — in "Overlaps with," which bands this P2 challenger on the next
`triage.py` run. Left at `discovery-log` rather than SKIPped: code-on-incus gives each agent a
headless Incus/LXD machine with active defense; agent-desktop-fleet instead spins up full
*desktop* microVMs (a GUI surface) with a live console, which reads as a different job — likely
aimed at computer-use-style agents that need a screen, not just a shell. Too early and too thin a
signal to call that distinction defensible as a SKIP; left for a later pass once it has more
track record.
