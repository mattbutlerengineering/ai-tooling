# ADR-0007: Record multi-agent harness compatibility in evaluations

- **Status:** Accepted
- **Date:** 2026-12-23
- **Issue:** #898
- **Relates to:** [ADR-0004 (Verifiability signal)](0004-verifiability-signal.md), [ADR-0002 (catalog source of truth)](0002-catalog-source-of-truth.md)

## Context

We actively work across a multi-agent fleet — **Claude Code** (`claude`), **Codex** (`codex`),
**Antigravity** (`agy`), **OpenCode** (`opencode`), **OMP** (`omp`), and other agents
(e.g., Pi, Gemini CLI, Cursor, Amp).

Previously, evaluations implicitly assumed a Claude Code context (with partial OpenCode notes
in [CLAUDE.md](../../CLAUDE.md)) and did not systematically separate two distinct facts:

1. **Support and lock-in:** which agents/harnesses a tool works with, and how it integrates
   (MCP server, portable skill, standalone CLI, or single-harness plugin/hook lock-in).
2. **Evidence:** which harness(es) actually executed the evaluation run vs. were only
   checked from documentation or source.

Without a standard field and section, harness lock-in stays hidden until adoption time, and
a tool tested only in one harness reads as universally verified across the fleet.

## Decision

**Add `Agent / harness compatibility` as a standard evaluation dimension** covering the
canonical active fleet (`claude`, `codex`, `agy`, `opencode`, `omp`, plus `other` /
`agnostic`):

1. **[evaluations/TEMPLATE.md](../../evaluations/TEMPLATE.md)** gains:
   - `**Agents / harnesses:**` in the header (`agnostic` or active fleet tokens).
   - `- **Harness(es) tested:**` in `## Test design` (holding harness constant across
     with/without arms, or disclosing per-harness runs).
   - An `## Agent / harness compatibility` table recording support level, integration or
     lock-in mechanism, and whether each harness was actually tested (`yes` / `no`).
2. **[plugin/skills/evaluate-tool/SKILL.md](../../plugin/skills/evaluate-tool/SKILL.md)**
   (synced to `skills/evaluate-tool/SKILL.md`) and `.opencode/agents/eval-runner.md`
   (symlinked by `.claude/agents/eval-runner.md`) explicitly evaluate cross-harness
   portability and lock-in across the fleet before recommending adoption.
3. **[evaluations/measurement-protocols.md](../../evaluations/measurement-protocols.md)**
   names the harness(es) tested in the Correctness and Speed protocols and documents
   compatibility as a qualitative, evidence-cited rubric — never a manufactured portability
   score.
4. **Required for new evaluations, not retrofitted** (following the
   [ADR-0004](0004-verifiability-signal.md) precedent). The ~1,611 existing evaluations are
   not mechanically backfilled; they are upgraded opportunistically when revisited.
5. **No new gating detector on the back catalog yet.** Existing evals remain inert to
   `make check`. Instead, `TestMultiAgentFleetContract` in `test_automation.py` pins the
   shared fleet vocabulary (`claude`, `codex`, `agy`, `opencode`, `omp`) across docs,
   template, protocols, skills, and agent specs so they cannot drift.

Note on scope: repo-local automation hooks in [CLAUDE.md](../../CLAUDE.md) currently target
Claude Code and OpenCode; this ADR governs how *evaluations* record compatibility across
the full active fleet.

## Alternatives considered

**Backfill all existing evaluations.** Rejected: a mechanical diff across ~1,611 files adds
no real compatibility evidence and invites unverified guesses (the same reason ADR-0004
left five-row signal tables in place).

**Add one column per agent to `CATALOG.md` / `COMPARISON.md`.** Rejected: six extra columns
across 1,587 rows make the overview tables unreadable and cannot express *how* a tool
integrates or whether it was actually tested. Keeping compatibility in each evaluation
preserves compact overview tables and richer per-tool evidence.

**Leave harness compatibility as ad-hoc prose.** Rejected: it was already possible to write
it in prose and most evaluations omitted it. An unnamed dimension is not applied
consistently (the same lesson as [ADR-0004](0004-verifiability-signal.md)).
