# Evaluation: droidpod

**Repo:** [HyunSeob/droidpod](https://github.com/HyunSeob/droidpod)
**Stars:** 281 | **Last updated:** 2026-12-14 (pushed) | **License:** MIT
**Last verified:** 2026-12-15
**Last triaged:** 2026-12-15  <!-- triaged: bulk -->
**Dev loop stage:** Verify
**Layer:** Tooling

---

## What it does

Turns a spare Android phone into a remote MCP server (APK plus Tailscale pairing) so an agent can open apps, read the screen and reply to notifications. Source for the Android app is in the repo; the APK ships as a prebuilt release with checksums.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the repo's
README (read via WebFetch) and search metadata. Sufficient to place it against catalogued
peers, not to confirm its behaviour.

## Verdict

**discovery-log — tentative read** — not exercised; the prebuilt APK plus Accessibility permission is a safety question to settle before any adoption.

## Triage note

New 2026-12-15 (created within the last week). Left at `discovery-log`: no clear redundant incumbent and no disqualifying license/archival signal; it needs a hands-on eval before any verdict.
