# Evaluation: harbor (gethrbr)

**Repo:** [gethrbr/harbor](https://github.com/gethrbr/harbor)
**Stars:** 68 | **Last updated:** 2026-12-04 (pushed) | **License:** MIT
**Last verified:** 2026-12-07
**Last triaged:** 2026-12-07  <!-- triaged: bulk -->
**Dev loop stage:** Memory & Context
**Layer:** Tooling

Note: this is a different tool from the catalog's existing `harbor` entry
([harbor-framework/harbor](https://github.com/harbor-framework/harbor), an agent
evaluation/RL-environment framework) — same display word, unrelated repos and
unrelated jobs. Disambiguated here by owner handle per the catalog's existing
convention for name collisions (e.g. `AgentMemory (hsuanshao)`,
`claude-code-mods (hamzafer)`).

---

## What it does

"Memory and guardrails for AI coding agents" — a one-line pitch with no further
documented mechanism available from the repo description alone.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only:
repo metadata plus the CATALOG "Overlaps with" cell. That is sufficient for the
SKIP below, which turns on *redundancy with a catalogued incumbent*, not on the
tool's behaviour — a question the overlap answers directly. It would not support
an ADOPT, and this eval offers none.

## Verdict

**SKIP** — redundant with `claude-mem`. `claude-mem` is already a STACK pick
(ADOPT, MEASURED) covering persistent, semantic-search, knowledge-graph memory
for Claude Code sessions — the same job this one-week-old repo's one-line pitch
describes. Unlike other memory-cluster leads left at `discovery-log` this pass
(e.g. `ownmem`, whose eval documents a genuinely different git-native,
cross-harness architecture), nothing in `harbor`'s available description names a
differentiating mechanism, so there is nothing here to weigh against the
incumbent. Revisit if a later look at the repo surfaces a real architectural
difference.

_Triaged 2026-12-07 by the P2 challenger band._
