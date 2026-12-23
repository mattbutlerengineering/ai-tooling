# Evaluation: best-skills

**Repo:** [LinklyAI/best-skills](https://github.com/LinklyAI/best-skills)
**Stars:** 306 | **Last updated:** 2026-08-28 (pushed) | **License:** NOASSERTION <!-- GitHub licensee could not parse; README badge and LICENSE declare CC-BY-4.0 (data/reference resource, not vendored code) -->
**Last verified:** 2026-08-28
**Last triaged:** 2026-08-28  <!-- triaged: bulk -->
**Dev loop stage:** Discover (outer loop)
**Layer:** Infrastructure

---

## What it does

A daily-updated Top-100 ranking of agent skills — installs, growth, and social buzz — aggregated across skills.sh, ClawHub, Tencent SkillHub, and GitHub; a cross-registry popularity signal for the skills ecosystem.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: repo metadata, README, plus the CATALOG "Overlaps with" cell. That is sufficient for the disposition below, which turns on catalog placement and redundancy questions, not on the tool's behaviour. It would not support an ADOPT, and this eval offers none.

## Triage note

No STACK-pick overlap (`buildwithclaude`, `awesome-claude-code`, `skillcorpus`) — P3 backlog band. Left at `discovery-log`: as a rankings surface it is a potential *discovery source* for this repo's own scan lane (a cross-registry signal none of the current sources provide), which is a reason to revisit, not a verdict. **Security caveat (2026-12-23, #892):** LeaderboardCoup (Dec 2026) showed `skills.sh` leaderboard rank, install counts, and scanner badges can be manufactured (~10,000 malicious skills, ~101M displayed installs); treat aggregated rankings strictly as unvetted leads, never as a trust signal.

_Triaged 2026-08-28 by the P3 backlog band._
