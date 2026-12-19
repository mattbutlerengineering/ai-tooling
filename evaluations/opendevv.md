# Evaluation: OpenDevv

**Repo:** [AutonomOps/OpenDevv](https://github.com/AutonomOps/OpenDevv)
**Stars:** 81 | **Last updated:** 2026-12-18 (pushed) | **License:** NOASSERTION (PolyForm Noncommercial 1.0.0 per repo's own LICENSE file)
**Last verified:** 2026-12-19
**Last triaged:** 2026-12-19  <!-- triaged: bulk -->
**Dev loop stage:** Implement
**Layer:** Tooling

---

## What it does

A source-available AI software-engineering workspace (Chrome or Electron) combining a
bring-your-own-model coding agent, a searchable code graph, and PR review, with an
offline-capable local-model path. The project states it is licensed under the PolyForm
Noncommercial License 1.0.0 and is explicitly "source-available rather than OSI-approved
open source" — commercial use beyond the license's permissions needs a separate
commercial license.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: repo
metadata and a README read. That is sufficient for a SKIP that turns on the repository's
own declared license, not on the tool's behavior.

## Verdict

**SKIP** — PolyForm Noncommercial 1.0.0, not a permissive MIT-like OSS license (this
routine's license bar requires one). GitHub's licensee reports NOASSERTION because the
license isn't a standard OSI grant, not because none exists — but a noncommercial-only
grant still fails the bar. The job itself is already covered by catalogued, permissively-
licensed peers (`OpenHands` — Apache-2.0 AI dev platform; `cline`/`aider` — Apache-2.0
editor/terminal coding agents), none of which carries this restriction.

_Triaged 2026-12-19 by the daily discovery pass (license bar)._
