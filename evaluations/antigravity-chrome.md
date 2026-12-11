# Evaluation: Antigravity-Chrome

**Repo:** [AIFansX/Antigravity-Chrome](https://github.com/AIFansX/Antigravity-Chrome)
**Stars:** 124 | **Last updated:** 2026-12-09 (pushed) | **License:** MIT
**Last verified:** 2026-12-11
**Last triaged:** 2026-12-11  <!-- triaged: bulk -->
**Dev loop stage:** Verify
**Layer:** Tooling

---

## What it does

A zero-dependency MV3 Chrome extension plus a local MCP server (MIT) giving the Google
Antigravity agent low-token browser automation — a 3-tab cap, background mode, and an
allowlist/denylist for sites and actions.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the repo's own
description and README summary against the catalog's existing browser-automation incumbent.
That is sufficient for the verdict below, which turns on *redundancy with an already-adopted
tool covering the same job* (browser automation reachable over MCP), not on this tool's specific
behaviour. It would not be sufficient to support an ADOPT, and this eval offers none.

## Verdict

**SKIP** — redundant with `playwright` (STACK pick, RUN evidence), which already gives any
coding agent browser automation over MCP. Antigravity-Chrome's differentiators — a 3-tab cap,
an allowlist/denylist, and being purpose-built for the Antigravity agent specifically — are
token-budget and safety rails on the same underlying job, not a new capability class this
catalog is missing. Worth a second look only if a project specifically needs Antigravity's own
extension-based automation path rather than a general MCP browser driver.

_Triaged 2026-12-11 by the P2 challenger band._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [Antigravity-Chrome](https://github.com/AIFansX/Antigravity-Chrome) | MCP server | Zero-dependency MV3 Chrome extension + local MCP server (MIT) giving the Antigravity agent low-token browser automation, with a 3-tab cap and allow/deny lists | Browser automation for Antigravity burns tokens and context with no tab cap, allowlist, or lightweight local MCP bridge | browser-hands, browser-use, playwright |
