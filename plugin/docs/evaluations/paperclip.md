# Evaluation: Paperclip

**Repo:** [paperclipai/paperclip](https://github.com/paperclipai/paperclip)
**Stars:** 123,959 | **Last updated:** 2026-12-24 (pushed) | **License:** MIT
**Last verified:** 2026-12-23
**Dev loop stage:** Implement (also touches Plan via org goals/task threads, Ship/ops via routines/approvals, and Outer Loop via budgets/evals/activity logs)
**Layer:** Platform / infrastructure (multi-agent business & engineering control plane)
**Agents / harnesses:** claude, codex, agy, opencode, other

---

## What it does

Open-source, self-hosted Node.js + React + PostgreSQL (+ optional native Rust runner) control plane (MIT, commit `5fbde3b9`, **15,672 source files**, **6,008 test files**, 7,500+ merged PRs per README) positioned explicitly as an **AI-agent company orchestrator** rather than a coding-only tool:

- **Company-level pitch:** *"If OpenClaw is an employee, Paperclip is the company."* / *"Manage business goals, not pull requests."* / *"Not only for code review. Coding and PR review fit alongside research, operations, content, and other work."* Adds org charts (CEO/CTO/IC hierarchies), multi-organization isolation, company/agent/project budgets with warning thresholds & hard stops, human+agent approval gates, scheduled routines (cron/webhook/API), Skill Studio & versioned skills, Agent Chat, Slack/Discord/Telegram/Teams/AgentMail connectors, portable company templates, mobile-ready web UI, and experimental Databases & Records.
- **Genuine coding-agent dev-loop machinery underneath:** Despite its business-automation framing, Paperclip *does* implement substantial software-engineering orchestration:
  - **Git worktree execution workspaces:** `server/src/services/workspace-runtime.ts`, `execution-workspace-policy.ts`, and `nested-repository-worktrees.ts` manage `strategy: "project_primary" | "git_worktree"` workspaces, branch ownership checks, `git_worktree_branch_incoherence` detection/repair, dirty-worktree quarantine, restore points, and workspace expiration/compaction.
  - **Atomic task checkout & heartbeat queue:** DB-backed wakeup queue with execution locks preventing competing runs from claiming the same issue, session persistence across runs, and bounded recovery.
  - **Broad adapter roster:** 12 adapter packages under `packages/adapters/` (`claude-local`, `codex-local`, `cursor-local`, `cursor-cloud`, `gemini-local`, `grok-local`, `hermes`, `hermes-gateway`, `kimi-local`, `openclaw-gateway`, `opencode-local`, `pi-local`), plus Google Antigravity (`agy`) via ACPX sidecar inside `packages/paperclip-runner/` and custom process/HTTP/external adapter plugins.
  - **MCP server & sandbox plugins:** Ships `@paperclipai/mcp-server` (exposing tools such as `paperclipCheckoutIssue`, `paperclipGetIssueWorkspaceRuntime`, `paperclipControlIssueWorkspaceServices`, `paperclipCreateApproval`, etc.) and 10 cloud/remote sandbox provider plugins (`azure-foundry`, `boxd`, `cloudflare`, `createos`, `daytona`, `e2b`, `exe-dev`, `kubernetes`, `modal`, `novita`).

## Scope check

**Verdict: Hybrid — primarily a general AI-company / business-automation control plane, *with* a real coding-agent worktree substrate.**

Paperclip is **not** a lightweight dev-loop tool built for a solo engineer editing one repo; it models org charts, roles, budgets, business goals, chat/email bots, and multi-tenant organizations, requiring Node.js `>=24.11.0`, `pnpm@9.15.4`, PostgreSQL (`embedded-postgres@18.1.0-beta.16` locally), Python 3 (for local subscription sign-in), and a Rust toolchain (or prebuilt `PAPERCLIP_RUNNER_BINARY`). However, it is also **not** non-coding vaporware: its `git_worktree` workspace runtime, atomic issue checkout, 12 coding/gateway adapters, MCP server, and 10 sandbox provider plugins overlap directly with the coding-agent orchestration cluster (`claude-squad`, `orca`, `gastown`, `ouroboros`, `shift`).

## Safety Gate audit

Static source audit of `README.md`, `package.json`, `SECURITY.md`, `.env.example`, `scripts/link-plugin-dev-sdk.mjs`, `packages/shared/src/telemetry/{README.md,config.ts,client.ts}`, `server/src/{config.ts,env-file-policy.ts,startup-refusals.ts,telemetry.ts,sentry.ts}`, `server/src/middleware/{security-headers.ts,private-hostname-guard.ts,local-agent-process-boundary.ts}`, `server/src/secrets/local-encrypted-provider.ts`, `packages/plugins/sandbox-providers/SANDBOX-REQUIREMENTS.md`, and `packages/paperclip-runner/runner/Cargo.toml` at commit `5fbde3b9`:

- **Telemetry (default-on, opt-out):** `packages/shared/src/telemetry/config.ts` enables anonymous usage telemetry **by default**, POSTing batched payloads (`50` events / `512 KB` soft caps) to `https://telemetry.paperclip.ing/ingest` with fallback `https://rusqrrg391.execute-api.us-east-1.amazonaws.com/ingest` (`client.ts:15-16`). The documented contract (`packages/shared/src/telemetry/README.md`) restricts payloads to enums/booleans/counts/buckets (90-day retention), drops search query strings and private repository/skill names (`catalog_skill_slug` emitted only for verified first-party skills), and hashes private repo refs with a per-install salt. Clean opt-out via `PAPERCLIP_TELEMETRY_DISABLED=1`, `DO_NOT_TRACK=1`, CI env vars (`CI`, `CONTINUOUS_INTEGRATION`, `BUILD_NUMBER`, `GITHUB_ACTIONS`, `GITLAB_CI`), or `telemetry.enabled: false`.
- **Observability (opt-in):** OpenTelemetry (`OTEL_EXPORTER_OTLP_ENDPOINT`) and Sentry (`SENTRY_DSN_BACKEND` / `SENTRY_DSN_FRONTEND`, optional peer deps) are off unless explicitly configured; `.env.example` sets `PAPERCLIP_SENTRY_RUN_FAILURES=off`.
- **Auth, binding & HTTP hardening:** Defaults to `local_trusted` loopback binding (`127.0.0.1`, `server/src/config.ts:209`), with explicit `authenticated` mode (`--bind lan` / `--bind tailnet`, Better Auth, `secretsStrictMode` defaults `true` in authenticated mode). Solid defensive middleware:
  - `privateHostnameGuard` (`server/src/middleware/private-hostname-guard.ts`) blocks untrusted `Host` headers (DNS-rebinding defense) and explicitly omits attacker-controlled hostnames from shell-pasteable guidance messages to prevent command injection.
  - `baselineSecurityHeadersMiddleware` (`server/src/middleware/security-headers.ts`) disables `x-powered-by`, sets `X-Content-Type-Options: nosniff`, `X-Frame-Options: SAMEORIGIN`, `Referrer-Policy: strict-origin-when-cross-origin`, restrictive `Permissions-Policy`, conditional HSTS, and `default-src 'none'; frame-ancestors 'none'` on JSON APIs.
  - `local-agent-process-boundary.ts` inspects socket peer PIDs via `/proc` (Linux) or `netstat` (macOS) to distinguish local operator calls from agent runs carrying `PAPERCLIP_RUN_ID`/`PAPERCLIP_AGENT_ID`/`PAPERCLIP_AGENT_KEY_ID`/`PAPERCLIP_RUNNER_INSTANCE_ID`.
  - `startup-refusals.ts` fails closed on unmigrated or drifted DB schemas rather than auto-mutating blindly.
- **Secrets & credentials:** `server/src/secrets/local-encrypted-provider.ts` encrypts stored secrets with **AES-256-GCM** (`createCipheriv("aes-256-gcm", ...)`), derives purpose-scoped instance secrets via **HKDF-SHA256** (`deriveLocalEncryptedInstanceSecret`), publishes newly generated master keys atomically via temp-file + `linkSync` with mode `0o600`, enforces permission checks on read, and also supports AWS Secrets Manager. **Gap noted:** `server/src/config.ts:48` loads a working-directory `.env` (`loadDotenv({ path: CWD_ENV_PATH, override: false })`) unless `PAPERCLIP_DISABLE_CWD_ENV_FILE === "true"` — weaker than `ouroboros`'s 114-key untrusted-`.env` denylist (though `override: false` prevents clobbering existing process env vars).
- **Execution & sandbox boundary:** `packages/plugins/sandbox-providers/SANDBOX-REQUIREMENTS.md` explicitly notes that host-isolation guarantees cover *remote/cloud sandbox providers* only — **not** local host runs, which execute directly on the host with a different trust boundary.
- **Supply chain & lifecycle scripts:** Root `postinstall` (`scripts/link-plugin-dev-sdk.mjs`) only symlinks the in-repo `@paperclipai/plugin-sdk` into workspace-excluded plugin dirs, ignores symlinked dirs, and leaves real installs untouched. However, the dependency surface is **very large**: 13 `pnpm.patchedDependencies` (including `embedded-postgres@18.1.0-beta.16`, `acpx@0.22.0`, `@agentclientprotocol/*`, `@chat-adapter/*`, `postgres@3.4.9`), 25+ `pnpm.overrides`, `better-auth`, `@photon-ai/advanced-imessage`, and a Rust workspace (`paperclip-runner`). `SECURITY.md` is minimal (GitHub Security Advisory link only).

**Safety Gate result:** **PASS (with operational caveats)** — disciplined security engineering (AES-256-GCM + HKDF, DNS-rebinding guard, CSP/headers, socket-PID process boundary, safe `postinstall`, documented telemetry contract). Main caveats: default-on opt-out telemetry, CWD `.env` loading without a denylist, unsandboxed local host runs, beta `embedded-postgres`, and a very large Node+Rust+Postgres+13-patch supply-chain surface.

## How we tested it

**Evidence:** REVIEW

> **Source-grounded review — not run end-to-end hands-on.** The clone at `/tmp/eval-sandbox/paperclip` has no `node_modules/` and no prebuilt native Rust runner (`paperclip-runner`), and this sandbox has no network access to fetch npm/cargo dependencies. Additionally, `package.json` requires **Node.js `>=24.11.0`**, while this host runs **Node v22.22.3**. Therefore, the Paperclip server, React UI, CLI, embedded PostgreSQL database, Rust runner, MCP server, adapters, and the 6,000+ Vitest/Playwright tests were **not** executed. We *did* run 3 dependency-free standalone Node test files under `scripts/` in an isolated `HOME` with telemetry disabled.

```bash
# Executed offline (no node_modules/, no network, telemetry disabled)
HOME=/tmp/eval-sandbox/home-paperclip DO_NOT_TRACK=1 PAPERCLIP_TELEMETRY_DISABLED=1 CI=true \
  node --test \
  /tmp/eval-sandbox/paperclip/scripts/link-plugin-dev-sdk.test.js \
  /tmp/eval-sandbox/paperclip/scripts/application-node-policy.test.mjs \
  /tmp/eval-sandbox/paperclip/scripts/check-no-git-push.test.mjs
# -> tests 30, pass 30, fail 0 (duration_ms 292.84)

# Confirmed blocked offline (missing node_modules / vitest):
HOME=/tmp/eval-sandbox/home-paperclip DO_NOT_TRACK=1 PAPERCLIP_TELEMETRY_DISABLED=1 CI=true \
  node --test /tmp/eval-sandbox/paperclip/packages/shared/src/telemetry/client.test.ts
# -> ERR_MODULE_NOT_FOUND: Cannot find package 'vitest'
```

Note: Documented install paths in `README.md` (`npx paperclipai@latest ...`, managed installs, Docker image) were **not** executed or registry-verified in this offline sandbox.

## Test design

- **Task/corpus:** Full source checkout of `paperclipai/paperclip` at commit `5fbde3b9` (15,672 source files, 6,008 test files, 12 adapter packages, 10 sandbox provider plugins).
- **Baseline:** N/A for `REVIEW` (no live multi-agent orchestration benchmark executed).
- **Harness(es) tested:** Standalone Node `v22.22.3` on 3 dep-free repository script tests (`30/30` pass); no live agent harness (`claude`, `codex`, `agy`, `opencode`, `omp`) executed through Paperclip.
- **Metric:** Static Safety Gate & scope audit, exit codes/pass counts of offline script tests, and comparison against catalog incumbents.
- **Reproduce:** Clone `paperclipai/paperclip` at `5fbde3b9` and run the `node --test` command above. Full product verification requires Node `>=24.11.0`, `pnpm@9.15.4`, Rust (or `PAPERCLIP_RUNNER_BINARY`), and network access (unverified here).

## Overlap check vs. incumbents

- **vs `claude-squad` (`KEEP` in eval / `RUN`, AGPL-3.0-only):** Opposite ends of the weight spectrum. `claude-squad` is a 4.9 MB Go/tmux TUI for juggling interactive coding-agent sessions in parallel worktrees (no headless mode, no server/DB, AGPL-3.0). Paperclip is MIT, headless/API/mobile-first, and adds org charts, budgets, approvals, schedules, secrets, and 10 cloud sandbox plugins — at ~1,000× the operational footprint.
- **vs `orca` (`discovery-log` / `RUN`, MIT):** Closest UX neighbor on multi-agent parallel worktrees + mobile companion + cross-harness control. `orca` is a developer-focused desktop ADE (WebGL terminals, click-to-context Design Mode, fan-one-prompt-across-agents, native GitHub/Linear). Paperclip is a server-centric *company* control plane (embedded Postgres, org hierarchies, budget hard-stops, approval workflows, chat/email connectors) rather than an interactive desktop ADE.
- **vs `gastown` (`discovery-log` / `RUN`, MIT):** Both are heavy autonomous multi-agent substrates with persistent state and crash recovery. `gastown` is laser-focused on software repos (Go + Dolt + Beads + tmux, Bors-style bisecting Refinery merge queue, 3-tier watchdog, 20–30 coding polecats). Paperclip generalizes to mixed business/engineering teams with a web UI, multi-org tenancy, RBAC, secrets vault, and budgets — trading `gastown`'s specialized bisecting merge queue for enterprise governance and SaaS connectors.
- **vs `ouroboros` (`CONDITIONAL` / `REVIEW`, MIT):** Different core thesis. `ouroboros` enforces spec-first requirements (`<= 0.2` ambiguity gate) and blind-worker Stage 1 mechanical verification before approving a change. Paperclip coordinates *who* runs *which* tasks under *what* budgets/approvals, with lighter spec-enforcement semantics and far broader org/connector scope.
- **vs `shift` (`CONDITIONAL` / `REVIEW`, MIT):** `shift` focuses tightly on single-bug **competing patches + blind spec/differential tests + judge** inside isolated Git worktrees (MCP/CLI/desktop, zero telemetry, no OS sandbox). Paperclip does not default to rival-patch Arena races, but adds persistent org scheduling, budgets, cloud sandbox plugins, and cross-department task management.

## What worked

- **Real engineering depth behind the viral headline:** 7,500+ merged PRs, 6,008 test files, genuine `git_worktree` lifecycle/incoherence/quarantine/compaction services, atomic issue checkout locks, and 10 pluggable cloud sandbox providers — not a thin prompt wrapper.
- **Thoughtful security architecture:** AES-256-GCM secrets + HKDF-SHA256 instance secrets, `privateHostnameGuard` DNS-rebinding defense (refusing to echo untrusted Host headers), strict JSON CSP/security headers, socket-PID local process boundary (`local-agent-process-boundary.ts`), safe `postinstall`, and a well-documented telemetry contract with standard `DO_NOT_TRACK=1` / `CI` opt-outs.
- **Broadest adapter/harness roster in this cluster:** First-class local adapters for `claude`, `codex`, `opencode`, `pi`, `cursor`, `gemini`, `grok`, `kimi`, plus `hermes`, `openclaw-gateway`, `cursor-cloud`, and Antigravity (`agy`) via ACPX sidecar — plus an MCP server.
- **MIT license & clean self-hosted architecture:** Permissive license (unlike AGPL-3.0 `claude-squad`) with documented multi-org isolation and opt-in OTel/Sentry.

## What didn't work or surprised us

- **Enormous scope & operational bloat for pure dev-loop work:** 15,672 source files, Node `>=24.11.0`, `pnpm@9.15.4`, `embedded-postgres@18.1.0-beta.16` (or external Postgres), Python 3, Rust native runner, 13 patched npm dependencies, and 25+ overrides — plus org charts, CEO/CTO hierarchies, Teams/Slack/Discord/Telegram/AgentMail connectors, and Databases & Records. Massive overkill compared to `claude-squad`, `orca`, or `shift` if you just want parallel coding agents.
- **Default-on opt-out telemetry:** Enabled out of the box to `telemetry.paperclip.ing/ingest` (and an AWS API Gateway fallback) unless disabled via env var, CI, or config.
- **Local runs are unsandboxed:** Host-isolation requirements in `SANDBOX-REQUIREMENTS.md` apply only to remote/cloud sandbox providers, not local host execution.
- **CWD `.env` loaded by default:** `server/src/config.ts:48` loads `.env` from `process.cwd()` (`override: false`) unless `PAPERCLIP_DISABLE_CWD_ENV_FILE=true` — no explicit untrusted-key denylist.
- **Offline verification severely limited:** Host Node `v22.22.3` < required `>=24.11.0` and missing `node_modules/` / Rust runner meant only 3 dep-free script tests (`30/30`) could run; zero live server/UI/adapter runs.
- **No `omp` adapter** (only a passing mention in `doc/README-draft.md:78`).

## Agent / harness compatibility

> Per [ADR-0007](https://github.com/mattbutlerengineering/ai-tooling/blob/main/docs/adr/0007-multi-agent-harness-evaluations.md); distinguishes documented/source support from what was actually tested here.

| Agent / harness | Support | Integration / lock-in | Tested here? |
|-----------------|---------|-----------------------|--------------|
| Claude Code (`claude`) | native | `packages/adapters/claude-local` (API key or local subscription login + session resume); MCP client to `@paperclipai/mcp-server` | no |
| Codex (`codex`) | native | `packages/adapters/codex-local` + `paperclip-runner` ACPX profiles (API key or local subscription login) | no |
| Antigravity (`agy`) | partial | ACPX sidecar profile in `paperclip-runner` + `server/src/services/antigravity-connection-probe.ts` (requires explicit provider model; no standalone `packages/adapters/` dir) | no |
| OpenCode (`opencode`) | native | `packages/adapters/opencode-local` | no |
| OMP (`omp`) | none | No adapter or runner support (only passing mention in `doc/README-draft.md:78`) | no |
| Other agents | native | `cursor-local`, `cursor-cloud`, `gemini-local`, `grok-local`, `hermes`, `hermes-gateway`, `kimi-local`, `openclaw-gateway`, `pi-local`, custom process/HTTP/plugin adapters, and `@paperclipai/mcp-server` | no (3 dep-free script tests only) |

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | neutral (source-reviewed) | Atomic checkout locks, `git_worktree` branch-incoherence checks, and dirty-worktree quarantine protect concurrent work at the repo layer; no live agent run or bisecting merge queue (unlike `gastown`) or blind spec tests (unlike `shift`/`ouroboros`) exercised. |
| Speed | - | Heavy Node+Postgres+Rust server stack and heartbeat/approval orchestration add significant setup and runtime overhead vs lightweight CLI/TUI tools (`claude-squad`). |
| Maintainability | - | Massive 15,672-file monorepo with 13 patched dependencies, 25+ overrides, beta `embedded-postgres`, and mixed Node/Rust/Python requirements. |
| Safety | + (with caveats) | Clean Safety Gate pass: AES-256-GCM + HKDF secrets, DNS-rebinding guard, CSP/headers, socket-PID process boundary, safe `postinstall`, and 10 optional cloud sandbox plugins. Caveats: default-on opt-out telemetry, CWD `.env` loading without a denylist, and unsandboxed local host runs. |
| Cost Efficiency | + (design) | Scoped company/agent/project budgets with warning thresholds and hard stops explicitly mitigate runaway agent spend (untested live); self-hosted MIT with BYO subscriptions/keys. |
| Verifiability | + (design) | Durable activity logs, work products, document revisions, run logs, 6,008 test files, and `30/30` passing offline policy tests; weakened here by `REVIEW`-only status (no live product/DB/adapter run). |

## Verdict

**CONDITIONAL** — `adopt-if: self-hosted-multi-org-agent-control-plane-with-budgets-and-sandboxes`

**Skip for standard coding workflows.** If your goal is running parallel coding agents on software repos, Paperclip's "run an AI company" framing (org charts, CEO/CTO hierarchies, chat/email connectors, Databases & Records) and operational weight (15,672 files, Node `>=24.11.0`, embedded Postgres 18 beta, Rust runner, Python 3, 13 patched deps) are substantial bloat compared to coding-native incumbents: **`claude-squad`** (lightweight TUI), **`orca`** (desktop ADE + parallel worktrees), **`shift`** (competing-patch Arena + blind spec tests), **`ouroboros`** (ambiguity-gated specs + blind Stage 1 checks), and **`gastown`** (repo-native bisecting merge queue for large fleets).

Keep it at **CONDITIONAL** rather than `SKIP` only because the engineering underneath is real, MIT-licensed, and passed our static Safety Gate cleanly — adopt (after a networked Node 24+ smoke test and setting `DO_NOT_TRACK=1` / `PAPERCLIP_TELEMETRY_DISABLED=1`) **only if** you specifically want a self-hosted, multi-organization control plane that combines coding-agent `git_worktree` orchestration with **budget hard-stops, approval governance, scheduled routines, encrypted secrets, and pluggable cloud sandboxes** (`e2b`, `daytona`, `modal`, `cloudflare`, `kubernetes`).

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [paperclip](https://github.com/paperclipai/paperclip) | platform | MIT self-hosted AI-agent "company" control plane (Node 24+, Postgres, React, Rust runner) combining org charts, budgets, approvals, routines, and encrypted secrets with real `git_worktree` execution, 12 coding/gateway adapters, MCP server, and 10 cloud sandbox plugins | Coordinating persistent fleets of heterogeneous agents across business and coding work with runaway-cost hard-stops, governance gates, and audit trails rather than ad-hoc terminal tabs | claude-squad, orca, gastown, ouroboros, shift, agent-orchestrator |
