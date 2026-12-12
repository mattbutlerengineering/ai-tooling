# Evaluation: hardfence

**Repo:** [mikaozhao-dot/hardfence](https://github.com/mikaozhao-dot/hardfence)
**Stars:** 24 | **Last updated:** 2026-12-12 (pushed) | **License:** MIT
**Last verified:** 2026-12-12
**Last triaged:** 2026-12-12  <!-- triaged: bulk -->
**Dev loop stage:** Review
**Layer:** Tooling

---

## What it does

Five pure-Python-stdlib skills (token-autopsy, mcp-diet, egress-shield,
atomic-edit-guard, slop-gate) plus a stdio MCP proxy giving Claude Code, Cursor,
Codex, and Antigravity deterministic, zero-token guardrails and MCP schema-token
reduction, with a published 50-server MCP token benchmark.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the
CATALOG one-liner, the repo's own description, and the CATALOG "Overlaps with" cell —
sufficient to check whether a named incumbent covers the same job, not to assess the
tool's own behaviour. It would not support an ADOPT, and this eval offers none.

## Verdict

**discovery-log — tentative read** — a tentative read, not yet exercised.

## Triage note

`triage.py`'s P2 band flags this against `SkillSpector` (STACK, MEASURED) on the
"agent skill safety" overlap token. `SkillSpector` is a pre-install security scanner
that detects vulnerabilities and malicious patterns in downloaded skills; this lead is
a runtime deterministic-guardrail layer plus an MCP token-reduction proxy — a
different mechanism (block-at-runtime + schema-token diet vs. scan-before-install) for
an adjacent but distinct job. The overlap citation does not establish that
`SkillSpector` dominates this lead's actual job, so SKIPping it as redundant would not
be a defensible, evidence-backed call. Left at `discovery-log` for a real hands-on
eval later.

_Triaged 2026-12-12 by the P2 challenger band._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [hardfence](https://github.com/mikaozhao-dot/hardfence) | skill | 5 pure-Python stdlib skills (MIT) plus a stdio MCP proxy giving deterministic, zero-token guardrails to Claude Code, Cursor, Codex, and Antigravity | Agent guardrails usually cost schema tokens on every call or need an LLM judge; want deterministic blocking with no added token overhead | SkillSpector, skill-scanner, agent-scan |
