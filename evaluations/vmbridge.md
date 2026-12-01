# Evaluation: vmbridge

**Repo:** [vkpdeveloper/vmbridge](https://github.com/vkpdeveloper/vmbridge)
**Stars:** 62 | **Last updated:** 2026-11-30 (pushed) | **License:** MIT
**Last verified:** 2026-12-01
**Last triaged:** 2026-12-01  <!-- triaged: bulk -->
**Dev loop stage:** Implement (per-project cloud VM provisioning)
**Layer:** Infrastructure

---

## What it does

Self-hosted cloud VMs for T3 Code agents: one VM per project, asleep when idle and woken
on your next message, so a project's agent gets a dedicated machine without paying for
idle compute or hand-managing sleep/wake.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the
CATALOG one-liner, the repo's own description, and the CATALOG "Overlaps with" cell. That
is sufficient to check whether a named incumbent covers the same job, not to assess the
tool's own behaviour. It would not support an ADOPT, and this eval offers none.

## Verdict

**discovery-log — tentative read** — tentative read, never exercised.

## Triage note

The P3 backlog band carries this lead with zero overlap pressure — none of its cited
peers (`t3code`, `agentbox`, `HolyClaude`) is a STACK pick, so there is no incumbent to
SKIP this as redundant against. `t3code` is a remote control surface for driving
existing sessions, not a VM provisioner; the sleep/wake-per-project VM lifecycle is this
tool's own distinct job. Left at `discovery-log` for a real hands-on eval later.

_Triaged 2026-12-01 by the P3 backlog band._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [vmbridge](https://github.com/vkpdeveloper/vmbridge) | tool | Self-hosted cloud VMs (MIT) for T3 Code agents — one VM per project, asleep when idle, awake on your next message | Running a coding agent on a dedicated VM per project means paying for idle compute or hand-managing wake/sleep | t3code, agentbox, HolyClaude |
