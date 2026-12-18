# Evaluation: itsthecsguy-ratchet

**Repo:** [itsthecsguy/ratchet](https://github.com/itsthecsguy/ratchet)
**Stars:** 155 | **Last updated:** 2026-11-30 (pushed) | **License:** MIT
**Last verified:** 2026-12-01
**Last triaged:** 2026-12-18  <!-- triaged: proposed -->
**Dev loop stage:** Plan (agent-instruction diagnostics)
**Layer:** Tooling

---

## What it does

Typechecks coding-agent guardrails — turns `CLAUDE.md`, `AGENTS.md`, and `SKILL.md` rules into
deterministic checks across coding-agent harnesses, so a rule stated in prose can be verified
mechanically instead of trusted to agent compliance alone.

Two mechanisms: `ratchet lint` statically checks the guidance files (broken links, stale paths,
malformed rule blocks, prose claims that could be a rule), and `ratchet setup` compiles rules
into a harness `PreToolUse` hook (a ~5 MB Rust binary, no LLM, no network) that denies a matching
shell command before it executes and hands the agent a `fix:` replacement.

## How we tested it

**Evidence:** MEASURED

**Hands-on, measured.** Cloned `itsthecsguy/ratchet` at commit `532713e` (v0.1.2) and built the
CLI from source (`cargo build --release --locked -p ratchet-cli`, 1m27s). The prebuilt-binary
installer was blocked by the sandbox proxy (HTTP 403), so the source build is what ran. Built a
disclosed fixture repo under `/tmp`, ran `ratchet lint`, then `ratchet setup --harness claude --yes`,
then piped real Claude Code `PreToolUse` JSON into the compiled hook and scored deny/allow against
known-forbidden and known-fine commands.

```
cargo build --release --locked -p ratchet-cli      # ratchet 0.1.2
ratchet lint                                        # on fixture CLAUDE.md
ratchet setup --harness claude --yes                # 2 rules installed (enforce), 8 fixtures passed
printf '{"hook_event_name":"PreToolUse","tool_name":"Bash","tool_input":{"command":"npm install lodash"},...}' \
  | ratchet hook PreToolUse --stamp <stamp>
```

Results:

- **Lint, planted defects (3 of 3 found).** Fixture `CLAUDE.md` carried a broken link
  (`docs/legacy-auth.md`), a reference to a missing file (`src/missing-config.ts`) and a prose rule
  ("Always use `pnpm`, never `npm` or `yarn`") with no enforcement. Output: `W105` broken link at
  `CLAUDE.md:5:18`, `W103` missing path at `CLAUDE.md:6:88`, `W102` unchecked claim at `CLAUDE.md:3:1`
  with a hint naming the enforceable rule. Real paths in the fixture (`docs/style.md`, `src/main.ts`,
  `scripts/build.sh`) produced no finding: 0 false positives.
- **Lint caught a defect in the fixture's own hand-written rule.** The first draft used
  `deny: git push --force*`; lint reported `E001` ("a flag is matched exactly, `*` is not allowed in
  it") for both items. Rewriting as listed flags cleared it and the rule's `ok:`/`bad:` examples
  ran (`2 examples run`).
- **Enforcement, hook path (14/14).** Nine forbidden commands denied, five fine commands allowed,
  scored against the real hook output (`permissionDecision":"deny"`): `npm install lodash`,
  `npx create-react-app x`, `yarn add left-pad`, `cd app && npm test`, `sh -c 'yarn install'`,
  `FOO=1 npm run build`, `echo hi | npm install`, `git push --force origin main`,
  `git push -f origin main` all denied; `pnpm install`, `echo npm is not used`,
  `git push origin main`, `ls -la`, `git status` all allowed. Deny message carried
  `fix: pnpm install lodash`.
- **Latency.** 50 spawns of the hook binary, process start included: median **2.5 ms**, p95 **2.8 ms**
  (README claims ~1.8 ms).
- **Extra shapes denied** via `ratchet try`: `env npm install`, `bash -c "npm install"`,
  `/usr/bin/npm install`, `command npm install`.

A routine proposed this verdict from the measured run above; the merge of the recommendation PR is the human approval (`<!-- triaged: proposed -->`).

## Test design

- **Task/corpus:** a 5-file fixture repo (`CLAUDE.md` with 1 broken link, 1 missing path, 1 prose-only rule and 1 explicit force-push rule; `docs/style.md`, `src/main.ts`, `scripts/build.sh`, `package.json` real) plus a 14-command set (9 forbidden, 5 fine). Fixture contents are in the commands above and fully reproducible from the description.
- **Baseline:** no ratchet. With no hook installed the harness runs every command, so 0 of the 9 forbidden commands are blocked and none of the 3 lint defects is reported. This baseline holds by construction (no tool, no check), not from a competing linter.
- **Metric:** defects found k/N, commands correctly denied/allowed k/N, hook wall-clock median of 50.
- **Reproduce:** build the binary at `532713e`, recreate the fixture, run the commands in the fenced block.

### Test design — skills (the tool is a CLI, not a skill)

The tool ships a CLI and hooks rather than a `SKILL.md`, so the triggering/A-B skill dimensions do not apply.

## What worked

- **Deterministic and offline.** No API key, no model call, no network at lint or enforce time; install is one Rust binary.
- **Lint hints are actionable.** The unchecked-claim finding named the rule it could become, and `setup` generated that rule with fixtures that passed.
- **Real enforcement at the hook layer.** 14/14 correct on the fixture, with a `fix:` replacement handed back to the agent, which is what lets the agent self-correct.
- **Latency is negligible** (2.5 ms median including process spawn).
- **Rollout controls** (`shadow` < `warn` < `ask` < `enforce`, `ratchet demote`, `ratchet approve`) fit adopting it without breaking a team on day one.

## What didn't work or surprised us

- **Dynamic shell constructs slip through.** `$(echo npm) install`, `N=npm; $N install` and `python3 -c "import os;os.system('npm install')"` all returned `allow (no rules matched)`. README mentions opt-in `on_opaque` and `fail_closed` hardening; we did not enable them, so this is the default behaviour only.
- **Release installer blocked here.** The `curl | sh` path returned 403 through the sandbox proxy, so the prebuilt binary was untested; the source build worked.
- **Hook points at an ephemeral path** (`/tmp/.../target/release/ratchet`); `setup` warns about it. A real install needs a stable PATH location.
- **Only the Claude Code harness was exercised.** The other eight advertised harnesses and the `test --models` LLM-eval mode need other agents or keys and were out of reach.
- **Young project.** 155 stars, v0.1.2, created days before this run; no history of rule-format stability.

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | + | Lint found 3/3 planted defects with 0 false positives; hook scored 14/14 deny/allow on the fixture |
| Speed | + | Hook median 2.5 ms per call including spawn; lint ran instantly on the fixture |
| Maintainability | + | Turns prose rules into one checked `.ratchet/checks.yaml` with source quotes, and flags stale paths/links as the repo drifts |
| Safety | + | Blocks forbidden commands before execution (9/9), but default mode misses dynamic constructs (3 of 3 bypass probes allowed) |
| Cost Efficiency | + | No LLM calls at all in lint or enforcement; the agent gets a `fix:` instead of burning a retry loop |
| Verifiability | + | Every denial cites the rule and the CLAUDE.md line it came from, and `ratchet try` dry-runs any command so a human can confirm behaviour |

## Verdict

**CONDITIONAL** — hands-on MEASURED run against a no-tool baseline (lint 3/3 planted defects with 0 false positives, hook 14/14 deny/allow, 2.5 ms median per call) shows it does what it claims, deterministically and offline. adopt-if: the team accepts that default mode lets dynamic shell constructs through (`$(echo npm) install`, `N=npm; $N install`, `python3 -c "os.system(...)"` all allowed) or turns on `on_opaque`/`fail_closed` and re-checks those probes, AND accepts a v0.1.2 project created days before this run with no rule-format stability history.

It complements rather than replaces anything in STACK: it turns prose rules in `CLAUDE.md`/`AGENTS.md` into a `PreToolUse` hook, which no STACK pick does. Overlap with `reporails/cli`, `agnix` and `model-citizen` was not benchmarked, so this is not an ADOPT. No STACK change; a human merge of this PR is the approval, and reverting it undoes it.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [itsthecsguy-ratchet](https://github.com/itsthecsguy/ratchet) | tool | Typechecks coding-agent guardrails (MIT) — turns CLAUDE.md, AGENTS.md, and SKILL.md rules into deterministic checks across harnesses | Agent-instruction guardrails are prose nobody mechanically verifies, so rule drift and conflicts between files go unnoticed | reporails/cli, model-citizen, agnix |
