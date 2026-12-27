# Evaluation: Bonker

**Repo:** [andreaskruszakin/Bonker](https://github.com/andreaskruszakin/Bonker)
**Stars:** 96 | **Last updated:** 2026-12-26 (pushed) | **License:** Apache-2.0
**Last verified:** 2026-12-27
**Last triaged:** 2026-12-27  <!-- triaged: bulk -->
**Dev loop stage:** Verify
**Layer:** Tooling

---

## What it does

A browser driver for AI agents and tests that runs existing Playwright files unchanged in Chromium, WebKit and Firefox, advertising faster runs. Installs via `npm install -D bonker-browser`.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This lead is source-grounded only: repo page metadata read via web fetch (the sandbox cannot call the GitHub API for repos outside this one). It would not support an ADOPT, and this eval offers none.

## Verdict

**discovery-log — tentative read** — catalogued as a lead on 2026-12-27; never exercised, no verdict.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [Bonker](https://github.com/andreaskruszakin/Bonker) | tool | Browser driver (Apache-2.0) running unchanged Playwright tests across Chromium, WebKit, Firefox for AI agents | Agent-driven browser tests are slow and Playwright MCP payloads are heavy | playwright, playwright-cli, browser-use |
