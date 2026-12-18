# Evaluation: quoc-studio

**Repo:** [ducquocai/quoc-studio](https://github.com/ducquocai/quoc-studio)
**Stars:** 40 | **Last updated:** 2026-12-18 (pushed) | **License:** MIT
**Last verified:** 2026-12-18
**Last triaged:** 2026-12-18  <!-- triaged: bulk -->
**Dev loop stage:** Skills & Plugins
**Layer:** Tooling

---

## What it does

A set of 48 agent skills (build, fix, plan, code review, debugging, security checks, UI design, docs) for Claude Code, Codex and OpenCode, framed as making the AI test and review its own code before merge. Installed via `claude plugin marketplace add` / `claude plugin install`, or `npx skills@latest add`. The README is promotional and its benchmark table cites a single run on a demo app.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the
repo's description, license and star metadata from the GitHub search API and a README
read. Sufficient to place it against catalogued peers, not to confirm any claim it makes.

## Verdict

**discovery-log — tentative read** — not exercised; overlaps `superpowers` (ADOPT) and `agent-skills`, broad skill packs; the single-run benchmark is not evidence.

_Triaged 2026-12-18 by the daily discovery pass. Left at `discovery-log`: no disqualifying
license or archival signal, and no redundancy case strong enough to SKIP without a run._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [quoc-studio](https://github.com/ducquocai/quoc-studio) | plugin | 48-skill pack (MIT) for Claude Code, Codex and OpenCode that has the agent test and review its own work before you merge | Agent output reaches review untested and unreviewed, so the human becomes the first verifier; want self-test and self-review skills built in | superpowers, agent-skills, mattpocock/skills |
