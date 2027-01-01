# Evaluation: bifrost

**Repo:** [maximhq/bifrost](https://github.com/maximhq/bifrost)
**Stars:** ~5,900 | **Last updated:** 2026-06-19 | **License:** Apache-2.0
**Last verified:** 2026-06-22  <!-- backfilled from last git edit; not a hands-on re-check -->
**Last triaged:** 2027-01-01  <!-- triaged: bulk -->
**Dev loop stage:** Implement (infrastructure / gateway)
**Layer:** Infrastructure

---

## What it does

High-performance AI gateway from Maxim. It unifies 23+ providers (OpenAI, Anthropic, AWS Bedrock, Google Vertex, Azure, Cerebras, Cohere, Mistral, Ollama, Groq, …) behind a single OpenAI-compatible API.

Mechanically you run it as a service — `npx -y @maximhq/bifrost` or `docker run -p 8080:8080 maximhq/bifrost` — and point any OpenAI-format client at `http://localhost:8080/v1/chat/completions`. It ships a built-in web UI for visual configuration, real-time monitoring, and analytics. Core features: automatic fallbacks/failover between providers and models, load balancing across multiple API keys, semantic caching, and an MCP gateway that lets models call external tools (filesystem, web search, databases). The core is written in Go and the project claims <100µs overhead at 5k RPS (≈50× faster than LiteLLM). Enterprise tier adds adaptive load balancing, clustering, guardrails, and governance.

## How we tested it

**Evidence:** REVIEW

Architecture review against the README and quick-start. Confirmed the OpenAI-compatible single-endpoint model, the zero-config local start (npx/Docker), the failover/load-balancing/semantic-caching feature set, the MCP gateway, and the Go-core performance positioning. The "50× LiteLLM / <100µs at 5k RPS" figures are vendor benchmarks — not independently reproduced here. Not load-tested live (requires provider keys and a benchmark harness), so verdict is condition-gated.

```bash
gh api repos/maximhq/bifrost --jq '{stars:.stargazers_count,license:.license.spdx_id,pushed:.pushed_at}'
gh api repos/maximhq/bifrost/readme --jq '.content' | base64 -d
```

## What worked

- **Zero-config, OpenAI-compatible, self-hostable.** One endpoint over 23+ providers with a web UI and Docker deploy in under a minute — drop-in for any OpenAI-format client without code changes.
- **Resilience features built in.** Automatic failover, key-level load balancing, and semantic caching are exactly the production concerns a raw provider SDK doesn't solve.
- **Apache-2.0 + Go core.** Permissive license and a compiled core that targets very low overhead — credible for high-throughput gateways where LiteLLM's Python overhead bites.

## What didn't work or surprised us

- **Headline numbers are vendor-published.** The 50×/100µs claims aren't independently verified; treat as directional until benchmarked on your traffic.
- **Best features are enterprise-gated.** Adaptive load balancing, clustering, guardrails, and governance sit behind the enterprise tier.
- **Overlaps litellm and Helicone.** Choice comes down to performance ceiling (bifrost) vs. ecosystem/observability maturity (litellm/Helicone).

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | neutral | Routing layer; correctness depends on the underlying models |
| Speed | + | Go core; semantic caching and low claimed overhead at high RPS |
| Maintainability | + | One OpenAI-compatible endpoint replaces per-provider SDK glue |
| Safety | + | Failover/fallbacks reduce downtime; enterprise guardrails available |
| Cost Efficiency | + | Caching + key load-balancing cut spend; pay providers directly |

## Verdict

**discovery-log — tentative read**

Adopt when you need a fast, self-hosted, multi-provider gateway with failover, caching, and an MCP gateway, and you're throughput-sensitive enough that a Python proxy's overhead matters. For smaller apps already happy with litellm or wanting bundled observability, the incumbents are fine. Verify the performance claims against your own traffic before standardizing.

## Triage note

Left at `discovery-log`. Apache-2.0, ★7.0K, pushed today.

Checked for an incumbent to be redundant with and there is none in STACK: its named comparator
`litellm` is catalogued at CONDITIONAL, not adopted, so the challenger frame does not apply. Its own
eval is honest that the differentiator is throughput — "verify the performance claims against your own
traffic before standardizing" — which makes the headline "50× faster than LiteLLM" in the repository
description an unverified benchmark claim of exactly the shape detector `--savings-claims` tracks for
token savings. Same class of assertion, different metric.

Left with that flagged rather than disposed: an unproven performance claim is a measurement task, not
a disqualification.

_Triaged 2026-08-04 by the P3 backlog band ([#268](https://github.com/mattbutlerengineering/ai-tooling/issues/268))._

**Re-triaged 2026-10-21 by the P3 backlog band:** no change — `litellm` is still CONDITIONAL, not
a STACK incumbent, so no redundancy frame applies. Left at `discovery-log`.

_Re-examined 2027-01-01 by the daily discovery pass: no structural signal (metadata snapshot: not archived, permissive or unchanged license, no successor named). Left at `discovery-log`. Eliminate-only: nothing here justifies a SKIP._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [bifrost](https://github.com/maximhq/bifrost) | tool | High-performance AI gateway (Apache-2.0, by Maxim) — one OpenAI-compatible API over 23+ providers with failover, key load balancing, semantic caching, MCP gateway, and a web UI; Go core claims <100µs at 5k RPS (≈50× LiteLLM) | Want a single fast, self-hosted gateway with failover/caching/governance instead of per-provider SDKs | litellm, Helicone, CLIProxyAPI, opensquilla |
