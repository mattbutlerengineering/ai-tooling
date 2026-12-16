# Evaluation: xq

**Repo:** [freddi-kit/xq](https://github.com/freddi-kit/xq)
**Stars:** 74 | **Last updated:** 2026-12-15 (pushed) | **License:** MIT
**Last verified:** 2026-12-16
**Last triaged:** 2026-12-16  <!-- triaged: bulk -->
**Dev loop stage:** Implement
**Layer:** Tooling

---

## What it does

A build queue and simulator lender for one Mac shared across projects, terminals, and coding agents — arbitrates contention over xcodebuild and iOS Simulators, exposed over MCP.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the
repo's description and search metadata (GitHub search API). Sufficient to place it
against catalogued shared-Mac dev-resource peers, not to confirm its behaviour.

## Verdict

**discovery-log — tentative read** — not exercised; overlaps catalogued shared-machine dev-resource tools (poo, kovra, sandbox-mcp), differentiator is specifically arbitrating Xcode build/simulator contention rather than disk space or port conflicts.

_Triaged 2026-12-16 by the daily discovery pass. Left at `discovery-log`: its closest peers are themselves un-adopted leads, not a STACK incumbent, so there is no redundancy call to make — it needs a hands-on eval before any verdict._
