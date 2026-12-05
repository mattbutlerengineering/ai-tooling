# Evaluation: gemlatch

**Repo:** [DicSeek/gemlatch](https://github.com/DicSeek/gemlatch)
**Stars:** 58 | **Last updated:** 2026-12-05 (pushed) | **License:** MIT
**Last verified:** 2026-12-05
**Last triaged:** 2026-12-05  <!-- triaged: bulk -->
**Dev loop stage:** Implement
**Layer:** Tooling

---

## What it does

Turns Gemini Web into a local coding agent or a zero-token-wait subagent for Claude Code,
Cursor, and Antigravity — a single Rust binary speaking 100% official MCP, with sandboxed
patch-and-rollback and no browser plugin.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: it rests
on the repo's own description, license, and star count, caught the week it was created. It
is sufficient for a first-pass catalog placement, not for a behavioral verdict.

## Triage note

Nothing structural bands this lead — no catalogued STACK pick is cited in its own overlaps,
it is not archived, and it is not vendored under a disqualifying license. Bridging a free
Gemini Web session into a coding agent's subagent pool is distinct enough from the existing
cross-model cooperation tools (claude-codex-coop, duo) to deserve a real hands-on look. Left
at `discovery-log`; stamped as examined today.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [gemlatch](https://github.com/DicSeek/gemlatch) | tool | Turns Gemini Web into a local coding agent or zero-wait subagent for Claude Code, Cursor, and Antigravity (MIT) | Using a free Gemini Web session alongside a paid coding agent means manual copy-paste instead of a sandboxed, scriptable subagent | claude-codex-coop, duo, orca |
