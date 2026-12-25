# Evaluation: PCP (Pirate Context Protocol)

**Repo:** [thom-heinrich/piratecontextprotocol](https://github.com/thom-heinrich/piratecontextprotocol)
**Stars:** 789 | **Last updated:** 2026-12-24 (pushed) | **License:** MIT
**Last verified:** 2026-12-24
**Last triaged:** 2026-12-24  <!-- triaged: bulk -->
**Dev loop stage:** Implement
**Layer:** Infrastructure

---

## What it does

PCP ("Pirate Context Protocol") is a capability-URL protocol for connecting an LLM to
tools and data it does not already have a plugin or SDK for. Instead of MCP's
stdio/SSE transport and client-side SDK, a PCP server exposes a capability as a plain
URL; an agent reaches it the same way almost any agent can already open a link — over
GET. The project's own README calls this choice "evil" (a GET normally should not have
side effects), trading that REST convention for zero-install reach: no plugin, no SDK,
no per-vendor approval step.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only — the
GitHub description, README framing, and repo metadata. The write-over-GET design is a
real security tradeoff (GET requests are expected to be idempotent and side-effect-free
by HTTP convention, cacheable by intermediaries, and logged in more places than POST
bodies) that a hands-on security review would need to weigh before any adoption
decision; nothing here tests for CSRF-style risk or request logging/caching exposure in
practice.

## What worked

- N/A — not run hands-on.

## What didn't work or surprised us

- The protocol's own framing — "we know it's evil" — flags its central security
  tradeoff better than most projects disclose it, which is worth taking at face value
  rather than dismissing as a joke.

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | neutral | Not exercised; no behavior measured |
| Speed | neutral | Not exercised |
| Maintainability | neutral | Not exercised |
| Safety | - | Writes over GET by design — a real tradeoff worth a hands-on security read before adoption |
| Cost Efficiency | neutral | Not exercised |
| Verifiability | neutral | Not exercised |

## Triage note

Left at `discovery-log` (P3 backlog) — newly catalogued today. It does not overlap a
STACK pick (it is a different layer than `context7`'s docs-lookup job, and the closest
catalogued peers — `junctio`, `skgate`, `runelay` — are MCP gateways, not this
protocol's rivals), is not archived, and is not a vendored skill/plugin under a
disqualifying license (MIT). Not examined further in this pass; a real evaluation would
need to weigh the write-over-GET security tradeoff before any stronger verdict.

_Triaged 2026-12-24 by the P3 backlog band._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [PCP (Pirate Context Protocol)](https://github.com/thom-heinrich/piratecontextprotocol) | tool | Capability-URL protocol (MIT, Python, self-hosted) connecting any LLM to tools and data over a plain GET link, no MCP SDK, plugin, or vendor approval | MCP needs an SDK, plugin, and per-vendor approval on each client; want a zero-install way for any agent to reach a capability through a link it can already open | context7, junctio, skgate, Model Context Protocol (ext.) |
