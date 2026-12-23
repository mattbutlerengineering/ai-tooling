# Evaluation: zerogrep

**Repo:** [yigitkucuk/zerogrep](https://github.com/yigitkucuk/zerogrep)
**Stars:** 47 | **Last updated:** 2026-12-19 (pushed) | **License:** MIT
**Last verified:** 2026-12-19
**Last triaged:** 2026-12-19  <!-- triaged: bulk -->
**Dev loop stage:** Plan
**Layer:** Infrastructure

---

## What it does

An open-source MCP server billed as "Repo RAM for coding agents." It loads a repository,
its sibling dependencies, and its git history into one large, cached context prefix, so
agents stop re-grepping the same files across many small tool calls. It exposes 16 MCP
tools (fix briefs, blast-radius analysis, PR review, security audits, commit triage, bug
hunts, file localization, whole-repo sweeps) and checks every `file:line` citation against
disk before returning it. The README's benchmark claims (GitHub ReviewBench, Snyk
VulnBench, token/cost deltas on a 23-run A/B) are self-reported, against a locally chosen
judge model, with some subsets as small as n=3.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: repo
metadata, the README's own description of its architecture, and the CATALOG "Overlaps
with" cell. That is sufficient to place it against catalogued peers, not to confirm any of
its self-reported benchmark numbers.

## Triage note

Differentiated from existing context/search peers (`repomix` packs a repo into one file
without a citation-verification step or MCP review tools; `claude-context` and
`cocoindex-code` do semantic vector search rather than a cached full-context prefix) and
cites no STACK incumbent. The benchmark claims are unverified and self-reported against a
locally run judge, which is exactly the kind of claim this repo's measurement protocols
exist to check before any stronger verdict — left at `discovery-log` for a real hands-on
eval rather than disposed mechanically.

_Triaged 2026-12-19 by the P3 backlog band._
