# Evaluation: code-on-incus (coi)

**Repo:** [coipond/coi](https://github.com/coipond/coi)
**Stars:** 824 | **Last updated:** 2026-12-24 (pushed) | **License:** MIT
**Last verified:** 2026-12-23
**Dev loop stage:** Security & Safety (Agent Isolation)
**Layer:** Tooling
**Agents / harnesses:** claude, codex, opencode, omp, other (opencode2, pi, goose)

---

## What it does

code-on-incus (`coi`, v0.20.0+ at commit `672a16c`, Go 1.26.0) runs AI coding agents inside per-session **Incus (LXD) Linux system containers** — a full Linux userspace with systemd, package managers, optional Docker-in-container, and host-aligned workspace file ownership (`uid`/`gid`), rather than a single-process sandbox or application container. It is maintained by Maciej Mensfeld (author of Karafka).

Since the June 2026 evaluation (554★, 10 releases, misread from GitHub's language heuristic as Python), `coi` has matured into a substantial Go codebase (26 `internal/` packages, 487 `*_test.go` files, 303 `tests/**/test_*.py` files, 28 JSON schema files) with:
- **7 built-in AI tools** (`internal/tool/builtin/`): `claude`, `opencode2`, and `pi` installed in the default `coi build` image; `codex`, `opencode` (v1), `omp` (Oh My Pi), and `goose` opt-in via `[container.build] agents`. Custom tools can be declared without Go code in `~/.coi/tools/<name>/tool.toml` (with `[prompt]` support for headless runs).
- **5 nftables egress modes:** `restricted` (default — blocks private RFC1918/CGNAT and `169.254.0.0/16` metadata, allows public internet), `open`, `learn`, `allowlist` (host-resolved DNS pinning into `/etc/hosts`, all container DNS blocked, empty `allowed_domains = []` permitted), and `none` (no outbound network at all).
- **Active defense (opt-in, NOT on by default):** `[monitoring] enabled = true` (process/IO/reverse-shell/Sigma/GTFOBins) and `[monitoring.nft] enabled = true` (kernel nftables network/DNS monitor) stream JSONL audit events (one file per UTC day), auto-pause on `HIGH`, and auto-kill on `CRITICAL` (pausing persistent containers instead of deleting them).
- **Composable profiles & built-in `hardened` preset:** `coi shell --profile hardened` bundles ephemeral containers, `allowlist` egress, disabled SSH agent forwarding, secret-file masking, `host_immutable = true`, `reduce_kernel_surface = true`, `passwordless_sudo = false`, monitoring enabled, and a `4h` `max_duration`.
- **Headless orchestration & macOS wrapper:** `coi run --prompt-name <name>` for cron/CI (exit code 124 on `max_duration`), `[container] delete_protection`, `coi trust` for repo allowlists, and `install-macos.sh` to provision a Lima VM on macOS 13+.

## Safety Gate audit (v0.20.0+, commit `672a16c`)

| Check | Finding |
|-------|---------|
| **License, language & supply chain** | MIT (`LICENSE`). Go 1.26.0 (`go.mod`) with a small, clean dependency set (9 direct deps: `toml`, `go-systemd`, `uuid`, `miekg/dns`, `jsonschema/v6`, `cobra`, `pflag`, `x/sys`, `yaml.v3`; 3 indirect). v0.20.0 added GitHub build provenance attestations for release assets. Image builds install pinned `claude`, `codex`, `omp`, `goose`, `opencode`, `opencode2`, and `mise` verified against SHA-256 digests (`CHANGELOG.md`). `install.sh`, `scripts/lima-guest-setup.sh`, and `scripts/zabbly-apt-key.sh` pin Zabbly's apt signing key to exact fingerprint `4EFC590696CB15B87C73A3AD82CC8797C838DCFD` (re-exporting only the verified key via `gpg`), and `scripts/install-sudoers-dropin.sh` validates sudoers drop-ins with `visudo -cf` before atomic rename. |
| **Incus/LXD isolation & kernel surface** | `internal/container/security.go` refuses to launch if either the container or default Incus profile has `security.privileged=true`. **Nuance:** Incus system containers share the **host Linux kernel** (not hardware microVMs). By default, `[container] docker = true` enables `security.nesting` and syscall interception, and `[security] passwordless_sudo = true` grants NOPASSWD sudo inside the container (`internal/config/embedded/default_config.toml`). Opt-in `[security] reduce_kernel_surface = true` (on in `hardened`) disables nesting/Docker and denies `io_uring_setup`, `io_uring_enter`, `io_uring_register`, `bpf`, `userfaultfd`, `keyctl`, `add_key`, `request_key` (`internal/container/hardening.go`); `reduce_kernel_surface_strict = true` additionally denies `perf_event_open`. Note: `cap_linux_immutable=ep` on the host `coi` binary (Linux) is required for host-side `chattr +i` protection. |
| **Active defense & auto-kill (`internal/monitor/`, `internal/nftmonitor/`)** | **Correction vs. June 2026 eval: monitoring is OFF by default** (`[monitoring] enabled = false`, `[monitoring.nft] enabled = false` in `default_config.toml`), though `auto_pause_on_high = true` and `auto_kill_on_critical = true` are pre-armed once enabled (and turned on in the built-in `hardened` profile). `internal/monitor/responder.go` calls `incus pause` on `HIGH`, and on `CRITICAL` deletes ephemeral containers (with opt-in `forensics_on_kill = false`) while pausing persistent containers to prevent false-positive data loss. Recent fixes guard against start-up I/O false positives, missed `io.stat` samples, namespace-escaped shell sockets, quoted `socat` payloads, and repo configs trying to weaken monitoring thresholds or disable auto-responses. |
| **Network filtering (`internal/network/`)** | Strong Linux nftables architecture (`nft_filter.go`, `dnsblock.go`, `bridge_isolation.go`, `hairpin.go`). Default `mode = "restricted"` blocks private ranges (`block_private_networks = true`) and cloud metadata (`block_metadata_endpoint = true`), isolates sibling `coi` containers on the same Incus bridge, and adds a hairpin block — **but allows outbound public internet by default** until switched to `allowlist` (with host-side DNS pinning and blocked DNS egress) or `none`. Unreleased `672a16c` hardened `allowlist` so repo `.coi/config.toml` `allowed_domains` are ignored until approved with `coi trust`, and repos cannot downgrade `allowlist`/`none` to `restricted`. |
| **Host mounts & supply-chain guards** | Workspace is mounted into `/workspace` with host-aligned ownership. Refuses workspaces containing `~/.coi` (e.g., `~`, `/home`, `/`) to prevent self-immutability lockout. Default `protected_paths` (37 entries in `default_config.toml`) mounts `.git/hooks`, `.git/config`, `.git/config.worktree`, `.git/info/attributes`, `.git/commondir`, `.husky`, `.vscode`, `.coi`, `.claude/settings*.json`, `.codex/config.toml`, `.pre-commit-config.yaml`, `lefthook*`, `.mcp.json`, `.gemini/settings.json`, `.cursor/hooks.json`, `.idea`, `.devcontainer*`, `.npmrc`, `.yarnrc.yml`, `.pnpmfile.*`, `.irbrc`, `.pryrc`, `mise*`, `.tool-versions` read-only (+ host `chattr +i` when available). Foreign-owned `.coi/` dirs (neither current user nor root) are skipped with a warning. Extra mounts outside the workspace from untrusted project config require `coi trust`. |
| **Credential forwarding & env isolation** | Host SSH keys, `~/.aws`, arbitrary env vars (`forward_env` is trusted-scope only), and sockets (`[ssh] forward_agent = false` by default) are withheld unless explicitly granted, and `coi shell` prints a grants report listing exfiltration risks. Container env values are passed to Incus over stdin (off argv). **Important nuance vs. README framing:** `internal/tool/credentials/catalog.toml` **does copy the selected agent's auth/config files into the container** (`~/.claude/.credentials.json`, `~/.codex/auth.json`, `~/.pi/agent/auth.json`, `~/.omp/agent/agent.db`, `~/.config/goose/secrets.yaml` + OAuth tokens) so the tool works immediately (and on macOS, `keychain_hint.go` instructs users to export Claude's Keychain token to `.credentials.json`; `omp` >= 19.4.1 vault-encrypted `agent.db` triggers a warning). Hardened profile also masks repo secret files (`HardenedProfileSecretPaths`: `.env`, `*.pem`, `*.key`, `id_rsa`, `id_ed25519`, `.npmrc`, `.netrc`, `credentials.json`, `*.tfstate`, etc.). |
| **Telemetry / phone-home** | **Zero product telemetry.** No analytics or crash-reporting SDKs (PostHog/Sentry) found in `internal/` or `cmd/`. Outbound GitHub API calls occur only on explicit `coi update` (`internal/cli/update.go:308` -> `api.github.com/repos/coipond/coi/releases/latest`) and image-build metadata fetching (`internal/image/build.sh` -> `api.github.com/meta`). `goose` telemetry is explicitly disabled (`GOOSE_TELEMETRY_ENABLED: false` in `internal/image/build.sh:838`). |
| **macOS / VM requirements (`install-macos.sh`, `scripts/lima-coi.yaml`)** | Requires macOS 13+, Homebrew, **Lima**, and ≥15 GiB free host disk (defaults: half of host CPUs clamped `2..8`, quarter of RAM clamped `4..16` GiB, `60 GiB` sparse disk, `virtiofs` mount). **Critical security caveat (documented in `README.md`):** Lima mounts the Mac host's **`$HOME` read-write** into the VM (`writable: true`), so **the VM is NOT an extra security boundary** — the Incus container inside the VM remains the sole boundary, just as on Linux. `install-macos.sh uninstall` removes the VM and wrapper. |

## How we tested it

**Evidence:** REVIEW

**Source-grounded review with offline static/syntax checks — `coi` was NOT built, installed, or executed.** On this macOS 26.5.2 arm64 host, `go`, `incus`, `lxc`, `lxd`, `limactl`, `colima`, and `multipass` are all absent, and the evaluation environment blocks network egress. Per this repo's honesty standard, no claim below asserts observed container isolation, nftables enforcement, or active-defense auto-pause/auto-kill behavior.

### What was actually run locally (2026-12-23, `/tmp/eval-sandbox/code-on-incus` at `672a16c`)

```bash
# Host substrate & toolchain probe
uname -sm && sw_vers
# -> Darwin arm64 / macOS 26.5.2 (25F84)
which incus lxc lxd limactl colima multipass docker go python3
# -> incus, lxc, lxd, limactl, colima, multipass, go: not found
# -> /usr/local/bin/docker, /opt/homebrew/bin/python3

# Offline shell script syntax checks
bash -n install.sh install-macos.sh scripts/zabbly-apt-key.sh scripts/install-sudoers-dropin.sh scripts/lima-guest-setup.sh
# -> all 5 syntax OK (rc=0)

# Offline JSON schema validation (schema/**/*.json)
python3 -c 'import json, glob; ...'
# -> OK JSON schema files validated: 28

# Offline TOML validation (**/*.toml)
python3 -c 'import glob, tomllib; ...'
# -> TOML files checked: 13, errors: 0

# Offline Python CI scripts (attempted; blocked by missing PyYAML / built binary)
python3 scripts/check-ci-coverage.py
# -> ModuleNotFoundError: No module named 'yaml' (rc=1)
python3 scripts/check-e2e-argv.py
# -> error: the following arguments are required: --coi (rc=2)
```

**Test suite inventory (not executed):** 487 Go test files (`*_test.go`) and 303 Python test files (`tests/**/test_*.py`). No files in `~` or `/tmp/eval-sandbox/code-on-incus` were mutated. Unverified `curl | bash` installer commands from the README were not run and are omitted.

## Test design

- **Task/corpus:** Source-level Safety Gate audit of `coipond/coi` (`672a16c`, v0.20.0+) across `internal/config/`, `internal/container/`, `internal/monitor/`, `internal/nftmonitor/`, `internal/network/`, `internal/session/`, `internal/tool/credentials/catalog.toml`, `internal/cli/update.go`, `install-macos.sh`, `scripts/`, and `CHANGELOG.md`; offline `bash -n`, JSON schema (28 files), and TOML (13 files) validation; host substrate probe on macOS 26.5.2 arm64.
- **Baseline:** none (no without-coi agent-task arm).
- **Harness(es) tested:** none (CLI/source only; no live agent harness executed inside an Incus container).
- **Metric:** Safety Gate findings, shell/JSON/TOML validation counts, substrate probe results, test inventory counts.
- **Reproduce:** Clone `coipond/coi` at `672a16c` and run `bash -n` on the 5 shell scripts plus the Python JSON/TOML checks above. Exercising the actual isolation and active-defense auto-kill requires a Linux host with Incus ≥ 6.1 (or a macOS host with Homebrew + Lima + ~15 GiB free disk) and Go 1.26.0 or a release binary.

## Agent / harness compatibility

| Harness | Support | Integration / lock-in | Tested in this eval? |
|---------|---------|------------------------|----------------------|
| `claude` | First-class | Built-in default (`claude/tool.toml`, installed in default `coi build` image); seeds `~/.claude/` auth/settings (macOS needs Keychain export) | no (source only) |
| `codex` | First-class | Built-in opt-in (`[container.build] agents`, `codex/tool.toml`); seeds `~/.codex/auth.json` + `config.toml` | no (source only) |
| `agy` | Unsupported | No built-in tool definition; requires custom `~/.coi/tools/<name>/tool.toml` or `coi shell --no-tool` | no |
| `opencode` | First-class | Built-in `opencode` (v1, opt-in) and `opencode2` (v2, default); omits `opencode.jsonc` so sandbox settings cannot be overridden | no (source only) |
| `omp` | First-class | Built-in opt-in (`omp/tool.toml`); seeds `~/.omp/agent/agent.db` (warns if host `omp` >= 19.4.1 encrypts it in OS vault) | no (source only) |
| `other` | First-class | Built-in `pi` (default) and `goose` (opt-in, telemetry disabled); declarative `~/.coi/tools/<name>/tool.toml` for custom tools; Aider/Cursor noted as upcoming | no (source only) |

## What worked

- **Best-in-class supply-chain and host-config hardening in this catalog.** Zabbly GPG key fingerprint pinning (`4EFC590696CB15B87C73A3AD82CC8797C838DCFD`), `visudo -cf` validation, SHA-256 + GitHub attestation checks on release binaries/agents, 37 read-only `protected_paths` (plus host `chattr +i`), foreign `.coi/` skipping, `coi trust` gating for repo `allowed_domains`, and preventing repos from weakening `[monitoring]`/`[limits.runtime]`.
- **Unique opt-in active defense (detect + respond).** Pairing process/IO/reverse-shell/Sigma/GTFOBins monitoring with kernel-level nftables egress/DNS monitoring — auto-pausing on `HIGH` and auto-killing ephemeral (or pausing persistent) containers on `CRITICAL` — is still unmatched by `sandcastle` or `nono`.
- **Mature, cohesive Go architecture with zero telemetry.** Clean 9-direct-dependency Go 1.26 codebase, 487 Go + 303 Python tests, 28 JSON schemas (all valid), 13 TOML configs (all valid), 5 shell scripts passing `bash -n`, and explicit disabling of `goose` telemetry.
- **Thoughtful network & credential-risk transparency.** Five nftables modes including `none` and DNS-pinned `allowlist` (with empty `allowed_domains = []`), sibling container bridge isolation, hairpin blocking, env values kept off `incus` argv, and a startup grants report highlighting exfiltration risks.
- **Built-in `hardened` preset** gives one-flag defense-in-depth (`allowlist`, ephemeral, `reduce_kernel_surface = true`, `passwordless_sudo = false`, `host_immutable = true`, monitoring on, `4h` cap).

## What didn't work or surprised us

- **Still could not run hands-on — the last unmeasured flag stays `REVIEW`.** `go`, `incus`, `lxc`, `lxd`, `limactl`, `colima`, and `multipass` are all absent on this macOS arm64 host, and network egress is blocked. Active-defense accuracy (false positives/negatives under real agent workloads) and nftables enforcement remain completely unexercised.
- **Active defense and `allowlist`/`none` egress are opt-in, not default.** Out of the box, `[monitoring] enabled = false`, `[monitoring.nft] enabled = false`, `[network] mode = "restricted"` (public internet open), `[container] docker = true`, and `[security] passwordless_sudo = true`. Security-focused users should start from `--profile hardened` or explicitly override these keys.
- **macOS VM setup is heavy and not an extra boundary.** `install-macos.sh` requires Homebrew, Lima, ≥15 GiB free disk (60 GiB sparse default), and 4–16 GiB RAM, and mounts `$HOME` read-write via `virtiofs` — so you pay VM overhead without gaining a hypervisor boundary against container escape.
- **Selected agent credentials *are* copied into the container.** While host SSH keys, `~/.aws`, and arbitrary env vars stay out by default, `catalog.toml` pushes the active tool's own credential files (`~/.claude/.credentials.json`, `~/.codex/auth.json`, `auth.json`, `agent.db`, `secrets.yaml`) straight into the container — no L7 phantom-token proxy like `nono`.
- **Shared-kernel boundary & pre-1.0 churn.** Incus system containers share the host Linux kernel (unlike true microVMs), and `CHANGELOG.md` shows active security fixes right up to `HEAD` (repo monitoring-weakening, repo allowlist override, unquoted UUID resume injection, immutable-lock manifest ordering, Zabbly key verification).
- **No built-in `agy` definition** (requires custom `tool.toml`).

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | neutral | Not executed; 28 JSON schemas, 13 TOML files, and 5 shell scripts validated offline, but zero agent outputs produced or scored |
| Speed | neutral | Persistent containers and on-demand Docker socket activation (unreleased) aim to reduce startup overhead; macOS requires a Lima VM (4–16 GiB RAM); unmeasured |
| Maintainability | neutral | Clean Go 1.26 codebase with 487 Go + 303 Python test files and strict schema parity; adopters manage TOML configs/profiles and an Incus host (or Lima VM on macOS) |
| Safety | + (claimed) | Strongest **containment + active response** design in the catalog (Incus unprivileged system container, `reduce_kernel_surface`, 5 nftables modes, 37 `protected_paths` + `chattr +i`, opt-in auto-pause/auto-kill, zero telemetry, GPG/SHA-256 pinning) — tempered by opt-in defaults (`monitoring = false`, `mode = "restricted"`, `docker = true`, `passwordless_sudo = true`), copied agent auth files, shared host kernel, and **no live run** |
| Cost Efficiency | + (claimed) | Free/MIT, self-hosted with zero cloud sandbox fees; heavier on local disk/RAM on macOS (Lima VM ≥15 GiB disk, 4–16 GiB RAM); unmeasured |
| Verifiability | + (claimed) | Per-UTC-day JSONL audit logs (`coi audit`), startup grants report, `coi health` diagnostics, `coi trust` allowlist diffs, and optional `forensics_on_kill` container copies — unverified hands-on |

## Verdict

**CONDITIONAL** — `adopt-if: linux-incus-full-vm-active-defense`

Promoted from `discovery-log` to **`CONDITIONAL`** (`Evidence: REVIEW`, not yet run hands-on). Since June 2026, `coi` has evolved into a seriously engineered Go 1.26 platform with Zabbly key pinning, GitHub build attestations, 37 read-only `protected_paths`, `coi trust` repo gating, 5 nftables modes (incl. `none` and DNS-pinned `allowlist`), built-in `hardened` preset, and opt-in kernel + process active defense with auto-pause/auto-kill. It stays **`CONDITIONAL`** (not `ADOPT`) because: (1) it remains **unexecuted here** (`go`, `incus`, `limactl` absent; active-defense false-positive/negative rates unmeasured); (2) its strongest protections (`monitoring`, `nft`, `allowlist`/`none`, `reduce_kernel_surface`, `passwordless_sudo = false`) are **opt-in** rather than default; (3) macOS requires a heavy Lima VM that mounts `$HOME` read-write (no extra hypervisor boundary); and (4) Incus system containers share the host Linux kernel and receive copies of the active tool's auth tokens (no L7 phantom-token proxy).

**Adopt if** you run high-autonomy or parallel coding agents **on Linux with Incus ≥ 6.1** (or accept a Lima VM on macOS), want a full OS userspace (systemd, Docker-in-container) plus **active intrusion detection and auto-pause/auto-kill** — and you start from `--profile hardened` (or explicitly enable monitoring + `allowlist`/`none` + `reduce_kernel_surface`) and smoke-test on your target host first.

**How it compares to neighbors:**

| Dimension | `code-on-incus` (`coi`, v0.20.0+ `672a16c`) | `sandcastle` (Wave 2: v0.20.0) | `nono` (Wave 3: v0.84.0) |
|-----------|----------------------------------------------|--------------------------------|--------------------------|
| **Verdict / Evidence** | `CONDITIONAL` \| `REVIEW` | `CONDITIONAL` \| `RUN` | `CONDITIONAL` \| `REVIEW` |
| **License / Stack** | MIT, Go 1.26 | MIT, TypeScript (2 runtime deps) | Apache-2.0, Rust 1.95 (single binary) |
| **Isolation primitive** | Incus Linux system container (full OS, systemd, Docker-in-container; shared host kernel) | 11 providers: macOS `seatbelt`, Linux `bwrap`, `docker`/`podman`, 6 cloud sandboxes | Unprivileged OS kernel sandbox: macOS Seatbelt, Linux Landlock, WSL2 (shared kernel) |
| **macOS ergonomics** | Heavy: Lima VM (≥15 GiB disk, 4–16 GiB RAM, `$HOME` RW — not extra boundary) | Native daemonless `seatbelt()` (deny-default `mach-lookup`) | Native daemonless Seatbelt (looser blanket `mach-lookup`, Keychain bypass in official Claude/Codex packs) |
| **Active defense / auto-kill** | **Yes (opt-in):** process + nftables monitors, auto-pause (`HIGH`) / auto-kill (`CRITICAL`) | No | No |
| **Network filtering** | **Strong:** 5 nftables modes (`open`, `learn`, `restricted`, DNS-pinned `allowlist`, `none`) + hairpin/bridge isolation | Weak by default: open egress everywhere (`network: "none"` on `seatbelt` only) | **Strong:** domain allowlists + L7 proxy HTTP method/path filtering (base `default` has `network.block: false`) |
| **Credential handling** | Withholds SSH/`~/.aws`/env, **copies active tool auth files** into container; no phantom-token proxy | Strict `.sandcastle/.env` allowlist + secret-off-argv container env; no auto host credential copy | **Best-in-class:** L7 proxy with `nono_<64hex>` phantom tokens + `Zeroizing<String>` keyring backends |
| **Rollback / supply chain** | `forensics_on_kill` copies, 37 `protected_paths` + `chattr +i`, Zabbly GPG pin, GH attestations | Branch/worktree isolation + `protectGitMounts` + `hostGitConfig` neutralization | Merkle-tree SHA-256 atomic rollback (`--rollback`) + Sigstore skill/instruction attestation |
| **Telemetry** | **Zero** product telemetry (`goose` telemetry disabled) | **Zero** product telemetry (UA header on cloud API calls only) | **Opt-out** 24 h UUID update check (`NONO_NO_UPDATE_CHECK=1` to disable) |
| **Best for** | Linux fleets wanting full-OS containers + active detect-and-respond | Programmatic TypeScript AFK loops & multi-phase orchestration across OS/Docker/cloud | Lightweight single-binary wrapper with L7 phantom-token proxy, Sigstore, & atomic rollback |

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [code-on-incus](https://github.com/coipond/coi) | tool | Gives each AI agent a full Incus/LXD Linux system container (Go 1.26, MIT) with 5 nftables egress modes, 37 read-only supply-chain guards, zero telemetry, and opt-in active defense that auto-pauses/kills on reverse shells or exfil | Agents need full-OS machine access without exposing host SSH/env/secrets, with real-time intrusion detection and automated stop/kill response | sandcastle, nono, sandboxd, vercel-sandbox |
