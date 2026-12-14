# Evaluation: auto-hillclimb

**Repo:** [interstellarninja/auto-hillclimb](https://github.com/interstellarninja/auto-hillclimb)
**Stars:** 58 | **Last updated:** 2026-12-13 (pushed) | **License:** MIT
**Last verified:** 2026-12-14
**Last triaged:** 2026-12-14  <!-- triaged: bulk -->
**Dev loop stage:** Outer Loop
**Layer:** Tooling

---

## What it does

A recursive self-improvement loop for agent harnesses: point it at a harness with a spend cap, a
proposer writes candidate changes, each candidate is scored beside an unchanged control on a
frozen case set, and a change is kept only if it beats the noise on that set *and* holds up on
cases held out of the search. Releases are human-gated — the tool states outright that it "does
not promise a better harness; it makes the attempt honest."

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the repo's
README, including its one worked example (a climb attempted against the `hermes` harness's own
source). Sufficient to place the tool among catalogued benchmarking/maturity tools, not to confirm
the holdout methodology resists overfitting in practice.

## Triage note

New today (P3 backlog). Overlaps conceptually with `setupscore` and `fde-gym` (benchmarking an
agent config/harness) and with `Hill-Climm`-style per-change gating, but its subject is the
*harness configuration itself* rather than a single code change, and the control + holdout design
is more rigorous than a bare benchmark score. Worth a real hands-on eval of whether the proposer
loop's gains survive the holdout in a case this catalog cares about; left at `discovery-log` rather
than SKIPped as redundant.
