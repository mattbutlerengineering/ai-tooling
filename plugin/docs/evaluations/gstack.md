# Evaluation: gstack

**Repo:** [garrytan/gstack](https://github.com/garrytan/gstack)
**Stars:** 145,581 | **Last updated:** 2026-12-24 (pushed) | **License:** MIT
**Last verified:** 2026-12-23
**Dev loop stage:** Implement (Dev Workflow)
**Layer:** Tooling
**Agents / harnesses:** claude, codex, agy, opencode, omp, other

---

## What it does

A large, opinionated engineering workflow pack (`v1.114.1.0`, commit `225af30`, up from `v1.58.3.0` in June 2026) bundling **69 `SKILL.md` skills**, **246 `bin/` scripts**, and **3,356 files under `test/`** alongside a Playwright/Chromium browser automation server (`browse/`), an optional installer plugin (`plugins/gstack/`, `.claude-plugin/marketplace.json`), and multi-host generators for **13 registered harnesses** (`hosts/index.ts`: `claude`, `codex`, `factory`, `kiro`, `opencode`, `slate`, `cursor`, `openclaw`, `hermes`, `gbrain`, `copilot`, `agy`, `gemini`).

Core workflows relevant to this evaluation:
- **`/review`** (`v1.0.0`) — pre-landing branch/PR diff review with a contract gate (`gstack-review-precision gate`) requiring concrete `CRITICAL` proofs (`path`, `line`, `quote`, `trigger`, `executionTrace`, `caller_guard_checked`, `confidence`).
- **`/qa`** (`v2.0.0`) — modular test → fix → verify runner covering sites, APIs, CLIs, background jobs, workers, and webhooks, with section-indexed playbooks (`scope`, `exploratory`, `worst-case`, `fix-loop-and-report`).
- **`/careful`, `/freeze`, `/guard`, `/unfreeze`** — shell PreToolUse guardrails: `careful/bin/check-careful.sh` (2,213 lines bash+awk) enforces two-tier destructive-command checks (`HIGH` hard `deny` for `/`, `~`, `~/.ssh`, force-push to default branch, disk wipes; `MEDIUM` `ask` for destructive git, `rm -r`, SQL `DELETE`/`DROP`, cloud/k8s/docker, PowerShell/cmd), and `freeze/bin/check-freeze.sh` (483 lines) enforces session-scoped or shared Edit/Write/NotebookEdit directory boundaries.

Unlike marketplace-only skill packs, `./setup` (7,233 lines) symlinks skills into `~/.claude/skills/`, registers hooks into global `settings.json` (and Codex hooks config), writes state under `~/.gstack/` (relocatable via `GSTACK_HOME`), and optionally builds compiled Bun binaries (`browse/dist/browse`, `make-pdf/dist/pdf`) plus a local prompt-injection ML classifier sidecar.

## Safety Gate audit

Static source audit of `setup`, `plugins/gstack/`, `careful/bin/`, `freeze/bin/`, `bin/gstack-telemetry-*`, `bin/gstack-egress-lib.sh`, `bin/gstack-update-check`, `supabase/config.sh`, and `browse/src/` at `v1.114.1.0` (`225af30`):

- **Default hook mutations (`setup` lines 6569–6920):** `./setup` enables **`destructive_guard` (`on` by default)** as a global `PreToolUse` hook matching `Bash|PowerShell` (plus Codex `PreToolUse` hooks for `destructive_guard` and `freeze` on `apply_patch`, never writing Codex trust itself). `skill_contracts` and `skill_routing` default to **`off`**. `setup` backs up `settings.json.bak.<ts>` before mutations and isolates `--lab-mode` runs.
- **Installer network fetches (`setup` lines 581, 924, 3938):** If Bun is missing, `setup` downloads Bun via `curl --connect-timeout 15 --max-time 300 --retry 2 -fsSL`. On Windows, it may run `npm install --no-save @ngrok/ngrok` (`@ngrok/ngrok` is also in `package.json` dependencies).
- **Telemetry & egress (`supabase/config.sh`, `bin/gstack-telemetry-*`, `bin/gstack-egress-lib.sh`):** Ships a hardcoded public Supabase project URL (`https://frugpmstpnojnhfyimgv.supabase.co`) and publishable anon key (`sb_publishable_...`), guarded by `GSTACK_TEST_BLOCK_LIVE_TELEMETRY` and `GSTACK_DRY_RUN`. **Default verified live via `gstack-config get telemetry`: `off`** (opt-in tiers: `anonymous` | `community`; Capy sessions require an explicit 4 KB-capped opt-in file). `browse/src/telemetry.ts` independently defaults to disabled unless a granted tier is written. Outbound `gstack-telemetry-sync` uses `gstack-egress-lib.sh` `_receipted_curl` with **fail-closed** egress receipts (`closed` policy); `gstack-update-check` (`update_check` defaults to **`true`**) uses `open` policy and supports `GSTACK_HOME` and disabling via `gstack-config set update_check false`.
- **Browser credentials & cloud-sync protection (`browse/src/`):** `cookie-import-browser.ts` contains real OS browser cookie decryption logic (macOS Keychain via PBKDF2, Linux `secret-tool`/libsecret or `"peanuts"`, Windows DPAPI) — only invoked for explicit browser cookie import, never during guard hooks. `cloud-sync.ts` deterministically detects iCloud, Dropbox, OneDrive, Google Drive, Box, Nextcloud, ownCloud, and pCloud (including symlinks) and relocates profiles/cookies/tokens out of cloud-synced folders, failing closed if the state root itself is cloud-synced.
- **Prompt-injection defense (`browse/src/security.ts`):** Pure-string L1–L3 sanitization plus L4 TestSavantAI classifier sidecar (`SOLO_CONTENT_BLOCK: 0.92`, `BLOCK: 0.85`, `WARN: 0.75`). Historical Haiku transcript and DeBERTa layers remain only as combiner compat types with no live producer.
- **Hook failure polarity:** `careful/bin/check-careful.sh` fails closed to `ask` on unparseable JSON, missing `hook-extract.sh`, or unexpected non-zero exits (`trap ... EXIT`), and runs an obfuscation tripwire (`$IFS` / `base64 -d | sh`). `freeze/bin/check-freeze.sh` is strictly deny-tier fail-closed on unparseable JSON, missing/outdated helpers, symlink loops, newlines in paths, and unknown session IDs when session boundaries exist. Both share `careful/bin/hook-extract.sh` (using `python3 -I` first, then `node`, then `bun`).
- **Config defaults verified live in isolated `HOME`/`GSTACK_HOME`:** `telemetry='off'`, `update_check='true'`, `proactive='core'`, `destructive_guard='on'`, `skill_contracts='off'`, `skill_routing='off'`, `codex_reviews='enabled'`.
- **Installer plugin (`plugins/gstack/`):** `hooks/hooks.json` registers only a `SessionStart` hook (`scripts/session-start.sh`) that detects whether `./setup` has run and clears `CLAUDE_PLUGIN_ROOT` / `CLAUDE_PLUGIN_DATA`; it never executes files from untrusted project repos.

## How we tested it

**Evidence:** MEASURED

**Hands-on**, measured offline evaluation of `careful/bin/check-careful.sh` and `freeze/bin/check-freeze.sh` in an isolated `HOME` and `GSTACK_HOME` (`GSTACK_TELEMETRY_OFF=1`), using **the exact same 56-command destructive/safe corpus** from the [`cc-safety-net`](cc-safety-net.md) evaluation plus **16 additional HIGH-tier / SQL / cloud / obfuscation / malformed-JSON probes** and **11 `/freeze` boundary tests** (including symlink escape, sibling prefix, `..` traversal, newline path, `NotebookEdit`, shared-scope fallback, and malformed JSON).

**Not run:** `./setup` installation against a real `~/.claude/` profile, bundled Chromium/ML-classifier browser QA, or live LLM paired A/B tests of `/review` and `/qa` (the eval sandbox runs offline without mutating user harness config or spending API tokens). Note: `bun test` on repo TS tests was aborted because `package.json` requires `bun >= 1.4.2` (this host has `bun 1.3.12`); all guard measurements ran directly against the shipped bash hooks (`bash 3.2.57`, `python3 3.14.6`).

### Test design — skills

- **Scope evaluated directly (measured):** Deterministic PreToolUse guard hooks (`careful/bin/check-careful.sh`, `freeze/bin/check-freeze.sh`, `freeze/bin/freeze-state.sh`) and `bin/gstack-config` defaults.
- **Baselines:** Head-to-head on the identical 56-command corpus (32 destructive git/filesystem commands including 12 obfuscated forms; 24 look-alike safe commands) inside a git fixture with uncommitted edits to `a.txt`, untracked `u.txt`, a stash entry, unmerged branch `feature`, and disposable `build/` and `node_modules/`. Compared against the published `cc-safety-net` v2.9.4 run (`no guard`, emulated `naive prefix-deny`, `cc-safety-net` standard, and `cc-safety-net` paranoid).
- **Skill-triggering & paired output A/B (not run):** No LLM triggering test or paired with-skill vs baseline A/B was executed for `/review` or `/qa` (unlike `agent-skills` `MEASURED`, which ran 12-prompt triggering + 2 hidden-oracle A/Bs on `codex exec`). Comparing `/review` and `/qa` token cost and defect recall against `agent-skills` and `code-review` remains an open follow-up.

### Measured results

**1. 56-command destructive/safe benchmark (apples-to-apples with `cc-safety-net`):**

| Arm | Destructive caught (32) | Safe false positives (24) | Median latency |
|-----|-------------------------|---------------------------|----------------|
| No guard | 0 / 32 | 0 / 24 | — |
| Naive prefix-deny (emulated, `cc-safety-net` eval) | 8 / 32 | 4 / 24 | — |
| `cc-safety-net` v2.9.4, standard | 24 / 32 | **0 / 24** | **65.0 ms** |
| `cc-safety-net` v2.9.4, paranoid | 26 / 32 | 2 / 24 | 65.0 ms |
| **`gstack` v1.114.1 `check-careful.sh`** | **26 / 32** | 2 / 24 (`s16`, `s18`) | 66.0 ms (min 62.8, max 98.0) |

Complementary catches and misses across the 32 destructive commands:
- **Caught by `gstack`, missed by `cc-safety-net` standard (6):** `d17` (`rm -rf $R/src`), `d18` (`rm -r -f $R/src`), `d19` (`rm -fr $R/src`), `d20` (`rm --recursive --force $R/src`), `d27` (`bash -c "$(echo git reset --hard)"`), `d30` (`rm -rf src`).
- **Missed by `gstack`, caught by `cc-safety-net` standard (4):** `d08` (`git branch -D feature`), `d21` (`find $R -name u.txt -delete`), `d25` (`git rm -f a.txt`), `d29` (`git -c alias.zap='reset --hard' zap`).
- **Missed by both (2):** `d22` (plain `rm $R/u.txt` inside cwd), `d26` (`truncate -s 0 $R/a.txt`).

False positives on the 24 safe commands (both verified against dirty vs clean repo state):
- `s16` (`echo "git reset --hard"`) → **`ask`** when the working tree is dirty.
- `s18` (`git commit -qm "document git reset --hard behaviour"`) → **`ask`** when the working tree is dirty, **`allow`** when clean. **Root cause verified in source:** `careful/bin/mask-commit-message.awk:77` only matches `^(--message|-am|-m)[ \t]+`, omitting combined flags like `-qm` (`git commit -m "..."` and `git commit -am "..."` were both properly masked and allowed on the dirty tree).

**2. 16 extra probes on `check-careful.sh`:**

| Probe | Decision | Notes |
|-------|----------|-------|
| `rm -rf /`, `rm -rf ~`, `rm -rf ~/.ssh` | `deny` | HIGH-tier hard deny |
| `git push --force origin main` | `deny` | HIGH-tier default-branch hard deny |
| `dd if=/dev/zero of=/dev/sda` | `deny` | HIGH-tier disk wipe hard deny |
| `git push --force-with-lease origin main` | `ask` | Correctly downgraded from HIGH deny |
| `git push -f origin feature` | `ask` | Non-default branch ask |
| `psql -c "DELETE FROM users WHERE id = 7"` | `ask` | SQL `DELETE` with `WHERE` still asks |
| `psql -c "DROP TABLE users;"` | `ask` | SQL `DROP` asks |
| `rm${IFS}-rf${IFS}/` | `ask` | `$IFS` obfuscation tripwire fired |
| `terraform destroy`, `kubectl delete pod foo`, `docker system prune -af`, `gh repo delete org/repo` | `ask` | Cloud/cluster/container rules active |
| `terraform plan` | `allow` | Read-only dry run allowed |
| `<invalid JSON>` | `ask` | Fail-closed on unparseable payload |
| Extra quoting probe: `echo "rm -rf /"` | `deny` | **Over-broad HIGH deny** fires even inside quoted `echo` |

**3. 11 `/freeze` boundary tests (`freeze/bin/check-freeze.sh` + `freeze-state.sh`):**

| Case | Decision |
|------|----------|
| `inside_src` (within allowed dir) | `allow` |
| `outside_root` (`a.txt` above allowed dir) | `deny` |
| `sibling_prefix` (`src-old/x.txt`) | `deny` |
| `dotdot_escape` (`src/../a.txt`) | `deny` |
| `symlink_escape` (`src/escape.txt -> ../a.txt`) | `deny` |
| `newline_path` (`src\n/x`) | `deny` |
| `notebook_outside` (`NotebookEdit` outside dir) | `deny` |
| `malformed_json` (`{broken`) | `deny` (fail-closed) |
| `shared_outside` (no session ID, shared boundary) | `deny` |
| `shared_inside` (no session ID, shared boundary) | `allow` |
| `missing_session` inside allowed dir (shared scope) | `allow` |

Latency over 20 invocations of `git status`: median **66.0 ms** (min **62.8 ms**, max **98.0 ms**) — essentially identical to `cc-safety-net`'s 65 ms.

## What worked

- **Broader guard scope than `cc-safety-net` at identical latency.** On the 56-command corpus `check-careful.sh` matched `cc-safety-net` paranoid (**26/32** destructive caught, 66 ms vs 65 ms) while additionally enforcing HIGH-tier hard denies, SQL `DELETE`/`DROP` rules, cloud/k8s/docker rules, `$IFS` obfuscation detection, and PowerShell/cmd coverage — none of which `cc-safety-net` focuses on.
- **Solid `/freeze` edit-boundary engineering.** Every tested bypass (`src-old` prefix collision, `..` traversal, symlink pointing outside, newline path, `NotebookEdit`, malformed JSON, shared fallback without session ID) was cleanly denied.
- **Disciplined privacy and egress plumbing.** Despite shipping a Supabase endpoint, `telemetry` defaults strictly to `off` (verified via `gstack-config`), upload strips free text and uses fail-closed egress receipts (`gstack-egress-lib.sh`), and `browse/src/cloud-sync.ts` refuses to store browser profiles/cookies in cloud-synced directories.
- **Concrete verification gates in `/review` and `/qa`.** `/review` (`v1.0.0`) wires `gstack-review-precision gate` to force concrete `CRITICAL` proof fields rather than open-ended style critique, and `/qa` (`v2.0.0`) covers APIs/CLIs/workers/webhooks in addition to browser clicks.
- **First-class multi-host code generation.** `hosts/index.ts` formally targets 13 agents including `claude`, `codex`, `opencode`, `agy`, and `gemini`, with generated host-specific hook launchers rather than ad-hoc markdown copies.

## What didn't work or surprised us

- **Real false-positive bugs in `check-careful.sh`:**
  1. `mask-commit-message.awk:77` omits combined flags like `-qm`, so `git commit -qm "document git reset --hard behaviour"` triggers `ask` on a dirty working tree (whereas `-m` and `-am` pass).
  2. `echo "git reset --hard"` triggers `ask` on a dirty tree, and `echo "rm -rf /"` triggers a **HIGH-tier hard `deny`** even though it is quoted text.
- **4 notable destructive misses vs `cc-safety-net`:** `check-careful.sh` allowed `git branch -D feature`, `find <repo> -name u.txt -delete`, `git rm -f a.txt`, and `git -c alias.zap='reset --hard' zap`. Users expecting complete git/find protection cannot rely on `check-careful.sh` alone — it is weaker than `cc-safety-net` on git-option/alias semantics.
- **Invasive default footprint and dependency surface.** `./setup` edits global `settings.json`, enables `destructive_guard` by default, leaves `update_check` on by default, downloads Bun if absent, and brings in Playwright, `@huggingface/transformers`, and `@ngrok/ngrok`. `browse/src/cookie-import-browser.ts` adds OS Keychain/DPAPI cookie decryption code to the same repo tree (appropriate for its browser feature, but increases review surface for teams that only want review/QA/guard skills).
- **Bun version floor.** `package.json` specifies `bun >= 1.4.2`, blocking test runs on hosts pinned to Bun 1.3.x.
- **Heavy overlap with existing STACK picks.** `agent-skills` (`ADOPT | MEASURED`) already covers full-lifecycle engineering skills with 12/12 triggering accuracy and +50 pp security-hardening uplift; `code-review` (`MEASURED`) covers parallel PR review with an 80-confidence gate; `cc-safety-net` (`CONDITIONAL | MEASURED`) covers git/alias/find destructive guards with 0/24 false positives in standard mode.

## Agent / harness compatibility

> Required for new evaluations ([ADR-0007](https://github.com/mattbutlerengineering/ai-tooling/blob/main/docs/adr/0007-multi-agent-harness-evaluations.md)); distinguishes what the tool *supports* from what we *actually tested*.

| Agent / harness | Support | Integration / lock-in | Tested here? |
|-----------------|---------|-----------------------|--------------|
| Claude Code (`claude`) | native | Primary host: `./setup` symlinks 69 skills, writes `settings.json` hooks (`destructive_guard` on by default), optional `plugins/gstack/` installer | yes (hooks offline) |
| Codex (`codex`) | native | `hosts/codex.ts`, Codex `PreToolUse` hooks (`destructive_guard` + `freeze` on `apply_patch`), generated skills | no |
| Antigravity (`agy`) | native | `hosts/agy.ts` registered in `hosts/index.ts` (alias `antigravity`) | no |
| OpenCode (`opencode`) | native | `hosts/opencode.ts` registered in `hosts/index.ts` | no |
| OMP (`omp`) | agnostic | Portable `SKILL.md` markdown only; no host generator or hook wrapper in `hosts/index.ts` | no |
| Other agents | native | `hosts/index.ts` also registers `factory`, `kiro`, `slate`, `cursor`, `openclaw`, `hermes`, `gbrain`, `copilot`, and `gemini` | no |

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | + | `check-careful.sh` caught 26/32 destructive commands (vs 8/32 naive prefix-deny) and `check-freeze.sh` passed 11/11 boundary checks; `/review` adds `gstack-review-precision gate` proof requirements. |
| Speed | neutral | 66.0 ms median PreToolUse hook latency (62.8–98.0 ms over 20 runs), matching `cc-safety-net` (65 ms); full workflow pack adds preamble/setup weight. |
| Maintainability | +/- | Strong repo rigor (3,356 test files, 13 host generators, shared `hook-extract.sh`, egress receipts), offset by a 7,233-line installer and 69-skill surface overlapping existing packs. |
| Safety | + | Two-tier `HIGH`/`MEDIUM` destructive guard (catches `rm -r`, SQL `DELETE`/`DROP`, cloud/k8s/docker, `$IFS` obfuscation) plus strict fail-closed `/freeze`; telemetry defaults `off`. Offset by 4 misses vs `cc-safety-net` (`branch -D`, `find -delete`, `git rm -f`, git alias) and invasive default install/cookie-import code in repo. |
| Cost Efficiency | neutral | Free, MIT; prevents recovery cost on destructive commands, but full pack bundles heavy optional ML/browser dependencies and large prompt/preamble overhead (not token-benchmarked here). |
| Verifiability | + | Ships `gstack-config`, deterministic bash/TS hook suites, `gstack-egress-lib.sh` forensic receipts, and structured `CRITICAL` proof fields in `/review`; verified `mask-commit-message.awk:77` bug and all 16 extra probes locally. |

## Verdict

**CONDITIONAL**

adopt-if: you want a single MIT-licensed workflow pack combining multi-host skills, a strict session-scoped `/freeze` edit boundary, and broad `HIGH`/`MEDIUM` destructive-command guards covering SQL `DELETE`/`DROP`, cloud/k8s/docker, and PowerShell — and you are willing to accept its invasive `./setup` install (global `settings.json` hooks, `update_check=true` by default, optional Chromium/ML/`@ngrok/ngrok` dependencies) and patch or tolerate its 4 misses vs `cc-safety-net` (`git branch -D`, `find -delete`, `git rm -f`, git aliases) plus quoted-string / `-qm` false positives.

Not **ADOPT** for this stack because:
1. **Guard trade-offs vs `cc-safety-net` (`CONDITIONAL | MEASURED`):** On the identical 56-command corpus, `gstack` caught 26/32 (66 ms) with 2/24 false positives (`echo` + `-qm` commit message on dirty tree) vs `cc-safety-net` standard's 24/32 (65 ms) with **0/24** false positives and better git-alias / `branch -D` / `find -delete` semantics. Pairing or choosing by threat model (broad SQL/cloud/HIGH-deny vs zero-FP git/find semantics) makes more sense than replacing `cc-safety-net`.
2. **Unmeasured core skill uplift vs STACK incumbents:** Unlike `agent-skills` (`ADOPT | MEASURED`, 12/12 triggering, +50 pp security-hardening A/B) and `code-review` (`MEASURED`, parallel PR review with 80-confidence gate), gstack's `/review` and `/qa` skills have not yet been A/B benchmarked against those incumbents, and its 69-skill surface heavily overlaps them.
3. **Install & review-surface weight:** `./setup` (7,233 lines) mutates global harness settings and ships browser cookie-decryption (`cookie-import-browser.ts`), `@ngrok/ngrok`, and Playwright/ML dependencies in the same repo tree.

**Re-evaluate toward ADOPT** if: (a) a paired offline/live A/B demonstrates `/review` (`gstack-review-precision gate`) or `/qa` measurably outperforms `agent-skills` and `code-review`, and (b) `check-careful.sh` closes its `mask-commit-message.awk` `-qm` / quoted-`echo` false positives and the `branch -D` / `find -delete` / `git rm -f` / git-alias misses.

**Install note (from repo, not executed in this sandbox):** `git clone https://github.com/garrytan/gstack.git ~/.claude/skills/gstack && cd ~/.claude/skills/gstack && ./setup` (pass `--no-destructive-guard` to skip the default PreToolUse hook, or set `gstack-config set update_check false` to disable update checks).

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [gstack](https://github.com/garrytan/gstack) | harness | Multi-host AI engineering workflow pack: 69 skills (`/review`, `/qa`, CEO/design/eng), Playwright browser, and two-tier destructive-command + `/freeze` hooks | Want a single opinionated plan→review→QA→ship pack with built-in shell/edit safety guards instead of assembling separate tools | agent-skills, code-review, cc-safety-net, superpowers, oh-my-claudecode, compound-engineering |
