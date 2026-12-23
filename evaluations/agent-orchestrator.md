# Evaluation: Agent Orchestrator

**Repo:** [OrchestratorInc/agent-orchestrator](https://github.com/OrchestratorInc/agent-orchestrator) (renamed from `AgentWrapper/agent-orchestrator`; originally forked from ComposioHQ)
**Stars:** 8,799 | **Last updated:** 2026-08-04 (pushed) | **License:** Apache-2.0
<!-- repo renamed; metadata refreshed 2026-08-04 (#280). Eval content not re-checked — see Last verified. -->
**Last verified:** 2026-06-22  <!-- backfilled from last git edit; not a hands-on re-check -->
**Last triaged:** 2026-10-06  <!-- triaged: bulk -->
**Dev loop stage:** Implement
**Layer:** Infrastructure

---

## What it does

A fleet management platform for parallel AI coding agents. Each issue or task gets its own agent spawned in an isolated git worktree with its own branch and PR. A central orchestrator agent uses the `ao` CLI to manage sessions while a web dashboard (`localhost:3000`) provides real-time visibility. The key differentiator is the **reaction system** — CI failures, review comments, and PR approvals are automatically routed back to the agent that owns the PR, without human intervention.

Agent-agnostic (Claude Code, Codex, Aider, Cursor, OpenCode, KimiCode, Grok), runtime-agnostic (tmux, ConPTY, Docker), and tracker-agnostic (GitHub, Linear, GitLab). Seven plugin slots with clean TypeScript interfaces: Runtime, Agent, Workspace, Tracker, SCM, Notifier, Terminal.

## How we tested it

**Evidence:** REVIEW

Architecture review via GitHub API — examined the monorepo structure (`packages/core`, 25 plugin implementations, `packages/web`), CLAUDE.md, ARCHITECTURE.md, and key source files (`lifecycle-status-decisions.ts`, `feedback-tools.ts`, `code-review-manager.ts`). Did not install and run locally.

```bash
gh api repos/AgentWrapper/agent-orchestrator --jq '.description, .stargazers_count, .updated_at, .license.spdx_id'
gh api "repos/AgentWrapper/agent-orchestrator/contents/packages/plugins" --jq '.[].name'
gh api "repos/AgentWrapper/agent-orchestrator/contents/packages/core/src/lifecycle-status-decisions.ts" --jq '.content' | base64 -d | head -80
```

## What worked

- **Reaction system is real, not vaporware.** `lifecycle-status-decisions.ts` implements a state machine with `ProbeState` (alive/dead/unknown), CI status tracking, PR review decision routing, and retry logic (`DETECTING_MAX_ATTEMPTS = 3`, 5-minute escalation timeout). When CI fails, the agent gets logs and attempts a fix; when reviews are requested, the agent addresses comments; escalation to human happens after configurable timeout.
- **Plugin architecture is genuinely well-engineered.** 25 plugin implementations across 7 slots, all implementing clean TypeScript interfaces from `packages/core/src/types.ts`. Adding a new agent backend (e.g., Grok) or tracker (e.g., GitLab) is one interface implementation.
- **Production-grade infrastructure.** 3,288 test cases, Zod-validated config with JSON Schema, atomic file writes, dedup keys for feedback, hash-based directory namespacing, gitleaks secret scanning in hooks.
- **Worktree isolation per agent prevents the merge conflict problem.** Each agent works on its own branch in its own worktree — no shared state, no conflicts until PR merge time.

## What didn't work or surprised us

- **Not tested hands-on.** Architecture review only — no evidence of actual orchestration behavior, dashboard UX, or failure recovery in practice.
- **Heavy install footprint.** Requires Node.js 20+, Git 2.25+, `gh` CLI, tmux (macOS/Linux), and runs a Next.js 15 dashboard. That's a lot of infrastructure for orchestration.
- **961 open issues** suggests either rapid growth outpacing maintenance or scope creep. The repo was recently forked from ComposioHQ — the governance is still settling.
- **Last stable release v0.9.2 was May 23** — over 3 weeks old with many commits since. The nightly cadence suggests the stable channel lags significantly.
- **No auto-merge by default** (and good reason) — but the `approved-and-green.auto: true` config exists for brave users.

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | + | CI failure reaction loop catches and fixes regressions automatically |
| Speed | ++ | Parallel agents on separate issues; reaction system eliminates human wait time for CI/review routing |
| Maintainability | neutral | Well-structured plugin system, but the platform itself is complex to maintain |
| Safety | +/- | Worktree isolation is good; autonomous CI fixing and review responses need careful trust calibration |
| Cost Efficiency | - | Runs multiple agents simultaneously; each agent session burns tokens independently |

## Verdict

**discovery-log — tentative read**

Use when you have 5+ parallel issues to work on and want automated CI-fix and review-routing feedback loops. The reaction system is the genuine differentiator — no other tool in the catalog closes the CI-fail → agent-fix → re-run loop automatically. Choose claude-squad (KEEP) for simpler parallel session management without the reaction system overhead. Choose superpowers (ADOPT) if you work one task at a time and want methodology, not fleet management.

## Triage note

Left at `discovery-log`, not SKIPped. Its evaluation names a capability nothing else in the catalog
has: *"The reaction system is the genuine differentiator — no other tool in the catalog closes the
CI-fail → agent-fix → re-run loop automatically."* That is a distinct job from [`claude-squad`](https://github.com/smtg-ai/claude-squad) (STACK, `RUN`, AGPL-3.0, ★8.1K)'s session
management, which the evaluation itself separates — *"Choose claude-squad for simpler parallel
session management without the reaction system overhead."*

The automated feedback loop is also the piece this repo's own routines approximate by hand: a
routine currently waits on CI and reacts to the result through an agent turn. A tool that closes
that loop deterministically is on-topic rather than adjacent.

The facts improved materially during this pass. It reached the band with **no metadata record at
all** — the cache had `license=None, stars=None` — and a live fetch shows Apache-2.0, ★8.8K and a
push today. Those are now recorded. What a real read must answer is whether the reaction system
distinguishes a genuine test failure from a flaky one before it spends an agent turn on a fix.

_Triaged 2026-08-04 by the P2 challenger band ([#262](https://github.com/mattbutlerengineering/ai-tooling/issues/262))._

**Re-triaged 2026-10-06 by the P2 challenger band:** no change — the reaction system (automated CI-fail → agent-fix → re-run loop) is still a distinct job from `claude-squad`'s session management per the eval's own split. Left at `discovery-log`.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [agent-orchestrator](https://github.com/OrchestratorInc/agent-orchestrator) | tool | Plans tasks, spawns parallel coding agents, handles CI fixes and merge conflicts autonomously | Need automated orchestration of multiple agents with conflict resolution | claude-squad, gastown |
