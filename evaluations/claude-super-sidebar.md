# Evaluation: claude-super-sidebar

**Repo:** [Zafer-Liu/claude-super-sidebar](https://github.com/Zafer-Liu/claude-super-sidebar)
**Stars:** 86 | **Last updated:** 2026-10-20 (pushed) | **License:** Apache-2.0
**Last verified:** 2026-12-30
**Last triaged:** 2026-12-30  <!-- triaged: bulk -->
**Dev loop stage:** Outer Loop
**Layer:** Tooling

---

## What it does

A visual sidebar (Apache-2.0) showing agent trees, live status, and conversation task
flows for Claude Code and Codex sessions.

## How we tested it

**Evidence:** REVIEW

**Source-grounded review — not run hands-on.** A shallow clone of the upstream repo (commit `435b6e4`, 2026-10-22) was read on 2026-12-30 (README, `package.json`, `DEVELOPMENT.md`, the file layout). The Codex dashboard (`node codex/server.mjs`) and the repo's own test suite (`npm test`) were the planned run, but this unattended sandbox's permission layer blocked executing the upstream code, so nothing from the repo was executed. The Claude pane, the tool's main surface, needs a Claude Desktop Code host exposing an early-access plugin API, which this sandbox does not have, so it could not have been run here in any case.

```bash
git clone --depth 1 https://github.com/Zafer-Liu/claude-super-sidebar   # ok; HEAD 435b6e4, 2026-10-22
cat package.json   # "version": "0.2.0", "engines": {"node": ">=22.18"}, no dependencies; scripts: codex, test, test:claude, test:codex
npm test           # blocked by the sandbox permission layer before it started; no output
```

## Test design

- **Task/corpus:** the repo's own README, `package.json` and `DEVELOPMENT.md`, read for what the tool claims and what its validation record says.
- **Baseline:** none — no with/without arm.
- **Metric:** none measured. Reading only.
- **Reproduce:** `git clone --depth 1 https://github.com/Zafer-Liu/claude-super-sidebar && cd claude-super-sidebar && npm test && node codex/server.mjs --cwd <project>` on a machine with Node 22.18+; the Claude pane additionally needs a Claude Desktop Code host.

## What worked

- **Low install cost on the Codex side, by its own account.** `package.json` lists no dependencies and the README says no `npm install`, API key or build step is needed; the dashboard reads local `sessions/rollout-*.jsonl` files read-only.
- **Honest validation notes.** The README and `DEVELOPMENT.md` say plainly that the 32-test result predates the latest isolation fixes, that new regression cases were never run, and that the native Claude pane was never re-verified on Desktop. That is more candid than most READMEs, and it makes the claims checkable.
- **Plugin install route is the real CLI form** (`claude plugin marketplace add Zafer-Liu/claude-super-sidebar`, then `claude plugin install super-sidebar@super-sidebar`).

## What didn't work or surprised us

- **Nothing about behaviour was observed.** Pane rendering, agent-tree accuracy, task-flow grouping and the Codex panel were not exercised, so no claim about them is confirmed or refuted.
- **The vendor's own validation is stale.** Upstream states that the current source has not passed its tests and that Desktop loading was not rerun; its last commit is 2026-10-22.
- **Early-access, host-bound API.** The Claude plugin targets Claude Code engine 2.1.299's hook-module and native `ui.render` pane APIs, which the README says may differ between distributions and versions. The Codex panel depends on a rollout-file format the README calls "not a stable public API".
- **Small project.** 86 stars, a single version (0.2.0); a Chinese-first UI ("状态 · Status", "团队面板 Team panel") with an English toggle.
- **Overlap, not duplication, with `abtop`:** per the triage note, this is a per-session agent-tree and task-flow view, where `abtop` is a cross-project resource monitor. Whether the view is accurate enough to be useful is what a real run would answer.

## Quality signals

| Signal | Read |
|--------|------|
| Correctness | Unknown — no output observed; upstream's own test status is stale |
| Speed | Unknown; README claims no extra LLM call for summaries (unverified) |
| Maintainability | Concern — early-access host API plus an unstable rollout format; one commit window in Oct 2026 |
| Safety | Codex side is read-only by its own description; the Claude side runs hook code in-host (not reviewed line by line) |
| Cost Efficiency | Claims no extra model calls and no dependencies (unverified) |
| Verifiability | Weak here — a visual pane has no mechanical oracle in this sandbox; a human must look at it |

## Verdict

**discovery-log — tentative read** — read only: the sandbox blocked running the upstream code and has no Claude Desktop host, so no behaviour was measured. A real read needs a machine with Node 22.18+ (run `npm test` and the Codex dashboard against a recorded rollout) and, for the Claude pane, a Desktop Code host.

_Re-checked 2026-12-30 by the eval-runner routine (bulk, eliminate-only). No verdict written._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [claude-super-sidebar](https://github.com/Zafer-Liu/claude-super-sidebar) | tool | Visual sidebar (Apache-2.0) showing agent trees, live status, and conversation task flows for Claude Code and Codex | A bare terminal gives no at-a-glance view of what multiple running agent sessions are doing | agent-orchestration-standard, abtop, peek |
