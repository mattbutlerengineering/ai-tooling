# Evaluation: cruise

**Repo:** [SynderAccounting/cruise](https://github.com/SynderAccounting/cruise)
**Stars:** 17 | **Last updated:** 2026-11-30 (pushed) | **License:** MIT
**Last verified:** 2026-12-01
**Last triaged:** 2026-12-01  <!-- triaged: bulk -->
**Dev loop stage:** Implement (ticket-to-PR delegation)
**Layer:** Tooling

---

## What it does

AI agents take a task from a ticket through to a reviewed pull request, one phase at a
time, with the team approving each phase before the agent moves to the next — a gated
middle ground between a fully autonomous ticket-to-PR agent and manual delegation.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the
CATALOG one-liner, the repo's own description, and the CATALOG "Overlaps with" cell. That
is sufficient to check whether a named incumbent covers the same job, not to assess the
tool's own behaviour. It would not support an ADOPT, and this eval offers none.

## Verdict

**discovery-log — tentative read** — brand-new lead (found in today's discovery pass),
never exercised.

## Triage note

The P3 backlog band carries this lead with zero overlap pressure — none of its cited
peers (`no_human`, `ai-sdlc-factory`, `vibe-kanban`) is a STACK pick, so there is no
incumbent to SKIP this as redundant against. `no_human` is explicitly *autonomous*
(plans, runs an adversarial review, and ships without a human gate per phase); `cruise`'s
stated design is the opposite — a human approves every phase — which is a real behavioral
difference, not a cosmetic one. Left at `discovery-log` for a real hands-on eval later.

_Triaged 2026-12-01 by the P3 backlog band._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [cruise](https://github.com/SynderAccounting/cruise) | tool | Takes a task from ticket to reviewed pull request, one phase at a time (MIT), with team approval gating every phase | An autonomous ticket-to-PR agent either runs unattended end to end or needs a human babysitting every step; want a gated, phase-by-phase middle ground | no_human, ai-sdlc-factory, vibe-kanban |
