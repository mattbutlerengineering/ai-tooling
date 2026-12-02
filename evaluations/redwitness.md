# Evaluation: redwitness

**Repo:** [capture0x/redwitness](https://github.com/capture0x/redwitness)
**Stars:** 81 | **Last updated:** 2026-11-30 (pushed) | **License:** AGPL-3.0
**Last verified:** 2026-12-02
**Last triaged:** 2026-12-02  <!-- triaged: bulk -->
**Dev loop stage:** Review
**Layer:** Infrastructure (hosted pentesting platform)

---

## What it does

An AI penetration-testing platform that probes LLM apps, RAG pipelines, and
agents for prompt injection, jailbreaks, data leaks, and poisoned MCP tools —
using signed scopes and replay-verified evidence to produce client-ready
reports.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only:
the repo's own description and the CATALOG "Overlaps with" cell. That is
sufficient to check whether a named incumbent already covers the same job, not
to assess the tool's own behavior. It would not support an ADOPT, and this eval
offers none.

## Verdict

**discovery-log — tentative read** — brand-new lead (found in today's discovery
pass), never exercised.

## Triage note

The P3 backlog band carries this lead with zero overlap pressure. `agent-scan`,
`ghostsecurity/skills`, and `vibe-shield` are cited as peers, but they are
local/vendor static scanners and skill packs rather than a dedicated,
scope-signed pentest *platform* producing client-deliverable reports — a
different shape of tool worth a real look rather than a bulk SKIP. The
AGPL-3.0 license is noted but does not disqualify this lead mechanically:
P4 mechanical-skip applies only to *vendored* Types (skill/plugin text copied
into a consuming repo), and this is a platform/tool a user runs rather than
vendors, so copyleft here imposes nothing on this catalog's own license
posture. Left at `discovery-log` for a real hands-on eval later.

_Triaged 2026-12-02 by the P3 backlog band._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [redwitness](https://github.com/capture0x/redwitness) | platform | AI penetration-testing platform (AGPL-3.0) finding prompt injection, jailbreaks, data leaks, and poisoned MCP tools in LLM apps and agents, with signed-scope replay evidence | LLM apps, RAG pipelines, and agents ship with no dedicated pentest workflow for prompt injection or poisoned MCP tools, and findings need replayable proof | agent-scan, ghostsecurity/skills, vibe-shield |
