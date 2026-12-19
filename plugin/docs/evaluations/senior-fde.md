# Evaluation: senior-fde

**Repo:** [Harrypatria/senior-fde](https://github.com/Harrypatria/senior-fde)
**Stars:** 67 | **Last updated:** 2026-12-19 (pushed) | **License:** MIT
**Last verified:** 2026-12-19
**Last triaged:** 2026-12-19  <!-- triaged: bulk -->
**Dev loop stage:** Plan
**Layer:** Tooling

---

## What it does

11 modular Agent Skills enforcing a spec-first deployment method: no file inside `mvp/`
exists until a specification (discovery, requirements, technical blueprint, UML diagrams,
wave plan) passes a deterministic validation gate. A separate verification step runs the
live app and writes a report from real HTTP responses. Installs via `npx senior-fde` into
Claude Code, Codex CLI, Gemini CLI, Cursor, and GitHub Copilot. The showcased use cases are
industrial/retail (predictive maintenance, supply allocation, ERP write-backs), but the
method itself is general-purpose.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: repo
metadata and a README read. Sufficient to place it against catalogued peers, not to
confirm the validation gate works as described.

## Triage note

Overlaps `spec-kit`/`BMAD-METHOD` (spec-driven ceremony before code) and `project-blueprint`
(docs-before-code gate), but is differentiated by its deterministic pre-scaffold gate and
post-build live-verification step rather than document generation alone. No STACK incumbent
cited, no disqualifying license. Left at `discovery-log` for a real hands-on eval.

_Triaged 2026-12-19 by the P3 backlog band._
