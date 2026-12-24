# Evaluation: nono

**Repo:** [nolabs-ai/nono](https://github.com/nolabs-ai/nono)
**Stars:** 5,566 | **Last updated:** 2026-12-23 (pushed) | **License:** Apache-2.0
**Last verified:** 2026-12-23
**Dev loop stage:** Implement (Agent Orchestration / Sandboxing)
**Layer:** Infrastructure
**Agents / harnesses:** claude, codex, opencode, other (pi, copilot, goose, hermes, openclaw)

---

## What it does

nono (v0.84.0 at commit `d51bd46`, Rust 2024 edition, `rust-version = "1.95"`) is an unprivileged, single-binary, kernel-enforced agent runtime security CLI built by the Sigstore team (Luke Hinds / `nolabs-ai`). It wraps coding agents and individual tools inside OS-level capability sandboxes — macOS Seatbelt, Linux Landlock LSM (with optional seccomp/namespace/mount-masking fallback), and WSL2 — without requiring Docker, VMs, or root privileges.

Beyond bare filesystem/network isolation, the workspace spans five Rust crates (`nono`, `nono-cli`, `nono-host`, `nono-proxy`, `nono-test-support`) plus C FFI bindings (`bindings/c`):
- **Per-tool ephemeral sandboxes** (`crates/nono-cli/src/tool-sandbox/`): isolate sub-commands invoked by an agent with separate file, network, env, and credential policies (e.g., `aws` can use a credential while `curl` cannot; `git` can call `ssh` while the agent cannot).
- **L7 proxy & phantom tokens** (`crates/nono-proxy/`): keeps real API keys outside the agent sandbox, exposes `nono_<64hex>` placeholder nonces (`token.rs`), and injects real credentials only on matching upstream routes with HTTP method/path filtering.
- **Supply chain & skill attestation** (`crates/nono/src/trust/`): Sigstore-based signing/verification of skills, hooks, and instruction files.
- **Cryptographic audit trail** (`audit_ledger.rs`, `audit_integrity.rs`, `audit_attestation.rs`): tamper-evident session logs with optional signing and output redaction (`ScrubPolicy`).
- **Atomic rollback & recovery** (`crates/nono/src/undo/`): content-addressable SHA-256 object store with Merkle tree integrity verification and per-file atomic rename restore (requires supervised execution via `--rollback`).
- **Split supervisor & optional platform control plane** (NEP-0007 `nono-host`, `platform_client.rs`, `login_cmd.rs`): host-side credential proxy and supervisor decisions for guest/VM setups, plus optional remote session/profile management (`@platform`).

Composable JSON profiles define grants and denies (`crates/nono-cli/data/policy.json`, `network-policy.json`). Community/first-party agent packs are documented as hosted at `registry.nono.sh`, with local profile inheritance supported via `nono profile init`.

## Safety Gate audit (v0.84.0, commit `d51bd46`)

| Check | Finding |
|-------|---------|
| **License, crate & build scripts** | Apache-2.0 (`Cargo.toml`). `workspace.lints.clippy.unwrap_used = "deny"`, release profile uses `panic = "abort"`, `lto = "thin"`, `strip = true`. Both `crates/nono/build.rs` and `crates/nono-cli/build.rs` only read local JSON schemas/data files (`policy.json`, `network-policy.json`, `nono-profile.schema.json`, `capability-manifest.schema.json`, `profile-authoring-guide.md`) and generate Rust types/constants into `OUT_DIR` via `typify` — no network calls or arbitrary shell execution at build time. Requires Rust `1.95` (not available on this host). |
| **macOS Seatbelt isolation (`crates/nono/src/sandbox/macos.rs`)** | Uses private C FFI `sandbox_init` plus `sandbox_extension_issue_file` / `sandbox_extension_consume` / `sandbox_extension_release`. Emits `(deny default)` with `process-fork`, `sysctl-read`, `ipc-posix-shm-*`, and scoped `process-info*` (`self` + `same-sandbox`). **Important nuance:** emits a blanket **`(allow mach-lookup)`** and relies on 5 explicit denies (`com.apple.SecurityServer`, `com.apple.securityd`, `com.apple.security.keychaind`, `com.apple.secd`, `com.apple.security.agent`) plus `(deny mach-priv*)` — a looser posture than `sandcastle`'s deny-by-default `mach-lookup`. Note: clients that authorize Keychain access re-allow those services later in the profile (Seatbelt last-matching-rule wins). |
| **Linux Landlock isolation (`crates/nono/src/sandbox/linux.rs`)** | Uses `landlock = "0.4.7"` with `PreparedLandlockSandbox` raw-syscall application post-`clone(2)`, plus `linux_namespace.rs`, `linux_mount_mask.rs`, `linux_mount_watch.rs`, and optional seccomp network fallback (`SeccompNetFallback`). Note from `setup.rs`: WSL2 seccomp user-notification returns `EBUSY` (`microsoft/WSL#9548`). `SECURITY.md` candidly states nono is a shared-kernel capability sandbox (not a VM/hypervisor), security guarantees are **not yet stable**, and **"Use in production environments is not recommended at this stage."** |
| **Network filtering & proxy (`network-policy.json`, `nono-proxy`)** | Strong architecture: domain allowlists grouped by role (`llm_apis`, `package_registries`, `github`, `gitlab`, `sigstore`, `documentation`, `google_cloud`, `azure`, `aws_bedrock`), L7 HTTP method/path enforcement, and optional TLS interception. **Default caveat:** the base `default` profile in `crates/nono-cli/data/policy.json` sets `"network": { "block": false }` — network restriction depends on the selected profile or explicit `--block-net`/proxy flags. |
| **Credentials, Keychain & `--trust-proxy-ca`** | `crates/nono/src/keystore.rs` supports `env://`, `file://`, `op://` (1Password), `bw://` (Bitwarden), `apple-password://`, and `keyring://` (`system-keyring` feature enabled by default in `nono-cli`), wrapping values in `Zeroizing<String>`. `nono-proxy/src/token.rs` mints `nono_<64hex>` phantom nonces. **Two material Keychain caveats:** (1) per `docs/cli/clients/claude.mdx` and `codex.mdx`, the `nolabs-ai/claude` and `nolabs-ai/codex` profiles intentionally grant read+write to `~/Library/Keychains` with `filesystem.bypass_protection` on macOS (additive — cannot be stripped by extending the profile; users must copy/fork a profile without extending it); (2) when `--trust-proxy-ca` is passed on macOS (`proxy_runtime.rs:3243`, `macos_trust.rs`), nono generates and **persists a shared TLS-intercept CA private key** (`nono-proxy-ca`) in macOS Keychain and adds the CA cert to the user trust store (falls back to an ephemeral CA if auth is cancelled). |
| **Env sanitization (`env_sanitization.rs`)** | Strips linker (`LD_*`, `DYLD_*`), shell (`BASH_ENV`, `PROMPT_COMMAND`, `IFS`, `BASH_FUNC_*`), interpreter (`NODE_OPTIONS`, `PYTHONPATH`, `PERL5OPT`, `RUBYOPT`, `JAVA_TOOL_OPTIONS`, `DOTNET_STARTUP_HOOKS`, `GOFLAGS`), and 1Password meta-secret vars (`OP_SERVICE_ACCOUNT_TOKEN`, `OP_CONNECT_TOKEN`, `OP_CONNECT_HOST`, `OP_SESSION_*`). Loader vars require exact-name `export_env` opt-in; redaction rules live separately in `ScrubPolicy`. |
| **Rollback & undo (`crates/nono/src/undo/`)** | Opt-in via `--rollback`, forcing supervised execution so the unsandboxed parent writes snapshots to `$XDG_STATE_HOME/nono/rollbacks/`. Content-addressable SHA-256 object store with Merkle tree verification, `.gitignore` + client exclusion rules (`exclusion.rs`), and atomic per-file rename restore (`docs/cli/features/atomic-rollbacks.mdx`). Does not run implicitly without `--rollback`. |
| **Telemetry / update check (`update_check.rs`, `registry_client.rs`)** | **Not zero-telemetry by default.** Runs a background thread (3 s timeout, throttled 24 h) POSTing to `https://update.nono.sh/v1/check` with a randomly generated persisted **installation UUID**, version, OS, arch, coarse CI provider name (from env var names, never values), and install source. The same fields (`X-Nono-UUID`, `X-Nono-Platform`, `X-Nono-Arch`, `X-Nono-CI`, `X-Nono-Install-Source`) are attached to every `registry.nono.sh` request (`X-Nono-Pull-Reason` on `/pull`). Disabled via `NONO_NO_UPDATE_CHECK=1` or `[updates] check = false` in config, which also suppresses `X-Nono-UUID`. Pre-exec update checks are disabled for `run`, `shell`, `wrap`, and `completions` (`main.rs:544-574`). No third-party analytics SDKs (PostHog/Sentry) found in `crates/`. |
| **Config & host mutations (`state_paths.rs`, `protected_paths.rs`, `setup.rs`)** | Runtime state lives under `$XDG_STATE_HOME/nono/{audit,sessions,rollbacks}` (with legacy `~/.nono/` read fallback until v1.0.0). `protected_paths.rs` hard-fails if sandbox capabilities overlap nono's own state roots (including granting `~`). `nono setup` creates `~/.config/nono/profiles/` and writes 3 example profiles (`example-agent.json`, `offline-build.json`, `data-processing.json`) and only *prints* suggested shell aliases. Note: documented agent packs (`claude.mdx`, `opencode.mdx`) install plugins, hooks, and skills into agent config directories when pulled. |
| **Default deny lists (`policy.json`)** | Required deny groups block `~/.ssh`, `~/.gnupg`, `~/.aws`, `~/.azure`, `~/.config/gcloud`, `~/.kube`, `~/.docker`, `~/.git-credentials`, `~/.netrc`, `~/.npmrc`, `~/.bunfig.toml`, `~/.vault-token`, `~/.config/op`, OS keychains, browser cookie/password profiles, macOS Messages/Mail/Cookies, shell histories, and shell rc/env files. Also blocks destructive/privilege/package commands (`rm`, `rmdir`, `dd`, `chmod`, `chown`, `mv`, `cp`, `xargs`, `sudo`, `pip`, `npm`, `brew`, `apt`, `systemctl`, etc.) by default. |

## How we tested it

**Evidence:** REVIEW

**Source-grounded review with offline static/lint checks — the `nono` binary was NOT built or run.** `cargo`, `rustc`, and prebuilt `nono` binaries are absent on this host, and no network access is available to fetch crates, release binaries, or registry packs. Per the honesty standard, no claim below asserts observed sandbox enforcement, proxy injection, rollback restoration, or Sigstore verification.

### What was actually run locally (2026-12-23, macOS 26.5.2 arm64)

```bash
# Toolchain availability check
which cargo rustc nono python3 node npm bash jq
# -> cargo not found, rustc not found, nono not found
# -> /opt/homebrew/bin/python3, node v22.22.3, npm 10.9.8, /bin/bash, /usr/bin/jq

# Offline docs/schema-token lint script (from /tmp/eval-sandbox/nono)
bash scripts/lint-docs.sh
# -> lint-docs: ok
# -> lint-docs rc=0

# Offline JSON validation of embedded policy, schemas, and test fixtures
python3 -c 'import json, glob; ...'
# -> OK JSON files validated: 13
#    (policy.json, network-policy.json, nono-profile.schema.json,
#     capability-manifest.schema.json, 9 tests/fixtures/*.json)

# macOS Seatbelt nesting probe (isolated HOME)
env HOME=/tmp/eval-sandbox/home-nono /usr/bin/sandbox-exec -p '(version 1)(allow default)' -- /usr/bin/true
# -> sandbox-exec: sandbox_apply: Operation not permitted
# -> rc=71
```

**Test suite inventory (not executed):** 31 Rust integration test files in `crates/nono-cli/tests/`, 26 shell integration scripts in `tests/integration/`, 2 Rust test files in `crates/nono/tests/`, and 1 in `crates/nono-proxy/tests/`.

No files in `~` or `/tmp/eval-sandbox/nono` were mutated. Unverified upstream registry/installer commands (`curl | sh`, `brew install`, `nono pull`) were not executed and are omitted.

## Test design

- **Task/corpus:** Source-level Safety Gate audit of `nolabs-ai/nono` v0.84.0 (`d51bd46`) across `crates/nono/`, `crates/nono-cli/`, `crates/nono-proxy/`, `Cargo.toml`, `SECURITY.md`, `CHANGELOG.md`, and `docs/cli/clients/`; offline `scripts/lint-docs.sh` and JSON syntax validation (13 files); isolated macOS `sandbox-exec` nesting probe.
- **Baseline:** none (no without-nono agent-task arm).
- **Harness(es) tested:** none (CLI/source only; no live agent harness executed inside `nono`).
- **Metric:** Safety Gate findings, `lint-docs.sh` exit code, JSON validation count, Seatbelt probe exit code, test inventory counts.
- **Reproduce:** Clone `nolabs-ai/nono` at `d51bd46` and run `bash scripts/lint-docs.sh` plus the JSON validation check above; run the `sandbox-exec` probe to verify nested Seatbelt behavior. Full testing requires Rust `1.95` (or a Linux/macOS host permitting `sandbox_init`/Landlock) and network access.

## Agent / harness compatibility

| Harness | Support | Integration / lock-in | Tested in this eval? |
|---------|---------|------------------------|----------------------|
| `claude` | First-class | Documented `nolabs-ai/claude` pack + `claude-code` network profile; installs hooks automatically; grants `~/Library/Keychains` with `bypass_protection` on macOS | no (source/docs only) |
| `codex` | First-class | Documented `nolabs-ai/codex` pack + `codex` network profile; requires `--no-daemon --sandbox danger-full-access` to avoid shared background server escape; grants `~/Library/Keychains` on macOS | no (source/docs only) |
| `agy` | Unsupported | No built-in profile or client doc; requires manual custom JSON profile + `nono run --profile <custom> -- agy` | no |
| `opencode` | First-class | Documented `nolabs-ai/opencode` (2.x, requires `--standalone`) and `nolabs-ai/opencode-v1` packs + `opencode` network profile; installs plugin & skill | no (source/docs only) |
| `omp` | Unsupported | No built-in profile or client doc; requires manual custom JSON profile | no |
| `other` | First-class | Documented `openclaw` client doc; README lists `pi`, `copilot`, `goose`, `hermes`, ADK, Mastra, Pydantic AI, LangChain via registry packs/generic `nono run` | no (source/docs only) |

## What worked

- **Unusually complete runtime-security feature set in a single Apache-2.0 binary.** Combining OS-level sandboxing (Seatbelt/Landlock), L7 proxy credential injection with `nono_<64hex>` phantom tokens, per-tool ephemeral sandboxes, Sigstore attestation, Merkle-tree atomic rollbacks, and tamper-evident audit logs covers gaps most wrapper tools ignore.
- **Serious Rust hygiene & transparent threat model.** `unwrap_used = "deny"`, `panic = "abort"`, `Zeroizing<String>` secrets, static `build.rs` scripts, self-state protection (`protected_paths.rs`), and an honest `SECURITY.md` stating pre-1.0 production caveats and shared-kernel limits.
- **Thorough default deny lists and env sanitization.** `policy.json` denies cloud keys, SSH/GPG, keychains, browser data, shell histories/configs, and destructive commands by default; `env_sanitization.rs` blocks linker/shell/interpreter injection vars and 1Password meta-secrets.
- **Strong daemon-bypass awareness for modern agents.** Both `codex.mdx` (`--no-daemon`) and `opencode.mdx` (`--standalone`) explicitly call out that sandboxing a TUI client alone fails when work delegates to a shared background server.
- **Clean offline doc/schema hygiene.** `scripts/lint-docs.sh` passed (`rc=0`) and all 13 embedded policy/schema/fixture JSON files parsed cleanly.

## What didn't work or surprised us

- **Not built or executed here.** `cargo`/`rustc`/`nono` are absent (requires Rust `1.95`), and macOS refused nested `sandbox-exec` (`rc=71`). Every runtime isolation, proxy, rollback, and attestation claim remains `REVIEW` (unverified hands-on).
- **Default update-check UUID telemetry (opt-out).** Unlike `sandcastle` (zero product telemetry), `nono` sends a persisted random installation UUID, version, OS, arch, CI provider, and install source to `update.nono.sh` every 24 h and on `registry.nono.sh` requests unless `NONO_NO_UPDATE_CHECK=1` or `[updates] check = false` is set.
- **macOS Keychain exposure in official agent profiles & `--trust-proxy-ca`.** `nolabs-ai/claude` and `nolabs-ai/codex` intentionally bypass the default `~/Library/Keychains` deny (and inheritance is additive, so extending profiles cannot revoke it). Separately, `--trust-proxy-ca` persists a shared CA private key in macOS Keychain and adds it to the user trust store.
- **Looser Seatbelt `mach-lookup` default than `sandcastle`.** `macos.rs` uses `(allow mach-lookup)` with 5 explicit Keychain daemon denies instead of a deny-default Mach service list.
- **`default` profile leaves network open.** `policy.json`'s base `default` profile sets `"network": { "block": false }`; network restriction relies on picking a filtered profile or passing `--block-net`/proxy flags.
- **Pre-1.0 & heavy Rust surface.** At v0.84.0, `SECURITY.md` still explicitly warns against production use; `nono-cli` and `nono-proxy` are large (`server.rs` ~383 KB, `proxy_runtime.rs` ~288 KB, `exec_strategy.rs` ~286 KB), and `rust-version = "1.95"` is a steep source-build requirement.
- **No built-in `agy` or `omp` profiles.** Both require authoring custom JSON profiles.

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | neutral | Not executed; does not alter agent reasoning directly, though overly tight profiles or daemon flags (`--no-daemon`/`--standalone`) can affect tool startup; `policy.json`/schemas validated syntactically (13 files) |
| Speed | neutral | Claimed low-latency single binary without VM/container startup overhead (source-plausible), but unmeasured; no build/run timings on this host |
| Maintainability | neutral | Clean crate split and strict clippy lints (`unwrap_used = "deny"`), tempered by large monolithic CLI/proxy files and pre-1.0 API/schema churn (`SECURITY.md`); adopters maintain JSON profiles |
| Safety | + (claimed) | Broadest defense-in-depth design reviewed in this catalog (Seatbelt/Landlock, L7 proxy + phantom tokens, Sigstore attestation, env sanitization, self-state protection, deny lists) — tempered by blanket Seatbelt `mach-lookup`, Keychain bypass in official Claude/Codex packs, persistent `--trust-proxy-ca`, default `network.block: false`, and **no live execution** |
| Cost Efficiency | + (claimed) | Free/Apache-2.0, local unprivileged execution with zero container/VM/cloud spend; optional hosted platform exists separately; unmeasured |
| Verifiability | + (claimed) | Tamper-evident audit ledger with optional signing, `nono why` policy queries, and Merkle-tree atomic rollback snapshots (`--rollback`) make agent actions inspectable and reversible — unverified hands-on |

## Verdict

**CONDITIONAL** — `adopt-if: single-binary-kernel-sandbox-with-l7-proxy-and-rollback`

`nono` v0.84.0 is the most feature-complete **unprivileged single-binary agent security CLI** reviewed in this catalog: Apache-2.0, built by the Sigstore team, with real L7 proxy credential injection (phantom tokens), Sigstore skill/instruction attestation, per-tool sandboxes, and Merkle-tree atomic rollbacks. It stays `CONDITIONAL` (not `ADOPT`) because: (1) it was **not run hands-on** here (`Evidence: REVIEW`, Rust `1.95`/`nono` absent, nested Seatbelt `rc=71`); (2) `SECURITY.md` explicitly warns it is pre-1.0 and not recommended for production; (3) default update-check UUID telemetry requires opt-out (`NONO_NO_UPDATE_CHECK=1`); and (4) macOS Keychain access is intentionally bypassed in official Claude/Codex profiles and touched by `--trust-proxy-ca`.

**Adopt if** you want a daemonless CLI wrapper around interactive or headless coding agents (`claude`, `codex`, `opencode`, `pi`, etc.) with L7 proxy phantom-token injection, domain allowlists, and opt-in Merkle-tree rollback — **and** you set `NONO_NO_UPDATE_CHECK=1`, review/fork any macOS profile that bypasses `~/Library/Keychains`, pass `--no-daemon`/`--standalone` where required, and smoke-test on your target OS before trusting it.

**How it compares to neighbors:**
- **vs. `sandcastle` (Wave 2: v0.20.0, `CONDITIONAL | RUN`, MIT, 11 sandbox providers):** Different layers, partially overlapping. `sandcastle` is a TypeScript **orchestration framework** for scripted AFK loops (`run()`, `Output.object()`, session resume/fork, branch strategies) spanning native OS (`seatbelt`/`bwrap`), containers (`docker`/`podman`), and 6 cloud sandboxes — with **zero telemetry** and a **tighter deny-default Seatbelt `mach-lookup`**, but open egress by default, no phantom-token L7 proxy, no Sigstore attestation, and no filesystem rollback engine. `nono` is a **runtime security CLI** you wrap around any agent invocation (interactive or headless) with richer credential/L7/audit/rollback controls, at the cost of opt-out UUID telemetry, looser Seatbelt `mach-lookup`, and Keychain bypasses in first-party macOS agent packs.
- **vs. `code-on-incus` (`coi`, `discovery-log`, `REVIEW`, MIT):** `coi` provides **full Linux Incus/LXD system containers** (root, systemd, Docker-in-container) plus *active* intrusion detection/auto-kill, but requires Linux (or a Linux VM on macOS) and could not run hands-on either. `nono` is shared-kernel (weaker than a full system container) and lacks active behavioral auto-kill, but runs unprivileged on macOS, Linux, and WSL2 with zero VM/daemon setup and adds L7 credential injection, Sigstore trust, and atomic rollbacks.
- **vs. `sandbox-runtime` (`srt`, `discovery-log`, `SOURCE-ONLY`, Apache-2.0):** Anthropic's narrower OS-level process wrapper (Seatbelt/bwrap/WFP) without proxy phantom tokens, Sigstore attestation, audit ledger, or rollback. `nono` is much broader in scope and surface area.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [nono](https://github.com/nolabs-ai/nono) | tool | Single-binary kernel-enforced agent runtime security CLI (Apache-2.0, Seatbelt/Landlock/WSL2) with L7 proxy phantom-token credential injection, Sigstore skill attestation, audit ledger, and Merkle-tree atomic rollback | Running coding agents safely without Docker/VMs while keeping real API keys out of the sandbox, restricting network/tool access, auditing actions, and rolling back mistakes | sandcastle, code-on-incus, sandbox-runtime |
