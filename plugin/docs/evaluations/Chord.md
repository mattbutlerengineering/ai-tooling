# Evaluation: Chord

**Repo:** [Pistifeju/Chord](https://github.com/Pistifeju/Chord)
**Stars:** 28 | **Last updated:** 2026-11-28 (pushed) | **License:** MIT
**Last verified:** 2026-11-29
**Last triaged:** 2026-11-29  <!-- triaged: bulk -->
**Dev loop stage:** Implement
**Layer:** Tooling

---

## What it does

Runs coding agents side by side in separate git worktrees with the iOS Simulator in the same
window (iOS/macOS).

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: repo metadata
plus the CATALOG "Overlaps with" cell. That is sufficient for a redundancy judgement, not for the
tool's behaviour. It would not support an ADOPT, and this eval offers none.

## Triage note

Cites `claude-squad` (a STACK pick) in "Overlaps with," banding this P2 challenger. Left at
`discovery-log` rather than SKIPped: claude-squad is a lean TUI session manager with no Simulator
view, and `worktrunk`/`omux` don't show a live Simulator alongside worktrees either. The
iOS-Simulator-in-the-same-window angle is a narrow but real differentiator for iOS/macOS
developers specifically, not covered by the cited incumbent.

_Triaged 2026-11-29 by the P2 challenger band (one of the oldest-untriaged leads in that band)._
