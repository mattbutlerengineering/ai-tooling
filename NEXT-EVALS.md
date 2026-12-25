# Next evals — a banded promotion queue

The 1154 `discovery-log` leads, **derived** (not hand-maintained) from data already in the repo plus `repo-metadata.json`. Regenerate with `python3 triage.py`; do not edit between the markers.

Leads are grouped into **bands**, not a single ranked list. Within a band the order is `2*overlap_pressure + stage_gap_weight + evidence_bonus` (see `next-evals.py`), but that score has only 124 distinct values across these 1154 leads (485 have zero overlap pressure; largest tie: 112) — enough to pick a head, not to rank a tail. Leads already stamped `**Last triaged:**` sink within their band so each pass surfaces un-examined ones.

**Eliminate-only.** Outside `P0 measure`, an unattended agent may SKIP a lead or leave it at `discovery-log`; it may never write ADOPT/KEEP/CONDITIONAL. A false SKIP is cheap and reversible; a false ADOPT poisons STACK. Detector Q gates this.

| Band | Definition | Leads | An agent may conclude |
|------|------------|-------|-----------------------|
| **P0 measure** | score-ranked head | 25 | human or `eval-runner` only — the one band that may reach ADOPT |
| **P1 successor-check** | `archived == true` | 6 | repoint the link to a successor, or SKIP "archived, no successor" |
| **P2 challenger** | overlaps a tool already in STACK | 333 | SKIP "redundant with `<incumbent>`", or leave at discovery-log |
| **P3 backlog** | everything else | 784 | leave; stamp `**Last triaged:**` only |
| **P4 mechanical-skip** | vendored Type under a disqualifying license | 0 | SKIP — zero judgement |
| **P5 ships-inside** | the row declares a `Ships inside` container (#343) | 6 | settle the container, or SKIP "ships inside `<container>`" — never an independent lead |

<!-- NEXT-EVALS:START -->

## P0 measure — 25 leads

_human or `eval-runner` only — the one band that may reach ADOPT._

| Tool | Stage | Score | Why | Command |
|------|-------|-------|-----|---------|
| browser-use | Verify | 63.0 | pressure 28, gap 7.0 | `/evaluate-tool browser-use` |
| cognee | Memory & Context | 60.5 | pressure 27, gap 6.5 | `/evaluate-tool cognee` |
| langfuse | Outer Loop | 55.9 | pressure 24, gap 7.9 | `/evaluate-tool langfuse` |
| aider | Implement | 54.9 | pressure 24, gap 6.9 | `/evaluate-tool aider` |
| mem0 | Memory & Context | 54.5 | pressure 24, gap 6.5 | `/evaluate-tool mem0` |
| Understand-Anything | Plan | 46.8 | pressure 20, gap 6.8 | `/evaluate-tool Understand-Anything` |
| agent-scan | Review | 45.5 | pressure 19, gap 7.5 | `/evaluate-tool agent-scan` |
| claude-octopus | Review | 43.5 | pressure 18, gap 7.5 | `/evaluate-tool claude-octopus` |
| claude-code-router | Implement | 42.9 | pressure 18, gap 6.9 | `/evaluate-tool claude-code-router` |
| goose | Implement | 40.9 | pressure 17, gap 6.9 | `/evaluate-tool goose` |
| OpenHands | Implement | 38.9 | pressure 16, gap 6.9 | `/evaluate-tool OpenHands` |
| gastown | Implement | 38.9 | pressure 16, gap 6.9 | `/evaluate-tool gastown` |
| ralph-claude-code | Implement | 38.9 | pressure 16, gap 6.9 | `/evaluate-tool ralph-claude-code` |
| AgentMemory (hsuanshao) | Memory & Context | 38.5 | pressure 16, gap 6.5 | `/evaluate-tool AgentMemory (hsuanshao)` |
| Ratchet (manobhisriram) | Implement | 36.9 | pressure 15, gap 6.9 | `/evaluate-tool Ratchet (manobhisriram)` |
| awesome-agent-skills | Reference | 35.4 | pressure 13, gap 7.4 | `/evaluate-tool awesome-agent-skills` |
| awesome-agent-skills (libukai) | Reference | 35.4 | pressure 13, gap 7.4 | `/evaluate-tool awesome-agent-skills (libukai)` |
| deadeye-cc | Implement | 34.9 | pressure 14, gap 6.9 | `/evaluate-tool deadeye-cc` |
| supermemory | Memory & Context | 34.5 | pressure 13, gap 6.5 | `/evaluate-tool supermemory` |
| opik | Outer Loop | 33.9 | pressure 13, gap 7.9 | `/evaluate-tool opik` |
| skill-scanner | Review | 33.5 | pressure 13, gap 7.5 | `/evaluate-tool skill-scanner` |
| buildwithclaude | Reference | 33.4 | pressure 12, gap 7.4 | `/evaluate-tool buildwithclaude` |
| claude-super-sidebar | Outer Loop | 31.9 | pressure 12, gap 7.9 | `/evaluate-tool claude-super-sidebar` |
| openrewrite | Review | 31.5 | pressure 12, gap 7.5 | `/evaluate-tool openrewrite` |
| foreman (ilkemerol) | Implement | 30.9 | pressure 12, gap 6.9 | `/evaluate-tool foreman (ilkemerol)` |

## P1 successor-check — 6 leads

_repoint the link to a successor, or SKIP "archived, no successor"._

| Tool | Stage | Score | Why | Command |
|------|-------|-------|-----|---------|
| autogen | Implement | 22.9 | pressure 8, gap 6.9 | `/triage-lead autogen` |
| UI-TARS-desktop | Implement | 22.9 | pressure 7, gap 6.9 | `/triage-lead UI-TARS-desktop` |
| DeepSeek-Reasonix | Implement | 20.9 | pressure 6, gap 6.9 | `/triage-lead DeepSeek-Reasonix` |
| tabby | Implement | 14.9 | pressure 3, gap 6.9 | `/triage-lead tabby` |
| export-md | Implement | 10.9 | pressure 2, gap 6.9 | `/triage-lead export-md` |
| Acontext | Memory & Context | 10.5 | pressure 1, gap 6.5 | `/triage-lead Acontext` |

## P2 challenger — 333 leads

_SKIP "redundant with `<incumbent>`", or leave at discovery-log._

_Listing 12 of 333 — rerun `python3 triage.py` and read the source for the tail (no silent cap)._

| Tool | Stage | Score | Why | Command |
|------|-------|-------|-----|---------|
| Foreman | Plan | 30.8 | challenges GSD · pressure 12, gap 6.8 | `/triage-lead Foreman` |
| openskills | Skills & Plugins | 30.7 | challenges skill-creator · pressure 11, gap 6.7 | `/triage-lead openskills` |
| ownmem | Memory & Context | 30.5 | challenges claude-mem · pressure 12, gap 6.5 | `/triage-lead ownmem` |
| mcp-context-forge | MCP Servers | 29.6 | challenges fastmcp · pressure 10, gap 7.6 | `/triage-lead mcp-context-forge` |
| agnix | Review | 29.5 | challenges SkillSpector · pressure 10, gap 7.5 | `/triage-lead agnix` |
| engram | Memory & Context | 28.5 | challenges claude-mem · pressure 11, gap 6.5 | `/triage-lead engram` |
| agentshield | Review | 27.5 | challenges SkillSpector · pressure 10, gap 7.5 | `/triage-lead agentshield` |
| gap-trap | Review | 27.5 | challenges stryker-js · pressure 10, gap 7.5 | `/triage-lead gap-trap` |
| ACE (agentic-context-engine) | Memory & Context | 26.5 | challenges claude-reflect · pressure 10, gap 6.5 | `/triage-lead ACE (agentic-context-engine)` |
| memU | Memory & Context | 26.5 | challenges claude-mem · pressure 9, gap 6.5 | `/triage-lead memU` |
| bar-observatory | Outer Loop | 25.9 | challenges ccusage · pressure 9, gap 7.9 | `/triage-lead bar-observatory` |
| peek | Outer Loop | 25.9 | challenges ccusage · pressure 9, gap 7.9 | `/triage-lead peek` |

## P3 backlog — 784 leads

_leave; stamp `**Last triaged:**` only._

_Listing 12 of 784 — rerun `python3 triage.py` and read the source for the tail (no silent cap)._

| Tool | Stage | Score | Why | Command |
|------|-------|-------|-----|---------|
| ruflo | Implement | 30.9 | pressure 11, gap 6.9 | `/triage-lead ruflo` |
| reporails/cli | Plan | 30.8 | pressure 12, gap 6.8 | `/triage-lead reporails/cli` |
| taste-skill | Skills & Plugins | 30.7 | pressure 11, gap 6.7 | `/triage-lead taste-skill` |
| MemOS | Memory & Context | 30.5 | pressure 12, gap 6.5 | `/triage-lead MemOS` |
| bifrost | Implement | 28.9 | pressure 10, gap 6.9 | `/triage-lead bifrost` |
| gptme | Implement | 28.9 | pressure 10, gap 6.9 | `/triage-lead gptme` |
| qwen-code | Implement | 28.9 | pressure 10, gap 6.9 | `/triage-lead qwen-code` |
| code-quality | Review | 27.5 | pressure 10, gap 7.5 | `/triage-lead code-quality` |
| compound-engineering | Implement | 26.9 | pressure 9, gap 6.9 | `/triage-lead compound-engineering` |
| cua | Implement | 26.9 | pressure 9, gap 6.9 | `/triage-lead cua` |
| ACMM | Outer Loop | 25.9 | pressure 8, gap 7.9 | `/triage-lead ACMM` |
| NeMo-Guardrails | Outer Loop | 25.9 | pressure 8, gap 7.9 | `/triage-lead NeMo-Guardrails` |

## P4 mechanical-skip — 0 leads

_SKIP — zero judgement._

_(none)_

## P5 ships-inside — 6 leads

_settle the container, or SKIP "ships inside `<container>`" — never an independent lead._

| Tool | Stage | Score | Why | Command |
|------|-------|-------|-----|---------|
| webapp-testing | Verify | 21.0 | ships inside `anthropics/skills` · pressure 6, gap 7.0 | `/triage-lead webapp-testing` |
| prisma | MCP Servers | 19.6 | ships inside `prisma/prisma` · pressure 5, gap 7.6 | `/triage-lead prisma` |
| confluence | MCP Servers | 9.6 | ships inside `sooperset/mcp-atlassian` · pressure 0, gap 7.6 | `/triage-lead confluence` |
| jira | MCP Servers | 9.6 | ships inside `sooperset/mcp-atlassian` · pressure 0, gap 7.6 | `/triage-lead jira` |
| typescript-mcp-server-generator | Skills & Plugins | 8.7 | ships inside `github/awesome-copilot` · pressure 0, gap 6.7 | `/triage-lead typescript-mcp-server-generator` |
| presentation-creator | Skills & Plugins | 6.7 | ships inside `getsentry/skills` · pressure 0, gap 6.7 | `/triage-lead presentation-creator` |

<!-- NEXT-EVALS:END -->
