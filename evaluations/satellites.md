# Evaluation: satellites

**Repo:** [joshuanewton/satellites](https://github.com/joshuanewton/satellites)
**Stars:** 117 | **Last updated:** 2026-12 (pushed) | **License:** MIT
**Last verified:** 2026-12-17
**Last triaged:** 2026-12-17  <!-- triaged: bulk -->
**Dev loop stage:** Implement
**Layer:** Tooling

---

## What it does

CLI toolkit that keeps a Mac responsive while many Xcode builds, test runs and iOS simulators run at once: queues heavy builds, stops runaway tests, cleans old build output and gives each test run its own simulator. Aimed at headless Macs and AI coding agents. Alpha 0.3.0.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: a README skim of the repo page plus repo metadata. It supports a lead entry, not a verdict.

## Verdict

**discovery-log — tentative read** — notes above, not a recommendation. Niche (Apple platform only).

## Triage note

Left at `discovery-log` on the daily discovery pass 2026-12-17: new lead, no incumbent claim made.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [satellites](https://github.com/joshuanewton/satellites) | tool | CLI toolkit that queues Xcode builds, cleans build output and isolates simulators for agents on headless Macs | Many parallel agent Xcode builds and simulators overwhelm a Mac; need queueing and cleanup | claude-squad, vibe-kanban |
