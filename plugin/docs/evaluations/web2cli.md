# Evaluation: web2cli

**Repo:** [warmsum/web2cli](https://github.com/warmsum/web2cli)
**Stars:** 23 | **Last updated:** 2026-12-10 (pushed) | **License:** MIT
**Last verified:** 2026-12-12
**Last triaged:** 2026-12-12  <!-- triaged: bulk -->
**Dev loop stage:** Verify
**Layer:** Tooling

---

## What it does

Records a website's workflow once and compiles it into a local CLI and MCP server that
runs with zero runtime LLM tokens — the agent (or LLM) is only in the loop during the
one-time recording, not on every subsequent run.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the
CATALOG one-liner, the repo's own description, and the CATALOG "Overlaps with" cell —
sufficient to check whether a named incumbent covers the same job, not to assess the
tool's own behaviour. It would not support an ADOPT, and this eval offers none.

## Verdict

**discovery-log — tentative read** — brand-new lead (found in today's discovery pass),
never exercised.

## Triage note

`triage.py`'s P2 band flags this against `playwright` (STACK, ADOPT/RUN) on the
"browser automation" overlap token. `playwright` drives a live browser from the agent
on every run; this lead's whole pitch is the opposite — record once, then compile away
the live browser/LLM dependency entirely so repeat runs cost zero runtime tokens. That
is a materially different mechanism for a related but distinct job (one-shot live
automation vs. a compiled, token-free replay), not a straight competitor to
`playwright`, so SKIPping it as redundant would not be a defensible, evidence-backed
call. Left at `discovery-log` for a real hands-on eval later.

_Triaged 2026-12-12 by the P2 challenger band._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [web2cli](https://github.com/warmsum/web2cli) | tool | Records a website's workflow once and compiles it into a local CLI and MCP server (MIT) that runs with zero runtime LLM tokens | Browser-automation agents re-plan and re-spend tokens on the same website task every run, with no way to compile a recorded flow into a reusable tool | playwright, browser-use, jev-browser |
