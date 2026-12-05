# Evaluation: VibeBar

**Repo:** [NanmiCoder/VibeBar](https://github.com/NanmiCoder/VibeBar)
**Stars:** 31 | **Last updated:** 2026-12-04 (pushed) | **License:** MIT
**Last verified:** 2026-12-05
**Last triaged:** 2026-12-05  <!-- triaged: bulk -->
**Dev loop stage:** Outer Loop
**Layer:** Tooling

---

## What it does

A zero-OAuth desktop tray monitor (Rust + Tauri v2) showing live quotas and incremental
offline token/cache-hit analytics across Antigravity, Codex, Claude Code, Grok, Kimi, and
MiniMax in one place, with signed auto-updates.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: it rests
on the repo's own description, license, and star count, caught one day after the repo was
created. It is sufficient for a first-pass catalog placement and overlap check, not for a
behavioral verdict.

## Triage note

Brand new (created 2026-12-01) and cites `abtop` — already in STACK — in its own "Overlaps
with" cell, landing it in the P2 challenger band. VibeBar's selling point is zero-OAuth,
multi-vendor (including non-Claude tools) coverage from one tray icon, which is a real
differentiator from abtop's single-session TUI focus that nothing here has verified
hands-on. SKIPping it as redundant without that look would be premature. Left at
`discovery-log`; stamped as examined today.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [VibeBar](https://github.com/NanmiCoder/VibeBar) | tool | Zero-OAuth desktop tray monitor for quotas and token/cache analytics across coding agents (MIT) | Checking quota, token usage, and cache-hit rate across Antigravity, Codex, Claude Code, Grok, Kimi, and MiniMax means opening each tool separately | claude-monitor, abtop, agent-hud-open |
