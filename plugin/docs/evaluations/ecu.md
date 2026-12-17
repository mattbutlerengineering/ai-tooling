# Evaluation: ecu

**Repo:** [mrbusysky/ecu](https://github.com/mrbusysky/ecu)
**Stars:** 26 | **Last updated:** 2026-12-17 (pushed) | **License:** MIT
**Last verified:** 2026-12-17
**Last triaged:** 2026-12-17  <!-- triaged: bulk -->
**Dev loop stage:** Review
**Layer:** Tooling

---

## What it does

Engine Control Unit: helps AI coding agents (22 supported agents/clients) build, test, debug, and review C++ plugins and gameplay code specifically for Unreal Engine 5.9.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the
repo's description, topics, and license/star metadata from the GitHub search API.
Sufficient to place it against the catalogued code-review cluster, not to confirm its
behaviour.

## Verdict

**discovery-log — tentative read** — not exercised; overlaps `code-review`, a STACK pick, but is a specialized Unreal Engine 5.9 C++/gameplay-code vertical rather than a general-purpose reviewer — the same shape as `forgescope` (Java/.NET-specific), which the catalog already treats as differentiated rather than redundant.

_Triaged 2026-12-17 by the daily discovery pass. Left at `discovery-log`: it overlaps
`code-review`, a STACK pick, but at 5 days old and with a distinct game-engine vertical
scope (build/test/debug/review for Unreal C++), a confident redundancy call isn't
warranted — it needs a hands-on eval before any verdict, consistent with how
`forgescope` was treated for its own language-specific scope._
