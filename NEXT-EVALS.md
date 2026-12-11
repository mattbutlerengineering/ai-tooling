# Next evals — a banded promotion queue

The 1113 `discovery-log` leads, **derived** (not hand-maintained) from data already in the repo plus `repo-metadata.json`. Regenerate with `python3 triage.py`; do not edit between the markers.

Leads are grouped into **bands**, not a single ranked list. Within a band the order is `2*overlap_pressure + stage_gap_weight + evidence_bonus` (see `next-evals.py`), but that score has only 133 distinct values across these 1113 leads (464 have zero overlap pressure; largest tie: 108) — enough to pick a head, not to rank a tail. Leads already stamped `**Last triaged:**` sink within their band so each pass surfaces un-examined ones.

**Eliminate-only.** Outside `P0 measure`, an unattended agent may SKIP a lead or leave it at `discovery-log`; it may never write ADOPT/KEEP/CONDITIONAL. A false SKIP is cheap and reversible; a false ADOPT poisons STACK. Detector Q gates this.

| Band | Definition | Leads | An agent may conclude |
|------|------------|-------|-----------------------|
| **P0 measure** | score-ranked head | 25 | human or `eval-runner` only — the one band that may reach ADOPT |
| **P1 successor-check** | `archived == true` | 0 | repoint the link to a successor, or SKIP "archived, no successor" |
| **P2 challenger** | overlaps a tool already in STACK | 319 | SKIP "redundant with `<incumbent>`", or leave at discovery-log |
| **P3 backlog** | everything else | 763 | leave; stamp `**Last triaged:**` only |
| **P4 mechanical-skip** | vendored Type under a disqualifying license | 0 | SKIP — zero judgement |
| **P5 ships-inside** | the row declares a `Ships inside` container (#343) | 6 | settle the container, or SKIP "ships inside `<container>`" — never an independent lead |

<!-- NEXT-EVALS:START -->

## P0 measure — 25 leads

_human or `eval-runner` only — the one band that may reach ADOPT._

| Tool | Stage | Score | Why | Command |
|------|-------|-------|-----|---------|
| vet | Review | 76.0 | pressure 34, gap 8.0 | `/evaluate-tool vet` |
| orca | Implement | 69.1 | pressure 31, gap 7.1 | `/evaluate-tool orca` |
| cognee | Memory & Context | 61.1 | pressure 27, gap 7.1 | `/evaluate-tool cognee` |
| worktrunk | Ship | 56.8 | pressure 24, gap 8.8 | `/evaluate-tool worktrunk` |
| langfuse | Outer Loop | 52.3 | pressure 22, gap 8.3 | `/evaluate-tool langfuse` |
| mem0 | Memory & Context | 51.1 | pressure 22, gap 7.1 | `/evaluate-tool mem0` |
| browser-use | Verify | 50.8 | pressure 22, gap 6.8 | `/evaluate-tool browser-use` |
| ghostsecurity/skills | Review | 48.0 | pressure 20, gap 8.0 | `/evaluate-tool ghostsecurity/skills` |
| Understand-Anything | Plan | 47.0 | pressure 20, gap 7.0 | `/evaluate-tool Understand-Anything` |
| agent-scan | Review | 46.0 | pressure 19, gap 8.0 | `/evaluate-tool agent-scan` |
| aider | Implement | 43.1 | pressure 18, gap 7.1 | `/evaluate-tool aider` |
| ui-ux-pro-max | Skills & Plugins | 43.1 | pressure 18, gap 7.1 | `/evaluate-tool ui-ux-pro-max` |
| claude-octopus | Review | 42.0 | pressure 17, gap 8.0 | `/evaluate-tool claude-octopus` |
| Ratchet (manobhisriram) | Implement | 41.1 | pressure 17, gap 7.1 | `/evaluate-tool Ratchet (manobhisriram)` |
| sandcastle | Implement | 41.1 | pressure 17, gap 7.1 | `/evaluate-tool sandcastle` |
| ratchet (itsthecsguy) | Plan | 41.0 | pressure 17, gap 7.0 | `/evaluate-tool ratchet (itsthecsguy)` |
| claude-code-router | Implement | 39.1 | pressure 16, gap 7.1 | `/evaluate-tool claude-code-router` |
| goose | Implement | 39.1 | pressure 16, gap 7.1 | `/evaluate-tool goose` |
| AgentMemory (hsuanshao) | Memory & Context | 39.1 | pressure 16, gap 7.1 | `/evaluate-tool AgentMemory (hsuanshao)` |
| agentmemory | Memory & Context | 39.1 | pressure 16, gap 7.1 | `/evaluate-tool agentmemory` |
| impeccable | Skills & Plugins | 39.1 | pressure 16, gap 7.1 | `/evaluate-tool impeccable` |
| OpenHands | Implement | 37.1 | pressure 15, gap 7.1 | `/evaluate-tool OpenHands` |
| gastown | Implement | 37.1 | pressure 15, gap 7.1 | `/evaluate-tool gastown` |
| ralph-claude-code | Implement | 37.1 | pressure 15, gap 7.1 | `/evaluate-tool ralph-claude-code` |
| awesome-agent-skills | Reference | 35.4 | pressure 13, gap 7.4 | `/evaluate-tool awesome-agent-skills` |

## P1 successor-check — 0 leads

_repoint the link to a successor, or SKIP "archived, no successor"._

_(none)_

## P2 challenger — 319 leads

_SKIP "redundant with `<incumbent>`", or leave at discovery-log._

_Listing 12 of 319 — rerun `python3 triage.py` and read the source for the tail (no silent cap)._

| Tool | Stage | Score | Why | Command |
|------|-------|-------|-----|---------|
| free-model-rotation-skill-for-ai-agents | Outer Loop | 8.3 | challenges ccusage · pressure 0, gap 8.3 | `/triage-lead free-model-rotation-skill-for-ai-agents` |
| hardfence | Review | 8.0 | challenges SkillSpector · pressure 0, gap 8.0 | `/triage-lead hardfence` |
| xrad-agent | Review | 8.0 | challenges code-review, pr-review-toolkit · pressure 0, gap 8.0 | `/triage-lead xrad-agent` |
| SOP.md | Reference | 7.4 | challenges agent-skills, documentation-and-adrs · pressure 0, gap 7.4 | `/triage-lead SOP.md` |
| pm-handoff | Memory & Context | 7.1 | challenges beads, claude-mem · pressure 0, gap 7.1 | `/triage-lead pm-handoff` |
| atlas (papapitufo) | Plan | 7.0 | challenges codegraph · pressure 0, gap 7.0 | `/triage-lead atlas (papapitufo)` |
| supermemory | Memory & Context | 35.1 | challenges claude-mem · pressure 13, gap 7.1 | `/triage-lead supermemory` |
| claude-super-sidebar | Outer Loop | 32.3 | challenges abtop · pressure 12, gap 8.3 | `/triage-lead claude-super-sidebar` |
| skill-scanner | Review | 32.0 | challenges SkillSpector · pressure 12, gap 8.0 | `/triage-lead skill-scanner` |
| foreman (ilkemerol) | Implement | 31.1 | challenges claude-squad · pressure 12, gap 7.1 | `/triage-lead foreman (ilkemerol)` |
| ownmem | Memory & Context | 31.1 | challenges claude-mem · pressure 12, gap 7.1 | `/triage-lead ownmem` |
| Foreman | Plan | 31.0 | challenges GSD · pressure 12, gap 7.0 | `/triage-lead Foreman` |

## P3 backlog — 763 leads

_leave; stamp `**Last triaged:**` only._

_Listing 12 of 763 — rerun `python3 triage.py` and read the source for the tail (no silent cap)._

| Tool | Stage | Score | Why | Command |
|------|-------|-------|-----|---------|
| open-factory-spec | Outer Loop | 8.3 | pressure 0, gap 8.3 | `/triage-lead open-factory-spec` |
| cve-monitor | Review | 8.0 | pressure 0, gap 8.0 | `/triage-lead cve-monitor` |
| gh-trending-calc | MCP Servers | 7.7 | pressure 0, gap 7.7 | `/triage-lead gh-trending-calc` |
| open-computeruse | MCP Servers | 7.7 | pressure 0, gap 7.7 | `/triage-lead open-computeruse` |
| AnywhereAI | Implement | 7.1 | pressure 0, gap 7.1 | `/triage-lead AnywhereAI` |
| all-in-1-swarm | Implement | 7.1 | pressure 0, gap 7.1 | `/triage-lead all-in-1-swarm` |
| antigravity-kit | Implement | 7.1 | pressure 0, gap 7.1 | `/triage-lead antigravity-kit` |
| context-hygiene | Implement | 7.1 | pressure 0, gap 7.1 | `/triage-lead context-hygiene` |
| fullstop | Implement | 7.1 | pressure 0, gap 7.1 | `/triage-lead fullstop` |
| ohmyrust | Implement | 7.1 | pressure 0, gap 7.1 | `/triage-lead ohmyrust` |
| sleepytoken | Implement | 7.1 | pressure 0, gap 7.1 | `/triage-lead sleepytoken` |
| rigbox | Skills & Plugins | 7.1 | pressure 0, gap 7.1 | `/triage-lead rigbox` |

## P4 mechanical-skip — 0 leads

_SKIP — zero judgement._

_(none)_

## P5 ships-inside — 6 leads

_settle the container, or SKIP "ships inside `<container>`" — never an independent lead._

| Tool | Stage | Score | Why | Command |
|------|-------|-------|-----|---------|
| webapp-testing | Verify | 18.8 | ships inside `anthropics/skills` · pressure 5, gap 6.8 | `/triage-lead webapp-testing` |
| prisma | MCP Servers | 17.7 | ships inside `prisma/prisma` · pressure 4, gap 7.7 | `/triage-lead prisma` |
| confluence | MCP Servers | 9.7 | ships inside `sooperset/mcp-atlassian` · pressure 0, gap 7.7 | `/triage-lead confluence` |
| jira | MCP Servers | 9.7 | ships inside `sooperset/mcp-atlassian` · pressure 0, gap 7.7 | `/triage-lead jira` |
| typescript-mcp-server-generator | Skills & Plugins | 9.1 | ships inside `github/awesome-copilot` · pressure 0, gap 7.1 | `/triage-lead typescript-mcp-server-generator` |
| presentation-creator | Skills & Plugins | 7.1 | ships inside `getsentry/skills` · pressure 0, gap 7.1 | `/triage-lead presentation-creator` |

<!-- NEXT-EVALS:END -->
