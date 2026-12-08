# Next evals — a banded promotion queue

The 1087 `discovery-log` leads, **derived** (not hand-maintained) from data already in the repo plus `repo-metadata.json`. Regenerate with `python3 triage.py`; do not edit between the markers.

Leads are grouped into **bands**, not a single ranked list. Within a band the order is `2*overlap_pressure + stage_gap_weight + evidence_bonus` (see `next-evals.py`), but that score has only 124 distinct values across these 1087 leads (457 have zero overlap pressure; largest tie: 106) — enough to pick a head, not to rank a tail. Leads already stamped `**Last triaged:**` sink within their band so each pass surfaces un-examined ones.

**Eliminate-only.** Outside `P0 measure`, an unattended agent may SKIP a lead or leave it at `discovery-log`; it may never write ADOPT/KEEP/CONDITIONAL. A false SKIP is cheap and reversible; a false ADOPT poisons STACK. Detector Q gates this.

| Band | Definition | Leads | An agent may conclude |
|------|------------|-------|-----------------------|
| **P0 measure** | score-ranked head | 25 | human or `eval-runner` only — the one band that may reach ADOPT |
| **P1 successor-check** | `archived == true` | 0 | repoint the link to a successor, or SKIP "archived, no successor" |
| **P2 challenger** | overlaps a tool already in STACK | 309 | SKIP "redundant with `<incumbent>`", or leave at discovery-log |
| **P3 backlog** | everything else | 747 | leave; stamp `**Last triaged:**` only |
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
| worktrunk | Ship | 54.8 | pressure 23, gap 8.8 | `/evaluate-tool worktrunk` |
| mem0 | Memory & Context | 51.1 | pressure 22, gap 7.1 | `/evaluate-tool mem0` |
| langfuse | Outer Loop | 50.2 | pressure 21, gap 8.2 | `/evaluate-tool langfuse` |
| ghostsecurity/skills | Review | 48.0 | pressure 20, gap 8.0 | `/evaluate-tool ghostsecurity/skills` |
| Understand-Anything | Plan | 45.0 | pressure 19, gap 7.0 | `/evaluate-tool Understand-Anything` |
| browser-use | Verify | 44.8 | pressure 19, gap 6.8 | `/evaluate-tool browser-use` |
| agent-scan | Review | 44.0 | pressure 18, gap 8.0 | `/evaluate-tool agent-scan` |
| ui-ux-pro-max | Skills & Plugins | 43.1 | pressure 18, gap 7.1 | `/evaluate-tool ui-ux-pro-max` |
| aider | Implement | 43.1 | pressure 18, gap 7.1 | `/evaluate-tool aider` |
| claude-octopus | Review | 42.0 | pressure 17, gap 8.0 | `/evaluate-tool claude-octopus` |
| Ratchet (manobhisriram) | Implement | 41.1 | pressure 17, gap 7.1 | `/evaluate-tool Ratchet (manobhisriram)` |
| sandcastle | Implement | 41.1 | pressure 17, gap 7.1 | `/evaluate-tool sandcastle` |
| ratchet (itsthecsguy) | Plan | 41.0 | pressure 17, gap 7.0 | `/evaluate-tool ratchet (itsthecsguy)` |
| impeccable | Skills & Plugins | 39.1 | pressure 16, gap 7.1 | `/evaluate-tool impeccable` |
| claude-code-router | Implement | 39.1 | pressure 16, gap 7.1 | `/evaluate-tool claude-code-router` |
| goose | Implement | 39.1 | pressure 16, gap 7.1 | `/evaluate-tool goose` |
| AgentMemory (hsuanshao) | Memory & Context | 37.1 | pressure 15, gap 7.1 | `/evaluate-tool AgentMemory (hsuanshao)` |
| agentmemory | Memory & Context | 37.1 | pressure 15, gap 7.1 | `/evaluate-tool agentmemory` |
| OpenHands | Implement | 37.1 | pressure 15, gap 7.1 | `/evaluate-tool OpenHands` |
| gastown | Implement | 37.1 | pressure 15, gap 7.1 | `/evaluate-tool gastown` |
| awesome-agent-skills | Reference | 35.4 | pressure 13, gap 7.4 | `/evaluate-tool awesome-agent-skills` |
| awesome-agent-skills (libukai) | Reference | 35.4 | pressure 13, gap 7.4 | `/evaluate-tool awesome-agent-skills (libukai)` |

## P1 successor-check — 0 leads

_repoint the link to a successor, or SKIP "archived, no successor"._

_(none)_

## P2 challenger — 309 leads

_SKIP "redundant with `<incumbent>`", or leave at discovery-log._

_Listing 12 of 309 — rerun `python3 triage.py` and read the source for the tail (no silent cap)._

| Tool | Stage | Score | Why | Command |
|------|-------|-------|-----|---------|
| supermemory | Memory & Context | 35.1 | challenges claude-mem · pressure 13, gap 7.1 | `/triage-lead supermemory` |
| claude-super-sidebar | Outer Loop | 32.2 | challenges abtop · pressure 12, gap 8.2 | `/triage-lead claude-super-sidebar` |
| ownmem | Memory & Context | 31.1 | challenges claude-mem · pressure 12, gap 7.1 | `/triage-lead ownmem` |
| foreman (ilkemerol) | Implement | 31.1 | challenges claude-squad · pressure 12, gap 7.1 | `/triage-lead foreman (ilkemerol)` |
| Foreman | Plan | 31.0 | challenges GSD · pressure 12, gap 7.0 | `/triage-lead Foreman` |
| roundtable | Outer Loop | 30.2 | challenges abtop · pressure 11, gap 8.2 | `/triage-lead roundtable` |
| skill-scanner | Review | 30.0 | challenges SkillSpector · pressure 11, gap 8.0 | `/triage-lead skill-scanner` |
| agnix | Review | 30.0 | challenges SkillSpector · pressure 10, gap 8.0 | `/triage-lead agnix` |
| agentshield | Review | 28.0 | challenges SkillSpector · pressure 10, gap 8.0 | `/triage-lead agentshield` |
| mcp-context-forge | MCP Servers | 27.6 | challenges fastmcp · pressure 9, gap 7.6 | `/triage-lead mcp-context-forge` |
| ACE (agentic-context-engine) | Memory & Context | 27.1 | challenges claude-reflect · pressure 10, gap 7.1 | `/triage-lead ACE (agentic-context-engine)` |
| engram | Memory & Context | 27.1 | challenges claude-mem · pressure 10, gap 7.1 | `/triage-lead engram` |

## P3 backlog — 747 leads

_leave; stamp `**Last triaged:**` only._

_Listing 12 of 747 — rerun `python3 triage.py` and read the source for the tail (no silent cap)._

| Tool | Stage | Score | Why | Command |
|------|-------|-------|-----|---------|
| deadeye-cc | Implement | 35.1 | pressure 14, gap 7.1 | `/triage-lead deadeye-cc` |
| ralph-claude-code | Implement | 35.1 | pressure 14, gap 7.1 | `/triage-lead ralph-claude-code` |
| CLIProxyAPI | Implement | 33.1 | pressure 13, gap 7.1 | `/triage-lead CLIProxyAPI` |
| gstack | Implement | 33.1 | pressure 12, gap 7.1 | `/triage-lead gstack` |
| OpenSpec | Plan | 33.0 | pressure 13, gap 7.0 | `/triage-lead OpenSpec` |
| cc-safety-net | Review | 32.0 | pressure 11, gap 8.0 | `/triage-lead cc-safety-net` |
| buildwithclaude | Reference | 31.4 | pressure 11, gap 7.4 | `/triage-lead buildwithclaude` |
| MemOS | Memory & Context | 31.1 | pressure 12, gap 7.1 | `/triage-lead MemOS` |
| opik | Outer Loop | 30.2 | pressure 11, gap 8.2 | `/triage-lead opik` |
| gptme | Implement | 29.1 | pressure 10, gap 7.1 | `/triage-lead gptme` |
| qwen-code | Implement | 29.1 | pressure 10, gap 7.1 | `/triage-lead qwen-code` |
| ruflo | Implement | 29.1 | pressure 10, gap 7.1 | `/triage-lead ruflo` |

## P4 mechanical-skip — 0 leads

_SKIP — zero judgement._

_(none)_

## P5 ships-inside — 6 leads

_settle the container, or SKIP "ships inside `<container>`" — never an independent lead._

| Tool | Stage | Score | Why | Command |
|------|-------|-------|-----|---------|
| webapp-testing | Verify | 18.8 | ships inside `anthropics/skills` · pressure 5, gap 6.8 | `/triage-lead webapp-testing` |
| prisma | MCP Servers | 17.6 | ships inside `prisma/prisma` · pressure 4, gap 7.6 | `/triage-lead prisma` |
| confluence | MCP Servers | 9.6 | ships inside `sooperset/mcp-atlassian` · pressure 0, gap 7.6 | `/triage-lead confluence` |
| jira | MCP Servers | 9.6 | ships inside `sooperset/mcp-atlassian` · pressure 0, gap 7.6 | `/triage-lead jira` |
| typescript-mcp-server-generator | Skills & Plugins | 9.1 | ships inside `github/awesome-copilot` · pressure 0, gap 7.1 | `/triage-lead typescript-mcp-server-generator` |
| presentation-creator | Skills & Plugins | 7.1 | ships inside `getsentry/skills` · pressure 0, gap 7.1 | `/triage-lead presentation-creator` |

<!-- NEXT-EVALS:END -->
