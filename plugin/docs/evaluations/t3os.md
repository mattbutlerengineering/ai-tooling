# Evaluation: t3os

**Repo:** [pingdotgg/t3os](https://github.com/pingdotgg/t3os)
**Stars:** 1134 | **Last updated:** 2026-12-26 (pushed) | **License:** MIT
**Last verified:** 2026-12-26
**Last triaged:** 2026-12-26  <!-- triaged: bulk -->
**Dev loop stage:** Implement
**Layer:** Tooling

---

## What it does

Early-alpha headless Ubuntu server image that turns a spare PC into a dedicated machine for coding agents; install erases the disk and grants passwordless sudo.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: repo metadata plus a README skim. That is sufficient for a discovery-log entry, not for an ADOPT; this eval offers none.

## Triage note

Left at discovery-log: different job from `sandboxd` (whole-machine image vs preview sandboxes). Self-described "pretty sloppy, early alpha"; destructive install, so any eval must use a disposable machine.

## Verdict

**discovery-log — tentative read** — Left at discovery-log: different job from `sandboxd` (whole-machine image vs preview sandboxes). Self-described "pretty sloppy, early alpha"; destructive install, so any eval must use a disposable machine.

## Catalog entry

| [t3os](https://github.com/pingdotgg/t3os) | tool | Early-alpha MIT Ubuntu server image (⚠️ wipes disk, passwordless sudo) turning a spare PC into a dedicated coding-agent machine | Agents need an isolated always-on machine instead of your daily laptop | sandboxd, claude-squad |  |
