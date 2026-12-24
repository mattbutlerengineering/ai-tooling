# Evaluation: herdr-core

**Repo:** [herdrdev/herdr-core](https://github.com/herdrdev/herdr-core)
**Stars:** 1,396 | **Last updated:** 2026-12-23 (pushed) | **License:** Apache-2.0
**Last verified:** 2026-12-23
**Dev loop stage:** Agent Orchestration
**Layer:** Tooling (headless terminal runtime, Rust + `libghostty-vt`)
**Agents / harnesses:** Agent-agnostic (`hc --skill` + OSC 7501 Program Status Protocol); no built-in vendor registry

---

## What it does

**Herdr 2's headless terminal runtime (`hc`, `v0.1.23`, HEAD `b7a5ad1`, 2026-12-23)** — freshly rewritten in Rust + upstream `libghostty-vt` by Can (`ogulcancelik`), explicitly **not** copied from Herdr 1 (`herdrdev/herdr`). Runs programs and coding agents in holder-backed terminals that survive viewer closes, updates, and restarts (`--keep` + OSC 7577 program resume), exposes an OpenRPC/JSON-Schema API (`hc schema`), lets agents spawn/message/wait on child agents (`hc run`, `hc send`, `hc wait`), and connects remote machines via SSH or an optional `iroh` E2EE QUIC network. **Draws nothing** — it is a runtime, not a multiplexer or GUI.

### How it relates to `herdr` (Herdr 1)

| Aspect | `herdr` (`herdrdev/herdr`, Herdr 1) | `herdr-core` (`hc`, Herdr 2 runtime) |
|--------|--------------------------------------|--------------------------------------|
| Role | All-in-one terminal multiplexer (tabs/panes/workspaces + PTYs) | Headless runtime only — no layouts, workspaces, or UI |
| Status detection | Built-in agent detection & pane scraping | **OSC 7501 only** — zero screen guessing, zero vendor registry |
| Agent delegation | Supervision + `herdr` socket API | First-class parent/child tree (`hc run`, `hc send`, `hc wait --children`) + `hc --skill` |
| Code lineage | Original multiplexer (`ogulcancelik/herdr` → `herdrdev/herdr`) | Explicitly fresh rewrite (`AGENTS.md`: "Do not copy from Herdr 1") |
| Compatibility | Uses `herdr` CLI + `herdr-plugin.toml` plugins | Uses `hc` CLI + OpenRPC API (`skills/herdr-core/SKILL.md`: "not `herdr`") |

## How we tested it

**Evidence:** REVIEW

**Static Safety Gate code audit + script syntax/compile checks — not installed, binary not built or run (`cargo`/`zig` and `hc` not installed on this host).** Audited `README.md`, `AGENTS.md`, `docs/security.md`, `distribution/install.sh`, `scripts/restart-core.sh`, `crates/herdr-core/Cargo.toml`, `crates/herdr-core/src/SKILL.md`, `skills/herdr-core/SKILL.md`, and network/relay code (`src/network.rs`, `src/config.rs`, `src/network/net.rs`, `src/network/client.rs`). Did **not** invoke any `hc` command or touch real `~/.local/state/herdr-core`.

```text
sh -n distribution/install.sh                     # exit 0
python3 -m py_compile docs/via/vercel-sandbox.py  # exit 0
```

## Safety Gate code audit

**Safety Gate verdict: `PASS WITH CAVEATS`** — transparent, well-documented local trust model (`docs/security.md`) with clean login-env isolation on restart (`scripts/restart-core.sh` uses `env -i` allowlist so agent/CI env vars don't leak into new terminals).

- **Local access model:** Listens on a Unix socket (`$XDG_RUNTIME_DIR/herdr-core/<session>.sock` or state dir fallback) in mode `0700` dirs (Windows: named pipes scoped to account + SYSTEM). **Not a sandbox**: no per-client password or ACL; any process under your account can control all terminals. State/saved screens are **unencrypted** and may hold secrets.
- **No telemetry in core.** Unlike `herdr-app`, `herdr-core` has no telemetry reporting endpoint.
- **Install & updates:** `curl | sh` / `irm | iex` fetch `https://releases.herdr.dev/core/latest.json` and check SHA-256 against the manifest on the same service (no independent manifest signature). On macOS under `$HOME` (non-root), installer verifies Apple Developer ID `codesign` (team `2W9652Q7QR`, id `dev.herdr.core`) for `Herdr Core.app`. Windows code signing is conditional.
- **Opt-in cloud/relay networking (`src/network.rs`):** Ships an `iroh` 1.7.0 E2EE QUIC device-mesh stack with default hosted control plane `https://cloud.herdr.dev` and public relays `https://relay-eu1.herdr.dev`, `https://relay-us1.herdr.dev` (supports self-hosted relays; rejects plain `http://` except loopback). Not enabled by default, but widens the binary's dependency/attack surface (`aws-lc-rs`, `iroh`, `noq`, `hyper`, `rustls`).
- **Caveats:**
  1. Unattested release manifest checksums (HTTPS trust on `releases.herdr.dev` except macOS bundle `codesign`).
  2. Unencrypted terminal state/history on disk.
  3. Built-in `iroh` cloud/relay client defaults to `cloud.herdr.dev` / `relay-{eu1,us1}.herdr.dev` if you opt into `network` mode.
  4. `skills/herdr-core/SKILL.md` tells agents to prefer `hc` over their own sub-agent tool / `tmux` when `$HC_TERMINAL_ID` is set (and asks once otherwise).

## Agent / harness compatibility

| Agent / harness | Status | Notes |
|-----------------|--------|-------|
| claude | Compatible | Runs in `hc` terminals; reports status only if emitting OSC 7501. Installable stub `skills/herdr-core/SKILL.md` points to `hc --skill`. |
| codex | Compatible | Same agent-agnostic runtime + `hc --skill` CLI delegation; OSC 7501 required for status. |
| agy | Compatible | Runs in any `hc` PTY; status requires OSC 7501; no agy-specific coupling. |
| opencode | Compatible | Same agent-agnostic runtime; OpenCode/Pi/others can emit OSC 7501 / OSC 7577 (pi explicitly noted for resume). |
| omp | Compatible | Same agent-agnostic runtime; status requires OSC 7501. |
| Other agents | Compatible | Explicitly vendor-neutral; programs not emitting OSC 7501 simply have no agent status. |

## What worked

- **Clean architectural split from Herdr 1:** Separating the durable terminal/agent runtime (`hc`) from the UI (`herdr-app` or custom clients via `hc schema` OpenRPC) fixes the multiplexer-vs-orchestrator coupling seen in `herdr`.
- **Honest status & env hygiene:** OSC 7501-only status eliminates brittle screen-scraping heuristics; `scripts/restart-core.sh` and v0.1.23's login-env startup prevent `CLAUDE_CODE_*` env bleed across terminals.
- **First-class agent delegation & cross-machine reach:** Parent/child lifetime tracking, `hc wait --children`, `hc send` draft-wait protection, templates, and SSH/network remote execution give agents durable primitives without tmux fragility.

## What didn't work or surprised us

- **Not tested live here** (`cargo` + `zig` 0.16 missing; `hc` not installed on this host).
- **Large networking footprint** (`iroh`, `aws-lc-rs`, `hyper`, `rustls`) inside a "lean" runtime, though scoped to opt-in remote device networking.
- **Breaks Herdr 1 plugin ecosystem:** Existing Herdr 1 plugins (`herdr-reviewr`, `herdr-hunk-diff`, `herdr-kanso`, `herdr-over9k`) target `herdr` CLI/sockets, not `hc`.

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | + | OSC 7501-only status and explicit "report observed, never assumed" contract; clean login-env restart (source audit only, tests not run). |
| Speed | neutral | Native Rust + `libghostty-vt` runtime with `hc wait` event blocking instead of sleep polling; unbenchmarked here. |
| Maintainability | + | Lean OpenRPC single-source schema, fresh rewrite avoiding Herdr 1 debt, active releases (v0.1.23, pushed 2026-12-23). |
| Safety | mixed | Explicit local trust model + macOS `codesign` + zero telemetry + `env -i` restart; caveats: unattested manifest checksums, unencrypted state, default hosted `cloud.herdr.dev` / relays when opting into network mode. |
| Cost Efficiency | neutral | Free Apache-2.0 runtime; `hc wait` avoids wasteful agent polling turns (unmeasured). |
| Verifiability | + | Public Apache-2.0 source, generated `hc.openrpc.json` schema, and thorough `docs/security.md`. |

## Verdict

**CONDITIONAL** — `adopt-if:` you want the **Herdr 2** headless terminal runtime (`hc`) for durable agent terminals, OSC 7501 status, parent/child delegation, and SSH remote machines — and accept its single-account socket trust model and `curl | sh` (unattested manifest) install.

Sibling evaluation to `herdr` (Herdr 1): `herdr-core` is **not** a duplicate or fork — it is the fresh headless backend half of Herdr 2. Pair with `herdr-app` for a native desktop UI, or use standalone from CLI/agents/custom OpenRPC clients.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [herdr-core](https://github.com/herdrdev/herdr-core) | tool | Herdr 2's headless terminal runtime (`hc`, Rust + `libghostty-vt`, Apache-2.0) — durable agent terminals, OSC 7501 status, parent/child `hc run`/`send`/`wait` delegation, SSH & optional `iroh` remote machines | Running coding agents across shells/machines without losing sessions on viewer close, scraping screens for status, or brittle `tmux send-keys` scripting | herdr, rmux, dmux, claude-squad |
