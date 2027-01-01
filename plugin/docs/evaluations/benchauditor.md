# Evaluation: BenchAuditor

**Repo:** [Benchmarks-Last-Exam/BenchAuditor](https://github.com/Benchmarks-Last-Exam/BenchAuditor)
**Stars:** 183 | **Last updated:** 2026-12-31 (pushed) | **License:** MIT
**Last verified:** 2026-12-31
**Last triaged:** 2027-01-01  <!-- triaged: bulk -->
**Dev loop stage:** Verify
**Layer:** Tooling

---

## What it does

Open-source Agent Skill (MIT, Python 3.10+) from Benchmarks' Last Exam that compares what a benchmark task asks with what its grading code checks, and traces unexpected scores back to specific rules. Includes an offline demo. Benchmark-audit tooling, adjacent to the dev loop rather than core.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This lead is source-grounded only: repo metadata from `gh search` and the README and LICENSE read over raw HTTP on 2027-01-01 (the sandbox cannot call the GitHub repo API outside this repo). It would not support an ADOPT, and this eval offers none.

## Verdict

**discovery-log — tentative read** — catalogued as a lead on 2027-01-01; never exercised, no verdict. Created within the last week, so stars and activity are too young to read as a maintenance signal.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [BenchAuditor](https://github.com/Benchmarks-Last-Exam/BenchAuditor) | skill | Agent skill (MIT) that audits AI benchmarks by comparing task text against grading code | Benchmark scores can hide broken grader rules; want score-to-rule tracing without rerunning the model | ragas, promptfoo |
