# Evaluation: gemini-local-master-hub

**Repo:** [441777523/gemini-local-master-hub](https://github.com/441777523/gemini-local-master-hub)
**Stars:** 111 | **Last updated:** 2026-12-11 (pushed) | **License:** AGPL-3.0
**Last verified:** 2026-12-11
**Last triaged:** 2026-12-11  <!-- triaged: bulk -->
**Dev loop stage:** MCP Servers
**Layer:** Infrastructure

---

## What it does

A cross-platform MCP hub (48 tools) bundling tunneling, secret rotation, OAuth 2.1, a loopback
admin UI, and multi-agent dispatch for exposing local dev work to cloud agents.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the repo's own
description plus license metadata. AGPL-3.0 is a real concern for a *vendored* artifact (a skill
or plugin whose text is copied into the consuming repo), but this is Type `MCP server` — you run
it as a separate process rather than copying its text in, so the P4 mechanical-skip license bar
in `triage.py`/`CLAUDE.md` deliberately does not apply here. That is sufficient to say this lead
isn't a license-mechanical SKIP; it would not be sufficient to support an ADOPT, and this eval
offers none.

## Triage note

Overlaps cell names `GemBridge` (also catalogued, narrower in scope — bridges cloud chat clients
to a local repo) and `mcp-context-forge`, neither a STACK pick, so no P2 redundancy claim
applies either. 48 bundled tools is broader scope than this catalog's other local-exposure MCP
hubs; worth a real eval later given the AGPL license and the breadth of what it wires together
(tunneling + secrets + OAuth + dispatch in one process is also a larger attack surface than most
peers). Left at `discovery-log`.

## Verdict

**discovery-log — tentative read** — notes above, not a recommendation.

_Triaged 2026-12-11 by the P3 backlog band._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [gemini-local-master-hub](https://github.com/441777523/gemini-local-master-hub) | MCP server | ⚠️ AGPL-3.0 — cross-platform MCP hub (48 tools) bundling tunneling, secret rotation, OAuth 2.1, a loopback admin UI, and multi-agent dispatch | Exposing local dev work to cloud agents safely usually means wiring tunnels, secrets, and auth by hand across several separate tools | GemBridge, mcp-context-forge, junctio |
