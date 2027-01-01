# Tool Comparison

All 1657 tools from CATALOG.md with dev loop stage, automation capability, pricing, and evaluation status at a glance.

**Verdict vocabulary** (per [ADR-0005](docs/adr/0005-verdict-vocabulary.md), implemented in #69):

- **ADOPT** / **KEEP** — recommended (KEEP = already installed & validated); run-backed or disclaimered.
- **CONDITIONAL** — a real conditional verdict on a tool we actually exercised (`Evidence` MEASURED/RUN), or one carrying a genuine `adopt-if:` condition.
- **SKIP** / **DEFER** — evaluated and not recommended (now), incl. license-disqualified tools.
- **discovery-log** — a catalogued *lead*, not a verdict: surfaced in triage but never exercised (`Evidence` REVIEW/SOURCE-ONLY). The eval's tentative read is notes, not a recommendation. Excluded from verdict-sync (D) and verdict-evidence (K). Promote to a real verdict by exercising the tool.

## Plan

| Tool | Type | Auto | Free | Evaluated | Evidence |
|------|------|------|------|------|------|
| CLI-Anything | tool | | ✓ | SKIP | REVIEW |
| claude-code-templates | tool | | ✓ | SKIP | REVIEW |
| portly | tool | | ✓ | discovery-log | SOURCE-ONLY |
| claude-hud | plugin | ✓ | ✓ | CONDITIONAL | RUN |
| ccstatusline | plugin | ✓ | ✓ | SKIP | REVIEW |
| effortless | plugin | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| dsh-TUI | plugin | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| codegraph | tool | ✓ | ✓ | ADOPT | MEASURED |
| xerj | MCP server | ✓ | ✓ | CONDITIONAL | REVIEW |
| redhat-et/ripwire | tool |  | ✓ | ADOPT | MEASURED |
| onramp | skill | | ✓ | discovery-log | SOURCE-ONLY |
| codedna | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| code-review-graph | tool | | ✓ | discovery-log | REVIEW |
| context7 | MCP server | ✓ | ✓ | KEEP | RUN |
| herdr-architect | tool | | ✓ | discovery-log | SOURCE-ONLY |
| Apple Docs 2.0 MCP | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| feature-dev | plugin | | ✓ | KEEP | MEASURED |
| turbo | skill | | ✓ | discovery-log | SOURCE-ONLY |
| dev-cycle | skill | | ✓ | discovery-log | SOURCE-ONLY |
| graphify | skill | | ✓ | CONDITIONAL | MEASURED |
| zerogrep | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| graphicle | tool | | ✓ | discovery-log | SOURCE-ONLY |
| symbolhop | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| source-reading-methodology | skill | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| gentleman-book-mcp | MCP server | ✓ | ✓ | SKIP | REVIEW |
| git-mcp | MCP server | ✓ | ✓ | discovery-log | REVIEW |
| GSD (Get Shit Done) | framework | | ✓ | KEEP | MEASURED |
| spec-kitty | framework | | ✓ | SKIP | REVIEW |
| elephant-goldfish-model | plugin | | ✓ | CONDITIONAL | MEASURED |
| ouroboros | framework | ✓ | ✓ | CONDITIONAL | REVIEW |
| system-design-skill | skill | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| greenlight | plugin | | ✓ | discovery-log | SOURCE-ONLY |
| jaekit | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| forge | tool | | ✓ | SKIP | SOURCE-ONLY |
| Foreman | plugin | | ✓ | discovery-log | SOURCE-ONLY |
| mythical-agent-month | skill | | ✓ | discovery-log | SOURCE-ONLY |
| superbrainstorming | plugin | | ✓ | SKIP | SOURCE-ONLY |
| claude-spring-architect | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| CodeJury | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| know-before-act | skill | | ✓ | SKIP | SOURCE-ONLY |
| margincue | tool | | ✓ | discovery-log | SOURCE-ONLY |
| requirement-ledger | skill | | ✓ | discovery-log | SOURCE-ONLY |
| mdwitr0/kb | tool | | ✓ | discovery-log | SOURCE-ONLY |
| vectora-os/kit | framework | | ✓ | discovery-log | SOURCE-ONLY |
| claude-sdlc-skills | skill | | ✓ | discovery-log | SOURCE-ONLY |
| my-ai-coding-workflow | skill | | ✓ | discovery-log | SOURCE-ONLY |
| learn-from-lessons | skill | | ✓ | discovery-log | SOURCE-ONLY |
| cli-faq-shortcuts | skill | | ✓ | discovery-log | SOURCE-ONLY |
| nomore | tool | | ✓ | SKIP | SOURCE-ONLY |
| vibe-coding-prompt-template | skill | | ✓ | SKIP | SOURCE-ONLY |
| waymark | tool | | ✓ | discovery-log | SOURCE-ONLY |
| claude-modular | framework | | ✓ | SKIP | REVIEW |
| spec-kit | framework | | ✓ | CONDITIONAL | RUN |
| project-blueprint | skill | | ✓ | discovery-log | SOURCE-ONLY |
| umbraloom | tool | | ✓ | discovery-log | SOURCE-ONLY |
| Finn-loop | skill | | ✓ | discovery-log | SOURCE-ONLY |
| pm-manager | skill | | ✓ | SKIP | SOURCE-ONLY |
| claude-code-spec-workflow | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| claude-code-my-workflow | tool | | ✓ | SKIP | SOURCE-ONLY |
| design.md | reference | | ✓ | discovery-log | SOURCE-ONLY |
| ccpm | skill | | ✓ | discovery-log | REVIEW |
| roost | tool | | ✓ | discovery-log | SOURCE-ONLY |
| featherspec | tool | | ✓ | discovery-log | SOURCE-ONLY |
| OpenSpec | framework | | ✓ | CONDITIONAL | MEASURED |
| BMAD-METHOD | framework | | ✓ | SKIP | REVIEW |
| 8090 Software Factory | platform | ✓ | | DEFER | REVIEW |
| software-factory-plugin | plugin | | ✓ | CONDITIONAL | MEASURED |
| factory (addyosmani) | tool | | ✓ | discovery-log | SOURCE-ONLY |
| ai-sdlc-factory | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| spec_driven_develop | skill | | ✓ | discovery-log | REVIEW |
| reversa | framework | ✓ | ✓ | discovery-log | REVIEW |
| flow-next | plugin | ✓ | ✓ | discovery-log | REVIEW |
| mdn/mcp | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| opensrc | tool | | ✓ | discovery-log | REVIEW |
| planning-with-files | skill | | ✓ | SKIP | REVIEW |
| reporails/cli | tool | | $ | discovery-log | SOURCE-ONLY |
| agentcop | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| itsthecsguy-ratchet | tool | | ✓ | CONDITIONAL | MEASURED |
| GoodCode | tool | | ✓ | discovery-log | SOURCE-ONLY |
| ubench | skill | | ✓ | discovery-log | SOURCE-ONLY |
| claude-ready | tool | | ✓ | discovery-log | SOURCE-ONLY |
| claude-md-doctor | tool | | ✓ | discovery-log | SOURCE-ONLY |
| agents-contract | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| r-doc | skill | | ✓ | discovery-log | SOURCE-ONLY |
| deckhand | skill | | ✓ | SKIP | SOURCE-ONLY |
| dont-reinvent | skill | | ✓ | discovery-log | SOURCE-ONLY |
| open-skill-sunset | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| repomix | tool | | ✓ | CONDITIONAL | RUN |
| gitingest | tool | | ✓ | CONDITIONAL | MEASURED |
| repoprompt-ce | tool | | ✓ | discovery-log | SOURCE-ONLY |
| markitdown | tool | | ✓ | ADOPT | MEASURED |
| docling | tool | | ✓ | CONDITIONAL | REVIEW |
| eleven | tool | | ✓ | discovery-log | SOURCE-ONLY |
| decomp.wtf | tool | | ✓ | SKIP | SOURCE-ONLY |
| rea | tool | | ✓ | discovery-log | SOURCE-ONLY |
| MinerU | tool | | ✓ | discovery-log | SOURCE-ONLY |
| deepwiki-rs | tool | | ✓ | discovery-log | SOURCE-ONLY |
| serena | MCP server | ✓ | ✓ | ADOPT | MEASURED |
| pensieve | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| neuromesh | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| symbolpeek-mcp | MCP server | ✓ | ✓ | SKIP | SOURCE-ONLY |
| ts-morph | tool | | ✓ | CONDITIONAL | RUN |
| ast-grep | tool | ✓ | ✓ | discovery-log | REVIEW |
| codemod | framework | ✓ | ✓ | discovery-log | REVIEW |
| jscodeshift | tool | ✓ | ✓ | discovery-log | REVIEW |
| comby | tool | ✓ | ✓ | discovery-log | REVIEW |
| gritql | tool | ✓ | ✓ | discovery-log | REVIEW |
| LibCST | framework | ✓ | ✓ | discovery-log | REVIEW |
| repowise | tool | ✓ | ✓/$ | discovery-log | REVIEW |
| PocketFlow-Tutorial-Codebase-Knowledge | tool | ✓ | ✓ | discovery-log | REVIEW |
| Vesalius | tool | ✓ | | SKIP | SOURCE-ONLY |
| floorplan | tool | | ✓ | discovery-log | SOURCE-ONLY |
| stack-diagram | skill | | ✓ | discovery-log | SOURCE-ONLY |
| noda | tool | | ✓ | discovery-log | SOURCE-ONLY |
| mycel | tool | | ✓ | discovery-log | SOURCE-ONLY |
| Interactive-Map-Builder | tool | | ✓ | discovery-log | SOURCE-ONLY |
| fpga-project-analyzer | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| codebase-map | skill | | ✓ | discovery-log | SOURCE-ONLY |
| project-mentor | skill | | ✓ | discovery-log | SOURCE-ONLY |
| rederive | skill | | ✓ | discovery-log | SOURCE-ONLY |
| code-slowmo | skill | | ✓ | discovery-log | SOURCE-ONLY |
| claude-context | MCP server | ✓ | ✓ | CONDITIONAL | REVIEW |
| cocoindex-code | tool | ✓ | ✓ | discovery-log | REVIEW |
| sem | tool | ✓ | ✓ | discovery-log | REVIEW |
| WhatHaveIDone | skill | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| carrick | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| semble | tool | ✓ | ✓ | CONDITIONAL | REVIEW |
| Understand-Anything | tool | | ✓ | discovery-log | MEASURED |
| codebase-design | skill | | ✓ | SKIP | REVIEW |
| domain-modeling | skill | | ✓ | SKIP | REVIEW |
| lld-skill | skill | | ✓ | discovery-log | SOURCE-ONLY |
| plannotator | tool | | ✓ | discovery-log | REVIEW |
| atlas (papapitufo) | plugin | | ✓ | discovery-log | SOURCE-ONLY |
| facet | MCP server | ✓ | ✓ | SKIP | SOURCE-ONLY |
| easel | tool | | ✓ | SKIP | SOURCE-ONLY |
| human-in-the-loop | plugin | | ✓ | discovery-log | SOURCE-ONLY |
| mergegate | tool | | ✓ | discovery-log | SOURCE-ONLY |
| Remarc | tool | | ✓ | discovery-log | SOURCE-ONLY |
| scrawl | tool | | ✓ | discovery-log | SOURCE-ONLY |
| big-arrow-on-the-screen | tool | | ✓ | discovery-log | SOURCE-ONLY |
| code-context-engine | MCP server | ✓ | ✓ | CONDITIONAL | REVIEW |
| trace-mcp | MCP server | ✓ | ✓ | discovery-log | REVIEW |
| jevgrep | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| sieve | tool | | ✓ | discovery-log | SOURCE-ONLY |
| graphrelay | tool | | ✓ | SKIP | SOURCE-ONLY |
| SocratiCode | tool | ✓ | ✓ | discovery-log | REVIEW |
| gortex | MCP server | ✓ | ✓ | CONDITIONAL | REVIEW |
| hslice | tool | | ✓ | discovery-log | SOURCE-ONLY |
| codebase-to-course | skill | | ✓ | SKIP | REVIEW |
| explain-for-dumb | skill | | ✓ | discovery-log | SOURCE-ONLY |
| sourcebot | platform | ✓ | ✓ | discovery-log | REVIEW |
| fireworks-open-eli5 | skill | | ✓ | discovery-log | SOURCE-ONLY |
| show-me | skill | | ✓ | discovery-log | SOURCE-ONLY |
| ikea-style-manual | skill | | ✓ | discovery-log | SOURCE-ONLY |
| StructSmith | tool | | ✓ | discovery-log | SOURCE-ONLY |
| terravision | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| wadah-engine | MCP server | ✓ | ✓ | SKIP | SOURCE-ONLY |
| LeanKG | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| harness-audit | skill | | ✓ | discovery-log | SOURCE-ONLY |
| senior-fde | skill | ✓ | ✓ | discovery-log | SOURCE-ONLY |

## Implement

| Tool | Type | Auto | Free | Evaluated | Evidence |
|------|------|------|------|------|------|
| OpenFactory | tool |  |  | discovery-log | SOURCE-ONLY |
| Claudus | tool |  | ✓ | discovery-log | SOURCE-ONLY |
| lease-please | tool |  |  | discovery-log | SOURCE-ONLY |
| agency-agents | harness | | ✓ | SKIP | REVIEW |
| ryph | platform | | ✓ | discovery-log | SOURCE-ONLY |
| cindy | tool | | ✓ | discovery-log | SOURCE-ONLY |
| QuireAi | tool | | ✓ | discovery-log | SOURCE-ONLY |
| sol-skill | skill | ✓ | ✓ | SKIP | SOURCE-ONLY |
| astra-flash-orchestrator | tool | | ✓ | discovery-log | SOURCE-ONLY |
| CoordClaw | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| IvyClaw | framework | | ✓ | SKIP | SOURCE-ONLY |
| opendot | harness | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| filesnap | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| oops | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| mulligan | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| turnpack | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| agent-orchestrator | tool | ✓ | ✓ | discovery-log | REVIEW |
| sigbound | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| agmsg | tool | ✓ | ✓ | discovery-log | REVIEW |
| pulsar | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| aidlc-workflows | framework | | ✓ | SKIP | REVIEW |
| arrow-js | framework | | ✓ | SKIP | REVIEW |
| beads | tool | ✓ | ✓ | KEEP | MEASURED |
| succubus | tool | ✓ | ✓ | SKIP | SOURCE-ONLY |
| fleetpost | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| geckobox | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| team-machine | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| agora-mesh | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| agent-link | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| reason-network | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| CallBoard | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| factory (browser-use) | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| Ui_Nexus_Agent | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| ripple | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| imbo | tool | | ✓ | discovery-log | SOURCE-ONLY |
| flopwire | tool | | ✓ | discovery-log | SOURCE-ONLY |
| myco | tool | | ✓ | discovery-log | SOURCE-ONLY |
| omux | tool | | ✓ | SKIP | SOURCE-ONLY |
| freemux | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| aster | harness | | ✓ | SKIP | SOURCE-ONLY |
| agent-harness | harness | | ✓ | SKIP | SOURCE-ONLY |
| caveman | skill | | ✓ | ADOPT | MEASURED |
| i-have-adhd | skill | | ✓ | CONDITIONAL | MEASURED |
| inference-optimisation-skill | skill | | ✓ | discovery-log | SOURCE-ONLY |
| tldr | skill | | ✓ | discovery-log | SOURCE-ONLY |
| claude-terse | plugin | | ✓ | SKIP | SOURCE-ONLY |
| cherry-studio | platform | | ✓ | SKIP | REVIEW |
| eigent | platform | ✓ | ✓ | SKIP | REVIEW |
| herdr | tool | | ✓ | CONDITIONAL | REVIEW |
| herdr-gpui | tool | | ✓ | discovery-log | SOURCE-ONLY |
| herdr-kanso | tool | | ✓ | discovery-log | SOURCE-ONLY |
| herdr-over9k | plugin | ✓ | ✓ | CONDITIONAL | MEASURED |
| herdr-core | tool | | ✓ | CONDITIONAL | REVIEW |
| herdr-app | tool | | ✓ | CONDITIONAL | RUN |
| cmux | tool | | ✓/$ | CONDITIONAL | RUN |
| openwork | platform | | ✓ | CONDITIONAL | RUN |
| coordinator | skill | | ✓ | discovery-log | SOURCE-ONLY |
| sno-station | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| claurst | harness | | ✓ | SKIP | REVIEW |
| claude-code-harness | harness | | ✓ | SKIP | REVIEW |
| dot-reflex | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| castra | harness | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| touri | tool | | ✓ | discovery-log | SOURCE-ONLY |
| elu | tool | | ✓ | discovery-log | SOURCE-ONLY |
| claude-xcode-agent | tool | | ✓ | discovery-log | SOURCE-ONLY |
| claude-code-router | tool | | ✓ | discovery-log | RUN |
| gemini-web-bridge | tool | | ✓ | discovery-log | SOURCE-ONLY |
| free-claude-code | tool | | ✓ | CONDITIONAL | REVIEW |
| 9routerx | tool | ✓ | ✓ | SKIP | SOURCE-ONLY |
| cursor-bridge | tool | | ✓ | SKIP | SOURCE-ONLY |
| codex-bridge | plugin | | ✓ | discovery-log | SOURCE-ONLY |
| CLIProxyAPI | tool | | ✓ | CONDITIONAL | REVIEW |
| litellm | tool | ✓ | ✓ | CONDITIONAL | REVIEW |
| community-claude-code | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| bifrost | tool | ✓ | ✓ | discovery-log | REVIEW |
| claude-code-staff-engineer | harness | | ✓ | SKIP | REVIEW |
| claude-squad | tool | | ✓ | CONDITIONAL | RUN |
| paperclip | platform | ✓ | ✓ | CONDITIONAL | REVIEW |
| mission-control | platform | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| shift | harness | ✓ | ✓ | CONDITIONAL | REVIEW |
| modulator | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| Oria | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| OpenSwarm | tool | | ✓ | discovery-log | SOURCE-ONLY |
| codant | harness | | ✓ | discovery-log | SOURCE-ONLY |
| claude-manager | tool | | ✓ | discovery-log | SOURCE-ONLY |
| hub (icons8) | tool | | ✓ | discovery-log | SOURCE-ONLY |
| Chord | tool | | ✓ | discovery-log | SOURCE-ONLY |
| CrossNode | tool | | ✓ | discovery-log | SOURCE-ONLY |
| godbot | tool | | ✓ | discovery-log | SOURCE-ONLY |
| AnywhereAI | tool | | ✓ | discovery-log | SOURCE-ONLY |
| all-in-1-swarm | tool | | ✓ | discovery-log | SOURCE-ONLY |
| sleepytoken | tool | | ✓ | discovery-log | SOURCE-ONLY |
| antigravity-kit | tool | | ✓ | discovery-log | SOURCE-ONLY |
| SakanaCode | harness | | ✓ | discovery-log | SOURCE-ONLY |
| foreman (ilkemerol) | tool | ✓ | ✓ | discovery-log | RUN |
| numbrone | tool | | ✓ | discovery-log | SOURCE-ONLY |
| ai4ai | tool | | ✓ | discovery-log | SOURCE-ONLY |
| KLIDE | tool | | ✓ | discovery-log | SOURCE-ONLY |
| mast | plugin | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| vibe-kanban | tool | | ✓ | discovery-log | SOURCE-ONLY |
| satellites | tool | | ✓ | discovery-log | SOURCE-ONLY |
| zack | tool | | ✓ | discovery-log | SOURCE-ONLY |
| kanzo | tool | | ✓ | discovery-log | SOURCE-ONLY |
| clara | tool | | ✓ | discovery-log | SOURCE-ONLY |
| orca | platform | ✓ | ✓ | CONDITIONAL | RUN |
| claudes-workbench | plugin | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| claude-antigravity | plugin | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| DSH-projects | plugin | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| t3code | platform | | ✓ | CONDITIONAL | REVIEW |
| vmbridge | tool | | ✓ | discovery-log | SOURCE-ONLY |
| agentbox | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| codex-mobile-bridge | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| CodeRail | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| callmeclaude | tool | | ✓ | discovery-log | SOURCE-ONLY |
| paddock | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| Pi-Remote | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| cheap-ag | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| frugent | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| OpenFusion | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| groundcrew | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| mestrecs/skills | skill | | ✓ | SKIP | SOURCE-ONLY |
| openrig | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| tucano | tool | | ✓ | discovery-log | SOURCE-ONLY |
| agent-dispatcher | tool | | ✓ | discovery-log | SOURCE-ONLY |
| cedr | tool | | ✓ | discovery-log | SOURCE-ONLY |
| crewchief | plugin | | ✓ | discovery-log | SOURCE-ONLY |
| cospan | tool | | ✓ | discovery-log | SOURCE-ONLY |
| openfabriq | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| diri | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| cross-harness | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| Parallax | plugin | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| poo | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| xq | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| iosmux | MCP server | | ✓ | discovery-log | SOURCE-ONLY |
| fullstop | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| walle | skill | | ✓ | discovery-log | SOURCE-ONLY |
| overseer | tool | ✓ | ✓ | SKIP | SOURCE-ONLY |
| crewyard | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| orchestra | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| hermes-conductor | reference | | ✓ | discovery-log | SOURCE-ONLY |
| task-state-guard | tool | | ✓ | discovery-log | SOURCE-ONLY |
| skein | tool | | ✓ | discovery-log | SOURCE-ONLY |
| conflux-agent-workflow-2026 | tool | ✓ | ✓ | SKIP | SOURCE-ONLY |
| flow (Aixle) | platform | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| esf | platform | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| multiplayer-ai | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| deadeye-cc | plugin | ✓ | ✓ | discovery-log | MEASURED |
| open-effort | plugin | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| model-citizen | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| stalemap | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| landmines | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| tetriz-harness | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| opus-manager | skill | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| pitroom | tool | | ✓ | discovery-log | SOURCE-ONLY |
| turbo-save | tool | | ✓ | discovery-log | SOURCE-ONLY |
| offload-mcp-server | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| clodfarm | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| cachebeat | skill | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| cache-tax | plugin | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| jev-use | plugin | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| quicksilver | skill | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| claude-code-routing | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| modelplan | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| magpie | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| tokenflux | tool | | ✓ | discovery-log | SOURCE-ONLY |
| usagetrim | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| codex-kit | tool | | ✓ | discovery-log | SOURCE-ONLY |
| ohmyrust | tool | | ✓ | discovery-log | SOURCE-ONLY |
| rewrite-it-in-rust | plugin | | ✓ | discovery-log | SOURCE-ONLY |
| HolyClaude | platform | ✓ | ✓ | discovery-log | REVIEW |
| Nimbalyst | platform | | ✓ | SKIP | REVIEW |
| agent-of-empires | tool | | ✓ | SKIP | REVIEW |
| claude-command-center | tool | | ✓ | discovery-log | SOURCE-ONLY |
| agent-standup | tool | | ✓ | discovery-log | SOURCE-ONLY |
| swarmy | tool | | ✓ | discovery-log | SOURCE-ONLY |
| agentplay | tool | | ✓ | discovery-log | SOURCE-ONLY |
| useagent | tool | | ✓ | SKIP | SOURCE-ONLY |
| vicoa | platform | | ✓ | discovery-log | SOURCE-ONLY |
| AgentsMesh | platform | ✓ | ✓ | SKIP | REVIEW |
| claude-task-master | tool | | ✓ | SKIP | REVIEW |
| claude-codex-project-os | tool | | ✓ | discovery-log | SOURCE-ONLY |
| capa | tool | | ✓ | discovery-log | REVIEW |
| ai-rules-sync | tool | | ✓ | discovery-log | SOURCE-ONLY |
| skills-manage | tool | | ✓ | SKIP | REVIEW |
| cc-devenv-doctor | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| skill-view | tool | | ✓ | discovery-log | SOURCE-ONLY |
| align-dev | tool | | ✓ | SKIP | REVIEW |
| cc-switch | tool | | ✓ | SKIP | REVIEW |
| claude-account | tool | | ✓ | discovery-log | SOURCE-ONLY |
| claude-multi-desktop | tool | | ✓ | discovery-log | SOURCE-ONLY |
| claude-rotate | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| BossConsole | platform | | ✓ | SKIP | SOURCE-ONLY |
| bettercode | tool | | ✓ | SKIP | SOURCE-ONLY |
| commit-commands | plugin | | ✓ | SKIP | REVIEW |
| turboship | skill | | ✓ | discovery-log | SOURCE-ONLY |
| joggernaut | skill | | ✓ | discovery-log | SOURCE-ONLY |
| compound-engineering | plugin | | ✓ | discovery-log | REVIEW |
| context-mode | MCP server | ✓ | ✓ | CONDITIONAL | REVIEW |
| Continuous-Claude-v3 | harness | ✓ | ✓ | SKIP | REVIEW |
| CowAgent | harness | | ✓ | SKIP | REVIEW |
| deer-flow | harness | | ✓ | SKIP | REVIEW |
| DeepSeek-Reasonix | platform | | ✓ | discovery-log | REVIEW |
| dify | platform | | ✓ | SKIP | REVIEW |
| activepieces | platform | | ✓ | SKIP | SOURCE-ONLY |
| onyx | platform | | ✓ | SKIP | SOURCE-ONLY |
| dmux | tool | | ✓ | SKIP | REVIEW |
| ECC | harness | | ✓ | CONDITIONAL | RUN |
| helixharness | harness | | ✓ | discovery-log | SOURCE-ONLY |
| fast-agent | framework | | ✓ | discovery-log | REVIEW |
| Flowise | platform | | ✓ | SKIP | REVIEW |
| langflow | platform | | ✓ | SKIP | SOURCE-ONLY |
| forkd | tool | | ✓ | discovery-log | REVIEW |
| gastown | tool | | ✓ | discovery-log | RUN |
| claude-codex-coop | plugin | | ✓ | discovery-log | SOURCE-ONLY |
| gemlatch | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| geminidock | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| duo | tool | | ✓ | discovery-log | SOURCE-ONLY |
| cline-pilot | skill | | ✓ | discovery-log | SOURCE-ONLY |
| bricks | tool | | ✓ | discovery-log | SOURCE-ONLY |
| ai-design-check | tool | | ✓ | discovery-log | SOURCE-ONLY |
| claude-resocket-plugin | plugin | | ✓ | SKIP | SOURCE-ONLY |
| buildd | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| stargate | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| agent-bridge | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| pullboard | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| p3-stack | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| agentweaver | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| goose | platform | | ✓ | discovery-log | RUN |
| spark-ace-harness | harness | | ✓ | discovery-log | SOURCE-ONLY |
| open-interpreter | harness | | ✓ | discovery-log | REVIEW |
| kilocode | platform | | ✓ | discovery-log | REVIEW |
| grok-cli | platform | | ✓ | discovery-log | REVIEW |
| Kaku | tool | | ✓ | SKIP | REVIEW |
| VelaTerm | tool | | ✓ | discovery-log | SOURCE-ONLY |
| jcode | harness | | ✓ | discovery-log | REVIEW |
| gstack | harness | | ✓ | CONDITIONAL | MEASURED |
| gbrain | harness | | ✓ | SKIP | SOURCE-ONLY |
| happy | platform | | $ | discovery-log | REVIEW |
| harness | skill | | ✓ | SKIP | REVIEW |
| headroom | tool | ✓ | ✓ | CONDITIONAL | MEASURED |
| TokenEconomizer | plugin | ✓ | ✓ | CONDITIONAL | RUN |
| token-diet | plugin | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| pithio | tool | | ✓ | discovery-log | SOURCE-ONLY |
| tokensafe | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| context-hygiene | plugin | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| fresh-context | plugin | | ✓ | discovery-log | SOURCE-ONLY |
| billion-context | plugin | ✓ | ✓ | SKIP | SOURCE-ONLY |
| jCodeMunch-MCP | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| compact-adviser | plugin | ✓ | ✓/$ | discovery-log | SOURCE-ONLY |
| taskcut | plugin | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| opus-tuner-claude-skill | skill | | ✓ | discovery-log | SOURCE-ONLY |
| tokencut | tool | ✓ | ✓ | SKIP | SOURCE-ONLY |
| ctxwise | tool | | ✓ | discovery-log | SOURCE-ONLY |
| context-guard | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| claude-context-optimizer | plugin | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| hive | harness | | ✓ | SKIP | REVIEW |
| humanlayer | harness | | ✓ | SKIP | REVIEW |
| KARIMO | plugin | | ✓ | SKIP | REVIEW |
| LangGraph | framework | | ✓ | SKIP | REVIEW |
| deer-workflow | framework | | ✓ | discovery-log | SOURCE-ONLY |
| langhost | framework | | ✓ | discovery-log | SOURCE-ONLY |
| LangChain.js | framework | | ✓ | SKIP | REVIEW |
| LangGraph.js | framework | | ✓ | SKIP | REVIEW |
| langchain | framework | | ✓ | SKIP | REVIEW |
| autogen | framework | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| MetaGPT | framework | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| llama_index | framework | ✓ | ✓ | SKIP | SOURCE-ONLY |
| semantic-kernel | framework | ✓ | ✓ | SKIP | SOURCE-ONLY |
| smolagents | framework | ✓ | ✓ | SKIP | SOURCE-ONLY |
| dspy | framework | ✓ | ✓ | SKIP | SOURCE-ONLY |
| crewAI | framework | | ✓ | SKIP | REVIEW |
| future-agi-omega | framework | | ✓ | discovery-log | SOURCE-ONLY |
| praisonai | framework | | ✓ | SKIP | SOURCE-ONLY |
| KADATH | framework | | ✓ | discovery-log | SOURCE-ONLY |
| vercel-ai | framework | | ✓ | discovery-log | REVIEW |
| antigravity-sdk-python | framework | | ✓ | SKIP | REVIEW |
| pydantic-ai | framework | | ✓ | SKIP | REVIEW |
| voltagent | framework | ✓ | ✓/$ | SKIP | REVIEW |
| agent-kit | framework | ✓ | ✓ | SKIP | REVIEW |
| agno | framework | ✓ | ✓ | SKIP | SOURCE-ONLY |
| conductor | framework | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| cee | framework | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| inngest | framework | ✓ | ✓ | SKIP | SOURCE-ONLY |
| cloudflare/agents | framework | ✓ | ✓ | SKIP | SOURCE-ONLY |
| microsoft/agent-framework | framework | | ✓ | SKIP | REVIEW |
| lobehub | platform | | ✓ | SKIP | REVIEW |
| nanoclaw | platform | | ✓ | SKIP | REVIEW |
| nanobot | harness | ✓ | ✓ | SKIP | REVIEW |
| Hermes Agent | harness | ✓ | ✓ | discovery-log | REVIEW |
| flue | framework | | ✓ | discovery-log | SOURCE-ONLY |
| moltworker | tool | | ✓ | discovery-log | SOURCE-ONLY |
| hermes-webui | platform | | ✓ | discovery-log | SOURCE-ONLY |
| agentgpt | platform | | ✓ | SKIP | SOURCE-ONLY |
| khoj | platform | ✓ | ✓ | SKIP | SOURCE-ONLY |
| mindsdb/minds | platform | ✓ | ✓ | SKIP | SOURCE-ONLY |
| oh-my-claudecode | harness | | ✓ | discovery-log | REVIEW |
| oh-my-agent | harness | | ✓ | discovery-log | SOURCE-ONLY |
| homebased | tool | | ✓ | discovery-log | SOURCE-ONLY |
| oh-my-openagent | harness | | ✓ | SKIP | REVIEW |
| lazycodex | harness | ✓ | ✓ | discovery-log | REVIEW |
| oh-my-pi | platform | | ✓ | SKIP | REVIEW |
| omp-best-of | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| omnigent | framework | | ✓ | discovery-log | REVIEW |
| opencode | platform | | ✓ | CONDITIONAL | MEASURED |
| crush | platform | | ✓ | SKIP | REVIEW |
| deepseek-harness | harness | | ✓ | CONDITIONAL | REVIEW |
| grok-build | harness | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| dsh-ios | plugin | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| turbotap | tool | | ✓ | discovery-log | SOURCE-ONLY |
| mobilecode | harness | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| simfleet | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| opencode-simulator | plugin | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| PortPilot | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| plandex | platform | ✓ | ✓ | SKIP | REVIEW |
| sutra | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| orchestra (TheAlejo160) | tool | | ✓ | discovery-log | SOURCE-ONLY |
| harness-relay | tool | | ✓ | discovery-log | SOURCE-ONLY |
| nekotrail | tool | | ✓ | discovery-log | SOURCE-ONLY |
| agent-chief-of-staff | tool | | ✓ | discovery-log | SOURCE-ONLY |
| Wardens | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| devvm | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| sandbox-mcp | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| forgecode | harness | | ✓ | discovery-log | REVIEW |
| opencode-swarm | plugin | | ✓ | discovery-log | REVIEW |
| OpenHands | platform | | ✓ | discovery-log | RUN |
| daytona | platform | ✓ | ✓/$ | SKIP | REVIEW |
| agent-sandbox | tool | ✓ | ✓ | discovery-log | REVIEW |
| axern | tool | ✓ | ✓ | SKIP | SOURCE-ONLY |
| strands-agents/box | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| Wiggle | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| tabby | platform | ✓ | ✓ | discovery-log | REVIEW |
| Archon | platform | ✓ | ✓ | discovery-log | REVIEW |
| sim | platform | ✓ | ✓/$ | SKIP | REVIEW |
| haystack | framework | ✓ | ✓ | SKIP | REVIEW |
| Portkey-gateway | tool | ✓ | ✓ | CONDITIONAL | REVIEW |
| TrustGate | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| OmniRoute | tool | ✓ | ✓ | SKIP | SOURCE-ONLY |
| baml | framework | ✓ | ✓ | SKIP | REVIEW |
| moai-adk | plugin | ✓ | ✓ | discovery-log | REVIEW |
| TanStack-cli | tool | ✓ | ✓ | discovery-log | REVIEW |
| mastra | framework | ✓ | ✓ | SKIP | REVIEW |
| pydantic-deepagents | framework | ✓ | ✓ | SKIP | REVIEW |
| pi-subagents | plugin | ✓ | ✓ | discovery-log | REVIEW |
| CopilotKit | framework | ✓ | ✓ | SKIP | REVIEW |
| tambo | framework | ✓ | ✓ | SKIP | SOURCE-ONLY |
| agent-native | framework | ✓ | ✓ | SKIP | SOURCE-ONLY |
| assistant-ui | framework | ✓ | ✓ | SKIP | SOURCE-ONLY |
| hashbrown | framework | ✓ | ✓ | SKIP | SOURCE-ONLY |
| OpenGenerativeUI | framework | ✓ | ✓ | SKIP | SOURCE-ONLY |
| json-render | framework | ✓ | ✓ | SKIP | SOURCE-ONLY |
| mcp-ui | framework | ✓ | ✓ | SKIP | SOURCE-ONLY |
| agentscope | framework | ✓ | ✓ | SKIP | REVIEW |
| open-multi-agent | framework | ✓ | ✓ | SKIP | REVIEW |
| eino | framework | ✓ | ✓ | SKIP | REVIEW |
| vercel/workflow | framework | ✓ | ✓/$ | SKIP | SOURCE-ONLY |
| proof-of-done-loop | tool | ✓ | ✓ | SKIP | SOURCE-ONLY |
| TRACE | plugin | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| agent-flow | skill | ✓ | ✓ | SKIP | SOURCE-ONLY |
| timeboxed-execution | skill | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| maintainer-autopilot | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| packrehearsal | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| osaurus | harness | ✓ | ✓ | discovery-log | REVIEW |
| aichat | harness | ✓ | ✓ | discovery-log | REVIEW |
| aider | harness | ✓ | ✓ | discovery-log | RUN |
| eve | harness | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| Trellis | harness | | ✓ | SKIP | SOURCE-ONLY |
| software-factory-harness | harness | | ✓ | SKIP | SOURCE-ONLY |
| command-code | harness | | ✓ | SKIP | SOURCE-ONLY |
| Baize | harness | | ✓ | discovery-log | SOURCE-ONLY |
| vieforge | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| codeAgent | harness | | ✓ | discovery-log | SOURCE-ONLY |
| phi | harness | | ✓ | discovery-log | SOURCE-ONLY |
| pi | harness | | ✓ | CONDITIONAL | REVIEW |
| Ling-Harness | harness | | ✓ | discovery-log | SOURCE-ONLY |
| pi-freehand | tool | | ✓ | discovery-log | SOURCE-ONLY |
| FreeHand | harness | | ✓ | CONDITIONAL | RUN |
| reverse-api-engineer | tool | ✓ | ✓ | CONDITIONAL | REVIEW |
| pi-gpui | tool | | ✓ | discovery-log | SOURCE-ONLY |
| FrontierAgent | harness | | ✓ | discovery-log | SOURCE-ONLY |
| Jixu | harness | | ✓ | discovery-log | SOURCE-ONLY |
| Ratchet (manobhisriram) | harness | ✓ | ✓ | discovery-log | MEASURED |
| acryl | harness | | ✓ | discovery-log | SOURCE-ONLY |
| LocalAI | platform | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| codex | harness | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| codex-with-chatgpt | tool | | ✓ | discovery-log | SOURCE-ONLY |
| codex-remote-pro | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| gpt-engineer | harness | ✓ | ✓ | SKIP | SOURCE-ONLY |
| SWE-agent | harness | ✓ | ✓ | SKIP | SOURCE-ONLY |
| no_human | harness | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| cruise | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| GST-Harness | harness | | ✓ | discovery-log | SOURCE-ONLY |
| claude-jr | harness | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| continue | harness | ✓ | ✓ | SKIP | SOURCE-ONLY |
| cline | harness | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| Roo-Code | harness | ✓ | ✓ | SKIP | SOURCE-ONLY |
| void | harness | ✓ | ✓ | SKIP | SOURCE-ONLY |
| GenericAgent | harness | ✓ | ✓ | discovery-log | REVIEW |
| gptme | harness | ✓ | ✓ | discovery-log | REVIEW |
| uncut | harness | | ✓ | discovery-log | SOURCE-ONLY |
| agent-purge | tool | | ✓ | discovery-log | SOURCE-ONLY |
| mini-harness | harness | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| zeroshot | harness | ✓ | ✓ | discovery-log | REVIEW |
| ccs | tool | ✓ | ✓ | discovery-log | REVIEW |
| mito | tool | ✓ | ✓/$ | discovery-log | REVIEW |
| freestyle | tool | | ✓ | discovery-log | REVIEW |
| beta9 | platform | ✓ | ✓/$ | SKIP | REVIEW |
| cua | harness | ✓ | ✓/$ | discovery-log | REVIEW |
| txtai | framework | ✓ | ✓ | SKIP | REVIEW |
| UI-TARS-desktop | harness | ✓ | ✓ | discovery-log | REVIEW |
| typesafe-computer-use | tool | ✓ | ✓/$ | discovery-log | SOURCE-ONLY |
| LongHorizon-Harness | harness | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| lcu | tool | | ✓ | discovery-log | SOURCE-ONLY |
| icode-dive | harness | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| opensquilla | tool | | ✓ | SKIP | REVIEW |
| architect-loop | skill |  | ✓ | CONDITIONAL | REVIEW |
| adhd | skill |  | ✓ | CONDITIONAL | REVIEW |
| sandboxd | tool | | ✓ | discovery-log | REVIEW |
| t3os | tool |  | ✓ | discovery-log | SOURCE-ONLY |
| bloomery | framework | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| vercel-sandbox | platform | | ✓/$ | discovery-log | REVIEW |
| qwen-code | platform | | ✓ | discovery-log | REVIEW |
| gemini-cli | platform | | ✓ | discovery-log | REVIEW |
| agents-cli | skill | | ✓ | discovery-log | REVIEW |
| ralph-claude-code | harness | ✓ | ✓ | discovery-log | RUN |
| ralph | harness | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| agent-autoloop | harness | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| rtk | tool | ✓ | ✓ | CONDITIONAL | REVIEW |
| ruflo | harness | | ✓ | discovery-log | REVIEW |
| sandcastle | framework | | ✓ | CONDITIONAL | RUN |
| nono | tool | ✓ | ✓ | CONDITIONAL | REVIEW |
| superpowers | plugin | | ✓ | ADOPT | SOURCE-ONLY |
| natural-intelligence | plugin | | ✓ | discovery-log | SOURCE-ONLY |
| orchestkit | plugin | ✓ | ✓ | SKIP | SOURCE-ONLY |
| eca | harness | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| durable-harness | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| be-ambitious-harness | skill | | ✓ | discovery-log | SOURCE-ONLY |
| driving-seat | skill | | ✓ | discovery-log | SOURCE-ONLY |
| letta-code | harness | ✓ | ✓ | discovery-log | REVIEW |
| OpenDevv | harness | | ✓ | SKIP | SOURCE-ONLY |
| strands-agents (harness-sdk) | framework | ✓ | ✓ | discovery-log | REVIEW |
| Aegis | skill | | ✓ | SKIP | REVIEW |
| Autoloom | harness | | ✓ | SKIP | SOURCE-ONLY |
| occam | skill | | ✓ | SKIP | SOURCE-ONLY |
| agentdock-mcp-harness | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| superset | tool | | ✓ | SKIP | REVIEW |
| implement | skill | | ✓ | SKIP | REVIEW |
| resolving-merge-conflicts | skill | | ✓ | ADOPT | MEASURED |
| codex-plugin-cc | plugin | | ✓ | discovery-log | REVIEW |
| agy-staff | plugin | | ✓ | discovery-log | SOURCE-ONLY |
| agy-fast | plugin | | ✓ | discovery-log | SOURCE-ONLY |
| agy-fast-rs | plugin | | ✓ | discovery-log | SOURCE-ONLY |
| antiglaude | tool | | ✓ | discovery-log | SOURCE-ONLY |
| agents-council | plugin | | ✓ | SKIP | SOURCE-ONLY |
| agencil | tool | | ✓ | discovery-log | SOURCE-ONLY |
| vibecode-pro-max-kit | harness | | ✓ | SKIP | REVIEW |
| re_gent | tool | | ✓ | discovery-log | REVIEW |
| ai-terminal-manager | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| sill | tool | | ✓ | discovery-log | SOURCE-ONLY |
| agent-launcher | tool | | ✓ | discovery-log | SOURCE-ONLY |
| jolo | tool | | ✓ | discovery-log | SOURCE-ONLY |
| rune | tool | | ✓ | SKIP | SOURCE-ONLY |
| h5i | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| cogit | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| cli-continues | tool | | ✓ | discovery-log | REVIEW |
| hermes (Vinyl-Davyl) | tool | | ✓ | discovery-log | SOURCE-ONLY |
| teleharness | tool | | ✓ | discovery-log | SOURCE-ONLY |
| export-md | tool | | ✓ | discovery-log | SOURCE-ONLY |
| ai-data-extractor | tool | | ✓ | SKIP | SOURCE-ONLY |
| weave | tool | ✓ | ✓ | discovery-log | REVIEW |
| moire | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| claude-bulkhead | plugin | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| airship | tool | | ✓ | discovery-log | SOURCE-ONLY |
| trace-file-lineage | tool | | ✓ | discovery-log | SOURCE-ONLY |
| phantom | platform | ✓ | ✓ | discovery-log | REVIEW |
| useagent | platform | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| rmux | tool | | ✓ | discovery-log | REVIEW |
| xtermium | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| ThinkTerm | tool | | ✓ | discovery-log | SOURCE-ONLY |
| MiMo-Code | platform | | ✓ | discovery-log | REVIEW |
| kimi-code | platform | | ✓ | discovery-log | REVIEW |
| gentle-ai | harness | ✓ | ✓ | discovery-log | REVIEW |
| smallcode | tool | | ✓ | discovery-log | REVIEW |
| clawcodex | harness | | ✓ | discovery-log | REVIEW |
| claudian | plugin | | ✓ | discovery-log | REVIEW |
| jetbrains-cc-gui | plugin | | ✓ | discovery-log | REVIEW |
| babysitter | harness | ✓ | ✓ | SKIP | SOURCE-ONLY |
| governed-agent-skills | plugin | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| PeerHarness | skill | | ✓ | discovery-log | SOURCE-ONLY |
| O9-RD-MAO-Governance | framework | | ✓ | discovery-log | SOURCE-ONLY |
| embedded-project-governance | skill | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| claude-rein | plugin | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| session-sentinel | plugin | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| vibe-wise | plugin | | ✓ | discovery-log | SOURCE-ONLY |
| tasktrooper | tool | | ✓ | discovery-log | SOURCE-ONLY |
| evocrew | harness | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| 24-billys | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| git-coworktree | tool | | ✓ | discovery-log | SOURCE-ONLY |
| clove | tool | | ✓ | discovery-log | SOURCE-ONLY |
| fireworks-branch-killer | tool | | ✓ | discovery-log | SOURCE-ONLY |
| kovra | tool | | ✓ | discovery-log | SOURCE-ONLY |
| seanswarm | skill | | ✓ | discovery-log | SOURCE-ONLY |
| agent-router | tool | | ✓ | discovery-log | SOURCE-ONLY |
| effort-pilot | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| rustify | tool | ✓ |  | discovery-log | SOURCE-ONLY |
| fcode | harness | ✓ | ✓ | discovery-log | SOURCE-ONLY |

## Verify

| Tool | Type | Auto | Free | Evaluated | Evidence |
|------|------|------|------|------|------|
| Bonker | tool |  |  | discovery-log | SOURCE-ONLY |
| agent-browser | tool | | ✓ | CONDITIONAL | RUN |
| playwriter | tool | | ✓ | discovery-log | REVIEW |
| agent-desktop | tool | ✓ | ✓ | CONDITIONAL | REVIEW |
| open-browser | tool | | ✓ | discovery-log | SOURCE-ONLY |
| KittyBrowser | tool | | ✓ | discovery-log | SOURCE-ONLY |
| aside-codemode | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| moli | tool | | ✓ | discovery-log | SOURCE-ONLY |
| codex-proofloop | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| codex-guard | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| web-quality-skills | skill | | ✓ | ADOPT | MEASURED |
| opencli | tool | | ✓ | discovery-log | SOURCE-ONLY |
| agent-chrome-relay | tool | | ✓ | discovery-log | SOURCE-ONLY |
| browser-use | framework | | ✓ | discovery-log | MEASURED |
| stagehand | framework | ✓ | ✓/$ | discovery-log | REVIEW |
| tandem | tool | | ✓ | discovery-log | SOURCE-ONLY |
| browserr | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| groundhog | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| trumanbox | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| nanobrowser | tool | | ✓ | SKIP | REVIEW |
| page-agent | tool | ✓ | ✓ | SKIP | REVIEW |
| CloakBrowser | tool | | ✓ | SKIP | REVIEW |
| chrome-devtools-mcp | MCP server | | ✓ | CONDITIONAL | MEASURED |
| axuse | MCP server | | ✓ | discovery-log | SOURCE-ONLY |
| scenario | framework | ✓ | ✓ | discovery-log | REVIEW |
| eval-genius | skill | | ✓ | discovery-log | SOURCE-ONLY |
| assay | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| agentagon | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| agent-eval-loop | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| aimock | tool | ✓ | ✓ | discovery-log | REVIEW |
| keploy | tool | ✓ | ✓ | discovery-log | REVIEW |
| agentic-playwright | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| web-agent-testers | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| midscene | tool | ✓ | ✓ | discovery-log | REVIEW |
| SceneProof | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| crossmatch | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| evalview | MCP server | ✓ | ✓ | SKIP | REVIEW |
| otpkit | MCP server | | ✓ | discovery-log | SOURCE-ONLY |
| autologin-mcp | MCP server | | ✓ | discovery-log | SOURCE-ONLY |
| playwright | MCP server | | ✓ | ADOPT | RUN |
| mobile-runner | MCP server | | ✓ | discovery-log | SOURCE-ONLY |
| ego-lite | tool | | ✓ | discovery-log | REVIEW |
| lightpanda | tool | | ✓ | SKIP | REVIEW |
| web2cli | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| turbo-browser-mcp | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| browser-hands | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| Antigravity-Chrome | MCP server | ✓ | ✓ | SKIP | SOURCE-ONLY |
| ui-harness | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| playwright-cli | tool | | ✓ | CONDITIONAL | MEASURED |
| jev-browser | MCP server | ✓ | ✓/$ | SKIP | SOURCE-ONLY |
| jev-judge-mcp | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| behalf-chrome-agent | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| playwright-skill | skill | | ✓ | SKIP | REVIEW |
| stryker-js | tool | ✓ | ✓ | CONDITIONAL | RUN |
| testscope | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| testseal | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| frama-c-mcp | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| qodo-cover | tool | ✓ | ✓ | SKIP | SOURCE-ONLY |
| passmark | tool | ✓ | ✓ | SKIP | REVIEW |
| agent-qa | tool | ✓ | ✓ | discovery-log | REVIEW |
| claude-skill-playwright-browser | skill | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| claude-show-your-work | plugin | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| pixelpact | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| design-system-audit | plugin | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| turtleneck | skill | | ✓ | discovery-log | SOURCE-ONLY |
| vibe-breakpoint | skill | | ✓ | discovery-log | SOURCE-ONLY |
| vibe-audit | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| gridlines | skill | | ✓ | discovery-log | SOURCE-ONLY |
| arguseye | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| diagnosing-bugs | skill | | ✓ | SKIP | REVIEW |
| exterminator | skill | | ✓ | discovery-log | SOURCE-ONLY |
| tdd | skill | | ✓ | CONDITIONAL | MEASURED |
| setup-pre-commit | skill | ✓ | ✓ | SKIP | REVIEW |
| systematic-debugging | skill | | ✓ | SKIP | REVIEW |
| debuganything | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| verification-before-completion | skill | | ✓ | CONDITIONAL | MEASURED |
| superpowers:test-driven-development | skill | | ✓ | SKIP | REVIEW |
| agent-skills:test-driven-development | skill | | ✓ | SKIP | REVIEW |
| verify-and-stop | skill | | ✓ | SKIP | REVIEW |
| webapp-testing | skill | | ✓ | discovery-log | REVIEW |
| playwright-best-practices | skill | | ✓ | discovery-log | REVIEW |
| reanimate | skill | | ✓ | discovery-log | SOURCE-ONLY |
| mirrord | tool | | ✓/$ | discovery-log | REVIEW |
| browser-act/skills | skill | ✓ | ✓ | SKIP | SOURCE-ONLY |
| why-ui | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| ilse | tool | | ✓ | discovery-log | SOURCE-ONLY |
| sim-agentation | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| figma-maxxing | skill | | ✓ | discovery-log | SOURCE-ONLY |
| iOS-Trace | skill | | ✓ | discovery-log | SOURCE-ONLY |

## Review

| Tool | Type | Auto | Free | Evaluated | Evidence |
|------|------|------|------|------|------|
| agentlint | tool | ✓ | ✓ | CONDITIONAL | RUN |
| onlyread | tool | | ✓ | SKIP | SOURCE-ONLY |
| numbat | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| old-coder | skill | | ✓ | SKIP | SOURCE-ONLY |
| i-dont-believe-you | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| hubo | skill | | ✓ | SKIP | SOURCE-ONLY |
| objection | plugin | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| review-skills | skill | | ✓ | discovery-log | SOURCE-ONLY |
| Assumptions | skill | | ✓ | discovery-log | SOURCE-ONLY |
| pr-lens | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| deslop-GPT | skill | | ✓ | discovery-log | SOURCE-ONLY |
| rubber-duck | skill | | ✓ | discovery-log | SOURCE-ONLY |
| forward-implementation-first | skill | | ✓ | discovery-log | SOURCE-ONLY |
| anti-slop | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| jscpd | tool | ✓ | ✓ | discovery-log | REVIEW |
| anti-slop (oxlint) | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| nopus | tool | | ✓ | discovery-log | SOURCE-ONLY |
| procoder | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| juror | tool | ✓ | ✓ | SKIP | SOURCE-ONLY |
| oss-pr-reviewer | tool | ✓ | ✓ | SKIP | SOURCE-ONLY |
| herdr-hunk-diff | plugin | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| herdr-reviewr | plugin | ✓ | ✓ | CONDITIONAL | REVIEW |
| crit | tool | ✓ | ✓ | CONDITIONAL | REVIEW |
| kodus-ai | platform | ✓ | ✓/$ | SKIP | REVIEW |
| jev-review | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| snifftest | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| seiso | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| skylos | tool | ✓ | ✓ | CONDITIONAL | RUN |
| shrink-anything | tool | | ✓ | discovery-log | SOURCE-ONLY |
| 100x-engineer-skill | skill | | ✓ | discovery-log | SOURCE-ONLY |
| lean-verify | skill | | ✓ | discovery-log | SOURCE-ONLY |
| simplify-codebase | skill | | ✓ | discovery-log | SOURCE-ONLY |
| nanolize | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| go-anything | tool | | ✓ | discovery-log | SOURCE-ONLY |
| gospect-mcp | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| code-review | plugin | ✓ | ✓ | KEEP | MEASURED |
| cnp-review | skill | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| crosscheck | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| claude-code-gauntlet | plugin | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| prod-readiness | plugin | | ✓ | SKIP | SOURCE-ONLY |
| vibe-preflight | skill | | ✓ | discovery-log | SOURCE-ONLY |
| BriefCheck | tool | ✓ | ✓ | SKIP | SOURCE-ONLY |
| forgescope | tool | | ✓ | discovery-log | SOURCE-ONLY |
| ecu | tool | | ✓ | discovery-log | SOURCE-ONLY |
| kerpeten | tool | | ✓ | discovery-log | SOURCE-ONLY |
| OmniAgent | tool | | ✓ | discovery-log | SOURCE-ONLY |
| owlgate | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| xrad-agent | tool | | ✓ | discovery-log | SOURCE-ONLY |
| arnold | platform | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| git-cowork | tool | | ✓ | discovery-log | SOURCE-ONLY |
| planrelay | tool | | ✓ | discovery-log | SOURCE-ONLY |
| design-council | plugin | | ✓ | discovery-log | REVIEW |
| ghostsecurity/skills | skill | | ✓ | CONDITIONAL | MEASURED |
| Claude-BugHunter-Lite | skill | | ✓ | SKIP | SOURCE-ONLY |
| Zazy-Pentest-Plugin-for-Claude | plugin | | ✓ | discovery-log | SOURCE-ONLY |
| claude-cybersecurity | skill | | ✓ | discovery-log | SOURCE-ONLY |
| grim-prompter | tool | | ✓ | discovery-log | SOURCE-ONLY |
| Claude-Red (SnailSploit) | skill | | ✓ | discovery-log | SOURCE-ONLY |
| vuln-report-skill | skill | | ✓ | discovery-log | SOURCE-ONLY |
| bug-bounty-triage | skill | | ✓ | discovery-log | SOURCE-ONLY |
| cdmx-in/security-review | skill | | ✓ | discovery-log | SOURCE-ONLY |
| quantum-safe | skill | | ✓ | discovery-log | SOURCE-ONLY |
| AXguard | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| patchbot | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| openhack | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| open-kritt | tool | ✓ | ✓ | SKIP | SOURCE-ONLY |
| Quant-Off/skills | skill | | ✓ | discovery-log | SOURCE-ONLY |
| PR-Agent | tool | ✓ | ✓ | SKIP | REVIEW |
| open-code-review | tool | ✓ | ✓ | CONDITIONAL | REVIEW |
| claude-octopus | plugin | ✓ | ✓/$ | discovery-log | RUN |
| crucible | plugin | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| tdd-guard | plugin | ✓ | ✓ | CONDITIONAL | RUN |
| ratchet | tool | ✓ | ✓ | SKIP | SOURCE-ONLY |
| doneguard | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| chalko | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| pstack | skill | | ✓ | SKIP | SOURCE-ONLY |
| abide | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| zodchiy | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| cyclomatic-complexity-skill | skill | | ✓ | discovery-log | SOURCE-ONLY |
| lessloc | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| pristine-skill | skill | | ✓ | discovery-log | SOURCE-ONLY |
| HERO-Anti-OverDefense | skill | | ✓ | discovery-log | SOURCE-ONLY |
| stop-that-shit | skill | | ✓ | discovery-log | SOURCE-ONLY |
| unlazy | skill | | ✓ | discovery-log | SOURCE-ONLY |
| sloptrim | tool | | ✓ | discovery-log | SOURCE-ONLY |
| shut-up-and-code | skill | | ✓ | discovery-log | SOURCE-ONLY |
| slopware-skills | skill | | ✓ | SKIP | SOURCE-ONLY |
| vet | tool | ✓ | ✓/$ | CONDITIONAL | MEASURED |
| deep-code-review (Perun) | skill | | ✓ | discovery-log | SOURCE-ONLY |
| first-pass | plugin | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| code-review-skills | skill | | ✓ | discovery-log | SOURCE-ONLY |
| cognitive-gap | skill | | ✓ | discovery-log | SOURCE-ONLY |
| code-review-skill | skill | | ✓ | discovery-log | SOURCE-ONLY |
| ship-ready | skill | | ✓ | discovery-log | SOURCE-ONLY |
| repopilot | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| frank | skill | | ✓ | discovery-log | SOURCE-ONLY |
| no-honest-caveat | skill | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| agent-delivery-gates | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| repro-lens | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| tokendiet (Andrea010725) | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| gap-trap | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| code-quality | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| p25-verify | plugin | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| cervello-cli | plugin | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| vstack | tool | | ✓ | discovery-log | SOURCE-ONLY |
| Hill-Climb | skill | | ✓ | discovery-log | SOURCE-ONLY |
| pinwall | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| backendskills | skill | | ✓ | discovery-log | SOURCE-ONLY |
| ming-qa | skill | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| plain | tool | ✓ | ✓ | SKIP | SOURCE-ONLY |
| prove-it | skill | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| godkiller-mcp | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| AgentSeed | skill | | ✓ | SKIP | SOURCE-ONLY |
| openrewrite | framework | ✓ | ✓/$ | discovery-log | MEASURED |
| cargo-modernize | skill | | ✓ | discovery-log | SOURCE-ONLY |
| rust-anything | tool | | ✓ | discovery-log | SOURCE-ONLY |
| fast-anything | tool | | ✓ | discovery-log | SOURCE-ONLY |
| cc-safety-net | tool | ✓ | ✓ | CONDITIONAL | MEASURED |
| your-cto-jev | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| vps-forge | skill | | ✓ | discovery-log | SOURCE-ONLY |
| secretguard-mcp | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| toolpermit | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| contraband | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| jev-permission-gate | plugin | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| Argus | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| pentest-ai-agents | skill | | ✓ | SKIP | REVIEW |
| claude-red | skill | | ✓ | SKIP | SOURCE-ONLY |
| Claude-AD | skill | | ✓ | discovery-log | SOURCE-ONLY |
| pr-review-toolkit | plugin | | ✓ | KEEP | MEASURED |
| security-guidance | plugin | | ✓ | ADOPT | MEASURED |
| deepsec | tool | ✓ | ✓ | CONDITIONAL | RUN |
| shannon | tool | ✓ | ✓ | SKIP | REVIEW |
| erl-zen | plugin | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| rails-lessons | skill | | ✓ | discovery-log | SOURCE-ONLY |
| shadcn/improve | tool | | ✓ | discovery-log | REVIEW |
| SkillSpector | tool | | ✓ | CONDITIONAL | MEASURED |
| context-shield | tool | | ✓ | discovery-log | SOURCE-ONLY |
| agentaudit | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| vetted | tool | | ✓ | discovery-log | SOURCE-ONLY |
| ai-skill-scanner | tool | ✓ | ✓ | SKIP | SOURCE-ONLY |
| skill-scanner | tool | | ✓ | discovery-log | RUN |
| skillblock | skill |  | ✓ | discovery-log | SOURCE-ONLY |
| hardfence | skill | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| skilldoctor | tool | | ✓ | discovery-log | SOURCE-ONLY |
| skill-quality-suite | tool | | ✓ | discovery-log | SOURCE-ONLY |
| agent-plugin-lint | tool | | ✓ | discovery-log | SOURCE-ONLY |
| skill-safety-checker | plugin | | ✓ | SKIP | SOURCE-ONLY |
| agent-scan | tool | ✓ | ✓ | discovery-log | RUN |
| redwitness | platform | | ✓ | discovery-log | SOURCE-ONLY |
| ARTEX-CC | platform | | ✓ | SKIP | SOURCE-ONLY |
| loop (R3DRUN3) | tool | | ✓ | discovery-log | SOURCE-ONLY |
| bounty-guard | tool | ✓ | ✓ | SKIP | SOURCE-ONLY |
| VulnDog | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| geiger | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| CCMonitor | tool | | ✓ | discovery-log | SOURCE-ONLY |
| mcp-warden | tool | ✓ | | discovery-log | SOURCE-ONLY |
| AIVault | tool | | ✓ | discovery-log | SOURCE-ONLY |
| declaude | tool | | ✓ | discovery-log | SOURCE-ONLY |
| NERFAudit | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| vibe-shield | tool | ✓ | ✓ | SKIP | SOURCE-ONLY |
| lasik | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| agentshield | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| SlopSquatShield | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| cybedefend | tool | ✓ | ✓ | SKIP | SOURCE-ONLY |
| safe-anything | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| kuron-security | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| safe-ai-coding | skill | | ✓ | discovery-log | SOURCE-ONLY |
| aisrf | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| trailofbits/skills | skill | | ✓ | SKIP | REVIEW |
| cloudflare/security-audit-skill | skill | | ✓ | CONDITIONAL | RUN |
| cve-mcp-server | MCP server | ✓ | ✓ | SKIP | REVIEW |
| cve-monitor | skill | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| crowbar | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| ida-pro-mcp | MCP server | ✓ | ✓ | SKIP | REVIEW |
| TypePatchLLM | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| revelix | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| Corvus | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| exoproc | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| reverify | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| x64dbg-mcp-server | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| ida-headless-mcp | MCP server | ✓ | ✓ | SKIP | SOURCE-ONLY |
| pentest-ai | MCP server | ✓ | ✓ | SKIP | REVIEW |
| blitzstrike | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| strix | tool | ✓ | ✓ | CONDITIONAL | REVIEW |
| Claude-BugHunter | skill | | ✓ | SKIP | REVIEW |
| hol-guard | tool | ✓ | ✓ | SKIP | REVIEW |
| OpenOSINT | MCP server | ✓ | ✓ | SKIP | REVIEW |
| agnix | tool | ✓ | ✓ | discovery-log | REVIEW |
| trustmcp | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| mcp-audit-tool | tool | ✓ | ✓ | SKIP | SOURCE-ONLY |
| SENTINEL | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| buried-injections | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| agent-vault | tool | | ✓ | discovery-log | REVIEW |
| keyhandoff | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| agent-secrets-hooks | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| envlatch | tool | | ✓ | discovery-log | SOURCE-ONLY |
| kru | MCP server | | ✓ | discovery-log | SOURCE-ONLY |
| brooks-lint | skill | | ✓ | CONDITIONAL | MEASURED |
| app-security-skills | skill | | ✓ | discovery-log | SOURCE-ONLY |
| money-review | tool | | ✓ | discovery-log | SOURCE-ONLY |
| mkanat/skills | skill | | ✓ | discovery-log | SOURCE-ONLY |
| spotpatch | tool | | ✓ | discovery-log | SOURCE-ONLY |
| explain-diff-html | tool | | ✓ | discovery-log | SOURCE-ONLY |
| 1c-quality-gate | plugin | ✓ | ✓ | SKIP | SOURCE-ONLY |
| ship-it | skill | | ✓ | discovery-log | SOURCE-ONLY |
| phyll | plugin | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| unslopovich | skill | | ✓ | discovery-log | SOURCE-ONLY |
| slopsight | skill | | ✓ | discovery-log | SOURCE-ONLY |
| openreview | tool | ✓ | ✓ | SKIP | REVIEW |
| pullfrog | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| farol | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| genesis | skill | | ✓ | discovery-log | SOURCE-ONLY |
| mobile-agent-testers | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| agent-sim | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| rexmod | tool | | ✓ | SKIP | SOURCE-ONLY |
| code-on-incus | tool | ✓ | ✓ | CONDITIONAL | REVIEW |
| agent-desktop-fleet | tool | | ✓ | discovery-log | SOURCE-ONLY |
| sandbox-runtime | tool | | ✓ | discovery-log | SOURCE-ONLY |
| ctf-skills | skill | | ✓ | SKIP | SOURCE-ONLY |
| gitwarren-app | tool | | ✓ | discovery-log | SOURCE-ONLY |
| MergeProof | skill | | ✓ | discovery-log | SOURCE-ONLY |
| rseng-agent-skills | skill | | ✓ | discovery-log | SOURCE-ONLY |
| deedchain | tool | | ✓ | discovery-log | SOURCE-ONLY |
| openqodex | tool | ✓ | ✓ | SKIP | SOURCE-ONLY |
| paranoid | skill | | ✓ | discovery-log | SOURCE-ONLY |
| easy-unlocker | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |

## Ship

| Tool | Type | Auto | Free | Evaluated | Evidence |
|------|------|------|------|------|------|
| bernstein | harness | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| claude-code-action | tool | ✓ | ✓ | ADOPT | RUN |
| golive-skill | skill | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| shipstores | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| worktrunk | tool | | $ | CONDITIONAL | MEASURED |
| entireio/cli | tool | ✓ | ✓/$ | CONDITIONAL | REVIEW |
| gitai | tool | | ✓ | discovery-log | SOURCE-ONLY |
| git-mq | tool | | ✓ | discovery-log | SOURCE-ONLY |
| diffinery | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| no-negative-echo | skill | | ✓ | discovery-log | SOURCE-ONLY |

## Reflect

| Tool | Type | Auto | Free | Evaluated | Evidence |
|------|------|------|------|------|------|
| claude-reflect | plugin | | ✓ | KEEP | MEASURED |
| agent-crop | tool | | ✓ | SKIP | SOURCE-ONLY |
| awesome-copilot | skill | | ✓ | discovery-log | SOURCE-ONLY |
| documentation-writer | skill | | ✓ | ADOPT | MEASURED |
| documentation-and-adrs | skill | | ✓ | ADOPT | MEASURED |
| iso-24495-skill | skill | | ✓ | discovery-log | SOURCE-ONLY |
| writing-skills | skill | | ✓ | discovery-log | SOURCE-ONLY |
| asd-ste100-skill | skill | | ✓ | discovery-log | SOURCE-ONLY |
| documentation (anthropics) | skill | | ✓ | discovery-log | REVIEW |
| oo-component-documentation | skill | | ✓ | SKIP | REVIEW |
| slideops | tool | | ✓ | discovery-log | SOURCE-ONLY |
| openwiki | tool | ✓ | ✓ | DEFER | RUN |

## Outer Loop

| Tool | Type | Auto | Free | Evaluated | Evidence |
|------|------|------|------|------|------|
| Codemon | tool |  |  | discovery-log | SOURCE-ONLY |
| ACMM | framework | | ✓ | discovery-log | REVIEW |
| open-factory-spec | framework | | ✓ | discovery-log | SOURCE-ONLY |
| well-architected | framework | | ✓ | discovery-log | SOURCE-ONLY |
| setupscore | tool | | ✓ | discovery-log | SOURCE-ONLY |
| auto-hillclimb | tool | | ✓ | discovery-log | SOURCE-ONLY |
| fde-gym | tool | | ✓ | discovery-log | SOURCE-ONLY |
| ademark | tool | | ✓ | discovery-log | SOURCE-ONLY |
| abtop | tool | | ✓ | CONDITIONAL | MEASURED |
| CodexBar | tool | | ✓ | CONDITIONAL | REVIEW |
| gepa | framework | ✓ | ✓ | CONDITIONAL | RUN |
| tokmeter | tool | | ✓ | discovery-log | SOURCE-ONLY |
| hud-mode | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| rimz | tool | | ✓ | discovery-log | SOURCE-ONLY |
| dev3000 | tool | | ✓ | discovery-log | SOURCE-ONLY |
| debroid | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| roundtable | tool | ✓ | ✓ | CONDITIONAL | MEASURED |
| ai-terrarium | plugin | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| zoetrope | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| claude-agent-flow | plugin | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| flowpane | plugin | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| OrcaReplay | tool | ✓ | ✓ | SKIP | SOURCE-ONLY |
| agenttrail | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| flightpath | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| csift | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| Apache DevLake | platform | ✓ | ✓ | DEFER | REVIEW |
| agentacct | tool | | ✓ | discovery-log | SOURCE-ONLY |
| factorylog | tool | ✓ | ✓ | SKIP | SOURCE-ONLY |
| Composio | plugin | | ✓/$ | discovery-log | SOURCE-ONLY |
| Infracost | tool | ✓ | ✓/$ | SKIP | SOURCE-ONLY |
| langfuse | platform | | ✓ | discovery-log | RUN |
| mlflow | platform | ✓ | ✓ | CONDITIONAL | REVIEW |
| otelyssey | tool | | ✓ | discovery-log | SOURCE-ONLY |
| owlr-ai | tool | | ✓ | discovery-log | SOURCE-ONLY |
| opentelemetry-skill | skill | | ✓ | discovery-log | SOURCE-ONLY |
| ccusage | tool | | ✓ | ADOPT | MEASURED |
| cache-maxxing | tool | | ✓ | SKIP | SOURCE-ONLY |
| worklog | tool | | ✓ | SKIP | SOURCE-ONLY |
| traxagent-claude-plugin | plugin | | ✓ | discovery-log | SOURCE-ONLY |
| toki | plugin | | ✓ | discovery-log | SOURCE-ONLY |
| Tracely | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| agenttrace | tool | | ✓ | discovery-log | SOURCE-ONLY |
| blazo | tool | | ✓ | discovery-log | SOURCE-ONLY |
| token-step-tracker | tool | | ✓ | SKIP | SOURCE-ONLY |
| agentpace | tool | | ✓ | discovery-log | SOURCE-ONLY |
| tokentab | tool | | ✓ | SKIP | SOURCE-ONLY |
| agent-console | tool | | ✓ | SKIP | SOURCE-ONLY |
| opencode-cache-stats | plugin | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| peek | tool | | ✓ | discovery-log | SOURCE-ONLY |
| bar-observatory | tool | | ✓ | discovery-log | SOURCE-ONLY |
| idid | tool | | ✓ | discovery-log | SOURCE-ONLY |
| shoulder | tool | | ✓ | discovery-log | SOURCE-ONLY |
| agent-checklist | tool | | ✓ | discovery-log | SOURCE-ONLY |
| rexpad | tool | | ✓ | discovery-log | SOURCE-ONLY |
| lot-map | tool | | ✓ | discovery-log | SOURCE-ONLY |
| airoom | tool | | ✓ | discovery-log | SOURCE-ONLY |
| togo | tool | | ✓ | discovery-log | SOURCE-ONLY |
| pop-agent | tool | | ✓ | discovery-log | SOURCE-ONLY |
| agent-tracedown | tool | | ✓ | discovery-log | SOURCE-ONLY |
| spoor | tool | | ✓ | discovery-log | SOURCE-ONLY |
| harness-profiler | tool | | ✓ | discovery-log | SOURCE-ONLY |
| coding.sh | tool | | ✓ | discovery-log | SOURCE-ONLY |
| analyse-bottleneck | tool | | ✓ | discovery-log | SOURCE-ONLY |
| tracecrate | tool | | ✓ | discovery-log | SOURCE-ONLY |
| agent-orchestration-standard | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| claude-super-sidebar | tool | | ✓ | discovery-log | REVIEW |
| officepals | tool | | ✓ | discovery-log | SOURCE-ONLY |
| agent-board | plugin | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| claude-files-pane | tool | | ✓ | discovery-log | SOURCE-ONLY |
| whatsmyagentdoing | skill | | ✓ | discovery-log | SOURCE-ONLY |
| cross-code-organizer | tool | | ✓ | discovery-log | SOURCE-ONLY |
| claude-monitor | tool | ✓ | ✓ | CONDITIONAL | REVIEW |
| VibeBar | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| claude-statusline-burnrate | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| claude-code-usage-quota-mod | plugin | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| brink | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| hotseat | tool | | ✓ | discovery-log | SOURCE-ONLY |
| agent-hud-open | tool | | ✓ | discovery-log | SOURCE-ONLY |
| vibe-log-cli | tool | | ✓ | SKIP | SOURCE-ONLY |
| agenta | platform | | ✓ | discovery-log | SOURCE-ONLY |
| codeburn | tool | | ✓ | ADOPT | MEASURED |
| trigger.dev | platform | | ✓ | SKIP | REVIEW |
| scorecard | tool | ✓ | ✓ | discovery-log | REVIEW |
| mekiki | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| sentrux | tool | ✓ | ✓ | discovery-log | REVIEW |
| claude-fleet | tool | | ✓ | SKIP | REVIEW |
| agentsview | tool | ✓ | ✓ | discovery-log | REVIEW |
| lunopeak | tool | | ✓ | discovery-log | SOURCE-ONLY |
| sitrep | tool | | ✓ | discovery-log | SOURCE-ONLY |
| crommacode | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| promptfoo | tool | ✓ | ✓ | CONDITIONAL | RUN |
| garak | tool | ✓ | ✓ | discovery-log | REVIEW |
| presidio | tool | ✓ | ✓ | discovery-log | REVIEW |
| maskit | tool | ✓ | ✓ | SKIP | SOURCE-ONLY |
| NeMo-Guardrails | tool | ✓ | ✓ | discovery-log | REVIEW |
| superagent | tool | ✓ | ✓ | discovery-log | REVIEW |
| deepeval | framework | ✓ | ✓ | discovery-log | REVIEW |
| phoenix | platform | ✓ | ✓/$ | SKIP | REVIEW |
| openinference | framework | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| agent-otel-gateway | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| claude-devtools | tool | ✓ | ✓ | CONDITIONAL | REVIEW |
| rounds | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| claude-flightdeck | plugin | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| foreman-vision-pub | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| bough | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| harbor | framework | ✓ | ✓ | discovery-log | REVIEW |
| swe-sweep | tool | | ✓ | discovery-log | SOURCE-ONLY |
| WebsiteBench | tool | | ✓ | discovery-log | SOURCE-ONLY |
| claude-code-hooks-multi-agent-observability | tool | ✓ | ✓ | SKIP | REVIEW |
| multi-agent-workflow-lab | tool | | ✓ | discovery-log | SOURCE-ONLY |
| claude-code-agent-monitor | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| agent-plugins | plugin | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| rogue | tool | ✓ | ✓/$ | discovery-log | REVIEW |
| giskard-oss | tool | ✓ | ✓ | discovery-log | REVIEW |
| opik | platform | ✓ | ✓ | discovery-log | RUN |
| agent-governance-toolkit | framework | ✓ | ✓ | discovery-log | REVIEW |
| decern | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| systemprompt-core | tool | ✓ | ✓/$ | SKIP | SOURCE-ONLY |
| ctrlrun | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| squidbrake | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| mcp-airlock | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| maddu | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| ToolReplay | tool | | ✓ | discovery-log | SOURCE-ONLY |
| halofy | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| agent-safe-pipeline | framework | | ✓ | discovery-log | SOURCE-ONLY |
| pezzo | platform | ✓ | ✓ | SKIP | REVIEW |
| ragas | tool | ✓ | ✓ | discovery-log | REVIEW |
| BenchAuditor | skill | | ✓ | discovery-log | SOURCE-ONLY |
| Helicone | platform | ✓ | ✓/$ | discovery-log | REVIEW |
| logfire | platform | ✓ | ✓/$ | discovery-log | REVIEW |
| textgrad | framework | ✓ | ✓ | SKIP | REVIEW |
| ping-island | tool | ✓ | ✓ | SKIP | REVIEW |
| claude-nanny | plugin | ✓ | ✓ | SKIP | SOURCE-ONLY |
| muster | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| ai-pulse | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| coucou | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| dotpals | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| subagent-context | plugin | ✓ | ✓ | SKIP | SOURCE-ONLY |
| tokencost | tool | | ✓ | CONDITIONAL | RUN |
| agent-smith | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| free-model-rotation-skill-for-ai-agents | skill | | ✓ | discovery-log | SOURCE-ONLY |
| d-code | tool | | ✓ | discovery-log | SOURCE-ONLY |
| agentaps | tool | | ✓ | discovery-log | SOURCE-ONLY |
| agit | tool | | ✓ | discovery-log | SOURCE-ONLY |
| GasChronoDAG | tool | | ✓ | discovery-log | SOURCE-ONLY |
| ltrace | tool | | ✓ | discovery-log | SOURCE-ONLY |
| agent-track | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| Clawdeck | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| CodingPlanQuota | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| brow | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| agentrail | platform | ✓ | ✓ | discovery-log | SOURCE-ONLY |

## Skills & Plugins (domain-specific)

| Tool | Type | Auto | Free | Evaluated | Evidence |
|------|------|------|------|------|------|
| academic-research-skills | skill | | ✓ | discovery-log | REVIEW |
| ponytail-improved | skill | | ✓ | SKIP | SOURCE-ONLY |
| impeccable-lite | skill | | ✓ | SKIP | SOURCE-ONLY |
| unslop-design | skill | | ✓ | discovery-log | SOURCE-ONLY |
| agent-rules-books | skill |  | ✓ | CONDITIONAL | REVIEW |
| doctrine | plugin | | ✓ | discovery-log | SOURCE-ONLY |
| SeniorMode | skill | | ✓ | discovery-log | SOURCE-ONLY |
| vercel-labs/agent-skills | skill | | ✓ | discovery-log | REVIEW |
| android/skills | skill | | ✓ | discovery-log | SOURCE-ONLY |
| nestjs-agent-skills | skill | | ✓ | discovery-log | SOURCE-ONLY |
| frappe_core_skills | skill | | ✓ | discovery-log | SOURCE-ONLY |
| godot-skills | skill | | ✓ | discovery-log | SOURCE-ONLY |
| bridge-anything | skill | | ✓ | discovery-log | SOURCE-ONLY |
| modern-react-guidance | skill | | ✓ | discovery-log | SOURCE-ONLY |
| agent-skills | skill | | ✓ | ADOPT | MEASURED |
| elemental-agent-skills | skill | | ✓ | discovery-log | SOURCE-ONLY |
| mstack | skill |  |  | discovery-log | SOURCE-ONLY |
| fabrika | framework | | ✓ | discovery-log | SOURCE-ONLY |
| quoc-studio | plugin | | ✓ | discovery-log | SOURCE-ONLY |
| coleam00/skills | skill | | ✓ | discovery-log | SOURCE-ONLY |
| dzhng/skills | skill | | ✓ | discovery-log | SOURCE-ONLY |
| godmode | skill | | ✓ | discovery-log | SOURCE-ONLY |
| lochness | skill | | ✓ | discovery-log | SOURCE-ONLY |
| mcode-stack | skill | | ✓ | discovery-log | SOURCE-ONLY |
| deepseek-stack | skill | | ✓ | discovery-log | SOURCE-ONLY |
| SureForge | skill | | ✓ | SKIP | SOURCE-ONLY |
| skills-constitution | tool | | ✓ | discovery-log | SOURCE-ONLY |
| skillland-io/skills | skill | | ✓ | discovery-log | SOURCE-ONLY |
| cos-topconf-skill | skill | | ✓ | discovery-log | SOURCE-ONLY |
| autoprompt-skill | skill | | ✓ | discovery-log | SOURCE-ONLY |
| oh-my-fable | skill | | ✓ | discovery-log | SOURCE-ONLY |
| AI-Research-SKILLs | skill | | ✓ | discovery-log | REVIEW |
| alirezarezvani/claude-skills | plugin | | ✓ | SKIP | REVIEW |
| andrej-karpathy-skills | skill | | ✓ | discovery-log | REVIEW |
| Anthropic-Cybersecurity-Skills | skill | | ✓ | SKIP | REVIEW |
| anthropics/skills | reference | | ✓ | discovery-log | REVIEW |
| openai/skills | reference | | ✓ | SKIP | RUN |
| antfu/skills | skill | | ✓ | SKIP | REVIEW |
| azure-skills | plugin | | ✓ | discovery-log | REVIEW |
| pactflow-agent-skills | plugin | | ✓ | discovery-log | SOURCE-ONLY |
| book-to-skill | skill | | ✓ | discovery-log | REVIEW |
| Claude-Code-Game-Studios | plugin | | ✓ | discovery-log | REVIEW |
| claude-seo | skill | | ✓ | discovery-log | REVIEW |
| excalidraw-diagram-skill | skill | | ✓ | SKIP | REVIEW |
| archify | skill | | ✓ | CONDITIONAL | RUN |
| diagram-design | skill | | ✓ | discovery-log | SOURCE-ONLY |
| SeeCode | skill | | ✓ | discovery-log | SOURCE-ONLY |
| architecture-drawer | skill | | ✓ | discovery-log | SOURCE-ONLY |
| formkit | framework | | ✓ | SKIP | REVIEW |
| frontend-slides | skill | | ✓ | discovery-log | REVIEW |
| pitch-deck | skill | | ✓ | SKIP | REVIEW |
| powerpoint-ppt | skill | | ✓ | SKIP | REVIEW |
| getsentry/skills | skill | | ✓ | discovery-log | SOURCE-ONLY |
| presentation-creator | skill | | ✓ | discovery-log | SOURCE-ONLY |
| lark-slides | skill | | ✓ | discovery-log | SOURCE-ONLY |
| giving-presentations | skill | | ✓ | SKIP | SOURCE-ONLY |
| garden-skills | skill | | ✓ | discovery-log | REVIEW |
| gemini-skills | skill | | ✓ | discovery-log | REVIEW |
| google/skills | skill | | ✓ | discovery-log | REVIEW |
| terraform-skill | skill | | ✓ | discovery-log | SOURCE-ONLY |
| BeautifulRust | skill | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| googleworkspace/cli | tool | | ✓ | SKIP | REVIEW |
| guizang-ppt-skill | skill | | ✓ | SKIP | REVIEW |
| html-anything | tool | | ✓ | SKIP | REVIEW |
| humanizer | skill | | ✓ | discovery-log | REVIEW |
| sepia | skill | | ✓ | SKIP | SOURCE-ONLY |
| humanizer-lint | tool | | ✓ | discovery-log | SOURCE-ONLY |
| impeccable | skill | | ✓ | CONDITIONAL | MEASURED |
| hallmark | skill | | ✓ | CONDITIONAL | MEASURED |
| ux-playbook | skill | | ✓ | discovery-log | SOURCE-ONLY |
| emilkowalski/skills | skill | | ✓ | CONDITIONAL | REVIEW |
| unprompted | skill | | ✓ | discovery-log | SOURCE-ONLY |
| frontend-design | plugin | | ✓ | SKIP | SOURCE-ONLY |
| gamedev-craft | skill |  | ✓ | discovery-log | SOURCE-ONLY |
| Jeffallan/claude-skills | skill | | ✓ | discovery-log | REVIEW |
| marketingskills | skill | | ✓ | discovery-log | REVIEW |
| mattpocock/skills | skill | | ✓ | ADOPT | MEASURED |
| solo-to-team-skills | skill | | ✓ | discovery-log | SOURCE-ONLY |
| headcount | plugin | | ✓ | discovery-log | SOURCE-ONLY |
| maintainer-skills-lab | plugin | | ✓ | discovery-log | SOURCE-ONLY |
| eigenwise-toolshed | plugin | | ✓ | discovery-log | SOURCE-ONLY |
| skills-panel | tool | | ✓ | discovery-log | SOURCE-ONLY |
| claude-skills-installer | tool | | ✓ | SKIP | SOURCE-ONLY |
| awesome-data-engineering-skills | skill | | ✓ | SKIP | SOURCE-ONLY |
| claude-code-data-engineering-skills | skill | | ✓ | discovery-log | SOURCE-ONLY |
| pm-claude-skills | skill | | ✓ | SKIP | SOURCE-ONLY |
| thinking-claude | framework | | ✓ | discovery-log | SOURCE-ONLY |
| claude-code-infrastructure-showcase | reference | | ✓ | SKIP | SOURCE-ONLY |
| microsoft/skills | skill | | ✓ | discovery-log | REVIEW |
| obsidian-skills | skill | | ✓ | discovery-log | REVIEW |
| pstack-orca | skill | | ✓ | discovery-log | SOURCE-ONLY |
| open-design | platform | | ✓ | SKIP | REVIEW |
| open-slide | tool | | ✓ | discovery-log | REVIEW |
| slidev | skill | | ✓ | discovery-log | REVIEW |
| powerpoint | skill | | ✓ | SKIP | REVIEW |
| openskills | tool | | ✓ | discovery-log | REVIEW |
| Flint | tool | | ✓ | discovery-log | SOURCE-ONLY |
| vercel-labs/skills | tool | | ✓ | discovery-log | REVIEW |
| plugin-dev | plugin | | ✓ | SKIP | REVIEW |
| pm-skills | skill | | ✓ | discovery-log | REVIEW |
| ponytail | skill | | ✓ | CONDITIONAL | MEASURED |
| refly | platform | | ✓ | SKIP | REVIEW |
| scientific-agent-skills | skill | | ✓ | discovery-log | REVIEW |
| skill-creator | plugin | | ✓ | ADOPT | MEASURED |
| better-skill-creator | plugin | | ✓ | SKIP | SOURCE-ONLY |
| skill-distill | tool | | ✓ | discovery-log | SOURCE-ONLY |
| claude-code-mods | skill | | ✓ | discovery-log | SOURCE-ONLY |
| Only-Skill-You-Need | skill | | ✓ | discovery-log | SOURCE-ONLY |
| jump-skills | skill | | ✓ | discovery-log | SOURCE-ONLY |
| ai-agent-skill-router | tool | | ✓ | discovery-log | SOURCE-ONLY |
| skillranker | tool | | ✓ | discovery-log | SOURCE-ONLY |
| oil-skill-creator | tool | | ✓ | SKIP | SOURCE-ONLY |
| repo2skill | tool | | ✓ | SKIP | SOURCE-ONLY |
| biks-claude-loader-update | tool | | ✓ | SKIP | SOURCE-ONLY |
| Skill_Seekers | tool | | ✓ | discovery-log | REVIEW |
| skill-recorder | tool | | ✓ | discovery-log | SOURCE-ONLY |
| video-to-skill | tool | | ✓ | SKIP | SOURCE-ONLY |
| SkillOpt | framework | | ✓ | DEFER | REVIEW |
| SkillAdam | plugin | | ✓ | SKIP | SOURCE-ONLY |
| skill-creator-plus | skill | | ✓ | SKIP | SOURCE-ONLY |
| stop-slop | skill | | ✓ | discovery-log | REVIEW |
| taste-skill | skill | | ✓ | discovery-log | REVIEW |
| agent-vision-toolkit | skill | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| dsh-vision-toolkit | plugin | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| dsh-find-plugins | skill | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| xcode-skills | plugin | | ✓ | SKIP | SOURCE-ONLY |
| tech-leads-club/agent-skills | skill | | ✓ | discovery-log | REVIEW |
| softaworks/agent-toolkit | skill | | ✓ | discovery-log | SOURCE-ONLY |
| NVIDIA/skills | skill | | ✓ | discovery-log | SOURCE-ONLY |
| loopy | skill | | ✓ | discovery-log | SOURCE-ONLY |
| company-os-starter-kit | plugin | | ✓ | SKIP | SOURCE-ONLY |
| council-of-high-intelligence | tool | | ✓ | discovery-log | SOURCE-ONLY |
| typescript-mcp-server-generator | skill | | ✓ | discovery-log | REVIEW |
| attention-control | skill | | ✓ | discovery-log | SOURCE-ONLY |
| open-steps | skill | | ✓ | discovery-log | SOURCE-ONLY |
| ui-ux-pro-max | skill | | ✓ | CONDITIONAL | MEASURED |
| modern-web-guidance | skill | | ✓ | CONDITIONAL | MEASURED |
| frontend-design-skill | skill | | ✓ | discovery-log | SOURCE-ONLY |
| open-claude-design | tool | ✓ | ✓ | SKIP | SOURCE-ONLY |
| craft | skill | | ✓ | SKIP | SOURCE-ONLY |
| super-prototyping | skill | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| scroll-craft | skill | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| oa-design | skill | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| flawless-ui-ux | skill | | ✓ | discovery-log | SOURCE-ONLY |
| kubai-icons | skill | | ✓ | SKIP | SOURCE-ONLY |
| Waza | skill | | ✓ | SKIP | REVIEW |
| agents (wshobson) | plugin | | ✓ | discovery-log | REVIEW |
| agent-sprite-forge | skill | | ✓ | SKIP | REVIEW |
| SwiftUI-Agent-Skill | skill | | ✓ | discovery-log | REVIEW |
| guard-skills | skill | | ✓ | discovery-log | REVIEW |
| claude-night-market | plugin | | ✓ | discovery-log | REVIEW |
| huashu-design | skill | | ✓ | discovery-log | REVIEW |
| baoyu-design | skill | | ✓ | discovery-log | REVIEW |
| AlphaGBM/skills | skill | | ✓ | SKIP | REVIEW |
| himself65/finance-skills | skill | | ✓ | discovery-log | REVIEW |
| web-access | skill | ✓ | ✓ | discovery-log | REVIEW |
| cc-skills-golang | skill | | ✓ | ADOPT | REVIEW |
| waza (Microsoft) | tool | ✓ | ✓ | discovery-log | REVIEW |
| skill-audit | tool | | ✓ | discovery-log | SOURCE-ONLY |
| skills-hub | tool | | ✓ | discovery-log | REVIEW |
| sophia | tool | | ✓ | discovery-log | SOURCE-ONLY |
| agent-skill-sync | tool | | ✓ | discovery-log | SOURCE-ONLY |
| skill_manager | tool | | ✓ | discovery-log | SOURCE-ONLY |
| skillscout | tool | | ✓ | SKIP | SOURCE-ONLY |
| rigbox | tool | | ✓ | discovery-log | SOURCE-ONLY |
| claude-code-plugins-plus-skills | tool | | ✓ | discovery-log | SOURCE-ONLY |
| claude-code-hooks (karanb192) | plugin | | ✓ | discovery-log | SOURCE-ONLY |
| agent-event-hooks | tool | | ✓ | SKIP | SOURCE-ONLY |
| claude-code-mods (hamzafer) | plugin | | ✓ | discovery-log | SOURCE-ONLY |
| merman | plugin | | ✓ | discovery-log | SOURCE-ONLY |
| my-claude-code-mods | plugin | ✓ | ✓ | SKIP | SOURCE-ONLY |
| context-engineering-kit | plugin | ✓ | ✓ | SKIP | REVIEW |
| pi-skill-orchestrator | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| baoyu-skills | skill | | ✓ | discovery-log | SOURCE-ONLY |
| Generative-Media-Skills | skill | | ✓ | discovery-log | SOURCE-ONLY |
| agent-skill-creator | skill | | ✓ | SKIP | SOURCE-ONLY |
| engineering-skills (solidgate) | skill | | ✓ | discovery-log | SOURCE-ONLY |
| wondelai/skills | skill | | ✓ | SKIP | SOURCE-ONLY |
| awesome-design-skills | reference | | ✓ | discovery-log | SOURCE-ONLY |
| awesome-tested-design-skills | reference | | ✓ | discovery-log | SOURCE-ONLY |
| SkillCorpus | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| harness-ai-kit | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| skillfid | tool | | ✓ | discovery-log | SOURCE-ONLY |
| skilldiff | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| claude-skills-linter | tool | | ✓ | discovery-log | SOURCE-ONLY |

## Memory & Context

| Tool | Type | Auto | Free | Evaluated | Evidence |
|------|------|------|------|------|------|
| agentmemory | tool | | ✓ | CONDITIONAL | MEASURED |
| open-index | tool | | ✓ | discovery-log | SOURCE-ONLY |
| kaas | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| PageIndex | tool | ✓ | ✓/$ | discovery-log | REVIEW |
| Acontext | tool | ✓ | ✓ | discovery-log | REVIEW |
| byterover-cli | tool | ✓ | ✓/$ | SKIP | REVIEW |
| LightRAG | tool | ✓ | ✓ | discovery-log | REVIEW |
| memvid | tool | ✓ | ✓ | discovery-log | REVIEW |
| kreuzberg | tool | ✓ | ✓ | discovery-log | REVIEW |
| MineContext | platform | ✓ | ✓ | SKIP | REVIEW |
| obsidian-second-brain | skill | ✓ | ✓ | discovery-log | REVIEW |
| hoist-the-elephant | skill | | ✓ | discovery-log | SOURCE-ONLY |
| claude-mem | plugin | ✓ | ✓ | ADOPT | MEASURED |
| atuinsh/atuin | tool | ✓ | ✓/$ | CONDITIONAL | REVIEW |
| Hindsight | tool | ✓ | ✓/$ | CONDITIONAL | MEASURED |
| agent-offload | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| jarvis | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| cocomem | tool | ✓ | ✓ | SKIP | SOURCE-ONLY |
| MemKernel | tool | | ✓ | discovery-log | SOURCE-ONLY |
| cluede | tool | | ✓ | discovery-log | SOURCE-ONLY |
| brain-recall | tool | | ✓ | discovery-log | SOURCE-ONLY |
| pm-handoff | tool | | ✓ | SKIP | SOURCE-ONLY |
| eling | MCP server | ✓ | ✓ | SKIP | SOURCE-ONLY |
| harbor (gethrbr) | tool | | ✓ | SKIP | SOURCE-ONLY |
| filament | harness | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| onebrain-rooms | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| thenwise | MCP server | ✓ | ✓ | SKIP | SOURCE-ONLY |
| mem-forge | MCP server | ✓ | ✓ | SKIP | SOURCE-ONLY |
| memora | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| jarvis-os | tool | | ✓ | SKIP | SOURCE-ONLY |
| ownmem | tool | | ✓ | discovery-log | SOURCE-ONLY |
| SynapseVault | tool | | ✓ | discovery-log | SOURCE-ONLY |
| ai-memory | tool | | ✓ | discovery-log | SOURCE-ONLY |
| varve | tool | | ✓ | discovery-log | SOURCE-ONLY |
| daidocs | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| capsa | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| mirabase | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| OpenLtm | tool | ✓ | ✓ | SKIP | SOURCE-ONLY |
| agentic-stack-desktop | tool | | ✓ | discovery-log | SOURCE-ONLY |
| claude-db | tool | ✓ | ✓ | SKIP | SOURCE-ONLY |
| owner-decisions-skill | skill | | ✓ | discovery-log | SOURCE-ONLY |
| Perenna | MCP server | | ✓ | SKIP | SOURCE-ONLY |
| aletheia | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| memorax-code | plugin | ✓ | ✓ | SKIP | SOURCE-ONLY |
| lean-ctx | tool |  | ✓ | CONDITIONAL | REVIEW |
| heimdall | tool | | ✓ | SKIP | SOURCE-ONLY |
| baron | tool | | ✓ | discovery-log | SOURCE-ONLY |
| letta | platform | | ✓ | DEFER | REVIEW |
| claude-subconscious | plugin | ✓ | ✓ | SKIP | REVIEW |
| cognee | platform | | ✓ | discovery-log | MEASURED |
| Brain4Agent | tool | | ✓ | discovery-log | SOURCE-ONLY |
| graphersal | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| EvoOntology | plugin | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| auto-ontology-mcp | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| MemOS | platform | | ✓ | discovery-log | RUN |
| memind | platform | ✓ | ✓ | SKIP | REVIEW |
| ACE (agentic-context-engine) | framework | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| Recuris | framework | | ✓ | discovery-log | SOURCE-ONLY |
| wikiskill | skill | | ✓ | discovery-log | SOURCE-ONLY |
| claw-compactor | tool | ✓ | ✓ | CONDITIONAL | REVIEW |
| evolver | tool | ✓ | ✓ | SKIP | REVIEW |
| memU | platform | ✓ | ✓ | discovery-log | REVIEW |
| memory-os | tool | ✓ | ✓ | SKIP | REVIEW |
| pieces-to-agents | tool | | ✓ | discovery-log | SOURCE-ONLY |
| wife | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| Memori | platform | | ✓ | discovery-log | REVIEW |
| OpenViking | platform | | ✓ | SKIP | REVIEW |
| RAGFlow | platform | ✓ | ✓ | SKIP | REVIEW |
| engram | tool | | ✓ | discovery-log | MEASURED |
| ballast | plugin | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| mem0 | MCP server | | ✓ | discovery-log | MEASURED |
| ReMe | platform | | ✓ | discovery-log | SOURCE-ONLY |
| loci | MCP server | | ✓ | discovery-log | SOURCE-ONLY |
| memoket-kite | tool | | ✓ | discovery-log | SOURCE-ONLY |
| hypotree | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| OMEGA | MCP server | ✓ | ✓/$ | KEEP | REVIEW |
| staffetta | tool | ✓ | ✓ | SKIP | SOURCE-ONLY |
| wrap-up | skill | | ✓ | SKIP | SOURCE-ONLY |
| pi-posthorse | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| server-memory | MCP server | ✓ | ✓ | discovery-log | REVIEW |
| SimpleMem | tool | | ✓ | discovery-log | REVIEW |
| squish-memory | MCP server | | ✓ | SKIP | REVIEW |
| longhand | MCP server | | ✓ | discovery-log | REVIEW |
| storybloq | plugin | ✓ | ✓ | SKIP | REVIEW |
| handoff-skill | skill | | ✓ | discovery-log | SOURCE-ONLY |
| ai-savepoint | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| contextbridge | skill | | ✓ | discovery-log | SOURCE-ONLY |
| portable-handoff | tool | | ✓ | discovery-log | SOURCE-ONLY |
| jiaojie-skill | skill | | ✓ | discovery-log | SOURCE-ONLY |
| stele | tool | | ✓ | discovery-log | SOURCE-ONLY |
| claude-code-memory-setup | reference | | ✓ | discovery-log | REVIEW |
| best-agent-memory-mcp | reference | | ✓ | discovery-log | SOURCE-ONLY |
| claude-obsidian | plugin | ✓ | ✓ | discovery-log | REVIEW |
| ArcRift | tool | | ✓ | discovery-log | REVIEW |
| context-infrastructure | reference | | ✓ | SKIP | REVIEW |
| agentic-stack | tool | | ✓ | discovery-log | REVIEW |
| guild | tool | | ✓ | discovery-log | REVIEW |
| memsearch | tool | ✓ | ✓ | discovery-log | REVIEW |
| supermemory | platform | ✓ | ✓ | discovery-log | REVIEW |
| honcho | platform | ✓ | ✓/$ | discovery-log | REVIEW |
| MemPalace | tool | ✓ | ✓ | discovery-log | REVIEW |
| pro-workflow | plugin | ✓ | ✓ | SKIP | REVIEW |
| hivemind | tool | ✓ | ✓ | SKIP | REVIEW |
| Penelopa.ai | tool | | ✓ | SKIP | SOURCE-ONLY |
| AgentRecall-MCP | MCP server | ✓ | ✓ | discovery-log | REVIEW |
| make-no-mistakes-twice | tool | ✓ | ✓ | SKIP | SOURCE-ONLY |
| getspecstory | tool | ✓ | ✓ | SKIP | SOURCE-ONLY |
| mex | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| opencontext | MCP server | | ✓ | SKIP | SOURCE-ONLY |
| briefd | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| intent-continuity | tool | | ✓ | discovery-log | SOURCE-ONLY |
| genesis-memory | MCP server | | ✓ | SKIP | SOURCE-ONLY |
| delx-memory | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| Woolly | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| gogol | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| llm-wiki-cli | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| KoragraphMCP | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| okf-agent-memory | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| Attic | skill | | ✓ | discovery-log | SOURCE-ONLY |
| MemoryMint | tool | | ✓ | SKIP | SOURCE-ONLY |
| friday | tool | ✓ | ✓ | SKIP | SOURCE-ONLY |
| AgentMemory (hsuanshao) | tool | ✓ | ✓ | discovery-log | RUN |
| winnow | tool | ✓ | ✓ | SKIP | SOURCE-ONLY |
| TokenForge | tool | ✓ | ✓ | SKIP | SOURCE-ONLY |
| Recollect | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| jevmem | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| ctx-handoff-mod | plugin | ✓ | ✓ | SKIP | SOURCE-ONLY |
| project-sentinel | plugin | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| dsh-context-bridge | plugin | ✓ | ✓ | discovery-log | SOURCE-ONLY |

## MCP Servers (infrastructure)

| Tool | Type | Auto | Free | Evaluated | Evidence |
|------|------|------|------|------|------|
| awslabs/mcp | MCP server | ✓ | ✓ | discovery-log | REVIEW |
| antigravity-codex-mcp | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| nuphus-mcp | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| openuse | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| deskuse | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| open-computeruse | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| mcp-remote | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| AnywhereMCP | MCP server |  |  | discovery-log | SOURCE-ONLY |
| web-mcp-bridge | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| farhand | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| blender-mcp | MCP server | ✓ | ✓ | SKIP | REVIEW |
| unity-mcp | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| oh-my-android | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| trail | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| embody | MCP server | ✓ | | discovery-log | SOURCE-ONLY |
| codebase-memory-mcp | MCP server | ✓ | ✓ | discovery-log | REVIEW |
| fastapi_mcp | framework | | ✓ | discovery-log | REVIEW |
| nestjs/mcp | framework | | ✓ | discovery-log | SOURCE-ONLY |
| mcp-use | framework | | ✓ | discovery-log | REVIEW |
| cloudflare-mcp | MCP server | ✓ | ✓ | discovery-log | REVIEW |
| agent-toolkit-for-aws | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| confluence | MCP server | ✓ | ✓ | discovery-log | REVIEW |
| pi-delegate-mcp | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| devfleet | MCP server | ✓ | ✓ | SKIP | REVIEW |
| exa-mcp-server | MCP server | ✓ | ✓/$ | discovery-log | REVIEW |
| search-mcp | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| mcp-github-trending | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| gh-trending-calc | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| fal-ai-mcp-server | MCP server | ✓ | ✓/$ | SKIP | REVIEW |
| hyperframes | MCP server | ✓ | ✓ | SKIP | SOURCE-ONLY |
| fastmcp | framework | | ✓ | ADOPT | RUN |
| Figma-Context-MCP | MCP server | ✓ | ✓ | discovery-log | REVIEW |
| screenbench | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| firecrawl-mcp | MCP server | ✓ | ✓/$ | discovery-log | REVIEW |
| jevcrawl | MCP server | ✓ | ✓/$ | discovery-log | SOURCE-ONLY |
| github-mcp-server | MCP server | ✓ | ✓ | ADOPT | MEASURED |
| droidpod | MCP server | | ✓ | discovery-log | SOURCE-ONLY |
| shim-mcp | MCP server | ✓ | ✓ | SKIP | SOURCE-ONLY |
| mcp-atlassian | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| mcp-server-azure-devops | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| jira | MCP server | ✓ | ✓ | discovery-log | REVIEW |
| mcp-toolbox | MCP server | ✓ | ✓ | discovery-log | REVIEW |
| prisma | MCP server | ✓ | ✓ | discovery-log | REVIEW |
| datadam-mcp | MCP server | ✓ | ✓ | SKIP | SOURCE-ONLY |
| halfnine | tool | | ✓ | SKIP | SOURCE-ONLY |
| llm-safe-sql | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| Stepgate | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| modelcontextprotocol/servers | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| sequential-thinking | MCP server | ✓ | ✓ | SKIP | REVIEW |
| sentry | MCP server | ✓ | ✓ | discovery-log | REVIEW |
| watchtower | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| slack-skills-plugin | plugin | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| server-filesystem | MCP server | ✓ | ✓ | SKIP | REVIEW |
| mcpfs | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| server-github | MCP server | ✓ | ✓ | SKIP | REVIEW |
| supabase | MCP server | ✓ | ✓ | discovery-log | REVIEW |
| token-optimizer-mcp | MCP server | ✓ | ✓ | CONDITIONAL | REVIEW |
| opendocswork-mcp | MCP server | ✓ | ✓ | SKIP | REVIEW |
| plumb-mcp | MCP server | ✓ | ✓ | SKIP | REVIEW |
| figma-mcp-go | MCP server | ✓ | ✓ | SKIP | REVIEW |
| design-extract | MCP server | | ✓ | CONDITIONAL | REVIEW |
| pg-aiguide | MCP server | ✓ | ✓ | discovery-log | REVIEW |
| mcp2cli | tool | ✓ | ✓ | discovery-log | REVIEW |
| mirage | tool | | ✓ | discovery-log | REVIEW |
| Pare | MCP server | ✓ | ✓ | discovery-log | REVIEW |
| warden | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| mcptocodemode | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| Awwards-mcp | MCP server | | ✓ | discovery-log | SOURCE-ONLY |
| pocket-design-mcp | MCP server | | ✓ | discovery-log | SOURCE-ONLY |
| ref-tools-mcp | MCP server | ✓ | ✓/$ | SKIP | REVIEW |
| atlas-brief-mcp | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| briefing | MCP server | | ✓ | discovery-log | SOURCE-ONLY |
| Mintlify Index | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| exeora | MCP server | ✓ | ✓ | SKIP | SOURCE-ONLY |
| DesktopCommanderMCP | MCP server | ✓ | ✓ | SKIP | REVIEW |
| mac-developer-bridge | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| GemBridge | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| gemini-local-master-hub | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| DebugMCP | MCP server | ✓ | ✓ | discovery-log | REVIEW |
| google-workspace-mcp | MCP server | ✓ | ✓ | SKIP | REVIEW |
| mcp-context-forge | MCP server | ✓ | ✓ | discovery-log | REVIEW |
| agentic-resource-discovery | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| gh-aw-mcpg | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| mcp-migrate | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| good-mcp-server | skill | | ✓ | discovery-log | SOURCE-ONLY |
| mcp-vision-bridge | MCP server | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| junctio | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| skgate | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| runelay | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| PCP (Pirate Context Protocol) | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |

## Research & Discovery

| Tool | Type | Auto | Free | Evaluated | Evidence |
|------|------|------|------|------|------|
| Agent-Reach | tool | | ✓ | SKIP | REVIEW |
| net-deep-research | skill | | ✓ | discovery-log | SOURCE-ONLY |
| poirot | tool | | ✓ | discovery-log | SOURCE-ONLY |
| AutoResearchClaw | harness | ✓ | ✓ | discovery-log | REVIEW |
| aisuite | framework | | ✓ | SKIP | REVIEW |
| webclaw | tool | | ✓ | SKIP | REVIEW |
| firecrawl | tool | | ✓/$ | discovery-log | SOURCE-ONLY |
| oc | tool | | ✓ | discovery-log | SOURCE-ONLY |
| autoresearch | tool | ✓ | ✓ | SKIP | REVIEW |
| ARIS | skill | ✓ | ✓ | discovery-log | REVIEW |
| last30days-skill | skill | | ✓ | ADOPT | MEASURED |
| llm-council | tool | | ✓ | SKIP | REVIEW |
| PaperOrchestra | skill | | ✓ | SKIP | REVIEW |
| storm | tool | ✓ | ✓ | discovery-log | REVIEW |
| AutoSci | harness | ✓ | ✓ | discovery-log | REVIEW |
| notebooklm-py | tool | ✓ | ✓ | discovery-log | REVIEW |
| evo | tool | ✓ | ✓/$ | discovery-log | REVIEW |
| EvoTrace | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| awesome-llm-apps | reference | | ✓ | discovery-log | SOURCE-ONLY |
| Awesome-LLMOps (InftyAI) | reference | | ✓ | SKIP | SOURCE-ONLY |
| Awesome-LLMOps (tensorchord) | reference | | ✓ | discovery-log | SOURCE-ONLY |
| awesome-ai-gateways | reference | | ✓ | discovery-log | SOURCE-ONLY |
| Deep-Research-skills | skill | | ✓ | discovery-log | SOURCE-ONLY |
| best-skills | reference | | ✓ | discovery-log | SOURCE-ONLY |
| alyn | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| FactReach | skill | | ✓ | discovery-log | SOURCE-ONLY |
| mouseketool | tool | ✓ | ✓ | discovery-log | SOURCE-ONLY |
| reponebula | tool | | ✓ | discovery-log | SOURCE-ONLY |

## Reference

| Tool | Type | Auto | Free | Evaluated | Evidence |
|------|------|------|------|------|------|
| antigravity-awesome-skills | reference | | ✓ | discovery-log | REVIEW |
| awesome-agent-skills | reference | | ✓ | discovery-log | REVIEW |
| awesome-agent-skills (libukai) | reference | | ✓ | discovery-log | REVIEW |
| awesome-ai-agents | reference | | ✓ | SKIP | REVIEW |
| awesome-ai-agent-platforms | reference | | ✓ | discovery-log | SOURCE-ONLY |
| agent-infrastructure-landscape | reference | | ✓ | discovery-log | SOURCE-ONLY |
| italia-mcp-servers | reference | | ✓ | discovery-log | SOURCE-ONLY |
| Awesome-OKF | reference | | ✓ | discovery-log | SOURCE-ONLY |
| awesome-harness-evolution | reference | | ✓ | discovery-log | SOURCE-ONLY |
| awesome-claude-code | reference | | ✓ | CONDITIONAL | RUN |
| awesome-agent-extensions | reference | | ✓ | discovery-log | SOURCE-ONLY |
| awesome-design-md | reference | | ✓ | CONDITIONAL | REVIEW |
| ai-coders-library | reference | | ✓ | discovery-log | SOURCE-ONLY |
| awesome-claude-code-subagents | reference | | ✓ | discovery-log | REVIEW |
| awesome-reverse-engineering | reference | | ✓ | discovery-log | SOURCE-ONLY |
| ai-agents-for-beginners | reference | | ✓ | discovery-log | REVIEW |
| mcp-for-beginners | reference | | ✓ | ADOPT | REVIEW |
| genai-agents | reference | | ✓ | discovery-log | REVIEW |
| agents-towards-production | reference | | ✓ | discovery-log | SOURCE-ONLY |
| awesome-claude-skills (Composio) | reference | | ✓ | discovery-log | REVIEW |
| awesome-claude-skills (behisecc) | reference | | ✓ | SKIP | SOURCE-ONLY |
| awesome-claude-skills (travisvn) | reference | | ✓ | SKIP | REVIEW |
| claude-cookbooks | reference | | ✓ | discovery-log | SOURCE-ONLY |
| awesome-codex-skills | reference | | ✓ | discovery-log | REVIEW |
| awesome-llm-agents | reference | | ✓ | SKIP | REVIEW |
| awesome-hermes-agent | reference | | ✓ | SKIP | SOURCE-ONLY |
| awesome-ai-tools-for-ui | reference | | ✓ | SKIP | SOURCE-ONLY |
| awesome-openclaw-skills | reference | | ✓ | discovery-log | REVIEW |
| ai-engineering-from-scratch | reference | | ✓ | discovery-log | REVIEW |
| pi-from-scratch | reference | | ✓ | discovery-log | SOURCE-ONLY |
| claude-code | reference | | ✓ | discovery-log | REVIEW |
| claude-code-best-practice | reference | | ✓ | discovery-log | REVIEW |
| claude-code-system-prompts | reference | | ✓ | discovery-log | REVIEW |
| claude-code-tips | reference | | ✓ | SKIP | REVIEW |
| claude-howto | reference | | ✓ | discovery-log | REVIEW |
| claude-code-usage-analysis | reference | | ✓ | discovery-log | SOURCE-ONLY |
| Awesome-finance-skills | skill | | ✓ | SKIP | REVIEW |
| claude-plugins-official | reference | | ✓ | KEEP | REVIEW |
| dictionary-of-ai-coding | reference | | ✓ | ADOPT | REVIEW |
| ossrules | reference | | ✓ | discovery-log | SOURCE-ONLY |
| prompt-and-agent-engineering | reference | | ✓ | discovery-log | SOURCE-ONLY |
| Fabric | framework | | ✓ | SKIP | REVIEW |
| learn-claude-code | reference | | ✓ | discovery-log | REVIEW |
| awesome-harness-engineering | reference | | ✓ | discovery-log | SOURCE-ONLY |
| learn-harness-engineering | reference | | ✓ | discovery-log | SOURCE-ONLY |
| awesome-harness-in-production | reference | | ✓ | discovery-log | SOURCE-ONLY |
| dev-quality-gates | reference | | ✓ | discovery-log | SOURCE-ONLY |
| system-prompts-and-models | reference | | ✓ | discovery-log | REVIEW |
| CL4R1T4S | reference | | ✓ | SKIP | SOURCE-ONLY |
| tolaria | tool | | ✓ | SKIP | REVIEW |
| docmd | tool | | ✓ | discovery-log | REVIEW |
| agentskills | reference | | ✓ | ADOPT | MEASURED |
| SOP.md | reference | | ✓ | discovery-log | SOURCE-ONLY |
| agents-best-practices | skill | | ✓ | discovery-log | REVIEW |
| buildwithclaude | reference | | ✓ | discovery-log | REVIEW |
| agent-skills-collection | reference | | ✓ | SKIP | SOURCE-ONLY |
| awesome-mcp-servers | reference | | ✓ | discovery-log | SOURCE-ONLY |
| official-mcp-servers | reference | | ✓ | discovery-log | SOURCE-ONLY |
| awesome-deepseek-harness | reference | | ✓ | discovery-log | SOURCE-ONLY |
| karpathy-llm-wiki | skill | | ✓ | discovery-log | REVIEW |
| ctx | tool | | ✓ | discovery-log | REVIEW |
| system-prompts-leaks | reference | | ✓ | discovery-log | REVIEW |
| how-claude-code-works | reference | | ✓ | discovery-log | REVIEW |
| claude-code-ultimate-guide | reference | | ✓ | discovery-log | REVIEW |
| Prompt-Engineering-Guide | reference | | ✓ | discovery-log | REVIEW |
| 500-AI-Agents-Projects | reference | | ✓ | discovery-log | REVIEW |
| 12-factor-agents | reference | | ✓ | discovery-log | REVIEW |
| ag-ui | reference | | ✓ | discovery-log | REVIEW |
| openui | reference | | ✓ | discovery-log | SOURCE-ONLY |
| a2ui | reference | | ✓ | CONDITIONAL | REVIEW |
| MCP Apps (ext-apps) | reference | | ✓ | discovery-log | SOURCE-ONLY |
| awesome-generative-ai-guide | reference | | ✓ | discovery-log | SOURCE-ONLY |

---

## Legend

| Column | Values |
|--------|--------|
| **Type** | tool, skill, plugin, framework, harness, platform, MCP server, reference |
| **Auto** | ✓ = runs automatically (hooks, CI, background, MCP on-demand); blank = manual invocation |
| **Free** | ✓ = free/open source; $ = paid/proprietary; ✓/$ = freemium or open core |
| **Evaluated** | ADOPT = use in all projects; KEEP = validated, retaining; CONDITIONAL = use when specific conditions met; SKIP = evaluated and rejected; DEFER = promising but blocked, re-evaluate later; blank = not yet evaluated |

## Summary

| Stage | Tools | Validated | Recommended | Validated % |
|-------|-------|-----------|-------------|-------------|
| Plan | 160 | 51 | 7 | 32% |
| Implement | 505 | 157 | 4 | 31% |
| Verify | 89 | 26 | 2 | 29% |
| Review | 226 | 57 | 3 | 25% |
| Ship | 10 | 3 | 1 | 30% |
| Reflect | 12 | 6 | 3 | 50% |
| Outer Loop | 151 | 32 | 2 | 21% |
| Skills & Plugins | 185 | 59 | 4 | 32% |
| Memory & Context | 129 | 45 | 2 | 35% |
| MCP Servers | 90 | 21 | 2 | 23% |
| Research & Discovery | 28 | 8 | 1 | 29% |
| Reference | 72 | 19 | 4 | 26% |
| **Total** | **1657** | **484** | **35** | **29%** |
