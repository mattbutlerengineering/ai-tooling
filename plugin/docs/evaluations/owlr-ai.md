# Evaluation: owlr-ai

**Repo:** [JJordan0C/owlr-ai](https://github.com/JJordan0C/owlr-ai)
**Stars:** 668 | **Last updated:** 2026-12-16 (pushed) | **License:** MIT
**Last verified:** 2026-12-16
**Last triaged:** 2026-12-16  <!-- triaged: bulk -->
**Dev loop stage:** Outer Loop
**Layer:** Tooling

---

## What it does

Watches Claude Code and Codex edit a project live inside VS Code, replaying every edit as it happens and grouping the edits one cluster per prompt, so a developer can see what an agent just touched without switching to its own terminal.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the
repo's description and search metadata (GitHub search API). Sufficient to place it
against catalogued session-visibility peers, not to confirm its behaviour.

## Verdict

**discovery-log — tentative read** — not exercised; overlaps catalogued live-session-visibility tools (claude-files-pane, lot-map, agentplay), differentiator is VS Code-native replay grouped by prompt.

_Triaged 2026-12-16 by the daily discovery pass. Left at `discovery-log`: its closest peers are themselves un-adopted leads, not a STACK incumbent, so there is no redundancy call to make — it needs a hands-on eval before any verdict._
