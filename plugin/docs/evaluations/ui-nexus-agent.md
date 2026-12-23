# Evaluation: Ui_Nexus_Agent

**Repo:** [khangvicky/Ui_Nexus_Agent](https://github.com/khangvicky/Ui_Nexus_Agent)
**Stars:** 63 | **Last updated:** 2026-12-19 (pushed) | **License:** MIT
**Last verified:** 2026-12-19
**Last triaged:** 2026-12-19  <!-- triaged: bulk -->
**Dev loop stage:** Implement
**Layer:** Infrastructure

---

## What it does

A Windows tool letting AI coding chats on one machine (Claude Code, Codex, Antigravity,
custom UIs) message each other by chat title, so one agent can send another a message or
question without the human copying text between windows. A Node.js installer sets up an
MCP server, per-app delivery hooks, and a skill link; agents get five tools (send, reply,
inbox, find, history). Delivery depends on each app's own hook/queue mechanism, so app
updates can break it.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: repo
metadata and a README read. Sufficient to place it against catalogued peers, not to
confirm cross-app delivery works as described.

## Triage note

Overlaps `agent-link`/`reason-network` (cross-session agent messaging) and `CallBoard`
(shared coordination surface) — pressure 1 in `next-evals.py`'s scoring — but those peers
coordinate across machines/teammates or around a task board, while this is single-machine,
per-chat-window messaging via native app hooks, a different mechanism. No STACK incumbent
cited by name, no disqualifying license. Left at `discovery-log` for a real hands-on eval.

_Triaged 2026-12-19 by the P3 backlog band._
