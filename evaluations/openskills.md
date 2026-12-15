# Evaluation: openskills

**Repo:** [numman-ali/openskills](https://github.com/numman-ali/openskills)
**Stars:** 10,446 | **Last updated:** 2026-01-18 (v1.5.0) | **License:** Apache-2.0
**Last verified:** 2026-06-22  <!-- backfilled from last git edit; not a hands-on re-check -->
**Last triaged:** 2026-12-15  <!-- triaged: bulk -->
**Dev loop stage:** Implement (sits beside the inner loop — installs/distributes skills agents load while working; does not change how a skill behaves)
**Layer:** Infrastructure (skill installation + a load shim around the agent CLI)

---

## What it does

Catalog one-liner: "Universal skills loader — installs SKILL.md to any agent (Claude Code, Cursor, Codex, Aider)." OpenSkills is a single npm CLI (`npx openskills …`, Node 20.6+) that takes Anthropic's `SKILL.md` format — the exact `name`/`description` frontmatter + progressive-disclosure body that Claude Code ships — and makes it usable by any agent that can read an `AGENTS.md` file, not just Claude Code.

The mechanism has two halves. **Install/distribute:** `openskills install <source>` pulls skills from the Anthropic marketplace (`anthropics/skills`), any public/private GitHub repo, or a local path, into a skills directory — project-local `./.claude/skills/` by default, `~/.claude/skills/` with `--global`, or `./.agent/skills/` with `--universal` to avoid colliding with Claude Code's own plugin marketplace. `update`/`remove`/`manage`/`list` round out lifecycle management, and installs record their source so `update` can refresh from git. **Load shim:** `openskills sync` writes the *exact same* `<available_skills>` XML block that Claude Code injects into its system prompt, but into your `AGENTS.md` (between `SKILLS_TABLE_START/END` markers). The catch is the invocation contract: where Claude Code natively loads a skill via its built-in `Skill("name")` tool, OpenSkills tells the agent to shell out — `npx openskills read <name>` — which prints the skill body plus a base directory for bundled resources. So for non-Claude-Code agents, OpenSkills *is* the progressive-disclosure runtime; for Claude Code itself, the native skills system already does this, and OpenSkills is mainly an installer/source-manager that happens to also emit an AGENTS.md table.

Architecturally this is the **lightweight, headless, CLI counterpart** to the catalog's two skill-portability peers: skills-manage (a Tauri *desktop GUI* doing central-library symlink installs across 28 platforms) and capa (a `capabilities.yaml` package manager that fans out the *full* primitive set — skills + rules + sub-agents + hooks + MCP — into each editor's native format). OpenSkills is deliberately narrower than both: it moves **only skills**, via files and a CLI, with no server, no DB, no GUI, no MCP. Its FAQ explicitly argues against MCP for this ("skills are static instructions + resources → no server required").

## How we tested it

**Evidence:** REVIEW

**Partially hands-on** (the loader contract was exercised live; the GitHub-install path was deliberately not run — see below), plus the repo/README/registry review for maturity and overlap context.

Ran the actual CLI (`npx openskills`) and exercised the three loader commands that constitute its agent-facing contract:

```bash
# list — discovers installed skills and labels their scope
npx openskills list
#   -> e.g. "find-skills (project)", "accessibility (global)" — reads .agent/skills/, ~/.agent/skills/, .claude/skills/, ~/.claude/skills/

# read — the progressive-disclosure load shim (authored a local .agent/skills/greet/SKILL.md)
npx openskills read greet
#   -> prints "Base directory: .../.agent/skills/greet" + the full SKILL.md body  (verified)

# sync — writes the AGENTS.md load block
npx openskills sync --yes
#   -> "Created AGENTS.md ... Added skills section (54 skill(s))"
```

`sync` produced the **exact `<skills_system>` / `<available_skills>` XML** the eval describes, with a `<usage>` block instructing the agent to invoke `npx openskills read <name>`, and each `<skill>` tagged `<name>`/`<description>`/`<location>` (my local `greet` showed `<location>project</location>`). The `read` precedence (`.agent/skills/` project-universal → `~/.agent/skills/` global-universal → `.claude/skills/` → `~/.claude/skills/`) is exactly the documented order. So the **load shim is verified end-to-end**, not just read from the README.

**Did NOT run `openskills install <github-source>`** — installing skills from an arbitrary external repo executes untrusted external instructions/content, and the agent sandbox's auto-mode classifier correctly blocked it without explicit user authorization. That is itself a useful finding: the *load* side is plain-file/CLI and safe to exercise, but the *install* side pulls and lands third-party content and should be treated as a trust decision.

Maturity/overlap signals were pulled via the GitHub/npm APIs (10,446 stars, Apache-2.0, created 2025-10-26, last pushed 2026-01-18, 2 contributors, ~19K npm downloads/mo); none were invented.

## What worked

- **Right primitive at the right weight.** A single `npx`-runnable CLI that installs SKILL.md from marketplace / GitHub / local / private-git into a versionable, project-local `.claude/skills/` (or `.agent/skills/`) folder is exactly the scriptable, CI-friendly, headless install path that skills-manage's desktop GUI lacks. `-y/--yes` for CI and `-o` for custom output show it's built for automation, not just interactive use.
- **Exact format fidelity to Anthropic's spec.** It reuses Claude Code's `SKILL.md` frontmatter and reproduces the literal `<available_skills>` XML, so a skill authored for Claude Code drops into any AGENTS.md-reading agent unchanged. No lowest-common-denominator translation layer.
- **Genuinely solves portability for the cross-editor case.** The `read`-shim is the clever bit: it gives Cursor/Windsurf/Aider/Codex real progressive disclosure (load the one-line description always, fetch the full body only on `openskills read`) — the context-hygiene benefit that makes skills worth using, delivered to agents that have no native skills system.
- **Strong adoption and honest scoping.** 10.4K stars, 661 forks, ~19K npm downloads/month and ~4.6K/week — by far the most-adopted of the three skill-portability tools (vs skills-manage 2K stars, capa 284). Apache-2.0, post-1.0 (v1.5.0), explicit "Not affiliated with Anthropic" disclaimer, and a clear FAQ rationale for *not* being an MCP server.
- **Low lock-in.** Skills land as plain files in standard directories the tools already read; stopping use leaves your `.claude/skills/` intact. No DB, no running server, no credentials at rest (private-repo installs use your existing git auth, not a stored PAT).

## What didn't work or surprised us

- **It is a distribution/load layer, not a dev-loop quality tool.** Like skills-manage, it changes *which skills are installed where* and *how an agent loads them* — it does not author, improve, test, review, or reason about skill content. The actual quality lever (what the SKILL.md says) lives elsewhere (skill-creator, write-a-skill). In this catalog's framework — tools that move quality signals *inside* the loop — its surface area is thin.
- **For a Claude-Code-primary user, most of the value evaporates.** Claude Code already installs skills (plugins/marketplace) and loads them natively via the `Skill` tool with the same `<available_skills>` block. Running `openskills` against Claude Code mainly buys you a git-sourced installer and an AGENTS.md table you may not need. The `read`-shim's whole reason to exist — giving non-CC agents progressive disclosure — is redundant where the native skills system runs. The portability payoff is real only if you *also* drive Cursor/Codex/Aider/Windsurf from the same skills.
- **The `read` invocation contract is a soft handshake, not enforcement.** Whether a non-CC agent actually shells out to `npx openskills read <name>` at the right moment depends on it obeying the AGENTS.md instructions — there's no tool-call guarantee like Claude Code's native `Skill`. Reliability across agents will vary; this is inherent to the "instructions in a markdown file" approach and not independently verified here.
- **Maintenance has gone quiet.** Created 2025-10-26, but **last pushed 2026-01-18 — ~5 months stale as of this evaluation**, with only 2 contributors and 43 open issues. Adoption is excellent and it's post-1.0, but the bus factor and the commit gap are real risks for something you'd standardize a skill pipeline on. (Contrast capa: 284 stars but ~weekly releases.)
- **API license metadata quirk.** GitHub's API returns `NOASSERTION`; the repo's `LICENSE` file and README both clearly state Apache-2.0. Cosmetic, but noted for accuracy.

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | neutral | Does not alter agent reasoning, prompts, or skill content — `openskills read` yields the same SKILL.md body the tool would load if installed by hand |
| Speed | + (situational) | One `npx` command to install + `sync` across agents, CI-friendly with `-y`; only pays off when managing skills across more than one editor |
| Maintainability | + (situational) | Project-local, versionable skill files + git-sourced `update` reduce skill drift across editors; for single-editor CC use it adds an AGENTS.md table you may not need |
| Safety | neutral / + | No stored credentials, no server, no DB; private installs reuse existing git auth — cleaner posture than skills-manage's plaintext PAT. The `read`-shim's load reliability is unenforced |
| Cost Efficiency | + (claimed by design) | Progressive disclosure (description always, body on demand) keeps context lean for non-CC agents; free, no token cost of its own. Not independently measured |

## Verdict

**discovery-log — tentative read**

OpenSkills is the best-built and most-adopted of the catalog's three skill-portability tools, and it earns a clearly better verdict than the GUI skills-manage (SKIP) for a structural reason: it is the lightweight, headless, scriptable, version-controlled CLI that skills-manage's desktop binary is not — no unsigned binary, no SQLite store, no plaintext PAT, just `npx` against plain files in directories the tools already read. The calibration eval for skills-manage explicitly named openskills as the peer that "delivers the cross-editor portability without a native binary," and that holds up. Its one real differentiator over capa is the `read`-shim that brings genuine progressive disclosure to non-Claude-Code agents.

It lands at CONDITIONAL rather than ADOPT for the same scope reason capa did: **the core pain it solves is multi-editor.** For a Claude-Code-primary user, Claude Code already installs and natively loads skills via the `Skill` tool with the identical `<available_skills>` block — so openskills mostly adds a git-sourced installer and an AGENTS.md table you don't strictly need, and the `read`-shim is redundant where the native skills runtime runs. **Adopt when** you drive two or more agents (Claude Code + Cursor/Codex/Aider/Windsurf) from one shared set of SKILL.md skills and want a single, versionable, CI-friendly installer + cross-agent load shim. **Skip if** you're single-editor Claude Code: the native skills system covers it, and openskills is an indirection over files the agent already consumes directly. Note the maturity caveat — strong adoption (10.4K stars, ~19K npm downloads/mo) but ~5 months since the last commit with only 2 contributors; re-check activity before standardizing a team pipeline on it.

Versus neighbors: **skills-manage** is the GUI install side (SKIP — desktop binary, weaker posture); **capa** is broader (skills + rules + sub-agents + hooks + MCP from one yaml, CONDITIONAL) but moves more machinery; **openskills** is the narrow, file-and-CLI, skills-only middle ground with the strongest adoption and the unique non-CC `read`-shim. For *authoring* skills (the actual quality lever it does not touch), pair with **skill-creator** / **write-a-skill**.

## Triage note

Left at `discovery-log`, not SKIPped — the adopt-when condition its eval names is one this repo
plausibly meets. The eval holds it below ADOPT "for the same scope reason capa did: **the core pain
it solves is multi-editor** … Adopt when you drive two or more agents from one shared set of
SKILL.md skills."

This repo drives exactly two: Claude Code and opencode are both supported harnesses (ADR-0002). The
rest of what this note used to say about that was wrong in every particular, and #473 measured it
(the corrected version is kept rather than deleted, because the claim is what made this lead look
un-served):

- It said the two skill homes are *"kept in step by a hand-made symlink and a sync script."* There is
  **no sync script** — `sync-plugin-docs.sh` syncs `plugin/skills/` → `skills/`, a different pair —
  and nothing in the `Makefile`, CI, the hooks or the opencode plugins touches these two directories.
- They are not *kept in step* at all, and do not need to be. Asking opencode 1.17.20 directly
  (`GET /skill?directory=…`) returns all four project skills, three from `.claude/skills/` and one
  from `.agents/skills/` — the `+` in ADR-0002 is a **union of two auto-discovered homes**, not a
  mirror.
- The symlink is not hand-made. `1daecae` added `.agents/skills/find-skills/` and `skills-lock.json`
  in one commit: it is the *"symlink-by-default"* behaviour of
  [`vercel-labs/skills`](https://github.com/vercel-labs/skills) (`npx skills`).

So the *"versionable CLI installer"* this note called "the shape of a real answer" is a tool the repo
**already runs**, with its lockfile committed at the root — and openskills' own catalog row did not
cite it, so the incumbent contributed zero `overlap_pressure`. That citation is added now.

The band claim was wrong too: `triage.py` bands this **P2 challenger** (score 18.5625, pressure 5),
not P0, and the incumbent it resolves against is `skill-creator` — which this eval says to *pair*
with, not replace. Still left at `discovery-log`: the honest open question is now narrower and
sharper — whether openskills beats the `npx skills` installer already in the tree, which is a
question you answer by settling that lead first.

Note: `license: NOASSERTION` on the metadata record — GitHub could not parse the LICENSE, which
never disposes a lead on its own. Read the actual file before installing.

Re-examined 2026-09-16 (5-oldest-untriaged pass): reasoning still holds, not newly dominated
by a STACK incumbent.

Re-examined 2026-09-21 (5-oldest-untriaged pass): reasoning still holds, not newly dominated
by a STACK incumbent.

Re-examined 2026-09-25 (5-oldest-untriaged pass): reasoning still holds, not newly dominated
by a STACK incumbent.

Re-examined 2026-10-02 (5-oldest-untriaged pass): reasoning still holds, not newly dominated
by a STACK incumbent.

Re-examined 2026-10-14 (5-oldest-untriaged pass): reasoning still holds, not newly dominated
by a STACK incumbent.

Re-examined 2026-11-16 (daily discovery pass): reasoning still holds — openskills vs. the
already-vendored `npx skills` (`vercel-labs/skills`) remains the open question, not newly
settled.

_Triaged 2026-08-04 by the P2 challenger band ([#263](https://github.com/mattbutlerengineering/ai-tooling/issues/263)); re-stamped 2026-09-16, 2026-09-21, 2026-09-25, 2026-10-02, 2026-10-14, 2026-11-16, 2026-12-15._

**Re-triaged 2026-12-15 (5-oldest-untriaged pass):** no change — still CONDITIONAL-shaped at
REVIEW evidence (multi-editor adopt-when), not a bulk-lane call; left at `discovery-log`.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [openskills](https://github.com/numman-ali/openskills) | tool | Universal skills loader — one CLI installs Anthropic SKILL.md to any agent (Claude Code, Cursor, Codex, Aider) and emits the AGENTS.md `<available_skills>` block (10K stars) | Skills are editor-specific; need a universal, scriptable installer + load shim that works across all AI editors | refly, skill-creator, vercel-labs/skills, skills-manage (GUI install side), capa (broader config fan-out) |
