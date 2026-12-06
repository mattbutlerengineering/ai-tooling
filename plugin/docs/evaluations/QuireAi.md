# Evaluation: QuireAi

**Repo:** [jwuthri-cloud/QuireAi](https://github.com/jwuthri-cloud/QuireAi)
**Stars:** 91 | **Last updated:** 2026-12-06 (pushed) | **License:** MIT
**Last verified:** 2026-12-06
**Last triaged:** 2026-12-06  <!-- triaged: bulk -->
**Dev loop stage:** Implement
**Layer:** Tooling

---

## What it does

An AI-native notebook IDE for Jupyter — Claude, Codex, or opencode read the live kernel
state, edit and run cells, and try approaches in parallel, alongside a step debugger,
variables explorer, git diffs, terminal, and rich outputs, on plain `.ipynb` files.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: it
rests on the repo's own description, license, and star count. That is sufficient for a
first-pass catalog placement and overlap check, not for a behavioral verdict.

## Triage note

Brand new. P3 backlog — no STACK pick cited in its own "Overlaps with" cell. A
Jupyter-specific agent environment, distinct enough from the general-purpose editor
backends and multi-agent clients already catalogued to warrant leaving it for a real
eval rather than a mechanical disposition. Stamped as examined today.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [QuireAi](https://github.com/jwuthri-cloud/QuireAi) | tool | AI-native notebook IDE for Jupyter (MIT) — Claude, Codex, or opencode read live kernel state and edit/run cells | Driving a Jupyter notebook from a coding agent has no shared view of kernel state, diffs, or parallel attempts at one approach | eca, cindy, jcode |
