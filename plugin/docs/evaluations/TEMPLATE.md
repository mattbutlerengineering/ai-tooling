# Evaluation: {Tool Name}

**Repo:** [{owner}/{repo}](https://github.com/{owner}/{repo})
**Stars:** {count} | **Last updated:** {date} | **License:** {license}
<!-- STAR CONVENTION (#256/#261). Every eval DECLARES a **Stars:** value; what it declares
     depends on what the file is about, because a single number is only meaningful for a
     single subject:
       one tool          -> its star count (the case above; 482 evals).
       named contenders  -> one figure per contender, in the order of the **Contenders:**
                            (or arms) line, e.g. "codegraph 64,594 · serena 27,562".
                            Collapsing a head-to-head into one number would pick a winner
                            before the eval does.
       no single subject -> `n/a` WITH THE REASON: a protocol doc has no repo, a landscape
                            survey has no fixed contender set, a scan report is about its
                            subject's output rather than its popularity.
     The absence is DECLARED, never merely missing — the same rule as `**Last triaged:**`
     (never backfilled) and the detectors' "0 records, not 0 findings". A blank field and an
     inapplicable one look identical; a declared `n/a` distinguishes them.
     ENFORCED by `check-stars.py --check`, which runs inside `make check` (#377). It gates
     PRESENCE only, never the value: a check that demanded a number would fail every
     legitimately-`n/a` file and pressure you into inventing a figure, which is what this
     convention exists to prevent. A reasonless `n/a` is printed as a note, not a failure.
     Figures come from `repo-metadata.json` (refresh-metadata.py), not from a fresh manual
     lookup, so they carry that cache's fetch date. -->
**Last verified:** {YYYY-MM-DD}  <!-- the date you last checked this eval against reality; staleness sweep (audit-evals.py --staleness) flags evals older than their category threshold -->
<!-- OPTIONAL next line: **Last triaged:** {YYYY-MM-DD} — add it only for a lead the triage
     lane actually looked at. Its ABSENCE is meaningful: this lead has never been examined.
     Never backfill it; a date here asserts someone looked, which is the claim detector B
     exists to catch. triage.py sinks stamped leads within their band so each pass surfaces
     fresh ones. An unattended bulk pass also appends an HTML-comment marker reading
     "triaged: bulk" to that line, after which detector Q forbids the eval any verdict
     stronger than SKIP (eliminate-only). A human who exercises the tool removes the marker,
     and says so under "How we tested it", before writing a stronger verdict. -->
**Dev loop stage:** {Plan | Implement | Verify | Review | Ship | Reflect}
**Layer:** {Process | Tooling | Infrastructure}
**Agents / harnesses:** {agnostic | claude, codex, agy, opencode, omp, other}
<!-- MULTI-AGENT FLEET (ADR-0007, #898). Active fleet tokens:
       claude   (Claude Code)
       codex    (OpenAI Codex CLI)
       agy      (Antigravity)
       opencode (OpenCode)
       omp      (oh-my-pi)
       other    (e.g., Pi, Gemini CLI, Cursor, Amp)
     Use `agnostic` for standalone CLIs/libraries/protocols that work identically from any agent.
     Required for new evaluations; existing evals are not retrofitted. -->

---

## What it does

{One-liner from the catalog, then a paragraph explaining the mechanism — what actually happens when you invoke it, not marketing copy.}

## How we tested it

**Evidence:** {MEASURED | RUN | REVIEW | SOURCE-ONLY}

> **Choosing a value** — the `Evidence` field records *how hard we looked*, separate from the verdict (*what we concluded*). Pick the strongest one that is honestly true:
> - `MEASURED` — ran it hands-on **and** captured metrics (token deltas, latency, A/B accuracy, counts) under a protocol from [`measurement-protocols.md`](measurement-protocols.md) — a with/without delta on a disclosed task, not an n=1 smoke run.
> - `RUN` — executed it hands-on, but no formal metrics (smoke test, exercised the CLI/flow).
> - `REVIEW` — read the docs/source carefully, did **not** run it (needs an API key, heavy infra, untrusted install).
> - `SOURCE-ONLY` — catalog-inferred from repo metadata (stars/README/license); not opened in depth.
>
> This must agree with the honesty disclosure below: a `REVIEW` or `SOURCE-ONLY` value requires the "not run hands-on" disclaimer. `audit-evals.py --evidence` reports the distribution (report-only for now).

{Describe the actual hands-on usage. What project did you run it on? What commands did you execute? What was the input and what came back? This section must contain evidence of real usage, not README paraphrasing.}

> **Honesty rule (checked by `audit-evals.py`):** if you did NOT actually run the tool, say so plainly — open this section with a disclaimer like "**Source-grounded review — not run hands-on**" and explain why (needs an API key, heavy infra, untrusted install, etc.). Never invent a run, specific metrics, or example outputs; a fabricated run is worse than an honest review. Quote any vendor benchmark as the vendor's, not as measured. Verify every install command resolves (npm/PyPI/crates/GitHub) before publishing — a wrong install command is a dead giveaway the tool was never run.

## Test design

> Required for MEASURED evals; recommended for RUN. See [`measurement-protocols.md`](measurement-protocols.md) for the per-signal method (Correctness/Speed measured with-vs-without; Maintainability/Safety as named-criteria rubrics).

- **Task/corpus:** {the fixed, disclosed input — the task set / corpus, named so the run is reproducible}
- **Baseline:** {what "without the tool" means here — the arm you compare against}
- **Harness(es) tested:** {which agent(s)/harness(es) ran the treatment & baseline — e.g. `claude`, `codex`, `agy`, `opencode`, `omp`, or standalone CLI; hold harness constant across with/without arms}
- **Metric:** {pass-rate (k/N) / wall-clock / tokens / counts — per the protocol}
- **Reproduce:** {the command(s) to re-run this measurement}

### Test design — skills (required when Type is skill or plugin)

A skill's value is a *change in agent behaviour*, not a CLI you can run — so measure both dimensions the way Anthropic's `skill-creator` does (see [issue #38](https://github.com/mattbutlerengineering/ai-tooling/issues/38)):

- **Triggering:** {should-fire prompts k/N; shouldn't-fire prompts k/N — does the skill's `description` fire on the right prompts and *not* the wrong ones? Skills tend to *under*-trigger. Measure via `skill-creator/scripts/run_eval.py` (`claude -p`) or a balanced hand-judged should/shouldn't-trigger prompt set.}
- **Output A/B:** {a **with-skill vs baseline A/B** — same prompt, skill on vs off; report token/latency deltas and an explicit accuracy check. For a deterministic skill with a quantitative claim, apply its `SKILL.md` rules by hand and count tokens with `tiktoken` (cheap, reproducible — see `caveman.md`); for non-deterministic skills, compare outputs qualitatively.}
- **Not run?** say so plainly — the honesty rule above applies unchanged; a not-run skill review must still disclose it.

```
{Paste the actual command(s) you ran — or, for a not-run review, the documented install/usage clearly labeled as such}
```

## What worked

- {Concrete positive finding from hands-on testing}
- {Another}

## What didn't work or surprised us

- {Concrete negative finding or unexpected behavior}
- {Another}

## Agent / harness compatibility

> Required for new evaluations ([ADR-0007](https://github.com/mattbutlerengineering/ai-tooling/blob/main/docs/adr/0007-multi-agent-harness-evaluations.md)); not retrofitted onto existing evals. Distinguish what the tool *supports* from what we *actually tested* — never mark a harness `yes` under "Tested here?" without running it there.

| Agent / harness | Support | Integration / lock-in | Tested here? |
|-----------------|---------|-----------------------|--------------|
| Claude Code (`claude`) | {native / partial / none / agnostic} | {plugin, hook, skill, MCP, CLI, or lock-in note} | {yes / no} |
| Codex (`codex`) | {native / partial / none / agnostic} | {AGENTS.md, skill, MCP, CLI, or lock-in note} | {yes / no} |
| Antigravity (`agy`) | {native / partial / none / agnostic} | {skill, plugin, hook, MCP, CLI, or lock-in note} | {yes / no} |
| OpenCode (`opencode`) | {native / partial / none / agnostic} | {plugin, agent, skill, MCP, CLI, or lock-in note} | {yes / no} |
| OMP (`omp`) | {native / partial / none / agnostic} | {extension, skill, MCP, CLI, or lock-in note} | {yes / no} |
| Other agents | {e.g., Pi, Gemini CLI, Cursor, Amp — or n/a} | {standard MCP / portable skill / standalone CLI / none} | {yes / no} |

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | {+/-/neutral} | {one sentence} |
| Speed | {+/-/neutral} | {one sentence} |
| Maintainability | {+/-/neutral} | {one sentence} |
| Safety | {+/-/neutral} | {one sentence} |
| Cost Efficiency | {+/-/neutral} | {one sentence} |
| Verifiability | {+/-/neutral} | {one sentence — does this make its own output easier or harder to check?} |

## Verdict

**{ADOPT | CONDITIONAL | SKIP | DEFER | discovery-log}**

{2-3 sentences explaining the verdict. ADOPT = use in all projects. CONDITIONAL = use when {specific condition}. SKIP = evaluated and rejected. DEFER = promising but blocked by {reason}, re-evaluate after {trigger}.}

Weigh single-harness lock-in explicitly when choosing `ADOPT` vs `CONDITIONAL` across a multi-agent fleet (`claude`, `codex`, `agy`, `opencode`, `omp`, and other agents).

If the tool was never exercised — `Evidence` `REVIEW`/`SOURCE-ONLY`, and its `COMPARISON.md`
row reads `discovery-log` — the headline is **`discovery-log — tentative read`**, not a
verdict word. ADR-0005 grants `CONDITIONAL` only to a tool we actually ran or one carrying
a genuine `adopt-if:` condition; borrowing it for a lead makes a section titled `## Verdict`
announce a verdict the eval hasn't earned (#324). Detector T (`--lead-headlines`) reports
any that regrow.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [{name}]({url}) | {type} | {description} | {problem} | {overlaps} |

The mirror stays **five columns**. `CATALOG.md` gained a sixth (`Ships inside`, #343),
but that cell is a fact about the *catalog's* queue — which rows are independent leads —
not about the tool, and copying it here would restate a fact with no generator behind it,
which is exactly the drift detector U already reports across these ~520 mirrors (#345).
Table width is derived from each table's own header, so a five-column mirror is valid;
widen this one only if you also add the header cell.
