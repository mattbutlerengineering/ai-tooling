# Evaluation: turbotap

**Repo:** [Maxteabag/turbotap](https://github.com/Maxteabag/turbotap)
**Stars:** 91 | **Last updated:** 2026-11-29 (pushed) | **License:** MIT
**Last verified:** 2026-11-29
**Last triaged:** 2026-11-29  <!-- triaged: bulk -->
**Dev loop stage:** Implement
**Layer:** Tooling

---

## What it does

A fast, headless CLI and multi-step flow runner for driving physical iPhones over Wi-Fi, aimed at
agent-driven mobile UI automation.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the CATALOG
one-liner and repo metadata. Not sufficient to support an ADOPT, which this eval does not offer.

## Triage note

Newly discovered and catalogued today (daily discovery pass; 91 stars, brand new). `dsh-ios` and
`simfleet` already drive an iOS Simulator/USB device from inside a harness session, but neither is
headless-Wi-Fi-native for a *physical* device the way turbotap claims. No STACK overlap and no
license/archival issue. Left at `discovery-log` for a later pass once it has more track record.
