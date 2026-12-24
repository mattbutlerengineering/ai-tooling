# Evaluation: shannon

**Repo:** [KeygraphHQ/shannon](https://github.com/KeygraphHQ/shannon)
**Stars:** 55,154 | **Last updated:** 2026-12-21 (pushed) | **License:** AGPL-3.0
**Last verified:** 2026-12-23
**Dev loop stage:** Review (Security & Safety)
**Layer:** Tooling / Infrastructure
**Agents / harnesses:** agnostic

---

## What it does

Autonomous white-box AI pentester for web applications and APIs (TypeScript monorepo, Temporal + Docker + Pi agent framework + Playwright CLI + Typst PDF reports; `HEAD` at `3bee258`, starting beta releases at `4.0.0`). Shannon mounts a target repository read-only inside an ephemeral worker container, runs multi-stage source analysis (including Mantis-derived Capella agentic SAST prompts, Apache-2.0) and live reconnaissance, reconciles candidates across five vulnerability classes (injection, XSS, SSRF, broken authentication, broken authorization), and executes real exploits against a running staging/dev target. Its core rule is **"no exploit, no report"**: unexploited hypotheses are discarded, while proven findings ship as PDF, Markdown, JSON, and SARIF 2.1.0 (enabled by default in exploit mode).

It also bundles:
- An experimental CLI-native probe (`--exp-php2shell`) for CVE-2026-109618 that sends an oversized `multipart/form-data` payload designed to crash one PHP worker (stops before stage-2 RCE).
- A thin agent plugin/skill (`plugins/shannon/skills/shannon/SKILL.md`, v`1.1.0`) packaged in `.claude-plugin/marketplace.json`, `.cursor-plugin/marketplace.json`, and `.agents/plugins/marketplace.json` that wraps the CLI with prompt-level safety rules.
- Official CI/CD integrations referenced in README (`KeygraphHQ/shannon-action` for GitHub Actions, `KeygraphHQ/shannon-ci` for GitLab CI/CD).

Commercial tiers (Keygraph Pro at $50/dev/mo, Enterprise, and a free Community Program for qualifying US 501(c)(3)s and pre-Series-A startups) add black-box pentesting, SCA reachability, secrets scanning, findings management, fix PRs/retests, and non-AGPL licensing.

## How we tested it

**Evidence:** REVIEW

**Source-grounded review + partial offline unit tests — not run end-to-end.** Neither a Docker daemon nor a prebuilt `shannon` worker image is available on this host, so the Temporal server, worker container, Pi agents, Playwright browser automation, and live exploitation pipeline were **not built, installed, or executed**. **No external URLs were scanned.** All architecture, safety, and overlap findings come from reading the cloned source at `/tmp/eval-sandbox/shannon` (`3bee258`, pushed `2026-12-21`).

**Offline repository unit tests executed locally** (Node `v22.22.3`, `--experimental-strip-types` with a temporary `/tmp` ESM `.js`→`.ts` resolve hook; repo unmodified):

- `apps/cli/src/exp-php2shell/classify.test.ts` → **17/17 pass**
- `apps/cli/src/exp-php2shell/multipart.test.ts` → **5/5 pass**
- `apps/cli/src/exp-php2shell/probe.test.ts` → **0/7** (`control-unreachable` — sandbox blocks loopback `127.0.0.1` HTTP servers)
- `apps/cli/src/exp-php2shell/transport.test.ts` → **0/2** (`reachable: false` — same loopback socket restriction)
- Total: **22/22 pure-logic tests passed; 9/9 loopback HTTP mock tests blocked by sandbox.**

**Strict honesty note:** Those 22 passing tests only exercise the experimental `--exp-php2shell` response classifier and multipart payload builder — they do **not** exercise the core Docker/Temporal/Pi autonomous pentester, so `Evidence` stays `REVIEW`. Vendor benchmark figures in `docs/shannon-xbow-aikido-benchmark.md` (Photoview 2.4.0: DeepSeek v4 Flash `$6.10` / 18 TP / 0 FP / 3/7 patched; Grok 4.6 `$35.07` / 10 TP / 0 FP / 3/7 patched; Claude Opus 5 `$115` / 23 TP / 1 FP / 6/7 patched vs $4,000 Aikido/XBOW runs) are self-reported by Keygraph and were **not reproduced**.

### Safety Gate audit (source-grounded)

| Area | Finding | Risk / Posture |
|---|---|---|
| **License & AGPL-3.0 implications** | `LICENSE`, `apps/cli/package.json` (`AGPL-3.0-only`), `plugins/shannon/plugin.json`, and `plugins/shannon/skills/shannon/SKILL.md` are **AGPL-3.0** (`THIRD_PARTY_NOTICES.md` attributes Pi under MIT and Mantis-derived Capella prompts under Apache-2.0). Running Shannon internally on your own app does not infect your app's code, **but** modifying/hosting Shannon as a network service, privately redistributing it, or vendoring `plugins/shannon/` into a permissive repo triggers AGPL-3.0 copyleft obligations. Keygraph sells commercial licenses (`shannon@keygraph.io`) specifically for private redistribution and managed-service use. Per repo governance (ADR-0005), non-permissive copyleft disqualifies adoption. | **High (governance blocker)** — AGPL-3.0 |
| **Attack execution safety** | Explicitly **mutative, active exploitation**: README and `docs/safety.md` warn it can create users, modify/delete data, compromise test accounts, trigger injection side effects, and emit outbound traffic. `--exp-php2shell` (`apps/cli/src/exp-php2shell/run.ts`) intentionally sends an oversized multipart request that crashes one PHP worker (stopping before stage-2 RCE). `docs/safety.md` also warns against scanning untrusted/adversarial codebases due to prompt-injection risk while agents read source. | **High (inherent to active pentesting)** — disposable staging/local only |
| **Target authorization guards** | **No programmatic ownership/scope enforcement** (no DNS TXT verification, signed scope manifest, or domain allowlist). Authorization rests on: (1) terminal banner (`apps/cli/src/splash.ts`), (2) docs (`docs/safety.md`), (3) LLM prompt rules in `plugins/shannon/skills/shannon/SKILL.md` (backed by safety eval specs under `plugins/shannon/evals/`), and (4) an interactive prompt on `--exp-php2shell` (bypassable via `--yes`). Note `apps/worker/src/services/preflight.ts` blocks IPv4 cloud metadata `169.254.0.0/16` with DNS-pinned lookup (prevents rebinding on the HEAD check), and `apps/cli/src/docker.ts:343` skips `169.254.*`/`fe80:`/`0.0.0.0`/`ff*` when forwarding `/etc/hosts`; however, `preflight.ts` does **not** add IPv6 link-local `fe80::/10`, `::ffff:169.254.169.254`, or AWS IPv6 IMDS `fd00:ec2::254` to `metadataBlockList`, and uses `rejectUnauthorized: false` (`preflight.ts:416`). | **Medium** — policy/prompt-gated, not technically enforced |
| **Docker, compose & container hardening** | **Good:** no `--privileged`, no `docker.sock` mount, no `--network=host`, no `--cap-add`; target repo mounted `:ro` with writable overlays under the workspace; Temporal ports bind `127.0.0.1:7233` and `127.0.0.1:8233` only (`docker-compose.yml`, `apps/cli/infra/compose.yml`); container drops to non-root user `pentest` in `entrypoint.sh` and enforces worker protocol label `workflow-id-v1`. **Concerns:** (1) `apps/cli/src/docker.ts:506` passes `--security-opt seccomp=unconfined` container-wide (commented as required for Chromium's sandbox — exposes every process in the worker, not just the browser); (2) `Dockerfile` uses floating base tag `cgr.dev/chainguard/wolfi-base:latest`, downloads Typst `v0.14.2` without SHA-256 checksum verification, and runs `chmod 777` on `/app` and `/tmp/{.cache,.config,.npm}`; (3) `apps/cli/src/commands/start.ts:355,373-379` runs `chmodSync(..., 0o777)` on `workspacesDir`, `workspacePath`, and internal overlay dirs (world-readable/writable exploit reports & scratchpads on shared hosts); (4) `entrypoint.sh:18` uses `exec su -m pentest -c "exec $*"` (string interpolation; safe only with CLI-controlled args). | **Medium** — reasonable baseline isolation, weakened by `seccomp=unconfined`, `0777` workspaces, and unverified Typst tarball |
| **Credentials & secret handling** | BYOK only (`~/.shannon/config.toml` written with mode `0o600` in `apps/cli/src/config/writer.ts:28`, or `./.env` in local mode). `apps/cli/src/env.ts` forwards only the selected provider's env vars by name (`-e KEY`, keeping secret values out of `docker run` argv), rejects multi-provider ambiguity, and supports optional host `~/.pi/agent/auth.json` mount (`SHANNON_USE_PI_AUTH=1`). `SKILL.md` forbids echoing keys or running `setup` from an agent shell. `code_path` avoid rules map to `@gotgenes/pi-permission-system` deny rules (`apps/worker/src/ai/pi/permission-system.ts`). Note: `SHANNON_AI_MODEL` defaults to Anthropic; `cyber-access-verification.ts` probes Anthropic/OpenAI/xAI with synthetic textbook vulns against `https://staging.keygraph.io` (prompt string only — no HTTP request is sent to Keygraph) and pings OpenAI's `/responses` or `/codex/responses` endpoint to check Daybreak cyber-access status. | **Low** — disciplined secret hygiene (`0o600`, selective `-e KEY`, no argv leaks) |
| **Telemetry / exfiltration** | **None found.** Recursive grep across `apps/` and `plugins/` found no PostHog, Sentry, Mixpanel, Amplitude, Segment, or Keygraph API phone-home calls (only scan-log counts comment in `stage-contracts.ts:59`). Model traffic goes directly to the configured provider/base URL (including local Ollama/vLLM/LM Studio via `--models-config`). | **Low** — clean |
| **Supply chain / install** | README documents `npx @keygraph/shannon@latest` (npm registry was **not** queried/verified here; no unverified registry install command is recommended). `Dockerfile` uses `pnpm install --frozen-lockfile` and `npm install -g --ignore-scripts`. Release workflows exist under `.github/workflows/`. | Info |

## Test design

- **Task/corpus:** Source-grounded architecture + Safety Gate audit of `/tmp/eval-sandbox/shannon` (`3bee258`), plus offline execution of `apps/cli/src/exp-php2shell/*.test.ts`.
- **Baseline:** Catalogued Security & Safety peers: `security-guidance` (`ADOPT`, `MEASURED`), `ghostsecurity/skills` (`CONDITIONAL`, `MEASURED`), `cloudflare/security-audit-skill` (`CONDITIONAL`, `RUN`), `strix` (`discovery-log`, `SOURCE-ONLY`, Apache-2.0), `redwitness` (`discovery-log`, `SOURCE-ONLY`, AGPL-3.0), `ARTEX-CC` (`SKIP`, `SOURCE-ONLY`, AGPL-3.0), and `paranoid` (`discovery-log`, `SOURCE-ONLY`, MIT).
- **Harness(es) tested:** None (no Docker daemon; CLI/worker and `plugins/shannon/` skill were not run inside any agent harness).
- **Metric:** Qualitative security/governance/architecture review + offline unit-test pass counts (`22/22` pure-logic pass; `9/9` loopback mock tests blocked by sandbox).
- **Reproduce:**
  - Read-only inspection of `Dockerfile`, `docker-compose.yml`, `apps/cli/infra/compose.yml`, `apps/cli/src/docker.ts`, `apps/cli/src/commands/start.ts`, `apps/cli/src/env.ts`, `apps/cli/src/config/writer.ts`, `apps/worker/src/services/preflight.ts`, `apps/worker/src/services/cyber-access-verification.ts`, `apps/worker/src/ai/pi/permission-system.ts`, and `plugins/shannon/skills/shannon/SKILL.md`.
  - Pure-logic unit tests run with Node 22 `--experimental-strip-types` and a `.js`→`.ts` ESM resolve hook against `apps/cli/src/exp-php2shell/{classify,multipart}.test.ts` (offline, zero external requests).
  - Source build (not run here; requires Docker): `./shannon build` per `docs/development.md`.

## Overlap with catalog & STACK

| Tool | Stage / Job | License | Verdict / Evidence | Relationship to `shannon` |
|---|---|---|---|---|
| `security-guidance` | Review (in-session hook) | Apache-2.0 | `ADOPT` / `MEASURED` | **Different cadence.** Always-on Claude Code hook catching vulns in edits/diffs/commits deterministically; keep as default. Shannon is a 1–1.5 h active staging pentest, not an inner-loop hook. |
| `ghostsecurity/skills` | Review (on-demand SAST skill) | Apache-2.0 | `CONDITIONAL` / `MEASURED` | **Complementary.** Structured 102-vector static audit + `poltergeist`/`wraith` secret/dep scanners (no active exploitation). In Wave 2, bare Codex matched it on a small fixture (+17.1% token overhead). |
| `cloudflare/security-audit-skill` | Review (6-phase SAST skill) | MIT | `CONDITIONAL` / `RUN` | **Complementary.** Source-only isolated-hunter audit with schema-validated `findings.json`; permissive MIT, no Docker/live target required. |
| `strix` | Review (AI pentesting) | Apache-2.0 | `discovery-log` / `SOURCE-ONLY` | **Closest permissive direct rival.** ★39.7K autonomous AI pentester; if this catalog wants a live-exploitation tool to benchmark, `strix` avoids the AGPL-3.0 blocker and warrants a hands-on eval first. |
| `ARTEX-CC` | Review (autonomous pentest platform) | AGPL-3.0 | `SKIP` / `SOURCE-ONLY` | **Same license disposition.** Bulk-SKIPped on AGPL-3.0. |
| `redwitness` | Review (LLM/agent pentest platform) | AGPL-3.0 | `discovery-log` / `SOURCE-ONLY` | **Different target surface.** Probes LLM apps/RAG/MCP servers (prompt injection, jailbreaks, poisoned MCP) with signed-scope replay evidence; Shannon targets classic web apps/APIs (SQLi/XSS/SSRF/auth/authz). |
| `paranoid` | Review (local `/hack-me` skill) | MIT | `discovery-log` / `SOURCE-ONLY` | **Lighter permissive peer.** Skill that probes your running app, proves bugs, patches, and re-verifies without Temporal/Docker orchestration or AGPL-3.0. |

## What worked

- **Strong "no exploit, no report" design and machine-checkable output.** Discards unverified hypotheses and emits SARIF 2.1.0, JSON, Markdown, and Typst PDFs by default on exploit-mode scans — genuinely stronger signal-to-noise than speculative SAST prose.
- **Clean telemetry and credential hygiene.** Zero phone-home beacons found; `~/.shannon/config.toml` is `0o600`; only the selected provider's env vars are forwarded by name (`-e KEY`); multi-provider ambiguity is rejected up front; no `--privileged` or `docker.sock` mount; Temporal binds loopback only.
- **Thoughtful cyber-safeguard preflight.** `cyber-access-verification.ts` probes Anthropic/OpenAI/xAI before a 1–1.5 h scan wastes time getting cut off mid-run.
- **Offline pure-logic unit tests passed** (`classify.test.ts` 17/17, `multipart.test.ts` 5/5).
- **Thin, multi-harness wrapper skill** (`plugins/shannon/`) includes explicit safety confirmation rules, never echoes API keys, and ships manifests for Claude Code, Cursor/Grok, and `.agents/plugins/`.

## What didn't work or surprised us

- **AGPL-3.0-only copyleft** across both the runtime and the bundled plugin/skill disqualifies it under this repo's permissive-OSS governance rule (ADR-0005), especially while Keygraph reserves non-AGPL rights for commercial licensing.
- **No technical target-ownership guard.** Any reachable non-`169.254.0.0/16` URL can be actively attacked (including IPv6 IMDS/link-local addresses not in `metadataBlockList` and `--exp-php2shell` DoS worker crashes when `--yes` is passed).
- **Container & workspace hardening gaps.** `seccomp=unconfined` applies container-wide (not just Chromium), `start.ts` sets `0o777` on workspace directories containing sensitive exploit PoCs/reports, `Dockerfile` uses a floating `wolfi-base:latest` tag and downloads Typst without SHA-256 verification, and `preflight.ts` sets `rejectUnauthorized: false` for the reachability HEAD check.
- **Heavy operational footprint & cyber-safeguard friction.** Requires Docker + Temporal + 1–1.5 h per scan + LLM API spend ($6–$115 self-reported on Photoview 2.4.0) + provider cyber-verification approval (Anthropic/OpenAI; xAI currently unsupported due to refusals).
- **Loopback mock tests couldn't run inside the sandbox** (`probe.test.ts` 0/7, `transport.test.ts` 0/2), and **no Docker daemon** prevented running the real pentest pipeline.

## Agent / harness compatibility

Support reflects in-repo plugin manifests and CLI design; **nothing was executed inside any agent harness here.**

| Agent / harness | Support | Integration / lock-in | Tested here? |
|-----------------|---------|-----------------------|--------------|
| Claude Code (`claude`) | native | `.claude-plugin/marketplace.json` + `plugins/shannon/skills/shannon/SKILL.md` (thin shell wrapper over Docker CLI; no Claude-only runtime tools required) | no |
| Codex (`codex`) | partial | `.agents/plugins/marketplace.json` + `plugins/shannon/plugin.json` (`com.openai` metadata, `requires_local_executor: true`); drives the same CLI | no |
| Antigravity (`agy`) | partial | Portable `SKILL.md` wrapper and standalone CLI (no dedicated manifest; requires local Docker shell) | no |
| OpenCode (`opencode`) | partial | Portable `SKILL.md` wrapper and standalone CLI (no dedicated manifest; requires local Docker shell) | no |
| OMP (`omp`) | partial | Standalone CLI only (no dedicated manifest; requires local Docker shell) | no |
| Other agents | native | `.cursor-plugin/marketplace.json` (Cursor/Grok) + standalone Docker CLI + GitHub Actions / GitLab CI integrations | no |

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | + (unverified) | "No exploit, no report" eliminates speculative noise and self-reported Photoview 2.4.0 runs caught the critical SQLi across all 3 models (Opus 5: 23 TP / 1 FP / 6/7 patched); **not reproduced here**, and `docs/safety.md` warns findings still need human review. |
| Speed | − | Full scans take ~1–1.5 hours (2h 24m–5h 26m in the Photoview benchmark) plus Docker/Temporal startup; far slower than inner-loop hooks (`security-guidance`) or static scans. |
| Maintainability | − (ops) | Heavy stack (Docker + Temporal + Chromium + Typst + workspace retention + cyber-access approvals) plus AGPL-3.0 compliance overhead. |
| Safety | neutral / mixed | Strong telemetry hygiene, `0o600` config, `:ro` repo mount, selective `-e KEY`, and no `--privileged`/`docker.sock`; offset by **mutative active exploitation**, no programmatic target-ownership guard, `seccomp=unconfined`, `0o777` workspaces, unverified Typst tarball, IPv6 metadata omission in `metadataBlockList`, and prompt-injection exposure on untrusted repos. |
| Cost Efficiency | neutral (vendor-reported) | Cheap relative to $4,000 commercial pentests (self-reported $6.10 DeepSeek / $35.07 Grok / $115 Opus 5 on Photoview), though still materially higher per run than static scanners; not reproduced here. |
| Verifiability | + | Every reported finding requires a reproducible PoC exploit and emits SARIF 2.1.0 + JSON + Markdown + PDF evidence; pure-logic php2shell classifier tests pass 22/22 offline. |

## Verdict

**SKIP** — `license: AGPL-3.0 (non-permissive)`.

Per this repo's governance rule ([ADR-0005](https://github.com/mattbutlerengineering/ai-tooling/blob/main/docs/adr/0005-verdict-vocabulary.md)), `AGPL-3.0-only` disqualifies `KeygraphHQ/shannon` from adoption regardless of technical quality or star count (and it applies to both the standalone tool and the bundled `plugins/shannon/` skill, while Keygraph reserves commercial licensing for non-AGPL redistribution/managed-service use). It also lacks programmatic target-ownership enforcement, runs with `seccomp=unconfined` and `0o777` workspace dirs, and could not be executed end-to-end without Docker.

Technically, Shannon's architecture is well-engineered ("no exploit, no report", SARIF 2.1.0, clean telemetry, disciplined BYOK handling). Teams whose legal posture permits AGPL-3.0 (or who buy a commercial license) can treat it as a serious staging/CI pentester alongside inner-loop hooks — **for this catalog's permissive stack**, keep `security-guidance` (`ADOPT`, Apache-2.0) for in-session review, `ghostsecurity/skills` (`CONDITIONAL`, Apache-2.0) or `cloudflare/security-audit-skill` (`CONDITIONAL`, MIT) for structured SAST, and prioritize a hands-on eval of **`strix`** (Apache-2.0, ★39.7K) if an open-source active AI pentester is needed.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [shannon](https://github.com/KeygraphHQ/shannon) | tool | Autonomous white-box AI pentester (⚠️ AGPL-3.0, ★55.2K) for web apps/APIs — Docker + Temporal + Pi agents + Playwright executing real exploits ("no exploit, no report") with PDF/Markdown/JSON/SARIF 2.1.0 output | Annual pentests lag continuous AI-assisted shipping; automates exploitation-backed vulnerability confirmation against authorized staging/dev builds | strix, security-guidance, ghostsecurity/skills, cloudflare/security-audit-skill, ARTEX-CC, redwitness, paranoid |
