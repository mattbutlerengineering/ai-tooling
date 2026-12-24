# Evaluation: OpenCode

**Repo:** [anomalyco/opencode](https://github.com/anomalyco/opencode)
**Stars:** 200,661 | **Last updated:** 2026-12-24 (upstream HEAD `1df3dca3`) | **License:** MIT
**Last verified:** 2026-12-24
**Dev loop stage:** Implement
**Layer:** Tooling

---

## What it does

A full open-source AI coding agent — terminal TUI, desktop app, HTTP server and SDK — that
runs the same agent loop Claude Code does against 11 first-party providers (Anthropic,
OpenAI, Google, Azure, Bedrock, OpenRouter, Mistral, GitLab, GitHub Copilot, and more) plus
its own hosted `opencode`/`opencode-go` model gateway. Ships two built-in primary agents —
**build** (full-access) and **plan** (read-only exploration) — plus `explore`/`general`
subagents, and reads project-local **agents**, **skills**, **commands**, **plugins** and
**permission rules** out of the working tree. `opencode serve` exposes that whole surface
over HTTP, which is what makes it scriptable rather than only interactive.

## How we tested it

**Evidence:** MEASURED

### 2026-08-23 baseline: harness plumbing (`opencode 1.17.20`)

Exercised hands-on against **this repository**, which is the reason opencode is measurable
here at all: `CLAUDE.md`'s ADR-0002 declares opencode a *supported harness alongside Claude
Code* and the tree ships `.opencode/agents/eval-runner.md`, `.opencode/plugins/*.ts` and an
`opencode.json` command/permission map for it. Every claim below is an observed command or
an HTTP response, not a README paraphrase.

**Version under test: opencode 1.17.20**, the build installed at
`/Users/mbutler/.opencode/bin/opencode`. Upstream's latest release is **v1.18.21**
(2026-08-21), so these results are one minor version behind head and are stated as such.

```bash
opencode --version                                    # 1.17.20
opencode agent list                                   # agent discovery
opencode models | head                                # provider/model resolution
opencode run --agent build "Reply with exactly the token OPENCODE_OK and nothing else."
opencode serve --port 4097 --hostname 127.0.0.1 &     # headless HTTP surface
curl -s "http://127.0.0.1:4097/skill?directory=$PWD"  # skill discovery
curl -s "http://127.0.0.1:4097/command?directory=$PWD"
curl -s "http://127.0.0.1:4097/config?directory=$PWD" # loaded plugins
```

**1. A headless run works, and is fast.** `opencode run --agent build` returned the exact
requested token in **7 s** wall-clock on the default free model (`opencode/big-pickle`).
Non-interactive execution is a first-class path, not a TUI afterthought — which is what makes
opencode usable as a *second* harness rather than a replacement for the first.

**2. Agent discovery reaches the repo's symlinked agent.** `opencode agent list` resolves
`eval-runner (subagent)` — the file ADR-0002 keeps canonical at `.opencode/agents/` with
`.claude/agents/eval-runner.md` as a symlink to it. It also lists `build`, `plan`,
`compaction`, `summary`, `title` (primary), `explore`, `general` (subagent), and 11 globally
installed `gsd-*` agents, so discovery spans project-local and globally-installed sources.

**3. Skill discovery is a genuine union of two homes — verified by controlled probe.**
`GET /skill?directory=<repo>` returns all four project skills (`add-catalog-entry`,
`triage-lead`, `find-skills`, `find-catalog-gaps`). That alone does *not* prove
`.agents/skills/` is auto-discovered, because this repo's only `.agents/skills/` entry
(`find-skills`) is symlinked into `.claude/skills/` and opencode reports it at the
`.claude/skills/` path. So the claim was tested directly, in a scratch directory holding one
skill in each home and **no symlink between them**:

```
FOUND: claude-only -> <tmp>/.claude/skills/claude-only/SKILL.md
FOUND: agents-only -> <tmp>/.agents/skills/agents-only/SKILL.md
```

Both came back. `.claude/skills/` and `.agents/skills/` are each auto-discovered on their
own, so ADR-0002's "both harnesses auto-discover" is confirmed rather than assumed.

**4. `CLAUDE.md` really is the rules fallback.** With no `AGENTS.md` in the tree, a
tool-free probe asked the agent for the first `# ` heading of its project instructions and it
answered `` `# AI Tooling` `` — `CLAUDE.md` line 1. ADR-0002's "no `AGENTS.md` content fork"
holds in practice.

**5. Project commands and plugins load.** `GET /command` lists `check`, `fix`, `sync`
(the three declared in `opencode.json`) beside opencode's built-ins and the globally
installed set. `GET /config` reports `plugin:` holding both
`file:///…/.opencode/plugins/commit-gate.ts` and `…/auto-sync.ts`, so the lockstep
invariant's opencode half is loaded, not merely committed.

**Not exercised:** the commit-gate plugin was never *fired* — that needs a real commit
through opencode, a mutation out of scope for an evaluation — and the `skill` permission map's
`"add-catalog-entry": "ask"` gate was not driven to a prompt. Both are noted as unverified
rather than assumed working.

### 2026-12-24 update: Code Mode default evaluation (#929, `opencode v2.5.1` + upstream `v2.6.7` / `1df3dca3`)

Evaluated OpenCode's Dec 23, 2026 Code Mode announcement against our six signals using both
source inspection of `anomalyco/opencode` (at tag `v2.6.7` and `HEAD` `1df3dca3`, 2026-12-24)
and a live, isolated benchmark on local **`opencode v2.5.1`** (`--standalone --archived
--format json`, fixed model `opencode/deepseek-v4.1-flash-free`).

**1. Pinning the default flip (source-verified):**
- **Plain Code Mode is already default in v2.x.** Tools without `options.codemode = false`
  (MCP servers, plugins, `automation_*`, `opencode_*`) are placed inside the `execute` tool's
  lazy catalog by default (`packages/core/src/tool/runtime.ts:414`).
- **Full Code Mode is still behind `full_codemode`.** On both `v2.6.7` (2026-12-22) and `HEAD`
  (`1df3dca3`, 2026-12-24), core built-ins (`shell`, `read`, `write`, `edit`, `patch`,
  `websearch`) and the `Bun`/`path` globals only move into `execute` when the experimental
  `full_codemode` flag is enabled (`packages/schema/src/config/flag.ts:22`,
  `packages/core/src/tool/plugin/{shell,read,write,edit}.ts`). On local `v2.5.1`,
  `OPENCODE_FLAGS=full_codemode` activated `tools.read`/`tools.shell` inside `execute`
  reliably; setting `{"experimental":{"full_codemode":true}}` in `opencode.json` did not
  trigger `execute` in our 1-turn probe (stopped with 0 tool calls).
- **Exact escape hatch:** denying `execute` in `opencode.json`
  (`"permission": {"execute": "deny"}`) disables both plain and full Code Mode
  (`Tool.codeModeAvailable` at `packages/core/src/tool.ts:934`, `SessionContext.select` at
  `packages/core/src/session/context.ts:226`) and exposes non-denied tools directly.

**2. Measured A/B (`opencode v2.5.1`, `opencode/deepseek-v4.1-flash-free`) vs vendor claims:**

Three arms ran sequentially on fresh copies of the same synthetic 6-service fixture
(3 tasks × 3 runs each = 9 runs/arm; `opencode run --standalone --archived --format json`):
- `codemode-off`: `opencode.json` with `"permission": {"execute": "deny"}`
- `as-installed`: default v2.5.1 (plain Code Mode ON for MCP/plugin tools, built-ins direct)
- `full-codemode`: `OPENCODE_FLAGS=full_codemode`

Tasks 1 (`inventory_sum`: 6 JSON files → per-service `timeout_ms * max_retries` + `total`)
and 2 (`deprecated_deps`: cross-reference `deprecated.json` against 6 `services/*.json`)
completed cleanly across all runs (**6/6 pass per arm, 18/18 total**). Task 3
(`rule_violations`: check 6 `src/*.py` files against `rules.json`) hit HTTP 429
`provider.free-limit` on step 2 across all 9 runs (and on a standalone 2-file repro) and is
excluded from the aggregate comparison below rather than counted as a tool failure.

| Arm (measured, Tasks 1–2, n=6 runs/arm) | Pass | Steps (med [range]) | Tool calls (exec) | Fresh input tok | Cache read tok | Total prompt tok | Output tok | Median time [range] |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `codemode-off` (`execute: "deny"`) | 6/6 | 16 (3.0 [2–3]) | 20 (0) | 68,213 | 127,744 | 195,957 | 1,583 | 6.80 s [4.82–7.81] |
| `as-installed` (plain Code Mode ON) | 6/6 | 14 (2.0 [2–4]) | 15 (0) | 53,832 (**−21.1%**) | 61,824 | 115,656 (**−41.0%**) | 1,284 (**−18.9%**) | 4.28 s [3.34–8.90] |
| `full-codemode` (`OPENCODE_FLAGS=full_codemode`) | 6/6 | 17 (3.0 [2–3]) | 11 (**11**) | 52,273 (**−23.4%**) | 81,408 | 133,681 (**−31.8%**) | 1,237 (**−21.9%**) | 5.12 s [4.70–6.65] |

- **vs `codemode-off` (measured):** Disabling `execute` pushes all non-core
  plugin/MCP/`automation_*`/`opencode_*` tools into the direct tool schema, inflating Turn-1
  fresh input from **7,125 → 11,120 tokens (+56%)** in our 1-turn probe and inflating total
  prompt tokens across Tasks 1–2 by **+69%** vs `as-installed`.
- **vs `as-installed` (measured):** `full-codemode` reduced top-level tool calls (**−26.7%**,
  11 vs 15), fresh input (**−2.9%**), and output (**−3.7%**), **but ran more steps (+21.4%,
  17 vs 14), +15.6% total prompt tokens incl. cache (133,681 vs 115,656), and +19.6% median
  wall time (5.12 s vs 4.28 s)** because the model spent an extra `execute` turn before
  finalizing.
- **Comparison with vendor benchmark (vendor-reported, not measured here):** OpenCode's
  DeepSWE announcement (113 real-repo tasks on Kimi K3.1 Pro, DeepSeek V4.1 Flash, GLM 5.3)
  reports equal pass rate, **~15% fewer steps**, and **~18% fewer tokens read** vs standard
  tool calling. Our small measured corpus confirms strong token savings from keeping *plain*
  Code Mode ON vs denying `execute`, but does **not** confirm `full_codemode` beating
  `as-installed` on small multi-file reads.

**3. Safety gate (approval granularity, bypass check, durable resume / idempotency):**
- **`execute: "deny"` escape hatch (live-probed):** With `"permission": {"execute": "deny"}`,
  `execute` was absent from the tool list, zero tool calls fired, and the model answered
  `EXECUTE_UNAVAILABLE`.
- **Per-tool deny inside `full_codemode` (source-verified + live-probed):** Snapshot-time
  filtering removes denied tools (`packages/core/src/tool.ts:627`), and inner calls still
  route through `Permission.Service` (`packages/core/src/tool.ts:512`,
  `packages/core/src/codemode/tool.ts:246`). With `"permission": {"shell": "deny"}` under
  `full_codemode`, calling `await tools.shell({ command: 'uname -s' })` threw
  `Error: Unknown tool 'shell'. Did you mean tools.automation.create?` — no shell bypass.
- **Defense-in-depth gap (live-probed):** `search({ query: "shell" })` in that same
  `shell: "deny"` session still returned **`tools.automation.create`**, which accepts a fixed
  shell command (`action.type: "shell"`). Environments restricting shell access must deny
  `automation_create` (or `automation_*`) alongside `shell`.
- **Durable resume & idempotency (source-verified at `1df3dca3`):** `Tool.durable` reconnects
  `shell` via `shellID`; `idempotent: true` permits replay of `read`; non-durable,
  non-idempotent tools (`write`, `edit`, arbitrary MCP tools) cannot detach across a suspend
  (`codemode/tool.ts:472`). The practical repeat risk is **model-level retry of a
  partially-failed script** — upstream PR `#75747` clarifies the `ran tool calls` header on
  script failure, but scripts combining side-effecting calls remain unsafe to retry blindly.

**4. Catalog `search()` failure modes (source-verified + live-probed):**
`packages/codemode/src/codemode/tool-runtime.ts` uses field-weighted **BM25 lexical search**
(`name: 3`, `namespace: 2`, `description: 1`, `namespaceDescription: 0.4`, `parameters: 0.3`,
`k1 = 1.2`, `b = 0.75`, brevity boost `0.5`, plural-only stemming, 4+ char prefix weight
`0.3`, default `limit = 10`). Live probe inside `full_codemode`:
- `search({ query: "shell" })` → `["tools.shell"]`
- `search({ query: "terminal" })` → `[]` (synonym miss)
- `search({ query: "ticket" })` → `[]` (synonym miss)
- `search({ query: "sh" })` → `[]` (`<4` char prefix miss)
- `search({ query: "" })` → `{ count: 10, remaining: 13, next: { offset: 10 } }` (pagination cap)

**5. Recommendation for `skills` OpenCode runs (pinning config):**
Keep **plain Code Mode ON (`as-installed`)**, do **not** enable `full_codemode` in `skills`
runs yet, and document `"permission": {"execute": "deny"}` as the explicit escape hatch if a
future OpenCode release flips `full_codemode` on by default before it is re-measured on
Claude/Codex-class models. Where shell execution must be blocked, deny both `"shell"` and
`"automation_create"`.

## Test design

**2026-08-23 plumbing baseline:**
- **Task/corpus:** this repository (`mattbutlerengineering/ai-tooling`) plus a two-skill
  scratch directory separating `.claude/skills/` and `.agents/skills/`.
- **Baseline:** the assertions in `CLAUDE.md` (binary resolution, single wall-clock smoke run).
- **Metric:** binary resolution + 1 wall-clock reading (this part alone was `RUN`).

**2026-12-24 Code Mode A/B (#929):**
- **Task/corpus:** synthetic 6-service fixture (`services/{auth,billing,cache,notify,queue,search}.json`,
  `deprecated.json`, `rules.json`, `src/{alpha..zeta}.py`), fresh copy per run.
  Tasks 1 (`inventory_sum`) and 2 (`deprecated_deps`) completed cleanly across all 3 runs ×
  3 arms (n=6 runs/arm); Task 3 (`rule_violations`) hit `provider.free-limit` (HTTP 429) on
  step 2 across all 9 runs and a standalone repro and is reported honestly as excluded.
- **Baseline:** `codemode-off` (`opencode.json` with `"permission": {"execute": "deny"}`).
  Treatments: `as-installed` (default plain Code Mode) and `full-codemode`
  (`OPENCODE_FLAGS=full_codemode`).
- **Metric:** exact binary JSON/string oracle pass rate (`k/N`), steps, top-level tool calls
  (`execute` vs direct), fresh input / cache-read / total prompt / output tokens, wall-clock
  median + range (`N = 3` runs per task per arm per `measurement-protocols.md`).
- **Model/harness:** `opencode v2.5.1`, `opencode/deepseek-v4.1-flash-free`, `--standalone
  --archived --format json`.
- **Reproduce:** `OPENCODE_FLAGS=full_codemode opencode run --standalone --archived --format json --model opencode/deepseek-v4.1-flash-free "<prompt>"`
  (vs default and vs `{"permission":{"execute":"deny"}}` in `opencode.json`).

## What worked

- **Coexists with Claude Code — measured, not assumed.** This repo runs both harnesses off one
  set of source files and both resolve the same agents, skills and instructions. A second
  harness is a real option, not a migration.
- **The headless HTTP surface is the differentiator.** `serve` + `GET /skill|/command|/config`
  turns "is my agent config actually loaded?" into a scriptable question. Nothing in the Claude
  Code surface answers that from outside a session, and it is what let every claim above be
  checked instead of trusted.
- **Discovery is generous about layout.** Two skill homes, project-local and global agents,
  and project commands all resolve without configuration beyond `opencode.json`.
- **Multi-provider is real.** 11 native provider integrations plus a hosted gateway; the
  default free model answered a one-shot correctly in 7 s at no cost.
- **Config is strict and self-documenting.** A built-in `customize-opencode` skill ships in the
  binary and points at the published JSON Schema; opencode refuses to start on invalid config
  rather than silently ignoring a bad field.

## What didn't work or surprised us

- **The previous review's central claim was wrong.** It read *"Not a complement to Claude Code:
  OpenCode replaces Claude Code entirely… You run one or the other, not both"*, and declined to
  run the tool because *"switching away from Claude Code for the test would be disruptive."*
  Both halves are refuted above: the harnesses coexist in this tree, and `opencode run` is
  headless, so testing it never required switching anything. The premise that blocked the
  hands-on run was itself the thing that most needed testing.
- **The local install drifts silently.** 1.17.20 here against v1.18.21 upstream — 1 minor and
  ~1 month behind, with nothing in the repo watching it. Any harness-behaviour claim in
  `CLAUDE.md` is pinned to whatever version last happened to be installed.
- **Skill discovery reports the symlink path, not the target.** `find-skills` comes back as
  `.claude/skills/find-skills/SKILL.md` even though the file lives in `.agents/skills/`. Harmless
  here, but it means a location field cannot be used to prove which home a skill was found in —
  which is precisely why claim 3 needed a controlled probe.
- **Two agent namespaces bleed together.** 11 globally installed `gsd-*` agents show up in this
  project's `agent list` with no scoping marker beyond `(all)`, so a project's agent surface is
  whatever the machine happens to have installed.
- **7K+ open issues and Effect-TS throughout** — the contribution barrier and triage backlog
  noted in the earlier review both still stand; neither was re-measured.

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | neutral | Same models, same SKILL.md format; 6/6 pass across all 3 arms on Tasks 1–2 (`opencode v2.5.1`, `deepseek-v4.1-flash-free`); Task 3 hit free-tier HTTP 429 |
| Speed | + | Plain Code Mode (`as-installed`) beat `codemode-off` (median 4.28 s vs 6.80 s, −12.5% steps); `full_codemode` trailed `as-installed` (5.12 s, +21.4% steps) |
| Maintainability | + | One source file per artifact serves both harnesses (agents, skills, hooks-as-plugins) — measured, not designed-for |
| Safety | + | `execute: "deny"` disables Code Mode and `shell: "deny"` strips `tools.shell` inside `execute` (live-probed); however `tools.automation.create` remains searchable (`action.type: "shell"`), and partially-failed scripts need careful retry handling |
| Cost Efficiency | + | Plain Code Mode cut fresh input −21.1% and total prompt tokens −41.0% vs `codemode-off` (Turn-1 schema 7.1K vs 11.1K); `full_codemode` used +15.6% total prompt tokens vs `as-installed` on Tasks 1–2 |
| Verifiability | + | `serve` exposes skill/command/config resolution over HTTP, and `--format json` emits per-step token counts and nested `toolCalls` metadata |

## Verdict

**CONDITIONAL** — adopt-if: you want a **second, scriptable harness** beside Claude Code
rather than a replacement for it — specifically, if you need non-Anthropic providers, or you
want agent/skill/command resolution to be checkable from outside a session (`serve` +
`GET /skill|/command|/config`).

For **Code Mode (#929)** specifically: keep **plain Code Mode ON (`as-installed`)** — it cut
total prompt tokens **−41.0%** and fresh input **−21.1%** vs denying `execute` with zero
loss in accuracy (6/6). **DEFER `full_codemode`** for `skills` pipeline runs: on our
measured 2-task suite (`opencode v2.5.1`, `deepseek-v4.1-flash-free`) it added +21.4% steps,
+15.6% total prompt tokens, and +19.6% median latency vs `as-installed`, and `search()` is
purely lexical BM25. Keep `"permission": {"execute": "deny"}` documented as the escape hatch
so a future upstream default flip cannot silently change `skills` runs, and deny
`"automation_create"` alongside `"shell"` whenever shell execution must be blocked.

Upgraded from `RUN` to `MEASURED` on 2026-12-24 (holding verdict at `CONDITIONAL`: Task 3 hit
free-tier HTTP 429, no Claude/Codex-class model was tested, and `full_codemode` remains
experimental upstream).

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [opencode](https://github.com/anomalyco/opencode) | platform | Open source coding agent, 11 providers, headless `serve` surface (200K stars) | Want an open source second harness whose agent/skill config is checkable from a script | OpenHands, goose |
