# Evaluation: rewrite-it-in-rust

**Repo:** [luckberonne/rewrite-it-in-rust](https://github.com/luckberonne/rewrite-it-in-rust)
**Stars:** 14 | **Last updated:** 2026-12-18 (pushed) | **License:** MIT
**Last verified:** 2026-12-18
**Last triaged:** 2026-12-18  <!-- triaged: bulk -->
**Dev loop stage:** Implement
**Layer:** Tooling

---

## What it does

Thirteen skills, nine `/riir:*` slash commands, three subagents and a `cargo riir` CLI for incremental migration of a codebase to Rust: scans projects, maps 1,200+ library names to crates, diffs old and new behaviour, audits `unsafe`. Plugin install: `/plugin marketplace add luckberonne/rewrite-it-in-rust` then `/plugin install riir@riir`. The README leans on jokes and a meme framing; the technical content is substantive.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the
repo's description, license and star metadata from the GitHub search API and a README
read. Sufficient to place it against catalogued peers, not to confirm any claim it makes.

## Verdict

**discovery-log — tentative read** — not exercised; overlaps `ohmyrust` (verified porting) and `go-anything`; neither is a STACK pick. Parity-test approach is the interesting part, untested here.

_Triaged 2026-12-18 by the daily discovery pass. Left at `discovery-log`: no disqualifying
license or archival signal, and no redundancy case strong enough to SKIP without a run._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [rewrite-it-in-rust](https://github.com/luckberonne/rewrite-it-in-rust) | plugin | Skills, Claude Code plugin and CLI (MIT) to migrate C/C++/Python/JS/Go/Java codebases to Rust incrementally with parity tests and a go/no-go | Language migrations with agents lack parity checks and an honest go/no-go, so ports silently diverge from the original | ohmyrust, BeautifulRust, go-anything |
