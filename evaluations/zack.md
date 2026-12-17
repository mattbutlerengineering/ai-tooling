# Evaluation: zack

**Repo:** [duozokker/zack](https://github.com/duozokker/zack)
**Stars:** 77 | **Last updated:** 2026-12 (pushed) | **License:** MIT
**Last verified:** 2026-12-17
**Last triaged:** 2026-12-17  <!-- triaged: bulk -->
**Dev loop stage:** Implement
**Layer:** Tooling

---

## What it does

Self-hosted task board, wiki and time tracker for a small team and its AI agents. Agents connect over MCP, CLI or HTTP so a fresh chat can pick up a task by number. TypeScript/Rust monorepo.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: a README skim of the repo page plus repo metadata. It supports a lead entry, not a verdict.

## Verdict

**discovery-log — tentative read** — notes above, not a recommendation. Compare with vibe-kanban for agent task boards.

## Triage note

Left at `discovery-log` on the daily discovery pass 2026-12-17: new lead, no incumbent claim made.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [zack](https://github.com/duozokker/zack) | tool | Self-hosted task board, wiki and time tracker that AI agents read and write via MCP/CLI | Agents lose task context between chats; need a shared board a fresh session can pick up by task number | vibe-kanban, claude-squad |
