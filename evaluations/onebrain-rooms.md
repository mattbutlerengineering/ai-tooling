# Evaluation: onebrain-rooms

**Repo:** [0xTaoZ/onebrain-rooms](https://github.com/0xTaoZ/onebrain-rooms)
**Stars:** 41 | **Last updated:** 2026-11-30 (pushed) | **License:** Apache-2.0
**Last verified:** 2026-12-02
**Last triaged:** 2026-12-02  <!-- triaged: bulk -->
**Dev loop stage:** Memory & Context
**Layer:** Infrastructure

---

## What it does

OneBrain Rooms: one memory for all of a developer's coding agents. Claude Code,
Codex, and Gemini sit in one Mac "group chat" sharing a single git-tracked
Markdown memory file; each agent reads only what's new since its last turn,
with a claimed up to 81% fewer tokens burned on long threads.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only:
the repo's own description and the CATALOG "Overlaps with" cell. That is
sufficient to check whether a named incumbent already covers the same job, not
to assess the tool's own behavior or the 81% claim. It would not support an
ADOPT, and this eval offers none.

## Verdict

**discovery-log — tentative read** — brand-new lead (found in today's discovery
pass), never exercised.

## Triage note

The P2 challenger band cites `claude-reflect` as the STACK incumbent this lead
overlaps. The two solve different problems: claude-reflect captures corrections
and preferences from one agent's sessions and syncs them into `CLAUDE.md` (a
learning/preference loop for a single tool), while onebrain-rooms is a live,
shared scratch memory read and written by *several different* CLI tools
(Claude Code, Codex, Gemini) in the same Mac session. "Redundant with
claude-reflect" would misstate the job this tool claims to do. Left at
`discovery-log` for a real hands-on eval later, including a check of the 81%
token-savings claim against the measurement-protocols bar.

_Triaged 2026-12-02 by the P2 challenger band._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [onebrain-rooms](https://github.com/0xTaoZ/onebrain-rooms) | tool | One git-tracked Markdown memory (Apache-2.0) shared by Claude Code, Codex, and Gemini in a Mac group chat; each agent reads only what's new | Each coding agent on a machine keeps separate memory, so context learned in one session isn't available to another tool or session | filament, claude-reflect, OMEGA |
