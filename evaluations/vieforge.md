# Evaluation: vieforge

**Repo:** [vieforge/vieforge](https://github.com/vieforge/vieforge)
**Stars:** 11 | **Last updated:** 2026-11-29 (pushed) | **License:** MIT
**Last verified:** 2026-11-29
**Last triaged:** 2026-11-29  <!-- triaged: bulk -->
**Dev loop stage:** Implement
**Layer:** Tooling

---

## What it does

A 3-tier hybrid AI agent harness (MCP + Ollama + SQLite) that prefers deterministic code first,
a local LLM second, and a cloud model last — a cost-efficiency architecture claiming 70-90% less
cloud agent token burn.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the CATALOG
one-liner and repo metadata. The token-savings claim is self-reported and unverified; not
sufficient to support an ADOPT, which this eval does not offer.

## Triage note

Newly discovered and catalogued today (daily discovery pass; 11 stars, brand new). `Baize` and
`aichat` are multi-backend harnesses but don't tier code-first/local-LLM-second/cloud-last the way
vieforge claims. No STACK overlap and no license/archival issue. Left at `discovery-log` for a
later pass — its savings claim would need the token-savings-protocol before any stronger verdict.
