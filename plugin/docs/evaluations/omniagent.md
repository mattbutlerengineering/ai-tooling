# Evaluation: OmniAgent

**Repo:** [longevitywxz/OmniAgent](https://github.com/longevitywxz/OmniAgent)
**Stars:** 51 | **Last updated:** 2026-12-14 (pushed) | **License:** Apache-2.0
**Last verified:** 2026-12-16
**Last triaged:** 2026-12-16  <!-- triaged: bulk -->
**Dev loop stage:** Review
**Layer:** Tooling

---

## What it does

A local-first, deterministic, model-independent evidence verifier for AI agents — checks an agent's claims, citations, and final reports against the original source data instead of taking the agent's summary on faith.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the
repo's description and search metadata (GitHub search API). Sufficient to place it
against catalogued citation/claim-verification peers, not to confirm its behaviour.

## Verdict

**discovery-log — tentative read** — not exercised; overlaps catalogued review-time citation checkers (BriefCheck, kerpeten) and multi-agent review (code-review), differentiator is general claim/citation grounding against source data rather than diff-specific review.

_Triaged 2026-12-16 by the daily discovery pass. Left at `discovery-log`: it overlaps `code-review`, a STACK pick, but its actual job — grounding an agent's claims/citations against original data, not reviewing a diff — is different enough that a redundancy SKIP would be the wrong call; it needs a hands-on eval before any verdict._
