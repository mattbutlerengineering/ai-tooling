# Next evals — a banded promotion queue

The 1150 `discovery-log` leads, **derived** (not hand-maintained) from data already in the repo plus `repo-metadata.json`. Regenerate with `python3 triage.py`; do not edit between the markers.

Leads are grouped into **bands**, not a single ranked list. Within a band the order is `2*overlap_pressure + stage_gap_weight + evidence_bonus` (see `next-evals.py`), but that score has only 124 distinct values across these 1150 leads (475 have zero overlap pressure; largest tie: 109) — enough to pick a head, not to rank a tail. Leads already stamped `**Last triaged:**` sink within their band so each pass surfaces un-examined ones.

**Eliminate-only.** Outside `P0 measure`, an unattended agent may SKIP a lead or leave it at `discovery-log`; it may never write ADOPT/KEEP/CONDITIONAL. A false SKIP is cheap and reversible; a false ADOPT poisons STACK. Detector Q gates this.

| Band | Definition | Leads | An agent may conclude |
|------|------------|-------|-----------------------|
| **P0 measure** | score-ranked head | 25 | human or `eval-runner` only — the one band that may reach ADOPT |
| **P1 successor-check** | `archived == true` | 6 | repoint the link to a successor, or SKIP "archived, no successor" |
| **P2 challenger** | overlaps a tool already in STACK | 329 | SKIP "redundant with `<incumbent>`", or leave at discovery-log |
| **P3 backlog** | everything else | 784 | leave; stamp `**Last triaged:**` only |
| **P4 mechanical-skip** | vendored Type under a disqualifying license | 0 | SKIP — zero judgement |
| **P5 ships-inside** | the row declares a `Ships inside` container (#343) | 6 | settle the container, or SKIP "ships inside `<container>`" — never an independent lead |

<!-- NEXT-EVALS:START -->

## P0 measure — 25 leads

_human or `eval-runner` only — the one band that may reach ADOPT._

| Tool | Stage | Score | Why | Command |
|------|-------|-------|-----|---------|
| orca | Implement | 77.0 | pressure 35, gap 7.0 | `/evaluate-tool orca` |
| cognee | Memory & Context | 60.5 | pressure 27, gap 6.5 | `/evaluate-tool cognee` |
| browser-use | Verify | 58.9 | pressure 26, gap 6.9 | `/evaluate-tool browser-use` |
| mem0 | Memory & Context | 54.5 | pressure 24, gap 6.5 | `/evaluate-tool mem0` |
| langfuse | Outer Loop | 54.0 | pressure 23, gap 8.0 | `/evaluate-tool langfuse` |
| aider | Implement | 53.0 | pressure 23, gap 7.0 | `/evaluate-tool aider` |
| Understand-Anything | Plan | 46.8 | pressure 20, gap 6.8 | `/evaluate-tool Understand-Anything` |
| agent-scan | Review | 45.6 | pressure 19, gap 7.6 | `/evaluate-tool agent-scan` |
| claude-octopus | Review | 43.6 | pressure 18, gap 7.6 | `/evaluate-tool claude-octopus` |
| goose | Implement | 41.0 | pressure 17, gap 7.0 | `/evaluate-tool goose` |
| OpenHands | Implement | 39.0 | pressure 16, gap 7.0 | `/evaluate-tool OpenHands` |
| claude-code-router | Implement | 39.0 | pressure 16, gap 7.0 | `/evaluate-tool claude-code-router` |
| gastown | Implement | 39.0 | pressure 16, gap 7.0 | `/evaluate-tool gastown` |
| ralph-claude-code | Implement | 39.0 | pressure 16, gap 7.0 | `/evaluate-tool ralph-claude-code` |
| AgentMemory (hsuanshao) | Memory & Context | 38.5 | pressure 16, gap 6.5 | `/evaluate-tool AgentMemory (hsuanshao)` |
| Ratchet (manobhisriram) | Implement | 37.0 | pressure 15, gap 7.0 | `/evaluate-tool Ratchet (manobhisriram)` |
| awesome-agent-skills | Reference | 35.4 | pressure 13, gap 7.4 | `/evaluate-tool awesome-agent-skills` |
| awesome-agent-skills (libukai) | Reference | 35.4 | pressure 13, gap 7.4 | `/evaluate-tool awesome-agent-skills (libukai)` |
| deadeye-cc | Implement | 35.0 | pressure 14, gap 7.0 | `/evaluate-tool deadeye-cc` |
| supermemory | Memory & Context | 34.5 | pressure 13, gap 6.5 | `/evaluate-tool supermemory` |
| openrewrite | Review | 33.6 | pressure 12, gap 7.6 | `/evaluate-tool openrewrite` |
| buildwithclaude | Reference | 33.4 | pressure 12, gap 7.4 | `/evaluate-tool buildwithclaude` |
| CLIProxyAPI | Implement | 33.0 | pressure 13, gap 7.0 | `/evaluate-tool CLIProxyAPI` |
| gstack | Implement | 33.0 | pressure 12, gap 7.0 | `/evaluate-tool gstack` |
| herdr | Implement | 33.0 | pressure 12, gap 7.0 | `/evaluate-tool herdr` |

## P1 successor-check — 6 leads

_repoint the link to a successor, or SKIP "archived, no successor"._

| Tool | Stage | Score | Why | Command |
|------|-------|-------|-----|---------|
| autogen | Implement | 23.0 | pressure 8, gap 7.0 | `/triage-lead autogen` |
| UI-TARS-desktop | Implement | 23.0 | pressure 7, gap 7.0 | `/triage-lead UI-TARS-desktop` |
| DeepSeek-Reasonix | Implement | 21.0 | pressure 6, gap 7.0 | `/triage-lead DeepSeek-Reasonix` |
| tabby | Implement | 15.0 | pressure 3, gap 7.0 | `/triage-lead tabby` |
| export-md | Implement | 11.0 | pressure 2, gap 7.0 | `/triage-lead export-md` |
| Acontext | Memory & Context | 10.5 | pressure 1, gap 6.5 | `/triage-lead Acontext` |

## P2 challenger — 329 leads

_SKIP "redundant with `<incumbent>`", or leave at discovery-log._

_Listing 12 of 329 — rerun `python3 triage.py` and read the source for the tail (no silent cap)._

| Tool | Stage | Score | Why | Command |
|------|-------|-------|-----|---------|
| playwriter | Verify | 10.9 | challenges playwright · pressure 1, gap 6.9 | `/triage-lead playwriter` |
| agent-qa | Verify | 8.9 | challenges playwright · pressure 0, gap 6.9 | `/triage-lead agent-qa` |
| claude-super-sidebar | Outer Loop | 32.0 | challenges abtop · pressure 12, gap 8.0 | `/triage-lead claude-super-sidebar` |
| skill-scanner | Review | 31.6 | challenges SkillSpector · pressure 12, gap 7.6 | `/triage-lead skill-scanner` |
| foreman (ilkemerol) | Implement | 31.0 | challenges claude-squad · pressure 12, gap 7.0 | `/triage-lead foreman (ilkemerol)` |
| Foreman | Plan | 30.8 | challenges GSD · pressure 12, gap 6.8 | `/triage-lead Foreman` |
| openskills | Skills & Plugins | 30.8 | challenges skill-creator · pressure 11, gap 6.8 | `/triage-lead openskills` |
| ownmem | Memory & Context | 30.5 | challenges claude-mem · pressure 12, gap 6.5 | `/triage-lead ownmem` |
| mcp-context-forge | MCP Servers | 29.6 | challenges fastmcp · pressure 10, gap 7.6 | `/triage-lead mcp-context-forge` |
| agnix | Review | 29.6 | challenges SkillSpector · pressure 10, gap 7.6 | `/triage-lead agnix` |
| engram | Memory & Context | 28.5 | challenges claude-mem · pressure 11, gap 6.5 | `/triage-lead engram` |
| agentshield | Review | 27.6 | challenges SkillSpector · pressure 10, gap 7.6 | `/triage-lead agentshield` |

## P3 backlog — 784 leads

_leave; stamp `**Last triaged:**` only._

_Listing 12 of 784 — rerun `python3 triage.py` and read the source for the tail (no silent cap)._

| Tool | Stage | Score | Why | Command |
|------|-------|-------|-----|---------|
| ast-grep | Plan | 20.8 | pressure 6, gap 6.8 | `/triage-lead ast-grep` |
| comby | Plan | 14.8 | pressure 3, gap 6.8 | `/triage-lead comby` |
| codemod | Plan | 12.8 | pressure 2, gap 6.8 | `/triage-lead codemod` |
| gritql | Plan | 12.8 | pressure 2, gap 6.8 | `/triage-lead gritql` |
| jscodeshift | Plan | 10.8 | pressure 1, gap 6.8 | `/triage-lead jscodeshift` |
| jscpd | Review | 9.6 | pressure 0, gap 7.6 | `/triage-lead jscpd` |
| LibCST | Plan | 8.8 | pressure 0, gap 6.8 | `/triage-lead LibCST` |
| opik | Outer Loop | 32.0 | pressure 12, gap 8.0 | `/triage-lead opik` |
| ruflo | Implement | 31.0 | pressure 11, gap 7.0 | `/triage-lead ruflo` |
| reporails/cli | Plan | 30.8 | pressure 12, gap 6.8 | `/triage-lead reporails/cli` |
| taste-skill | Skills & Plugins | 30.8 | pressure 11, gap 6.8 | `/triage-lead taste-skill` |
| MemOS | Memory & Context | 30.5 | pressure 12, gap 6.5 | `/triage-lead MemOS` |

## P4 mechanical-skip — 0 leads

_SKIP — zero judgement._

_(none)_

## P5 ships-inside — 6 leads

_settle the container, or SKIP "ships inside `<container>`" — never an independent lead._

| Tool | Stage | Score | Why | Command |
|------|-------|-------|-----|---------|
| webapp-testing | Verify | 20.9 | ships inside `anthropics/skills` · pressure 6, gap 6.9 | `/triage-lead webapp-testing` |
| prisma | MCP Servers | 19.6 | ships inside `prisma/prisma` · pressure 5, gap 7.6 | `/triage-lead prisma` |
| confluence | MCP Servers | 9.6 | ships inside `sooperset/mcp-atlassian` · pressure 0, gap 7.6 | `/triage-lead confluence` |
| jira | MCP Servers | 9.6 | ships inside `sooperset/mcp-atlassian` · pressure 0, gap 7.6 | `/triage-lead jira` |
| typescript-mcp-server-generator | Skills & Plugins | 8.8 | ships inside `github/awesome-copilot` · pressure 0, gap 6.8 | `/triage-lead typescript-mcp-server-generator` |
| presentation-creator | Skills & Plugins | 6.8 | ships inside `getsentry/skills` · pressure 0, gap 6.8 | `/triage-lead presentation-creator` |

<!-- NEXT-EVALS:END -->
