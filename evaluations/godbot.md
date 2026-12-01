# Evaluation: godbot

**Repo:** [renjiegod/godbot](https://github.com/renjiegod/godbot)
**Stars:** 51 | **Last updated:** 2026-12-01 (pushed) | **License:** MIT
**Last verified:** 2026-12-01
**Last triaged:** 2026-12-01  <!-- triaged: bulk -->
**Dev loop stage:** Implement (cross-harness delegation)
**Layer:** Tooling

---

## What it does

Runs Claude Code, Codex, Antigravity, and DSH as one team — delegate tasks across them,
review results, and take over a native agent session mid-run.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the
CATALOG one-liner, the repo's own description, and the CATALOG "Overlaps with" cell. That
is sufficient to check whether a named incumbent covers the same job, not to assess the
tool's own behaviour. It would not support an ADOPT, and this eval offers none.

## Verdict

**discovery-log — tentative read** — tentative read, never exercised.

## Triage note

This lead was catalogued as `dsh-godbot` at `github.com/renjiegod/dsh-godbot`; a GitHub
search for that slug today returns nothing, while `renjiegod/godbot` carries the exact
description the row was catalogued under ("Run Claude Code, Codex, Antigravity, and DSH
as one team..."). Treated as a rename (the owner kept, the description matches
verbatim) rather than a dead repo, so the CATALOG.md/COMPARISON.md name and link were
repointed to the live slug rather than guessed at or SKIPped as "archived, no
successor" — this is a mechanical link correction, not a redundancy or license call.
The P3 backlog band carries this lead with zero overlap pressure — none of its cited
peers (`cross-harness`, `diri`, `Parallax`) is a STACK pick. Left at `discovery-log` for
a real hands-on eval later.

_Triaged 2026-12-01 by the P3 backlog band._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [godbot](https://github.com/renjiegod/godbot) | tool | Runs Claude Code, Codex, Antigravity, and DSH as one team (MIT) — delegate tasks, review results, take over native agent sessions | Running several coding-agent CLIs together means separate terminals with no way to delegate across them, review results, or take over a session | cross-harness, diri, Parallax |
