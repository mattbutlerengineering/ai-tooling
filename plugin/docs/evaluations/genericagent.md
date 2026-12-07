# Evaluation: GenericAgent

**Repo:** [lsdefine/GenericAgent](https://github.com/lsdefine/GenericAgent)
**Stars:** ~13,000 | **Last updated:** 2026-06-20 | **License:** MIT
**Last verified:** 2026-06-22  <!-- backfilled from last git edit; not a hands-on re-check -->
**Last triaged:** 2026-12-07  <!-- triaged: bulk -->
**Dev loop stage:** Implement
**Layer:** Tooling

---

## What it does

A minimal, self-evolving autonomous agent framework. The pitch is radical smallness plus growth: a ~3K-line **seed** with **9 atomic tools** and a ~100-line agent loop that **grows a skill tree** toward full-system control over time, while claiming ~6× lower token consumption than comparable agents.

Mechanically, instead of shipping a large fixed toolset, GenericAgent starts from a tiny seed and a handful of atomic primitives, then evolves its own higher-level skills (a growing skill tree) as it works — accumulating capability rather than having it all hand-coded. The minimal core (~100-line loop) is meant to be fully understandable end-to-end, and the token-efficiency claim is a central selling point.

## How we tested it

**Evidence:** REVIEW

Architecture review against the README (3K-line seed, 9 atomic tools, ~100-line loop, skill-tree self-evolution, ~6× token-efficiency claim). Confirmed the minimal-core + self-evolving design. Note the README carries unusual commercial-partner/authorized-source notices ("GitHub + gaagent.ai only; DintalClaw is the sole authorized commercial partner") — worth awareness, though the OSS repo itself is MIT. The 6× efficiency figure is the project's own claim. Not run live, so condition-gated.

```bash
gh api repos/lsdefine/GenericAgent --jq '{stars:.stargazers_count,license:.license.spdx_id,pushed:.pushed_at}'
gh api repos/lsdefine/GenericAgent/readme --jq '.content' | base64 -d
```

## What worked

- **Tiny, understandable core.** A ~100-line agent loop + 9 atomic tools you can read end-to-end is appealing for learning, auditing, and customizing — the opposite of a black-box framework.
- **Self-evolving skill tree.** Growing capability from a seed (vs. hand-coding every tool) is a genuinely interesting design, conceptually aligned with skill-learning memory systems (ACE/evolver).
- **Token-efficiency focus.** If the ~6× claim holds, lower token consumption is a real cost advantage for long-running agents.

## What didn't work or surprised us

- **Self-reported efficiency.** The 6× token figure is unverified — validate on your own tasks.
- **Self-evolution risk.** An agent that grows its own skills can also accumulate bad/unsafe skills; review what it adds to the skill tree.
- **Promotional README notices.** The "sole authorized commercial partner" framing is unusual for an OSS project — note it, though the code is MIT.

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | neutral | Depends on the model and evolved skills |
| Speed | + | Minimal loop; claims ~6× lower token consumption |
| Maintainability | + | ~100-line core is auditable and customizable |
| Safety | - | Self-evolving skill tree can accumulate unreviewed capabilities |
| Cost Efficiency | + | Token-efficiency focus (claimed ~6×) cuts long-run cost |

## Verdict

**discovery-log — tentative read**

Interesting for those who want a tiny, transparent, self-evolving agent core to understand, audit, and extend — rather than a heavyweight framework — with a token-efficiency emphasis. Validate the 6× claim on your tasks and review the skills it evolves (self-evolution is a safety surface). Note the unusual commercial-partner notices despite the MIT code. A compelling base for tinkerers; treat the efficiency and self-evolution claims as unverified until tested.

## Triage note

Left at `discovery-log`. MIT, ★13.7K, pushed 2026-08-03.

Not really a member of the CLI cluster: it is a **tiny self-evolving agent core** meant to be read and
extended, not a harness to adopt. Two things in its eval are worth keeping visible rather than
disposing. First, self-evolution is a **safety surface** — an agent that writes its own skills needs
those skills reviewed, which is a real Safety note this catalog should not lose. Second, the eval flags
"unusual commercial-partner notices despite the MIT code", which is a licensing ambiguity distinct from
the `NOASSERTION` cases in this slice: here GitHub parses MIT cleanly and the *repo text* adds
conditions. Worth a read of the actual notices before anyone relies on the MIT record.

The 6× token-efficiency claim is unverified and is exactly the shape detector `--savings-claims`
tracks.

_Triaged 2026-08-04 by the P3 backlog band ([#268](https://github.com/mattbutlerengineering/ai-tooling/issues/268))._

**Re-triaged 2026-12-07 by the daily discovery-and-triage pass (5-oldest-untriaged):** no change —
still none of `gptme`/`ACE`/`evolver`/`oh-my-pi` is a STACK pick, so this stays off the P2 mechanism;
the self-evolution safety note and the unverified 6× token claim still stand. Left at `discovery-log`.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [GenericAgent](https://github.com/lsdefine/GenericAgent) | harness | Minimal self-evolving autonomous agent framework (MIT, ★13K) — grows a skill tree from a ~3K-line seed (9 atomic tools, ~100-line agent loop) toward full-system control while claiming ~6× lower token consumption | Want a tiny, transparent, self-evolving agent core you can understand end-to-end that improves its own skills over time | gptme, ACE, evolver, oh-my-pi |
