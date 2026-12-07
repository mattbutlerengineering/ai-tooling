# Evaluation: Claude-BugHunter-Lite

**Repo:** [AvalancheTurkey/Claude-BugHunter-Lite](https://github.com/AvalancheTurkey/Claude-BugHunter-Lite)
**Stars:** 205 | **Last updated:** 2026-12-04 (pushed) | **License:** NONE
**Last verified:** 2026-12-07
**Last triaged:** 2026-12-07  <!-- triaged: bulk -->
**Dev loop stage:** Review
**Layer:** Tooling

---

## What it does

A community fork of Claude-BugHunter — the Claude Code skill bundle for bug
hunting and red-team work, trimmed to a 25-skill core with offline pattern
packs.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only:
repo metadata plus the CATALOG "Overlaps with" cell. That is sufficient for the
SKIP below, which turns on the license and the vendored Type, not on the tool's
behaviour. It would not support an ADOPT, and this eval offers none.

## Verdict

**SKIP** — no declared license. This is a `skill` bundle: its text is vendored
(copied) into the consuming repo rather than merely run, and GitHub reports no
LICENSE file for this fork. The license bar in this catalog's governance is
"copyleft or missing license ⇒ SKIP"; zero judgement on quality, the missing
license is the reason. `ghostsecurity/skills` and `bug-bounty-triage` are
permissively-licensed catalog peers covering the same bug-hunting/red-team
space without this blocker.

_Triaged 2026-12-07 by the P4 mechanical-skip band._
