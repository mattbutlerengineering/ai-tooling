# Evaluation: SOP.md

**Repo:** [hooosberg/SOP.md](https://github.com/hooosberg/SOP.md)
**Stars:** 77 | **Last updated:** 2026-12-12 (pushed) | **License:** MIT
**Last verified:** 2026-12-12
**Last triaged:** 2026-12-12  <!-- triaged: bulk -->
**Dev loop stage:** Outer Loop
**Layer:** Process

---

## What it does

A plain-text workflow contract and bounded, time-decaying routing specification for
multi-step AI agent operations — a shared, inspectable contract for how routing and
handoffs decay over a long multi-agent run.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the
CATALOG one-liner, the repo's own description, and the CATALOG "Overlaps with" cell —
sufficient to check whether a named incumbent covers the same job, not to assess the
tool's own behaviour. It would not support an ADOPT, and this eval offers none.

## Verdict

**discovery-log — tentative read** — a tentative read, not yet exercised.

## Triage note

`triage.py`'s P2 band flags this against a STACK-resolved incumbent via its CATALOG
"Overlaps with" cell (`agentskills`/`agent-skills`, `12-factor-agents`). This is a
plain-text routing/handoff *specification*, not an installable skill or plugin — a
different kind of artifact from a STACK skill pick, and we could not confirm from the
source alone that either named peer actually specifies the same bounded, time-decaying
routing contract this one claims. SKIPping on an unconfirmed overlap would not be a
defensible, evidence-backed call. Left at `discovery-log` for a real hands-on eval
later, which should resolve the overlap directly.

_Triaged 2026-12-12 by the P2 challenger band._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [SOP.md](https://github.com/hooosberg/SOP.md) | reference | Plain-text workflow contract and bounded, time-decaying routing specification (MIT) for multi-step AI agent operations | Multi-agent workflows coordinate through ad hoc prompts, with no shared, inspectable contract for how routing and handoffs decay over a long run | agentskills, 12-factor-agents |
