# Evaluation: sandcastle

**Repo:** [mattpocock/sandcastle](https://github.com/mattpocock/sandcastle)
**Stars:** 9,638 | **Last updated:** 2026-12-23 (pushed) | **License:** MIT
**Last verified:** 2026-12-23
**Dev loop stage:** Implement (Agent Orchestration / Sandboxing)
**Layer:** Tooling
**Agents / harnesses:** claude, codex, opencode, other (cursor, copilot, pi, vibe)

---

## What it does

sandcastle (npm: `@ai-hero/sandcastle`, v0.20.0 at commit `0ac728e`) is a TypeScript library and CLI for orchestrating AI coding agents in isolated sandboxes for AFK loops, parallel issue workers, and implement→verify→review pipelines. The core API is `run({ agent, sandbox, prompt / promptFile, branchStrategy })`, complemented by `createSandbox()` (now supporting `branchStrategy: { type: "head" }` on bind-mount/no-sandbox providers), `createWorktree()`, `interactive()`, structured typed output (`Output.object()` with Zod/Standard Schema), session capture/`resume()`/`fork()`, host vs. sandbox lifecycle hooks, `{{KEY}}` + `` !`command` `` prompt interpolation, and `AbortSignal` cancellation on `sandbox.exec()`.

Since the v0.12.0 evaluation, sandcastle expanded sharply:
- **11 sandbox providers** (`package.json` exports):
  - **Native OS (daemonless, no image):** `seatbelt()` (macOS 14+ `/usr/bin/sandbox-exec`) and `bwrap()` (Linux/WSL2 Bubblewrap).
  - **Bind-mount containers:** `docker()` and `podman()` (now with `runArgs` validation, `engineEnv` secret-off-argv forwarding, and a host-side `containerWatcher` that removes containers if the parent Node process is `SIGKILL`ed).
  - **Cloud / isolated (repo copied in/out):** `e2b()`, `modal()`, `sprites()`, `vercel()`, `daytona()`, and `cloudflare()` (HTTP bridge Worker in `cloudflare-bridge/`).
  - **Host-direct:** `noSandbox()`.
- **7 agent providers** (`src/AgentProvider.ts`): `claudeCode()`, `codex()`, `opencode()`, `cursor()`, `copilot()`, `pi()`, and `vibe()` (Mistral Vibe). `claudeCode()`, `codex()`, and `opencode()` now accept typed `config` objects generated from upstream schemas.
- **CLI surface** (`src/cli.ts`): `init`, `docker build-image` / `remove-image`, and `podman build-image` / `remove-image`. Scaffolds 5 templates (`blank`, `simple-loop`, `sequential-reviewer`, `parallel-planner`, `parallel-planner-with-review`) under `.sandcastle/`, with non-Node package-manager detection and Node major matching from `package.json` / `.nvmrc` / `.node-version`.

## Safety Gate audit (v0.20.0, commit `0ac728e`)

| Check | Finding |
|-------|---------|
| **Package & runtime deps** | `@ai-hero/sandcastle` v0.20.0, MIT. Only 2 runtime dependencies (`@clack/prompts`, `@standard-schema/spec`); cloud SDKs are optional peer deps; `files: ["dist"]`. No consumer `postinstall` script (`prepare: "husky"` is repo-dev only). Per `CHANGELOG.md` (`181c1fd`), bundled `undici` (7.30.5) and `effect` (3.22.6) were updated for security fixes. |
| **Container execution (`docker()` / `podman()`)** | Runs as host `uid:gid` (checked against image UID), default `selinuxLabel: "z"`, supports `network`, `capDrop`, `groups`, `devices`, `cpus`, `memory` (with matching `--memory-swap`), `pidsLimit`, and `runArgs`. `DOCKER_OWNED_RUN_FLAGS` (`src/engineRunArgs.ts`) blocks flags Sandcastle owns (`-e`, `-v`, `-u`, `--network`, `--cap-drop`, etc.), while other flags pass through unchecked (documented: including `--privileged`). `containerWatcher.ts` spawns a detached `sh` (or `node` on Windows) watcher that runs `<engine> rm -f <name>` on parent EOF/SIGKILL (30 s timeout; won't survive whole-cgroup/CI-job kills). |
| **Native sandboxing (`seatbelt()` / `bwrap()`)** | `seatbelt()` (`src/seatbeltProfile.ts`) generates a deny-default SBPL profile passed to `/usr/bin/sandbox-exec` using `-D` params (no interpolated path strings). Allows system read roots (`SYSTEM_READ_ROOTS`), writable worktree + git dirs + private `HOME`/`TMPDIR`; denies container-engine sockets (`~/.docker`, `~/.colima`, `~/.orbstack`, `~/.lima`, `~/.rd`, Podman machine dirs, `/private/var/run/docker.sock`, `com.docker.vmnetd.sock` via `seatbeltContainerEngines.ts`), denies XPC (`mach-lookup`), denies `file-write*` on git control paths + `file-write-unlink` on anchors, and denies `fcntl` 80/110. `network: "host"` is default; `network: "none"` blocks all IP incl. loopback (`seatbeltOptIn.ts`). `fsevents: false` by default. `docs/guide/kinds-of-sandbox.md` candidly documents limits: shared kernel, Keychain not guaranteed isolated, `file-read-metadata` leaks existence/size/mtime outside sandbox, `setsid`/`setpgid` children outlive `close()`, localhost reachable by default. `bwrap()` adds PID namespace isolation and private `/home/agent` + `/tmp`, but has no `network: "none"` option. |
| **Host git hardening** | Strong defense-in-depth. `protectGitMounts.ts` mounts `.git/config`, `config.worktree`, `hooks`, `info`, `commondir`, linked worktree admin files, and worktree `.git` pointer read-only and anchors intermediate dirs against rename/swap. `hostGitConfig.ts` neutralizes `core.fsmonitor`, `core.hookspath`, `core.pager`, `core.editor`, `sequence.editor`, `diff.external`, `gpg.*`, `protocol.ext.allow`, `submodule.recurse`, `fetch.recursesubmodules`, `credential.helper`, `filter.*`, `merge.driver`, `remote.*pack`, `http.cookiefile`, `http.savecookies`, `maintenance.auto`, `gc.auto`. Note: `protectGitMounts.ts` creates missing empty `config.worktree`, `hooks/`, `info/`, and `commondir` (`./\n`) in `.git/` on the host so overlays can bind them. |
| **Secret & env forwarding** | `EnvResolver.ts` reads **only** keys declared in `.sandcastle/.env` (falling back to `process.env[key]` only for declared keys; repo-root `.env` is ignored). `engineEnv.ts` passes container env via `-e KEY` plus child process environment (keeping secret values off `docker`/`podman` argv/`ps`), except CLI/dynamic-loader keys (`HOME`, `PATH`, `DOCKER_*`, `PODMAN_*`, `LD_*`, `DYLD_*`, proxies, etc.). Caveats: `noSandbox()` spreads full `process.env`; no sandbox filters outbound egress by default, so any secret injected into a sandbox can be exfiltrated by prompt-injected code. |
| **Host credential reads** | `os.homedir()` is used only for (1) session capture/resume lookup (`~/.claude/projects`, `~/.codex/sessions`, etc. in `SessionStore.ts`), (2) `seatbeltContainerEngines.ts` deny-list paths, (3) `hostPathToolchain.ts` `PATH` filtering (explicitly excludes `homedir()` and install roots containing `.git`), and (4) tilde expansion in explicit user `mounts`. Never mounts or reads `~/.ssh`, `~/.aws`, `~/.claude`, or `~/.codex` into sandboxes automatically. |
| **Telemetry / phone-home** | No product telemetry, analytics, or crash-reporting calls found in `src/`. Only `User-Agent: ai-hero-sandcastle/<version>` headers on E2B (`src/sandboxes/e2b.ts`) and Cloudflare (`src/sandboxes/cloudflareHttp.ts`) API calls (disclosed in `CHANGELOG.md` `89d533a`). `InitService.ts` explicitly sets `enable_telemetry = false` in the scaffolded Mistral Vibe Dockerfile. |
| **Prompt interpolation & agent flags** | `PromptArgumentSubstitution.ts` marks template `` !`command` `` blocks with `\u0001` (stripping raw markers from input and args), skips HTML comments, and shell-quotes `{{KEY}}` args substituted inside shell blocks (`9d2e03f`), preventing arg-injected command execution. Non-interactive agent runs pass permission-bypass flags inside sandboxes (`--dangerously-skip-permissions` for Claude Code/OpenCode, `approval_policy="on-request"` + `sandbox_mode="danger-full-access"` for Codex); `noSandbox()` omits `--dangerously-skip-permissions`. |
| **Config mutations** | `sandcastle init` writes only under `.sandcastle/` (plus optional `gh label create "Sandcastle"` deferred until after scaffold succeeds, and optional `zod` install via detected package manager). |
| **Recent security track record** | `CHANGELOG.md` v0.20.0 documents 6 distinct fixes under commit `431582a` addressing sandbox-escape / host-file-modification cases across `bwrap()`, `seatbelt()`, `docker()`, `podman()`, custom bind-mount providers, session capture, and repo-config program execution. Fast remediation is positive; it also reflects how subtle bind-mount/git/session escape vectors are pre-1.0. |

## How we tested it

**Evidence:** RUN

This evaluation combines the **prior hands-on v0.12.0 CLI/scaffold run (2026-10-16)** with a **new v0.20.0 source-level Safety Gate audit and isolated host substrate probes (2026-12-23)**. It is `RUN`, not `MEASURED`: no end-to-end coding agent ran inside a sandbox and no with/without baseline comparison exists.

### New in v0.20.0 (2026-12-23, `/tmp/eval-sandbox/sandcastle` at `0ac728e`)

Source clone has **151 `.test.ts` files** (`src/`, `src/sandboxes/`, `tests/`), **no `node_modules/` and no `dist/`**, and global `vitest`/`tsc`/`tsup`/`tsx`/`biome`/`oxlint` binaries are absent. With no network access inside this evaluation environment, the vitest suite could not be installed or executed offline. Host substrate probes were run with isolated `HOME=/tmp/eval-sandbox/home-sandcastle`:

```bash
# Runtime & local sandbox binaries
node -v && npm -v
# -> v22.22.3 / 10.9.8
which sandbox-exec bwrap podman docker git
# -> /usr/bin/sandbox-exec, bwrap not found, podman not found, /usr/local/bin/docker, /usr/bin/git
sw_vers && uname -sm
# -> macOS 26.5.2 (25F84), Darwin arm64

# Docker daemon reachability probe (sandboxed)
docker info --format '{{.ServerVersion}} {{.OperatingSystem}}'
# -> WARNING: Error loading config file: open /Users/mbutler/.docker/config.json: operation not permitted
# -> permission denied while trying to connect to the docker API at unix:///var/run/docker.sock

# Exact macOS Seatbelt nesting probe from src/seatbeltPreflight.ts
env HOME=/tmp/eval-sandbox/home-sandcastle /usr/bin/sandbox-exec -p '(version 1)(allow default)' -- /usr/bin/true
# -> sandbox-exec: sandbox_apply: Operation not permitted
# -> rc=71
```

Static checks verified `src/templates/parallel-planner/main.mts` (now 217 lines, `z.object` typed `plan.output.issues` inferred through `issues.map((issue) => ...)`) and `src/version.ts` / `package.json` (`0.20.0`).

### Prior hands-on baseline (v0.12.0, 2026-10-16)

Installed `@ai-hero/sandcastle` v0.12.0 via `npm i -D @ai-hero/sandcastle typescript tsx @types/node` (7 s, 14 packages, 0 vulnerabilities) in five throwaway git repos under `/tmp/eval-sandcastle/`:
- `npx sandcastle init` succeeded (`rc=0`) for all 5 templates (`blank` 12 lines, `simple-loop` 50 lines, `sequential-reviewer` 119 lines, `parallel-planner` 204 lines, `parallel-planner-with-review` 226 lines).
- `tsc --strict` passed on `blank`, `simple-loop`, and `sequential-reviewer`; v0.12.0 failed on `parallel-planner` and `parallel-planner-with-review` (8× `TS7006` implicit `any`).
- Running `npx tsx .sandcastle/main.mts` (`simple-loop`) without a Docker daemon exited non-zero after 2.0 s with `WorktreeError: Provider 'docker' create failed: Image 'sandcastle:t-simple-loop' not found locally` and left 2 preserved worktrees/branches under `.sandcastle/worktrees/` after 2 failed runs.
- `npx sandcastle docker build-image` exited with `ERROR: failed to connect to the docker API at unix:///var/run/docker.sock`.

## Test design

- **Task/corpus:** (1) v0.20.0 source audit of sandbox, git-hardening, env, prompt, CLI, and agent modules (commit `0ac728e`); (2) isolated host substrate probes (`docker info`, `sandbox-exec`) on macOS 26.5.2 arm64; (3) prior v0.12.0 scaffold + `tsc --strict` + daemon-less `simple-loop` run across 5 fresh git repos.
- **Baseline:** none (no without-sandcastle agent-task arm).
- **Harness(es) tested:** CLI/source only; no live agent harness (`claude`, `codex`, `agy`, `opencode`, `omp`) executed inside a sandbox.
- **Metric:** Safety Gate findings, exit codes, binary/substrate probe outputs, template generation & `tsc --strict` results (v0.12.0), test suite inventory (151 files in v0.20.0).
- **Reproduce:** Clone `mattpocock/sandcastle` at `0ac728e` and inspect the cited modules; run `env HOME=/tmp/eval-sandbox/home-sandcastle /usr/bin/sandbox-exec -p '(version 1)(allow default)' -- /usr/bin/true` (macOS nested-sandbox check) and `docker info`. For full tests on an unconstrained host with network: `npm ci && npm test`.

## Agent / harness compatibility

| Harness | Support | Integration / lock-in | Tested in this eval? |
|---------|---------|------------------------|----------------------|
| `claude` | First-class | `claudeCode()` provider (`--settings`, `maxTurns`, `maxBudgetUsd`, session resume/fork) | no (source/template only) |
| `codex` | First-class | `codex()` provider (`-c key=TOML` typed config, session resume/fork) | no (source only) |
| `agy` | Unsupported | No built-in provider; requires custom `AgentProvider` wrapper | no |
| `opencode` | First-class | `opencode()` provider (`OPENCODE_CONFIG_CONTENT` typed config, v1/v2 session export/import) | no (source only) |
| `omp` | Unsupported | No built-in provider; requires custom `AgentProvider` wrapper | no |
| `other` | First-class | Built-in `cursor()`, `copilot()`, `pi()`, `vibe()` (Mistral Vibe) + community provider API | no (source only) |

## What worked

- **Exceptionally serious sandbox & git-hardening engineering.** Read-only git control overlays (`protectGitMounts.ts`), host-git config neutralization (`hostGitConfig.ts`), secret-off-argv env passing (`engineEnv.ts`), detached `containerWatcher` cleanup on parent `SIGKILL`, strict `.sandcastle/.env` key allowlisting (`EnvResolver.ts`), shell-quoted prompt args (`PromptArgumentSubstitution.ts`), and 6 security fixes shipped in `431582a` put sandcastle well ahead of typical agent wrapper scripts.
- **Native daemonless sandboxes remove the biggest adoption hurdle.** Adding `seatbelt()` (macOS 14+) and `bwrap()` (Linux/WSL2) eliminates the mandatory Docker image build for local dev loops, while preserving `docker()`, `podman()`, and 6 cloud VM/container providers behind the same `SandboxProvider` interface.
- **Zero telemetry and minimal runtime dependencies.** Only `@clack/prompts` and `@standard-schema/spec`; no silent credential harvesting or analytics phone-home; MIT license.
- **Fast CLI/scaffold path (verified in v0.12.0).** Scriptable `sandcastle init` flags generated all 5 templates cleanly (7 s install, 0 vulnerabilities at v0.12.0).
- **Honest failure modes and documented threat boundaries.** `seatbeltPreflight.ts` fails loudly on nested Seatbelt (`rc=71` matches our live probe); `kinds-of-sandbox.md` clearly states what native sandboxes do and do not stop (Keychain, localhost, detached processes, metadata leaks).

## What didn't work or surprised us

- **Still could not run an end-to-end sandboxed agent or the v0.20.0 vitest suite here.** No `node_modules/` and no network blocked `vitest`; Docker socket access was denied in this environment; and macOS refused nested `sandbox-exec` (`rc=71`). Every runtime claim about `seatbelt()`, `bwrap()`, `docker()`, `createSandbox()`, `fork()`, and `Output.object()` remains source-verified rather than measured.
- **Active pre-1.0 security surface.** Commit `431582a` fixed 6 separate host-file-write/code-exec escape paths across bind-mount providers, session capture, and repo config in a single release. Great responsiveness, and also proof that you must stay current on upgrades and treat `0.x` isolation layers cautiously.
- **Egress is open by default across every sandbox provider.** Prompt-injected code can still exfiltrate repo contents and any secret passed via `.sandcastle/.env` unless you configure `network: "none"` (`seatbelt`), an internal Docker network, or cloud egress controls.
- **`noSandbox()` inherits full `process.env`, and `docker({ runArgs })` passes non-owned flags (including `--privileged`) unchecked.** Misconfiguration can quietly undo isolation.
- **Not a plugin or drop-in wrapper for existing interactive sessions.** It is a separate TypeScript orchestration runtime you write and maintain (`main.mts`, Dockerfiles/hooks, prompts) — heavier than worktree helpers, and missing `agy` / `omp` providers.
- **Failed runs leave git state behind (observed in v0.12.0).** Two failed daemon-less runs preserved two worktrees and `sandcastle/worker/*` branches under `.sandcastle/worktrees/` (v0.20.0 intentionally preserves locked/dirty worktrees and exposes `preservedWorktreePath`, which is safer against data loss but still leaves cleanup to the operator).
- **v0.12.0 strict-TS template errors not re-run.** `tsc` was not available offline to verify whether the 8× `TS7006` implicit-any errors seen in v0.12.0 on `parallel-planner` and `parallel-planner-with-review` are resolved in v0.20.0.

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | neutral | v0.12.0 scaffolded 5/5 templates (3/5 `tsc --strict`); v0.20.0 source adds typed agent configs and `stopReason` handling, but zero agent task outputs were produced or oracle-scored |
| Speed | neutral | v0.12.0 install 7 s and instant `init`; native `seatbelt()`/`bwrap()` skip container startup/image builds (source-verified), but parallel-agent speedup is unmeasured |
| Maintainability | neutral | Clean modular TypeScript API and 151 test files upstream, but adopters own bespoke orchestration scripts (12–226 lines+) and provider configs in `.sandcastle/` |
| Safety | + | Strong defense-in-depth verified in v0.20.0 source (`seatbeltProfile.ts`, `protectGitMounts.ts`, `hostGitConfig.ts`, `engineEnv.ts`, `EnvResolver.ts`, `containerWatcher.ts`, `PromptArgumentSubstitution.ts`, `431582a` fixes); tempered by open default egress, shared-kernel limits on native providers, and lack of a live escape/containment run |
| Cost Efficiency | neutral | MIT/free library with zero telemetry and explicit `maxTurns`/`maxBudgetUsd` support on `claudeCode()`; cloud providers incur vendor costs; no token/cost measurements |
| Verifiability | + | Branch/worktree isolation (`branch`, `merge-to-head`), `RunResult.commits` scoped to agent commits, typed `Output.object()` validation, and explicit `AgentError.commits` / `preservedWorktreePath` make agent output auditable; unmeasured end-to-end |

## Verdict

**CONDITIONAL** — `adopt-if: programmatic-sandboxed-afk-loops`

v0.20.0 is the strongest MIT-licensed TypeScript agent-orchestration + sandboxing engine in this catalog: its Safety Gate audit passes cleanly (no telemetry, strict `.sandcastle/.env` allowlisting, secret-off-argv container env, comprehensive host-git config neutralization, read-only git control overlays, detached container reaper, and rapid security patching), and native `seatbelt()`/`bwrap()` providers remove the Docker daemon barrier that limited v0.12.0. It remains `CONDITIONAL` (not `ADOPT`) because it is still pre-1.0 (`0.20.0`) with a recently patched 6-bug escape cluster (`431582a`), open egress by default, no built-in `agy`/`omp` providers, and **no measured end-to-end agent-in-sandbox run** in this environment.

**Adopt if** you need scripted, programmatic, sandboxed AFK loops or multi-phase implement→verify→review pipelines in TypeScript across `claude`, `codex`, `opencode`, `cursor`, `copilot`, `pi`, or `vibe` — and run a quick live smoke test of `seatbelt()`/`bwrap()`/`docker()` on your target host first.

**How it compares to neighbors:**
- **vs. `code-on-incus` (`coi`, `discovery-log`):** `coi` gives each agent a full Linux Incus/LXD system container (root, systemd, Docker-in-container) plus *active* intrusion detection/auto-kill, but requires Linux (or a VM on macOS) and remains unverified hands-on. Sandcastle trades full-machine systemd/active-defense for far wider portability (macOS `seatbelt`, Linux `bwrap`, Docker/Podman, 6 cloud providers) and programmatic multi-agent orchestration (typed outputs, session fork/resume, branch strategies).
- **vs. `worktrunk` (`wt`, `CONDITIONAL`):** `worktrunk` (`MEASURED`, dual MIT/Apache-2.0) is a fast, lightweight CLI strictly for managing git worktrees — zero sandboxing, zero orchestration loop, works with *any* agent (`agy`, `omp`, `claude`, `codex`) out of the box. Pick `worktrunk` when you supervise interactive parallel sessions on a trusted host; pick `sandcastle` when you want AFK execution inside a process/container/microVM boundary.
- **vs. `claude-squad` (`KEEP`, AGPL-3.0-only):** `claude-squad` is an interactive tmux + worktree Bubble Tea TUI (cannot run headless; requires a real TTY) with a copyleft AGPL-3.0 license and no OS/container sandboxing. Sandcastle is MIT-licensed, headless/scriptable, and sandboxed — the better fit for automated pipelines and permissive-license stacks, while `claude-squad` stays simpler for hands-on parallel terminal watching.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [sandcastle](https://github.com/mattpocock/sandcastle) | framework | Orchestrate sandboxed coding agents in TypeScript | Need programmatic control over agent spawning and isolation | claude-squad, code-on-incus, worktrunk, gastown |
