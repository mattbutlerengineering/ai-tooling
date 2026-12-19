# Evaluation: datadam-mcp

**Repo:** [dbeaver/datadam-mcp](https://github.com/dbeaver/datadam-mcp)
**Stars:** 27 | **Last updated:** 2026-12-18 (pushed) | **License:** NONE (no LICENSE file found)
**Last verified:** 2026-12-19
**Last triaged:** 2026-12-19  <!-- triaged: bulk -->
**Dev loop stage:** MCP Servers
**Layer:** Infrastructure

---

## What it does

DBeaver's own MCP server manifest connecting AI clients to databases through DBeaver's
connection layer, plus Wholesale Volume/Partner API docs for a separate DBeaver product
offering. DBeaver itself is a well-known, widely-used open-source database tool, but this
specific MCP-server repo declares no license.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: repo
metadata and the CATALOG "Overlaps with" cell. That is sufficient for a SKIP that turns on
the repository's own declared license, not on the tool's behavior.

## Verdict

**SKIP** — no declared license on this repo (GitHub reports no LICENSE file; this routine's
license bar requires permissive MIT-like OSS). Database-access-over-MCP is already covered
by catalogued, licensed peers (`prisma` — database operations via Prisma ORM; `llm-safe-sql`
— MIT, transactional LLM-proposed mutations with measured rollback), neither of which has
this gap. Worth re-checking if DBeaver adds a license — it is a reputable vendor and the
tool itself may be fine once that is cleared up.

_Triaged 2026-12-19 by the daily discovery pass (license bar)._
