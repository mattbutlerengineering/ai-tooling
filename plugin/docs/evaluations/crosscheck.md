# Evaluation: crosscheck

**Repo:** [zerodeltatrade/crosscheck](https://github.com/zerodeltatrade/crosscheck)
**Stars:** 41 | **Last updated:** 2026-11-19 (pushed) | **License:** MIT
**Last verified:** 2026-11-29
**Last triaged:** 2026-11-29  <!-- triaged: bulk -->
**Dev loop stage:** Review
**Layer:** Tooling

---

## What it does

An AI code review pipeline turning agent-written PRs into merge-ready patches, rather than just
flagging issues for a human to fix.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: repo metadata
plus the CATALOG "Overlaps with" cell. That is sufficient for a redundancy judgement, not for the
tool's behaviour. It would not support an ADOPT, and this eval offers none.

## Triage note

Cites `code-review` and `pr-review-toolkit` (both STACK picks, both shipped in
`anthropics/claude-plugins-official`) in "Overlaps with," banding this P2 challenger. Left at
`discovery-log` rather than SKIPped: both incumbents produce review comments/confidence scores for
a human to act on, while crosscheck claims to go a step further and emit the merge-ready patch
itself — a genuinely different output, closer in spirit to `patchbot`'s scan-then-fix-PR loop than
to either STACK incumbent. Worth a real look rather than a mechanical SKIP.

_Triaged 2026-11-29 by the P2 challenger band (one of the oldest-untriaged leads in that band)._
