# Evaluation: open-browser

**Repo:** [seekskyworld/open-browser](https://github.com/seekskyworld/open-browser)
**Stars:** 35 | **Last updated:** 2026-11-30 (pushed) | **License:** Apache-2.0
**Last verified:** 2026-12-01
**Last triaged:** 2026-12-01  <!-- triaged: bulk -->
**Dev loop stage:** Verify (browser automation for agents)
**Layer:** Tooling

---

## What it does

A local Chromium browser for AI agents on macOS, Windows, and Linux. Runs tasks in
parallel tabs, and lets a human hand an agent a signed-in page and take it back
mid-task. Ships a CLI, a JavaScript SDK, an agent skill, and an MCP server.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the
CATALOG one-liner, the repo's own description, and the CATALOG "Overlaps with" cell. That
is sufficient to check whether a named incumbent covers the same job, not to assess the
tool's own behaviour. It would not support an ADOPT, and this eval offers none.

## Verdict

**discovery-log — tentative read** — brand-new lead (found in today's discovery pass),
never exercised.

## Triage note

The P3 backlog band carries this lead with zero overlap pressure — `agent-browser` and
`browser-use` are cited as peers, but `agent-browser` is a one-shot automation CLI
(selectors/a11y refs, no persistent browser a human hands off), and `browser-use` is a
Python agent-browsing library rather than a standalone signed-in-session browser. The
"hand an agent a signed-in page and take it back mid-task" handoff is a real, distinct
UX this tool claims and the cited peers don't. Left at `discovery-log` for a real
hands-on eval later.

_Triaged 2026-12-01 by the P3 backlog band._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [open-browser](https://github.com/seekskyworld/open-browser) | tool | Local Chromium browser for agents (Apache-2.0) on macOS/Windows/Linux — parallel tabs, a signed-in page handed to an agent and taken back mid-task, CLI + JS SDK + skill + MCP server | Agents need a real, logged-in browser session they can borrow and return without losing a human's own tabs | agent-browser, browser-use, KittyBrowser |
