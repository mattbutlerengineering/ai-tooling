# Evaluation: gemini-web-bridge

**Repo:** [TKY-27/gemini-web-bridge](https://github.com/TKY-27/gemini-web-bridge)
**Stars:** 161 | **Last updated:** 2026-12-25 (pushed) | **License:** MIT
**Last verified:** 2026-12-25
**Last triaged:** 2026-12-25  <!-- triaged: bulk -->
**Dev loop stage:** Implement
**Layer:** Tooling

---

## What it does

A local OpenAI-compatible gateway that lets Codex CLI, OpenCode, Pi, DeepSeek Harness and Hermes use the Gemini web app as a backend.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only — the GitHub description and repo metadata from the daily discovery scan (repo created 2026-12-21).

## What worked

- N/A — not run hands-on.

## What didn't work or surprised us

- N/A — not run hands-on.

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | neutral | Not exercised |
| Speed | neutral | Not exercised |
| Maintainability | neutral | Not exercised |
| Safety | neutral | Not exercised |
| Cost Efficiency | neutral | Not exercised |
| Verifiability | neutral | Not exercised |

## Triage note

Left at \`discovery-log\` (P3). Newly catalogued, MIT, not archived. It routes through a consumer web session rather than an API, which carries terms-of-service and stability questions that only a hands-on look can settle. Peers (\`claude-code-router\`, \`free-claude-code\`) route to API providers. Not examined further.

_Triaged 2026-12-25 by the daily discovery pass (bulk)._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [gemini-web-bridge](https://github.com/TKY-27/gemini-web-bridge) | tool | MIT local OpenAI-compatible gateway letting Codex CLI, OpenCode, Pi and Hermes use the Gemini web app | Coding harnesses speaking the OpenAI API cannot use a Gemini web session without a translating gateway | claude-code-router, free-claude-code |
