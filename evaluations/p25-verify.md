# Evaluation: P25 Verify

**Repo:** [Apeiron01/p25-verify](https://github.com/Apeiron01/p25-verify)
**Stars:** 10 | **Last updated:** 2026-12-12 (pushed) | **License:** Apache-2.0
**Last verified:** 2026-12-14
**Last triaged:** 2026-12-14  <!-- triaged: bulk -->
**Dev loop stage:** Review
**Layer:** Tooling

---

## What it does

A GitHub Action and Claude Code plugin that verifies a coding agent's change independently of
the agent's own test run: it re-runs the base branch's frozen tests against the new code in a
separate copy (reading the test command from `.p25/verify.json` on the base branch, so the
change under review cannot alter what runs) and separately checks the diff for edits that weaken
the checks themselves (deleted, skipped, or loosened tests).

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the CATALOG
"Overlaps with" cell and the repo's own README/action.yml description. That is sufficient to place
the tool and compare it with catalogued peers, not to confirm it behaves as described.

## Triage note

New today (P3 backlog). A small (★10), freshly-created tool, but the mechanism — frozen base-branch
tests run outside the agent's own sandbox, plus a separate integrity check on the diff — is a
distinct take on a problem this catalog already tracks several tools against (`code-quality`,
`gap-trap`, `agent-delivery-gates`). Too early and too thin an evidence base for a redundancy call;
left at `discovery-log` for a real hands-on eval rather than a mechanical SKIP.
