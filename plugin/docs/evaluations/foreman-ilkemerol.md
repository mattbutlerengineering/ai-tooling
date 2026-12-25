# Evaluation: foreman (ilkemerol)

**Repo:** [ilkemerol/foreman](https://github.com/ilkemerol/foreman)
**Stars:** 36 | **Last updated:** 2026-11-04 (pushed) | **License:** MIT
**Last verified:** 2026-12-25
**Last triaged:** 2026-12-25  <!-- triaged: bulk -->
**Dev loop stage:** Implement
**Layer:** Tooling

---

## What it does

Orchestrator mode (MIT) for Claude Code where the main session plans and delegates
work to subagents, rather than the user manually deciding and dispatching each piece.

Note: this is a different tool from the catalog's existing `Foreman` entry
([Turki-Sh/Foreman](https://github.com/Turki-Sh/Foreman), a website-build playbook
plugin) — same display word, unrelated repos and unrelated jobs. Disambiguated here
by author handle per the catalog's existing convention for name collisions (e.g.
`AgentMemory (hsuanshao)`, `claude-code-mods (hamzafer)`).

## How we tested it

**Evidence:** RUN

**Hands-on** — cloned `ilkemerol/foreman` at `a99d1d9` (2026-12-21) and ran its hook scripts and its own `eval/check.sh` under bash 5 + jq 1.7 in a throwaway `CLAUDE_CONFIG_DIR`, then fed the two PreToolUse guard hooks a 22-payload fixture of our own with a mechanical allow/deny oracle. The plugin installs through `claude plugin marketplace add ilkemerol/foreman` + `claude plugin install foreman@foreman` (its README form); the hooks are plain bash, so they were driven directly with JSON payloads.

```
$ bash eval/check.sh
FAIL probe timeout kills the process tree: expected [no|yes] got [yes|yes]
foreman eval: 439 passed, 1 failed          # 20.5s wall

$ bash /tmp/eval-foreman/fixture.sh
treatment: TP=11 FN=0 TN=11 FP=0 (of 22)
baseline (no hook): should-deny cases denied = 0/11; should-allow allowed = 11/11
```

## Test design

- **Task/corpus:** 22 hand-written PreToolUse payloads: 12 for `master-edit-guard.sh` (master vs subagent, mode on/task/off, Edit/Write/NotebookEdit, a Windows-style path, config-dir / `/tmp/claude` / `.superpowers/sdd` exemptions, unknown session, malformed JSON) and 10 for `nested-agent-guard.sh` (subagent Agent/SendMessage/Workflow/CronCreate/EnterWorktree/orchestration-Skill denied; non-orchestration Skill, master Agent, mode-off, malformed JSON allowed). 11 should-deny, 11 should-allow.
- **Baseline:** Claude Code without the plugin: no hook runs, so every payload is allowed (0/11 denials).
- **Harness(es) tested:** standalone bash driving the hook scripts; no Claude Code session was run (no model credentials).
- **Metric:** decision agreement with the expected allow/deny (TP/FN/TN/FP), plus the repo's own 440-assertion suite.
- **Reproduce:** `git clone --depth 1 https://github.com/ilkemerol/foreman && bash foreman/eval/check.sh`; the fixture is a ~40-line script feeding `{"session_id","tool_name","tool_input","agent_id"}` JSON to `hooks/*.sh` with `active-<sid>` flag files in a temp config dir.

### Test design — skills (required when Type is skill or plugin)

- **Triggering:** not measured. `/foreman on` and `/foreman <task>` are explicit slash invocations, so there is no description-driven auto-fire to score.
- **Output A/B:** not measured. The orchestration behaviour (main session plans, subagents build, results verified) needs a live model session; only the deterministic enforcement layer was scored.

## What worked

- Enforcement layer behaves as documented: 22/22 fixture decisions matched, 0 false denies, and the guards fail open on garbage input.
- The plugin's own suite is substantial (439 of 440 assertions pass in ~20s) and runs offline against a throwaway config dir, touching nothing real.
- Requirements are light: bash 3.2+ and jq, no daemon, no key.

## What didn't work or surprised us

- One of the 440 shipped assertions fails here (`probe timeout kills the process tree`); likely sandbox process-group behaviour, cause not isolated.
- The edit guard matches only Edit|Write|NotebookEdit; Bash writes (sed, heredoc) pass by the author's own comment, so "the master never edits" is a soft rule.
- The headline value claims (cleaner main context, parallel pieces, verified results) are model-session behaviour; this run has no measurement of them, and the tool overlaps `claude-squad` and Claude Code's built-in subagents.

## Agent / harness compatibility

| Agent / harness | Support | Integration / lock-in | Tested here? |
|-----------------|---------|-----------------------|--------------|
| Claude Code (`claude`) | native | plugin: hooks + skill + status line | no (hooks driven standalone) |
| Codex (`codex`) | partial | only as an optional delegation target via codex-plugin-cc | no |
| Antigravity (`agy`) | none | Claude Code hook/plugin contract | no |
| OpenCode (`opencode`) | none | Claude Code hook/plugin contract | no |
| OMP (`omp`) | none | Claude Code hook/plugin contract | no |
| Other agents | n/a | n/a | no |

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | neutral | Guards decide as specified (22/22); effect on task correctness unmeasured |
| Speed | neutral | Parallel spawning is claimed; not measured here |
| Maintainability | neutral | Keeps the main context clean by design; unmeasured |
| Safety | + | Edit guard and nested-spawn guard deny as intended on the fixture; Bash writes bypass |
| Cost Efficiency | neutral | Cheaper-model routing is claimed; unmeasured |
| Verifiability | + | Board of agents/stages plus "read the diff before accepting done" rule make results checkable, in design; not exercised live |

## Verdict

**discovery-log — tentative read** — the hook layer runs and matches its spec (22/22 fixture decisions, 439/440 own assertions), but the orchestration value needs a live model session and is unmeasured, and it overlaps `claude-squad` and built-in subagents; a real verdict needs a with/without session A/B.

## Triage note

P0 measure — run hands-on 2026-12-25 at RUN evidence (hooks only). Earlier P2 note: `claude-squad` manages multiple processes while this is one session delegating to its own subagents, a different mechanism, which still holds.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [foreman (ilkemerol)](https://github.com/ilkemerol/foreman) | tool | Orchestrator mode (MIT) for Claude Code where the main session plans and delegates work to subagents | Delegating work to subagents by hand means manually deciding and dispatching each piece instead of a planned split | claude-squad, pitroom, opus-manager |
