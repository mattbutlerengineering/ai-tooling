# Evaluation: Flint

**Repo:** [ming1091/Flint](https://github.com/ming1091/Flint)
**Stars:** 30 | **Last updated:** 2026-12 (pushed) | **License:** MIT
**Last verified:** 2026-12-17
**Last triaged:** 2026-12-17  <!-- triaged: bulk -->
**Dev loop stage:** Implement
**Layer:** Tooling

---

## What it does

Local-first manager for agent skills: centralizes, tags and dedupes SKILL.md files and deploys them into agent and project directories by symlink or copy. No cloud, account or telemetry.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: a README skim of the repo page plus repo metadata. It supports a lead entry, not a verdict.

## Verdict

**discovery-log — tentative read** — notes above, not a recommendation. Overlaps vercel-labs/skills and openskills.

## Triage note

Left at `discovery-log` on the daily discovery pass 2026-12-17: new lead, no incumbent claim made.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [Flint](https://github.com/ming1091/Flint) | tool | Local-first skills manager: centralize, tag, dedupe SKILL.md files and deploy by symlink or copy | Skills scatter across agent and project directories with duplicates; need one local place to manage and deploy them | vercel-labs/skills, openskills |
