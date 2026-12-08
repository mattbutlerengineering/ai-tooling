# Evaluation: Ratchet (manobhisriram)

**Repo:** [manobhisriram/Ratchet](https://github.com/manobhisriram/Ratchet)
**Stars:** n/a — no `repo-metadata.json` record for this slug yet (the cached `ratchet` record belongs to a different repo, `0xwilliamortiz/ratchet`) | **Last updated:** 2026-12-08 (HEAD commit `fc0bcf1`) | **License:** Apache-2.0
**Last verified:** 2026-12-08
**Last triaged:** 2026-12-08  <!-- triaged: bulk -->
**Dev loop stage:** Implement (runtime for agents that take real actions; off-loop for coding-agent workflows)
**Layer:** Infrastructure

---

## What it does

Crash-safe, self-improving AI agents (Apache-2.0) — journals every step so an agent resumes after a failure without repeating real actions, and learns from its own failures through eval-gated, human-approved fixes.

Every model and tool call is written to a SQLite journal before and after it runs, side effects carry deterministic idempotency keys, and a resumed run answers completed steps from the journal. A second loop (`ratchet improve`) mines failures, proposes edits to a declarative harness spec (never code), gates them (policy linter, regression set, paired-bootstrap significance on a validation split) and waits for a human `approve`. It is a runtime for agents that issue refunds, resets and emails; it is not a coding-agent add-on.

## How we tested it

**Evidence:** MEASURED

**Hands-on, measured.** Installed v0.1.0 from a shallow git clone into a fresh venv under `/tmp/eval-ratchet` (local-directory pip install, Python 3.13) and ran the built-in offline chaos benchmark: real subprocesses are crashed with `os._exit` mid-irreversible-effect; the `ratchet` arm resumes from the journal, the `naive` arm restarts the task without idempotency keys. Duplicate irreversible effects are counted from the simulated external systems' own effect logs. Then ran `ratchet improve` and `ratchet review` once.

```
$ ratchet --version          -> ratchet 0.1.0
$ ratchet doctor             -> OK: offline smoke run of sd-001-simple (completed)   (0.54 s)
$ ratchet chaos -d shopdesk --schedule crash-mid-effect --tasks 6 --seed 0
  ratchet: completed 100%, success 33%, recovered 100% of 2, duplicate irreversible 0, extra tokens +0%
  naive:   completed 100%, success 17%, recovered  50% of 2, duplicate irreversible 1, extra tokens +38%
$ ... shopdesk --seed 1
  ratchet: success 67%, recovered 100% of 4, duplicates 0, extra tokens +0%
  naive:   success  0%, recovered   0% of 4, duplicates 4, extra tokens +43%
$ ... -d itdesk --seed 0
  ratchet: success 0%, recovered 0% of 3, duplicates 0, unknown effects escalated 5
  naive:   success 0%, recovered 0% of 3, duplicates 3, unknown effects escalated 0
$ ... -d itdesk --seed 1
  ratchet: duplicates 0, unknown escalated 4   naive: duplicates 4
$ ratchet improve   (8.7 s) -> 6 proposals: 3 "proposed" (validation +13.3 / +15.0 / +18.3 pts, held-out +8.8 / +12.3 / +10.5),
                               3 auto-rejected (over-cautious escalate-before-refund, raised approval thresholds, one more targeted)
```

Totals over the four chaos runs (24 tasks, 2 domains, seeds 0–1): duplicate irreversible actions **0** for ratchet vs **12** for naive.

## Test design

- **Task/corpus:** the bundled ShopDesk and ITDesk task suites, `--tasks 6` per run, seeds 0 and 1, schedule `crash-mid-effect`. The model is Ratchet's deterministic scripted model (the tool prints that the numbers demonstrate mechanics only), so this measures the runtime, not any LLM.
- **Baseline:** the tool's own `naive` mode (restart the task, no idempotency keys) run on the same tasks and fault schedule.
- **Metric:** duplicate irreversible effects from the external effect logs, recovery rate, extra tokens, as printed by `ratchet chaos`.
- **Reproduce:** `git clone --depth 1 https://github.com/manobhisriram/ratchet src`, build a venv, pip-install the cloned directory, then `cd ws && ../v/bin/ratchet chaos -d shopdesk --schedule crash-mid-effect --tasks 6 --seed 0` (repeat for `-d itdesk`, `--seed 1`); then `ratchet improve && ratchet review`.

## What worked

- Installs from source with five pure-Python dependencies and runs fully offline; `doctor` plus a smoke task in half a second, each chaos run in 4–5 s.
- Zero duplicate irreversible actions across all 24 disrupted tasks versus 12 for the naive restart; ShopDesk recovery 100% (of 6 recoverable runs) vs 17% (1 of 6).
- Where an effect cannot be proven to have happened (ITDesk's SMS call), it escalates to a human rather than guessing (9 escalations over two seeds); ITDesk token overhead was negative for ratchet (−30% to −37%) because completed steps are answered from the journal.
- The improvement loop's gates visibly reject bad proposals: the approval-threshold loosening was blocked by the policy linter and the "escalate before every refund" change was auto-rejected as over-cautious.

## What didn't work or surprised us

- The scripted model is the only model exercised. No API key was available, so the real-model benchmarks the README lists as "coming soon" were not run; nothing here speaks to LLM behaviour.
- At six tasks per run the samples are tiny (recovered 2–4 runs per row); the README's own larger table (198 disrupted runs) is the vendor's and is not reproduced here.
- ITDesk "success" is 0% for both arms under this schedule; the benefit shows only in duplicates and escalations.
- The proposals in `improve` come from the offline proposer using remediation hints written by the suite author (the README says so), so it shows the gating machinery, not fix discovery.
- Scope: this is a runtime for customer-support-style agents with irreversible side effects. It does not plug into Claude Code or any coding workflow, so its value for this catalog's dev loop is unclear.
- No `repo-metadata.json` record exists for the slug, so stars are undeclared here.

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | + (for agents with irreversible effects) | 0 vs 12 duplicate irreversible actions in the disclosed chaos runs. |
| Speed | neutral | Each chaos run took 4–5 s; no latency claim measured against a real model. |
| Maintainability | neutral | Declarative spec versions with rollback; alpha 0.1.0, single author. |
| Safety | + | Policy linter, regression gate and human approval before any spec change; escalates on unknown effects. |
| Cost Efficiency | + (scripted model) | Recovery added +0% tokens vs +38–43% for naive on ShopDesk. |
| Verifiability | + | Every run writes md/json/html reports and a SQLite journal a human can replay. |

## Verdict

**discovery-log — tentative read** — the crash-safety claim reproduces offline (0 vs 12 duplicate irreversible actions, scripted model), but it is a runtime for building real-world-action agents rather than a tool for our own dev workflow, which WORKFLOW.md's exclusions treat as out of scope; whether it belongs in the catalog's dev loop is a human's scope call, and nothing was measured with a real model.

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [Ratchet (manobhisriram)](https://github.com/manobhisriram/Ratchet) | harness | Crash-safe, self-improving AI agents (Apache-2.0) — journals every step so an agent resumes after a failure without repeating real actions, and learns from its own failures through eval-gated, human-approved fixes | Agent crashes or interruptions repeat already-completed real-world actions on retry, with no journal distinguishing done from pending | Jixu, dot-reflex, filesnap |
