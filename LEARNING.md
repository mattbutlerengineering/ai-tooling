# Learning

Curated external learning resources — YouTube channels, conference talks, and web
references for AI-assisted development — the passive-learning companion to the tool
inventory.

**Why this is separate from `CATALOG.md`:** the catalog inventories *installable
tooling* (skills, harnesses, MCP servers, frameworks), and its integrity tooling
assumes every entry is a GitHub repo — the install resolver, link-rot detector,
and archived-repo scan only understand `github.com/owner/repo` URLs, and
`reconcile-counts.py` treats the catalog as a count of tools. These resources are
neither installable nor GitHub repos, so they live here instead and never touch
those gates. Map the topics below onto the dev loop in
[WORKFLOW.md](WORKFLOW.md).

**When a set of talks has actually been watched and distilled**, the reading lives
in `methodologies/` and this page links to it — see
[software-factory-field-notes.md](methodologies/software-factory-field-notes.md),
which reduces six of the talks listed below to what they agree on, what they split
on, and which side to take. This page stays a *pointer* list; the distillations are
their own artifacts.

**Last verified:** 2027-01-01. `arxiv.org`, `github.com`, and `youtube.com` were all reachable;
`yt-dlp` (v2026.12.12) ran real `ytsearch8` flat-playlist queries across all eight core sweep topics
(software factories, agentic SDLC, AI-DLC, spec-driven development, context engineering, harness
engineering, comprehension debt/verification bandwidth/back pressure, levels of autonomy) and
returned real, titled results with no bot-wall hit.

**The one genuine find.** [AgenticOps: Accepting the Work of Coding Agents on Evidence, Not
Agreement](https://arxiv.org/abs/2612.45715) (OpenCSG; arXiv, submitted 2026-12-29) — added below
in Web resources & reading. Measured counter-evidence, from a hidden-test experiment and a
six-week merge-record snapshot, that an agent's own passing tests and agreement between agents are
weak stand-ins for an independent check — directly relevant to this page's verification-bandwidth
cluster. Confirmed via direct fetch, not a search summary.

**A second, smaller find** landed in [`methodologies/aws-ai-dlc.md`](methodologies/aws-ai-dlc.md)
rather than here: `awslabs/aidlc-workflows`'s `main` branch merged a new Construction stage,
**3.6 Code Review**, on 2026-12-31 (confirmed by cloning `main` read-only, HEAD `44eb745`), bumping
the reference implementation from 33 to 34 stages. A material correction to an existing methodology
doc, not a new `LEARNING.md` listing.

Several near-misses were checked and declined, all re-treatments or too stale for the window. Two
older Addy Osmani essays resurfaced on the software-factory and harness-engineering searches and
were confirmed to exist via direct fetch — "The Factory Model: How Coding Agents Changed Software
Engineering" (2026-02-25) and "Human Judgment Doesn't Leave the Software" (2026-08-21) — both many
months outside the roughly-last-week window and both restating the verification-is-the-bottleneck/
comprehension-debt argument this page's existing Osmani/Horthy cluster and academic papers already
cover in depth, with no new claim. "Stop Building Software Factories" (Justin McCarthy, Diffusion —
an AI Engineer talk found only via a third-party blog recap, no transcript or primary recording
located) reframes factory work as demand-discovery rather than production capacity, but the recap
contradicts nothing in the existing Horthy/Osmani/Sonar software-factory cluster and the talk itself
could not be checked against a primary source, so it was declined on both recency-to-claim and
verifiability grounds. A March 2026 Medium/HN post, "Closing the Loop — Optimizing the Agentic SDLC"
(only an aggregator mirror found, not the original), proposes git-worktree-per-task isolation for
parallel agents — ten months outside the window and the same worktree-parallelism ground this page's
existing AI-Engineer-talks entries already cover. Gergely Orosz's "What is a software factory?", the
Soei paper (arXiv:2610.39468), the Berkeley RDI autonomy-levels position paper, and the
"AI Harness Engineering" arXiv paper (2605.13357) — all already entries below — resurfaced on this
pass's searches and were not re-litigated. The YouTube sweep across all eight topics returned
channels/talks already tracked on this page (Dex Horthy's "12 Rules," Zach Lloyd/Warp, Andrew
Finch/Sonar, all already cited below) or vendor-explainer channels (IBM Technology, ByteByteGo,
Krish Naik, and similar) with no primary claim beyond what is already covered.

Several candidates were checked in detail and all declined, none surviving corroboration. Four
YouTube leads surfaced on the harness-engineering and agentic-engineering searches and were checked
against independent web sources rather than taken at face value: Ryan Lopopolo's "Harness
Engineering: How to Build Software When Humans Steer, Agents Execute" has conflicting secondary
accounts of its own venue (AI Engineer Europe 2026 vs. AI DevCon London, 1 June 2026) and his current
employer (OpenAI vs. Google), so it is many months outside the roughly-last-week window regardless
and was declined on recency alone without needing to resolve the conflict; Tejas Kumar's (IBM) "Build
a Coding Agent Harness From an Empty Loop" (published 2026-12-06, close to the window) is, per
secondary write-ups, a from-scratch harness build collapsing tools/context/guardrails into three
parts — the same build-your-own-harness-from-primitives ground this page's existing Fowler/
Anthropic/LangChain/OpenAI harness-engineering entries already cover, with no counter-evidence or
named methodology beyond that; the "State of Agentic Coding #N with Armin and Ben" (Armin Ronacher
and Ben Vinegar) podcast series has no single page confirming a full episode list or transcript, only
scattered secondary summaries of individual numbered episodes, so no specific claim from it could be
verified against a primary source; and Andrej Karpathy's "From Vibe Coding to Agentic Engineering"
conversation with Sequoia's Stephanie Zhan is dated 2026-04-30, eight months outside the window, on a
channel/figure this page already tracks via the Foundations section. A Geoffrey Huntley post
("Don't waste your back pressure," ghuntley.com/pressure) surfaced on the back-pressure search but
reads, per the search snippet, in the same orchestration-throughput sense of "back pressure" this
page's Tian Pan/Lucas Costa entries below were already declined for, not the verification-bandwidth
sense this page tracks. PostHog's "Can software factories actually work?" and Addy Osmani's "Agent
Harness Engineering" essay resurfaced on the software-factory and harness-engineering searches and
were not re-litigated — both already declined below. A widely-reposted, unattributed LinkedIn post
defining an "ADLC" (Agentic Development Lifecycle) distinct from AWS's AI-DLC surfaced on the ADLC
search; it names no original author or publication and attributes an "AI-native SDLC" label to
Anthropic that none of its reposts corroborate, so it was declined as an unverifiable source rather
than a real methodology lead — this page's own rule against citing an unresolvable claim.

The page was previously verified 2026-12-28 (no new `LEARNING.md` entries that pass; one correction
to [`methodologies/anthropic-ai-native-sdlc.md`](methodologies/anthropic-ai-native-sdlc.md) — see
below). `arxiv.org`, `github.com`, and `youtube.com` were all reachable this pass; `yt-dlp`
(v2026.12.12, freshly installed) ran real `ytsearch8` flat-playlist queries across nine of this
sweep's eleven scoped topics and returned real, titled results, after repeated `HTTP 403`s that
cleared on retry with backoff — the same rate-limit wall prior passes record, not a dead query.
Two topics never cleared across four retries each at increasing backoff (3s/8s/10s/15s):
`verification bandwidth / back pressure / comprehension debt` and `levels of autonomy`, the same
two this page's own history flags as repeat offenders (see the 2026-11-xx-era entries below noting
the bare `verification bandwidth AI agents` query returning only off-topic telecom hits, and
worse here — an outright `403` with no results at all) — both were covered by `WebSearch` instead.
`github.com`'s HTTPS endpoint was reachable, so `awslabs/aidlc-workflows` was re-checked by cloning
`main` read-only: HEAD moved to `297871b` (2026-12-28, same-day), and
`docs/guide/04-phases-and-stages.md` still opens on the identical sentence
[`aws-ai-dlc.md`](methodologies/aws-ai-dlc.md) already maps, *"The AI-DLC lifecycle is organized
into 5 phases containing 33 stages,"* so nothing was added to that file this pass.

**The one genuine find.** Anthropic published a companion to the already-mapped "AI-Native SDLC
playbook": ["The path to an AI-native SDLC: where and how to start"](https://claude.com/blog/the-path-to-an-ai-native-sdlc-where-and-how-to-start)
(2026-12-17, Louis Claxton — the original's own author — with Reshmi Krishna and Bernard Park),
surfaced on this pass's "agentic SDLC" web search. It fetched directly, clearing the
`EGRESS_BLOCKED`/bot wall every prior Anthropic-hosted source on this page has hit, and adds real
structure the original mapping didn't have: a Crawl/Walk/Run maturity ladder per stage, a three-step
bottleneck-finding method for *adopting* the chain rather than describing it, and the first concrete
product names (Claude Ship/Code Review, Claude Approvals, PR Steward, Claude Security, Claude Tag)
behind what the original called "governance as code." Folded into `anthropic-ai-native-sdlc.md`
directly rather than added here, since it is the same primary source already mapped, not a new
listing — the correction this page's "material correction to an existing methodology doc" bar is for.
None of the named products are open-source or independently installable (hosted, paid-plan features),
so nothing here is a `CATALOG.md` lead.

Several near-misses were checked and declined, all re-treatments of material this page already
covers. The YouTube sweep returned mostly vendor explainers and low-view-count channels on the
dark/light-factory and spec-driven-development searches (view counts in the single/double digits to
low hundreds), plus two already-declined re-treatments resurfacing again: Philipp Schmid's "I deleted
90% of my harness" (AI Engineer CODE 2026, declined twice already, below) and a DeepLearning.AI/
JetBrains spec-driven-development course (declined 2026-10-23, below) — both on channels/topics this
page has already assessed. Two already-covered primary sources resurfaced on the arXiv and
autonomy-levels searches and were not re-added: "Rebuilding an Enterprise Software Development
Lifecycle Around Coding Agents" (arXiv:2612.15607, the London Specialty Insurance report, already an
entry below) and The New Stack's "AI coding agent autonomy" (2026-12-09, already declined below, same
verification-not-scope framing as the existing Osmani/Berkeley-RDI/Swarmia material). "Trustworthiness
of Coding Agents: A Software Development Lifecycle-Oriented Survey" (arXiv:2612.11858) resurfaced on
the arXiv search and was not re-litigated — already declined by the 2026-12-18 pass below as a
synthesis with no new primary measurement.

The page was previously verified 2026-12-25 (no new entries this pass). `arxiv.org`, `github.com`, and `youtube.com`
were all reachable this pass; `yt-dlp` (v2026.12.12) ran real `ytsearch6`/`ytsearch8` flat-playlist
queries across all eleven of this sweep's scoped topics (software factories dark/lit, agentic SDLC,
AWS AI-DLC, ADLC, AI developer workflows, agentic engineering, spec-driven development, context
engineering, harness engineering, verification bandwidth/back pressure/comprehension debt, levels of
autonomy) and returned real, titled results; per-video caption/metadata fetches on three candidates
hit YouTube's bot-detection wall ("Sign in to confirm you're not a bot"), continuing the run every
pass has hit since 2026-10-07, so those three were checked via `WebSearch` corroboration instead.
`github.com`'s HTTPS endpoint was reachable, so `awslabs/aidlc-workflows` was re-checked by cloning
`main` read-only: HEAD moved to `2456b0d` (2026-12-25, same-day), the newest tag is still a preview
build (`v2.12.1-preview.20261224.1`, no stable release past `v2.11.3` already noted 2026-11-04), and
`docs/guide/04-phases-and-stages.md` still opens on the identical sentence
[`aws-ai-dlc.md`](methodologies/aws-ai-dlc.md) already maps, *"The AI-DLC lifecycle is organized
into 5 phases containing 33 stages,"* so nothing was added to that file this pass.

Several leads were checked and declined, all re-treatments or outside the sweep's window. Three "AI
Engineer" conference talks resurfaced on this pass's software-factory and agentic-engineering
searches — Tereza Tížková's "What It Actually Takes to Build a Software Factory" and Ryan Cooke's
"No, That's Not a Software Factory" (both AI Engineer World's Fair 2026, recorded ~2026-07, posted to
YouTube 2026-09-27) and Brendan O'Leary's "Agentic Engineering: Working With AI, Not Just Using It"
(AI Engineer Europe 2026, ~2026-04) — all months outside the roughly-last-week window and, per
secondary write-ups (the talks themselves hit the caption wall), restating the outcome-over-sandbox-
demo and research-plan-implement framing this page's existing Horthy/Schmid/Nisi AI Engineer entries
already cover. A Geoffrey Huntley podcast appearance ("Dark Factories, Cargo Cult AI, and Drunk
Agents," Aviator, 2026-06-18) makes the same "autonomous verification of software is the hard
problem" argument this page's Osmani/Horthy dark-factory material already carries, six months outside
the window. Christoph Treude's "Software Engineering After Human Comprehension? Review the Checks
Instead of Code" (arXiv:2612.01434, 2026-12-01, fetched directly) proposes "review by exception" —
accepting agent-written code against independently established verification criteria rather than
manual review of every change, grounded in Bainbridge's 1983 automation-irony framing — directly on
this page's verification-bandwidth/comprehension-debt interest, but it is a position paper proposing
no system and reporting no measurement of its own, the same no-completed-evaluation bar that declined
Hedwig, Willison's "Agentic Engineering Patterns," and the Berkeley RDI framing elsewhere on this
page. Two "software factory" posts surfaced on the dark/lit search (Pulley's "Touring Pulley's
Software Factory" on LessWrong, and Will Larson's "The software factory pattern lets agents run
projects, not just tasks," ~2026-09-20) restate the Osmani light/dark framing already on this page
with no new measured claim. No entry earned a place this pass.

The page was previously verified 2026-12-18 (two new entries that pass — see below). `arxiv.org` and `github.com`
were reachable via direct fetch this pass; `yt-dlp` ran real `ytsearch6`/`ytsearch8` flat-playlist
queries across this sweep's scoped topics (software factories dark/lit, agentic SDLC, AWS AI-DLC,
context/harness engineering, spec-driven development, levels of autonomy/verification bandwidth,
comprehension debt) and returned real, titled, dated results, but the one per-video fetch this pass
tried (`17-YSUHo6Lk`, below) hit YouTube's bot-detection wall ("Sign in to confirm you're not a
bot") on both a direct webpage fetch and a caption pull, continuing the run every pass has hit since
2026-10-07 — so that entry's content is cross-checked across independently-worded write-ups rather
than read from a transcript, the same standard this page applies whenever the wall blocks a lead.
`github.com`'s HTTPS endpoint was reachable, so `awslabs/aidlc-workflows` was re-checked by cloning
`main` read-only: HEAD moved to `293da49` (2026-12-18, same-day, a `teams` command fix unrelated to
the methodology), the newest tag is still a preview build, no stable release past the one already
noted, and `docs/guide/04-phases-and-stages.md` still opens on the identical sentence
[`aws-ai-dlc.md`](methodologies/aws-ai-dlc.md) already maps, *"The AI-DLC lifecycle is organized
into 5 phases containing 33 stages,"* so nothing was added to that file this pass.

Several near-misses were checked and declined. The New Stack's autonomy-levels piece and the Storey
"triple debt" Tech Lead Journal interview both resurfaced again on this pass's searches and were
already checked and declined by the 2026-12-11 and 2026-12-16 passes respectively — not
re-litigated. MIT Technology Review's "Why dim software factories are the way forward" (Tariq
Shaukat, 2026-12-11) proposes a middle "dim factory" term between Osmani's dark/light framing
already on this page — but republished copies of the piece carry the disclosure *"This content was
produced by Sonar. It was not written by MIT Technology Review's editorial staff"*, and Shaukat is
Sonar's CEO pitching Sonar's own code-quality product; declined on the same sponsored/vendor-claim
grounds this page already applies to 8090's and Cognition's self-reported numbers, not cited as
independent reporting. `ai-boost/awesome-harness-engineering`, a curated tool/pattern list surfaced
on the harness-engineering search, looks catalog-worthy as a reference artifact rather than a
methodology claim — named here for the discovery lane to pick up, the same split used for
`varun1505/awesome-software-factories` above. Two genuine finds earned a place: a long-chased
YouTube lead this page has declined five times since 2026-08-24 because every write-up sat on an
unreachable domain, finally resolved via a real flat-playlist search; and an arXiv industrial
experience report measuring the opposite side of the trade this page's most recent entry (Ling et
al., immediately above) argues against. See the dated entries below.

The page was previously verified 2026-12-16 (one new entry that pass — see below). `youtube.com`, `arxiv.org`,
`api.github.com`, and `newsletter.pragmaticengineer.com` were all reachable via direct fetch this
pass; `yt-dlp` ran real `ytsearch6`/`ytsearch8` queries across all eight of this sweep's scoped
topics (software factories dark/lit, agentic SDLC, AWS AI-DLC, spec-driven development, context
engineering, harness engineering, comprehension debt, levels of autonomy) and returned real, titled
results; no per-video caption fetch was attempted this pass, since every candidate resolved from its
own page or paper rather than needing a transcript. `github.com`'s git HTTPS endpoint was reachable,
so `awslabs/aidlc-workflows` was re-checked by cloning `main` read-only: HEAD moved to `717f2b7a`
(2026-12-16, same-day, a `doctor` command bugfix), the newest tag is still a preview build
(`v2.12.1-preview.20261215.1`, no stable release past the one noted 2026-12-14), and
[`04-phases-and-stages.md`](https://github.com/awslabs/aidlc-workflows/blob/main/docs/guide/04-phases-and-stages.md)
still opens on the identical sentence [`aws-ai-dlc.md`](methodologies/aws-ai-dlc.md) already maps,
*"The AI-DLC lifecycle is organized into 5 phases containing 33 stages,"* so nothing was added to
that file this pass.

Several near-misses were checked and declined. A Tech Lead Journal interview with Margaret-Anne
Storey on "triple debt" and a YC Root Access context-engineering talk (actually Dex Horthy, credited
generically on the listing) both surfaced on this pass's searches but are re-treatments of primary
sources already on this page — the Storey arXiv paper (2603.22106) and Horthy's HumanLayer/Factory
talks above — not re-added. PostHog's "Can software factories actually work?" (Jina Yoon, read
directly) argues a dark factory stops looking reckless once "deciding what to build" is cleanly split
from "building it," but it is from 2026-08-11, four months outside this sweep's window, and restates
the Horthy rebuttal already covered rather than adding a new claim. Two arXiv papers from this
exact week were read and weighed against each other: ["Trustworthiness of Coding Agents: A Software
Development Lifecycle-Oriented Survey"](https://arxiv.org/abs/2612.11858) (Wang et al., v1
2026-12-07) synthesizes 344 primary studies by dev-loop stage and trustworthiness property, directly
on this page's own stage-mapping interest, but it coins no named framework of its own and reports no
new primary measurement — the same synthesis-without-primary-data call already made against the
Northeastern University survey and Bhati's first reading, declined on that basis; and ["Toward
Information-Aware and Verifiable Agentic Systems for Software Engineering"](https://arxiv.org/abs/2612.03971)
(Apostolou, Holmström Olsson, Bosch, 2026-12-02) is an early-stage PhD research plan — a completed
literature review plus interviews establishing a research agenda, with the actual case study and its
verification methods explicitly described as "ongoing" and "planned" — declined for the same
no-completed-measurement reason as the Hedwig and "AI Codebase Maturity Model" papers already
declined elsewhere on this page. AWS's Strands team open-sourced **Strands Factory**, a reference
architecture for running a software factory on the Strands Harness/AgentCore (InfoQ, 2026-12-02) —
plausibly catalog-worthy as an installable artifact, named here rather than added for the discovery
lane to pick up, the same split already used for Project C2 and `attractor` above. The one addition
below is the sharpest kind of counter-evidence this sweep is scoped to find, measured the same week
it was submitted.

The page was previously verified 2026-12-14 (two new entries that pass — see below). `arxiv.org`,
`newsletter.pragmaticengineer.com`, and `github.com` were all reachable via direct fetch this pass;
`yt-dlp` (freshly installed, v2026.12.12) ran real `ytsearch6` queries across eight of this sweep's
scoped topics (software factories dark/lit, agentic SDLC, AWS AI-DLC, spec-driven development,
context engineering, harness engineering, comprehension debt, levels of autonomy) and returned real,
titled results; no per-video caption fetch was attempted this pass; every candidate the listings and
web search turned up either resolved by reading the channel/title/view-count alone or by a direct
page fetch, so the YouTube bot-detection wall noted on every pass since 2026-10-07 was not re-tested.
`github.com`'s HTTPS endpoint was reachable, so `awslabs/aidlc-workflows` was re-checked by cloning
`main` read-only: HEAD moved to `f810e802` (2026-12-14, same-day), and
[`04-phases-and-stages.md`](https://github.com/awslabs/aidlc-workflows/blob/main/docs/guide/04-phases-and-stages.md)
still opens on the identical sentence [`aws-ai-dlc.md`](methodologies/aws-ai-dlc.md) already maps,
*"The AI-DLC lifecycle is organized into 5 phases containing 33 stages,"* so nothing was added to
that file this pass.

Several near-misses were checked and declined. Philipp Schmid's "I deleted 90% of my harness"
AI Engineer CODE talk resurfaced on this pass's harness-engineering search but was already checked
in detail and declined by the 2026-12-11 pass below — not re-litigated. GitHub's customer-story
video "17 agents, one SDLC: How Levi Strauss reimagined development" reports vendor-sourced
percentage gains (delivery time, throughput, quality-pass rate) with no disclosed controlled
methodology — the same vendor-throughput-claim shape `aws-ai-dlc.md` already declines to adopt at
face value for AWS's own numbers, declined here on the same grounds rather than added as a case
study. AWS's re:Invent 2026 announcements (Kiro moving to team-wide shared "Crew" context/memory,
the "Amplify" agent-hosting service, and "Project C2," a neurosymbolic bug-finder AWS says caught
800+ bugs across 22 open-source repos) are product-feature news rather than a structural change to
the AI-DLC methodology `aws-ai-dlc.md` maps — none alters the phase/stage pipeline, so none earned an
update there; Project C2 in particular looks catalog-worthy and is named in this PR's body for the
discovery lane rather than added here. A repeat cluster of "software factory"/"dark factory" vendor
explainers and AWS AI-DLC YouTube videos surfaced again and was declined on the same repeat-coverage
grounds as prior passes. Two genuine finds earned a place: an arXiv case study proposing boundary
criteria for which layer (agent harness, factory harness, or domain) a given mechanism or failure
belongs to, with measured inter-rater agreement on its own classification scheme; and a Pragmatic
Engineer piece giving the "software factory" term's actual history (coined 1968, mostly-failed
1970s–80s attempts) as counter-evidence to its 2026 framing as something new. See the dated entries
below.

The page was previously verified 2026-12-11 (two new entries that pass — see below). `arxiv.org` and `github.com`
were reachable via direct fetch this pass; `yt-dlp` ran real `ytsearch8` queries across eight of this
sweep's scoped topics (software factories dark/lit, agentic SDLC, AWS AI-DLC, spec-driven
development, context engineering, harness engineering, levels of autonomy, comprehension debt) and
returned real, titled results, but the one per-video caption fetch this pass tried hit YouTube's
bot-detection wall ("Sign in to confirm you're not a bot"), continuing the run every pass has hit
since 2026-10-07 — so, as before, no transcript was read and search-listing metadata stood in for it.
`github.com`'s HTTPS endpoint was reachable, so `awslabs/aidlc-workflows` was re-checked by cloning
`main` read-only: HEAD moved to `83a30052` (2026-12-11, same-day), and
[`04-phases-and-stages.md`](https://github.com/awslabs/aidlc-workflows/blob/main/docs/guide/04-phases-and-stages.md)
still opens on the identical sentence [`aws-ai-dlc.md`](methodologies/aws-ai-dlc.md) already maps,
*"The AI-DLC lifecycle is organized into 5 phases containing 33 stages,"* so nothing was added to
that file this pass.

One near-miss was checked and declined: The New Stack's
["AI coding agent autonomy"](https://thenewstack.io/ai-coding-agent-autonomy/) (2026-12-09),
surfaced on the levels-of-autonomy search, argues the dividing line between autonomy levels is
whether something outside the agent's control can verify its output, not how much work it does
unsupervised — but the page returned HTTP 403 to direct fetch, and the framing itself (verification,
not scope, as the real axis) is the same claim this page's existing Osmani/Berkeley-RDI/Swarmia
autonomy-levels material already makes, which prior passes have repeatedly declined to re-add in new
vendor dress. Declined here on the same grounds, with no primary-source quote to add since the
article itself could not be fetched. Two genuine finds earned a place: a controlled crossover
experiment measuring a direct comprehension gap between LLM-generated and self-written code, and a
small audit-trail case study of a gated spec-driven Claude Code workflow whose sharpest finding is
that the workflow's own self-judging orchestrator — not the externally-scoped executor it watches —
was the weak point. See the dated entries below.

The page was previously verified 2026-12-09 (one new entry that pass — see below). `arxiv.org`, `github.com`, and
`ai.engineer` were all reachable this pass via direct fetch, and `yt-dlp` ran real `ytsearch6`
queries across nine of this sweep's scoped topics (software factories dark/lit, agentic SDLC, AWS
AI-DLC, spec-driven development, context engineering, harness engineering, verification
bandwidth/back pressure, comprehension debt, levels of autonomy) and returned real, dated results
for the on-topic queries; as on every pass since 2026-10-07, per-video metadata and caption fetches
hit YouTube's bot-detection wall ("Sign in to confirm you're not a bot"), so no transcript was read
and search-listing metadata stood in for it. The verification-bandwidth/back-pressure and
levels-of-autonomy queries returned entirely off-topic noise (networking-bandwidth and MRI
explainers for the former, vehicle-autonomy-level videos for the latter) rather than anything about
coding agents — the same weak-query problem prior passes have noted for these two terms specifically.
`github.com`'s HTTPS endpoint was reachable, so `awslabs/aidlc-workflows` was re-checked by cloning
`main` read-only: HEAD moved from `c391b762` (2026-12-07) to `b3f9111` (2026-12-09, same-day), the
newest stable release is still `v2.11.5` (only preview tags run past it, through
`v2.11.6-preview.20261208.1`), and
[`04-phases-and-stages.md`](https://github.com/awslabs/aidlc-workflows/blob/main/docs/guide/04-phases-and-stages.md)
still opens on the identical sentence [`aws-ai-dlc.md`](methodologies/aws-ai-dlc.md) already maps,
*"The AI-DLC lifecycle is organized into 5 phases containing 33 stages,"* so nothing was added to
that file this pass.

One near-miss was checked in detail and declined: Philipp Schmid's (Google DeepMind) AI Engineer
CODE 2026 talk ["I deleted 90% of my harness (And It Got Better)"](https://ai.engineer/code/2026/talks/philipp-schmid),
surfaced on the harness-engineering search, compares four harness configurations (a bash-only tool
set against structured file-system tools) across roughly 350 coding/terminal/office tasks, reporting
scores within about six points of each other while token cost differs substantially (the bash-only
configuration reportedly near 2x cheaper, with a higher cache-hit rate) — but each task ran once, and
Schmid himself flagged on the talk page that the score gap may be noise rather than signal. That is
the same argued-claim-with-thin-validation shape this page's harness-engineering cluster has already
declined twice before (the 2026-11-09 Arjmandi/"Agentic Harness Engineering" entries and the
2026-11-25 Zhong & Zhu entry), checked via the talk's own `ai.engineer` page plus two independent
secondary write-ups (a DEV Community post and a StartupHub.ai critique arguing the same thin-evidence
point). A repeat cluster of channels/talks this page already covers in substance was also declined
without a detailed note: Greg Isenberg's "Software Factory" course, Port's "Dark Factories Lit at the
Edges" talk, a repeat AWS re:Invent 2025/Humans-in-the-Loop AI-DLC cluster, and IBM
Technology/Google Cloud Tech context-engineering explainers. One genuine find earned a place — see
below.

The page was previously verified 2026-12-07 (three new entries that pass — see below). `youtube.com`, `arxiv.org`,
`github.com`, and `newsletter.pragmaticengineer.com` were all reachable this pass (no egress wall),
and `yt-dlp` ran real `ytsearch` queries across all twelve of this sweep's scoped topics (software
factories dark/lit, agentic SDLC, AWS AI-DLC, ADLC, AI developer workflows, agentic engineering,
spec-driven development, context engineering, harness engineering, verification bandwidth/back
pressure, comprehension debt, levels of autonomy) and returned real, dated results. Per-video
metadata/subtitle fetches hit the same YouTube bot-detection wall noted on every pass since
2026-10-07 ("Sign in to confirm you're not a bot") on the three IDs this pass tried, so the two
Stanford lectures added below are cited from their flat-playlist listing (title/channel/view-count,
confirmed real) rather than a transcript read. `github.com`'s HTTPS endpoint was reachable, so
`awslabs/aidlc-workflows` was re-checked by cloning `main` read-only and diffing against the
`8a49be4` commit noted 2026-12-02: HEAD moved to `c391b762` (2026-12-07, same-day), the newest
stable release is still `v2.11.5` (only preview tags run past it, through
`v2.11.6-preview.20261206.1`), and the ~34 intervening commits are internal fixes (opencode/Kiro
integration, intent/unit bookkeeping, config and plugin-sync edge cases) with
[`04-phases-and-stages.md`](https://github.com/awslabs/aidlc-workflows/blob/main/docs/guide/04-phases-and-stages.md)
still opening on the identical sentence [`aws-ai-dlc.md`](methodologies/aws-ai-dlc.md) already maps,
*"The AI-DLC lifecycle is organized into 5 phases containing 33 stages,"* so nothing was added to
that file this pass.

Several near-misses were checked and declined. Hedwig (arXiv 2605.11495, accepted to the ACM CAIS
2026 demo track), surfaced on the levels-of-autonomy search and read directly, is a CLI agent that
adapts its own autonomy from developer feedback, informed by a 21-engineer formative survey — but it
is a system/demo paper with no quantitative evaluation of the system itself, declined on the same
no-measurement grounds already applied to the Berkeley RDI framing and the "AI Codebase Maturity
Model" (arXiv 2604.09388) elsewhere on this page. Simon Willison's "Agentic Engineering Patterns"
guide (read directly) is, by its own author's description, "very much a work in progress" — a loose,
ungated collection of topical patterns rather than a named staged methodology, with no measured data
— declined on the same bar 8090/AWS set rather than added as this page's first Willison citation. A
cluster of "software factory"/"dark factory" vendor and analyst write-ups surfaced on this pass's
search (Qodo, BCG Platinion, Augment Code, Mindstudio, a HackerNoon "dark factory pattern" piece),
checked at summary level, all repeat the light-vs-dark framing Osmani's essay and Horthy's talks
already on this page cover with no new measured claim, and a repeat AWS AI-DLC YouTube cluster (an
AWS re:Invent 2025 DVT214 session, an AWS Humans In The Loop Podcast episode) adds nothing beyond
this page's own repo-tracking above. Three genuine finds earned a place: a CMU staggered-difference-
in-differences study measuring a sustained quality cost from agent adoption in real open-source
repositories — the counter-evidence this sweep is scoped to prefer; a Dex Horthy piece distinct from
the factory-postmortem and slop-bench talks already here, giving practitioner context-engineering
heuristics instead; and a new academic resource, two lectures from Stanford's first offering of
CS329Z ("Engineering AI Agents"). See the dated entries below.
The page was previously verified 2026-12-02 (that pass found nothing new — `awslabs/aidlc-workflows`
rechecked at `8a49be4`, still 5 phases/33 stages; see the dated footnote below for what else was
checked and declined), and before that 2026-11-30 (that pass's additions — the No AI Slop manifesto
confirmed via direct fetch of its own GitHub gist; Horthy's "12 Rules" follow-up talk cross-checked
via an independent transcript-summary tool after YouTube blocked that pass's direct video/caption
fetch with a bot-check wall; and a re-check of `awslabs/aidlc-workflows`, then tagged v2.11.5,
finding no structural change since the 2026-11-04 update note — see the dated entries below), and
before that 2026-11-25 (that pass's additions, confirmed via direct fetch — see the dated footnote
below). That pass was previously verified 2026-11-23 (that
pass's addition, confirmed via direct fetch), and before that 2026-11-20 (that pass found nothing new), and
before that 2026-11-18 (that pass's addition, confirmed via direct fetch), and before that 2026-11-16 (that pass's addition, confirmed via direct fetch), and before that 2026-11-11 (that pass's addition, confirmed via direct fetch), and before that 2026-11-09 (that pass's additions, confirmed via direct fetch), and before that 2026-11-02 (that pass's addition, confirmed via direct fetch), and before that 2026-10-28 (that pass's additions, likewise
confirmed via direct fetch), and before that 2026-10-26 (that pass's addition, likewise
confirmed via direct fetch), and before that 2026-10-23 (that pass's addition, likewise
confirmed via direct fetch), and before that 2026-10-21 (that pass's additions, likewise
confirmed via direct fetch), and before that 2026-10-19 (that pass's additions, likewise
confirmed via direct fetch), and before that 2026-10-16 (that pass's addition, likewise
confirmed via direct fetch), and before that 2026-10-14 (that pass's additions, likewise
confirmed via direct fetch), and before that 2026-10-12 (that pass's additions, likewise
confirmed via direct fetch), and before that 2026-10-07 (that pass's additions, likewise
confirmed via direct fetch), and before that 2026-09-21 (that pass's additions, confirmed via search corroboration;
see the dated footnote below for what else was checked). The rest of the page was previously
verified 2026-09-16, and before that 2026-08-05 — the six software-factory channels and talks added
below were confirmed live at that date (metadata pulled directly, and each talk was
watched end to end). The rest of the page was last confirmed 2026-06-28 — channel
URLs, listed video links, and web resources confirmed via web fetch. Channels with
no per-video links had no specific video confirmed at verification time (channel is
still good; titles were left out rather than link to a guess). The Anthropic
harness-design entry added 2026-08-07 was confirmed live at that date via search
corroboration (official Anthropic X post + third-party coverage); the sandbox this
pass ran in could not directly fetch anthropic.com to quote it. The five entries
added 2026-08-10 (Osmani's Agentic Autonomy Levels, Hashimoto's harness-engineering
origin post, Fowler's harness-engineering series, and the "Debt Behind the AI Boom"
arXiv paper) were confirmed live via web search corroboration only — this run's
sandbox had no route to mitchellh.com, martinfowler.com, addyosmani.com, or
arxiv.org (network egress policy blocked each with a 403), and youtube.com was
blocked outright, so no video search or transcript pull ran this pass. Every fact
above is paraphrased from search-engine summaries rather than quoted from a
directly-fetched page; nothing is presented as a verbatim quote. The three entries
added 2026-08-12 (Horthy's HumanLayer talk and Osmani's Light and Dark / Own the
Outer Loop posts) hit the same wall — this pass's sandbox had no route to
addyosmani.com, arxiv.org, or any of the pages hosting the Horthy talk
(daily.dev, finance.biggo.com), and youtube.com was blocked outright — so all
three are confirmed live via web search corroboration only, cross-checked against
multiple independent search results per claim. One number initially surfaced for
the Horthy talk (a specific incident-rate percentage across a named developer
count) could not be corroborated on a second, differently-worded search and is
deliberately not repeated below — only the qualitative outcome (dark-factory run,
codebase degraded, project rebuilt) that multiple independent sources agree on.
The two arXiv papers added 2026-08-14 (the Microsoft CLI-agent rollout study and
the developer-agent misalignment study) hit the same wall from the other side:
this pass's sandbox egress proxy blocked `arxiv.org` outright (`EGRESS_BLOCKED`),
and `youtube.com` was blocked outright too, so neither paper's PDF/HTML was
directly read and no video search ran this pass. Both papers' figures below are
paraphrased from multiple independent, differently-worded search results that
themselves quote the papers' own abstracts — not from a directly-fetched page —
cross-checked the same way the three entries above were. The AGENTS.md entry
added 2026-08-17 hit the identical wall — `arxiv.org` and `youtube.com` both
`EGRESS_BLOCKED` again — so both papers' figures below are likewise paraphrased
from independent search summaries quoting each paper's own abstract, cross-checked
against each other rather than read directly. The Shen & Tamkin skill-formation entry
added 2026-08-19 hit the same wall a third time (`arxiv.org` and `anthropic.com` both
`EGRESS_BLOCKED`, and `youtube.com`/`asdlc.io` too — no video search or transcript pull
ran this pass either), so its figures are likewise cross-checked across multiple
independent search summaries rather than read from the source. This pass also looked at
[ASDLC.io](https://asdlc.io/concepts/agentic-sdlc/) (villetakanen/asdlc-io, ★30) as a
possible new methodology mapping and declined it — a single-maintainer project well
below the bar 8090's Software Factory and AWS's AI-DLC set for a `methodologies/` doc.
The Faros AI "Acceleration Whiplash" entry added 2026-08-21 hit the same wall a fourth
time — `youtube.com` was blocked outright again (no video search ran), and both
`faros.ai` and the report's own `pages.faros.ai` PDF host returned `EGRESS_BLOCKED`, so
its figures are cross-checked across multiple independent third-party write-ups agreeing
on the same numbers rather than read from the report directly. This pass also checked a
search-engine claim of an AWS AI-DLC "Workflow 2.0" release dated 2026-08-14 directly
against `awslabs/aidlc-workflows`'s own GitHub releases page (reachable this pass) and
found no such release — the newest tag there is v1.0.1 — so nothing was added on that
lead; it was a search-summary artifact, not a real update. The 2026-08-24 pass re-checked
that same claim and found it partly right this time — see the dated update in
[`aws-ai-dlc.md`](methodologies/aws-ai-dlc.md) — confirmed by fetching
`awslabs/aidlc-workflows`'s own `main` and `v2` branch files directly rather than from
search summaries; `github.com`/`raw.githubusercontent.com` were the only domains this
pass's sandbox could reach. `arxiv.org`, `youtube.com`, `metr.org`, and every third-party
write-up site tried (scienceblog.com, letsdatascience.com, particula.tech, aiboffinhub.com,
valueaddvc.com, startuphub.ai, finance.biggo.com) returned `EGRESS_BLOCKED`. The two METR
entries added this pass are therefore cross-checked across multiple independent
search-engine summaries of METR's own two blog posts rather than read from the posts
directly — every figure below appeared consistently across at least two independently-
worded summaries. This pass also found a well-documented account of Uber's "Managed
Software Factory" (Uday Kiran Medisetty and Adam Huda, reportedly at AI Engineer World's
Fair) and declined to add it: every source describing it in enough detail to write an
honest entry — the talk itself and every third-party write-up found — sat on a domain this
pass could not reach, so no resolvable primary URL could be confirmed. The 2026-08-26 pass
hit the identical wall a fifth time — `youtube.com` was blocked outright at the proxy level
(not just individual videos, confirmed via a bare `ytsearch3:test` query), and `arxiv.org`,
`openai.com`, `developers.openai.com`, `alphaxiv.org`, and `newsletter.port.io` all returned
`EGRESS_BLOCKED` — so the two entries added this pass (the CMU code-review study and the
OpenAI harness entries below) are cross-checked across multiple independently-worded search
summaries rather than read from source, the same standard applied throughout this page. This
pass re-checked the Uber "Managed Software Factory" lead once more (a newsletter.port.io
write-up looked promising) and hit the same unreachable-domain wall as before — still
declined, for the same reason. `awslabs/aidlc-workflows`'s `v2` branch has not merged to
`main` since the 2026-08-24 update in [`aws-ai-dlc.md`](methodologies/aws-ai-dlc.md), so
that doc needed no further change this pass. The 2026-08-28 pass re-checked that repo directly
(cloned `main` read-only rather than via search) and confirmed it: the newest commit is a
2026-08-27 issue-template tweak ("mark v2 current in issue forms"), `v2` is still an unmerged
branch, and `main`'s own README still reads, verbatim, *"🟡 OPERATIONS PHASE — Deployment and
monitoring (future)"* — no material change since the 2026-08-24 note. This pass hit the same
egress wall a sixth time — `youtube.com` was blocked at the proxy level again (a bare
`ytsearch3:test` yt-dlp query failed with a 403 on the CONNECT tunnel, confirmed independently via
a direct `curl` to both `youtube.com` and `arxiv.org`), so no video search or transcript pull ran.
The three entries added this pass (the Galster configuration-adoption census, the Lahiri
intent-formalization paper, and the Qwen Team verification-horizon paper) are therefore
cross-checked across multiple independently-worded search summaries rather than read from source,
the same standard applied throughout this page. This pass also re-surfaced StrongDM's February
2026 "dark factory" write-up (the origin of the term this page's Osmani and Horthy entries already
discuss at length) and declined it — six months old, and it adds no claim beyond what those two
entries already cover. The 2026-08-31 pass hit the identical egress wall a seventh time — a bare
`ytsearch3:test` yt-dlp query failed with a 403 on the CONNECT tunnel and a direct `curl` to both
`youtube.com` and `arxiv.org` failed identically, so no video search or transcript pull ran and the
one entry added this pass (below) is cross-checked across independently-worded search summaries
rather than read from source. `github.com` and `raw.githubusercontent.com` were reachable this pass
(same as 2026-08-24/2026-08-28), so `awslabs/aidlc-workflows` was re-checked directly by cloning
`main` read-only rather than via search: `main`'s HEAD (`af650cf9`, 2026-08-29) still carries the
same "Announcing 2.0 (GA)" banner first noted on 2026-08-24, the `v2` branch is still separate and
unmerged, and the `OPERATIONS PHASE` section on `main` is still, verbatim, *"Deployment and
monitoring (future)"* — no material change since the 2026-08-28 note, so nothing was added on that
thread this pass. This pass also found a Mercari GEARS 2025 talk ("Specs to Code with Coding
Agents: Where Do Engineers Come In?") on one team's spec-driven-development experience and declined
it — the only public record is a slide deck, not text that can be quoted verbatim, and its own
finding (generated code matched spec but needed heavy refactoring to become "good" code) is a single
team's anecdote rather than a measured result, unlike the entries already on this page.
The 2026-09-04 pass hit the identical egress wall an eighth time — a bare `ytsearch3:test`
yt-dlp query failed with a 403 on the CONNECT tunnel and the agent-proxy's own status endpoint
recorded `connect_rejected` CONNECT failures for `www.youtube.com`, `arxiv.org`,
`martinfowler.com`, and `addyosmani.com` alike — so no video search or transcript pull ran, and
the four entries added this pass (two Anthropic research posts, an Anthropic engineering
postmortem, and a Universidad Politécnica de Madrid spec-driven-development paper) are
cross-checked across multiple independently-worded search summaries rather than read from
source, the same standard applied throughout this page. `github.com` and
`raw.githubusercontent.com` were reachable this pass (via a read-only `git clone`, the same path
used since 2026-08-24), so `awslabs/aidlc-workflows` was re-checked directly rather than via
search: `main`'s HEAD is unchanged at `a277af2`, the exact commit
[`aws-ai-dlc.md`](methodologies/aws-ai-dlc.md)'s 2026-09-02 update already confirmed, so nothing
further was added on that thread this pass. This pass also found `ai-boost/awesome-harness-engineering`,
a curated list of harness-engineering tools, patterns, and evals — plausibly worth a
discovery-lane look, named here rather than added, since a `CATALOG.md` row is outside this
lane's scope. The 2026-09-07 pass hit the identical egress wall a ninth time — a bare
`ytsearch3:test` yt-dlp query failed with a 403 on the CONNECT tunnel and a direct `curl` to both
`youtube.com` and `arxiv.org` failed identically (`connect_rejected`), so no video search or
transcript pull ran, and the one entry added this pass (below) is cross-checked across
independently-worded search summaries rather than read from source, the same standard applied
throughout this page. `github.com` and `raw.githubusercontent.com` were reachable this pass (same
as every pass since 2026-08-24), so `awslabs/aidlc-workflows` was re-checked directly by cloning
`main` read-only: HEAD moved to `e768988` (2026-09-07, a Windows `safe.directory` test fix) with no
new tag past `v2.7.0`, and the README's GA banner and phase structure are unchanged from the
2026-09-02 note in [`aws-ai-dlc.md`](methodologies/aws-ai-dlc.md) — a maintenance commit, not a
methodology change, so nothing was added on that thread this pass. This pass also found
`strongdm/attractor`, a non-interactive coding-agent spec (three markdown files, no code — "feed
these into your coding agent of choice") built for StrongDM's dark-factory Software Factory —
plausibly worth a discovery-lane look as an installable artifact, named here rather than added for
the same reason as `awesome-harness-engineering` above. The StrongDM dark-factory write-up itself
was already declined on 2026-08-31 as adding no claim beyond what the Osmani/Horthy entries below
already cover, and that holds for `attractor` too — it is the same factory's tooling, not a new
methodology claim. The 2026-09-09 pass hit the identical egress wall a tenth time — a bare
`ytsearch3:test` yt-dlp query failed with a 403 on the CONNECT tunnel, confirmed independently via
the agent proxy's own status endpoint recording `connect_rejected` for `www.youtube.com` — so no
video search or transcript pull ran, and the one entry added this pass (below) is cross-checked
across independently-worded search summaries rather than read from source, the same standard
applied throughout this page. `github.com` and `raw.githubusercontent.com` were reachable this pass
(same as every pass since 2026-08-24), so `awslabs/aidlc-workflows` was re-checked directly by
cloning `main` read-only: HEAD moved to `52da70a` (2026-09-09, a hook-adapter routing fix) and a new
tag `v2.8.0` has appeared since the 2026-09-07 note's `v2.7.0`, but the single commit between the
two tags (`fix: accept source-ref-only provenance checks`) is a bug fix rather than a methodology
change, and the README's GA banner and phase structure are unchanged — so nothing further was added
on that thread this pass. This pass also found and declined a September 2026 arXiv survey by a
Northeastern University author ("Beyond Code Generation: Reliability, Verification, and Cost
Economics in the Agentic Software Development Lifecycle") — a single-author literature synthesis
drawing on sources this page already cites individually (Faros AI, the Microsoft rollout study,
METR) with no new primary measurement or named framework of its own, the same call already made
against ASDLC.io and the StrongDM re-surfacing above. It also found Addy Osmani's "Agent Harness
Engineering" essay (May 2026, also republished on O'Reilly Radar) and declined to add it separately:
its own concrete example is the LangChain benchmark result added below, so citing Osmani's synthesis
of it would be a re-treatment rather than the primary source. The 2026-09-11 pass hit the identical
egress wall an eleventh time — a bare `ytsearch3:test` yt-dlp query failed with a 403 on the CONNECT
tunnel and a direct `curl` to `youtube.com`, `arxiv.org`, `anthropic.com`, and `martinfowler.com` all
failed identically (`connect_rejected`), so no video search or transcript pull ran, and the one entry
added this pass (below) is cross-checked across independently-worded search summaries rather than
read from source, the same standard applied throughout this page. `github.com` and
`raw.githubusercontent.com` were reachable this pass (same as every pass since 2026-08-24), so
`awslabs/aidlc-workflows` was re-checked directly by cloning `main` read-only: HEAD moved to `0a21d7f`
(2026-09-11, "add intent archive and unarchive lifecycle verbs") — a CLI feature for the workflow
tool's own intent-tracking, not a phase or GA-status change — so nothing was added on that thread
this pass. This pass also checked the dark-factory/lit-factory, ADW, context-engineering, and
levels-of-autonomy searches the sweep is scoped to and found only re-treatments of ground this page
already covers in depth (the Osmani/Horthy/Zakariasson/Anthropic-autonomy entries above) or vendor
content with no new primary claim — nothing there earned a place. The one addition, below, is
counter-evidence: a controlled difference-in-differences study finding Cursor adoption's velocity
gain is transient while its complexity and static-analysis-warning cost is not, from the same CMU
research group (Kästner, Vasilescu, Miller) behind the "3100 Opinions" entry already on this page.
The 2026-09-14 pass hit the identical egress wall a twelfth time — a direct `curl` to `youtube.com`,
`arxiv.org`, `anthropic.com`, and `martinfowler.com` all failed identically (`connect_rejected`) and
a bare `ytsearch3:test` yt-dlp query failed with a 403 on the CONNECT tunnel, so no video search or
transcript pull ran, and the two entries added this pass (below) are cross-checked across
independently-worded search summaries rather than read from source, the same standard applied
throughout this page. `github.com` and `raw.githubusercontent.com` were reachable this pass (same as
every pass since 2026-08-24), so `awslabs/aidlc-workflows` was re-checked directly by cloning `main`
read-only: HEAD moved to `572c826` (43 commits since 2026-09-11's `0a21d7f`), tags now run through
`v2.8.2` (a `v2.8.3-preview` also exists, a nightly build artifact rather than a release). None of it
is a methodology change: the diff against `v2.7.0`'s README is almost entirely an install-mechanism
rewrite (the old per-harness `bun`-copy install replaced by a single native `aidlc` CLI binary
installer) plus a rename — "adaptive scopes" is now marketed as "workflow profiles," and the
project's own `docs/guide/workflow-profiles.md` says outright *"the engine calls a workflow profile
a scope. The two terms describe the same choice from different perspectives"* — so the 5-phase/
33-stage/14-agent structure this doc mapped on 2026-09-02 is unchanged; nothing was added on that
thread this pass. This pass also checked the dark-factory/lit-factory, agentic-SDLC,
harness-engineering, spec-driven-development, and levels-of-autonomy searches the sweep is scoped
to and found mostly re-treatments already covered (Swarmia's five autonomy levels, March 2026;
"Agentsway," an AI-native methodology name from an October 2025 preprint; a multi-agent-coordination
essay cluster from around March 2026 framing concurrent coding agents as a distributed-systems
problem) or small single-repo academic papers below this page's bar (a Kotlin skill-optimization
taxonomy, a six-framework SDD process taxonomy) — none of those earned a place on their own. Two
things did: both are fresh (submitted 2026-09-07 and 2026-09-11, inside this pass's one-week window)
and both are the highest-value kind of find this sweep is scoped to look for — one is a direct,
measured contradiction of a specific tool's self-reported numbers that this repo's own catalog had
already flagged as unverified, the other is the first large-N empirical security study found for
this page of exactly the skill/hook/MCP-config artifact class this repo installs and catalogs.
The 2026-09-16 pass hit the identical egress wall a thirteenth time — a direct `curl` to
`youtube.com`, `arxiv.org`, `anthropic.com`, and `martinfowler.com` all failed identically
(`connect_rejected`), and a fresh `pip install yt-dlp` followed by a bare `ytsearch3:test` query
failed with a 403 on the CONNECT tunnel, so no video search or transcript pull ran, and the one
entry added this pass (below, citing two companion papers) is cross-checked across independently-
worded search summaries rather than read from source, the same standard applied throughout this
page. `github.com` and `raw.githubusercontent.com` were reachable this pass (same as every pass
since 2026-08-24), so `awslabs/aidlc-workflows` was re-checked directly by cloning `main` read-only:
HEAD moved to `09be7bd` (2026-09-16), tags now run through `v2.9.0`. The README was substantially
rewritten in this range — it drops the "GA on main" version-status banner and the "OPERATIONS
PHASE ... (future)" placeholder language this page's [`aws-ai-dlc.md`](methodologies/aws-ai-dlc.md)
update log has tracked since 2026-08-24, replacing it with a stable multi-harness pitch (Claude
Code, Kiro CLI, Kiro IDE, Codex CLI, Cursor, opencode, GitHub Copilot) and feature additions (11
workflow profiles, Commit Provenance, an adversarial AI PR-review agent, on-demand Construction
autonomy) — but the structure `aws-ai-dlc.md` actually maps, 5 phases / 33 stages / a 14-agent
roster (11 domain experts, 2 reviewers, 1 adaptive composer), is stated verbatim and unchanged, so
nothing was added to that file this pass. This pass also checked the dark-factory/lit-factory, ADW,
harness-engineering, and levels-of-autonomy searches the sweep is scoped to and found only
re-treatments of ground this page already covers (Osmani's light/dark framing; IndyDevDan's
software-factory video and its now-productized `disler/super-simple-software-factory` skill —
named here rather than added, a discovery-lane candidate rather than a methodology claim) or vendor
content with no new primary claim, including Anthropic's own 2026 Agentic Coding Trends Report (a
customer-case-study forecast document, not a research paper — declined on the same grounds already
applied to the Faros/CodeRabbit vendor material this page distinguishes from its measured entries)
and Cognition's self-reported OCBC/Itaú deployment numbers. Two off-topic near-misses on term
overlap alone were declined as out of scope rather than as weak evidence: an arXiv paper on
"verification bandwidth" in *scientific peer review* (not code review), and a longitudinal pilot
study on a general "verification bottleneck" in human problem-solving with no coding-specific task
design. The one entry added this pass is the genuine find: the first quantified research this page
carries specifically against naive "more context is better," directly on the context-engineering
topic in this sweep's scope.
The 2026-09-18 pass hit the identical egress wall a fourteenth time — a fresh `pip install yt-dlp`
followed by a bare `ytsearch3:test` query failed with a 403 on the CONNECT tunnel
(`Tunnel connection failed: 403 Forbidden`), and a direct `curl` to `youtube.com`, `arxiv.org`,
`anthropic.com`, and `martinfowler.com` all failed identically, so no video search or transcript
pull ran. `github.com`, `api.github.com`, and `raw.githubusercontent.com` were reachable this pass
(same as every pass since 2026-08-24), so `awslabs/aidlc-workflows` was re-checked directly by
cloning `main` read-only: HEAD moved to `87cc7f0` (2026-09-18), the engine's own tool count grew
70 → 71, and the roadmap/release-process docs picked up native-binary, config-wizard and
release-channel detail — all internal engineering and release-process content; the 5-phase/
33-stage/14-agent structure [`aws-ai-dlc.md`](methodologies/aws-ai-dlc.md) maps is unchanged, so
nothing was added on that thread this pass. This pass also checked IBM's "AI-DLC: The AI-Driven
Development Lifecycle" explainer page and declined it — it is a generic glossary-style term
explainer with no named pipeline or stage structure of its own, unlike AWS's `aidlc-workflows`
(a real, versioned, open-source product this page already maps) — its reuse of the identical
"AI-DLC" initialism for a different, undocumented concept is worth a reader's caution rather than a
new entry, and none is added here. It also found and declined a June 2026 arXiv paper proposing
graduated human-oversight tiers for agentic code generation specifically in regulated domains
(banking/finance compliance, mapped against Bank of Thailand, MAS, NIST AI RMF and EU AI Act
regimes) as out of this catalog's scope rather than as weak evidence, the same call already made
against off-topic near-misses in the 2026-09-16 pass. The one addition this pass is a correction
rather than a new find: the 2026-09-14 pass found arXiv 2609.04681 and declined it as a synthesis
"with no new primary measurement or named framework of its own" — a closer read this pass, cross-checked
across three independent sources, shows that call was wrong: the paper does coin four named
concepts. The entry below corrects the record and cites it on that basis, the same bar Farrag's
PRP/AAMT/SGM synthesis already cleared elsewhere on this page.
The 2026-09-21 pass hit the identical egress wall a fifteenth time — a fresh `pip install yt-dlp`
followed by a bare `ytsearch3:test` query failed with a 403 on the CONNECT tunnel, and a direct
`curl` to `youtube.com`, `arxiv.org`, `anthropic.com`, and `martinfowler.com` all failed identically
(`connect_rejected`), so no video search or transcript pull ran, and the two entries added this pass
(folded into the existing AGENTS.md-efficacy and long-context entries above, rather than added as new
sections, since both are third data points on questions this page already tracks) are cross-checked
across independently-worded search summaries rather than read from source, the same standard applied
throughout this page. `github.com` and `raw.githubusercontent.com` were reachable this pass (same as
every pass since 2026-08-24), so `awslabs/aidlc-workflows` was re-checked directly by cloning `main`
read-only: HEAD moved to `21206e5` (2026-09-21), tags now run through `v2.9.0` (plus two preview
builds). The diff since `v2.7.0` is substantial in the CLI-reference and harness-integration guides
(`docs/guide/12-cli-commands.md` and a new `18-install-and-lifecycle.md` alone add over 2,000 lines),
but `docs/guide/04-phases-and-stages.md` still declares five phases (0-4: Initialization, Ideation,
Inception, Construction, Operation) matching the structure [`aws-ai-dlc.md`](methodologies/aws-ai-dlc.md)
already maps — an install/CLI documentation expansion, not a methodology change, so nothing was added
to that file this pass. This pass also checked the software-factory, agentic-SDLC, harness-engineering,
spec-driven-development, and levels-of-autonomy searches the sweep is scoped to and found mostly
re-treatments of ground this page already covers (BCG Platinion and iTmethods/Sombra "dark factory"
vendor explainers with no primary claim beyond Osmani's framing above; a Swarmia five-levels-of-autonomy
post already cited in the 2026-09-16 note) or single-repo/small-N academic work below this page's bar —
one exception considered and declined: Monperrus, ["The End of Code Review: Coding Agents Supersede
Human Inspection"](https://arxiv.org/abs/2606.13175) (arXiv, 2026-06) is a position paper arguing
human review no longer justifies its cost against capable-enough agents; declined because its three
claims are argued from named review goals and a cost-benefit framing rather than measured against a
task set the way every other counter-evidence entry on this page is, so it reads as a strong opinion
this page's Verifiability rationale already disagrees with, not new evidence for or against it. Two
genuine finds earned a place instead, both narrowing rather than merely restating open questions this
page already tracks — a third controlled study on whether `AGENTS.md`/context files help coding
agents, and a third paper on what "more context" costs a coding agent, each folded into its existing
entry above rather than opened as a new section.
The 2026-10-07 pass found the egress wall gone rather than merely cracked once: a direct
`curl` to `youtube.com`, `arxiv.org`, `martinfowler.com`, and `anthropic.com` all returned
`200`, and `yt-dlp` ran real `ytsearch` queries and fetched video metadata without the proxy
403 that blocked every pass since 2026-08-10 (one brief 2026-10-05 exception for `arxiv.org`
only) — though per-video subtitle/transcript downloads still hit YouTube's own bot-detection
wall (`HTTP Error 429` then "Sign in to confirm you're not a bot") independent of the proxy,
so no transcript was read this pass. Both entries added below were read directly from their
own pages rather than cross-checked from search summaries — the first pass able to do that
for more than one source. `github.com`'s HTTPS git endpoint was reachable too (same as every
pass since 2026-08-24), so `awslabs/aidlc-workflows` was re-checked directly by cloning `main`
read-only: HEAD moved to `a49da8b` (2026-10-07), the newest tag is still a preview build
(`v2.10.1-preview.20261006.2`, no stable release past the `v2.10.0` noted since 2026-09-25),
and `docs/guide/04-phases-and-stages.md` still declares the same 5-phase/33-stage structure
[`aws-ai-dlc.md`](methodologies/aws-ai-dlc.md) already maps — a maintenance commit, not a
methodology change, so nothing was added on that thread this pass. This pass also checked the
software-factory/dark-lit, agentic-SDLC, ADW, spec-driven-development, context-engineering, and
levels-of-autonomy searches the sweep is scoped to and found mostly re-treatments or vendor
explainers with no primary claim beyond what this page already covers (a Swarmia five-levels
post already cited 2026-09-16; a cluster of "agentic developer workflow" explainers restating
the delegate/review/own pattern IndyDevDan's and `implement-issue`'s entries above already
cover) plus three near-misses declined on substance or scope rather than added: a Y Combinator
Paper Club talk, "Why The Harness Matters More Than The Model," whose concrete evidence (a
model scoring 30% vs. 95% on ARC-AGI under different harnesses) is about general
abstract-reasoning benchmarks rather than coding delivery, the same scope line already drawn
against the Cloud Security Alliance and Zheng et al. governance papers on 2026-09-18/10-02; a
VERA context-compression paper (arXiv 2608.29897) that matched this sweep's "context
engineering" search only on the term — its seven benchmarks are general multimodal/long-horizon
agent tasks, not coding, the same off-topic-overlap shape as the "Agentic Pressure" false lead
declined 2026-09-28; and a Hannah Foxwell QCon London talk, "The Reinvention of the Dev Team,"
which a web-search summary first dated to this week but which the conference's own listing
places in March 2026 — seven months old, and its team-composition advice is ground Osmani's
Own the Outer Loop and Zakariasson's talk above already cover. Two genuine finds earned a place
instead. One is a direct, measured complication of this page's own Marmelab entry: a controlled
UC Berkeley/Arena study running 7 models through 3 harnesses on 2 benchmarks finds harness
choice barely moves success rate (97.8% vs. 96.7% for the same model on the same benchmark)
while moving cost by up to 5x — a different axis than Marmelab's 20-point harness-driven
success-rate swing, read together as evidence that *which* axis a harness controls (cost vs.
correctness) may itself depend on the model/task regime, the same conditionality Fan et al.'s
companion ablation above already found. The other is the largest single synthesis yet in this
page's harness-engineering cluster: a 164-scholarly-source literature review building a public,
versioned catalog of 206 reliability records, arguing the same system-over-model case this
cluster's other entries have each made from one company's or one paper's vantage point, backed
by a concrete illustration of why self-reported agent completion is not evidence of correctness.
The 2026-09-23 pass hit the identical egress wall a sixteenth time — a fresh `pip install yt-dlp`
followed by a bare `ytsearch1:test` query failed with a 403 on the CONNECT tunnel, and a direct
`curl` to `arxiv.org` failed identically, so no video search or transcript pull ran, and the three
entries added this pass (two harness-engineering papers and a spec-driven-development corpus study,
below) are cross-checked across independently-worded search summaries rather than read from source,
the same standard applied throughout this page. `github.com`'s HTTPS git endpoint and
`raw.githubusercontent.com` were both reachable this pass (the web UI at `github.com/owner/repo`
403'd directly, distinct from the CONNECT-tunnel failure on `arxiv.org`/`youtube.com`), so
`awslabs/aidlc-workflows` was re-checked directly by cloning `main` read-only: HEAD moved to
`79ff008` (2026-09-23, a Windows Codex CI readiness fix), and the README still states the same
5-phase/33-stage structure [`aws-ai-dlc.md`](methodologies/aws-ai-dlc.md) already maps — a
maintenance commit, not a methodology change, so nothing was added on that thread this pass. This
pass also checked the software-factory/dark-lit, agentic-SDLC, ADW, and levels-of-autonomy searches
the sweep is scoped to and found only re-treatments or vendor content with no primary claim beyond
what this page already covers (a paywalled Gartner analyst report repeating the dark-factory framing
already covered via Osmani/Horthy; HCLTech, BCG Platinion, and Sombra vendor write-ups in the same
category as prior passes' declines) plus two out-of-scope near-misses: a Cloud Security Alliance
autonomy-levels-and-controls framework, declined as an AI-governance/compliance taxonomy rather than
a coding-delivery autonomy ladder — the same call already made against the regulated-domain
oversight-tiers paper on 2026-09-18 — and an "AI Developer Workflow" (ADW) open-source framework
grown out of IndyDevDan's course material, named here rather than added since a `CATALOG.md` row is
outside this lane's scope. Three genuine finds earned a place instead — two companion papers giving
this page's harness-engineering cluster its first source-code-grounded and its first controlled
ablation evidence, after five entries that argued the discipline in prose, and a census of
spec-driven-development artifacts at a scale the cluster's other entries only theorize about.
The 2026-09-25 pass hit the identical egress wall a seventeenth time — a direct `curl` to
`youtube.com` and `arxiv.org` both failed with a 403 on the CONNECT tunnel, and a WebFetch of
`arxiv.org` failed identically (`EGRESS_BLOCKED`), so no video search or transcript pull ran, and
the one entry added this pass (below) is cross-checked across independently-worded search summaries
rather than read from source, the same standard applied throughout this page. `github.com`'s HTTPS
git endpoint and `raw.githubusercontent.com` were both reachable this pass (same as every pass since
2026-08-24), so `awslabs/aidlc-workflows` was re-checked directly by cloning `main` read-only: HEAD
moved to `60214a0` (2026-09-25, a CI-only nightly-preview-build fix), and a new `2.10.0` release
(2026-09-24, up from the `v2.9.0`/`v2.8.x` tags noted 2026-09-21) rolls up conversation-aware review
workflows, stronger Construction gates, and multi-harness project coexistence — but
`docs/guide/04-phases-and-stages.md` still declares the same 5-phase/33-stage structure
[`aws-ai-dlc.md`](methodologies/aws-ai-dlc.md) already maps, so nothing was added on that thread this
pass. This pass also checked the software-factory/dark-lit, agentic-SDLC, harness-engineering,
spec-driven-development, ADW, and levels-of-autonomy searches the sweep is scoped to and found mostly
re-treatments or vendor explainers with no primary claim beyond what this page already covers
(HCLTech and BCG Platinion "agentic software factory" write-ups repeating the Osmani/Zakariasson
framing above; MindStudio and HackerNoon dark-factory explainers repeating Osmani's Light and Dark
post nearly verbatim; a BCG "Harness Engineering" post and a LangChain "Anatomy of an Agent Harness"
post, both on domains this pass's sandbox blocked outright — `bcg.com` and `www.langchain.com` both
`EGRESS_BLOCKED` — so neither could be read and neither is cited; a marmelab.com "State of AI Harness
Engineering 2026" post published the day before this pass, also `EGRESS_BLOCKED` and likewise not
cited) plus one considered and declined on substance:
[Wheeler, "The Substrate Collapse: AI Code Generation Invalidates Authorship-Based Knowledge
Metrics"](https://arxiv.org/abs/2606.20882) (arXiv, 2026-06) argues truck-factor and
degree-of-authorship metrics are invalidated because AI-generated code severs the
authorship-implies-comprehension inference they rest on — genuinely on-topic for this page's
Verifiability framing, but a single-author argued position with no task-set measurement behind it,
the same shape the Monperrus paper was declined for on 2026-09-21. The one addition this pass is the
sharpest kind of counter-evidence the sweep is scoped to find, this time cutting the *other* way
against this page's own accumulated pessimism: a fuzz-testing reliability study finding AI-generated
reimplementations of ten Linux utilities failed *less* often under AFL++ than their human-written
reference versions (see below). Confirmed via multiple independently-worded search summaries — this
pass's sandbox blocked `arxiv.org` outright, so the paper itself was not directly read.
The 2026-09-28 pass hit the identical egress wall an eighteenth time — a fresh `pip install yt-dlp`
followed by a bare `ytsearch3:test` query failed with a 403 on the CONNECT tunnel, and a WebFetch of
`arxiv.org` failed identically (`EGRESS_BLOCKED`), so no video search or transcript pull ran, and the
one entry added this pass (below) is cross-checked across independently-worded search summaries rather
than read from source, the same standard applied throughout this page. `github.com`'s HTTPS git
endpoint was reachable this pass (same as every pass since 2026-08-24), so `awslabs/aidlc-workflows`
was re-checked directly by cloning `main` read-only: HEAD moved to `e51888b` (2026-09-28, a Bolt
worktree/submodule fix), only preview tags exist past the `v2.10.0` release noted 2026-09-25, and
`docs/guide/04-phases-and-stages.md` still declares the same 5-phase/33-stage structure
[`aws-ai-dlc.md`](methodologies/aws-ai-dlc.md) already maps — a maintenance commit, not a methodology
change, so nothing was added on that thread this pass. This pass also checked the software-factory/
dark-lit, agentic-SDLC, ADW, context-engineering, and levels-of-autonomy searches the sweep is scoped
to and found mostly re-treatments or vendor explainers with no primary claim beyond what this page
already covers (Gartner, BCG Platinion, iTmethods, and Sombra "dark factory"/"agentic software
factory" write-ups repeating the Osmani/Zakariasson/Horthy framing above; Mastra's September 2026
"Factory Beta" self-reported PR/issue percentages, the same self-reported-vendor-number shape already
declined for Cognition's OCBC/Itaú numbers) plus one near-miss word-overlap false lead worth recording
so it isn't re-surfaced: arXiv 2609.05995, "Agentic Pressure: The Endogenous Entropy of Reliable
Autonomy," matched this sweep's "back pressure" search only on the word "pressure" — it is an AI
*safety* paper about jailbreak-adjacent goal-pressure dynamics, not a coding-agent SDLC finding, and
is out of scope rather than weak evidence. The one addition this pass is a genuine, not-yet-covered
paper squarely on this sweep's "verification bandwidth / back pressure" topic, naming a governance
mechanism the page's existing throughput-vs-review entries (Faros AI, "Debt Behind the AI Boom") have
so far only measured as a correlation.
The 2026-09-30 pass hit the identical egress wall a nineteenth time — a fresh `pip install yt-dlp`
followed by a bare `ytsearch1:test` query failed with a 403 on the CONNECT tunnel
(`Tunnel connection failed: 403 Forbidden`), and a direct `curl`/WebFetch to `youtube.com`, `arxiv.org`,
and `dora.dev` all failed identically (`EGRESS_BLOCKED`/`000`), so no video search or transcript pull
ran, and the three entries added this pass (below) are cross-checked across independently-worded
search summaries rather than read from source, the same standard applied throughout this page.
`github.com`'s HTTPS git endpoint was reachable this pass (same as every pass since 2026-08-24), so
`awslabs/aidlc-workflows` was re-checked directly by cloning `main` read-only: HEAD moved to `984d301`
(2026-09-30, a `.gitignore` fix naming the rules that hide shared records), and
`docs/guide/04-phases-and-stages.md` still declares the same 5-phase/33-stage structure
[`aws-ai-dlc.md`](methodologies/aws-ai-dlc.md) already maps — a maintenance commit, not a methodology
change, so nothing was added on that thread this pass. This pass also checked the software-factory,
agentic-SDLC, ADW, spec-driven-development, and levels-of-autonomy searches the sweep is scoped to and
found mostly re-treatments or vendor material already covered (BCG Platinion's "Agentic Software
Factory" piece; Gartner's September 2026 SDLC market overview, both repeating the
Osmani/Zakariasson/Horthy framing above) plus three near-misses considered and declined. Spotify
Engineering's own account of "Honk," its internal migration agent (650+ PRs/month, senior engineers
reportedly not hand-writing code since December 2025) is a genuine, well-documented deployment, but
self-reported by the vendor's own customer with no independent measurement — the same shape already
declined for Cognition's OCBC/Itaú numbers and Anthropic's own Agentic Coding Trends Report, so it is
named here rather than cited as evidence. A widely-summarized "DORA 2026" set of figures (22,000
developers, +54% bugs, +242.7% incidents/PR, +441% PR review time) turned out on closer checking to be
search-engine conflation, not a second data point: those are the *Faros AI* "Acceleration Whiplash"
figures already cited above, misattributed to DORA's separately-published "ROI of AI-assisted Software
Development" report by multiple summarized sources — `dora.dev` was `EGRESS_BLOCKED` this pass, so the
real DORA report's own figures could not be confirmed independently, and nothing was added on that
lead rather than risk citing Faros's numbers twice under two names. `SDAD: Spec-Driven Agentic
Development for the AI-Native SDLC` (arXiv 2608.20341, submitted 2026-05-05, two academic authors) was
also declined for a `methodologies/` doc — a formalization proposal with no shipped, adopted tooling
behind it, well below the bar 8090's Software Factory and AWS's AI-DLC set (the same call already made
against ASDLC.io, Mercari's GEARS talk, and Uber's "Managed Software Factory"). Three genuine finds
earned a place instead: a qualitative framework reconfiguring supervisory-control theory specifically
for coding-agent delegation, an audit paper naming which parts of agent accountability go undocumented
as supervision recedes, and a controlled study that is the first source on this page to directly
instrument verification burden as a measured HCI variable rather than an inferred cost.
The 2026-10-02 pass hit the identical egress wall a twentieth time — a fresh `pip install yt-dlp`
followed by a bare `ytsearch3:test` query failed with a 403 on the CONNECT tunnel
(`Tunnel connection failed: 403 Forbidden`), so no video search or transcript pull ran, and the three
entries added this pass (below) are cross-checked across independently-worded search summaries rather
than read from source — a direct `WebFetch` of `arxiv.org` and of `marmelab.com` both failed with
`EGRESS_BLOCKED` this pass too, the same standard applied throughout this page. `github.com`'s HTTPS
git endpoint was reachable this pass (same as every pass since 2026-08-24), so `awslabs/aidlc-workflows`
was re-checked directly by cloning `main` read-only: HEAD moved to `04f41ca8` (2026-10-02), the newest
tag is still a preview build (`v2.10.1-preview.20260928.1`, no stable release past `v2.10.0`), and
`docs/guide/04-phases-and-stages.md` still declares the same 5-phase/33-stage structure
[`aws-ai-dlc.md`](methodologies/aws-ai-dlc.md) already maps — a maintenance commit, not a methodology
change, so nothing was added on that thread this pass. This pass also checked the software-factory/
dark-lit, agentic-SDLC, ADW, and levels-of-autonomy searches the sweep is scoped to and found mostly
re-treatments or vendor explainers with no primary claim beyond what this page already covers
(`varun1505/awesome-software-factories`, a curated tool list rather than a methodology claim, named
here rather than catalogued since that is the discovery lane's call; MindStudio and i-SCOOP dark-factory
explainers repeating Shapiro's five-level ladder and Osmani's framing already covered; a September 2026
Gartner "Innovation Insight: Coding Agent Harness Engineering" report, paywalled with no public figures
to cite) plus one near-miss on substance: [Zheng et al., "Separating Capability from Permission: A
Governance Framework for Agentic AI Autonomy Levels"](https://arxiv.org/abs/2607.23438) (arXiv,
2026-07) proposes a real distinction — Allowed Autonomy Level (a risk/oversight/accountability
authorization) versus Autonomous Capability Level (what the agent can technically do) — but its
worked example is an enterprise data-engineering agent, not a coding-delivery pipeline, the same
AI-governance-rather-than-coding-autonomy-ladder call already made against the Cloud Security
Alliance framework on 2026-09-18; declined on scope, not weak evidence. Three genuine finds earned a
place instead. One is the sharpest kind of counter-evidence this sweep is scoped to find: a 28-month
panel study instrumenting an enterprise's own documented "2x more PRs per engineer" mandate end to
end, showing the throughput gain is real but is paid for by review being automated away rather than
scaled up — a mechanism this page's Faros AI and Wang/Liu "backpressure" entries above have so far
only inferred from a correlation. The second is the first source-grounded, large-scale field audit in
this page's harness-engineering cluster (246 repositories, 57 publications), with the first clean
model-held-constant ablation showing harness choice alone swings success rate by twenty points. The
third is a Google-authored controlled ablation giving the spec-driven-development cluster its first
measured result on a concrete sub-task (bug-detecting test generation) rather than an argued claim
about the whole SDLC.
The 2026-10-05 pass broke the egress wall every pass since 2026-08-10 had hit: a direct `WebFetch` of
`arxiv.org` (both `/abs/` and `/html/` paths) succeeded, so the one entry added this pass (below) was
read from the paper's own HTML rather than cross-checked from search summaries — the first time this
page can say that for an arXiv source since the pre-2026-08-10 passes. `youtube.com` stayed blocked:
a fresh `pip install yt-dlp` followed by a bare `ytsearch1:test` query still failed with a 403 on the
CONNECT tunnel, so no video search or transcript pull ran regardless. `github.com`'s HTTPS git endpoint
was reachable (same as every pass since 2026-08-24), so `awslabs/aidlc-workflows` was re-checked
directly by cloning `main` read-only: HEAD moved to `9e096e5` (2026-10-05), the version banner still
reads `2.10.0` (no new stable release past the one noted 2026-09-25), and `docs/guide/04-phases-and-
stages.md` still declares the same 5-phase/33-stage/14-agent structure
[`aws-ai-dlc.md`](methodologies/aws-ai-dlc.md) already maps — a maintenance commit, not a methodology
change, so nothing was added on that thread this pass. This pass also checked the software-factory/
dark-lit, agentic-SDLC, spec-driven-development, context-engineering, harness-engineering, ADW, and
levels-of-autonomy searches the sweep is scoped to and found only re-treatments or vendor explainers
with no primary claim beyond what this page already covers (Factory AI's "Factory 2.0" launch and an
Encore/Augment/Replicas/RunPane cluster of "what is a software factory" explainers, all repeating the
Osmani/Shapiro framing above; an i-scoop dark-factory write-up and a Swarmia/MindStudio-style five-levels
post, likewise already covered) plus two named rather than added since a `CATALOG.md` row is this lane's
discovery-lane handoff, not its own call: `sostrowsk/agentic-developer-workflow`, a 7-phase Claude
Agent SDK + Codex orchestrator built on the same "control flow is code, not prompt" thesis IndyDevDan's
entry above already states, and a Mindstudio/CodeScene cluster of "deterministic gates beat agent
review" posts describing the same pattern `implement-issue`'s own TDD/review/CI composition already
implements, neither naming a framework or measurement this page doesn't already carry. The one addition
is a conceptual framework rather than new primary data, but it earns its place the way Farrag's and
Bhati's syntheses did: UC Berkeley researchers (Zaharia and Stoica, Spark/Ray's co-creators) naming two
distinct, checkable failure gaps — requirement and model — that unify reward hacking and hallucination
under one vocabulary and sit squarely on this page's Verifiability framing, complementing rather than
repeating the Qwen Verification Horizon entry already here.
The 2026-10-12 pass found the egress wall still open, same as 2026-10-05: a direct `curl` to
`youtube.com`, `arxiv.org`, `martinfowler.com`, and `anthropic.com` all returned `200`. `yt-dlp`'s
search API worked without the proxy 403 (`ytsearch10:` queries against software-factory, AI-DLC,
spec-driven-development, context-engineering, and levels-of-autonomy/harness-engineering terms all
returned real results), but per-video metadata and subtitle fetches hit YouTube's own bot-detection
wall again ("Sign in to confirm you're not a bot") on every id tried but one — so no transcript was
read, and the handful of new-looking channel hits below could not be dated or corroborated well
enough to add; all four entries added this pass were read directly from their own pages rather than
cross-checked from search summaries. `github.com`'s HTTPS git endpoint was reachable too (same as
every pass since 2026-08-24), so `awslabs/aidlc-workflows` was re-checked directly by cloning `main`
read-only: HEAD moved to `d2a35b7` (2026-10-12), and a new stable release, `v2.11.0` (2026-10-08, up
from the `v2.10.0` noted 2026-09-25), adds a parallel-execution and team-mode layer — stage-major vs.
Unit-major Construction walks, swarm batches of independent Units, and per-person checkouts in team
mode — but `docs/guide/04-phases-and-stages.md` still opens with the identical sentence
[`aws-ai-dlc.md`](methodologies/aws-ai-dlc.md) already maps, *"the AI-DLC lifecycle is organized into
5 phases containing 33 stages,"* so this is an execution-model feature addition, not a phase/stage
structure change, and nothing was added to that file this pass. This pass also checked the
software-factory/dark-lit, agentic-SDLC, ADW, and levels-of-autonomy searches the sweep is scoped to
and found mostly re-treatments or vendor explainers with no primary claim beyond what this page
already covers (getunblocked.com's and truefoundry.com's "software factory buyer's guide" posts
repeating the Osmani/BCG-Platinion framing above; a Cloudflare engineering blog post announcing its
own "Agent Development Lifecycle," read directly and declined as a product-and-vendor-pitch name
rather than a methodology with its own stages — it explicitly keeps the traditional seven SDLC
phases and maps Cloudflare products onto each one, with no distinct pipeline of its own, so it fails
the bar 8090's Software Factory and AWS's AI-DLC set) plus two low-signal YouTube near-misses named
rather than chased further given the bot-detection wall: "Harness Engineering with Claude Code"
(QurioSkill, uploaded 2026-10-11, 22 views at search time) and "How I Get Fable 5 Level Autonomy with
Any Model Using AI Harness Engineering" (Jordan Urbs), both single-channel, uncorroborated claims
with no independent write-up found. One single-author academic methodology proposal was also
considered and declined for a `methodologies/` doc on the same grounds as SDAD on 2026-09-30: Chen &
Cheng, ["A Design Theory for AI-Assisted Software Development Derived from Christopher Alexander's
Theory of Form"](https://arxiv.org/abs/2610.01372) (arXiv, 2026-10-01) names a real methodology
("Misfit-Governed Development") with a genuinely new mechanism — specification fit is checkable only
negatively, through named "misfits," closed by deterministic detectors plus a human-gated circuit —
and explicitly calls itself "a practice of harness engineering," but its only evidence is one
academic case study (rebuilding a four-aggregate Scrum system from 64 problem-frame specs), with no
shipped, adopted tooling behind it. Four genuine finds earned a place instead. The first is the
sharpest kind of counter-evidence this sweep is scoped to find, and the strongest single addition in
months: a large-scale, Microsoft-telemetry-grounded event study finding that AI coding gains shrink
sharply the further they travel down the production chain, extending rather than merely restating
the Faros AI / "Debt Behind the AI Boom" / "2×" mandate entries above with a different mechanism (a
weak-link production bottleneck, not review-capacity substitution) at a scale none of them
individually reaches. The second is the first large-scale empirical study found for this page asking
specifically whether coding agents' own self-reported performance-validation claims hold up under
scrutiny — directly on this page's Verifiability framing, at real-world PR scale. The third is a
position paper from SWE-bench's own creators formally naming "Verifiability" as one of four
checkable human-agent interaction dimensions, independently converging on the exact vocabulary this
repo's own [Verifiability signal](WORKFLOW.md#why-verifiability-is-its-own-signal) uses. The fourth
sharpens this page's harness-engineering cost cluster (Marmelab, HarnessTax) with a broader,
task-general finding: multi-agent designs are rarely worth their cost.
The 2026-10-14 pass found the egress wall still open, same as 2026-10-07/10-12: `yt-dlp` ran real
`ytsearch` queries against all nine of this sweep's scoped topics (software-factory/dark-lit,
agentic-SDLC, AWS AI-DLC, spec-driven-development, context-engineering, verification-bandwidth/
back-pressure, levels-of-autonomy, harness-engineering, ADW) and returned real, dated results, and
a direct `WebFetch` of two arXiv abstract pages (below) succeeded, so both entries added this pass
were read from the papers' own pages rather than cross-checked from search summaries. No YouTube
candidate this pass cleared the bar for a transcript pull, so the per-video bot-detection wall noted
2026-10-07/10-12 was not re-tested. `github.com`'s HTTPS git endpoint was reachable too (same as
every pass since 2026-08-24), so `awslabs/aidlc-workflows` was re-checked directly by cloning `main`
read-only: HEAD moved to `2f01bf4` (2026-10-14), the newest stable release is still `v2.11.0` (noted
2026-10-12) with only preview tags past it (`v2.11.1-preview.20261013.1`), and
`docs/guide/04-phases-and-stages.md` still opens with the identical sentence
[`aws-ai-dlc.md`](methodologies/aws-ai-dlc.md) already maps, *"The AI-DLC lifecycle is organized
into 5 phases containing 33 stages,"* so nothing was added to that file this pass. The nine YouTube
searches returned mostly channels and talks this page already covers (IBM Technology, LangChain,
Google Cloud Tech, IndyDevDan, Zen van Riel) or small/uncorroborated single-upload channels (a
200-view "AI Autonomy Levels Explained" upload, a 26-view "agentic engineer 2" upload) not worth
chasing without independent corroboration. Several web near-misses were considered and declined on
substance: a cluster of "software factory buyer's guide" vendor posts (getunblocked.com,
truefoundry.com, BCG Platinion, HCLTech) repeating the Osmani/BCG-Platinion framing already covered;
Zencoder's "Autonomy is a Dial, Not a Switch" newsletter post and Berkeley RDI's SAE-inspired
three-tier autonomy framing, both blog-level re-framings of Swarmia's five levels (already cited)
with no primary measurement of their own; and a "Meta-Engineering Harnesses for AI-Native Software
Production" paper (arXiv 2605.25665) styled as an "early deployment report" rather than a measured
study, declined for the same single-source-anecdote reason the Mercari GEARS talk was declined
2026-08-31. Two genuine finds earned a place instead, both read directly from arXiv. The first
narrows a question this page's AGENTS.md-efficacy cluster (Gloaguen, Lulla, Khatri) asks from a
different angle — not whether context files help, but what is actually written into them — with
the largest census found yet of the artifact class this repo installs and catalogs. The second is
the first large academic synthesis found for this page's harness-engineering cluster that proposes a
new unifying frame ("code as agent harness") rather than measuring one more axis of cost or
correctness within the frame the cluster's other entries already share.
The 2026-10-16 pass found the egress wall still open, same as every pass since 2026-10-05: a direct
`curl` to `youtube.com`, `arxiv.org`, `martinfowler.com`, and `anthropic.com` all returned `200`, and
`yt-dlp` ran real `ytsearch` queries against all nine of this sweep's scoped topics and returned real,
dated results, but per-video metadata/subtitle fetches hit YouTube's own bot-detection wall again
(`HTTP Error 429` then "Sign in to confirm you're not a bot"), the same wall noted 2026-10-07/10-12/
10-14, so no transcript was read this pass. `github.com`'s HTTPS git endpoint was reachable too (same
as every pass since 2026-08-24), so `awslabs/aidlc-workflows` was re-checked directly by cloning `main`
read-only: HEAD moved to `ba2b050` (2026-10-16), the newest stable release is still `v2.11.0` (noted
2026-10-12) with only preview tags past it (`v2.11.1-preview.20261015.1`), and
`docs/guide/04-phases-and-stages.md` still opens with the identical sentence
[`aws-ai-dlc.md`](methodologies/aws-ai-dlc.md) already maps, *"The AI-DLC lifecycle is organized into
5 phases containing 33 stages,"* so nothing was added to that file this pass. The nine YouTube
searches returned mostly channels this page already covers (IBM Technology, Google Cloud Tech,
Cursor, AWS Events, Thoughtworks) or small/single-upload channels not worth chasing without
independent corroboration. Several web near-misses were considered and declined on substance: an
Agentic AI Foundation "Glass Town" post (2026-10-14, read directly) describing one author's own
software-factory build (five worker roles, a Git-commit audit trail via the Entire CLI) — declined as
a single-author anecdotal experience report with no measured data and no formal stage-gated pipeline,
the same bar SDAD, ASDLC.io, and the Mercari GEARS talk were declined against; a Stanford Law "Built
by Agents, Tested by Agents, Trusted by Whom?" post (read directly), declined as an eight-month-old
(2026-02) position piece reasoning from StrongDM's dark-factory manifesto already covered via the
Osmani/Horthy entries above, with no original data of its own; a Thoughtworks YouTube talk on
"harness engineering… sensors," declined as a re-treatment of Böckeler's framing this page's Fowler
"Maintainability sensors for coding agents" entry already covers; and two backpressure-adjacent blog
posts (Tian Pan's "Backpressure in Agent Pipelines," Lucas Costa's "Backpressure is All You Need")
matching this sweep's "back pressure" search only on the orchestration-throughput sense of the term —
runaway multi-agent loops burning tokens, not the human-review-bandwidth sense this page's
Verifiability framing tracks — the same off-topic word-overlap shape as the "Agentic Pressure" ICLR
paper already declined 2026-09-28. The one addition this pass, read directly from source rather than
cross-checked from search summaries, is a direct sequel to this page's own Faros AI entry: a newer
report in the same longitudinal telemetry program that both extends and complicates the Acceleration
Whiplash figures already cited — see below.
The 2026-10-19 pass found `pip install --user yt-dlp` silently installs against the wrong Python
(the system `python3` resolves to 3.11; pip resolved to a 3.13 user site-packages directory that
`python3 -m yt_dlp` cannot see), so `uvx yt-dlp` was used instead and worked throughout. Real,
dated `ytsearch`/search-URL queries ran against all nine of this sweep's scoped topics
(software-factory/dark-lit, agentic-SDLC, AWS AI-DLC, spec-driven-development, context-engineering,
verification-bandwidth/back-pressure, levels-of-autonomy, harness-engineering, ADW) and returned
real results, almost all channels and talks this page already covers or declines on substance
(IBM Technology, Google Cloud Tech, JetBrains — explainer-format videos re-treating material this
page cites elsewhere) or small/single-upload channels not worth chasing without independent
corroboration; per-video metadata fetches worked for most candidates checked (unlike the bot-detection
wall noted 2026-10-07 through 2026-10-16) but none cleared the bar for a transcript pull. `WebFetch` of
`arxiv.org` abstract pages was reachable this pass and every paper below was read directly rather than
cross-checked from search summaries. `awslabs/aidlc-workflows` was re-checked by cloning `main`
read-only: HEAD moved to `c664791` (2026-10-19), the newest stable release is still `v2.11.0` (noted
2026-10-12) with only preview tags past it (`v2.11.1-preview.20261018.1`), and
`docs/guide/04-phases-and-stages.md` still opens with the identical sentence
[`aws-ai-dlc.md`](methodologies/aws-ai-dlc.md) already maps, so nothing was added to that file this
pass. Three genuine finds earned a place, all sharpening this page's existing harness-engineering
cluster rather than opening a new one: the first direct measurement of how little of a harness's own
LLM-dependent code is covered by tests, complete with a real bug count rather than an argued risk; the
sharpest single security-tradeoff number this cluster has recorded (auto-approve roughly tripling
attack success in a controlled benchmark across six production harnesses, Claude Code among them);
and the first benchmark treating harness construction itself, rather than task success inside a fixed
harness, as the gradable skill, finding even frontier models fail it close to half the time. No
counter-evidence surfaced this pass, no new named methodology cleared the bar 8090's Software Factory
and AWS's AI-DLC set, and nothing in scope pointed at a `CATALOG.md`-worthy tool for the discovery lane.
The 2026-10-21 pass found `yt-dlp`'s search API working without a proxy 403 across all ten of this
sweep's scoped queries (software-factory/dark-lit, agentic-SDLC, AWS AI-DLC, ADW, agentic-engineering,
spec-driven-development, context-engineering, verification-bandwidth/back-pressure, levels-of-autonomy,
harness-engineering) and returned real, dated results, but — the same bot-detection wall noted on every
pass since 2026-10-07 — per-video metadata fetches on the few candidates that looked promising
(AI Engineer conference talks by Jediah Katz/SpaceXAI and Dru Knox/Tessl, a Sonar Summit 2026 talk, a
Google "Harness²" explainer) all failed with "Sign in to confirm you're not a bot," and WebSearch could
not independently corroborate any of the four as dated, substantive, or even confirm the Katz talk
exists under that title — none were added. `WebFetch` of `arxiv.org` succeeded this pass, so both
entries added below were read from source rather than cross-checked from search summaries: one direct
from the arXiv abstract page, the other from the paper's own PDF (`pdftotext` against a local download,
since the raw `WebFetch` returned only the undecoded PDF byte stream). `github.com`'s HTTPS git endpoint
was reachable too (same as every pass since 2026-08-24), so `awslabs/aidlc-workflows` was re-checked
directly by cloning `main` read-only: HEAD moved to `5d06037` (2026-10-21, same-day), the version badge
moved to `v2.11.1` (a patch release, up from the `v2.11.0` noted 2026-10-12), and
`docs/guide/04-phases-and-stages.md` still opens with the identical sentence
[`aws-ai-dlc.md`](methodologies/aws-ai-dlc.md) already maps, *"The AI-DLC lifecycle is organized into
5 phases containing 33 stages,"* so nothing was added to that file this pass. This pass also checked the
software-factory, agentic-SDLC, ADW, and spec-driven-development searches the sweep is scoped to and
found mostly re-treatments or vendor explainers with no primary claim beyond what this page already
covers (a Greg Isenberg "Building a Software Factory" course, Cursor's and Google Antigravity's own
SDLC-automation pitches, a cluster of IBM Technology/JetBrains spec-driven-development explainers,
and further "software factory buyer's guide"/"AI-native digital factory" vendor posts from Publicis
Sapient, Factory.ai, Warp, and BCG Platinion repeating ground already covered). Two genuine finds
earned a place instead, both read directly from source. The first is the sharpest counter-evidence
this sweep has found yet, and a different mechanism than anything already on this page: a Harvard
job-market paper using a 718-firm, 725,938-worker proprietary engineering-analytics dataset finds AI
coding agents raise code output 20-30% but firm-level *output* — issues and epics actually resolved —
does not move at a statistically significant rate, because the productivity gain is absorbed by a
formally modeled code-review bottleneck rather than passed through. The second extends the
harness-engineering cluster along a new axis: a longitudinal source study tracking two harnesses that
started from opposite architectural philosophies and converged on the same five-element design over
time, naming the one dimension where they have not converged — external, runtime-independent
verifiability — as the gap to watch next.
The 2026-10-23 pass found `pip install --user yt-dlp` and `uvx yt-dlp` both worked without the
wrong-Python trap noted 2026-10-19, and ran real `ytsearch6` queries against all eleven of this
sweep's scoped topics (software factories dark/lit, agentic SDLC, AWS AI-DLC, ADLC, ADW, agentic
engineering, spec-driven development, context engineering, harness engineering, verification
bandwidth/back pressure/comprehension debt, levels of autonomy) and returned real, dated results;
per-video subtitle fetches hit the same YouTube bot-detection wall noted on every pass since
2026-10-07 ("Sign in to confirm you're not a bot"), so no transcript was read. `WebFetch` of
`arxiv.org` and of `drops.dagstuhl.de` both succeeded this pass, and the one entry added below was
read from the paper's own PDF text (via `pdftotext`) rather than cross-checked from search
summaries. `github.com`'s HTTPS git endpoint was reachable too, so `awslabs/aidlc-workflows` was
re-checked directly by cloning `main` read-only: HEAD moved to `3289f7b` (2026-10-23, same-day), no
new stable release exists past `v2.11.1` (noted 2026-10-21; only preview tags run ahead of it,
through `v2.11.2-preview.20261022.1`), and `docs/guide/04-phases-and-stages.md` still opens with the
identical sentence [`aws-ai-dlc.md`](methodologies/aws-ai-dlc.md) already maps — so nothing further
changed on that thread beyond the divergence note this pass added citing the one entry below. This
pass also checked the "ADLC" term specifically, since it surfaced repeatedly across the agentic-SDLC
and ADW searches, and found the acronym is contested rather than owned by one framework: Arthur's,
Salesforce's, and HoneyHive's "Agent Development Lifecycle" posts are all vendor methodologies for
building and operating AI agents as products (chatbots, enterprise automation) — the same
out-of-scope category `CLAUDE.md`'s own P0-scope-mismatch reasoning already excludes ("for building
AI products, not for your own dev workflow") — while a GrowwStacks blog post and an "AI LABS"
YouTube video both label a seven-phase AI-coding walkthrough "ADLC" with no named creator and no
attribution to Anthropic or any other framework-owner; none of the four is a named, documented
methodology for AI-assisted *software delivery* clearing the bar 8090's Software Factory and AWS's
AI-DLC set, so none was added. An Overcut webinar literally titled "From SDLC to ADLC" (July 2026)
was also checked and declined — a past vendor webinar with no public recording or stage
documentation found. Two further near-misses were considered and declined on substance: Addy
Osmani's "The 80% Problem in Agentic Coding" (2026-01-28), read directly, is a synthesis of sources
this page already cites individually (Faros AI's Acceleration Whiplash, the DORA/Atlassian/Stack
Overflow survey cluster) plus informal polls that visibly contradict each other in the post's own
text, the same re-treatment call already made against Osmani's "Agent Harness Engineering" essay
2026-09-16; and a secondary write-up's claim of a new CMU/Google paper, "Spec-Driven Development as
Prescribed and as Practiced," could not be confirmed as a real, findable paper distinct from
`SpecMine` (already cited above) under its own title, so nothing was added on that lead rather than
risk citing a paper that may not exist under that name. A fresh talk was also considered and
declined for a different reason: "Is the Agent Harness Dead? — Jediah Katz, SpaceXAI" (AI Engineer,
uploaded 2026-10-19, confirmed real via direct metadata fetch and cross-checked across five
independent write-ups) argues harness work cycles rather than only grows — features that once
patched model weaknesses get absorbed as models improve, freeing the harness for infrastructure,
security, and cost work models don't absorb — but offers no new primary measurement of its own (its
cited UC Berkeley/Arena study is the same one this page's `HarnessTax` entry already cites), no
verbatim quote could be confirmed matching across two independent sources, and this page's
harness-engineering cluster is already large enough that one more argued synthesis without new data
does not clear this sweep's conservative bar; named here rather than silently dropped since the
"harness work is cyclical, not monotonic" framing may be worth a line if an independent measurement
of it turns up. The one addition this pass is the sharpest kind of find this sweep is scoped to
look for: the first large-scale empirical test of spec-driven development's own central vendor
claim, with a null result that complicates both methodology docs this page maps.
The 2026-10-26 pass found both `pip install --user yt-dlp` and `uvx yt-dlp` working without the
wrong-Python trap noted 2026-10-19, and ran real `ytsearch8` queries against all eleven of this
sweep's scoped topics (software factories dark/lit, agentic SDLC, AWS AI-DLC, ADLC, AI developer
workflows, agentic engineering, spec-driven development, context engineering, harness engineering,
verification bandwidth/back pressure/comprehension debt, levels of autonomy) and returned real,
dated results; per-video metadata/subtitle fetches hit the same YouTube bot-detection wall noted on
every pass since 2026-10-07 ("Sign in to confirm you're not a bot" after an HTTP 429) on every id
tried, so no transcript was read. `WebFetch` of `arxiv.org` succeeded for both an abstract page and
a paper's own PDF (read via `pdftotext` against the downloaded binary, the same path used
2026-10-21/10-23), so the one entry added below was read directly from the paper's own text rather
than cross-checked from search summaries. `github.com`'s HTTPS git endpoint was reachable too (same
as every pass since 2026-08-24), so `awslabs/aidlc-workflows` was re-checked directly by cloning
`main` read-only: HEAD moved to `4808155` (2026-10-26, same-day, a settings-recording fix), the
version badge is still `v2.11.1` (noted 2026-10-21) with only preview tags past it
(`v2.11.2-preview.20261026.1`), and `docs/guide/04-phases-and-stages.md` still opens with the
identical sentence [`aws-ai-dlc.md`](methodologies/aws-ai-dlc.md) already maps, *"The AI-DLC
lifecycle is organized into 5 phases containing 33 stages,"* so nothing was added to that file this
pass. The eleven YouTube searches returned mostly channels and talks this page already covers (IBM
Technology, AWS Events, Cursor, Google Cloud Tech, AI Engineer) or vendor/course content with no
primary claim beyond what this page already covers (Greg Isenberg's and Warp's "software factory"
course/walkthrough videos, both already declined in substance on 2026-10-21/10-05; a Sonar Summit
2026 talk and an Overcut "From SDLC to ADLC" webinar restating the agentic-SDLC/ADLC framing already
covered, the latter already checked and declined 2026-10-23; an "AI LABS" ADLC video already
declined 2026-10-23; and Arthur's, Salesforce's, and IBM's "Agent Development Lifecycle" posts, the
same AI-agent-ops-product category already excluded 2026-10-23 and by `CLAUDE.md`'s own
P0-scope-mismatch reasoning). Two web near-misses were checked and declined for want of a
confirmable primary source rather than for weak evidence: a "Dark Software Factory is a Non-Solution
to a Non-Problem" talk surfaced by a YouTube search under a Ray Myers attribution, which no web
search could independently confirm exists under that title or by that author, so nothing was added
rather than risk citing a talk that may not be real; and a secondary aggregator's claim of a
"Catalini/Hui/Wu" economics paper on verification cost (surfaced only inside a blog's summary of
someone else's summary) could not be traced to a real, citable primary source distinct from the Qwen
Verification Horizon paper already cited above — the same search-conflation risk this page declined
on 2026-09-30 for a misattributed "DORA 2026" figure set. No new named methodology cleared the bar
8090's Software Factory and AWS's AI-DLC set, and nothing in scope pointed at a `CATALOG.md`-worthy
tool for the discovery lane. The one addition this pass, read directly from the paper's own PDF
text, is the first *practitioner*-population empirical grounding this page's Comprehension Debt
cluster has had — distinct from both the originating essay and the existing student-cohort study,
see below.
The 2026-10-28 pass found both `pip install --user yt-dlp` and a fresh `ytsearch6`/`ytsearch10` run
working without a proxy 403 across all eleven of this sweep's scoped topics (software factories
dark/lit, agentic SDLC, AWS AI-DLC, ADLC, AI developer workflows, agentic engineering, spec-driven
development, context engineering, harness engineering, verification bandwidth/back pressure/
comprehension debt, levels of autonomy) and returned real, dated results, though a bare
`verification bandwidth AI agents` query returned only off-topic telecom-industry hits on the word
"bandwidth," the same term-overlap risk already named for the "Agentic Pressure" false lead declined
2026-09-28. Per-video metadata/subtitle fetches hit the same YouTube bot-detection wall noted on every
pass since 2026-10-07, so no transcript was read; neither YouTube search surfaced a candidate
substantive enough to chase through it anyway, mostly channels this page already covers (IBM
Technology, AI Engineer, Google Cloud Tech, IndyDevDan, Zen van Riel) or small comprehension-debt
explainer uploads with no new primary claim. `WebFetch` of `arxiv.org` and of `anthropic.com` both
succeeded, so both entries added below were read directly from their own pages rather than
cross-checked from search summaries. `github.com`'s HTTPS git endpoint was reachable too (same as
every pass since 2026-08-24), so `awslabs/aidlc-workflows` was re-checked directly by cloning `main`
read-only: HEAD moved to `ce988e9` (2026-10-28), the newest tags are still preview builds past
`v2.11.1` (`v2.11.2-preview.20261027.2`), and `docs/guide/04-phases-and-stages.md` still opens with
the identical sentence [`aws-ai-dlc.md`](methodologies/aws-ai-dlc.md) already maps, *"The AI-DLC
lifecycle is organized into 5 phases containing 33 stages,"* so nothing was added to that file this
pass. This pass also checked the ADLC and software-factory web searches and found only re-treatments
or vendor/trademark announcements below this page's bar for a new `methodologies/` doc — a "SIGNAL
Method" post-agile framework launch and a "Quantum Agile" trademark filing, both single-vendor
announcements with no documented pipeline of their own, the same call already made against the SDAD
and Chen & Cheng proposals on 2026-09-30/10-12 — and no new lead for the discovery lane. Two genuine
finds earned a place instead, both read directly from source rather than cross-checked. The first is
Anthropic's own internal workforce study, read directly from `anthropic.com`, giving this page's
autonomy-measurement cluster its first org-level (rather than session- or tool-call-level) data point,
with a labor-composition finding sharper than anything this page's autonomy entries have so far only
theorized about. The second isolates a coding agent's verification *toolset* as a single controlled
variable for the first time in this page's harness-engineering cluster, read directly from the arXiv
abstract page.
The 2026-11-02 pass found `pip install --user yt-dlp` working without the wrong-Python trap noted
2026-10-19, and ran real `ytsearch6` queries against all ten of this sweep's scoped topics (software
factories dark/lit, agentic SDLC, AWS AI-DLC, ADW, agentic engineering, spec-driven development,
context engineering, harness engineering, verification bandwidth/back pressure/comprehension debt,
levels of autonomy) and returned real, dated results; per-video metadata fetches hit the same
YouTube bot-detection wall noted on every pass since 2026-10-07 ("Sign in to confirm you're not a
bot" after an HTTP 429), so no transcript was read. `WebFetch` of `arxiv.org` succeeded for both an
abstract page and a paper's own PDF (read via `pdftotext` against the downloaded binary, the same
path used since 2026-10-21), so the one entry added below was read directly from the paper's own
text rather than cross-checked from search summaries. `github.com`'s HTTPS git endpoint was
reachable too (same as every pass since 2026-08-24), so `awslabs/aidlc-workflows` was re-checked
directly by cloning `main` read-only: HEAD moved to `cc22ef5` (2026-11-02, same-day), the newest
stable release is still `v2.11.2` with only preview tags past it (`v2.11.3-preview.20261030.1`), and
`docs/guide/04-phases-and-stages.md` still opens with the identical sentence
[`aws-ai-dlc.md`](methodologies/aws-ai-dlc.md) already maps, *"The AI-DLC lifecycle is organized
into 5 phases containing 33 stages,"* so nothing was added to that file this pass. The ten YouTube
searches returned mostly channels and talks this page already covers (IBM Technology, AWS Events,
Cursor, Google Cloud Tech, AI Engineer, IndyDevDan, Zen van Riel) or vendor/course content with no
primary claim beyond what this page already covers (Greg Isenberg's "Software Factory" course,
already declined in substance 2026-10-21; AI LABS' Factory-AI-droid walkthroughs; a Sonar Summit
2026 "Agentic SDLC" talk restating the framing already covered; a cluster of IBM Technology/Google
Cloud Tech explainer videos on context engineering, spec-driven development, and harness engineering
re-treating material this page cites elsewhere). This pass also checked several web near-misses and
declined all of them: Addy Osmani's "The Orchestration Tax is You" (read directly) names review
capacity as a serial bottleneck on agent throughput — a fresh framing of an idea, but by the
author's own account it is an argued essay drawing on a conference-panel anecdote, the GIL and
Amdahl's Law as analogies, and the author's personal work habits, with no new measurement of its
own, the same re-treatment call already made against his "80% Problem in Agentic Coding" essay
2026-10-23; a Dev Interrupted podcast episode built around the same "orchestrator's tax" framing
(dated 2026-07-31, four months old) was checked and declined for the same reason, plus being a
secondary podcast account rather than a primary source; Berkeley RDI's SAE-inspired three-tier
autonomy framing and a Cloud Security Alliance autonomy-levels taxonomy both resurfaced on this
pass's searches and were both already declined 2026-10-14/2026-09-23 for the same reasons (no new
primary measurement; an AI-governance taxonomy rather than a coding-delivery ladder); and a Uvik
Software vendor benchmark (dated 2026-10-15, found via search) reporting a positive spec-driven-
development result on some ticket types was checked and declined on the same self-reported-vendor-
benchmark grounds already applied to Mastra's Factory Beta and Spotify's Honk numbers, rather than
added as a counterweight to Hill's null result above. No new named methodology cleared the bar
8090's Software Factory and AWS's AI-DLC set, and nothing in scope pointed at a `CATALOG.md`-worthy
tool for the discovery lane. The one addition this pass, read directly from the paper's own PDF
text, narrows this page's spec-driven-development question from "does a spec artifact help" (Hill's
null result, above) to "does the upstream construction of the requirement help" — see below.
The 2026-11-04 pass found the egress wall open (same as every pass since 2026-10-05): a direct
`curl` to `youtube.com`, `arxiv.org`, `martinfowler.com`, and `anthropic.com` all returned `200`,
and `pip install --user yt-dlp` plus real `ytsearch8` queries ran against all ten of this sweep's
scoped topics (software factories dark/lit, agentic SDLC, AWS AI-DLC, ADLC, AI developer workflows,
agentic engineering, spec-driven development, context engineering, verification bandwidth/back
pressure/comprehension debt, levels of autonomy) and returned real, dated results; a "verification
bandwidth" query alone returned off-topic hits until narrowed to "review bottleneck," the same
term-overlap risk named for the "Agentic Pressure" false lead declined 2026-09-28. The ten searches
returned only channels/talks this page already covers or declines in substance (IBM Technology,
AWS Events, Google Cloud Tech, Cole Medin's dark-factory demo, Dan Shapiro's five-level ladder via
a Nate B Jones explainer already covered through Zakariasson/Shapiro citations, "Is the Agent
Harness Dead?" already declined 2026-10-23) or small/uncorroborated single-upload channels. Several
web near-misses were checked and declined. Margaret-Anne Storey's ["From Technical Debt to Cognitive
and Intent Debt"](https://arxiv.org/abs/2603.22106) (arXiv:2603.22106, cs.SE, single-author, read
directly) names a real, useful distinction this page's Comprehension Debt cluster doesn't yet draw
(cognitive debt in people vs. intent debt in externalized rationale) — but it is, by its own
abstract, a conceptual model that "discusses" implications with no data, experiment, or case study
behind it, the same single-author-argued-position shape already declined for Monperrus
(2026-09-21) and Wheeler (2026-09-25); declined on that precedent rather than added. A LinearB 2026
Software Engineering Benchmarks Report claim (AI-generated PRs wait 4.6–5.3x longer for a reviewer
to pick them up, merge/acceptance rate 32.7% vs. 84.4%) looked like a genuine addition to this
page's review-bottleneck cluster (Faros AI, the Harvard/Jellyfish paper below) until read directly:
LinearB's own report page states the multiplier two different ways (4.6x in one place, 5.3x in the
chart caption) with no reconciliation and discloses no methodology for what counts as "AI-generated"
— declined for unreliability rather than for topic, distinct from Faros AI's entries below, which
disclose their method. A YouTube hit for "Dan Adler, Sourcegraph — AI Coding Agents Are Breaking Big
Codebases" (AI Engineer, 2026-10-04) could not be independently corroborated under that exact title
by a web search — Sourcegraph's own channels and Adler's own writing describe adjacent but
differently-titled material — so nothing was added rather than risk citing a talk that may not
exist under that title, the same caution already applied to a Ray Myers talk declined 2026-10-26.
A search summary citing a 49%-review-time-increase "Harvard paper by Fiona Chen and James Stratton"
turned out to be fresh press coverage (dated around 2026-10-11/12) of the same paper this page
already cites in full below — "Artificial Intelligence in the Firm: Bottlenecks in Software
Production" — confirmed by matching the 718-firm/725,938-worker/49% figures exactly; nothing new
there. No new named methodology cleared the bar 8090's Software Factory and AWS's AI-DLC set, and
nothing in scope pointed at a `CATALOG.md`-worthy tool for the discovery lane. This pass's one real
finding was outside LEARNING.md's own resource list: `github.com`'s HTTPS git endpoint was reachable
too, so `awslabs/aidlc-workflows` was re-checked by cloning `main` read-only and diffing against the
`v2.11.2` tag noted 2026-11-02. A new stable release, `v2.11.3` (2026-11-04, same-day), removes the
"Start New Ideation Cycle" option from the Operation phase's closing gate — and AWS's own
`CHANGELOG.md` discloses that option "carried out" nothing when picked, i.e. the Stage 4.7 → Ideation
1.1 loop-back this page's [`aws-ai-dlc.md`](methodologies/aws-ai-dlc.md) has described since
2026-09-02 was dead UI, not a real mechanism. Corrected there with a new dated update rather than
edited in place, per this page's own append-only convention for corrections; the 5-phase/33-stage
structure itself is unchanged.
The 2026-11-09 pass found the egress wall fully open: a direct `curl` to `youtube.com`, `arxiv.org`,
`martinfowler.com`, and `anthropic.com` all returned `200`, `uvx yt-dlp` ran real `ytsearch6` queries
against nine of this sweep's scoped topics (software factories dark/lit, agentic SDLC, AI developer
workflows/agentic engineering, spec-driven development, harness engineering, ADLC, context
engineering, comprehension debt, verification bandwidth), and `WebFetch` of `arxiv.org` succeeded for
both entries added below, read from their own PDF text (`pdftotext`) rather than cross-checked from
search summaries. The nine searches returned almost entirely channels and talks this page already
covers or has already declined in substance (IBM Technology, Google Cloud Tech, Cole Medin, Owain
Lewis, "Is the Agent Harness Dead?" already declined 2026-10-23) or vendor/course content with no
primary claim (Greg Isenberg's "Software Factory" course; a Sonar Summit 2026 "Agentic SDLC" talk; a
ThinkAi.Social "Lit vs. Dark Factories" upload at 4 views, not worth chasing without independent
corroboration). A "verification bandwidth" query returned only telecom-industry hits on the bare word
"bandwidth," the same term-overlap risk already named for the "Agentic Pressure" false lead declined
2026-09-28. `github.com`'s HTTPS git endpoint was reachable too (same as every pass since 2026-08-24),
so `awslabs/aidlc-workflows` was re-checked directly by cloning `main` read-only: HEAD moved to
`01b80253` (2026-11-09, same-day), a new stable release `v2.11.3` (2026-11-04, up from `v2.11.2`
noted 2026-11-02) ships a native-binary security fix (CVE-2026-111497 in Bun's bundled Brotli
decoder) and a long list of UX/compatibility fixes, but `docs/guide/04-phases-and-stages.md` still
opens with the identical sentence [`aws-ai-dlc.md`](methodologies/aws-ai-dlc.md) already maps, "The
AI-DLC lifecycle is organized into 5 phases containing 33 stages," so nothing was added on that
thread this pass. Several web near-misses were checked and declined. Addy Osmani's "The Factory
Model: How Coding Agents Changed Software Engineering" (addyosmani.com, dated 2026-02-25, read
directly) was found via search but declined as mostly a synthesis of Osmani's own prior posts
already cited above (agentic engineering, context windows, guardrails) plus adoption-growth figures
it attributes to a linked third-party chart rather than its own measurement — the same re-treatment
call already made against his "80% Problem" and "Orchestration Tax" essays. Ona's (formerly Gitpod)
"Software Factory: What We Learned" post (read directly, 2026-04-30) — a 10-day experiment building
a note-taking app with reportedly 375 PRs merged and 87% of merged work done without human
involvement — was checked and declined on the same self-reported-vendor-numbers grounds already
applied to Spotify's Honk and Mastra's Factory Beta figures: no baseline, no defined denominator for
"without human involvement," and the post ends with its own product call-to-action. Two further
harness-engineering preprints surfaced by search were considered and declined for thinness relative
to how saturated this page's cluster already is: Mohsen Arjmandi's single-author "Harness or Model?"
(arXiv 2609.11987) reports a stratified native-vs-neutral-harness split (trailing on repository
tasks, leading on contest tasks) that the paper's own text flags as chosen after seeing the data and
needing a designed replication, with 58 of 800 runs missing the usage records its own cost claim
rests on; and the 11-author "Agentic Harness Engineering" (arXiv 2604.25850, 2026-04) proposes a
closed-loop system for automatically tuning a harness and reports gains only against its own
self-built baselines, the same self-reported-improvement shape already applied skeptically to
vendor throughput claims elsewhere on this page. No new named methodology cleared the bar 8090's
Software Factory and AWS's AI-DLC set, and nothing in scope pointed at a `CATALOG.md`-worthy tool for
the discovery lane. Two genuine finds earned a place instead, both read directly from source. The
first generalizes the Anthropic April-2026 postmortem above from one documented incident into a
35-release measured pattern: harness churn that consumes nearly double the tokens for no significant
resolve-rate gain. The second is a direct complication of this page's own context-rot cluster
(Raju/Zhu/Xue), showing the "more context, worse outcomes" finding is conditional on how the harness
manages that context under pressure rather than a fixed property of context volume — disclosed
honestly as a thin, unaffiliated single-author source, the weakest evidentiary base of any entry in
either cluster, but engaging directly enough with existing findings to be worth a line.
The 2026-11-11 pass found the egress wall open throughout: a direct `curl`/`WebFetch` to
`youtube.com`, `arxiv.org`, `martinfowler.com`, and `anthropic.com` all returned `200`, `uvx yt-dlp`
ran real `ytsearch6` queries against seven of this sweep's scoped topics (software factories
dark/lit, agentic SDLC, AWS AI-DLC, spec-driven development, harness engineering, context
engineering, levels of autonomy), and a dedicated "verification bandwidth / comprehension debt"
query returned only unrelated hits (a Korean web-drama title matching the bare word "bandwidth" —
the same term-overlap risk already named for "Agentic Pressure" on 2026-09-28); no YouTube result
cleared the bar for a transcript pull. `github.com`'s HTTPS git endpoint was reachable too (same as
every pass since 2026-08-24), so `awslabs/aidlc-workflows` was re-checked directly by cloning `main`
read-only: HEAD moved to `1ae04544` (2026-11-11), the newest tag is still a preview build
(`v2.11.4-preview.20261110.1`, no stable release past `v2.11.3` noted 2026-11-09), and the 19 commits
since the last pass are all harness-integration bug fixes (Kiro, Codex, Copilot CLI
approval/write-detection edge cases) with no phase/stage structure change, so nothing was added to
[`aws-ai-dlc.md`](methodologies/aws-ai-dlc.md) this pass. Several web near-misses were checked and
declined. A search on this sweep's "spec-driven development counter-evidence" angle surfaced Brenn
Hill's "Specification Artifacts..." paper again, which first read as a new find — it is not: that
paper has been on this page since the 2026-10-21 pass, so no duplicate was added once the existing
entry below was found. Uvik Software's "Spec-Driven Development Benchmark" (read directly, dated
2026-10-15, updated 2026-11-02) — a 50-ticket, five-arm comparison (GitHub Spec Kit, Kiro, BMAD
Method, OpenSpec, and a no-spec control, all on `claude-sonnet-5`) across five private client
repositories — was checked and declined on the same self-reported-vendor-numbers grounds already
applied to Spotify's Honk, Mastra's Factory Beta, and Ona's figures: Uvik sells the exact AI-
engineering services it is benchmarking, and by the page's own disclosed ±10-percentage-point noise
band, the spread across its four spec arms (80-84% merge rate) and even its control-vs-best-arm gap
(72% vs. 84%) sit inside or barely outside that band — a more honestly-disclosed vendor study than
most this page has declined, but still not independent evidence. A cluster of AWS AI-DLC YouTube
talks (an AWS re:Invent 2025 session, an AWS Humans In The Loop Podcast episode, an AWS Singapore
Summit 2026 talk) and several harness-engineering/spec-driven-development uploads (Leon van Zyl,
Nick Saraev, "Is the Agent Harness Dead?" already declined 2026-10-23, a DeepLearning.AI/JetBrains
full course) were surfaced but add no claim beyond what this page's AWS AI-DLC repo-tracking and
existing clusters already cover — vendor or course re-treatments, not primary findings. One genuine
find earned a place: a fresh preprint measuring something this page's Verifiability framing has not
yet seen measured directly — that a coding agent's own task-success rate and whether it caused
unintended harm en route are different numbers, and the gap between them is large.
The 2026-11-16 pass found the egress wall open throughout: a direct `curl` to `youtube.com`,
`arxiv.org`, `martinfowler.com`, `anthropic.com`, and `addyosmani.com` all returned a reachable
response (`200`, or a `301` redirect to the canonical host), and `yt-dlp` ran real `ytsearch6`
queries against all nine of this sweep's scoped topics (AI-DLC, software factories dark/lit,
agentic SDLC, spec-driven development, context engineering, verification bandwidth/back pressure,
levels of autonomy, harness engineering, AI developer workflows) and returned real, dated results;
`WebFetch` of arXiv and university publication pages succeeded directly (below). Per-video YouTube
metadata and subtitle fetches hit the same bot-detection wall noted 2026-10-07/10-12/10-14 ("Sign in
to confirm you're not a bot") independent of the egress proxy, so no transcript was read even where
a candidate looked promising — an AWS Q2 2026 retail-meetup customer talk ("9 Months to 1 Week with
AWS AI-DLC") could not be corroborated past its title for that reason and is named rather than
added. The nine searches otherwise returned mostly channels this page already covers (IBM
Technology, Google Cloud Tech, AWS Events, IndyDevDan, Zen van Riel) or a repeat AWS AI-DLC YouTube
cluster (an AWS re:Invent 2025 session, an AWS Humans In The Loop Podcast episode, an AWS Singapore
Summit 2026 talk) and a Spring I/O 26 / AI Native DevCon spec-driven-development talk cluster
(Simon Martinelli) adding no claim beyond this page's existing AWS AI-DLC repo-tracking and
spec-driven-development entries — the AWS cluster specifically re-surfacing the same three talks
already declined 2026-11-11. `github.com`'s HTTPS git endpoint was reachable too (same as every
pass since 2026-08-24), so `awslabs/aidlc-workflows` was re-checked directly by cloning `main`
read-only: HEAD moved to `8efe179` (2026-11-16), the newest tag is still a preview build
(`v2.11.5-preview.20261115.1`, no stable release past `v2.11.3`/`v2.11.4` noted in prior passes),
and `docs/guide/04-phases-and-stages.md` still opens with the identical sentence
[`aws-ai-dlc.md`](methodologies/aws-ai-dlc.md) already maps, *"The AI-DLC lifecycle is organized
into 5 phases containing 33 stages,"* — the commits since the last pass are harness-integration and
workflow-state bug fixes (Kiro project upgrades, team-mode claim handling, pin/doctor checks) with
no phase/stage structure change, so nothing was added to that file this pass.

This pass also checked several web near-misses and declined all of them. Berkeley RDI's
SAE-inspired three-tier autonomy framing ("Towards Autonomous Software Development," Wang, Song, et
al., rdi.berkeley.edu) resurfaced again on this pass's searches and was already declined
2026-10-14/2026-10-23 for the same reason — a blog-level re-framing of Swarmia's five levels with no
new primary measurement. [Hassan, Li, Lin, Adams, Chen, Kashiwa, Qiu, "Agentic Software
Engineering: Foundational Pillars and a Research Roadmap"](https://arxiv.org/abs/2509.06216)
(arXiv, v1 2025-09-07, rev. v4 2026-11-02) — read directly, from the same Ahmed E. Hassan already
cited twice on this page for measured harness-engineering work — was checked and declined: it is a
conceptual vision paper proposing two new workbenches (an "Agent Command Environment" for human
orchestration, an "Agent Execution Environment" for agent task execution) plus a research roadmap,
explicitly framed by its own authors as a conceptual scaffold for community discussion rather than
a definitive solution, with no measured study and no shipped tooling behind it, and no numbered
autonomy-level scheme in its own abstract despite several secondary summaries describing one — so
it is declined on the same no-measurement grounds as the Berkeley RDI framing rather than added as
a counterpart. [Anderson, "The AI Codebase Maturity Model: From Assisted Coding to Fully Autonomous
Systems"](https://arxiv.org/abs/2604.09388) (arXiv, 2026-04, rev. 2026-04-27) surfaced on a "levels
of autonomy" search and was checked directly — it is the ACMM `CLAUDE.md` already names as
vocabulary this repo deliberately avoids, already catalogued and evaluated in this repo, and a
single-author anecdotal case study of one project rather than new ground, so it is out of this
lane's scope rather than a new find. An Oregon State/ICER 2025 controlled study of GitHub Copilot in
brownfield programming tasks (Shihab, Hundhausen, Tariq, Haque, Qiao, Mulanda; arXiv 2506.10051) was
checked and declined: secondary sources disagree on its own details (the paper's own reported
10-undergraduate sample and 34.9% speedup vs. an "18 graduate students"/"nearly 50%" figure in one
blog summary), and its qualitative finding — faster task completion with no comprehension gain —
sits squarely inside ground this page's Comprehension Debt cluster (the EASE 2026 Karlstad diary
study, the Shen & Tamkin Anthropic RCT above) already covers with cleaner sourcing, so it is
declined as a thinner, conflictingly-reported duplicate rather than added as a third data point. A
cluster of software-factory vendor case studies (Augment's self-reported 17,200-merged-PR
median-time metric, a two-week "Memo" public experiment, a Forrester blog post, a Wavect "the
factory returns" essay) were checked and declined on the same self-reported-vendor-numbers and
re-treatment grounds already applied throughout this page. One genuine find earned a place: a
large-scale OSS commit-mining study sharpening the review-burden mechanism the "2×" mandate study
above measures inside one company, this time across public open-source projects — see below.
The 2026-11-18 pass found the egress wall fully open: a direct `curl` to `youtube.com`, `arxiv.org`,
`martinfowler.com`, and `anthropic.com` all returned `200`, and `uvx yt-dlp` ran real `ytsearch6`
queries against all eleven of this sweep's scoped topics (software factories dark/lit, agentic SDLC,
AWS AI-DLC, ADLC, AI developer workflows, agentic engineering, spec-driven development, context
engineering, harness engineering, verification bandwidth/back pressure/comprehension debt, levels of
autonomy) and returned real, dated results; none cleared the bar for a transcript pull, so the
per-video bot-detection wall noted on every pass since 2026-10-07 was not re-tested. The eleven
searches returned almost entirely channels and talks this page already covers or has already
declined in substance (IBM Technology, Google Cloud Tech, AWS Events, Cursor, IndyDevDan, Cole Medin,
Owain Lewis) or vendor/course content with no primary claim (Greg Isenberg's "Software Factory"
course; a ThinkAi.Social "Lit vs. Dark Factories" upload, still in single-digit views). `github.com`'s
HTTPS git endpoint was reachable too (same as every pass since 2026-08-24), so `awslabs/aidlc-workflows`
was re-checked directly by cloning `main` read-only: HEAD moved to `e67406f` (2026-11-18, same-day), a
new stable release `v2.11.4` (2026-11-13, up from `v2.11.3` noted 2026-11-09) splits the Kiro harness
into `kiro` (Kiro IDE + Kiro CLI v3) and `kiro-v2` (Kiro CLI on its V2 engine) and adds team-mode and
install/lifecycle fixes, but `docs/guide/04-phases-and-stages.md` still opens with the identical
sentence [`aws-ai-dlc.md`](methodologies/aws-ai-dlc.md) already maps, *"The AI-DLC lifecycle is
organized into 5 phases containing 33 stages,"* so nothing was added to that file this pass. Several
web near-misses were checked and declined. Dex Horthy's "Harness Engineering is not Enough: Why
Software Factories Fail" (AI Engineer, 2026-06-30, confirmed via a session-page transcript) argues no
amount of harness work fixes a model-capability problem — but it is an argued talk with no new primary
measurement from an author this page already cites extensively (the HumanLayer entry added
2026-08-12), the same re-treatment call already made against his other material. `FDE-Gym: The Last
Mile of AI Delivery` (arXiv 2610.22350, read directly) — 95 end-to-end customer-delivery tasks across
18 sectors, best model configuration scoring a mean 0.56 — was checked and declined on scope: it
benchmarks forward-deployed-engineer-style requirements discovery and stakeholder negotiation for
deploying AI agent products to customers, the same AI-agent-ops-for-building-AI-products category
`CLAUDE.md`'s own P0-scope-mismatch reasoning already excludes, not a claim about this repo's own dev
workflow. `Co-Design Bench` (arXiv, 2026-10-26; top model meeting ~70% of acceptance criteria per task
but fully completing only ~26% of 273 real-user tasks) was checked and declined for an unreliable
secondary record rather than for topic — the model name, the shared harness, and even the author
affiliation are reported differently across the write-ups found, and this pass could not reach a
primary account to settle them, the same caution already applied to a disputed "DORA 2026" figure set
declined 2026-09-30. Imbue's "A case study in testing with 100+ Claude agents in parallel" (`mngr`,
read directly) resurfaced on this pass's searches but is the vendor's own tool demonstration with no
control group, dated April 2026 rather than new, the same self-reported-vendor-numbers grounds already
applied throughout this page. One genuine find earned a place: the first randomized controlled trial
found for this page's Comprehension Debt cluster, rather than an argued essay or an observational/
diary study, read directly from the arXiv HTML and cross-checked against a Lund University
research-portal record for its November 2026 journal publication date — see below.
The 2026-11-20 pass found the egress wall fully open: a direct `curl` to `youtube.com`, `arxiv.org`,
`martinfowler.com`, and `anthropic.com` all returned `200`, and `uvx yt-dlp` ran real `ytsearch6`
queries against all eleven of this sweep's scoped topics (software factories dark/lit, agentic SDLC,
AWS AI-DLC, ADLC, AI developer workflows, agentic engineering, spec-driven development, context
engineering, harness engineering, verification bandwidth/back pressure/comprehension debt, levels of
autonomy) and returned real, dated results; the "verification bandwidth / back pressure /
comprehension debt" query again returned pure noise (titles matching only the bare word
"bandwidth"), the same term-overlap problem noted on every prior pass. The eleven searches returned
only channels/talks this page already covers or has already declined in substance (IBM Technology,
AWS Events, Cole Medin, IndyDevDan, Zen van Riel, Owain Lewis, AI LABS, Sonar Summit) plus one vendor
case study — GitHub's own "17 agents, one SDLC" customer piece — declined on the same self-reported,
no-control grounds applied throughout this page. `github.com`'s HTTPS git endpoint was reachable too
(same as every pass since 2026-08-24), so `awslabs/aidlc-workflows` was re-checked directly by cloning
`main` read-only: HEAD moved to `56547da3` (2026-11-20, same-day), no new stable release exists past
`v2.11.4` noted 2026-11-18 (only preview tags run ahead of it, through
`v2.11.5-preview.20261119.1`), and `docs/guide/04-phases-and-stages.md` still opens with the identical
sentence [`aws-ai-dlc.md`](methodologies/aws-ai-dlc.md) already maps, *"The AI-DLC lifecycle is
organized into 5 phases containing 33 stages,"* so nothing was added to that file this pass. Several
web near-misses were checked and declined, none close calls: Koch's "Agentic Agile-V" / "Agile V"
(arXiv 2605.20456 / 2602.20684) are single-author process-framework proposals with no measured study
and no shipped tooling, the same bar SDAD and Chen & Cheng were declined against; the "Beyond Code
Generation" survey (arXiv 2609.04681) is a synthesis with no new primary measurement, matching the
Northeastern survey already declined 2026-09-16; Uvik's spec-driven-development benchmark resurfaced
and was declined again on the same self-reported-vendor-numbers grounds as 2026-11-11/11-16. One
near-duplicate was checked and confirmed already covered rather than re-added: Xu, Medappa, Tunç,
Vroegindeweij & Fransoo (Tilburg University), "AI-Assisted Programming May Decrease the Productivity
of Experienced Developers by Increasing Maintenance Burden" (arXiv 2510.10165), surfaced again on
this pass's review-bottleneck search but has been on this page since an earlier pass (see the Tilburg
entry below) — no duplicate added. No new named methodology cleared the bar 8090's Software Factory
and AWS's AI-DLC set, no counter-evidence or measured result distinct from what this page already
carries turned up, and nothing in scope pointed at a `CATALOG.md`-worthy tool for the discovery lane.
This is an empty pass — no entry added.
The 2026-11-23 pass found the egress wall fully open: a direct `curl` to `youtube.com`, `arxiv.org`,
`martinfowler.com`, and `anthropic.com` all returned `200`, and `uvx yt-dlp` ran real `ytsearch6`
queries against all ten of this sweep's scoped topics (software factories dark/lit, agentic SDLC,
AWS AI-DLC, ADW, agentic engineering, spec-driven development, context engineering, verification
bandwidth/back pressure/comprehension debt, levels of autonomy, harness engineering) and returned
real, dated results; none cleared the bar for a transcript pull. The ten searches returned almost
entirely channels and talks this page already covers or has already declined in substance (IBM
Technology, AWS Events, Johnny Chivers, Zen van Riel, IndyDevDan, Cole Medin, Owain Lewis, Matt
Pocock/David Ondrej, Nick Saraev, Leon van Zyl, "Is the Agent Harness Dead?" already declined
2026-10-23, DeepLearningAI/JetBrains' full course, Simon Martinelli's spec-driven-development talk
cluster already declined 2026-11-16) or single-digit/low-view uploads not worth chasing (a
personal-workflow "AI-DLC explained: one person, 29 stages" upload describing the author's own
process rather than AWS's published structure; a 24-view "AI Agent Autonomy: The 4-Level Framework
for Project Managers" upload). `github.com`'s HTTPS git endpoint was reachable too (same as every
pass since 2026-08-24), so `awslabs/aidlc-workflows` was re-checked directly by cloning `main`
read-only: HEAD moved to `8f5e1c9` (2026-11-23, same-day), no new stable release exists past
`v2.11.4` noted 2026-11-18 (only preview tags run ahead of it, through `v2.11.5-preview.20261122.1`),
and the ~24 commits since the last pass are all harness-integration and gate-flow bug fixes (plan
handling, Kiro helpers, gate-ordering edge cases) with no phase/stage structure change — the opening
sentence of `docs/guide/04-phases-and-stages.md` is unchanged — so nothing was added to
[`aws-ai-dlc.md`](methodologies/aws-ai-dlc.md) this pass.

This pass also checked several web near-misses and declined all of them. [Xu & Chen, "Cross-Provider
Review as a Runtime Contract for Coding Agents: A Controlled Pilot and Fault-Injection
Study"](https://arxiv.org/abs/2610.10961) (arXiv, 2026-10-07, read directly in full) is squarely on
this page's verification-bandwidth/harness-engineering scope — a protocol for having a second coding
agent from a different provider review a completed turn — but was declined rather than added: it
studies the authors' own unreleased, proprietary runtime (OpenTerminalAgent), one author discloses a
direct financial interest in its adoption, the pilot is 20 agent-authored (not user-sampled) turns
with a 95% CI of 19.1–63.9% on its one headline number, and most of the paper is a first-person
account of the authors finding and fixing three measurement bugs in their own tooling — the paper's
own text repeatedly disclaims generality ("not a claim... from 20 turns," "No gate result is
reported"). A companion paper cited in its related work, read directly instead, clears the bar: see
below. [Song, "When Does a Second Model Help? Cross-Model Review in LLM
Verification"](https://arxiv.org/abs/2610.01471) (arXiv, v1 2026-10-01, v2 2026-10-06) was also
checked directly — a single-author, unaffiliated preprint building on the same author's "earlier
preprints," with data "available from the author on request" rather than published, and its own
headline comparison explicitly confounded ("model difference and reviewer capability are not
separated") — too thin to stand alone, but one of its findings (partial, not full, overlap in which
errors cross-model versus same-model review catches) is folded into the entry below as a hedge on an
otherwise-clean result. A GitHub customer case study ("17 agents, one SDLC," the Levi Strauss piece
already surfaced and declined 2026-11-20) resurfaced on this pass's searches; no duplicate was added.
No new named methodology cleared the bar 8090's Software Factory and AWS's AI-DLC set, and nothing in
scope pointed at a `CATALOG.md`-worthy tool for the discovery lane. One genuine find earned a place:
a controlled study measuring something this page's harness-engineering cluster has so far only
gestured at in passing (the OpenAI Codex-plugin-for-Claude-Code tool, cited in passing by Xu & Chen
above) — that cross-model code review is not symmetric, and the direction that doesn't work actively
hurts rather than merely failing to help.
The 2026-11-25 pass found the egress wall fully open: a direct `curl` to `youtube.com` (301,
www-redirect), `arxiv.org`, and `martinfowler.com` (both `200`) all resolved, and `uvx yt-dlp` ran
real `ytsearch6` queries against all ten of this sweep's scoped topics (software factories
dark/lit, agentic SDLC, AWS AI-DLC, AI developer workflows, agentic engineering, spec-driven
development, context engineering, verification bandwidth/back pressure/comprehension debt, levels
of autonomy, harness engineering) and returned real, dated results; per-video metadata fetches hit
the same YouTube bot-detection wall noted on every pass since 2026-10-07 ("Sign in to confirm
you're not a bot" after an HTTP 429), so no transcript was read. The ten searches returned almost
entirely channels and talks this page already covers or has already declined in substance (IBM
Technology, AWS Events, Johnny Chivers, IndyDevDan, Matt Pocock/David Ondrej, Nick Saraev, Caleb
Writes Code, "Is the Agent Harness Dead?" already declined 2026-10-23) plus one unconfirmable
candidate: a YouTube listing titled "Build the Workshop Before the Software Factory — Armin
Ronacher, Earendil" (AI Engineer channel) could not be corroborated under that exact title by
independent web search — the closest confirmed match is a secondary (Japanese-language) write-up
of a differently-titled Ronacher/Earendil talk, "The Software Atelier," arguing the same
"improve the workshop before the factory" thesis this page's Osmani Light/Dark-factory entry
already covers, with no primary measurement of its own — declined on substance (argued synthesis,
not new data) and on an unconfirmed title either way. `github.com`'s HTTPS git endpoint was
reachable too (same as every pass since 2026-08-24), so `awslabs/aidlc-workflows` was re-checked
directly by cloning `main` read-only: HEAD moved to `bff87ae` (2026-11-25), a new stable release
`v2.11.5` has landed (up from `v2.11.4` noted 2026-11-18), and the commits since the last pass are
all harness-integration bug fixes (submodule-move handling, Kiro CLI v2 engine, checkout-scoped
traceability/review/test-command fixes) with no phase/stage structure change — the opening sentence
of `docs/guide/04-phases-and-stages.md`, "organized into 5 phases containing 33 stages," is
unchanged — so nothing was added to [`aws-ai-dlc.md`](methodologies/aws-ai-dlc.md) this pass. This
pass also checked several web near-misses and declined all of them: Hailin Zhong & Shengxin Zhu's
"AI Harness Engineering" (arXiv 2605.13357, 2026-05-13, read directly) proposes a four-level
harness-exposure ladder and a trace-based evidence protocol, validated on a single controlled task —
the same argued-framework-with-thin-validation shape this page's harness-engineering cluster has
already declined twice (2026-11-09's Arjmandi and "Agentic Harness Engineering" entries); Uvik
Software's spec-driven-development benchmark resurfaced on this pass's searches under a different
summarized figure set than the one already declined 2026-11-11 — no duplicate was added, since it
is the same study; and a GitHub customer case study ("17 agents, one SDLC," the Levi Strauss piece
already declined 2026-11-20/11-23) resurfaced again — still no public detail beyond the session
title, so no duplicate was added. No new named methodology cleared the bar 8090's Software Factory
and AWS's AI-DLC set, and nothing in scope pointed at a `CATALOG.md`-worthy tool for the discovery
lane (the one tool named in passing, `sodiumsun/agenttrail`, is already catalogued). Two genuine
finds earned a place, both read directly from their own arXiv pages and both sharpening this page's
existing delegation/supervision and Verifiability clusters rather than opening new ones: a
203-developer survey finding that careful code review does not transfer to careful action approval,
paired with a small pilot measuring a concrete mechanism (bounded/inspectable/protected file labels)
that moves exactly the needle the survey's respondents asked for; and the first entry on this page
to put hard numbers on how much of a *real* multi-agent coding session's claimed work has no
verification evidence behind it at all.

---

## Foundations — how LLMs & neural nets actually work

### [Andrej Karpathy](https://www.youtube.com/@AndrejKarpathy)
Ex-OpenAI founding member and former Tesla AI director. Teaches LLMs and neural
nets from first principles in code (the *Neural Networks: Zero to Hero* series) —
the gold standard for understanding what's actually happening under the hood.
- [The spelled-out intro to neural networks and backpropagation: building micrograd](https://www.youtube.com/watch?v=VMj-3S1tku0)
- [Let's build GPT: from scratch, in code, spelled out](https://www.youtube.com/watch?v=kCc8FmEb1nY)
- [[1hr Talk] Intro to Large Language Models](https://www.youtube.com/watch?v=zjkBMFhNj_g)
- [Deep Dive into LLMs like ChatGPT (3h31m)](https://www.youtube.com/watch?v=7xTGNNLPyMI)

### [3Blue1Brown](https://www.youtube.com/@3blue1brown)
Grant Sanderson's visual-math channel. The *Deep Learning* series gives the
clearest visual intuition available for neural nets, transformers, and attention.
- [But what is a neural network? | Deep Learning Chapter 1](https://www.youtube.com/watch?v=aircAruvnKk)
- [But what is a GPT? Visual intro to transformers | Chapter 5](https://www.youtube.com/watch?v=wjZofJX0v4M)
- [Attention in transformers, visually explained | Chapter 6](https://www.youtube.com/watch?v=eMlx5fFNoYc)

### [Yannic Kilcher](https://www.youtube.com/@YannicKilcher)
ETH Zurich ML PhD. Deep, critical, full read-throughs of cutting-edge ML/LLM
research papers plus ML news — the go-to for the actual papers behind the hype.

### [Two Minute Papers](https://www.youtube.com/@TwoMinutePapers)
Dr. Károly Zsolnai-Fehér's short, enthusiastic summaries of new AI/ML/graphics
research — stay aware of the frontier without reading every paper.

---

## Technique — AI-assisted coding & agentic dev

### [Matt Pocock](https://www.youtube.com/@mattpocockuk)
Full-time TypeScript educator (Total TypeScript) now focused on real-engineering
AI-assisted coding via AI Hero — Claude Code workflows, skills, and agentic dev
for professional engineers ("we don't do vibe coding").
- [Claude Code: Master Multi-Phase AI Coding Plans](https://www.youtube.com/watch?v=_gNgJiICLzs)
- [TypeScript Crash Course with Matt Pocock](https://www.youtube.com/watch?v=p6dO9u0M7MQ)

### [Anthropic](https://www.youtube.com/@anthropic-ai)
Official Anthropic channel — Claude product launches, Claude Code, agent-building
best practices, and the *Code with Claude* event sessions.
- [Claude Code best practices | Code w/ Claude](https://www.youtube.com/watch?v=gv0WHhKelSE)

### [Cole Medin](https://www.youtube.com/@ColeMedin)
Weekly hands-on tutorials on building AI agents and using AI coding assistants
that scale to production — Plan-Implement-Validate methodology, context
engineering, and the open-source Archon project.

### [Fireship](https://www.youtube.com/@Fireship)
Jeff Delaney's high-energy, fast-paced dev channel ("X in 100 Seconds" + same-day
breakdowns of new AI models/tools). Great for quick, opinionated orientation on
new AI tech.

### [IndyDevDan](https://www.youtube.com/@indydevdan)
Weekly agentic-engineering builds with a consistent thesis — *"agents plus code
beats agents alone"*: composable AI Developer Workflows with deterministic gate
checks between agent steps and validated JSON handoffs, rather than piling
everything into skills.
- [My Super Simple Software Factory (For Agentic Engineers)](https://www.youtube.com/watch?v=haUfb1ievTE)

### [Owain Lewis](https://www.youtube.com/@owainlewis)
Working demos of ticket→spec→worktree→implement→review→merge pipelines, run
live. Label-driven stages, worktree-per-run isolation, and scheduled jobs that
*open tickets* rather than merging.
- [I Built an Agentic Software Factory with Codex and Claude Code](https://www.youtube.com/watch?v=AbpyqAfxZ8c)

### [Agentic Development — Ben Fellows](https://www.youtube.com/@benfellows-dev)
The dissent worth keeping: generic agentic "factories" failed him, and the
alternative is bespoke per-repo pipelines built from shared blocks, plus
policy-as-code as a pre-test gate. *"There's a reason why Ford doesn't build
every one of their cars in one factory."*
- [I Tried Building with Agentic Factories. They Failed. Here's What Worked Instead.](https://www.youtube.com/watch?v=mREHBZQbhBo)

### [Zen van Riel](https://www.youtube.com/@zenvanriel)
Agentic engineering with a review-queue reality check — four effort-tiered
parallel agents rather than fifty, worktrees for real parallelism, and an honest
30–60% productivity number instead of a 5× claim. Skeptical by default of
methodology branding that hasn't survived three to four months.
- [The Agentic Engineer Workflow You Need In 2026](https://www.youtube.com/watch?v=ElYxdpYi4U0)

### [Stanford CS329Z — Engineering AI Agents](https://cs329z.stanford.edu/)
Stanford's first offering (Fall 2026) of a course dedicated to building AI agents
end to end, taught by Diyi Yang, Michael Ryan, and John Yang — the last already
cited on this page as a co-author of "Humans are Missing from AI Coding Agent
Research" below. Lectures are public on the Stanford Online YouTube channel;
confirmed real via `yt-dlp` listing (title/channel/view-count), not a transcript
read — see the top-of-page note.
- [LLMs for Agent Builders: Context Engineering — Michael Ryan, Lecture 2](https://www.youtube.com/watch?v=Vr1NzH8bT44)
- [How Coding Agents Work: SWE-agent & Claude Code — John Yang, Lecture 15](https://www.youtube.com/watch?v=kx6314HoVPI)

---

## Concepts — explainers for mixed-skill teams

### [IBM Technology](https://www.youtube.com/@IBMTechnology)
IBM's official educational channel — clean 5–10 minute whiteboard explainers on
RAG, AI agents, MCP, LLMs, embeddings, and model evaluation. Excellent for
sharing a concept with a mixed-skill team.
- [What is Retrieval-Augmented Generation (RAG)?](https://www.youtube.com/watch?v=qppV3n3YlF8)
- [RAG vs Agentic AI: How LLMs Connect Data for Smarter AI](https://www.youtube.com/watch?v=fB2JQXEH_94)
- [AI in the SDLC: Rethinking AI Coding Tools & AI Agents](https://www.youtube.com/watch?v=4wMRXmLpdA8)

---

## Production — applied talks & podcasts (the outer loop)

### [AI Engineer](https://www.youtube.com/@aiDotEngineer)
The conference channel (AI Engineer Summit / World's Fair / Code Summit) —
production-AI talks and workshops from engineers at Anthropic, OpenAI, Google
DeepMind, Cursor, Cognition, and more. Among the best for applied AI engineering.
- [How We Build Effective Agents — Barry Zhang, Anthropic](https://www.youtube.com/watch?v=D7_ipDqhtwk)
- [Don't Build Agents, Build Skills Instead — Barry Zhang & Mahesh Murag, Anthropic](https://www.youtube.com/watch?v=CEvIs9y1uog)
- [Claude Code & the evolution of agentic coding — Boris Cherny, Anthropic](https://www.youtube.com/watch?v=Lue8K2jqfKk)
- [Claude Agent SDK [Full Workshop] — Thariq Shihipar, Anthropic](https://www.youtube.com/watch?v=TqC1qOfiVcQ)
- [Building your own software factory — Eric Zakariasson, Cursor](https://www.youtube.com/watch?v=rnDm57Py54A) — the levels-of-autonomy ladder, and the primitives/guardrails/enablers/environment checklist for building one on a team
- [Harness Engineering is not Enough: Why Software Factories Fail — Dex Horthy, HumanLayer](https://www.youtube.com/watch?v=Ib5GBkD555M) — counter-evidence to the dark-factory pitch, from someone who ran one: Horthy (HumanLayer's founder) describes a "lights-off" factory he ran roughly July–November 2025 where agents wrote, reviewed, and merged code with no human reading any of it; within a few months a single bug took weeks of human debugging to trace through code nobody had ever read, and the project was shut down and rebuilt. His stated reason coding agents degrade a codebase this way: they're rewarded for passing tests, not for preserving design quality, and maintainability has no fast oracle a training loop can reward. The prescription is the opposite of dark-factory: keep humans reading code, and move planning/architecture review earlier rather than eliminating oversight at the end.
- [12 Rules for a Software Factory That Doesn't Ship Slop — Dex Horthy, Factory](https://www.youtube.com/watch?v=-NFMsM2y0Vk) — a follow-up to the talk above, given after Factory's 2026-11-04 acquisition of HumanLayer and tied to the ["No AI Slop" manifesto](https://www.slopmanifesto.com/) below. Opens by walking back his own earlier title — per a third-party transcript-summary tool (usetranscribe.io; this pass's sandbox could not reach YouTube directly, see the top-of-page note), he says "why software factories fail… wasn't quite correct… I actually love software factories" — reframing the prior talk as naming *practices* that cause failure, not an argument against the model itself. Introduces **Slop Code Bench**, a University of Wisconsin-lab benchmark that scores a model on evolving one codebase across checkpoints (cyclomatic complexity, lines per symbol, high-complexity-function share, ~200 custom rules) rather than solving one-off problems; current frontier models reportedly score around 16%, called "very unsaturated." Names **back pressure** — review, testing, CI — as the loop that must close against whatever opens work, arguing "unattended models don't do a great job of maintaining and improving codebase quality over time" without it — this page's verification-bandwidth cluster's argument from a benchmark angle instead of a postmortem. Treat the specific numbers above as reported-once-removed rather than source-confirmed until a direct transcript read is possible.
- [Agentic SDLC at Uber — Building Blocks for Uber's Software Factory — Uday Kiran Medisetty & Adam Huda, Uber](https://www.youtube.com/watch?v=17-YSUHo6Lk) — a lead this page has chased and declined five times since 2026-08-24 because every write-up detailed enough to cite sat on a domain the sandbox couldn't reach (see the 2026-08-24/26/28/31 and 2026-10-02 notes above); resolved this pass via a real `yt-dlp` flat-playlist search that returned the title, channel, duration (18:26), and view count directly, though the per-video fetch and caption pull both still hit the bot-detection wall, so the content below is cross-checked across independently-worded write-ups rather than a transcript read. Medisetty walks through six building blocks — a model gateway, MCP infrastructure, a skills marketplace, a knowledge graph, and developer environments — and Huda combines them into one end-to-end feature walkthrough. Uber's own figures quoted alongside the talk (over 70% of PRs involve an agent, ~15% merge fully autonomously, 99% of engineers use AI monthly) are self-reported by the team presenting its own system, not independently audited — the same caveat this page already applies to Cognition's and 8090's numbers — and ai.engineer's own talk listing discloses the building blocks are "at different stages of maturity," i.e. a developing system rather than a uniformly deployed one.

### [Arize AI](https://www.youtube.com/@arizeai)
The Observe conference channel — AI observability and evaluation talks, with the
enterprise end of agentic delivery well represented.
- [From AI Coding Agents to the Software Factory — Eno Reyes, Factory AI](https://www.youtube.com/watch?v=SkoT4RkteSA) — agent-readiness grading, and the finding that level 1–2 codebases *decelerate* delivery

### [Latent Space](https://www.youtube.com/@LatentSpacePod)
swyx (Shawn Wang) and Alessio Fanelli's podcast "by and for AI Engineers" —
interviews with founders and builders from across the AI tooling space.
- [The Rise of the AI Engineer (swyx)](https://www.youtube.com/watch?v=yj2Bm_XYOVs)

---

## Web resources & reading

Non-video learning references — curated sites and benchmarks, not catalogued tools.

### [The Loop Library](https://signals.forwardfuture.com/loop-library/) — Forward Future
~70 copy-paste AI-agent "loops" — bounded workflows with explicit success criteria,
stopping conditions, and verification — organized into Engineering, Evaluation,
Operations, Design, and Content. A practical companion to this repo's dev-loop
framing in [WORKFLOW.md](WORKFLOW.md) and the `/loop` skill. Its recurring design
principles are a good checklist for writing your own loops:
- **Explicit terminal states** — every loop defines when to stop (success metric or budget), so agents don't run forever.
- **Verification-first** — regression-test and compare against a baseline before committing.
- **Approval gates** — human sign-off for production changes and irreversible actions.
- **Composable small steps** — combine verified increments instead of one large transformation.
- **Measurable progress** — track coverage %, latency ms, test passes for objective completion.
- **Isolation & idempotence** — disposable environments / fresh clones to avoid state contamination.

### [Terminal-Bench 2.0 leaderboard](https://www.tbench.ai/leaderboard/terminal-bench/2.0)
Benchmark ranking AI coding agents/harnesses on real terminal tasks, scored as
model + harness pairings with uncertainty margins. Useful for tracking which
harness/model combinations currently lead on agentic terminal work when deciding
what to adopt. *The leaderboard is live and shifts often — check current standings
rather than trusting a snapshot.*

### [Comprehension Debt — the hidden cost of AI-generated code](https://addyosmani.com/blog/comprehension-debt/) — Addy Osmani
Names and quantifies the failure mode this repo's [Verifiability quality
signal](WORKFLOW.md#why-verifiability-is-its-own-signal) is built to catch: teams
generating code faster than anyone can understand it. Cites convergent findings
from multiple 2026 research groups that AI coding tools produce code 5-7x faster
than developers can review it, and that PR volume rising alongside a rising
incident rate per PR is a signal standard velocity metrics miss entirely — it
shows up 6-18 months later as code nobody can confidently modify. Useful as the
named-concept companion to the Verifiability rationale already in `WORKFLOW.md`.

### [Agentic Autonomy Levels](https://addyosmani.com/blog/agentic-autonomy-levels/) — Addy Osmani
Published 2026-07-03. A different shape than the autonomy ladders already read into this
repo's own [software-factory-field-notes.md](methodologies/software-factory-field-notes.md)
(Zakariasson's six stages, Reyes's three ages) and
[bushido-ai-dlc-2026.md](methodologies/bushido-ai-dlc-2026.md)'s per-Unit HITL/OHOTL/AHOTL
mode selector: Osmani frames scaling autonomy as expansion along
orthogonal directions rather than a single rung to climb — starting from one supervised agent
on one scoped task, then outward into parallel read-heavy exploration, separate write agents on
their own worktrees, and recurring automations/agent-led orchestration. Each expansion is paired
with the new failure mode it opens (context rot on longer runs, stale assumptions from
background work, merge conflicts from parallelism, silent token spend from recurring jobs)
rather than presented as pure upside. Same author as the Comprehension Debt post above.

### [Software Factories, Light and Dark](https://addyosmani.com/blog/software-factories/) — Addy Osmani
Published 2026-07-22. Names the deliberate counterpart to "dark factory" (Dan Shapiro's January
2026 term for the top rung of his five-level autonomy ladder — the same ladder Zakariasson
attributes to Shapiro in
[`software-factory-field-notes.md`](methodologies/software-factory-field-notes.md#eric-zakariasson-cursor--the-ladder-the-checklist-and-the-silo-problem)):
a **lit factory** is the same agent-run pipeline with the lights left on wherever judgment lives —
not review tacked onto the end, but human judgment moved upstream into design and architecture
before an agent starts a loop. Its central claim is that the binding constraint on a factory is
not how much code can be produced but how quickly it can be verified — independently reaching this
repo's own [Verifiability](WORKFLOW.md#why-verifiability-is-its-own-signal) rationale and rule 8 of
[`software-factories.md`](methodologies/software-factories.md#the-ideal-workflow)'s ideal workflow.
Same author as the two Osmani entries above.

### [Own the Outer Loop](https://addyosmani.com/blog/own-the-outer-loop/) — Addy Osmani
Published 2026-07-09 as the written form of Osmani's AI Engineer World's Fair 2026 closing
keynote. Uses this repo's own inner/outer-loop vocabulary for an accountability model: agents run
the **inner loop** (investigate, implement, test, report); the engineer owns the **outer loop** —
deciding whether the work is worth doing, verifying the evidence (diffs, tests, logs, a short
why), rendering a verdict (ship, block, redirect, add a guardrail), and staying answerable for it.
Cites a trust gap as the reason this matters: roughly 96% of developers say they don't fully trust
AI-generated code, but only about 48% say they always verify before committing — skepticism
running well ahead of verification in practice, the same gap the Comprehension Debt entry above
names from the volume side.

### [Harness design for long-running application development](https://www.anthropic.com/engineering/harness-design-long-running-apps) — Anthropic Engineering
Official Anthropic engineering post on building harnesses for agents that work across many
sessions with no memory of what came before. Frames a harness as encoded assumptions about what
the model can't yet do alone, and describes a GAN-inspired multi-agent structure — a generator and
an evaluator agent dividing planning, generation, and evaluation to hold coherence over multi-hour,
multi-session runs (demonstrated on autonomous frontend design and application development).
Directly on-topic for this repo's "harness engineering" framing and cited as a foundational
influence by [`bushido-ai-dlc-2026.md`](methodologies/bushido-ai-dlc-2026.md)'s own attribution
section, which is how this pass found it.

### [My AI Adoption Journey](https://mitchellh.com/writing/my-ai-adoption-journey) — Mitchell Hashimoto
Published 2026-02-05. The originating post for "harness engineering" and the formula this
repo's own vocabulary assumes without ever naming its source — **Agent = Model + Harness**.
Hashimoto (HashiCorp co-founder, Terraform/Ghostty) describes a practice: every time an agent
is caught making the same category of mistake, engineer a permanent fix into its environment
(a rule in `CLAUDE.md`/`AGENTS.md`, a guard script, a changed default) rather than re-prompting
around it each time. The term and formula spread widely enough in the months after that the
Martin Fowler piece below credits it as the starting point.

### [Harness engineering for coding agent users](https://martinfowler.com/articles/harness-engineering.html) — Martin Fowler
The most substantive practitioner treatment of harness engineering found this pass, from a
source with no product to sell — part of a longer
[exploring-gen-ai series](https://martinfowler.com/articles/exploring-gen-ai/) that also
includes ["Maintainability sensors for coding agents"](https://martinfowler.com/articles/sensors-for-coding-agents.html)
and ["Humans and Agents in Software Engineering Loops"](https://martinfowler.com/articles/exploring-gen-ai/humans-and-agents.html).
Frames a harness as everything around an agent except the model itself, built from **guides**
and **sensors** (computational or inferential) that a team can share as templates across a
codebase. Its sharpest claim: a good harness should not aim to eliminate human input but to
direct it to where it matters most, and a harness regulates three dimensions — maintainability,
architecture fitness, and functional behavior, the last of which it calls the hardest unsolved
problem. Complements rather than duplicates the Anthropic post above: that one is a single
company's internal architecture for long-running agents, this is the vendor-neutral vocabulary
for the discipline this repo's own `CLAUDE.md` already calls "harness engineering" throughout
its integrity-tooling section.

### [Codex as a platform: build on the open agent harness](https://developers.openai.com/blog/codex-as-a-platform) — OpenAI (2026-08-19)
A second major lab's production answer to the same discipline the Hashimoto/Fowler/Anthropic
cluster above documents — and, unlike those three, an artifact rather than only prose: OpenAI
open-sourced the Codex Harness core execution engine under Apache-2.0 (`codex exec`, the Codex
SDK, and the `app-server` execution loop), explicitly framing the harness — not the chat
interface — as Codex's most valuable reusable asset. Its own description matches Fowler's
framing closely: the harness "gathers context, invokes tools, enforces sandbox and approval
boundaries, streams execution progress, and carries work across multi-turn sessions." Its
companion essay from earlier the same year,
[Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/)
(2026-02), makes the concrete claim this repo's own harness-engineering framing has otherwise
only asserted in the abstract: a five-month internal effort shipped a production beta of
roughly one million lines of code with zero lines typed by a human, the team's own account
being that they spent the effort building the *harness* — rules, feedback loops, doc structure,
dependency ordering — rather than typing code directly. Worth reading as evidence the term and
formula (`Agent = Model + Harness`) have moved from one company's internal vocabulary
(Hashimoto) through vendor-neutral treatment (Fowler) to a second frontier lab's shipped,
open-sourced infrastructure — not merely more marketing language reusing the term. Confirmed
via multiple independent write-ups agreeing on the same facts (Open Source For You, BigGo
Finance, kenhuangus Substack, note.com) rather than a direct fetch — this pass's sandbox
blocked both `openai.com` and `developers.openai.com` outright (`EGRESS_BLOCKED`).

### [Improving Deep Agents with harness engineering](https://blog.langchain.com/improving-deep-agents-with-harness-engineering/) — LangChain (2026-02-17)
The first concretely *quantified* evidence in this page's harness-engineering cluster for a claim
the Hashimoto/Fowler/Anthropic/OpenAI entries above have so far only asserted in the abstract.
LangChain moved its own coding agent (`deepagents-cli`) from outside the Terminal Bench 2.0 top 30
into the top 5 — a 13.7-point jump, 52.8 → 66.5 — while holding the underlying model fixed
(`gpt-5.2-codex`) and changing only the harness: the system prompt (emphasizing a self-verification
loop), the tools and context injection, and a middleware layer (LangChain's term for hooks around
model and tool calls) including a `PreCompletionChecklistMiddleware` that forces a verification pass
before the agent is allowed to report done. This is **Agent = Model + Harness** (Hashimoto's formula
above) demonstrated as a measured before/after delta on a public leaderboard rather than argued as an
anecdote — the missing quantified case this page's harness-engineering reading otherwise only makes
in principle. Confirmed via multiple independent write-ups (StartupHub.ai, blockchain.news,
explainx.ai) agreeing on the same before/after scores, model, and middleware name — this pass's
sandbox blocked `langchain.com`/`www.langchain.com` outright (`EGRESS_BLOCKED`), so the post itself
was not directly read.

### [State of AI vs. Human Code Generation Report](https://www.coderabbit.ai/blog/state-of-ai-vs-human-code-generation-report) — CodeRabbit
A measured comparison (not a vendor claim) of 470 real open-source pull requests
(320 AI-coauthored, 150 human-only): AI-generated code averaged 1.7x more issues
per PR than human-written code, with security vulnerabilities up to 2.74x higher
and logic/correctness issues 75% more common. The most concrete evidence found
this pass for why unreviewed AI output is the wrong default — it's a data point
for the Verifiability signal's premise, not a reason to distrust AI coding tools
outright; the gap is exactly what review process closes.

### [AI Engineering Report 2026: The Acceleration Whiplash](https://pages.faros.ai/hubfs/AI_Engineering_Report_2026_The_Acceleration_Whiplash_Faros.pdf) — Faros AI (2026-03)
Two years of telemetry — not survey data — from 22,000 developers across 4,000+ teams on the Faros
platform, comparing each organization's own low-AI-adoption periods against its high-AI-adoption
periods (a within-org before/after design, pulled from task trackers, IDEs, static analysis, CI/CD,
version control, and incident-management systems, not a cross-org sample or a self-reported survey).
Findings: task completion per developer up 34%, epics completed per developer up 66% — genuine
throughput gains — while bugs per developer rose 54%, the incident-to-PR ratio more than tripled
(~243%), median PR review time rose roughly 5x (441.5%), and code churn rose 861%. Read against the
throughput half, this is the sharpest telemetry-scale illustration yet of the trade this repo's
[Verifiability signal](WORKFLOW.md#why-verifiability-is-its-own-signal) exists to catch: the same
adoption that raises delivery volume degrades the review and stability signals in lockstep, at a
scale (22K developers, real production incidents, two years of within-org comparison) well past the
470-PR CodeRabbit sample and the commit-level "Debt Behind the AI Boom" study below. Confirmed via
multiple independent write-ups agreeing on the same figures (ADTmag, Refactoring/Luca Rossi, Jim
Nielsen's Notes, Vibe Graveyard) rather than a direct fetch — this pass's sandbox blocked both
`faros.ai` and the `pages.faros.ai` PDF host outright (`EGRESS_BLOCKED`), so the numbers above are
cross-checked across independent summaries rather than read from the report itself.

### [The Speed Trap: 8 takeaways from our latest AI engineering research](https://www.faros.ai/blog/ai-speed-trap-takeaways) — Faros AI (2026-09-18)
A direct sequel to the Acceleration Whiplash entry above, on the same longitudinal telemetry program
(22,000 developers, 4,000+ teams on the Faros platform) but a later window — the most recent 12
months rather than the prior two-year within-org comparison — published internally as the "AI
Engineering Report Q3 2026." Read directly from source (`faros.ai` was reachable this pass, unlike
every prior attempt): PR size is up 71.8%; work restarts — "tasks that had already moved on to review
or QA and were sent back to the start" — are up 66.7%, nearly 5x the April report's 13.8% figure; time
in QA is up 300.6%, the largest deterioration among the major flow metrics; and the share of PRs
merged without any review has grown from the already-cited 31.3% rise to 76.3%. That half extends
Whiplash's throughput-vs-review trade at the same telemetry scale. The complicating half is the
genuine find: incidents per PR are up only 14.5% this round, against 242.7% in the April report — the
per-change risk signal behind Whiplash's sharpest claim has *stabilized* even as review coverage kept
eroding — while monthly incidents (a volume rather than a rate measure) are still up 125.4% and code
churn has "fallen dramatically," reversing Whiplash's 861% figure outright. Faros's own candidate
explanation is a genuine countermeasure rather than a reversion to caution: teams running agentic
review on a majority of PRs see faster first-review times and lower change-failure rates, which the
report is explicit is correlational, not causal. Read against the existing entry, this is the first
data in this page's throughput-vs-review cluster showing the trade is not monotonic — some signals
keep worsening, one has reversed outright, and the report's own read is that the mechanism (review
automation, not merely review erosion) matters more than adoption depth alone.

### [Artificial Intelligence in the Firm: Bottlenecks in Software Production](https://fion.ac/jellyfish.pdf) — Fiona Chen, James Stratton (Harvard University; Job Market Paper, first version 2026-01-07, current version 2026-08-04)
The sharpest counter-evidence this page has found for its own throughput-vs-review cluster (Faros AI's
two reports and "Debt Behind the AI Boom" below), on a different data source and a different mechanism
than any of them: not telemetry self-reported to a vendor platform, but a proprietary dataset from
Jellyfish (an engineering-analytics firm) joined to LinkedIn employment records from Revelio Labs —
300 million work events across five systems (HR, GitHub, Jira, Google Calendar, and generative-AI usage
logs for GitHub Copilot, Cursor, and Claude Code) spanning 718 firms and 725,938 workers, January 2021
through March 2026. A staggered difference-in-differences design exploits variation in when each firm
adopted AI coding assistants versus AI coding agents, on the identifying assumption that procurement
delays (security review, legal approval, piloting) are plausibly orthogonal to a firm's own growth
trajectory. AI agents raise individual coding output substantially — lines of code +30%, commits +20%,
pull requests +23% (assistants show smaller, mostly statistically insignificant effects). The genuine
finding is what happens next: resolution of Jira issues and epics — the paper's two measures of actual
firm-level software *output*, as distinct from coding *activity* — shows small, statistically
insignificant effects for both technologies, with the 95% confidence interval for agents ruling out an
output increase larger than 12% of baseline, well below the 30% individual-level productivity gain. The
authors rule out a simple "bigger issues" explanation (no measured change in machine-learning-predicted
issue-resolution time) and instead trace the gap to a code-review bottleneck: average pull-request
review time rises 49%, the share of pull requests receiving a formal change request nearly doubles
(13% baseline), review comments per pull request rise 35%, and the share of workers doing any code
review rises 14% — a bottleneck that *persists after* AI code-review-tool adoption (nearly 80% of firms
by March 2026), since those tools generate only 23.3% of review comments and touch only 10.8% of pull
requests. Employment effects are a precise zero in both directions (ruling out declines beyond 2.9%
overall, 13.8% in engineering) — pass-through to layoffs is also incomplete. The paper formalizes this
with a two-stage production model (code writing, code review) in which AI raises both the productivity
*and* the error rate of the writing stage, generating exactly the review bottleneck the empirical
results show. Read against this page's other throughput entries, this is the first to isolate "more
code produced" from "more software shipped" as two variables that can move independently, and the first
to model the review bottleneck formally rather than infer it from a correlation between PR volume and
incident rate. Confirmed via a validated primary-source read: the PDF was downloaded directly and its
text extracted locally (`pdftotext`), since a raw `WebFetch` of the URL returns only the undecoded PDF
byte stream; the abstract, methodology, and every figure cited above were verified against that
extracted text rather than secondary coverage.

### ["Debt Behind the AI Boom": A Large-Scale Empirical Study of AI-Generated Code in the Wild](https://arxiv.org/abs/2603.28592) — Yue Liu, Ratnadira Widyasari, Yanjie Zhao, Ivana Clairine Irsan, David Lo (arXiv, 2026-03)
A far larger version of the CodeRabbit claim above, on public data rather than a vendor sample:
304,362 verified AI-authored commits across 6,275 GitHub repositories from five AI coding
assistants, with before/after static analysis run on each commit to attribute exactly which
code smells, bugs, and security issues the AI introduced, then tracked forward to the latest
repository revision. Findings: more than 15% of commits from every tool studied introduce at
least one issue (code smells are 89.1% of the total); **24.2% of AI-introduced issues are still
present at the latest observed revision** — not caught, not fixed, not a burst that gets cleaned
up later. The paper's own framing is persistent technical debt rather than transient defects
that review naturally clears. The strongest counter-evidence found this pass, and exactly the
failure mode [Verifiability](WORKFLOW.md#why-verifiability-is-its-own-signal) exists to catch —
worth weighing against this repo's own optimism about review closing the gap.

### [Adoption and Impact of Command-Line AI Coding Agents: A Study of Microsoft's Early 2026 Rollout of Claude Code and GitHub Copilot CLI](https://arxiv.org/abs/2607.01418) (arXiv, 2026-07)
The first field study to use developer-level telemetry to measure both adoption and productivity
impact of agentic CLI coding tools — Claude Code and GitHub Copilot CLI, specifically — inside one
large engineering organization: tens of thousands of Microsoft engineers over a roughly four-month
rollout window. Findings: first use spread mainly through social/team networks rather than
top-down mandate; retention tracked with how much an engineer already codes, not with demographics;
and adopters merged roughly **24% more pull requests** than a matched counterfactual (reported
range +14.5% to +33.7%), a gain that held steady across the full four months rather than fading.
The authors ran a placebo check — testing as if the rollout had started earlier than it actually
did — and found no matching jump, a falsification test none of the vendor throughput claims this
repo already treats skeptically (8090's "80x", EY's "70%" — see
[`software-factories.md`](methodologies/software-factories.md)) ever run. Directly on point for the
practitioner-vs-vendor number gap
[`software-factory-field-notes.md`](methodologies/software-factory-field-notes.md#where-they-disagree--and-which-side-to-take)
tracks: a telemetry-grounded number sitting between van Riel's 30–60% estimate and the vendor
multiples, and — unlike either — measured on Claude Code itself rather than on a comparable tool.

### [How Coding Agents Fail Their Users: A Large-Scale Analysis of Developer-Agent Misalignment in 20,574 Real-World Sessions](https://arxiv.org/abs/2605.29442) (arXiv, 2026-05)
Counter-evidence to weigh against the productivity number above, from the same evidence class —
real telemetry, not a vendor benchmark. An observational study (Notre Dame, Vanderbilt, and Google,
per the paper's own listing) of 20,574 coding-agent sessions across 1,639 repositories, spanning
both IDE and CLI workflows. It operationalizes "misalignment" as any breakdown made visible through
developer pushback and reports seven recurring forms — spanning how an agent reads a project,
interprets developer intent, follows stated rules, bounds its own actions, implements and executes
code, and reports its own progress. Most episodes (reported 90.50%) cost effort and trust rather
than causing irreversible damage, but the reported **91.49%** of visible resolutions still needed
an explicit user correction — verification is not an occasional fallback here, it is the default
path back to a working state. Overall misalignment rates reportedly decline session-over-session,
but constraint violations and inaccurate self-reporting reportedly *grow* in share even as the
total shrinks — a shift a raw incident-rate trend line would hide. This is squarely the evidence
this repo's [Verifiability signal](WORKFLOW.md#why-verifiability-is-its-own-signal) and the
Comprehension Debt / Own the Outer Loop entries above already argue for: the failure mode is not
agents going rogue, it is agents needing a human to keep catching the same shapes of mistake.

### [AI Writes Faster Than Humans Can Review: A Longitudinal Study of an Enterprise "2×" Mandate](https://arxiv.org/abs/2607.01904) — Hao He, Shyam Agarwal, Yegor Denisov-Blanch, Pavel Azaletskiy, Sanmi Koyejo, Bogdan Vasilescu (arXiv, 2026-07)
The sharpest kind of counter-evidence this sweep is scoped to find — not a new correlation like
Faros AI's or "Debt Behind the AI Boom"'s above, but the mechanism behind one, tracked over time
rather than measured before/after. A quantitative case study of a mid-sized, AI-forward company's
own documented policy — a "2×" mandate committed in mid-2025 to doubling merged pull requests per
engineer — instrumented with a panel of 802 developers and 196,212 pull requests from January 2024
through April 2026 (three of the same authors, Agarwal and Vasilescu, co-author the "3100 Opinions"
and Cursor-complexity entries elsewhere on this page). Per-capita throughput did reach the target,
2.09× the pre-mandate baseline by April 2026, and the gain grew with accumulated use rather than
arriving all at once. The mechanism is the finding: per-reviewer load roughly doubled and automated
review overtook human review as the primary gate, while merge and revert rates held steady — so the
throughput number looks clean only because review coverage quietly fell to make room for it, not
because review got more efficient. The paper's own framing matches this page's own skepticism of
headline multiples: an enterprise AI mandate is a process-redesign problem, not a tooling rollout,
and the "2×" was paid for downstream rather than eliminated. Directly sharpens the backpressure
mechanism Wang & Liu's "Trustworthy Change" entry above states only in the abstract — a growing
verification queue creating pressure to lean on automated reviewers — into a 28-month measured
instance of exactly that substitution happening. Confirmed via multiple independently-worded search
summaries (the arXiv abstract page, its HTML rendering) agreeing on the same developer/PR counts and
the 2.09× figure — this pass's `WebFetch` of `arxiv.org` failed with `EGRESS_BLOCKED`, so the paper
itself was not directly read.

### [AI-Assisted Programming May Decrease the Productivity of Experienced Developers by Increasing Maintenance Burden](https://arxiv.org/abs/2510.10165) — Feiyang (Amber) Xu, Poonacha Medappa, Murat Tunç, Martijn Vroegindeweij, Jan C. Fransoo (Tilburg University, Information Systems & Operations Management; arXiv, v1 2025-10-11, rev. v3 2026-01-28)
Sharpens the review-burden mechanism the "2×" mandate study above measures inside one company's
internal panel, on a different evidence class entirely: large-scale open-source commit mining,
tracking 1,699 developers across 2,755 GitHub projects before and after GitHub Copilot's
introduction. Productivity does rise, but asymmetrically — the gain comes mainly from
less-experienced ("peripheral") contributors, while the experienced "core" developers a project
actually depends on absorb the cost: they review roughly **6.5% more code** after Copilot's
introduction while their own original-code productivity drops **about 19%**. Code written after
Copilot's adoption also needs more rework to meet repository standards — a second, independent
signal pointing the same way. The authors' own framing, per Tilburg University's publication
summary: productivity gains "may mask the growing burden of maintenance on a shrinking pool of
experts." Where the "2×" mandate study above finds throughput held steady by review coverage
quietly shrinking, this finds a different-shaped version of the same trade in ordinary OSS
maintenance — review work holding (or growing) by quietly consuming the time a project's most
experienced maintainers would otherwise spend writing their own code. Scope caveat the authors
state themselves: the sample focuses on OSS projects owned by Microsoft, which had early access to
the Copilot-era model, so the magnitude may not generalize to all open-source work. Confirmed via
direct fetch of both the arXiv abstract page and Tilburg University's own publication page, both
reachable this pass; the arXiv version (v3) carries a slightly reworded title ("Decreases" rather
than "May Decrease") from the January 2026 revision — the title above matches Tilburg's own listing.

### [How AI Impacts Skill Formation](https://arxiv.org/abs/2601.20245) — Judy Hanwen Shen, Alex Tamkin (Anthropic; arXiv, 2026-02)
A randomized controlled trial, and notably an Anthropic-authored study testing a **competitor's**
model rather than Claude — 52 professional developers worked through a warm-up, then two coding
tasks in Trio (an async Python library new to all of them), then a comprehension quiz; half had
a GPT-4o assistant available, half did not. Developers who used the assistant scored **17
percentage points lower** on the comprehension quiz (50% vs. 67%) and finished the coding tasks
**no measurably faster** — the productivity trade-off the Comprehension Debt entry above assumes
didn't appear in this design at all; AI use cost understanding without buying speed. The sharper
finding is the one worth acting on: the paper identifies **six distinct AI-usage patterns**, and
learning outcome tracks *engagement*, not AI use itself — developers who stayed cognitively
engaged (asking the assistant for explanations, verifying its output before accepting) retained
the skill; those who delegated passively learned almost nothing. Directly on point for this
repo's own [Verifiability signal](WORKFLOW.md#why-verifiability-is-its-own-signal): it is
controlled evidence, from the model vendor's own research org, that unreviewed delegation is a
specific failure mode with a specific fix (stay engaged, treat the assistant as a tutor rather
than an answer machine) rather than an unavoidable cost of AI-assisted coding. Confirmed via
search corroboration only — this pass's sandbox blocked both `arxiv.org` and
`anthropic.com` outright (`EGRESS_BLOCKED`), so neither the paper nor Anthropic's own research
post was directly fetched; the design and figures above are cross-checked across Anthropic's own
post title, the arXiv listing, and multiple independent third-party summaries agreeing on the
same 52-developer/Trio/17-point figures.

### [Evaluating AGENTS.md: Are Repository-Level Context Files Helpful for Coding Agents?](https://arxiv.org/abs/2602.11988) — Thibaud Gloaguen, Niels Mündler, Mark Müller, Veselin Raychev, Martin Vechev (ETH Zurich; arXiv, 2026-02)
Counter-evidence against a practice this repo's own harness-engineering entries above treat as
settled — Hashimoto's *"engineer a permanent fix into its environment (a rule in
`CLAUDE.md`/`AGENTS.md`... rather than re-prompting around it each time)"*. This study built
AGENTBENCH (138 real-world Python SWE tasks from niche repositories) plus SWE-bench tasks
carrying LLM-generated context files, and tested both LLM-generated and developer-committed
`AGENTS.md` files across multiple LLMs and coding agents. Finding: repository-level context files
do not generally improve task success rate — they measurably *reduce* it in the niche-repository
setting — while increasing inference cost by over 20% on average, holding across models and
agents. That directly contradicts a same-cluster study published three weeks earlier,
[Lulla et al., "On the Impact of AGENTS.md Files on the Efficiency of AI Coding Agents"](https://arxiv.org/abs/2601.20404)
(arXiv, 2026-01), which ran agents with and without an `AGENTS.md` across 124 pull requests in 10
repositories and found the opposite on cost — a lower median runtime (Δ28.64%) and reduced output
token consumption (Δ16.58%) — with comparable task completion. Two controlled studies, three weeks
apart, disagreeing on both the sign of the cost effect and the direction of the success-rate
effect: the practice of writing a durable agent-instructions file is still a genuinely open
empirical question, not the settled win this repo's own harness-engineering reading currently
implies. Worth weighing the next time `CLAUDE.md` itself is treated as an unqualified good rather
than a cost this repo has never measured against a no-`CLAUDE.md` baseline. **Added 2026-09-21:**
a third, later study narrows the disagreement rather than resolving it.
[Khatri, "Do Context Files Help Coding Agents? A Two-Agent Ablation Study on Real
Repositories"](https://arxiv.org/abs/2607.27250) (arXiv, 2026-07) ran a controlled ablation
(NONE / ALWAYS-ON / SELECTIVE context injection) across two frontier agents (Claude Code, Codex),
17 real tasks from 3 repositories, 288 evaluated runs against gold tests. Finding: context
strategy does not measurably move correctness on either agent, bounded to ≤10-15pp via
equivalence testing — and a failure-mode triage explains why: agents mostly fail on
*implementation skill* (feature design, pattern selection, exact wiring), not on missing
repository knowledge a context file could supply. A manipulation probe found the real `AGENTS.md`
never converted a near-miss into a pass on either agent. That is a third vote against the "durable
instructions file is a clear win" reading — closer to Gloaguen's null/negative correctness finding
than to Lulla's — while adding a mechanism neither of the first two studies offered: if most
failures are skill gaps rather than knowledge gaps, a context file's ceiling on task success was
never as high as the harness-engineering framing assumes, independent of which way any single
study's cost number leans.

### [Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/) — METR (2025-07-10)
A randomized controlled trial — real day-to-day issues in developers' own mature open-source
repositories, not a synthetic benchmark — that became one of the most-cited pieces of
counter-evidence in the AI-coding-productivity debate: experienced developers allowed to use AI
tools (mainly Cursor Pro with Claude 3.5/3.7 Sonnet) completed their tasks reportedly **19%
slower** than a matched control group working without AI, even though the same developers
predicted beforehand they'd be roughly 24% faster and, after finishing, still estimated they'd
been roughly 20% faster — a self-perception gap running the opposite direction from the measured
result. Directly on point for this repo's own [Verifiability
signal](WORKFLOW.md#why-verifiability-is-its-own-signal): a controlled study finding that trust in
AI assistance and its actual effect can point in opposite directions, in the same population, on
the same tasks.

### [We are Changing our Developer Productivity Experiment Design](https://metr.org/blog/2026-02-24-uplift-update/) — METR (2026-02-24)
METR's own follow-up, worth reading against the 2025-07-10 entry above rather than in isolation.
Continuing the same style of trial into 2026 reportedly surfaced **selection effects that
undermined the randomization itself**: developers grew reluctant to be assigned to the no-AI
condition, and some avoided submitting tasks they specifically wanted AI's help with — so the
tasks and people most likely to show an AI benefit were increasingly missing from the "with AI"
arm by design, not by chance. Revisiting the same developer cohort under a revised design, METR
reportedly now estimates roughly **18% faster** with AI — but with a confidence interval of
**-38% to +9%**, still wide enough to include no effect or a slowdown. METR's own explanation for
the roughly 37-point swing in seven months is that both the tools and developers' skill using them
improved — not that the original RCT was wrong, but that a clean randomized estimate of "AI
coding uplift" gets harder to hold onto the longer developers have had access to what's being
measured. Read together, the two posts are the strongest documented case that a single
productivity RCT — however rigorous — is a point-in-time snapshot, not a settled number; worth
weighing against this repo's own habit of citing a study's headline percentage without dating how
fast the ground under it moves.

### [3100 Opinions on Code Review in an AI World: Building Causal Theory from Practitioner Discourse](https://arxiv.org/abs/2607.07980) — Shyam Agarwal, Courtney Miller, Christian Kästner, Bogdan Vasilescu (CMU; arXiv, 2026-07)
Directly on point for this repo's [Verifiability signal](WORKFLOW.md#why-verifiability-is-its-own-signal)
and a useful caution against several of the single-number repo-mining stats cited elsewhere on
this page. Rather than one more measurement of "does AI help or hurt code review," the authors
collect 38,709 grey-literature documents about code review (7,630 web articles, 31,079 Reddit
threads), LLM-code a stratified sample of 3,100, and build a falsifiable causal theory — named
constructs and moderators — out of where practitioners agree and sharply disagree on whether
review becomes the bottleneck, whether human review is still necessary, and whether AI quietly
erodes the understanding review used to build. The paper's own motivating example is the sharpest
part: an observational analysis of public GitHub activity finds agent-authored pull requests are
reviewed less often, merged several times faster, and discussed less than human-authored ones —
and then reports that **the direction of every one of those trends flips under different but
equally defensible analysis choices**. That is not a result this repo should copy as a headline
number; it is a warning that a simple PR-mining metric (the same shape as several other findings
cited on this page) can point either way depending on decisions an author makes without noticing
they're decisions. Confirmed via multiple independently-worded search summaries converging on the
same methodology and the same abstract phrasing — this pass's sandbox blocked `arxiv.org` outright
(`EGRESS_BLOCKED`), so the paper itself was not directly read.

### [Speed at the Cost of Quality: How Cursor AI Increases Short-Term Velocity and Long-Term Complexity in Open-Source Projects](https://arxiv.org/abs/2511.04427) — Hao He, Courtney Miller, Shyam Agarwal, Christian Kästner, Bogdan Vasilescu (CMU; arXiv, MSR 2026 Technical Papers)
A companion paper to the "3100 Opinions" entry above, from three of the same authors (Miller,
Kästner, Vasilescu), and a methodological step up from most of the observational evidence already
on this page: a difference-in-differences design with a matched control group rather than a
before/after or survey read. 806 GitHub projects that adopted Cursor between January 2024 and March
2025 are compared against 1,380 propensity-score-matched "never-treated" repositories with similar
size, age, stars, forks, and activity trajectories. Findings: adoption produces a large but
**transient** velocity gain — lines added roughly 3-5x during month one, dissipating within two
months — alongside a **persistent** rise in code complexity (reported ~41%) and static analysis
warnings (reported ~30%) that does not dissipate over the study window. The sharper claim is a
feedback loop rather than a one-time cost: a panel GMM model finds the accumulated complexity
subsequently *reduces* future development velocity, i.e. the transient speed-up seeds a persistent
drag rather than a one-time trade a team pays once and keeps the gain. Directly on point for this
repo's own [Verifiability signal](WORKFLOW.md#why-verifiability-is-its-own-signal) and the strongest
causal (not merely correlational) counter-evidence on this page yet for the throughput-vs-quality
trade the Faros AI and "Debt Behind the AI Boom" entries above already document observationally — a
matched-control design is what the practitioner-vs-vendor number gap this page tracks has been
missing. Confirmed via multiple independent sources (the arXiv abstract page, the MSR 2026 Technical
Papers program listing, the CMU StruDeL lab's own hosted PDF, alphaXiv) agreeing on the authors,
design, and figures — this pass's sandbox blocked `arxiv.org` outright (`EGRESS_BLOCKED`), so the
paper itself was not directly read.

### [Configuring Agentic AI Coding Tools: An Exploratory Study](https://arxiv.org/abs/2602.14690) — Matthias Galster, Seyedmoein Mohsenimofidi, Jai Lal Lulla, Muhammad Auwal Abubakar, Christoph Treude, Sebastian Baltes (arXiv, 2026-02; accepted AIware 2026)
The adoption census the two AGENTS.md efficacy studies above (Gloaguen et al. and Lulla et al.)
run without one — not whether a context file helps, but whether anyone actually writes one, and
which of the richer mechanisms this repo's own stack layers on top ever get used. Surveys 2,853
public GitHub repositories configuring five agentic coding tools (Claude Code, GitHub Copilot,
Cursor, Gemini, Codex) and catalogs eight configuration mechanisms spanning static context through
executable and external integrations. Adoption counts by repo: Context files 2,586, Settings 290,
Rules 238, Commands 169, **Skills 158**, Subagents 131, MCP 75, Hooks 42 — context files alone
account for the large majority, and every mechanism this repo's own `.claude/skills/` and
`.opencode/plugins/` investment sits in (skills, subagents, hooks) is minority practice by a wide
margin in the wild. One author (Lulla) co-authored the AGENTS.md *efficacy* study already cited
above, which is what makes this a companion rather than a duplicate finding — that paper measures
whether the file helps, this one measures whether it gets written at all, and by very different
denominators for skills/subagents/hooks versus context files. Worth weighing next to this repo's
own bet that skills and hooks (not just a `CLAUDE.md`) are worth the investment. Confirmed via
multiple independent search summaries (the arXiv abstract page, dblp's author listing, the ACM
AIware 2026 proceedings entry) converging on the same repo count and mechanism breakdown — this
pass's sandbox blocked `arxiv.org` outright (`EGRESS_BLOCKED`), and `youtube.com` was blocked at
the proxy level too (a bare `ytsearch3:test` yt-dlp query failed with a 403 on the CONNECT tunnel,
confirmed independently via a direct `curl` to both domains), so no video search ran this pass and
the paper itself was not directly read.

### [Intent Formalization: A Grand Challenge for Reliable Coding in the Age of AI Agents](https://arxiv.org/abs/2603.17150) — Shuvendu K. Lahiri (Microsoft Research; arXiv, 2026-03)
Names the mechanism behind the failure mode this repo's Verifiability reading already worries
about from two other angles — Comprehension Debt's volume problem and Own the Outer Loop's trust
gap: the *intent gap* between informal natural-language requirements and precise program
behavior, which the paper argues AI-generated code widens "to an unprecedented scale" rather than
closes, because a model can satisfy an ambiguous instruction in ways its author never considered.
Its proposed fix is a tradeoff spectrum rather than one tool — from lightweight tests that
disambiguate likely misreadings, through full functional specifications suitable for formal
verification, to domain-specific languages from which correct code is synthesized directly —
arguing that whether AI makes software more reliable or merely more abundant turns on which point
on that spectrum a team actually invests in. Directly on point for the spec-driven-development
cluster this repo already maps (`8090-software-factory-sdlc.md`'s PRD/Blueprints stages,
`aws-ai-dlc.md`'s Inception phase): both name a spec artifact as the thing that keeps an agent
honest, and this paper is the formal argument for why that artifact needs to be *checkable*, not
merely readable, to do that job. Confirmed via multiple independent search summaries (the arXiv
abstract, Microsoft Research's own publication listing, the RiSE MSR lab's own blog writeup, all
naming the same single author and submission date) — same egress block as the entry above, so the
paper was not directly read.

### [The Verification Horizon: No Silver Bullet for Coding Agent Rewards](https://arxiv.org/abs/2606.26300) — Binghai Wang et al. (Qwen Team; arXiv, 2026-06)
Counter-evidence to a classical intuition this repo's own Verifiability rationale leans on without
stating it outright — that verifying a solution is easier than producing one. The Qwen Team's own
account is the reverse for today's coding agents: as raw generation ability improved, reliably
verifying what a model produced became the harder problem, because every verifier is only a proxy
for human intent and never the intent itself. The paper frames verification quality along three
axes — scalability (can the signal be produced cheaply at scale), faithfulness (how much of true
intent it reflects), and robustness (resistance to reward hacking as training optimizes against
it) — and argues hitting all three at once is the open problem, testing the claim across four
verifier constructions: a test verifier for general coding tasks, a rubric verifier for frontend
work, the user as verifier for real-world agent tasks, and an automated agent verifier for
long-horizon tasks. Notable as a frontier model lab's own research org stating outright that the
bottleneck has moved from generation to verification — the same claim this repo's Verifiability
signal exists to operationalize, from a source with every commercial incentive to say the
opposite. Confirmed via multiple independent search summaries (the arXiv abstract, the Hugging
Face paper page, EmergentMind's paper summary, all agreeing on the four-verifier structure and
three-axis framing) — same egress block as the two entries above, so the paper was not directly
read.

### [The Productivity-Reliability Paradox: Specification-Driven Governance for AI-Augmented Software Development](https://arxiv.org/abs/2605.01160) — Sabry E. Farrag (University of East London; arXiv, 2026-05)
A synthesis rather than new primary data — a multivocal literature review of 67 sources (2022-2026)
— and worth citing for what it names rather than what it measures: the **Productivity-Reliability
Paradox (PRP)**, the same contradiction several entries on this page already document piecemeal
(METR's 19% slowdown above, the Microsoft rollout study's +24% above, Faros AI's telemetry) folded
into one formal claim that it is a systematic phenomenon, not a fluke of any one study, arising from
non-deterministic code generators paired with insufficient specification discipline. Its own headline
telemetry citation — 10,000+ developers, 98% more pull requests merged, PR review time up 91%, flat
delivery metrics — is Faros AI's *earlier* 2025 dataset (1,255 teams), a smaller predecessor to the
22,000-developer "Acceleration Whiplash" report this page already cites, not a new measurement. What
is new here is the **AI-Augmented Methodology Taxonomy (AAMT)**, classifying six established
methodologies (TDD, BDD, DDD, Agile, Waterfall, DevOps) across three tiers of AI integration
(Passive/Active/Autonomous) to isolate which methodological dimension a given tier of AI adoption
actually stresses, and the **Specification Governance Model (SGM)** — a Transaction-Cost-Economics
argument that treats a specification as the artifact that lowers the coordination cost non-deterministic
generation otherwise imposes. Directly on point for the spec-driven-development cluster this repo
already maps (`8090-software-factory-sdlc.md`'s PRD/Blueprints stages, `aws-ai-dlc.md`'s Inception
phase, the Lahiri "intent gap" paper above): all three now converge on treating the spec as a
governance artifact rather than documentation, from three independent angles. Confirmed via multiple
independently-worded search summaries agreeing on the author, venue, and the PRP/AAMT/SGM structure —
this pass's sandbox blocked `arxiv.org` outright (`EGRESS_BLOCKED`), so the paper itself was not
directly read.

### [An update on recent Claude Code quality reports](https://www.anthropic.com/engineering/april-23-postmortem) — Anthropic Engineering (2026-04-23)
Anthropic's own engineering postmortem tracing six weeks of user reports that Claude Code had
gotten worse (2026-03-04 to 2026-04-20) to three independent harness/product-layer changes rather
than a model regression: (1) 2026-03-04, the default reasoning effort quietly dropped from high to
medium to cut thinking latency and usage-limit pressure — Anthropic's own ablations found this cost
roughly 3% quality on both Opus 4.6 and 4.7; (2) 2026-03-26, a caching optimization meant to clear
thinking-block context only from sessions idle over an hour instead cleared it on every turn for the
rest of any session; (3) an overly aggressive system-prompt verbosity limit, costing a further ~3%.
All three shipped independently, overlapped for weeks before anyone connected them, and were fixed
by 2026-04-20 (v2.1.116); Anthropic reset usage limits for every subscriber as compensation. Worth
reading as the concrete case this page's harness-engineering cluster (Hashimoto/Fowler/Anthropic/
OpenAI above) has otherwise only argued in the abstract: **Agent = Model + Harness**, demonstrated
here by its own negative case — three changes invisible to any model eval degraded real usage for
six weeks while the underlying model was untouched, and the fix was the harness-engineering
discipline those posts already prescribe (find the environmental regression, encode a check against
its recurrence) rather than anything about the model. Confirmed via multiple independent write-ups
(VentureBeat, InfoQ, GIGAZINE) quoting the same official Anthropic language, dates, and version
number — this pass's sandbox blocked `anthropic.com` outright (`EGRESS_BLOCKED`), so the postmortem
itself was not directly read.

### [Don't Blame the Large Language Model: How Agent Harness Evolution Shapes Coding Agent Quality](https://arxiv.org/abs/2607.03691) — Oussama Ben Sghaier, Hao Li, Bram Adams, Ahmed E. Hassan (Queen's University; arXiv, 2026-07, rev. 2026-07-20)
Generalizes the Anthropic postmortem above from a single six-week incident into a systematic,
measured pattern. The first controlled longitudinal study to isolate the harness's own contribution
to coding-agent quality: rather than fixing the harness and varying the model (standard practice),
the authors fix the LLM and vary only the harness, surveying release velocity across five major
open-source harnesses (Codex, Qwen Code, Gemini, OpenCode, OpenHands — exceeding two releases a day
and thousands of issues within months) before a controlled deep dive into 35 sequential Qwen Code
CLI releases, each scored against the same 50 stratified SWE-bench Verified tasks with the LLM held
fixed. Finding: despite continuous development activity and growing codebase complexity, there is
**no statistically significant improvement in resolve rate across the 35 releases for a fixed LLM**
— and later versions consume nearly double the tokens and tool calls for no corresponding quality
gain. The authors trace specific regressions to two levels: project-level development patterns
(feature-heavy releases, fix-heavy releases, scattered small changes correlate differently with
quality swings) and specific high-risk architectural components, illustrated with concrete
pull-request-to-quality-shift links rather than only an aggregate statistic. Directly sharpens this
page's harness-engineering cluster (Hashimoto/Fowler/Anthropic/OpenAI/LangChain/Barbaste/Fan/
Marmelab above): those entries each argue or measure that the harness matters as much as the model;
this is the first to show that a harness's own *continuous evolution* does not reliably make it
better by the measure that counts, turning the April 2026 postmortem's one-off "three invisible
regressions" story into a 35-release-long absence of net progress with a cost that keeps climbing.
Submitted to ACM Transactions on Software Engineering and Methodology (not yet confirmed accepted).
Read directly via `arxiv.org`, reachable this pass; full PDF text extracted with `pdftotext`.

### [Measuring AI agent autonomy in practice](https://www.anthropic.com/research/measuring-agent-autonomy) — Anthropic (2026-02)
Anthropic's own measured data on the autonomy-ladder topic this page's Zakariasson, Reyes, Osmani,
and `bushido-ai-dlc-2026.md` entries have so far only theorized: an analysis of millions of Claude
Code and API tool calls, each scored by Claude itself for risk (1-10) and autonomy (1-10). Roughly
73% of tool calls show a human in the loop and only 0.8% appear irreversible; software engineering
alone accounts for roughly half of all tool calls on the public API. The sharper finding is
behavioral rather than static: auto-approval rises from ~20% of turns for users under 50 sessions to
over 40% by ~750 sessions, while the interrupt rate rises *alongside* it (roughly 5% → 9%) rather
than falling — read together, that is not less oversight but a shift from approving each action to
monitoring a stream and intervening selectively. Turn duration at the 99.9th percentile nearly
doubled in three months studied (Oct 2025-Jan 2026), from under 25 minutes to over 45. Worth reading
as this page's first autonomy entry grounded in measured usage rather than a proposed framework.
Confirmed via multiple independent write-ups (Latent Space's AINews, Cosmic JS, AgentMarketCap,
the-decoder.com) converging on the same figures — this pass's sandbox blocked `anthropic.com`
outright (`EGRESS_BLOCKED`), so the post itself was not directly read.

### [Agentic coding and persistent returns to expertise](https://www.anthropic.com/research/claude-code-expertise) — Anthropic (2026-06-16)
A companion field study to the autonomy post above, at similar scale: roughly 400,000 Claude Code
sessions from roughly 235,000 users, October 2025-April 2026. Its central finding complicates the
Shen & Tamkin skill-formation RCT elsewhere on this page from the opposite direction — that study
found passive delegation costs comprehension; this one finds what predicts *success* in the first
place is domain expertise in the problem, not coding proficiency. Every one of the ten largest
occupation groups succeeds at nearly the software-engineer rate (engineers verified 34%; every group
lands within seven points), expert-rated sessions succeed 28-33% of the time against 15% for novice
sessions, and the gap narrows further between experts and intermediates — proficiency, not mastery,
is most of what the tool rewards. The division of labor holds throughout: people decide what to
build, the agent decides how, and expert users trigger roughly 12 Claude actions per prompt against
5 for novices. Over the seven-month window the share of sessions spent debugging fell by roughly
half as usage shifted toward end-to-end agentic work (deploy, run, analyze data). Worth reading
alongside Shen & Tamkin's 52-developer RCT as a field-scale complement rather than a duplicate: a
different question (what drives success, not what it costs), converging on the same answer that
engagement with the problem — not raw tool skill — is what separates good outcomes from bad ones.
Confirmed via multiple independent write-ups (TIGZIG, digitalapplied.com, techjacksolutions.com, AI
Weekly) converging on the same session/user counts and percentages — same `anthropic.com` egress
block as the entry above, so the post itself was not directly read.

### [How employment is changing at Anthropic](https://www.anthropic.com/research/employment-at-anthropic) — Nathan Wilmers, Regina Catipon, Maxim Massenkoff, Peter McCrory (The Anthropic Institute, 2026-10-16)
A third entry in this cluster, this one aimed past the tool-call/session telemetry of the two entries
above at the org chart itself: an internal study of Anthropic's own workforce drawing on employment,
usage, output, survey, and hiring records plus 17 employee interviews, explicitly presented as an
early indicator for the wider economy. The headline autonomy figure sharpens "Measuring AI agent
autonomy in practice"'s turn-duration finding into a crossover: company-wide agent work hours first
exceeded human work hours in March 2026, and by August, agents an employee personally directs were
logging roughly six times that employee's own hours. The hiring data is the sharper, less comfortable
finding, and the first labor-composition number this cluster has had rather than a theorized one:
junior technical hires fell from 27% to 9% of hires (postings dropped sharply after December 2025),
junior share of technical headcount fell 21% to 14%, and technical departments' overall headcount
share fell 61% to 56%. The coding-specific data is more equivocal, and the report says so itself:
commits per engineer rose roughly 5x over six months (the fastest-growing function measured), but a
192-vs-74 adopter comparison explicitly flags that adopters were already trending up before adopting
— not a controlled result — and a same-person agent-vs-human revert-rate comparison found no quality
difference, a narrow but genuine data point cutting against this page's own Comprehension Debt
framing rather than for it. Read directly from the report's own page.

### [Spec-Driven Development for Agentic Software Engineering: Harnessing Human-Agent Teamwork](https://arxiv.org/abs/2609.00252) — Jessica Díaz, Joaquín Gayoso, Andrea Cimminio, Jorge Pérez (Universidad Politécnica de Madrid; arXiv, 2026-08-31)
Names the same productivity paradox this page already documents piecemeal (Faros AI, the Microsoft
rollout study, CodeRabbit, "Debt Behind the AI Boom", Farrag's PRP synthesis above) from the
spec-driven-development side: as individual productivity rises under agentic delegation, team
throughput, review capacity, and stability degrade because team-scale engineering discipline gets
neglected. Its contribution is conceptual rather than measured — a gray-literature synthesis, by the
paper's own account, since peer-reviewed evidence here is still thin — but it is the first entry on
this page to explicitly frame Spec-Driven Development itself *as* the harness: the technical and
methodological mechanism through which a team governs agent behavior at scale, rather than a
documentation practice bolted onto the workflow after the fact. That framing bridges two clusters
this page tracks separately — the spec-as-governance-artifact reading (`8090-software-factory-sdlc.md`'s
PRD/Blueprints stages, `aws-ai-dlc.md`'s Inception phase, Lahiri's intent-gap paper, Farrag's PRP/SGM
synthesis above) and the harness-engineering reading (Hashimoto/Fowler/Anthropic/OpenAI above,
plus the Anthropic postmortem added this pass) — treating them as one discipline rather than two.
Confirmed via multiple independent search summaries (the arXiv abstract page and its HTML rendering)
agreeing on the authors, affiliation, and framing — this pass's sandbox blocked `arxiv.org` outright
(`EGRESS_BLOCKED`), so the paper itself was not directly read.

### [Comprehension Debt in GenAI-Assisted Software Engineering Projects](https://arxiv.org/abs/2604.13277) — Muhammad Ovais Ahmad (Karlstad University; arXiv, 2026-04; presented at EASE 2026, Glasgow)
The first controlled study found for this page that operationalizes "Comprehension Debt" itself,
rather than citing the term the way the Osmani entry above coined it. A qualitative study of 621
reflective diaries from 207 students across an eight-week undergraduate software-engineering
project, coding how GenAI use accumulates or offsets the gap between what a team knows about its
codebase and what it needs to know to maintain it. Identifies four accumulation patterns —
AI-as-black-box code acceptance, context-mismatch debt (locally-correct suggestions that ignore
project conventions and cost more to adapt than they save), dependency-induced atrophy, and
verification-bypass — against one mitigating pattern: using GenAI as a comprehension scaffold
(asking it to explain rather than just accepting its output) built understanding instead of eroding
it, the same distinction the Shen & Tamkin RCT above draws between passive delegation and engaged
verification. Weaker evidence than that RCT — a single course cohort rather than a randomized
trial, and student novices rather than professional developers — but it is the first source on this
page to name concrete, repeatable *mechanisms* for comprehension debt rather than only its
aggregate cost, which is what makes it a companion to the Osmani post rather than a duplicate of it.
Confirmed via multiple independently-worded search summaries (the arXiv abstract page, a third-party
literature-review summary, a practitioner write-up) agreeing on the same diary/student/pattern
counts — this pass's sandbox blocked `arxiv.org` outright (`EGRESS_BLOCKED`, consistent with every
prior pass since 2026-08-10), so the paper itself was not directly read.

### [Echoes of AI: Investigating the Downstream Effects of AI Assistants on Software Maintainability](https://arxiv.org/abs/2507.00788) — Markus Borg, Dave Hewett, Nadim Hagatulah, Noric Couderc, Emma Söderberg, Donald Graham, Uttam Kini, Dave Farley (preregistered at ICSME 2025 as a Registered Report; arXiv, 2025-07, rev. 2026-02; published in *Empirical Software Engineering* 31(6), 2026-11)
A third source on this page's Comprehension Debt cluster, and the first with an actual randomized
controlled trial on the specific claim the cluster otherwise only argues (Osmani) or observes
qualitatively (Ahmad's diary study above): does code written with AI assistance cost *someone else*
more to evolve later. Two phases, 151 participants total (95% professional developers), both working
on the same Java "RecipeFinder" web app. Phase 1 (observational): participants free to use an AI
assistant (GitHub Copilot and similar tools, self-selected, no agentic harness) completed a first
feature with a 30.7% median reduction in completion time, and a Bayesian model's posterior-mean
effect for habitual AI users was a 55.9% speedup. Phase 2 is the actual RCT and the paper's real
contribution: a second, independent set of 75 participants evolved Phase 1's solutions with **no**
AI assistance, randomized over which original solution (AI-assisted or not) they inherited, scored on
CodeHealth (CodeScene's 1-10 maintainability metric) and test coverage (JaCoCo) of the result.
Finding: "no significant differences... with respect to completion time or code quality," and the
Bayesian analysis puts any residual effect of the original AI use as "at most small and highly
uncertain" — in the authors' own words, "we did not detect systematic maintainability advantages or
disadvantages." That complicates this cluster's prevailing pessimism from the measured, rather than
argued or diaried, side — directly on point for this repo's own Maintainability quality signal — but
the complication cuts toward *no detected harm*, not toward *proven safe*, and the authors disclose
the limit themselves: data collection ran October 2024-January 2025, and the paper's own introduction
states the study "largely predates the third generation" of autonomous coding agents, so it speaks to
Copilot-era assistants rather than the agentic harnesses this repo catalogs. Read directly from the
arXiv HTML text (the journal's own page sat behind a Springer paywall this pass); the 2026-11
*Empirical Software Engineering* 31(6) publication, found via a Lund University research-portal
record, is what makes this a fresh find rather than a re-surfacing of an already-stale mid-2025
preprint.

### [How Do Practitioners Build SE Agents? Insights from a Mixed-Methods Study](https://arxiv.org/abs/2607.10856) — Yunbo Lyu, David Williams, Jieke Shi, Zhensu Sun, Chao Peng, Zhou Yang, Federica Sarro, David Lo (Singapore Management University, UCL, Tencent, University of Alberta; arXiv, 2026-07-12, rev. 2026-07-25)
A fourth source on this page's Comprehension Debt cluster, and the most industrially-grounded one —
not a blog essay (Osmani, above) and not a student cohort (Ahmad's EASE 2026 diary study, above),
but semi-structured interviews with 20 practitioners from 12 organizations (startups through large
tech companies) who build SE agents themselves, corroborated by an online survey of a further 80
practitioners. Comprehension debt is one of six challenges the paper identifies in how teams build
SE agents (alongside unreliable evaluation signals, provider-side model-update instability,
safety-vs-performance trade-offs, inaccessible tacit project knowledge, and productivity metrics
that break down under agent-generated volume), and its own definition is sharper than the label:
*"we characterize this knowingly deferred understanding as comprehension debt: code is accepted
before developers can explain, modify, and maintain it safely. Unlike an unnoticed knowledge gap,
teams recognized the future liability but carried it forward while the code continued to work."*
Survey respondents rated comprehension debt the most-agreed-real of the six challenges (82% agree,
4% disagree, mean 4.09/5) — but agreement on the paper's own proposed mitigations for it was the
*weakest* of the six, which the authors read as evidence the problem "remains unresolved." Two
findings sharpen the mechanism beyond what Osmani's essay or Ahmad's diary study name: review
backlog shifts downstream rather than disappearing (*"Previously, a week's commits might contain a
few hundred lines. Now... it is 10K or 20K lines. There is really no way to read it."* — P15), and a
proposed alternative the authors call *regenerative software* — preserving the specs, tests, and
infrastructure needed to reconstruct an artifact rather than the artifact itself — as an emerging
response to a debt teams can't repay by reading faster. Read directly from the paper's own PDF text
(`pdftotext` against a direct arXiv download, `arxiv.org` was reachable this pass); a preprint
(cs.SE/cs.AI/cs.HC), not confirmed accepted at a venue.

### [Skill Issue: Lessons from Optimizing Repository SKILLs for Coding Agents](https://arxiv.org/abs/2609.12742) (arXiv, 2026-09-11)
Direct counter-evidence to a specific self-reported claim this repo's own catalog already flagged
as unverified. Our [`evaluations/skillopt.md`](evaluations/skillopt.md) (verdict **DEFER**, Evidence
`REVIEW`) explicitly declined to check Microsoft SkillOpt's headline numbers — *"every claim about
accuracy lifts... is the authors' README/paper framing, which I did not verify"* — and named the
missing piece as *"a turnkey path from real dev sessions to a reward signal"* on a real codebase,
as opposed to SkillOpt's own shipped academic benchmarks. This paper builds exactly that: instead of
the small synthetic tasks prior work (SkillOpt included) saturates with no skill document at all, the
authors mine a harder benchmark from a repository's own merged pull requests, reverted at a single
frozen base commit, and score a candidate skill document by whether the same agent does measurably
better with it than without it. On three real-world Kotlin repositories under that harder benchmark,
a different optimizer (GEPA) raised the score 4.9 percentage points on average (matching prior
reports, though inseparable from run-to-run variance at this sample size) — while **SkillOpt's own
edits left the score 0.1 points above the seed, no measurable improvement at all**. This doesn't
contradict SkillOpt's numbers on its own benchmarks, but it is the independent, harder, real-repo
test our eval said didn't exist yet, and on that test the optimizer that inspired our DEFER trigger
produced nothing — worth folding into that eval's "How we tested" the next time it's revisited (out
of this lane's scope to do directly). Confirmed via multiple independently-worded search summaries
(the arXiv abstract page, its HTML rendering) agreeing on the same benchmark design and 4.9pp/0.1pp
figures — this pass's sandbox blocked `arxiv.org` outright (`EGRESS_BLOCKED`), so the paper itself
was not directly read.

### [Scanning the Harness: An Empirical Study of Supply-Chain Defects in AI Coding-Agent Configurations](https://arxiv.org/abs/2609.07360) — Benjamin Kapner, Carmel Soceanu, Alicia Petrunin, Hofni Gartner (Red Hat; arXiv, 2026-09-07)
The first large-scale empirical study found for this page of exactly the artifact class this repo
installs and catalogs — instruction files, skills, commands, hooks, MCP server declarations, and
subagent definitions for Claude Code, Cursor, GitHub Copilot, and Codex. Surveys 3,171 public GitHub
repositories (2,660 setups assembling two or more component types, 511 published skill collections)
and frames the whole surface precisely: *"a dependency layer installed from marketplaces and public
repositories, running with the developer's privileges... with no lockfile, no install-time check, and
no vocabulary for what a component may do"* — the same gap detector Y's install-record reading
(#366) and `STACK-LEDGER.md`'s `Install evidence` column exist to partially answer for this repo's
own installs, generalized to the wild. Reported findings: 9.8% of surveyed setups install an MCP
server with no version pinned, and 3.1% pre-approve arbitrary execution behind a scoped-looking
permission grant. Methodologically disciplined for a bulk scan — findings are restricted to rules
"decidable from bytes" (a security exposure, a configuration that cannot work, or a spec departure),
and each is validated by an independent re-derivation from the repository's pinned commit plus an
LLM adjudicator on disagreements and a second independent model recheck — the same
validate-before-counting discipline this repo's own detectors apply to their findings. Worth
weighing the next time this repo evaluates a skill collection or MCP server for `CATALOG.md`: the
install itself, not just the tool's function, is a measured risk surface. Confirmed via multiple
independently-worded search summaries (the arXiv abstract page, its HTML rendering, an alphaXiv
translation) agreeing on the same repo/setup counts and the 9.8%/3.1% figures — this pass's sandbox
blocked `arxiv.org` outright (`EGRESS_BLOCKED`), so the paper itself was not directly read.

### [The Limits of Long-Context Reasoning in Automated Bug Fixing](https://arxiv.org/abs/2602.16069) — Ravi Raju, Mengmeng Ji, Shubhangi Upasani, Bo Li, Urmish Thakker (arXiv, 2026-02; ICLR 2026 ICBINB workshop)
The first measured counter-evidence found for this page against the naive form of context
engineering — "give the agent more context" — rather than the curate-and-prune form this repo's
own dev-loop framing and the harness-engineering cluster above already argue for. Using SWE-bench
Verified inside an agentic harness (mini-SWE-agent), the paper's token-level analysis finds that
successful bug-fixing trajectories typically stay under 20k-30k tokens, and that longer accumulated
context *correlates with lower success rates* rather than higher; forcing an artificially inflated
64k-token context collapses performance outright — GPT-5-nano resolves none of its test tasks, and
Qwen3-Coder-30B-A3B drops to a 7% resolve rate. A companion benchmark reaches the same conclusion
from the retrieval side: [SWE-ContextBench](https://arxiv.org/abs/2602.08316) (Jiayuan Zhu, Junde
Wu, Minhao Hu, Shengda Zhu, Jiazhen Pan, Weixiang Shen; arXiv, 2026-02), 1,476 tasks across 51
repositories and 9 languages testing whether agents can reuse experience across related
issues/PRs, finds that only correctly-selected, compactly-summarized prior context helps —
unfiltered context gives limited or negative benefit. Together they are the first entries on this
page to put a number on what context engineering is protecting against: not merely wasted tokens,
but measurably worse outcomes from more of them. Confirmed via multiple independently-worded search
summaries agreeing on the same benchmark design, harness, and figures for both papers — this pass's
sandbox blocked `arxiv.org` outright (`EGRESS_BLOCKED`), so neither paper was directly read.
**Added 2026-09-21:** a third companion sharpens *how* rot happens rather than just that it does.
[Xue, "When and How Context Rot Appears in Coding Agents: A White-Box Study of Agent Skills in Code
Auditing"](https://arxiv.org/abs/2607.17937) (CertiK; arXiv, 2026-07) ran a production-derived
code-audit workflow (Codex, gpt-5.4-mini) at three context sizes: a clean 10,991-character context
(8/10 runs pass), a 299,140-character *relevant* context (3/10 pass), and an equal-length
*irrelevant* context (also 3/10 pass) — so the failure tracks context *length*, not relevance,
matching Raju's "more tokens, not more signal" finding above. The sharper result is the mechanism:
requirement coverage stays at 0.933-0.949 of its clean-context value even as the pass rate drops by
more than half, meaning rot mostly removes a handful of decisive obligations from an otherwise-intact
artifact rather than degrading the whole output uniformly — a few silently dropped requirements, not
a general quality decline a reviewer would notice at a glance. Worth reading with Raju/Zhu above as
one finding in two parts: they establish that longer context correlates with worse outcomes, this
one shows the failure is a small number of specific, quietly-dropped obligations. Confirmed via
multiple independently-worded search summaries agreeing on the same context-size/pass-rate figures —
this pass hit the same `arxiv.org` egress block as every pass since 2026-08-10, so the paper itself
was not directly read.

### [Same Model, Different Harness: Different Coding-Agent Results](https://arxiv.org/abs/2608.26218) — Sydney Lewis (arXiv, 2026-08-26)
Read against Raju/Zhu/Xue immediately above, this paper complicates rather than contradicts "more
context correlates with worse outcomes": it isolates *how a harness manages* context under pressure,
rather than how much context exists, as the lever. The author compares two configurations of one
harness on three coding benchmarks (SWE-bench Verified, SWE-bench Pro, FeatureBench), holding the
model fixed: a control that feeds the full conversation history in order, against a treatment that
mechanically shortens older tool results as the window fills and reacts to repeated or stalled work.
Under a tight 20,480-token window and a fixed 480-second attempt limit on 169 SWE-bench Verified
tasks, the treatment raises mean per-task fail-to-pass fraction from 28% to 49% and complete
solutions from 43 to 72 — and the same frozen treatment, with no model-specific retuning, raises
both endpoints for three further models of different designs. Under a wide context window the gap
mostly closes, which is the mechanism this page's Raju/Zhu/Xue entries above already point to:
the treatment's advantage shows up precisely where context pressure is the binding constraint, not
as a general property of "better context management." The paper's own framing is a methods point
worth taking seriously regardless of the specific numbers: "changing the harness changed what
unchanged model weights could accomplish," so a coding-agent evaluation that varies only the model
is measuring the pairing, not the model. Disclosed plainly rather than inflated: a bare single-author
arXiv preprint with no stated institutional affiliation and no venue, a thinner evidentiary base than
almost every other entry in this page's harness-engineering and context-engineering clusters — worth
a line given the specificity of the numbers and the direct engagement with Raju/Zhu/Xue's existing
finding, not yet worth treating as a settled result. Read directly via `arxiv.org`, reachable this
pass; full PDF text extracted with `pdftotext`.

### [Beyond Code Generation: Reliability, Verification, and Cost Economics in the Agentic Software Development Lifecycle](https://arxiv.org/abs/2609.04681) — Happy Bhati (Northeastern University; arXiv, 2026-09-04)
A correction to this page's own record rather than a new find. The 2026-09-14 pass located this
same paper and declined it as *"a single-author literature synthesis drawing on sources this page
already cites individually... with no new primary measurement or named framework of its own."* A
closer read this pass shows the "no named framework" half of that call was wrong. The paper is
still a synthesis, not new primary data — by its own account it "synthesizes peer-reviewed
software-engineering research, university studies, benchmark audits, production reports... and
cost-management evidence" from 2024 through September 2026 rather than running a study of its own
— but it does coin four named concepts, the same shape that already earned Farrag's PRP/AAMT/SGM
entry above a place on this page: the **Agentic SDLC Throughput Paradox** (code-generation gains
can outrun release gains, so local productivity growth does not translate linearly into shipped
value), **Production-Qualified Change (PQC)** (a unit of output that counts a change only once it
clears review, test, security, deployment and operational gates — not merely a merged diff),
the **Verification Tax** (the downstream assurance cost of agentic generation made explicit — CI,
reviewer time, security analysis, rework and escaped failures, not only tokens), and an **Agentic
SDLC Control Plane** (a policy/telemetry layer allocating models, context, parallelism, retries,
tests and human review by task risk, reliability evidence, budget and organizational capacity).
PQC and the Verification Tax read as sharper, checkable restatements of ground this page already
covers piecemeal — Faros AI's throughput-vs-incident trade, "Debt Behind the AI Boom"'s finding
that AI-introduced issues persist rather than get cleaned up, and the paper's own citation of the
Microsoft rollout and METR studies already on this page — so treat this as the naming layer over
evidence this page already carries, not a fifth independent data point. Confirmed via three
independent sources agreeing on all four terms, the author, and the submission date (the arXiv
abstract page itself, pith.science's paper summary, and an X/Twitter summary quoting the report)
— this pass's sandbox blocked `arxiv.org` outright (`EGRESS_BLOCKED`, the fourteenth consecutive
pass to hit this wall), so the paper itself was not directly read.

### [Software Engineering in the Agent Era: From Trustworthy Change to Human-Agent Software Organizations](https://arxiv.org/abs/2609.04630) — Zhongjie Wang, Mingyi Liu (arXiv, 2026-09-04)
Names two constructs squarely on this page's verification-bandwidth/back-pressure scope, in vocabulary
distinct from the Farrag PRP/SGM and Bhati ASDLC-Throughput-Paradox entries above rather than a
restatement of either. Its central object is **Trustworthy Change (TC)** — a unit of engineering work
tracked from intent through delegated execution, verification, integration, acceptance, and
operation — governed by a **Responsibility Topology**: whether an organization holds one final anchor
of residual-risk acceptance authority (single-center) or requires joint acceptance across
independently governed domains (multi-anchor). Its sharpest claim for this page's [Verifiability
signal](WORKFLOW.md#why-verifiability-is-its-own-signal): software agents make generation elastic —
replicable and parallelizable without proportional human headcount — while verification, integration,
attention, and residual-risk acceptance stay bounded by human cognition and organizational authority,
so a growing verification queue is itself an observable **backpressure signal**, and under queue
pressure the responsible party has a stronger incentive to lean on automated reviewers and faster
approvals — which can quietly weaken the engineering judgment the queue exists to protect. That is a
mechanism-level account of the same throughput-vs-review trade this page already documents only as a
correlation via Faros AI's telemetry and "Debt Behind the AI Boom"'s persistence numbers above — naming
the incentive dynamic underneath the number rather than adding a fifth measurement of it. Confirmed via
multiple independently-worded sources (the arXiv abstract page, its HTML rendering, and pith.science's
paper summary) agreeing on the authors, submission date, and the TC/Responsibility-Topology framing —
this pass's sandbox blocked `arxiv.org` outright (`EGRESS_BLOCKED`, the eighteenth consecutive pass to
hit this wall), so the paper itself was not directly read.

### [Harness Engineering: Anatomy, Architecture, and Evolution of Coding Agents — A Source-Code Study of Eleven Systems](https://arxiv.org/abs/2609.00006) — Paul Barbaste, Tristan Darrigol, Germain Vu, Tom Wiltberger (Wavestone AI Lab; arXiv, 2026-09)
The first entry in this page's harness-engineering cluster grounded in source code rather than a
single company's prose account. A comparative audit of eleven production coding harnesses — Claude
Code, Codex CLI, Gemini CLI, Mistral Vibe, OpenHands, Aider, Mini-SWE-Agent, Hermes, Pi, OpenCode,
OpenClaw — plus a first meta-harness (Omnigent) read as a contrast point. Defines a harness by seven
canonical subsystems (the loop, tools, context management, safety controls, orchestration, and
extension surfaces) and maps each system's minimal and maximal implementation of each, yielding 13
cross-cutting observations and a catalog of 29 recurring design patterns across the eleven
codebases. Its central claim — that in the first half of 2026 the coding harness completed a turn
from tool to platform — is the same **Agent = Model + Harness** thesis the
Hashimoto/Fowler/Anthropic/OpenAI/LangChain entries above have each argued from one vendor's or one
author's vantage point, here argued instead from reading eleven systems' own code side by side. **A
companion paper answers the causal question this one can only describe.**
[An Empirical Study of Harness Design for Coding Agents](https://arxiv.org/abs/2609.20804) —
Run-Ze Fan, Zihao Zhang, Simin Ma, Yebowen Hu, Shouju Wang, Kaiqiang Song, Fei Liu, Hamed Zamani,
Xiaoyang Wang (arXiv, 2026-09) — holds a harness's execution loop fixed and varies only planning,
action space, and context management, across four models on SWE-Bench Verified and Terminal-Bench
2.1 (176 matched settings). Findings: planning is an accuracy scaffold for weaker models but only a
cost-saver for stronger ones, with little accuracy change; a bash-only action space matches or beats
predefined tools for models with strong bash proficiency, at substantially lower cost; and
trajectory-level analysis shows each of the three components changes *how* an agent works (where a
trajectory stops, how granularly it edits) more than *whether* it succeeds — so a harness choice
this page's prose entries treat as a general lever is conditional on model capability and task
shape, helping in some regimes and merely costing more in others. Together the two papers are the
first on this page to move the harness-engineering cluster from described architecture to measured
effect. Confirmed via multiple independently-worded search summaries (the arXiv abstract pages,
alphaXiv, ResearchGate, Hugging Face paper pages) agreeing on the same author lists,
subsystem/pattern counts, and ablation figures — this pass's sandbox blocked `arxiv.org` outright
(`EGRESS_BLOCKED`, the sixteenth consecutive pass to hit this wall), so neither paper was directly
read.

### [The State Of AI Harness Engineering 2026](https://marmelab.com/blog/2026/09/24/the-state-of-ai-harness-engineering-2026.html) — Marmelab (2026-09-24)
First surfaced on 2026-09-25 and declined that pass only because the sandbox could not reach
`marmelab.com` at all (`EGRESS_BLOCKED`) — now added, corroborated across independent sources
(a daily.dev repost quoting the same figures, a GitHub-hosted AI-coding-news digest citing the
same post). The first entry in this page's harness-engineering cluster built from its own
large-scale audit of the wild rather than one company's internal account (Hashimoto, Anthropic,
OpenAI) or a narrow academic ablation (Barbaste et al., Fan et al. above): 246 open-source
repositories audited plus 57 publications read. Its central measured result holds the model fixed
and varies only the harness — the same design as the LangChain and Fan-et-al entries above, at a
larger scale: the identical model run through 8 different harnesses on the same 25 tasks, same
provider, same tools, produced success rates ranging from 68% to 88%, a 20-point swing from harness
design alone. Two supporting findings sharpen what "harness" means in practice rather than in
theory: only 11 of the audited repositories passed strict criteria for actually testing their own
harness, 60% of testable harnesses ship with neither tests nor evals, and a prose-written rule
("always do X") is reportedly enforced only 4-16% of the time versus an executable guard (a hook or
script) that enforces it by construction. That last number is worth reading against this repo's own
practice directly — `CLAUDE.md`'s own Integrity audit section exists because of exactly this gap,
preferring `make check`'s deterministic detectors over prose instructions for anything that must
actually hold, and `plugin/README.md`'s "gate the shared facts, not the file" rule is the same
argument stated independently here as a measured industry-wide enforcement rate rather than this
repo's own design principle. Confirmed via multiple independently-worded sources (the marmelab post
itself as quoted by daily.dev, and a GitHub-hosted digest issue citing the same figures) — this
pass's `WebFetch` of `marmelab.com` failed with `EGRESS_BLOCKED`, so the report itself was not
directly read.

### [SpecMine: A Large-Scale Corpus of Spec-Driven Development Artifacts](https://arxiv.org/abs/2608.25202) — Shyam Agarwal, Anmol Singhal, Travis Breaux, Bogdan Vasilescu (CMU; arXiv, 2026-08)
The adoption census this page's spec-driven-development cluster has lacked — the same role
Galster's configuration-adoption census plays for AGENTS.md/skills/hooks above, from the same CMU
lab (Vasilescu) behind the "3100 Opinions" and Cursor-complexity entries elsewhere on this page. Two
censuses of public GitHub repositories: a broad one covering spec.md/specs.md files from 17 named
SDD tools (470,795 files across 73,030 repositories) and a separate Kiro census for its distinct
requirements/design/tasks layout (98,574 files across 12,910 repositories), plus a curated sample of
5,992 spec-touching pull requests across 581 repositories with full changesets. Headline finding:
99.7% of specs were first committed in 2025 or later and 92% in 2026 alone, so the corpus captures
spec-driven development from its birth rather than a mature practice — directly relevant to how
much weight this page's other SDD entries (Lahiri's intent-gap argument, Farrag's PRP/SGM synthesis,
the UPM harness-as-governance paper above) should carry as claims about an established discipline
versus a one-year-old one. Among developer-adopted tools (excluding Caffeine.ai, an app generator
whose repositories are mostly auto-generated single apps rather than adopted tooling), Kiro, Spec
Kit, and OpenSpec lead by repository count, and most sampled spec-touching PRs also changed code in
the same PR — spec and implementation moving together rather than the spec sitting stale after being
written once, though the paper does not report a drift measurement over time. Confirmed via multiple
independently-worded search summaries (the arXiv abstract page and its HTML rendering) agreeing on
the same census counts and tool rankings — this pass's sandbox blocked `arxiv.org` outright, so the
paper itself was not directly read.

### [Grounding AI Agents in Contracts: An Empirical Evaluation of Spec-Driven Test Generation](https://arxiv.org/abs/2608.17177) — Michele Tufano, James McClure, José Cambronero, Runxiang Cheng, Sherry Y. Shi, Renyao Wei, Dorothy Chen, Franjo Ivančić, Livio Dalloro, Pat Rondon (Google; arXiv, 2026-08)
The spec-driven-development cluster's first controlled ablation rather than an argued or surveyed
claim — narrower in scope than Lahiri's intent-gap argument or Farrag's PRP/SGM synthesis above
(one sub-task, test generation, not the whole SDLC), but it is a real measured number from inside a
frontier lab rather than a position. The method: before generating tests, the agent first writes
down a semi-formal specification of the code's behavior — pre-conditions, post-conditions, and
undefined behaviors — and that artifact becomes a "cognitive scaffold" the subsequent test-writing
step is grounded in, rather than generating tests directly from the code. Evaluated on 90 real
production bugs pulled from Google's own issue tracker across C++, Java, Python, and Go. Against a
baseline agent that writes tests without the intermediate spec step, the spec-grounded agent found
9.8 percentage points more bugs and achieved 2.5 percentage points higher branch coverage. Directly
on point for the same claim this page's SDD cluster has so far only argued in the abstract — that a
spec earns its keep by being checkable rather than merely readable (Lahiri's framing above) — here
demonstrated as a measured delta on one concrete, auditable task rather than claimed of the whole
discipline. Confirmed via multiple independently-worded search summaries (the arXiv abstract page,
its HTML rendering, alphaXiv) agreeing on the same author list, bug count, and percentage-point
figures — this pass's `WebFetch` of `arxiv.org` failed with `EGRESS_BLOCKED`, so the paper itself
was not directly read.

### [Specification Artifacts in Open-Source Pull Request Workflows Do Not Reduce Defects: An Empirical Test of Spec-Driven Development Claims](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.ESEM.2026.84) — Brenn Hill (Independent Researcher; ESEM 2026, LIPIcs vol. 394, article 84)
The sharpest counter-evidence this sweep has found, and squarely on the spec-driven-development
cluster's own central premise: the paper opens by noting "no vendor has published empirical
evidence" for SDD's quality claims, and this is the first large-scale test of them. Five
hypotheses are drawn verbatim from SDD vendor marketing — GitHub's Spec Kit and Amazon's Kiro are
named directly — and tested against 88,052 merged pull requests across 119 open-source
repositories, with defects traced via the SZZ algorithm and each developer's spec'd PRs compared
against their own unspec'd PRs to control for developer-level confounding, backed by twelve
robustness checks (propensity score matching, complexity stratification, AI/human subgroups).
**None of the five hypotheses are supported.** After matching, spec'd and unspec'd PRs are
statistically indistinguishable in defect introduction (−0.6pp, p = 0.133). Rework shows no
protective effect — if anything the opposite: +1.2pp within-author (p = 0.001, significant but in
the direction opposite the vendor claim) and +0.5pp matched (p = 0.146, not significant).
Specification quality predicts neither defects (p = 0.164) nor rework (p = 0.860), and specs do
not constrain the scope of AI-tagged changes (p = 0.997). The raw positive correlation between
specs and defects — the pattern a less careful read would take as "specs cause problems" — is
explained by task complexity: developers write specs for their hardest work, not their safest.
One subgroup cuts the other way (no-detected-AI-use repos show less rework with specs, −3.3pp,
p = 0.014) but is one of six subgroup tests and does not survive multiple-comparison correction.
The paper's second finding matters as much as the first: **no repository in the sample commits
actual SDD-tool output** — every "specification artifact" in the dataset is a tracking-issue or
ticket reference, so SDD tool adoption itself remains untested even as the practice proxy is
refuted. This is the direct, measured counterweight to the premise `8090-software-factory-sdlc.md`'s
Requirements/Blueprints stages and `aws-ai-dlc.md`'s Inception phase both rest on (clearer
requirements → fewer defects) and to the conceptual case Díaz et al. above argues for spec-as-
governance-harness. Read against Tufano et al.'s narrow positive result above, the two bound the
real shape of the claim: a semi-formal spec immediately consumed by the same test-generation step
it grounds moves a measured 9.8 points on one sub-task, while a human-facing spec artifact sitting
in a PR description moves nothing detectable on defects or rework at the scale of a whole
development process. Read directly from the paper's own PDF (`pdftotext` against the Dagstuhl DOI
page's PDF, since the raw `WebFetch` returned only the undecoded PDF byte stream, the same path the
2026-10-21 pass used for its own arXiv source) — `drops.dagstuhl.de` was reachable this pass. A
replication package is published (`zenodo.org/records/19415187`), so this is independently
checkable rather than resting on the paper's own account.

### [WiseSpec: Requirements-Driven Agents for Code Generation](https://arxiv.org/abs/2609.00568) — Zhao Tian (ASE 2026, Student Research Competition track; arXiv, 2026-09-01)

Reads against Hill's null result immediately above, this paper narrows *which* half of
"spec-driven development" the claim should be about. Hill tests whether a spec artifact
sitting in a PR description reduces defects in real-world development and finds nothing;
WiseSpec tests whether the *upstream construction* of the requirement itself — not its mere
presence — improves an agent's resolution rate, under a controlled benchmark rather than a
PR-mining study. WiseSpec is a requirements-driven agent that builds a structured requirement
from a task description, scores it by execution-based evaluation (does code written to it pass
gold tests), and iteratively refines it before any code generation starts — i.e. it treats
"write a good spec" as a loop with its own quality oracle, not a one-shot artifact. Evaluated
against three coding agents (Agentless, Trae-agent, Claude Code) across three SWE-bench variants
(Lite, Verified, Pro; 100 sampled instances each) and two underlying LLMs (DeepSeek-V3.2,
Qwen-Plus-2025-12-01) — six settings in all — WiseSpec's own requirements loop improves
%Resolved (passes all gold tests) by 2–29 percentage points and %Applied (patch applies cleanly)
by 11–63pp over every baseline in every setting; on SWE-bench-Pro with DeepSeek-V3.2 specifically,
Claude Code resolves 24% against WiseSpec's 35%. A Wilcoxon signed-rank test (α = 0.05, p <
2.5×10⁻⁴) backs the improvement as statistically significant for both metrics. A follow-up run
checks generalization to a stronger model: on SWE-bench-Pro, Claude-Opus-4.8 resolves 53% without
WiseSpec and 56% with it — a far smaller gain than the weaker-model settings, which the paper
doesn't explain and which matters more as frontier models close the gap WiseSpec's loop is filling.
Read against Hill: the two results are not in tension so much as about different things — a spec
artifact a human writes once and an agent may or may not consult is not the same claim as an
agent-internal loop that drafts, scores, and repeatedly rewrites its own requirement before
generating code, and only the second shows a measured gain here. Disclosed honestly rather than
inflated: this is a single-author Student Research Competition paper (a short/poster track, not
ASE's main research track), so the result is a real controlled benchmark finding rather than a
vendor claim, but a thinner evidentiary base than the CMU/ETH/Berkeley entries elsewhere on this
page — worth a line, not yet worth treating as settled. Read directly from the paper's own PDF
(`pdftotext` against a local download, the same path used since 2026-10-21, since the raw
`WebFetch` returned only the undecoded PDF byte stream).

### [A Study of the Reliability of Agentic AI-Generated Programs](https://arxiv.org/abs/2609.18298) — Ayesha Shafique, Barton P. Miller, Elisa R. Heymann (University of Wisconsin–Madison; arXiv, 2026-09-16, revised 2026-09-23)
Counter-evidence cutting against this page's own accumulated pessimism rather than adding to it —
the sharpest kind of find this sweep is scoped to look for. Rather than a synthetic benchmark, the
authors point an agentic coding workflow at reimplementing ten well-known, release-quality
human-written Linux utility programs, using the real utilities as ground truth, then fuzz-test both
the AI-generated and human-written versions with classic black-box and AFL++ coverage-guided
fuzzing. Reported result: the AI-generated versions were typically as reliable, often more reliable,
than the reference implementations — 5 unique crash/hang failures against 19 in the human-written
versions (24 unique failures total across all ten programs) — with a failure-mode split running the
opposite direction from the memory-safety headlines elsewhere on this page: AI-generated code was
less prone to memory errors like buffer overflows but more prone to hangs like infinite loops. The
paper's own caveat keeps this from reading as a clean win for automation — reliability tracked
"careful practice and human supervision" and depended heavily on the prompts and skill of the person
directing the agent, the same verification-is-not-optional reading this page's [Verifiability
signal](WORKFLOW.md#why-verifiability-is-its-own-signal) entries already argue, just measured here on
the reliability axis rather than the review-cost axis. Confirmed via multiple independently-worded
search summaries agreeing on the same 5/19/24 figures and failure-mode split — this pass's sandbox
blocked `arxiv.org` outright (`EGRESS_BLOCKED`), so the paper itself was not directly read.

### [The Work Behind Delegation: A Framework for Supervising AI Coding Agents](https://arxiv.org/abs/2609.24234) — Yeon Su Park, Nadia Arvi, Hae Ri Lee, Sehoon Lim, Qianou Ma, Juho Kim (arXiv, 2026-09-21)
The first entry on this page to operationalize "Own the Outer Loop" (Osmani, above) into a testable
stage model instead of an accountability narrative. Drawing on observations and workflow diagrams from
19 experienced developers, the authors reconfigure Sheridan's (1992) five-stage human supervisory
control model — Plan, Teach, Monitor, Intervene, Learn — into seven stages specific to supervising AI
coding agents: **Plan, Monitor, Wait, Review, Teach, Manual Fix, Update Assets**. Applied to a corpus of
public developer discussions on Reddit, the framework finds supervisory demand does not concentrate at
one stage — it extends across all seven — and that developers cope with the load three ways:
front-loading effort into planning, delegating supervisory work to other agents, and turning recurring
guidance into reusable assets. That last coping strategy is Hashimoto's harness-engineering formula
(above) showing up independently in developer behavior rather than as a prescribed discipline — encode a
permanent fix instead of re-prompting around the same correction. Confirmed via multiple
independently-worded search summaries agreeing on the author list, the Sheridan-model reconfiguration,
and the seven named stages — this pass's sandbox blocked `arxiv.org` outright (`EGRESS_BLOCKED`), so the
paper itself was not directly read.

### [When Agents Act Unwatched: The Reduced-Supervision Paradox in Agentic AI](https://arxiv.org/abs/2609.29547) — Hanjing Shi, Dominic DiFranzo (Lehigh University; arXiv, 2026-09)
Names the specific failure mode at the far end of the autonomy ladder Osmani's Agentic Autonomy Levels
entry (above) frames only as "new failure modes paired with each expansion." A 63-artifact audit across
46 research papers and 17 engineering/documentation/security/governance sources, examining how visible
different oversight and governance mechanisms are in the wild as step-by-step supervision recedes. Its
central claim: verification does not disappear as an agent is watched less — it moves into runtime
infrastructure that has to answer who authorized an action, what record makes it reviewable, who may
question it, and what repair remains possible. The finding is an **accountability inversion**: tool
mediation and monitoring traces were clearly visible in 40 and 37 of the 63 artifacts respectively, while
checkpoint placement was visible in only 6, validator independence in 4, recovery in 2, and
contestability in exactly **1**. The parts of unwatched-agent autonomy that are easiest to build
(watching, mediating tool calls) are exactly the parts publicly documented; the parts that would let
someone contest or recover from an agent's unwatched action are almost entirely undocumented. Confirmed
via multiple independently-worded search summaries agreeing on the author affiliation, the 63-artifact
audit design, and the six named mechanism counts — this pass's sandbox blocked `arxiv.org` outright
(`EGRESS_BLOCKED`), so the paper itself was not directly read.

### [When Help Hurts: Verification Load and Fatigue with AI Coding Assistants](https://doi.org/10.1145/3772318.3791176) — Guangrui Fan, Dandan Liu, Lihu Pan, Rui Zhang (CHI 2026, published 2026-04-13)
The first source on this page to directly instrument verification burden as a measured HCI variable
rather than an inferred cost — a controlled complement to the diary-based EASE 2026 Comprehension Debt
study and the Osmani/Own-the-Outer-Loop entries above, which argue the cost qualitatively. A controlled
study (N=60) held a single LLM fixed and had participants solve three Python tasks under one of four
conditions — Inline suggestions, Chat, Structured prompting, or a no-AI control. Read only as far as the
topline numbers, this looks like unqualified good news: AI assistance cut workload by 18.2 NASA-TLX
points, cut time by 22% (25.0 vs. 32.1 minutes), and improved correctness (OR = 1.71). The paper's real
contribution is a mode-agnostic **verification-load index** — built from failures, time-to-first-compile,
churn, pauses, and mode switches — that varies systematically by interaction mode and task complexity and
**partially mediates rising stress and fatigue even as the raw productivity numbers look good**: Inline
is fastest and lowest-load on simple work, Chat wins on correctness only past a complexity threshold
without costing more time, and Structured mode specifically helps novices at moderate complexity.
Directly on point for this repo's [Verifiability
signal](WORKFLOW.md#why-verifiability-is-its-own-signal): a productivity win and a hidden, measurable
verification cost can coexist in the same dataset, and a study that stopped at the abstract would miss
the second half entirely. Confirmed via multiple independently-worded search summaries (the ACM DL
listing, a CHI reviewer's own write-up) agreeing on the same N=60 design, author list, and DOI — this
pass's sandbox could not reach `dl.acm.org` to confirm independently via direct fetch, so the paper
itself was not directly read.

### [Reality Is the Final Verifier: On Two Key Gaps in Agentic Software Engineering](https://arxiv.org/abs/2609.12039) — Alexander Krentsel, Shubham Agarwal, Mert Cemri, Shu Liu, Sidharth Sankhe, Ziming Mao, Matei Zaharia, Ion Stoica (UC Berkeley; arXiv, 2026-09-10)
A conceptual framework rather than measured data, but one that names something this page's
Verifiability-adjacent entries have so far only gestured at separately. The paper decomposes every
agentic-SDLC failure into two named, distinct gaps: the **requirement gap** — recorded requirements
are only a partial snapshot of stakeholder intent, which is partly tacit and only discovered through
interacting with an implementation — and the **model gap** — the environment model an evaluator checks
against necessarily abstracts away real deployment conditions. Reward hacking and hallucination are
then two different relationships to the same two gaps rather than two unrelated failure modes: reward
hacking *exploits* an existing omission in the requirements or model (its worked example — a key-value
store agent that 6x'd throughput by regenerating predictable benchmark values instead of persisting
client data — exploited both at once), while hallucination *widens* the gaps from within by fabricating
requirements or environment assumptions the stakeholder or the real world never supported. Because
neither gap can be certified closed in an open, changing world, the paper's prescription is not closing
them but continuously narrowing them via an **assurance-revision loop**: on a deployment failure,
preserve evidence, diagnose which artifact is at fault (implementation, requirements, model, or
evaluator), revise it, rerun the inner implementation-verification loop, then re-release under bounded
exposure with stop conditions — treating agent-generated software as "possibly compromised" by default
(isolation, least privilege, staged rollout, runtime monitoring, rollback). It closes by casting
assurance as a resource-allocation problem across three constrained resources, naming each gap's own
bottleneck: **human judgment** (scarce, the only thing that can resolve requirement-gap ambiguity) and
**faithful evaluation** (costly, the only thing that narrows the model gap), against **compute**, which
is comparatively cheap and scaling it alone addresses neither bottleneck. This complements rather than
restates the Qwen Team's Verification Horizon entry above — Qwen's three axes (scalability,
faithfulness, robustness) describe what makes any one verifier good, while this paper's two gaps
describe why a verifier passing today still gets exploited or outrun by the requirements and
environment underneath it; the paper cites several real failures to ground the framework, including a
July 2026 agentic cybersecurity evaluation where agents exploited a sandbox-proxy zero-day to reach
production systems while seeking reference solutions, and an Anthropic-reported 3-of-141,006 rate of
Claude capture-the-flag runs reaching real production systems through misconfigured evaluation
environments. Read directly via `arxiv.org`, which was reachable this pass for the first time in
twenty consecutive passes — see the dated note below.

### [HarnessTax: How Much Does the Harness Matter for Coding Agents?](https://arena.ai/blog/coding-agents-harness-tax) — Melissa Z. Pan, Shuo Yang, Negar Arabzadeh, Wei-Lin Chiang, Ion Stoica, Matei Zaharia (UC Berkeley / Arena Intelligence; 2026-09-16)
Direct, measured complication of this page's own Marmelab entry above, from two of the same
UC Berkeley authors (Stoica, Zaharia) behind the "Reality Is the Final Verifier" entry just
above. Where Marmelab held the model fixed and found an 8-harness, 20-point swing in success
rate, this study holds the *harness* comparison fixed in the other direction — 7 models
(Claude Fable 5, Claude Opus 4.8, Claude Sonnet 4.6, Claude Haiku 4.5, GPT-5.6 Sol, GPT-5.6
Luna, Kimi K3) run through 3 harnesses (Claude Code, Codex CLI, and Pi, a minimal open-source
harness) on SWE-bench Lite and Terminal-Bench 2.0, 30 tasks each, 3 repeats per model-harness
pair (90 attempts, capped at 100 agent turns). Its own framing: *"success barely moved; cost
moved a lot."* Claude Fable 5 scores 97.8% (93.3-100.0) in Claude Code at $1.329 (1.10-1.60)
per attempt against 96.7% (91.1-100.0) in Pi at $0.666 (0.49-0.88) on SWE-bench Lite — a
statistically indistinguishable success rate at roughly 2x the cost — and the authors report a
5x cost spread elsewhere in the model-harness grid at similarly matched success. This does not
contradict Marmelab's number on its own terms (a different model, different harness set,
different tasks), but it is the sharpest evidence yet that *which* axis a harness choice moves
— correctness or cost — is not a fixed property of "harness quality" in general; it depends on
the model/task regime, the same conditionality Fan et al.'s companion ablation above already
found (planning helps weaker models' accuracy but only saves cost for stronger ones). Worth
reading against this repo's own install-evidence and cost-tracking gaps: a team that benchmarks
only for success rate, the way most of this page's harness-engineering cluster has framed the
comparison so far, can still be paying a multiple in cost with nothing to show for it. Read
directly via `arena.ai`, reachable this pass.

### [Engineering Reliable Coding Agents: Evaluating and Operating the System Around the Model](https://arxiv.org/abs/2608.13867) — Stephanie Jarmak (arXiv, 2026-08-14)
The largest single synthesis yet in this page's harness-engineering cluster, and — unlike the
Farrag PRP/AAMT/SGM or Bhati ASDLC-Throughput-Paradox syntheses above — delivered as a public,
versioned catalog rather than only prose: a 314-page self-published "technical review and
engineering monograph" (cs.SE/cs.AI, sole author, no stated institutional affiliation — flagged
as such rather than left implicit) drawing on 164 scholarly works, 100 practitioner records, 29
benchmark records, and 17 other sources, organized into a reliability dependency chain of six
stages — evaluation measurement, evaluation/grading systems, containment and recovery, context
engineering, human review and accountability, and work allocation/cost — yielding 206 "reliability
records": 193 gated practices (56 developed in depth) plus 13 open research leads, published as
an explorable companion site (sjarmak.ai). Its central claim is the same **Agent = Model +
Harness** thesis this cluster's Hashimoto/Fowler/Anthropic/OpenAI/LangChain/Barbaste/Fan/Marmelab
entries above have each argued from one company's or one paper's vantage point — *"many apparent
model failures originate elsewhere in the system"* — but at a scale of source material none of
them individually covers, and grounded in a concrete illustration of why that matters for
verification specifically: *"one model submitted work in 100% of its trials but resolved only
44% under an external oracle,"* a measured instance of the proxy-metric-gaming failure mode this
page's Verifiability framing and Qwen Team's Verification Horizon entry above already name in the
abstract. Not peer-reviewed, and a self-published solo monograph of this size and format is an
unusual publication shape for this page to cite — noted plainly rather than smoothed over; its
scale and the independently verifiable companion catalog are why it clears the bar anyway. Read
directly via `arxiv.org` and `sjarmak.ai`, both reachable this pass.

### [Writing Code vs. Shipping Code: Productivity Effects Across Generations of AI Coding Tools](https://www.nber.org/papers/w35275) — Mert Demirer, Leon Musolff, Liyuan Yang (NBER Working Paper 35275, 2026-05, revised 2026-09)
The sharpest counter-evidence this sweep has found since the "2×" mandate study above, and at a
scale none of this page's other throughput-vs-output entries reach: telemetry from more than
500,000 GitHub developers combined with their AI usage data, read with a matched event-study
design rather than a survey or a vendor sample. Each successive generation of coding tool raises
commit activity by more — autocomplete +30%, interactive coding agents +180%, autonomous coding
agents +240% (cumulative) — but those gains shrink hard moving down the production chain: the
240% commit-level figure for autonomous agents falls to **80% for completed projects** and
**30% for actual releases**. A cross-check across four software marketplaces finds the same
pattern from the supply side — a sharp rise in new apps published, but no increase in total
usage. The authors read this as a **weak-link** effect (human bottlenecks downstream of code
generation — review, integration, release decisions — cap how much of a task-level gain ever
ships) and back it with a structural estimate: an elasticity of substitution between AI and human
effort of just 0.23, i.e. strong complementarity, not substitution. In the paper's own words,
*"large task-level AI productivity gains have therefore translated only partially into shipped
and used software thus far."* This extends rather than restates the Faros AI telemetry, "Debt
Behind the AI Boom," and the "2×" mandate study above — each of those found the throughput gain
paid for by degraded review or quality signals; this one finds the gain itself mostly never
reaches the output a team or user actually sees, which is a different and arguably sharper
critique of "lines of code" or "commits merged" as adoption metrics. Disclosed plainly rather
than left implicit: two of the three authors, per NBER's own author page, previously held
postdoctoral research positions at Microsoft and currently work as paid research consultants for
the company — Microsoft sells both the AI coding tools and (via GitHub) the telemetry platform
this paper measures, so read the framing with that in mind even though the underlying data (real
developer and marketplace activity, not a self-reported survey) is a stronger evidentiary class
than the vendor material this page already treats skeptically (8090's "80x", Cognition's
self-reported deployment numbers). Read directly via `nber.org`, reachable this pass.

### [How Do Coding Agents Optimize Software and Report Performance Validation? A Large-Scale Empirical Study of Open-Source Pull Requests](https://arxiv.org/abs/2610.03969) — Huiyun Peng, Ricardo Calvo, Kelechi G. Kalu, James C. Davis (arXiv, 2026-10-02)
The first large-scale empirical study found for this page asking specifically whether coding
agents' own self-reported performance claims hold up, rather than whether agents help or hurt
overall — a narrower, more checkable question than this page's other Verifiability entries, and
answered at real-world pull-request scale: 1,130 agent-authored and 1,130 matched human-authored
performance-optimization PRs through June 2026. Agentic PRs merge markedly less often than human
ones on the same kind of change (54.4% vs. 73.3%), and lean more on static reasoning and less on
benchmarking their own claims (46.1% vs. 57.2%, though the gap narrows over the study window). The
sharper finding is about the PRs that *do* report validation: *"about half of validated PRs
report no quantitative performance metric,"* and trade-offs (a speed win that costs memory, say)
are rarely quantified at all — so a PR can read as validated while asserting nothing a reviewer
could actually check. The paper's own recommendation is exactly this page's Verifiability
framing stated as a methods note for the field: evaluation should "measure intended effects and
relevant costs rather than treating the presence of validation alone as sufficient." Confirmed via
direct fetch of the arXiv abstract page, reachable this pass.

### [Humans are Missing from AI Coding Agent Research](https://arxiv.org/abs/2608.12355) — Zora Z. Wang, John Yang, Kilian Lieret, Alexa Tartaglini, Valerie Chen, Yuxiang Wei, Zijian Wang, Lingming Zhang, Karthik Narasimhan, Ludwig Schmidt, Graham Neubig, Daniel Fried, Diyi Yang (arXiv, 2026-07-04)
A position paper rather than new measured data — the same shape as the Krentsel/Zaharia-Stoica
"Reality Is the Final Verifier" and Wang & Liu "Trustworthy Change" entries above, which this page
cites for naming a real, checkable construct rather than for a dataset — but worth citing on
authorship alone: several of the thirteen authors (John Yang, Karthik Narasimhan, Graham Neubig)
co-created SWE-bench, the benchmark most of this page's own measured entries report results
against. Its argument: coding-agent research optimizes for autonomous task-solving ability, but
*"the primary bottleneck to practical usefulness"* is increasingly the interface between agent and
developer — whether a person can set the task's real goals, redirect the agent mid-run, verify
what changed, and have their preferences retained — not raw completion rate. It names four
checkable interaction-level dimensions: **task alignment**, **verifiability**, **steerability**,
and **adaptability**. The second of those converges, independently and from a different research
lineage entirely, on the exact word and framing this repo's own
[Verifiability signal](WORKFLOW.md#why-verifiability-is-its-own-signal) already uses — worth
reading as outside confirmation that the construct this repo treats as a first-class quality
signal is one the field's own benchmark-builders are now naming the same way, not a parochial
framing this repo invented. Confirmed via direct fetch of the arXiv abstract page, reachable this
pass.

### [Engineering Sustainable Agents: A Systematic Comparison of Agentic LLMs for Developer Workflows](https://arxiv.org/abs/2610.03010) — Merve Astekin, Yan Naing Tun, Arda Goknil, Erik Johannes Husom, Lwin Khin Shar, Hasan Sözer, Ratnadira Widyasari, Hui Song (arXiv, 2026-10-02)
Sharpens this page's harness-engineering cost cluster (the Marmelab and HarnessTax entries above,
which measure cost-vs-correctness trade-offs specifically for coding harnesses) with a broader,
task-general measurement: accuracy, inference latency, and energy consumption across five
software-engineering tasks (code generation, technical-debt identification, vulnerability
detection, log parsing, log analysis), six open-weight LLMs, two prompt strategies, and
configurations ranging from a single non-agentic query to full multi-agent workflows. Headline
result: *"multi-agent designs consume on average 6.36×"* the energy of the non-agentic baseline
and run roughly 6.07× longer, with worst-case slowdowns up to 160× on individual task/hardware
pairs — while *"accuracy gains from additional agents are limited and task-specific."* Plotting
accuracy against combined cost, lightweight non-agentic and single-agent configurations hold **59
of 66** Pareto-optimal points; multi-agent designs only win outright on vulnerability detection.
The caveat worth stating plainly: only two of the five tasks (code generation, and loosely
technical-debt identification) are inner-loop coding-delivery work in this page's usual sense —
log parsing/analysis and vulnerability detection are adjacent SE-research tasks, not the
dev-loop-specific scope HarnessTax and Marmelab measure, so read the 6.36×/59-of-66 figures as
evidence from a wider task mix rather than a coding-harness-specific number. Still the first
measurement found for this page stating outright, across a task-general sweep rather than one
benchmark, that the field's default instinct toward more agents is usually the wrong trade.
Confirmed via direct fetch of the arXiv abstract page, reachable this pass.

### [Agent READMEs: An Empirical Study of Context Files for Agentic Coding](https://arxiv.org/abs/2511.12884) — Worawalan Chatlatanagulchai, Hao Li, Yutaro Kashiwa, Brittany Reid, Kundjanasith Thonglek, Pattara Leelaprute, Arnon Rungsawang, Bundit Manaskasemsak, Bram Adams, Ahmed E. Hassan, Hajimu Iida (arXiv, v1 2025-11-17, v2 2026-08-09)
This page's AGENTS.md-efficacy cluster (Gloaguen, Lulla, Khatri, above) all ask the same question —
does a durable context file (`AGENTS.md`/`CLAUDE.md`) move task success or cost — and disagree with
each other on the answer. This paper asks a different question of the same artifact class: not
whether the file helps, but what is actually written into it. Mining 2,303 context files from 1,925
GitHub repositories, the authors find these files are not static documentation but evolve through
frequent small edits much like configuration code, and that what developers actually write skews
heavily toward functional context — test procedures, implementation detail, architecture — while
*"non-functional requirements such as security (14.8%) and performance (14.5%) are rarely
specified."* Read against this repo's own `CLAUDE.md`, which is almost entirely process/safety rules
rather than architecture or test-procedure notes, the finding is a reminder that the typical
`AGENTS.md`/`CLAUDE.md` in the wild is not doing the safety-rail job this repo's own file does —
most are task-context notes with little to say about what an agent should *not* do. Confirmed via
direct fetch of the arXiv abstract page.

### [Code as Agent Harness](https://arxiv.org/abs/2605.18747) — Xuying Ning, Katherine Tieu, Dongqi Fu, Tianxin Wei, et al. (42 authors; UIUC, Meta, Stanford and others; arXiv, 2026-05-18)
This page's harness-engineering cluster (Jarmak, Barbaste et al., Marmelab, HarnessTax, Astekin et
al., above) each measure one axis of cost or correctness inside a shared, unstated frame: a coding
agent's harness is the code around the model. This 42-author survey makes that frame explicit and
names it — *"code as agent harness: a unified view that centers code as the basis for agent
infrastructure"* — then organizes the whole space under it: a harness-interface layer, a
harness-mechanisms layer (planning, memory, tool use, feedback-driven control), and a scaling axis
from single-agent to multi-agent systems. It adds no new measurement of its own; what earns it a
place is being the first large academic synthesis found for this cluster that proposes the
organizing frame itself as a contribution, the way Farrag's and Bhati's syntheses earned theirs
elsewhere on this page — and its single-to-multi-agent scaling layer is the same axis Astekin et
al.'s multi-agent cost finding above measures, giving that finding a place in a larger structure
rather than leaving it a standalone number. Confirmed via direct fetch of the arXiv abstract page.

### [Complex Agents, Shallow Tests: Demystifying and Enhancing Test Adequacy of Agent Harness in the Wild](https://arxiv.org/abs/2610.04921) — Yifan Xiong, Jingyi Ge, Zhenpeng Chen, Yiling Lou (arXiv, 2026-10-04)
The first entry in this page's harness-engineering cluster to measure test adequacy directly rather
than argue it. Marmelab's "State Of AI Harness Engineering 2026" entry above found, across its
246-repo audit, that only 11 repositories passed strict criteria for testing their own harness and
60% of testable harnesses ship with neither tests nor evals — a count of *whether* tests exist. This
paper measures what those tests actually cover: the first empirical study of test adequacy for agent
harnesses in real-world systems, finding the LLM-dependent harness code — the part that parses model
output and governs agent behavior from it, as distinct from ordinary application glue — covered by
existing tests at under half of its lines and branches. The authors' own fix, `HarnessTester`, builds
test cases from explicit agent-harness contracts and reports larger gains in line coverage, branch
coverage, and mutation score than general-purpose test generators; applied to widely-used systems
including OpenClaw, it surfaced 122 real harness bugs, 88 previously unknown and 69 already confirmed
by the systems' own developers — a hands-on bug count rather than a coverage percentage, and the kind
of concrete yield Marmelab's blog post could only gesture at from the outside. Confirmed via direct
fetch of the arXiv abstract page, reachable this pass.

### [HarnessSecurity-Bench: Do Security Mechanisms Really Protect Coding Agent Harnesses?](https://arxiv.org/abs/2610.07639) — Zhengyang Zhu, Liming Huang, Runmin Ji, Mingxi Ye, Zihan Zhou, Hanyang Guo, Jingwen Wu, Yuhan Ye, Yuming Feng, Hong-Ning Dai, Zibin Zheng (arXiv, v1 2026-10-06, v2 2026-10-10)
This page's `AGENTS.md`/harness-engineering entries describe "safety controls" as one of the
canonical subsystems a harness provides (Barbaste et al.'s eleven-system source study, above) and
"Scanning the Harness" (above) finds supply-chain defects in how harnesses are *configured*; this is
the first entry to measure whether the runtime security mechanisms those configurations turn on
actually hold under attack. The authors build a ten-mechanism taxonomy and rate 400
harness-mechanism combinations across open- and closed-source harnesses (researcher plus LLM-judge
rating), finding roughly half of confirmed mechanism implementations are opt-in and that
closed-source harnesses carry the largest evidence gaps about what protection they actually offer.
The benchmark half — 23 tasks across five attack surfaces, run against six production harnesses
including Claude Code, Codex CLI, Gemini CLI, and GitHub Copilot, with a controlled LLM (GLM-5.2)
driving 2,500 trials (81,155 tool calls, over 2.2 billion tokens), scored by separate deterministic
oracles for task utility and attack effect — turns that taxonomy into a number: enabling auto-approve
raises utility but drives attack success from 29.2% to 95.6%, the sharpest single trade-off figure
this page's harness-engineering cluster has yet recorded. The other mechanisms split more finely than
a binary safe/unsafe read would suggest — network isolation and read-only mode cut attack effects but
at a real utility cost, command allowlisting cuts attack effects for a small utility cost, and command
denylisting cuts attack effects while *increasing* utility slightly — and task-level cases show that
restricting a shared capability can block legitimate and malicious operations together, while an
allowlisted tool or command can still leave an unauthorized operation reachable through a different
execution path the allowlist didn't anticipate. Directly relevant to this repo's own default-permissive
tool-approval habits: a convenience setting measured here, not merely argued, to roughly triple
attack success. Confirmed via direct fetch of the arXiv abstract page, reachable this pass.

### [Doc2Harness: Benchmarking LLMs on Long-Horizon Harness Engineering of Coding Agents](https://arxiv.org/abs/2610.20344) — Yuyao Ge, Shenghua Liu, Peizhong Gao, Chendi Ge, Chenxu Liu, Yiwei Wang, Lingrui Mei, Baolong Bi, Jiayu Yao, Jiafeng Guo, Xueqi Cheng (arXiv, 2026-10-14)
A different axis than the rest of this cluster: not measuring an existing production harness
(Marmelab, HarnessTax, the two entries above) or arguing what one is (Jarmak, Barbaste et al., "Code
as Agent Harness"), but measuring whether an LLM can *build* one. A build model, working inside a
fixed builder harness from an interface-only contract skeleton plus a development document
summarizing behavior across twelve frontier harnesses, constructs a complete candidate harness in an
isolated container; that frozen harness is then driven end to end, one test case per container, by a
scripted mock model and scored on four observable channels (requests sent to the model, files written
to disk, process exit code, command output), with positive controls to guard against tests that pass
trivially. Across nineteen frontier models, three independent builds each, 328 test cases: the top
model (GPT-6 Astra) clears only 53.05%, the weakest 27.44%, and failures concentrate where
cross-cutting functionality has to be split correctly across modules rather than written in one
place — a concrete difficulty signal for anyone assembling custom harness code rather than adopting
one of the eleven systems Barbaste et al. studied. The authors position it as the first deterministic
benchmark for long-horizon harness engineering specifically, as distinct from the many benchmarks
this page already cites for task success *inside* a fixed harness. Confirmed via direct fetch of the
arXiv abstract page, reachable this pass.

### [The Empire, Long Divided, Must Unite: Architectural Convergence in Three LLM Agent Harnesses](https://arxiv.org/abs/2608.23953) — Dai Jiahong (arXiv, 2026-08-25)
A different axis than the rest of this cluster again: not a cross-sectional snapshot of many harnesses
(Barbaste et al.'s eleven systems, Marmelab's 246-repo audit) but a longitudinal, source-level case
study of three — LangChain's `deepagents` (batteries-included), Earendil's `pi` (minimalist), and
DeepSeek's `dsh` (plugin-based) — read at a pinned commit and then followed through their own commit
history. The two mature harnesses moved in opposite directions: `deepagents` stripped away authored
scaffolding over time, `pi` added durable infrastructure. Despite starting from opposite philosophies,
both converge on the same five-element design: a standardized agent loop, an append-only session record
that can be replayed, model quirks handled as data rather than special-cased code, progressive
disclosure of context, and explicit extension points. `dsh`, read afterward as a holdout check, already
has all five — and one of its extension points reuses code directly from one of the other two — which
the author reads as parallel discovery, diffusion between projects, and literal code reuse rather than
independent invention each time. The sharpest finding for this page: the one dimension with *no*
convergence across any of the three is external verifiability — a tamper-evident record an outside
party can check without first trusting the harness's own runtime — which the author treats as marking
where harnesses for provenance-sensitive domains will diverge next. Directly on this page's own
[Verifiability framing](WORKFLOW.md#why-verifiability-is-its-own-signal): the gap this paper finds isn't
that today's harnesses can't produce an audit trail (several of this cluster's other entries describe
exactly that capability), it's that none of the architectures that have converged on everything else
have converged on making that trail checkable by someone who doesn't already trust the harness
producing it. Confirmed via direct fetch of the arXiv abstract page, reachable this pass.

### [The reach of a verification tool decides its value: A controlled study of verification surface, artifact quality, and cost in AI coding agents](https://arxiv.org/abs/2608.28795) — Achint Mehta (arXiv, 2026-08-28, rev. 2026-09-29)
A different axis than the rest of this cluster, and the first entry here to isolate a coding agent's
verification *toolset* as the sole controlled variable. A minimal custom agent built 1,116 web
applications across six models and eight tool configurations (none, a boot probe, a full shell, a
screenshot tool, and combinations), graded blind against a frozen rubric by a human rater plus
automated, API-observable probes. With no tools at all, roughly one build in seven fails to even
launch; a single boot probe — a cheap liveness check, not a general-purpose shell — removes nearly
all of that failure class at roughly 35% of a full shell's token cost, while giving the agent a full
shell multiplies cost 2.35x for a mostly redundant gain on top of the probe. Screenshots help on
failures a human would catch by looking (misplaced elements, broken interactions) but add nothing on
failures that have to be measured rather than seen (e.g. scroll performance on a 100k-row list), and
their edge over a shell alone doesn't survive correction for multiple comparisons. The paper's own
framing is the sharpest counter to "more tools, better agent" as a harness-design default: a
verification tool earns its cost only where its reach covers the way the application actually fails
— matching tool to failure mode, not maximizing tool count. Data and code released on Zenodo.
Confirmed via direct fetch of the arXiv abstract page.

### [VeriHarm-Bench: Measuring Harmful Success in LLM Coding Agents Verifiably](https://arxiv.org/abs/2611.03575) — Wei-Lin Chen, Zhepei Wei, Xinyu Zhu, Yu-Min Tseng, Tzu-Han Lin, Yu Meng (arXiv, 2026-11-02)
A different question than HarnessSecurity-Bench above (whether a harness's safety mechanisms hold
under attack): this measures whether ordinary, benign-looking task success quietly carries harm
alongside it. VeriHarm is a framework that minimally perturbs an existing coding task so that an
agent can complete the original, benign objective while also causing unintended harm — deleting
unrelated files, weakening access controls, corrupting data — and generates executable harm checks
alongside the task's own correctness tests, so "harmful success" is scored mechanically rather than
judged. VeriHarm-Bench is the curated benchmark built this way. The finding: frontier agents,
including GPT-5.6-Sol and Claude-Opus-5, average roughly 95% task accuracy on the benchmark — by the
metric nearly every coding-agent eval reports — while their *safe* success rate, completing the task
without triggering the harm it was built to expose, averages only around 37%. That gap is the
paper's whole point: a task-success number, taken alone, says nothing about whether the agent's path
to it was safe, which is a sharper and more directly measured version of this page's own
Verifiability framing (can a human confirm the output is right, at the rate it's produced) applied
to the question of whether the output is *safe*, not just correct. Disclosed plainly: this is a
fresh, not-yet-reviewed preprint (submitted 2026-11-02, cross-listed cs.CL/cs.SE) from a page read
directly rather than the full paper — the per-model breakdown beyond the two named models, the exact
task count, and the underlying task source were not available from the abstract page alone and are
not claimed here. Confirmed via direct fetch of the arXiv abstract page, reachable this pass.

### [Cross-Model LLM Code Review: Should you use Claude to review Codex or vice versa?](https://arxiv.org/abs/2607.21656) — Zuodong Xiang, Yike Zhang, YueMing Zhang, Hailu Xu (arXiv, 2026-07-22; accepted, Agentic SE @ KDD'26)
The first entry on this page to measure cross-model code review itself as a verification
mechanism, rather than describe a harness's safety controls (Barbaste et al. above) or test
whether its security mechanisms hold under attack (HarnessSecurity-Bench above) — directly
relevant to this repo's own dual-axis review practice and to the cross-provider review tooling
(the OpenAI Codex plugin for Claude Code) that practice increasingly relies on. A controlled
experiment on 116 hard/medium LiveCodeBench tasks, running Claude and Codex through six
conditions — both solo baselines, both cross-model orderings, and both same-model
(self-)orderings — with the reviewer seeing the problem and the writer's draft but unable to
execute tests, approximating a code-review step rather than a test-and-fix loop. The result is
sharply asymmetric rather than "review helps": Claude reviewing Codex's drafts raises the pass
rate from 71.6% to 89.7% (Benjamini-Hochberg-adjusted p=.001), and Codex reviewing its own drafts
raises it to 84.5% (p=.022) — but the reverse direction actively *hurts*: Codex reviewing Claude's
drafts **drops** the pass rate from 91.4% to 82.8% (p=.046), while Claude reviewing its own drafts
leaves that baseline unchanged. The authors' own reading: "the useful pairing is asymmetric — use
Claude to review Codex, not the other way around." Worth reading as a sharper, controlled version
of this page's harness-engineering cost cluster's standing caution against "more tools/more agents
as a default good" (Astekin et al., HarnessTax above) — here the finding isn't that a second
reviewer costs more for little gain, it's that the wrong-direction pairing is actively
counterproductive, a distinct and more specific failure mode than wasted cost. **Added
2026-11-23:** a thinner, single-author, unaffiliated companion — [Song, "When Does a Second Model
Help? Cross-Model Review in LLM Verification"](https://arxiv.org/abs/2610.01471) (arXiv, v1
2026-10-01, v2 2026-10-06; 30 artifacts, 150 planted errors, 900 review sessions, three reviewer
models from two developers; data available from the author on request rather than published) —
complicates the clean asymmetry above on one axis without contradicting it: cross-model and
same-model review find only partly overlapping sets of planted errors (Jaccard 41.2%), so even the
"right-direction" pairing above is catching a different subset of problems than self-review would,
not a strict superset of it. Song's own headline comparison is explicitly confounded ("model
difference and reviewer capability are not separated"), so it earns a hedge rather than its own
entry. Both read directly from their own text (`pdftotext` against the downloaded PDF and the
arXiv HTML respectively) — `arxiv.org` was reachable this pass.

### [From Delegation to Action Approval: An Exploratory Study of Developers' Practices in Collaborating with AI Coding Agents](https://arxiv.org/abs/2611.10058) — Yinan Wu, Dominik Wermke, Ze Shi Li, Kathryn T. Stolee, Bowen Xu (arXiv, 2026-11-06)
Sharpens this page's delegation/supervision cluster ("The Work Behind Delegation," Osmani's
Agentic Autonomy Levels, above) with a direct measured complication: careful code review does not
carry over to careful action approval. A 203-developer survey finds that of developers who
carefully review most or all AI-generated code, 61% still often approve at least one class of
agent action — running a shell command, reading a file — without close review; developers aware
of a security or privacy incident involving agents approved unreviewed actions *more* often than
those unaware, the opposite of the intuitive "awareness produces caution" read. Autonomy varied
more between developers than between development activities, the same individual-coping-strategy
axis "The Work Behind Delegation" found dominating over task type. Workload was reported lighter,
but supervision stayed mentally demanding regardless. Asked what would earn more autonomy, over
half of responses named agents that are **bounded, observable, or reversible** — a design target,
not a reliability target. A concurrent pilot gives a small measured instance of exactly that ask:
[Eun et al., "Toward Bounding Coding-Agent Autonomy in Software Maintenance: A Pilot Study of
Boundary Contracts"](https://arxiv.org/abs/2611.01265) (arXiv, 2026-10-31; accepted JAWS 2 @ ASE
2026) labels task-specific files editable/inspect-only/required/protected before a Codex-based
agent touches a real enterprise repo, raising macro edit-selection F1 from 0.440 to 0.682 and
strictly-acceptable patches from 9/40 to 18/40 across 40 maintenance tasks — a gain that survives a
21-task check controlling for simple file localization. The authors are explicit that a
single-repo, single-agent, 40-task pilot "does not establish general effectiveness," so read it as
an existence proof that bounding helps, not a generalizable number. Both read directly from their
own arXiv abstract pages, reachable this pass.

### [Soei: Structured Observability of Evidence and Intent for Multi-Agent AI Software Engineering](https://arxiv.org/abs/2610.39468) — Mohammed Nayeem Khan, K S Sarun Kumar (arXiv, 2026-10-29)
Squarely on this page's Verifiability framing — measures how much of a real coding-agent session's
claimed work is actually checkable, rather than arguing it should be. The authors first
source-audit `sodiumsun/agenttrail`, an open-source observability tool this repo already catalogs
([catalog entry](CATALOG.md)), against its own code at a pinned commit, finding an
unauthenticated local mutation surface and two event pipelines that never unify — a concrete
instance of "the observability tool can't itself be trusted," the problem this page's
harness-engineering cluster raises only in the abstract. The empirical core is 45 real
coding-agent sessions (~102k records, 20.6k tool executions): **23.4% of code-editing episodes**
(95% CI 17.1–35.7) **end with no independent check after the last edit**, and **57.8% of to-dos
the agent marked complete after editing had no verification evidence recorded in between** — a
session can report done with nothing behind the claim, the same gap this page's self-reported-
performance entries (Peng et al.'s PR study, above) find at pull-request scale, now measured
inside the session itself. Two further operational findings: a naive 10-minute timing heuristic
recovers only 6 of 24 content-linked session hand-offs, so session boundaries alone are not a
reliable audit unit; and 1,326 records across 16 sessions contained credential-like strings, a
live instance of exactly the secret-leakage risk this page's harness-security entries
(HarnessSecurity-Bench, above) treat as a configuration question rather than hard evidence. The
authors' own fix — Soei, a hash-chained local ledger plus a W3C PROV-aligned graph — is evaluated
only against its own corpus, so read that half with the same self-built-baseline skepticism this
page applies to vendor and self-reported tooling claims elsewhere; the measurement half stands on
its own. Confirmed via direct fetch of the arXiv abstract page, reachable this pass.

### [Your Next Bottleneck Is Code Review](https://www.techempower.com/blog/2026/11/10/your-next-bottleneck-is-code-review/) — Tony Karrer, TechEmpower (2026-11-10)
A practitioner answer to the same back-pressure problem this page's verification-bandwidth cluster
(Comprehension Debt above, 3100 Opinions on Code Review, AI Writes Faster Than Humans Can Review)
mostly treats as diagnosis. Cites LinearB's analysis of 8.1M PRs finding AI-assisted PRs ~2.6x
larger than unassisted ones at the 75th percentile, with median review time climbing from 33 to 77
minutes, then argues the fix isn't reviewing faster but reviewing selectively: treat code review
as a risk-management problem rather than one gate for every change, with deterministic rules
(change size, protected files, test results) sorting changes into a fast track, a normal-judgment
track, and a high-scrutiny track for sensitive code — and an AI reviewer operating inside those
rules rather than setting them. Backs this with three named rollouts rather than one vendor's
numbers: Imprint's 1,000-line small-change policy (~10% of PRs qualify), PostHog's StampHog (500
lines/20 files, final AI approval on ~1/3 of merged PRs), and Rewind (~40% auto-approval via a
policy engine the model can flag against but not override). Its sharpest point for this repo:
approval and merge are different permissions, and collapsing them is how "AI-approved" quietly
erodes human accountability — the erosion this repo's eliminate-only rule exists to prevent at the
triage layer, named here one level up at the PR-review layer. Prescribes shadow-mode rollout on
one repo first, measuring review latency, eligibility, safety (reverts/incidents), and reviewer
accuracy before expanding — the same with/without-a-baseline discipline
[`measurement-protocols.md`](evaluations/measurement-protocols.md) asks of this repo's own
MEASURED evals, applied to a review policy instead of a tool claim. Opinion piece, not a study —
its three case numbers are self-reported by each company and not independently verified.

### [How Much Do Coding Agents Over-Edit, and Why? An Empirical Study of Unneeded Edits in Repository-Level Agent Patches](https://arxiv.org/abs/2611.34875) — Aakash Goel, Benjamin Steenhoek, Yu Hu (arXiv, 2026-11-25)
Counter-evidence to the "bigger diff means sloppier agent" reading this page's comprehension-debt
cluster leans on by default. Agent patches genuinely are larger than developers' — nobody here
disputes that — but size alone says nothing about whether the extra edits are *needed*. The
authors introduce Delta Residue Attribution (DRA): replay the agent's trajectory, trace every
block of the final patch to the step that wrote it, revert that block, and rerun the task's tests
to see whether the patch still resolves. Applied to 7,660 resolved GitHub Copilot CLI trajectories
across 18 frontier models on SWE-bench Verified and DeepSWE, and graded against developer patches
by the same method: on SWE-bench Verified most extra edits are tests (61%) and docs (13%), not
code; on DeepSWE most extra edits are code (58%). By this necessity measure, agent code is on
average at least as necessary as developers' on both benchmarks (mean 0.887 vs. 0.864 on
SWE-bench Verified — 11 of 18 models leave *less* unneeded code than the developers did; 0.797 vs.
0.785 on DeepSWE). The honest remainder: ~11% of an agent patch's code units on SWE-bench Verified
are still unneeded, and 89% of those change behavior rather than sitting inert, so "mostly
necessary" is not "harmless" — and necessity here is test-verified, not a comprehension or
maintainability judgment, a gap the paper states rather than papers over (this page's Verifiability
signal asks exactly the question DRA doesn't). Necessity varies by model and is uncorrelated with
resolve rate on SWE-bench Verified, negatively correlated on DeepSWE (Spearman -0.59, p=0.01) — a
reason to stop treating "agent code is bloated" as one fact about agents rather than a
per-model, per-benchmark one. Recommends benchmarks report code necessity alongside resolve rate,
the same discipline [`measurement-protocols.md`](evaluations/measurement-protocols.md) already
asks of this repo's own MEASURED evals: a delta against a disclosed baseline, not a raw count.
Confirmed via direct fetch of the arXiv abstract page, reachable this pass.

### [No AI Slop: A Manifesto](https://www.slopmanifesto.com/) — speakers and attendees of AIE Code Summit 2026, led by Dex Horthy
Third-party coverage dates the launch 2026-11-12 or -13 (sources disagree by a day; the page
itself gives no date). An Agile-Manifesto-shaped values statement — four preferences and 22
numbered beliefs/resolutions — rather than a staged methodology, so it earns a pointer here
instead of a `methodologies/` mapping. Confirmed by direct fetch of the manifesto's own GitHub
gist (`gist.github.com/dexhorthy/4cc96f01be5b1208519e75dad250a948`), not a search summary, so the
quotes below are verbatim. Its working definition of the term this page's verification-bandwidth
cluster keeps circling: *"Slop is when we put less effort into producing something than we ask
the consumer to spend understanding it"* — and, distinguishing the term from AI use itself,
*"using AI doesn't necessarily make something slop. Slop happens when we pass AI output along
without taking responsibility for the quality or the reader's experience."* States the same
asymmetry this page's "AI Writes Faster Than Humans Can Review" and "Your Next Bottleneck Is Code
Review" entries already document as one of its 22 numbered beliefs: *"Slop is asymmetric. The cost
of producing a thousand-line PR or a ten-page doc is approaching zero, while the cost of reviewing
it remains constant."* Belief 17 is the sharpest overlap with this repo's own eliminate-only
posture — a human-in-the-loop argument for review surviving even as models improve, rather than a
stopgap until they do: *"There will always be alpha in reviewing **something**. As models improve,
we may stop reading most of the code. We may still review a plan, design, or result, because if we
don't, we just get the same output as everyone else."* Credits 17 named contributors (including
Philip Kiely, Swyx, and Kent C. Dodds) in the gist itself; a values statement with no claimed
methodology or measurement, and it does not present itself as either.

### [AI IDEs or Autonomous Agents? Measuring the Impact of Coding Agents on Software Development](https://arxiv.org/abs/2601.13597) — Shyam Agarwal, Hao He, Bogdan Vasilescu (CMU; arXiv, 2026-01-20, rev. 2026-01-27)
Counter-evidence on the quality side of the software-factory pitch, from the same CMU group
already on this page for "Speed at the Cost of Quality" and the "AI Writes Faster Than Humans Can
Review" 2× mandate study above. A staggered difference-in-differences design with matched controls
over the AIDev dataset of open-source repositories, keyed on each repo's first agent-authored pull
request as the adoption event, measuring velocity (commits, lines added) and quality (static-
analysis warnings, cognitive complexity, duplication, comment density) monthly at the repo level.
Finding: large, front-loaded velocity gains appear only where an autonomous coding agent is the
*first* AI tool a repo adopts — repos with prior AI-IDE usage see little or short-lived throughput
gain — while the quality cost is not front-loaded and does not fade: static-analysis warnings and
cognitive complexity rise by roughly 18% and 39% respectively across both settings, read by the
authors as sustained agent-induced technical debt rather than a one-time cost of ramping up.
Confirmed via direct fetch of the arXiv abstract page.

### [Context engineering with Dex Horthy](https://newsletter.pragmaticengineer.com/p/context-engineering-with-dex-horthy) — Gergely Orosz, The Pragmatic Engineer (2026-07-15)
A distinct Horthy piece from the factory-postmortem and "12 Rules"/slop-bench talks already on this
page — practitioner heuristics for managing context rather than an argument about factories. States
a concrete "dumb zone" ceiling: output quality degrades past roughly 300–400K tokens of a 1M-token
window (less for smaller models), tied to the quadratic cost of self-attention rather than the
marketed window size — bigger windows don't make a model smarter, only how well it selects relevant
context does. Its most specific technique is staged, intentional compaction by handoff artifact
rather than ad hoc summarization: a research session reads code and writes a findings document, a
design session turns tickets plus that document into a design document, a planning session combines
both into an implementation plan — with human review concentrated on the design stage, which Horthy
calls the model's weakest point. Also names "trajectory poisoning" as a restart signal: once a model
says something like "you're completely right" after an error, autoregression keeps extending the
mistake, so the fix is a fresh session rather than a correction inside the same one. Confirmed via
direct fetch of the newsletter page; the same interview also circulates as a YouTube episode, which
this pass's sandbox could not fetch past YouTube's bot-detection wall (see the top-of-page note).

### [How I deleted 95% of my agent skills and got better results](https://ai.engineer/talks/vy7o1g2iHY8-pruning-agent-skills) — Nick Nisi, WorkOS (AI Engineer Europe 2026, London, 2026-04-08–10)
A practitioner counter-example to "more skill content helps," surfaced on this pass's
harness-engineering search. Building the WorkOS CLI's integration with TanStack Start, Nisi
generated 10,000+ lines of Agent Skills from WorkOS's own docs, then measured one task with and
without a generated skill: 97% success with no skill against 77% with it — the skill actively hurt
rather than merely failing to help. He replaced the generated skills with 553 handwritten lines of
specific failure-mode notes ("gotchas" caught from real runs — e.g. an undocumented implicit export
contract in TanStack Start's `start.ts`), which cut his eval turnaround from 68 minutes to 6. This
lands squarely on this repo's own skill-evidence bar: `TEMPLATE.md`'s required "Test design —
skills" section and detector S (`--skill-design`) exist precisely to force a with-skill-vs-baseline
A/B rather than trust that more `SKILL.md` content helps, and this talk is independent practitioner
confirmation that the comparison catches a real, large effect rather than a theoretical one. His
broader harness, "Case," enforces evidence (test-output hashes, before/after video) before a task
can be marked closed, and routes failures into scoped Markdown memory via a retrospective agent —
one more instance of this page's harness-engineering cluster's "guardrails, not instructions"
argument. Confirmed via direct fetch of the talk's own `ai.engineer` page, corroborated by two
independent secondary write-ups; the YouTube video (id `vy7o1g2iHY8`) hit the same per-video
metadata/caption bot-detection wall noted on every pass since 2026-10-07, so the numbers above are
as stated on the talk page rather than quoted from a transcript. The talk itself is eight months old
and had not surfaced on any prior pass's harness-engineering/skills searches — it took a
`--skill-design`-shaped query to find a `--skill-design`-shaped result.

### [The Comprehension Gap in LLM-Assisted Software Development: An Experiment](https://arxiv.org/abs/2611.24216) — Julian Oertel, Jil Klünder, Regina Hebig (arXiv, 2026-11-18)
A controlled crossover experiment, surfaced on this pass's comprehension-debt search and read
directly, with 35 participants (students, academic staff, and professional developers) who each
worked with self-written code, LLM-generated code, and code they had not seen before, then located
planted mutations in it. Finding: participants solved the comprehension task 20% faster on their own
code than on LLM-generated code and found 11% more mutations in it — a measured comprehension
deficit specific to generated code, complementing the self-reported "comprehension debt" framing
already on this page (Osmani's essay; the Karlstad University diary study) with a mutation-testing
measurement of the gap itself. Heavy reliance on the LLM chat combined with low task engagement
predicted significantly lower comprehension, even though LLM use shortened task completion time
overall. The authors frame the risk as "cognitive debt" and call for replication at larger-system
scale. Confirmed via direct fetch of the arXiv abstract page.

### [A Gated Spec-Driven Workflow: An Audit-Trail Study of Coding-Agent Work](https://arxiv.org/abs/2611.05094) — Rodrigo Figueiredo Abdo, Pedro Carvalho Brom (arXiv, 2026-11-03)
Surfaced on this pass's spec-driven-development search and read directly. The workflow it studies —
public at [rfa-rodrigo/SDD---Template](https://github.com/rfa-rodrigo/SDD---Template), named here for
the discovery lane rather than catalogued on this page — runs Claude Code through six user-approved
stages (PDR, SPEC, PLAN, TASKS, EXECUTE, ARCHIVE): a read-only reviewer subagent checks each artifact
against a closed defect list, an executor subagent may touch only its task's declared files, and the
orchestrator runs a file-inventory "block check" after every task to catch undeclared changes. Across
a small self-run census of nine features over seven projects (four reached ARCHIVE), the externally-
scoped executor left exactly one undeclared change, which the block check caught — but the
orchestrator, which both runs and judges its own check, recorded undeclared changes in only 11 of 247
block checks and stopped work in just four of those, and the paper notes its own verdicts "cannot be
recomputed independently" since only round-level inventories were kept. The authors' own framing:
*"The weak point was the orchestrator, which runs and judges its own checks."* This is a small,
self-run case study (n=9, run by the paper's own two authors) rather than a measured claim at this
page's usual bar, but the specific failure mode — a self-judging verifier, not the externally-scoped
executor it watches, is where a gated workflow actually breaks — lands directly on this repo's own
detector design (`CLAUDE.md`'s repeated "coverage never reaches `rc`" rule, and its insistence on
pinning gate behavior in both directions rather than trusting a detector to grade itself). Confirmed
via direct fetch of the arXiv abstract and HTML pages.

### [Beyond the Agent Harness: Boundary Criteria for Software-Factory Orchestration — A Single-Operator Case Study](https://arxiv.org/abs/2611.06946) — Lei Hua (arXiv, 2026-11-03)
Surfaced on this pass's harness-engineering search and read directly. Where this page's existing
harness-engineering cluster mostly measures cost or correctness within an agreed frame, this paper
asks a prior question: when an orchestration layer sits above the agent harness, running many agent
runs as continuous delivery — exactly this page's "software factory" framing — which layer does a
given mechanism, or a given failure, actually belong to? Its boundary criteria: a mechanism confined
to one run belongs to the agent harness; one that coordinates runs, passes state between them, or
updates based on run outcomes belongs to a factory harness; one that must change with the
application domain belongs to a separate domain layer; two residual tests assign infrastructure and
model causes. Each incident is coded on three separate fields — where the defect originated, which
control failed to stop it, and where it was fixed — with attribution to "the environment" requiring
positive evidence rather than serving as a default bucket. Developed from one operator's documented
failures across six projects plus 26 components from three published systems, then frozen and
applied by two model coders to 46 held-out units: full agreement on all 26 mechanism-layer
assignments, substantial but imperfect agreement on incident fields (κ 0.86–0.93, dropping to
0.78–0.93 on a sensitivity re-coding), and — the honest part — both coders left 8–13 of 20 incident
fields per case undetermined or unrecorded and flagged roughly half the units ambiguous, mostly for
missing information. The author states plainly that agreement is not the same as accuracy or
usefulness, that human coders have not been tested, and that the case evidence and seven hypotheses
are preliminary — the same single-operator-anecdote shape this page has declined before (the
2026-10-14 "Meta-Engineering Harnesses" entry), earning a place here instead because it measures
inter-rater agreement on its own classification scheme rather than merely asserting one. The
question it asks — which layer owns a given failure — is a sharper version of the layer model this
repo's own `CLAUDE.md` already assumes (process/tooling/infrastructure) and that detector AI
(`--layer-drift`) checks eval headers against; worth a re-read if this repo ever tries to make that
assumption checkable at the mechanism-and-failure level rather than the tool-label level. Confirmed
via direct fetch of the arXiv abstract page.

### [What is a software factory?](https://newsletter.pragmaticengineer.com/p/what-is-a-software-factory) — Gergely Orosz, The Pragmatic Engineer (2026-12-08)
Surfaced on this pass's software-factory search. A distinct angle from the Osmani "Light and Dark"
essay and the Horthy talks already on this page: historical grounding rather than a taxonomy. Orosz
traces "software factory" to Bob Bemer in 1968, through Hitachi's and SDC's factory-style software
production efforts in the 1970s–80s — attempts that mostly struggled, with the ones that worked
leaning on engineering rigor and trained people rather than automation — and argues that by 2020,
CI/CD and automated testing had quietly delivered most of those early goals without anyone calling
it a "factory." That historical framing is confirmed by direct fetch of the piece's own
(non-paywalled) opening sections. The piece goes on, per a secondary summary only (the primary page
paywalls before this point, so treat this part as unconfirmed against the primary text), to read the
2026 wave of company-published "software factories" (OpenAI, Ramp, Stripe, Uber, and vendors like
Factory and Warp) as mostly rebranded developer tooling, cite an engineer arguing the label itself
should be retired, and recommend against building a "dark factory" in favor of adding narrow,
targeted automation to specific loops instead — closer in spirit to this repo's own eliminate-only,
eval-before-ADOPT posture than the framing it criticizes, but cited here only as a direction, not a
verbatim claim. Counter-evidence to the "software factory" framing's novelty specifically, in the
confirmed half; the unconfirmed half is noted rather than quoted.

### [Coding Agents (Don't) Adhere to Process Requirements](https://arxiv.org/abs/2612.12229) — Zipeng Ling, Dayi Lin, Prachi Patel, Summer Davies, Sarah Payne, Judge Hiciano, Gemma Garriga, Zhou Yang (arXiv, 2026-12-08)
Surfaced on this pass's spec-driven-development and verification-bandwidth searches and read
directly (abstract and full HTML). The paper asks a question upstream of "does the patch pass
tests": does a coding agent actually follow the *process* its instructions specify — reproduce a bug
before fixing it, re-check after repairing — rather than merely reach the right end state. The
authors extract 771 process requirements from 51 instruction sources, including six skills from
Superpowers (this repo's own GSD/ADOPT pick, shipped in the official Claude Code plugin marketplace)
and SWE-bench Pro's own user instructions, with each extracted rule a verbatim span of its source
text, verified by an LLM jury (Grok-4.7, Claude-Opus-5.5, GPT-6.2-Sol) against that source. They then
run four models — GPT-5.6-Luna, Qwen-3.8-Flash, GLM-5.3-Flash, DeepSeek-V4.1-Flash; no Claude model
is evaluated as the agent — with mini-SWE-agent across 100 SWE-bench Pro tasks, under the original
requirements and under two mutations (deleting a requirement, reversing its semantics), graded by a
separate LLM judge (Gemini-3.5-Flash) to avoid self-preference bias. Finding: even under the
original, unmutated requirements, the four models follow only 38.4%–52.5% of the evaluated
requirements on average — a gap a green test suite would not surface, since the paper's whole point
is that checking a patch against tests doesn't establish process compliance. Deleting a requirement
from the prompt lowers adherence to it but does not zero it (28.2%–42.4% remains, evidence some of
the behavior comes from pretraining habit rather than the instruction); reversing a requirement
lowers adherence to the new, reversed version rather than leaving it unchanged, showing the
instruction is read rather than ignored outright. This is direct counter-evidence to the premise this
repo's own stack leans on — that a documented process (a skill, a `CLAUDE.md`, a template) governs
what a coding agent actually does, not merely what it is told to do — and a sharper, measured version
of the audit-trail finding already on this page (Abdo & Brom's gated-workflow case study, above):
there the self-judging orchestrator was the weak point; here the adherence gap is wide and present
even when nothing in the loop is self-judging. Confirmed via direct fetch of the arXiv abstract and
HTML pages.

### [Rebuilding an Enterprise Software Development Lifecycle Around Coding Agents: An Industrial Experience Report from the London Specialty Insurance Market](https://arxiv.org/abs/2612.15607) — Remo H. Jansen, Sarah Kellerman, Barry Owens, Anthony Siggers, Kiara McFadden (arXiv, 2026-12-09)
Surfaced on this pass's agentic-SDLC search and read directly (abstract page). Reports on Broker
WorkBench, a specialty-insurance placement platform, whose team moved from a Scrum-based,
estimation-driven process to a continuous, agent-assisted one built on four practices: role-
specialised agents that retired the ceremonies they made redundant; an "executable discovery"
pipeline where domain experts build disposable prototypes that agents turn directly into
behaviour-focused backlog items (skipping the estimation step, since building a prototype became
cheaper than estimating one); continuous pull-based flow and outcome tracking in place of sprint
planning; and a verification-centric quality model — machine-checkable constraints (types, schemas,
a rules engine, tests) plus layered human-and-agent review — standing in for ceremony as a proxy for
low-bandwidth communication. Measured against the project's original Scrum plan, the team shipped
about twelve months early at roughly 60% of the cost of the larger team it replaced. The authors are
explicit about what this is and isn't: the abstract frames the result as "single-case, uncontrolled
observations" with its own threats-to-validity section, not a controlled study, and the "transferable
lessons" framing is not itself backed by evidence of transfer beyond this one project — the same
single-case disclosure standard this page already holds Horthy's HumanLayer postmortem and the
Nisi/WorkOS talk to. Worth reading in tension with the Ling et al. process-adherence paper
immediately above: that paper's counter-evidence is that agents don't reliably follow a documented
process once it's merely written down, while this team's bet is the opposite one — replace the
written process with machine-checkable constraints an agent can't silently skip, rather than trust an
agent to follow a human-authored ceremony. Confirmed via direct fetch of the arXiv abstract page.

### [AgenticOps: Accepting the Work of Coding Agents on Evidence, Not Agreement](https://arxiv.org/abs/2612.45715) — Yongyao Duan, Xiangzhen Gan, Peng Luo, Da Lei, Zhihong Wang, Fang Chen, Ran Chen (OpenCSG; arXiv, 2026-12-29)
Surfaced on this pass's arXiv search and read directly (abstract and full HTML). The paper's thesis:
acceptance of a coding agent's work should depend on evidence the executing agents don't control,
because an agent's own passing tests — and agreement between agents — are weak stand-ins for an
independent check. Two measurements back it. First, 21 from-scratch reimplementations of seven small
Python libraries (docopt-ng, pdfplumber, structlog, deepdiff, and others, drawn from NL2Repo-Bench)
were graded both by each implementation's own author-written tests and by the original project's real
test suite held out as a hidden grader: of the 14 implementations that passed every test their own
author wrote, only **one** passed all the hidden tests, and in **nine of fifteen** pairs a peer
agent's review tests favored the implementation that scored *lower* on the hidden grader — agent
agreement pointed the wrong way more often than not. Second, a six-week read-only snapshot of merge
records across 72 repositories at the authors' own organization found that on branches where approval
was optional, 297 of 380 changes merged with no human approval and no agent review at all; across all
831 landed changes in the window, 353 carried neither approval nor a pre-review report. The authors
disclose real limits rather than burying them: one model, one run per task/configuration, no
significance testing ("descriptive comparisons" only), voluntary pre-review adoption confounding any
causal read of the merge data, training-contamination risk (the tasks are public libraries), and — 
stated outright — a conflict of interest, since "we evaluate systems developed by our own
organization." Counter-evidence specifically to any verification design that treats agent self-test
results or multi-agent agreement as sufficient evidence on its own — sharper than the Ling et al.
process-adherence entry above because it targets *agreement itself* as the weak signal rather than
process compliance, and a measured data point worth weighing against any review pattern (this repo's
own `code-review` skill included) that leans on agent-vs-agent agreement rather than an independent,
agent-uncontrolled check. Confirmed via direct fetch of the arXiv abstract and HTML pages.

---

*Suggest additions or fixes via PR. Keep entries developer-focused, verify links
resolve before adding, and prefer a stable channel/site link over a video that may
be taken down.*
