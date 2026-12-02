# Evaluation: claude-manager

**Repo:** [zoefix/claude-manager](https://github.com/zoefix/claude-manager)
**Stars:** 150 | **Last updated:** 2026-11-30 (pushed) | **License:** Apache-2.0
**Last verified:** 2026-12-02
**Last triaged:** 2026-12-02  <!-- triaged: bulk -->
**Dev loop stage:** Implement
**Layer:** Infrastructure

---

## What it does

Lets one machine run several Claude accounts side by side. Each account lives
in its own sandbox — its own fingerprint, network egress, folders, and
browser — so accounts don't bleed into each other, while day-to-day use feels
local rather than sandboxed.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only:
the repo's own description and the CATALOG "Overlaps with" cell. That is
sufficient to check whether a named incumbent already covers the same job, not
to assess the tool's own behavior. It would not support an ADOPT, and this eval
offers none.

## Verdict

**discovery-log — tentative read** — brand-new lead (found in today's discovery
pass), never exercised.

## Triage note

The P2 challenger band cites `claude-squad` as the STACK incumbent this lead
overlaps. The two solve different problems: claude-squad runs multiple AI
terminal agents (Claude Code, Codex, OpenCode, Amp) in parallel for
visibility into concurrent agent sessions, while claude-manager isolates
multiple *accounts* of the same tool from each other at the network/fingerprint
level — closer to the account-isolation concern `CLIProxyAPI` already flags as
"⚠️ provider-ToS gray-area" than to claude-squad's job. "Redundant with
claude-squad" would misstate the job this tool claims to do, and the ToS angle
is exactly the kind of judgment call this lane may not make unilaterally.
Left at `discovery-log` for a human to weigh both the differentiation and the
ToS question.

_Triaged 2026-12-02 by the P2 challenger band._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [claude-manager](https://github.com/zoefix/claude-manager) | tool | Runs several Claude accounts on one machine (Apache-2.0), each in its own sandboxed fingerprint/network/browser identity | Running multiple Claude accounts side by side risks them colliding on one shared fingerprint and network identity | claude-squad, CLIProxyAPI |
