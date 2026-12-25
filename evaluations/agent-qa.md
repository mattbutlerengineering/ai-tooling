# Evaluation: agent-qa

**Repo:** [vostride/agent-qa](https://github.com/vostride/agent-qa)
**Stars:** 848 | **Last updated:** 2026-12-23 (pushed) | **License:** ⚠️ FSL-1.1-ALv2 (source-available; converts to Apache-2.0 after 2 years per release)
**Last verified:** 2026-12-23
**Last triaged:** 2026-12-24  <!-- triaged: bulk -->
**Dev loop stage:** Verify
**Layer:** Tooling

---

## What it does

Natural-language web and mobile QA test harness with execution memory and self-healing runs (`agent-qa` CLI on npm, plus web, Android, and iOS runtime packages, dashboard, MCP server, and skills). Tests describe user journeys in plain language; `memidex` stores facts and working procedures as reviewable files in the repository so subsequent runs can reuse learned step observations and retire stale knowledge.

## How we tested it

**Evidence:** REVIEW

**Source-grounded inspection — NOT installed and NOT run hands-on.** Verified repository metadata, README, LICENSE text, and npm package availability (`agent-qa@0.3.15`) via `gh api` and `npm view` on 2026-12-23 following catalog-lead submission #569. Published AndroidWorld / AppControlBench scores are vendor-reported and were not independently reproduced here.

```bash
gh api repos/vostride/agent-qa --jq '{full_name,stars:.stargazers_count,license:(.license.spdx_id // "none"),pushed:.pushed_at[0:10],archived}'
# vostride/agent-qa · 848 stars · NOASSERTION (FSL-1.1-ALv2) · pushed 2026-12-23 · archived: false
npm view agent-qa version
# 0.3.15
```

## What worked

- **Multi-surface scope with reviewable memory.** Covers web, Android, and iOS under one CLI/MCP/skill surface, storing learned procedures (`memidex`) as reviewable repo files rather than an opaque remote store.
- **Active maintenance and published package.** Live repo (848 stars, pushed 2026-12-23) with `agent-qa@0.3.15` published on npm.
- **Transparent vendor disclosure.** Submitted in #569 with clear affiliation disclosure and explicit note that FSL-1.1-ALv2 is source-available rather than OSI-approved open source.

## What didn't work or surprised us

- **Source-available license (`FSL-1.1-ALv2`).** Prohibits competing use for two years after each release before converting to Apache-2.0; GitHub reports `NOASSERTION`. Requires explicit license review before adoption in commercial/competing tooling.
- **Not exercised hands-on.** Self-healing reliability, false-pass rate, flake rate, and token cost per test run are unmeasured here; published benchmark scores are vendor-reported only.

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | + (claimed) | Natural-language assertions with screenshot/step evidence aim to catch UI regressions across web and mobile; unverified here. |
| Speed | neutral | Reusing recorded execution memory may reduce exploration steps on repeat runs; not benchmarked. |
| Maintainability | + (claimed) | Reviewable repo-resident `memidex` files avoid opaque black-box test caches; self-healing drift needs hands-on checking. |
| Safety | neutral | FSL-1.1-ALv2 source-available license restricts competing use for 2 years; converts to Apache-2.0 thereafter. |
| Cost Efficiency | neutral | No token or runtime cost measured here. |
| Verifiability | + (claimed) | Records per-step screenshots, assertions, and knowledge provenance so failures can be inspected; not exercised locally. |

## Verdict

**discovery-log — tentative read** — Active, well-packaged natural-language web/mobile QA harness (848 stars, `agent-qa@0.3.15` on npm) with reviewable file-backed execution memory (`memidex`). Left at `discovery-log` pending a hands-on evaluation measuring false-pass rate, self-healing accuracy, and token cost, and weighing the `FSL-1.1-ALv2` source-available license restriction.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [agent-qa](https://github.com/vostride/agent-qa) | tool | Natural-language web and mobile QA test harness with execution memory and self-healing runs (⚠️ FSL-1.1-ALv2 — source-available, Apache-2.0 after 2 yr) | Brittle UI tests break across web, Android, and iOS; want natural-language tests that reuse learned step memory across runs | passmark, agentic-playwright, playwright |
