# Evaluation: crush

**Repo:** [charmbracelet/crush](https://github.com/charmbracelet/crush)
**Stars:** 29,832 | **Last updated:** 2026-12-24 (pushed) | **License:** ⚠️ FSL-1.1-MIT (source-available; converts to MIT 2 years after each release; pre-Charm 2025-03-21–2025-05-30 Kujtim Hoxha MIT notice retained in `LICENSE.md`)
**Last verified:** 2026-12-23
**Dev loop stage:** Implement
**Layer:** Tooling
**Agents / harnesses:** other

---

## What it does

A Go-based terminal coding agent platform from Charmbracelet (TUI, client/server daemon, and ACP stdio server) with multi-provider LLM routing via Catwalk, automatic LSP integration, MCP (`http`/`stdio`/`sse`) + experimental Claude Channels, Bash-based `crushrc` config/plugins, lifecycle hooks, and reversible secret redaction — released under source-available `FSL-1.1-MIT`.

Mechanism: Crush embeds a POSIX shell interpreter (`mvdan.cc/sh/v3`) that executes `crushrc`/`.crushrc` config, plugins, lifecycle hooks, and `bash` tool calls in-process (dispatching `#!` scripts via `os/exec`). It persists sessions in SQLite (`modernc.org/sqlite` / `ncruces/go-sqlite3`), discovers `AGENTS.md`/`CLAUDE.md`/`GEMINI.md`/`.cursorrules` and `SKILL.md` skills from global and project paths, auto-starts matching LSP servers (`auto_lsp: true`), exposes an HTTP API over a `0700` Unix socket (or optional token-protected TCP) in client/server mode, and speaks Agent Client Protocol (ACP) over stdio for editors such as Zed and JetBrains IDEs.

## How we tested it

**Evidence:** REVIEW

**Source-grounded review — not run hands-on.** `go` is not installed in this environment, so `crush` was neither compiled nor executed, no live LLM turn or MCP/LSP/ACP handshake was run, and no registry package install was attempted (package-manager/Go install lines mentioned in `README.md` were not verified against registries). All findings below come from inspecting the shallow clone at `/tmp/eval-drain/crush` (commit `815e019`, `go.mod` declaring `go 1.27.5`) and running offline config/schema/script checks without modifying `~`.

## Test design

- **Task/corpus:** Static Safety Gate and architecture audit of `LICENSE.md`, `README.md`, `go.mod`, `crush.json`, `schema.json`, `scripts/*.sh`, `docs/` (`advanced/06-metrics.md`, `07-provider-updates.md`, `08-secret-redaction.md`, `configuration/index.md`, `03-permissions.md`, `integrations/02-lsps.md`, `03-skills.md`, `04-channels.md`, `hooks/02-execution.md`, `reference/02-environment-variables.md`, `server/03-configuration.md`), and Go source files under `internal/` (`event/`, `update/`, `permission/`, `shell/`, `agent/tools/bash.go`, `agent/event.go`, `config/`, `oauth/hyper/`, `hooks/`, `server/`, `peercred/`, `cmd/root.go`, `app/app.go`, `version/`).
- **Baseline:** Source claims in `README.md` and `docs/`, plus comparison against the catalog's terminal coding agent cluster (`opencode`, `aider`, `pi`, `FreeHand`).
- **Harness(es) tested:** None — static offline inspection only (`go` absent; no treatment or baseline runtime executed).
- **Metric:** Binary presence/absence of license terms, telemetry endpoints and opt-outs, credential storage mechanisms, sandbox/trust boundaries, auto-update behavior, and offline JSON/schema/shell validation exit codes.
- **Reproduce:**

```bash
# Offline JSON syntax, schema cross-check, and shell script checks (no ~ writes, no go required)
jq empty /tmp/eval-drain/crush/crush.json /tmp/eval-drain/crush/schema.json
jq '{schema_ver: ."$schema", ref: ."$ref", defs: (."$defs" | keys), config_props: (."$defs".Config.properties | keys)}' /tmp/eval-drain/crush/schema.json
python3 -c '
import json, pathlib, re
sch = json.loads(pathlib.Path("/tmp/eval-drain/crush/schema.json").read_text())
cfg = json.loads(pathlib.Path("/tmp/eval-drain/crush/crush.json").read_text())
assert set(cfg.keys()) - {"$schema"} <= set(sch["$defs"]["Config"]["properties"].keys())
lsp_def = sch["$defs"]["LSPConfig"]["properties"]
for name, entry in cfg["lsp"].items():
    assert set(entry.keys()) <= set(lsp_def.keys()), name
bash_go = pathlib.Path("/tmp/eval-drain/crush/internal/agent/tools/bash.go").read_text()
m = re.search(r"var defaultBlockedCommands = \[\]string\{(.*?)\n\}", bash_go, re.S)
print("defaultBlockedCommands:", len(re.findall(r"^\s*\"([^\"]+)\",", m.group(1), re.M)))
'
bash -n /tmp/eval-drain/crush/scripts/*.sh
shellcheck /tmp/eval-drain/crush/scripts/check_log_capitalization.sh
shellcheck /tmp/eval-drain/crush/scripts/run-labeler.sh
```

### Observed offline check output

- `jq empty` → valid JSON for both `crush.json` (40 lines) and `schema.json` (1,730 lines, JSON Schema Draft 2020-12, 36 `$defs`, 11 top-level `Config` properties).
- Python schema cross-check → `crush.json` keys (`["lsp"]`) and `lsp.gopls` keys (`["options"]`) are all declared in `schema.json` (`unknown: []`). Extracted `Options` defaults confirm `disable_metrics: false`, `disable_provider_auto_update: false`, `auto_lsp: true`, `redact_secrets: true`, `pinentry_integrated: true`, `cache_warming: false`, `coreutils: "turtle"`, `default_mode: "normal"`, `initialize_as: "AGENTS.md"`.
- `defaultBlockedCommands` in `internal/agent/tools/bash.go` → **65 entries** across network/download, system admin, indirect execution, package managers, system modification, and network configuration.
- `bash -n /tmp/eval-drain/crush/scripts/*.sh` → exit 0.
- `shellcheck /tmp/eval-drain/crush/scripts/check_log_capitalization.sh` → exit 0.
- `shellcheck /tmp/eval-drain/crush/scripts/run-labeler.sh` → exit 1 (`SC2148`: missing shebang or `shell` directive).

## Safety Gate code audit

- **License (`LICENSE.md`) — FAIL for permissive OSS policy:** Primary license is **`FSL-1.1-MIT`** (Functional Source License, Version 1.1, MIT Future License, Copyright 2025–2026 Charmbracelet, Inc.). It permits internal use, non-commercial education/research, and professional services, but prohibits **Competing Use** (making the software available in a commercial product/service that substitutes for Crush, another Charm product using it, or offers substantially similar functionality). Each version converts to MIT on the **second anniversary** of its availability date. A trailing MIT block covers only the historical predecessor (`Copyright (c) 2025-03-21 - 2025-05-30 Kujtim Hoxha`). Per [ADR-0005](https://github.com/mattbutlerengineering/ai-tooling/blob/main/docs/adr/0005-verdict-vocabulary.md), non-permissive/source-available tools cannot be the catalog pick.
- **Telemetry — ON by default (opt-out):** `internal/cmd/root.go` calls `event.Init()` unless `CRUSH_DISABLE_METRICS=1`, `DO_NOT_TRACK=1`, or `options.disable_metrics: true` (`shouldEnableMetrics`, lines 1353–1363). `internal/event/event.go` initializes a PostHog client (`github.com/posthog/posthog-go`) targeting `https://data.charm.land` with hardcoded project key `phc_4zt4VgDWLqbYnJYEwLRxFoaTL2noNrQij0C6E8k3I0V`, reporting `GOOS`, `GOARCH`, `TERM`, `SHELL` basename, `Version`, `GoVersion`, session/prompt/token/cost metadata (`internal/agent/event.go`), and exception type + `fmt.Sprintf("%v", errToLog)` via `event.Error` (`internal/cmd/root.go:218`, `internal/log/log.go:144`). `internal/event/identifier.go` derives `distinctId` from `machineid.ProtectedID("charm")` (falling back to HMAC-SHA256 of an active NIC MAC address). Note: `docs/advanced/06-metrics.md` links a stale path (`internal/llm/agent/event.go` instead of `internal/agent/event.go`) and discloses that Hyper usage may associate metrics with a Hyper account.
- **Credential storage — plaintext JSON `0o600`, no OS keychain:** `internal/config/store.go` and `internal/config/clean_logins.go` save `api_key` and `oauth` fields to `$HOME/.local/share/crush/crush.json` (atomic writes with mode `0o600`, parent dir `0o700` on `CopyLogins`). No OS keychain/keyring/Secret Service backend exists in `internal/`. Positive: `internal/oauth/hyper/device.go` logs refresh-token fingerprints (`oauth.FingerprintSecret`) rather than raw tokens, and `internal/redact/` swaps detected secrets in tool outputs, session views, attachments, and `!` commands with reversible `[REDACTED:<kind>#<id>]` placeholders (on by default, `redact_secrets: true`).
- **Auto-update & provider catalog checks — ON by default:**
  - `internal/app/app.go:256` unconditionally spawns `go app.checkForUpdates(ctx)`, issuing `GET https://api.github.com/repos/charmbracelet/crush/releases/latest` (30 s timeout, check-only — does not self-overwrite the binary). No config option or env var disables this release check.
  - `internal/config/provider.go` automatically fetches model/provider definitions from `https://catwalk.charm.land` (`CATWALK_URL` override) unless `options.disable_provider_auto_update: true` or `CRUSH_DISABLE_PROVIDER_AUTO_UPDATE=1`.
- **Untrusted repository execution / NO workspace trust gate (high risk):** `internal/config/load.go` walks up from `cwd` to the git root (or `cwd`) loading `.crushrc`, `crushrc`, `.crush.json`, `crush.json`, and `.crush/plugins/*.sh`. Both `crushrc` (full Bash) and `$(...)` expansions in selected `crush.json` fields execute **before the UI appears**, with no workspace-trust confirmation prompt. `docs/configuration/index.md` explicitly warns: *"Both formats are trusted code: they run with your shell privileges before the UI appears. Don't launch Crush in a directory whose config you haven't read."* Plugins are likewise unreviewed, unsigned, unsandboxed Bash scripts (`docs/plugins/index.md`).
- **Permission & sandbox model — NO OS sandbox:** Crush has three permission modes (`normal` prompts, `yolo` auto-approves except dangerous commands, `sysadmin` auto-approves everything). `internal/agent/tools/bash.go` ships a 65-command `defaultBlockedCommands` list with wrapper unwrapping in `internal/shell/wrappers.go` (e.g., `nice curl`, `env X=1 curl`, `sh -c 'curl x'`), plus `permissions.safe_commands`/`blocked_commands`/`allowed_commands`. However, `internal/shell/run.go:425` explicitly states this is *"a guardrail against invoking something dangerous by accident, not a sandbox"* — child processes (scripts, `make`, language runtimes) are invisible to it, and there is no Seatbelt, Bubblewrap, Landlock, or seccomp isolation.
- **LSP, MCP, Channels, Hooks, and Server:**
  - `auto_lsp: true` automatically spawns known language servers when root markers exist in the workspace (disable with `auto_lsp: false`).
  - MCP supports `http`, `stdio`, `sse`; experimental Claude Channels are opt-in (`--channels` or `channel_enabled: true`), with payload validation/size caps, `[A-Za-z0-9_]` meta-key filtering, and tag escaping (`docs/integrations/04-channels.md`).
  - 13 lifecycle hooks run via `mvdan.cc/sh/v3`; `PreToolUse` supports `on_error: "deny"` (fail-closed) alongside default `"allow"`, and hooks fire for subagents too (`docs/integrations/hooks/02-execution.md`).
  - Client/server mode defaults to a Unix socket in a `0700` dir (`/tmp/crush-<uid>` or `$XDG_RUNTIME_DIR`, `internal/peercred/` checks peer UID/PID). Optional TCP mode is **open unless a bearer token (`>=16` chars) is set**; `internal/server/auth.go` compares SHA-256 hashes with `subtle.ConstantTimeCompare`, `internal/server/cross_origin.go` defends against DNS rebinding (`Host`) and CSRF (`Sec-Fetch-Site`/`Origin`), and `internal/server/config.go` allowlists only 5 TUI keys for `config/set`.

## Comparison to terminal coding agent cluster

| Tool | License | Evidence | Telemetry default | Sandbox / trust | Differentiator vs Crush |
|------|---------|----------|-------------------|-----------------|-------------------------|
| **`opencode`** | MIT | `RUN` | Not flagged in eval | Declarative permission map; secondary harness | Already exercised (`CONDITIONAL`, `RUN`) with headless HTTP `serve`, permissive MIT, and shared `.opencode/`/`.claude/`/`.agents/` discovery — directly overlaps Crush's TUI + server + multi-provider slot |
| **`aider`** | Apache-2.0 | `RUN` | `--no-analytics` flag exists | Git-commit-per-edit, fails closed on mismatch | Lighter Python CLI focused on tree-sitter repo map + auto-commit diffs; permissive license |
| **`pi`** | MIT | `SOURCE-ONLY` | Unknown (not opened) | Unknown (not opened) | Lightweight unified LLM API + agent toolkit + coding CLI (★83.7K), permissive MIT |
| **`FreeHand`** | MIT | `RUN` | None in `src/freehand/` (optional sync/favicons/desktop update) | No sandbox, **explicit repo-trust gate**, `0o700` home, `_NoRedirect` | Minimal ~386-token single-`bash` harness with out-of-band lossless call trace; permissive MIT |
| **`crush`** | ⚠️ **FSL-1.1-MIT** | `REVIEW` | **PostHog ON** (`data.charm.land`, opt-out) | No OS sandbox; **no repo-trust gate** on `.crushrc`/plugins | Polished Go TUI, reversible secret redaction, LSP/MCP/Channels/ACP, `mvdan.cc/sh/v3` wrapper unwrapping — blocked by non-permissive license + `opencode` overlap |

## What worked

- **Thoughtful secret redaction design:** Default-on `redact_secrets: true` replaces detected keys/PEMs/JWTs/passwords in tool outputs, attachments, MCP errors, and `!` commands with session-scoped reversible placeholders so edits around secrets do not clobber real values.
- **Hardened local client/server plumbing:** Defaults to a `0700` Unix socket directory (not TCP), validates `Host`/`Origin`/`Sec-Fetch-Site` on TCP, uses constant-time hashed bearer-token comparison (`minTokenLen = 16`), restricts API `config/set` to 5 TUI keys, and fingerprints Hyper refresh tokens in logs instead of logging raw credentials.
- **Strong guardrail ergonomics within the shell interpreter:** `mvdan.cc/sh/v3` unwraps wrappers (`nice`, `env`, `sh -c`) against the 65-command blocklist, `PreToolUse` hooks cover subagents and support fail-closed `on_error: "deny"`, and `PermissionKey` scopes bash session grants by command string (not just directory).
- **Standards-friendly interop surface:** Reads `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.cursorrules`, and `.agents/skills`/`.claude/skills`/`.cursor/skills`; speaks ACP over stdio for Zed/JetBrains; ships a clean JSON Schema (`schema.json`).

## What didn't work or surprised us

- **`FSL-1.1-MIT` blocks permissive adoption:** Despite Charm's tagline ("Charm loves open source"), Crush is source-available with a 2-year non-compete clause before converting to MIT per release.
- **No workspace trust gate before running code:** Opening a cloned repo containing `.crushrc`, `$(...)` in `crush.json`, or `.crush/plugins/*.sh` executes Bash with the user's shell privileges before the UI renders.
- **Telemetry + release check are default-on (and release check has no opt-out):** PostHog (`data.charm.land`) runs by default with a machine-ID hash and sends exception message strings via `event.Error`. Startup also hits `api.github.com` for release checks with no documented disable flag/env var (unlike Catwalk provider updates).
- **Plaintext credential storage:** API keys and OAuth tokens live in `~/.local/share/crush/crush.json` (`0o600`), with no OS keychain integration.
- **Minor doc/script drift:** `docs/advanced/06-metrics.md` links a stale path (`internal/llm/agent/event.go`); `scripts/run-labeler.sh` fails `shellcheck` (`SC2148`, missing shebang).
- **Unverifiable at runtime here:** `go` is absent, so build, unit tests, TUI, ACP, MCP, and LSP runtime behavior remain unverified.

## Agent / harness compatibility

Crush is a standalone terminal coding-agent platform (alternative to the active fleet) that reuses `AGENTS.md`/`CLAUDE.md`/`SKILL.md` conventions and exposes an ACP v1 stdio server for editors.

| Agent / harness | Support | Integration / lock-in | Tested here? |
|-----------------|---------|-----------------------|--------------|
| Claude Code (`claude`) | none | Competing platform; reuses `CLAUDE.md`, `.claude/skills/`, `~/.claude/skills/`, and adopts Claude Channels / Claude Code-aligned hook events | no |
| Codex (`codex`) | none | Competing platform; reuses `AGENTS.md` and `.agents/skills/` | no |
| Antigravity (`agy`) | none | Competing platform; no native integration | no |
| OpenCode (`opencode`) | none | Competing platform; direct overlap (shares historical Kujtim Hoxha MIT lineage) | no |
| OMP (`omp`) | none | Competing platform; no native integration | no |
| Other agents | partial | Standalone Go TUI/CLI + HTTP server + ACP stdio server (`crush acp`) for Zed/JetBrains; reads `GEMINI.md` and `.cursorrules`/`.cursor/skills/` | no |

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | neutral | Not run (`go` absent); LSP integration (`auto_lsp: true`) and Catwalk model catalog suggest solid code-context plumbing, unverified hands-on. |
| Speed | neutral | Native Go binary with persistent `crush server` daemon and embedded `mvdan.cc/sh/v3` shell likely lowers startup overhead, but unmeasured here. |
| Maintainability | + | Clean package layout, 1,730-line JSON Schema matching `crush.json`, and strong doc coverage across hooks/server/providers (minor stale path link in `06-metrics.md`). |
| Safety | - | `FSL-1.1-MIT` source-available non-compete license, no OS sandbox, no workspace-trust gate before executing `.crushrc`/plugins/`$(...)`, default-on PostHog telemetry + exception messages, and plaintext `0o600` credential JSON (partially offset by default-on secret redaction, `0700` Unix socket, and wrapper-aware command blocklist). |
| Cost Efficiency | neutral | Multi-provider BYOK plus optional Charm Hyper gateway and default-off `cache_warming`; no live cost or token delta measured. |
| Verifiability | + | `PreToolUse` fail-closed hooks, explicit permission-request observer events, peer-credential/token-hardened server API, and reversible secret redaction make runtime policy easier to audit than bare unsandboxed loops — though unverified hands-on and missing an out-of-band lossless prompt trace like `FreeHand`. |

## Verdict

**SKIP** — `license: FSL-1.1-MIT (source-available, non-permissive for 2 yr)`

`charmbracelet/crush` is a polished, actively maintained Go terminal coding agent (★29,832) with standout secret redaction, hardened Unix-socket client/server mode, LSP/MCP/Channels/ACP support, and wrapper-aware shell guardrails. However, under [ADR-0005](https://github.com/mattbutlerengineering/ai-tooling/blob/main/docs/adr/0005-verdict-vocabulary.md)'s permissive-OSS governance gate it cannot be adopted or picked while released under **`FSL-1.1-MIT`** (source-available with a 2-year non-compete before converting to MIT per release). It also directly overlaps our already-exercised MIT-licensed [`opencode`](opencode.md) (`RUN` evidence), runs default-on PostHog telemetry and unconditional startup release checks, stores credentials in plaintext JSON (`0o600`, no keychain), and executes project `.crushrc`/plugins/`$(...)` without a workspace-trust gate.

Re-evaluate only if (1) the catalog relaxes its permissive-license rule or a target release crosses its 2-year MIT conversion date, **and** (2) a hands-on Go build/run measures it head-to-head against `opencode` (with `CRUSH_DISABLE_METRICS=1`, `DO_NOT_TRACK=1`, and `CRUSH_DISABLE_PROVIDER_AUTO_UPDATE=1`).

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [crush](https://github.com/charmbracelet/crush) | platform | Charmbracelet's Go terminal coding agent (⚠️ FSL-1.1-MIT — source-available, MIT after 2 yr; ★29.8K) — TUI, client/server daemon, ACP stdio, LSP/MCP/Channels, reversible secret redaction, Bash `crushrc`/plugins; default-on PostHog telemetry, no OS sandbox or workspace-trust gate | Want a cross-platform Go terminal coding agent with built-in LSP, MCP/Channels, ACP editor support, and secret redaction | opencode, aider, pi, FreeHand, oh-my-pi |
