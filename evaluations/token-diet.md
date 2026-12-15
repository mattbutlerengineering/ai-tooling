# Evaluation: token-diet

**Repo:** [zekariasasaminew/token-diet](https://github.com/zekariasasaminew/token-diet)
**Stars:** 10 | **Last updated:** 2026-12-08 (pushed) | **License:** MIT
**Last verified:** 2026-12-15
**Last triaged:** 2026-12-15  <!-- triaged: bulk -->
**Dev loop stage:** Implement
**Layer:** Tooling

---

## What it does

Claude Code plugin that cuts token use: handoffs before context gets bloated, a warm prompt cache, cold-cache catches and cheaper subagents.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the repo's
search metadata and description. Sufficient to place it against catalogued
peers, not to confirm its behaviour.

## Verdict

**discovery-log — tentative read** — not exercised; savings claims (if any) need a measured with/without run.

## Triage note

New 2026-12-15 (created within the last month, <20 stars). Left at `discovery-log`: overlaps headroom/context-mode but no clear redundant incumbent; it needs a hands-on eval before any verdict.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [token-diet](https://github.com/zekariasasaminew/token-diet) | plugin | Claude Code plugin (MIT) cutting token use via handoffs before context bloat, warm prompt cache and cheaper subagents | Long sessions burn tokens on bloated context and cold prompt caches | headroom, context-mode, agent-offload |
