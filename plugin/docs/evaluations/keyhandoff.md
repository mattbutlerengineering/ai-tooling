# Evaluation: keyhandoff

**Repo:** [rdm9x/keyhandoff](https://github.com/rdm9x/keyhandoff)
**Stars:** 8 | **Last updated:** 2026-11-29 (pushed) | **License:** MIT
**Last verified:** 2026-11-29
**Last triaged:** 2026-11-29  <!-- triaged: bulk -->
**Dev loop stage:** Ship / Implement (runtime infrastructure that wraps agent credential use)
**Layer:** Infrastructure

---

## What it does

A local, encrypted keyring letting Claude Code, Codex, Cursor, and any MCP client use your keys
without the agent ever seeing them — macOS, Windows, and Linux.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the CATALOG
one-liner and repo metadata. Not sufficient to support an ADOPT, which this eval does not offer.

## Triage note

Newly discovered and catalogued today (daily discovery pass; 8 stars, brand new). This is a
crowded niche — `agent-vault`, `kru`, and `envlatch` all do local/encrypted credential handling
for agents without exposing plaintext — and keyhandoff's differentiation (explicit multi-client
support across Claude Code/Codex/Cursor/any MCP client, cross-platform) is plausible but too thin
a signal at 8 stars to call it defensibly redundant with any one of them. Left at `discovery-log`
for a later pass rather than guessing at a SKIP.
