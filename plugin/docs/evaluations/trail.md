# Evaluation: trail

**Repo:** [ailtonvivaz/trail](https://github.com/ailtonvivaz/trail)
**Stars:** 23 | **Last updated:** 2026-12-12 (pushed) | **License:** Apache-2.0
**Last verified:** 2026-12-12
**Last triaged:** 2026-12-12  <!-- triaged: bulk -->
**Dev loop stage:** MCP Servers (mobile testing)
**Layer:** Infrastructure

---

## What it does

A Mac app, CLI, and MCP server to see, drive, and inspect iOS Simulators, Android
emulators, and real iPhones/Android phones for a human and their agent, with real
VoiceOver/TalkBack accessibility support.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the
CATALOG one-liner, the repo's own description, and the CATALOG "Overlaps with" cell —
sufficient to check whether a named incumbent covers the same job, not to assess the
tool's own behaviour. It would not support an ADOPT, and this eval offers none.

## Verdict

**discovery-log — tentative read** — brand-new lead (found in today's discovery pass),
never exercised.

## Triage note

`oh-my-android` (Android emulator + ADB GUI for Mac, MCP-driven) is the closest named
peer but is itself an un-adopted `discovery-log` lead, not a validated incumbent, and
covers Android only — this lead additionally covers iOS Simulators and real devices on
both platforms, with accessibility-tree driving (VoiceOver/TalkBack), which
`oh-my-android` does not claim. `triage.py` agrees, placing it in P3 backlog with zero
overlap pressure. Left at `discovery-log` for a real hands-on eval later.

_Triaged 2026-12-12 by the P3 backlog band._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [trail](https://github.com/ailtonvivaz/trail) | tool | Mac app, CLI, and MCP server (Apache-2.0) to see, drive, and inspect iOS Simulators, Android emulators, and real iPhones/Android phones for you and your agent, with real VoiceOver/TalkBack | Driving and inspecting mobile simulators/emulators/real devices from an agent means hand-rolled ADB/Xcode scripting with no accessibility-aware MCP bridge | oh-my-android, shipstores |
