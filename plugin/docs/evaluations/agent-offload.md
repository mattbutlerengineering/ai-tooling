# Evaluation: agent-offload

**Repo:** [JazzuLu/agent-offload](https://github.com/JazzuLu/agent-offload)
**Stars:** 87 | **Last updated:** 2026-12-14 (pushed) | **License:** MIT
**Last verified:** 2026-12-15
**Last triaged:** 2026-12-15  <!-- triaged: bulk -->
**Dev loop stage:** Implement
**Layer:** Tooling

---

## What it does

An MCP server and CLI (stdlib Python, optional TypeScript guard) that keeps one flagship model as the "Brain" with an unbroken KV cache and offloads heavy reads, reviews and scoped edits to cheaper local agent CLIs behind code-enforced guardrails.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the repo's
README (read via WebFetch) and search metadata. Sufficient to place it against catalogued
peers, not to confirm its behaviour.

## Verdict

**discovery-log — tentative read** — not exercised; the cost claim is untested and it is a few days old.

## Triage note

New 2026-12-15 (created within the last week). Left at `discovery-log`: no clear redundant incumbent and no disqualifying license/archival signal; it needs a hands-on eval before any verdict.
