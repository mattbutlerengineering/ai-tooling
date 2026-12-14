# Evaluation: Cervello

**Repo:** [hooman96/cervello-cli](https://github.com/hooman96/cervello-cli)
**Stars:** 6 | **Last updated:** 2026-12-08 (pushed) | **License:** Apache-2.0
**Last verified:** 2026-12-14
**Last triaged:** 2026-12-14  <!-- triaged: bulk -->
**Dev loop stage:** Review
**Layer:** Tooling

---

## What it does

A local Rust CLI and Claude Code plugin (`/verify` command, MCP tools, an optional pre-finish
check) that reviews AI-written Git changes before commit or merge. It reports findings with file,
lines, and rationale, and deliberately separates **suspected** defects (a model's claim) from
**verified** defects (one that actually failed in a sandbox run). Runs with the user's own model
key; nothing is sent to a Cervello-run server.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the repo's
README and the CATALOG "Overlaps with" cell. That supports placing the tool and noting how it
differs from its nearest catalogued peer, not confirming its review quality.

## Triage note

New today, and structurally a P2 challenger — its "Overlaps with" cell names `code-review`
(`anthropics/claude-plugins-official`), a STACK pick. Not SKIPped as redundant: `code-review`'s
differentiator is confidence-based multi-agent scoring, while Cervello's is a suspected/verified
split gated on an actual sandbox test run, closer in spirit to `kerpeten`'s adversarial-refutation
model than to `code-review`'s scoring. That is a real mechanism difference, not a rebrand, so a
redundancy SKIP against `code-review` would be the wrong call on the evidence available. Left at
`discovery-log` for a hands-on eval to confirm whether the suspected/verified split holds up in
practice.
