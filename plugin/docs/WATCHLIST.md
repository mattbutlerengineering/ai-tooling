# Watchlist — what to revisit, and when

Everything worth re-evaluating or watching, **derived** (not hand-maintained) from data already in the repo: DEFER verdicts and their triggers, the STACK prose flags, the staleness sweep, and the unverified-claim / skill-measurement backlogs. Regenerate with `python3 watchlist.py`; do not edit between the markers. For *first-time* evaluation priorities see [NEXT-EVALS.md](NEXT-EVALS.md); this page is for *revisiting* work already started.

<!-- WATCHLIST:START -->

## 1. Deferred — re-evaluate when trigger fires (7)

Every `DEFER` verdict in the repo: promising but blocked, each with the re-evaluate trigger from its eval's `## Verdict` (per TEMPLATE.md's DEFER definition). A missing trigger is itself an action item. Most are [COMPARISON.md](https://github.com/mattbutlerengineering/ai-tooling/blob/main/COMPARISON.md) rows; an _eval-only_ entry is a DEFER carried by an eval with no catalog row — a bake-off or comparison document, whose subjects have their own rows — so it is linked to the eval instead.

| Tool | Stage | Re-evaluate when |
|------|-------|------------------|
| 8090 Software Factory | Plan | a hands-on budget is authorized, or when the "Try for Free" entry point is confirmed to be a durable free tier rather than a time-limited trial |
| [agentmemory-vs-claude-mem-bakeoff](evaluations/agentmemory-vs-claude-mem-bakeoff.md) _(eval-only)_ | Reflect | the three arms are actually run and the per-signal results recorded |
| Apache DevLake | Outer Loop | working in a team context or when managing multiple repos with CI/CD pipelines |
| letta | Memory & Context | your goal shifts from *augmenting a coding harness* to *building stateful agents into an application* |
| openwiki | Reflect | running `openwiki --init` + one `--update` cycle with a real key on a mid-size repo (grade the wiki for hallucinations and the update for churn), or when the package passes ~v0.1 with tests |
| [reduced-tool-surface](evaluations/reduced-tool-surface.md) _(eval-only)_ | Implement | the owner approves the paid runs and the harness can set `tools` and record total input tokens |
| SkillOpt | Skills & Plugins | a turnkey path from real dev sessions to a reward signal exists |

## 2. Flagged for hands-on before promotion (3)

Candidates the [STACK.md](STACK.md) prose flags for a hands-on eval before any promotion — surfaced by scanning STACK for its flag phrases (fragile by design; the durable fix is a machine-readable column in STACK-LEDGER.md).

| Tool | Flagged as |
|------|------------|
| worktrunk | pending a hands-on eval |
| [code-on-incus](https://github.com/coipond/coi) | flagged for a hands-on eval |
| [brooks-lint](https://github.com/hyhmrright/brooks-lint) | flagged for a hands-on eval |

<!-- WATCHLIST:STALE:START -->
## 3. Stale / undated evals (458 stale)

A point-in-time eval rots. The staleness sweep flags evals whose `**Last verified:**` date is older than its category threshold. This section is a **report**, refreshed by `make fix` — it is the one part of this page derived from today's date rather than from file content, so `watchlist.py --check` does not gate on it. Ages are not printed; only the crossing matters.

| Eval | Type | Last verified | Threshold (days) |
|------|------|---------------|------------------|
| 8090-software-factory | platform | 2026-07-11 | 120 |
| AI-Research-SKILLs | skill | 2026-06-22 | 180 |
| AlphaGBM-skills | skill | 2026-06-22 | 180 |
| Awesome-finance-skills | skill | 2026-06-22 | 180 |
| BossConsole | platform | 2026-08-04 | 120 |
| Claude-Code-Game-Studios | harness | 2026-06-22 | 120 |
| CowAgent | harness | 2026-06-22 | 120 |
| Jeffallan-claude-skills | skill | 2026-06-22 | 180 |
| KADATH | framework | 2026-08-12 | 120 |
| KARIMO | plugin | 2026-06-22 | 180 |
| LocalAI | platform | 2026-08-04 | 120 |
| OMEGA | MCP server | 2026-06-22 | 120 |
| OpenGenerativeUI | framework | 2026-08-04 | 120 |
| OpenOSINT | MCP server | 2026-06-22 | 120 |
| PaperOrchestra | skill | 2026-06-22 | 180 |
| SWE-agent | harness | 2026-08-04 | 120 |
| Waza | skill | 2026-06-22 | 180 |
| abtop | tool | 2026-06-22 | 180 |
| academic-research-skills | skill | 2026-06-22 | 180 |
| acontext | tool | 2026-06-22 | 180 |
| activepieces | platform | 2026-08-04 | 120 |
| aegis | skill | 2026-06-22 | 180 |
| agency-agents | harness | 2026-06-22 | 120 |
| agent-governance-toolkit | framework | 2026-06-22 | 120 |
| agent-harnesses | None | 2026-06-22 | 180 |
| agent-kit | framework | 2026-06-22 | 120 |
| agent-native | framework | 2026-08-04 | 120 |
| agent-of-empires | tool | 2026-06-22 | 180 |
| agent-orchestrator | tool | 2026-06-22 | 180 |
| agent-reach | tool | 2026-06-22 | 180 |
| agent-safe-pipeline | framework | 2026-08-14 | 120 |
| agent-sandbox | tool | 2026-06-22 | 180 |
| agent-sprite-forge | skill | 2026-06-22 | 180 |
| agent-vault | tool | 2026-06-22 | 180 |
| agenta | platform | 2026-08-04 | 120 |
| agentic-context-engine | framework | 2026-06-22 | 120 |
| agentic-resource-discovery | MCP server | 2026-09-02 | 120 |
| agentic-stack | tool | 2026-06-22 | 180 |
| agentlint | tool | 2026-06-22 | 180 |
| agentmemory-vs-claude-mem-bakeoff | None | 2026-07-03 | 180 |
| agentrecall-mcp | MCP server | 2026-06-22 | 120 |
| agents-best-practices | skill | 2026-06-22 | 180 |
| agents-cli | skill | 2026-06-22 | 180 |
| agents-wshobson | plugin | 2026-06-22 | 180 |
| agentscope | framework | 2026-06-22 | 120 |
| agentsmesh | platform | 2026-06-22 | 120 |
| agentsview | tool | 2026-06-22 | 180 |
| agmsg | tool | 2026-06-22 | 180 |
| agnix | tool | 2026-06-22 | 180 |
| agno | framework | 2026-08-04 | 120 |
| aichat | harness | 2026-06-22 | 120 |
| aidlc-workflows | framework | 2026-06-22 | 120 |
| aimock | tool | 2026-06-22 | 180 |
| aisuite | framework | 2026-06-22 | 120 |
| align-dev | tool | 2026-06-22 | 180 |
| alirezarezvani-claude-skills | plugin | 2026-06-22 | 180 |
| andrej-karpathy-skills | skill | 2026-06-22 | 180 |
| antfu-skills | skill | 2026-06-22 | 180 |
| anthropic-cybersecurity-skills | skill | 2026-06-22 | 180 |
| anthropics-documentation | skill | 2026-06-22 | 180 |
| antigravity-sdk-python | framework | 2026-06-22 | 120 |
| apache-devlake | platform | 2026-06-22 | 120 |
| archon | platform | 2026-06-22 | 120 |
| arcrift | tool | 2026-06-22 | 180 |
| aris | skill | 2026-06-22 | 180 |
| arrow-js | framework | 2026-06-22 | 120 |
| assistant-ui | framework | 2026-08-04 | 120 |
| autoresearch | tool | 2026-06-22 | 180 |
| autoresearchclaw | harness | 2026-06-22 | 120 |
| autosci | harness | 2026-06-22 | 120 |
| awslabs-mcp | MCP server | 2026-06-22 | 120 |
| azure-skills | plugin | 2026-06-22 | 180 |
| babysitter | harness | 2026-08-04 | 120 |
| bakeoff-protocol | None | 2026-07-03 | 180 |
| baml | framework | 2026-06-22 | 120 |
| baoyu-design | skill | 2026-06-22 | 180 |
| beads | tool | 2026-06-22 | 180 |
| bernstein | harness | 2026-08-04 | 120 |
| beta9 | platform | 2026-06-22 | 120 |
| bifrost | tool | 2026-06-22 | 180 |
| blender-mcp | MCP server | 2026-06-22 | 120 |
| bmad-method | framework | 2026-06-22 | 120 |
| book-to-skill | skill | 2026-06-22 | 180 |
| brooks-lint | skill | 2026-06-22 | 180 |
| byterover-cli | tool | 2026-06-22 | 180 |
| capa | tool | 2026-06-22 | 180 |
| caveman | skill | 2026-06-22 | 180 |
| cc-gui-jetbrains | plugin | 2026-06-22 | 180 |
| cc-skills-golang | skill | 2026-06-22 | 180 |
| cc-switch | tool | 2026-06-22 | 180 |
| ccpm | skill | 2026-06-22 | 180 |
| ccs | tool | 2026-06-22 | 180 |
| ccstatusline | plugin | 2026-06-22 | 180 |
| ccusage | tool | 2026-06-22 | 180 |
| cherry-studio | platform | 2026-06-22 | 120 |
| chrome-devtools-mcp | MCP server | 2026-08-05 | 120 |
| claude-bughunter | skill | 2026-06-22 | 180 |
| claude-code-action | tool | 2026-06-22 | 180 |
| claude-code-harness | harness | 2026-06-22 | 120 |
| claude-code-hooks-multi-agent-observability | tool | 2026-06-22 | 180 |
| claude-code-staff-engineer | harness | 2026-06-22 | 120 |
| claude-code-templates | tool | 2026-06-22 | 180 |
| claude-context | MCP server | 2026-07-08 | 120 |
| claude-fleet | tool | 2026-06-22 | 180 |
| claude-mem | plugin | 2026-06-22 | 180 |
| claude-modular | framework | 2026-06-22 | 120 |
| claude-night-market | plugin | 2026-06-22 | 180 |
| claude-obsidian | plugin | 2026-06-22 | 180 |
| claude-plugins-official | platform | 2026-06-22 | 120 |
| claude-reflect | plugin | 2026-06-22 | 180 |
| claude-seo | skill | 2026-06-22 | 180 |
| claude-squad | tool | 2026-06-22 | 180 |
| claude-subconscious | plugin | 2026-06-22 | 180 |
| claude-task-master | tool | 2026-06-22 | 180 |
| claudian | plugin | 2026-06-22 | 180 |
| claurst | harness | 2026-06-22 | 120 |
| clawcodex | harness | 2026-06-22 | 120 |
| cli-anything | tool | 2026-06-22 | 180 |
| cli-continues | tool | 2026-06-22 | 180 |
| cloakbrowser | tool | 2026-06-22 | 180 |
| cloudflare-agents | framework | 2026-08-04 | 120 |
| cloudflare-mcp | MCP server | 2026-06-22 | 120 |
| cluster-code-nav | None | 2026-06-22 | 180 |
| cluster-lifecycle | None | 2026-06-22 | 180 |
| cluster-memory | None | 2026-06-22 | 180 |
| cocoindex-code | tool | 2026-06-22 | 180 |
| code-context-engine | MCP server | 2026-07-08 | 120 |
| code-review-graph | tool | 2026-06-22 | 180 |
| code-review | plugin | 2026-06-22 | 180 |
| code-understanding | None | 2026-06-22 | 180 |
| codebase-design | skill | 2026-06-22 | 180 |
| codebase-memory-mcp | MCP server | 2026-06-22 | 120 |
| codebase-to-course | skill | 2026-06-22 | 180 |
| codeburn | tool | 2026-06-22 | 180 |
| codegraph | tool | 2026-06-22 | 180 |
| codex-plugin-cc | plugin | 2026-06-22 | 180 |
| command-code | harness | 2026-08-04 | 120 |
| commit-commands | plugin | 2026-06-22 | 180 |
| composio | None | 2026-06-22 | 180 |
| compound-engineering | plugin | 2026-06-22 | 180 |
| confluence | MCP server | 2026-06-22 | 120 |
| context-engineering-kit | plugin | 2026-06-22 | 180 |
| context-mode | MCP server | 2026-07-08 | 120 |
| context7 | MCP server | 2026-06-22 | 120 |
| continuous-claude-v3 | harness | 2026-06-22 | 120 |
| copilotkit | framework | 2026-06-22 | 120 |
| cost-audit-compress-recipe | None | 2026-06-22 | 180 |
| cost-observability | tool | 2026-06-24 | 180 |
| crewai | framework | 2026-06-22 | 120 |
| ctx | tool | 2026-06-22 | 180 |
| cua | harness | 2026-06-22 | 120 |
| cve-mcp-server | MCP server | 2026-06-22 | 120 |
| daytona | platform | 2026-06-22 | 120 |
| debugmcp | MCP server | 2026-06-22 | 120 |
| deepeval | framework | 2026-06-22 | 120 |
| deepseek-reasonix | platform | 2026-06-22 | 120 |
| deer-flow | harness | 2026-06-22 | 120 |
| design-council | plugin | 2026-06-22 | 180 |
| design-extract | MCP server | 2026-08-23 | 120 |
| desktopcommandermcp | MCP server | 2026-06-22 | 120 |
| devfleet | MCP server | 2026-06-22 | 120 |
| diagnosing-bugs | skill | 2026-06-22 | 180 |
| dify | platform | 2026-06-22 | 120 |
| dmux | tool | 2026-06-22 | 180 |
| docmd | tool | 2026-06-22 | 180 |
| documentation-and-adrs | skill | 2026-06-22 | 180 |
| documentation-writer | skill | 2026-06-22 | 180 |
| domain-modeling | skill | 2026-06-22 | 180 |
| dspy | framework | 2026-08-04 | 120 |
| ecc | harness | 2026-08-23 | 120 |
| eigent | platform | 2026-06-22 | 120 |
| eino | framework | 2026-06-22 | 120 |
| evalview | MCP server | 2026-06-22 | 120 |
| eve | harness | 2026-08-04 | 120 |
| evo | tool | 2026-06-22 | 180 |
| evolver | tool | 2026-06-22 | 180 |
| exa-mcp-server | MCP server | 2026-06-22 | 120 |
| excalidraw-diagram-skill | skill | 2026-06-22 | 180 |
| fabric | framework | 2026-06-22 | 120 |
| facet | MCP server | 2026-08-06 | 120 |
| fal-ai-mcp-server | MCP server | 2026-06-22 | 120 |
| fast-agent | framework | 2026-06-22 | 120 |
| fastapi-mcp | framework | 2026-06-22 | 120 |
| fastmcp | framework | 2026-06-22 | 120 |
| feature-dev | plugin | 2026-06-22 | 180 |
| figma-context-mcp | MCP server | 2026-06-22 | 120 |
| figma-mcp-go | MCP server | 2026-07-09 | 120 |
| firecrawl-mcp | MCP server | 2026-06-22 | 120 |
| flow-aixle | platform | 2026-08-07 | 120 |
| flow-next | plugin | 2026-06-22 | 180 |
| flowise | platform | 2026-08-23 | 120 |
| flue | framework | 2026-08-04 | 120 |
| forgecode | harness | 2026-06-22 | 120 |
| forkd | tool | 2026-06-22 | 180 |
| formkit | framework | 2026-06-22 | 120 |
| frama-c-mcp | MCP server | 2026-08-20 | 120 |
| freestyle | tool | 2026-06-22 | 180 |
| frontend-slides | skill | 2026-06-22 | 180 |
| garak | tool | 2026-06-22 | 180 |
| garden-skills | skill | 2026-06-22 | 180 |
| gbrain | harness | 2026-08-04 | 120 |
| gemini-cli | platform | 2026-06-22 | 120 |
| gemini-skills | skill | 2026-06-22 | 180 |
| generative-ui-frameworks | None | 2026-06-24 | 180 |
| genericagent | harness | 2026-06-22 | 120 |
| gentle-ai | harness | 2026-06-22 | 120 |
| gentleman-book-mcp | MCP server | 2026-06-22 | 120 |
| gh-aw-mcpg | MCP server | 2026-08-04 | 120 |
| giskard-oss | tool | 2026-06-22 | 180 |
| git-mcp | MCP server | 2026-06-22 | 120 |
| github-mcp-server | MCP server | 2026-06-22 | 120 |
| gitingest | tool | 2026-06-22 | 180 |
| google-skills | skill | 2026-06-22 | 180 |
| google-workspace-mcp | MCP server | 2026-06-22 | 120 |
| googleworkspace-cli | tool | 2026-06-22 | 180 |
| gortex | MCP server | 2026-07-08 | 120 |
| gptme | harness | 2026-06-22 | 120 |
| graphify | skill | 2026-06-29 | 180 |
| grok-cli | platform | 2026-06-22 | 120 |
| gsd | framework | 2026-06-22 | 120 |
| guard-skills | skill | 2026-06-22 | 180 |
| guild | tool | 2026-06-22 | 180 |
| guizang-ppt-skill | skill | 2026-06-22 | 180 |
| happy | platform | 2026-06-22 | 120 |
| harbor | framework | 2026-06-22 | 120 |
| harness | skill | 2026-06-22 | 180 |
| hashbrown | framework | 2026-08-04 | 120 |
| haystack | framework | 2026-06-22 | 120 |
| headroom | tool | 2026-06-22 | 180 |
| helicone | platform | 2026-06-22 | 120 |
| hermes-agent | harness | 2026-06-22 | 120 |
| hermes-webui | platform | 2026-08-04 | 120 |
| himself65-finance-skills | skill | 2026-06-22 | 180 |
| hive | harness | 2026-06-22 | 120 |
| hivemind | tool | 2026-06-22 | 180 |
| hol-guard | tool | 2026-06-22 | 180 |
| holyclaude | platform | 2026-06-22 | 120 |
| honcho | platform | 2026-06-22 | 120 |
| html-anything | tool | 2026-06-22 | 180 |
| huashu-design | skill | 2026-06-22 | 180 |
| humanizer | skill | 2026-06-22 | 180 |
| humanlayer | harness | 2026-06-22 | 120 |
| hyperframes | MCP server | 2026-08-04 | 120 |
| ida-headless-mcp | MCP server | 2026-08-20 | 120 |
| ida-pro-mcp | MCP server | 2026-06-22 | 120 |
| implement | skill | 2026-06-22 | 180 |
| jcode | harness | 2026-06-22 | 120 |
| jira | MCP server | 2026-06-22 | 120 |
| json-render | framework | 2026-08-04 | 120 |
| kaku | tool | 2026-06-22 | 180 |
| karpathy-llm-wiki | skill | 2026-06-22 | 180 |
| keploy | tool | 2026-06-22 | 180 |
| kilocode | platform | 2026-06-22 | 120 |
| kimi-code | platform | 2026-06-22 | 120 |
| kodus-ai | platform | 2026-06-22 | 120 |
| kreuzberg | tool | 2026-06-29 | 180 |
| kru | MCP server | 2026-08-29 | 120 |
| langchain | framework | 2026-06-22 | 120 |
| langchainjs | framework | 2026-06-22 | 120 |
| langflow | platform | 2026-08-04 | 120 |
| langgraph | framework | 2026-06-22 | 120 |
| langgraphjs | framework | 2026-06-22 | 120 |
| last30days | skill | 2026-06-22 | 180 |
| lazycodex | harness | 2026-06-22 | 120 |
| letta-code | harness | 2026-06-22 | 120 |
| letta | platform | 2026-06-22 | 120 |
| lightrag | tool | 2026-06-22 | 180 |
| llama_index | framework | 2026-08-04 | 120 |
| llm-council | tool | 2026-06-22 | 180 |
| lobehub | platform | 2026-06-22 | 120 |
| logfire | platform | 2026-06-22 | 120 |
| longhand | MCP server | 2026-06-22 | 120 |
| marketingskills | skill | 2026-06-22 | 180 |
| markitdown | tool | 2026-06-22 | 180 |
| mastra | framework | 2026-06-22 | 120 |
| mattpocock-skills | plugin | 2026-06-22 | 180 |
| mattpocock-vs-agent-skills | None | 2026-06-22 | 180 |
| mcp-atlassian | MCP server | 2026-08-08 | 120 |
| mcp-context-forge | MCP server | 2026-06-22 | 120 |
| mcp-toolbox | MCP server | 2026-06-22 | 120 |
| mcp-ui | framework | 2026-08-04 | 120 |
| mcp-use | framework | 2026-06-22 | 120 |
| mcp-vision-bridge | MCP server | 2026-08-06 | 120 |
| mcp2cli | tool | 2026-06-22 | 180 |
| measurement-protocols | None | 2026-07-03 | 180 |
| mem0-vs-claude-mem | None | 2026-06-22 | 180 |
| memind | platform | 2026-06-22 | 120 |
| memori | platform | 2026-06-22 | 120 |
| memory-os | tool | 2026-06-22 | 180 |
| memory-systems | None | 2026-06-22 | 180 |
| mempalace | tool | 2026-06-22 | 180 |
| memsearch | tool | 2026-06-22 | 180 |
| memvid | tool | 2026-06-22 | 180 |
| microsoft-agent-framework | framework | 2026-06-22 | 120 |
| microsoft-skills | skill | 2026-06-22 | 180 |
| midscene | tool | 2026-06-22 | 180 |
| mimo-code | platform | 2026-06-22 | 120 |
| mindshub | platform | 2026-08-04 | 120 |
| minecontext | platform | 2026-06-22 | 120 |
| mintlify-index | MCP server | 2026-08-08 | 120 |
| mirage | tool | 2026-06-22 | 180 |
| mirrord | tool | 2026-06-22 | 180 |
| mito | tool | 2026-06-22 | 180 |
| moai-adk | plugin | 2026-06-22 | 180 |
| modelcontextprotocol-servers | MCP server | 2026-08-08 | 120 |
| nanobot | harness | 2026-06-22 | 120 |
| nanobrowser | tool | 2026-06-22 | 180 |
| nanoclaw | platform | 2026-06-22 | 120 |
| nimbalyst | platform | 2026-06-22 | 120 |
| notebooklm-py | tool | 2026-06-22 | 180 |
| obsidian-second-brain | skill | 2026-06-22 | 180 |
| obsidian-skills | skill | 2026-06-22 | 180 |
| oh-my-agent | harness | 2026-08-04 | 120 |
| oh-my-claudecode | harness | 2026-06-22 | 120 |
| oh-my-openagent | harness | 2026-06-22 | 120 |
| oh-my-pi | platform | 2026-06-22 | 120 |
| omnigent | framework | 2026-06-22 | 120 |
| onyx | platform | 2026-08-04 | 120 |
| oo-component-documentation | skill | 2026-06-22 | 180 |
| open-design | platform | 2026-06-22 | 120 |
| open-interpreter | harness | 2026-06-22 | 120 |
| open-multi-agent | framework | 2026-06-22 | 120 |
| open-slide | tool | 2026-06-22 | 180 |
| opencode-swarm | plugin | 2026-06-22 | 180 |
| opendocswork-mcp | MCP server | 2026-06-22 | 120 |
| openinference | framework | 2026-08-04 | 120 |
| openreview | tool | 2026-06-22 | 180 |
| openskills | tool | 2026-06-22 | 180 |
| opensquilla | platform | 2026-06-22 | 120 |
| opensrc | tool | 2026-06-22 | 180 |
| openviking | platform | 2026-06-22 | 120 |
| openwiki | tool | 2026-07-02 | 180 |
| osaurus | harness | 2026-06-22 | 120 |
| page-agent | tool | 2026-06-22 | 180 |
| pageindex | tool | 2026-06-22 | 180 |
| pare | MCP server | 2026-06-22 | 120 |
| passmark | tool | 2026-06-22 | 180 |
| pentest-ai-agents | skill | 2026-06-22 | 180 |
| pentest-ai | MCP server | 2026-06-22 | 120 |
| pezzo | platform | 2026-06-22 | 120 |
| pg-aiguide | MCP server | 2026-06-22 | 120 |
| phantom | platform | 2026-06-22 | 120 |
| phi | harness | 2026-08-08 | 120 |
| phoenix | platform | 2026-06-22 | 120 |
| pi-delegate-mcp | MCP server | 2026-08-30 | 120 |
| pi | harness | 2026-09-02 | 120 |
| ping-island | tool | 2026-06-22 | 180 |
| pitch-deck-skill | skill | 2026-06-22 | 180 |
| plandex | platform | 2026-06-22 | 120 |
| planning-with-files | skill | 2026-06-22 | 180 |
| plannotator | tool | 2026-06-22 | 180 |
| playwright-mcp | MCP server | 2026-06-22 | 120 |
| playwright-skill | skill | 2026-06-22 | 180 |
| plugin-dev | plugin | 2026-06-22 | 180 |
| plumb-mcp | MCP server | 2026-06-22 | 120 |
| pm-skills | plugin | 2026-06-22 | 180 |
| pocketflow-tutorial-codebase-knowledge | tool | 2026-06-22 | 180 |
| powerpoint-ppt-skill | skill | 2026-06-22 | 180 |
| powerpoint-skill | skill | 2026-06-22 | 180 |
| pr-review-toolkit | plugin | 2026-06-22 | 180 |
| praisonai | framework | 2026-08-04 | 120 |
| presidio | tool | 2026-06-29 | 180 |
| prisma-mcp | MCP server | 2026-06-22 | 120 |
| pro-workflow | plugin | 2026-06-22 | 180 |
| pydantic-ai | framework | 2026-06-22 | 120 |
| pydantic-deepagents | framework | 2026-06-22 | 120 |
| qwen-code | platform | 2026-06-22 | 120 |
| ragas | tool | 2026-06-22 | 180 |
| ragflow | platform | 2026-06-22 | 120 |
| ralph | harness | 2026-08-04 | 120 |
| re_gent | tool | 2026-06-22 | 180 |
| recommended-tools | None | 2026-06-22 | 180 |
| recuris | framework | 2026-08-27 | 120 |
| ref-tools-mcp | MCP server | 2026-06-22 | 120 |
| refly | platform | 2026-06-22 | 120 |
| repomix | tool | 2026-06-22 | 180 |
| repowise | tool | 2026-06-22 | 180 |
| resolving-merge-conflicts | skill | 2026-06-22 | 180 |
| reversa | framework | 2026-06-22 | 120 |
| rmux | tool | 2026-06-22 | 180 |
| rogue | tool | 2026-06-22 | 180 |
| ruflo | harness | 2026-06-22 | 120 |
| sandboxd | tool | 2026-06-22 | 180 |
| scenario | framework | 2026-06-22 | 120 |
| scientific-agent-skills | skill | 2026-06-22 | 180 |
| scorecard | tool | 2026-06-22 | 180 |
| security-guidance | plugin | 2026-06-22 | 180 |
| sem | tool | 2026-06-22 | 180 |
| semantic-kernel | framework | 2026-08-04 | 120 |
| sentrux | tool | 2026-06-22 | 180 |
| sentry-mcp | MCP server | 2026-06-22 | 120 |
| sequential-thinking | MCP server | 2026-06-22 | 120 |
| serena | MCP server | 2026-06-22 | 120 |
| server-filesystem | MCP server | 2026-06-22 | 120 |
| server-github | MCP server | 2026-06-22 | 120 |
| server-memory | MCP server | 2026-06-22 | 120 |
| shadcn-improve | tool | 2026-06-22 | 180 |
| shim-mcp | MCP server | 2026-09-02 | 120 |
| sim | platform | 2026-06-22 | 120 |
| simplemem | tool | 2026-06-22 | 180 |
| skill-creator | plugin | 2026-06-22 | 180 |
| skill-seekers | tool | 2026-06-22 | 180 |
| skillopt | framework | 2026-06-22 | 120 |
| skills-collections | None | 2026-06-22 | 180 |
| skills-hub | tool | 2026-06-22 | 180 |
| skills-manage | tool | 2026-06-22 | 180 |
| skillspector-scan-recommended-skills | None | 2026-06-24 | 180 |
| skillspector | tool | 2026-06-22 | 180 |
| skylos | tool | 2026-06-22 | 180 |
| slidev | skill | 2026-06-22 | 180 |
| smallcode | tool | 2026-06-22 | 180 |
| smolagents | framework | 2026-08-04 | 120 |
| socraticode | tool | 2026-06-22 | 180 |
| software-factory-harness | harness | 2026-08-04 | 120 |
| software-factory-plugin | plugin | 2026-06-29 | 180 |
| sourcebot | platform | 2026-06-22 | 120 |
| spec-driven-develop | skill | 2026-06-22 | 180 |
| spec-kit | framework | 2026-08-23 | 120 |
| squish-memory | MCP server | 2026-06-22 | 120 |
| stop-slop | skill | 2026-06-22 | 180 |
| storm | tool | 2026-06-22 | 180 |
| storybloq | plugin | 2026-06-22 | 180 |
| strands-agents | framework | 2026-06-22 | 120 |
| stryker-js | tool | 2026-06-22 | 180 |
| supabase-mcp | MCP server | 2026-06-22 | 120 |
| superagent | tool | 2026-06-22 | 180 |
| superset | tool | 2026-06-22 | 180 |
| swiftui-agent-skill | skill | 2026-06-22 | 180 |
| tabby | platform | 2026-06-22 | 120 |
| tambo | framework | 2026-08-04 | 120 |
| tanstack-cli | tool | 2026-06-22 | 180 |
| taste-skill | skill | 2026-06-22 | 180 |
| tech-leads-club-agent-skills | skill | 2026-06-22 | 180 |
| textgrad | framework | 2026-06-22 | 120 |
| thinking-claude | framework | 2026-08-04 | 120 |
| token-optimizer-mcp | MCP server | 2026-07-08 | 120 |
| token-savings-protocol | None | 2026-06-26 | 180 |
| tolaria | tool | 2026-06-22 | 180 |
| trailofbits-skills | plugin | 2026-06-22 | 180 |
| trigger-dev | platform | 2026-06-22 | 120 |
| ts-morph | tool | 2026-06-22 | 180 |
| txtai | framework | 2026-06-22 | 120 |
| typescript-mcp-server-generator | skill | 2026-06-22 | 180 |
| ui-tars-desktop | harness | 2026-06-22 | 120 |
| unity-mcp | MCP server | 2026-08-04 | 120 |
| vercel-ai | framework | 2026-06-22 | 120 |
| vercel-labs-skills | tool | 2026-06-22 | 180 |
| vercel-sandbox | platform | 2026-06-22 | 120 |
| vercel-workflow | framework | 2026-08-04 | 120 |
| vibecode-pro-max-kit | harness | 2026-06-22 | 120 |
| voltagent | framework | 2026-06-22 | 120 |
| waza-microsoft | tool | 2026-06-22 | 180 |
| weave-ataraxy | tool | 2026-06-22 | 180 |
| web-access | skill | 2026-06-22 | 180 |
| web-quality-skills | skill | 2026-06-22 | 180 |
| webclaw | tool | 2026-06-22 | 180 |
| x64dbg-mcp-server | MCP server | 2026-08-24 | 120 |
| zeroshot | harness | 2026-06-22 | 120 |

_0 eval(s) carry no `**Last verified:**` date (field presence is gated separately by `backfill-lastverified.py`)._
<!-- WATCHLIST:STALE:END -->

## 4. Unverified claims & measurement backlog (23)

**Unverified token-savings claims (22).** CATALOG rows with a numeric token-savings headline whose eval is not run-backed (`MEASURED`/`RUN`). Run the token-savings protocol to verify, or add an in-row disclaimer.

| Tool | Evidence | Disclaimer in row? |
|------|----------|--------------------|
| 9routerx | SOURCE-ONLY | yes |
| ACE (agentic-context-engine) | SOURCE-ONLY | no |
| buried-injections | SOURCE-ONLY | no |
| claude-code-memory-setup | REVIEW | yes |
| claw-compactor | REVIEW | no |
| cocoindex-code | REVIEW | no |
| code-context-engine | REVIEW | no |
| context-mode | REVIEW | no |
| GenericAgent | REVIEW | no |
| gortex | REVIEW | no |
| h5i | SOURCE-ONLY | no |
| hslice | SOURCE-ONLY | no |
| LeanKG | SOURCE-ONLY | yes |
| MemKernel | SOURCE-ONLY | yes |
| OmniRoute | SOURCE-ONLY | yes |
| rtk | REVIEW | no |
| semble | REVIEW | no |
| SocratiCode | REVIEW | no |
| token-optimizer-mcp | REVIEW | no |
| TokenForge | SOURCE-ONLY | yes |
| tokensafe | SOURCE-ONLY | yes |
| vieforge | SOURCE-ONLY | no |

**ADOPT skills lacking measured backing (1).** ADOPT-verdict skill evals not yet graduated to a measured run (#38): cc-skills-golang.

<!-- WATCHLIST:END -->
