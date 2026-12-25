# Evaluation: cnp-review

**Repo:** [poshan0126/cnp-review](https://github.com/poshan0126/cnp-review)
**Stars:** 41 | **Last updated:** 2026-12-12 (pushed) | **License:** MIT
**Last verified:** 2026-12-24
**Last triaged:** 2026-12-24  <!-- triaged: bulk -->
**Dev loop stage:** Review
**Layer:** Process

---

## What it does

A set of code-review, bug-hunting, and security-audit skills for coding agents. The
project's own README claims a self-reported 93% known-bug catch rate across 27 real
PRs, against 48% without the skill set installed.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only — the
GitHub description and repo metadata. The 93%-vs-48% figure is the **vendor's own
self-reported claim**, quoted here as such and not verified independently; per this
repo's measurement protocols, a real number would need a disclosed task set and a
with/without run under `measurement-protocols.md`, not a README figure taken at face
value.

## What worked

- N/A — not run hands-on.

## What didn't work or surprised us

- N/A — not run hands-on.

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | + (unverified) | Vendor claims a 93%-vs-48% bug-catch rate; not independently measured |
| Speed | neutral | Not exercised |
| Maintainability | neutral | Not exercised |
| Safety | + (unverified) | Security-audit skills target vulnerability classes, same caveat |
| Cost Efficiency | neutral | Not exercised |
| Verifiability | neutral | Not exercised |

## Triage note

This directly overlaps the already-installed STACK pick `code-review`
(anthropics/claude-plugins-official) and the catalogued `pr-review-toolkit` /
`openqodex` — all four solve the same "catch bugs/security issues an agent-written PR
introduces" problem. Per the P2 challenger band, that is grounds to SKIP as redundant
with the incumbent rather than queue a first-time hands-on eval, **except** that
`cnp-review`'s self-reported figure is specific and large enough (93% vs 48%) that a
false SKIP here would be the more expensive mistake if the claim holds up — an
unattended pass cannot verify or refute a vendor number, only flag it. Left at
`discovery-log` (not SKIPped) so a human or `eval-runner` can decide whether the claim
warrants a head-to-head MEASURED run against the installed `code-review` plugin before
closing the question either way.

_Triaged 2026-12-24 by the P2 challenger band — left open rather than SKIPped; see note above._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [cnp-review](https://github.com/poshan0126/cnp-review) | skill | Code review, bug-hunting, and security-audit skills for coding agents (MIT) — self-reported 93% known-bug catch rate on 27 real PRs vs 48% without it | A generic review pass misses real bugs and security holes in agent-written PRs | code-review, pr-review-toolkit, openqodex |
