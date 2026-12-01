# Evaluation: kerpeten

**Repo:** [KerpetenSH/kerpeten](https://github.com/KerpetenSH/kerpeten)
**Stars:** 8 | **Last updated:** 2026-11-30 (pushed) | **License:** MIT
**Last verified:** 2026-12-01
**Last triaged:** 2026-12-01  <!-- triaged: bulk -->
**Dev loop stage:** Review (adversarial AI code review)
**Layer:** Tooling

---

## What it does

A command-line AI code reviewer: one model finds issues in your branch, a second model
tries to refute each finding, and a scorer ranks what survives the refutation pass —
an adversarial two-model pipeline meant to cut single-model false positives.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the
CATALOG one-liner, the repo's own description, and the CATALOG "Overlaps with" cell. That
is sufficient to check whether a named incumbent covers the same job, not to assess the
tool's own behaviour. It would not support an ADOPT, and this eval offers none.

## Verdict

**discovery-log — tentative read** — brand-new lead (found in today's discovery pass),
never exercised.

## Triage note

The P2 challenger band flags this lead against `code-review` (STACK, ADOPT), cited by its
CATALOG "Overlaps with" cell. `code-review`'s own one-liner is "multi-agent code review
with confidence-based scoring" — close in spirit, but `kerpeten`'s stated mechanism is
specifically adversarial refutation (a second model tries to knock down each finding
before a scorer ranks what's left), which is a distinct technique from confidence-based
scoring alone, and the tool is a standalone CLI rather than a Claude Code plugin. Star
count is very low (8) and the tool is a day old, so the differentiation claim is thin —
not thin enough to defensibly SKIP as redundant on a one-liner comparison alone. Left at
`discovery-log` for a real hands-on eval later.

_Triaged 2026-12-01 by the P2 challenger band._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [kerpeten](https://github.com/KerpetenSH/kerpeten) | tool | CLI AI code reviewer (MIT) — one model finds issues in your branch, a second tries to refute each finding, and a scorer ranks what survives | A single-model AI review has no check on its own false positives; want an adversarial second pass before a finding reaches a human | code-review, forgescope, BriefCheck |
