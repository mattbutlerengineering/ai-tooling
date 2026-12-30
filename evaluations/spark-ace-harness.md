# Evaluation: spark-ace-harness

**Repo:** [XHToken/spark-ace-harness](https://github.com/XHToken/spark-ace-harness)
**Stars:** 235 | **Last updated:** 2026-12-30 (pushed) | **License:** Apache-2.0
**Last verified:** 2026-12-30
**Last triaged:** 2026-12-30  <!-- triaged: bulk -->
**Dev loop stage:** Implement
**Layer:** Tooling

---

## What it does

Agent harness for 1.7B local models: decode guardrails, declarative skills, on-device redaction and an OfficeBench benchmark. Benchmark numbers are author-run and self-reported; runtime binary is fetched on first launch.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This lead is source-grounded only: repo page metadata and README read via web fetch (the sandbox cannot call the GitHub API for repos outside this one). It would not support an ADOPT, and this eval offers none.

## Verdict

**discovery-log — tentative read** — catalogued as a lead on 2026-12-30; never exercised, no verdict.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [spark-ace-harness](https://github.com/XHToken/spark-ace-harness) | harness | Edge-native agent harness (Apache-2.0) for 1.7B local models — decode guardrails, declarative skills, on-device redaction, OfficeBench (self-reported results) | Small on-device models fail agent tasks without bounds and verification; office-task harness for offline use | goose, agent-harness |
