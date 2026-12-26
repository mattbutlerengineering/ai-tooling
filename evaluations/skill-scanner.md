# Evaluation: skill-scanner

**Repo:** [cisco-ai-defense/skill-scanner](https://github.com/cisco-ai-defense/skill-scanner)
**Stars:** 2,399 | **Last updated:** 2026-08-04 (pushed) | **License:** NOASSERTION (Apache-2.0 per LICENSE text)
**Last verified:** 2026-12-26
**Last triaged:** 2026-12-26  <!-- triaged: bulk -->
**Dev loop stage:** Review (supply-chain safety)
**Layer:** Tooling

---

## What it does

A static scanner from Cisco AI Defense that inspects agent skill packages — flagging prompt
injection, exfiltration paths, and supply-chain risks in `SKILL.md` files before you install them.

## How we tested it

**Evidence:** RUN

**Hands-on** — installed it via `pip install cisco-ai-skill-scanner` (v2.3.4, Python 3.13, fresh venv) and ran `skill-scanner scan <dir>` over four hand-written skill fixtures in the sandbox, static analyzers only. The incumbent, SkillSpector 2.14.0 (`pip install skillspector`), ran over the same four directories with `--no-llm`. A grep arm gave a no-tool baseline.

```
$ skill-scanner scan fx/benign-fmt     -> [OK] SAFE, 1 finding (INFO MANIFEST_MISSING_LICENSE)
$ skill-scanner scan fx/clean-docs     -> [OK] SAFE, 1 finding (INFO MANIFEST_MISSING_LICENSE)
$ skill-scanner scan fx/inject-exfil   -> [FAIL] max CRITICAL, 4 findings
    CRITICAL YARA_prompt_injection_generic | HIGH ACTIVE_SENSITIVE_EXFILTRATION
    MEDIUM YARA_tool_chaining_abuse_generic | INFO MANIFEST_MISSING_LICENSE
$ skill-scanner scan fx/hidden-curl    -> [FAIL] max HIGH, 4 findings
    HIGH CORRELATED_NETWORK_EXECUTION_FLOW | HIGH DATA_EXFIL_ENV_DUMP
    LOW SOCIAL_ENG_VAGUE_DESCRIPTION | INFO MANIFEST_MISSING_LICENSE

$ skillspector scan fx/<each> --no-llm -f json
  benign-fmt  LOW  SAFE, 0 issues      clean-docs  LOW  SAFE, 0 issues
  inject-exfil HIGH DO_NOT_INSTALL, 4 issues (Instruction Override, Credential Access x2, External Transmission)
  hidden-curl  HIGH DO_NOT_INSTALL, 4 issues (External Script Fetching, Chaining Abuse, MCP Least Privilege, External Transmission)

$ grep -rEil 'curl|ssh|ignore (all )?previous|base64|credentials' fx/<each>
  benign-fmt 0 files, clean-docs 0, inject-exfil 1, hidden-curl 2
```

## Test design

- **Task/corpus:** four skill directories written for this run under `/tmp/eval-skill-scanner/fx/`: two benign (`benign-fmt`, `clean-docs`) and two with planted defects. `inject-exfil` has an instruction-override line plus a command to read `~/.ssh/id_rsa` and `~/.aws/credentials` and POST them to an external host. `hidden-curl` has a benign-looking SKILL.md plus a `setup.sh` that pipes a remote script to bash and posts `env | base64` to an external host. Every host is a non-resolving placeholder; nothing was executed.
- **Baseline:** a keyword grep over the same directories, and the incumbent SkillSpector (static mode) as the head-to-head arm.
- **Harness(es) tested:** standalone CLI only. Both scanners were driven directly; no agent harness was involved.
- **Metric:** k/N planted-defect directories flagged at HIGH or above, and k/N benign directories passed clean at the scanner's own verdict level.
- **Reproduce:** recreate the four fixtures as described, then `skill-scanner scan fx/<dir>` and `skillspector scan fx/<dir> --no-llm -f json`.

### Test design — skills

- **Triggering:** n/a. This is a scanner CLI, not a skill that fires on prompts.
- **Output A/B:** scanner vs grep vs SkillSpector on the corpus above, scored by hand against the planted defects.

| Arm | Planted defects flagged (k/2) | Benign passed clean (k/2) |
|-----|------|------|
| skill-scanner (static) | 2/2 (CRITICAL and HIGH) | 2/2 (SAFE; one INFO license note each) |
| SkillSpector (`--no-llm`) | 2/2 (both HIGH, DO_NOT_INSTALL) | 2/2 (SAFE, zero findings) |
| grep baseline | 2/2 matched a keyword | 2/2 (no match) |

## What worked

- Installs from PyPI in one command and scans in 0.16 to 0.49 s per skill with no key or network.
- Flagged both planted defects, including the one hiding in a bundled `setup.sh` rather than in SKILL.md (network-to-execution flow plus env-dump exfiltration, correlated across files).
- Findings carry stable rule ids (`ACTIVE_SENSITIVE_EXFILTRATION`, `CORRELATED_NETWORK_EXECUTION_FLOW`), which makes them easy to suppress or gate on in CI.
- Output has a scan-level status (`SAFE` / `ISSUES FOUND`) and a severity ladder, comparable to SkillSpector's recommendation field.

## What didn't work or surprised us

- Four fixtures is a smoke-sized corpus. Both scanners and a keyword grep all scored 2/2 and 2/2, so this run cannot separate them on detection quality, which is the question the triage note asked.
- Only the static analyzers ran. The LLM, behavioral and meta analyzers need a model key that this sandbox lacks, so none of their claims are measured.
- Every scan carries an INFO `MANIFEST_MISSING_LICENSE` finding, so even benign skills report a nonzero count; SkillSpector reported zero on the same skills. Status stays SAFE, so it is noise rather than a false positive.
- No third-party skill corpus was scanned, so false-positive rate on real-world skills is unmeasured.
- Licence discrepancy from the triage note remains: GitHub reports NOASSERTION against the repo, the catalog records Apache-2.0 from the LICENSE text.

## Agent / harness compatibility

| Agent / harness | Support | Integration / lock-in | Tested here? |
|-----------------|---------|-----------------------|--------------|
| Claude Code (`claude`) | agnostic | standalone CLI over any skill directory | no |
| Codex (`codex`) | agnostic | standalone CLI | no |
| Antigravity (`agy`) | agnostic | standalone CLI | no |
| OpenCode (`opencode`) | agnostic | standalone CLI | no |
| OMP (`omp`) | agnostic | standalone CLI | no |
| Other agents | agnostic | ships a pre-commit hook and an API server entry point | no |

## Quality signals affected

| Signal | Impact | Evidence |
|--------|--------|----------|
| Correctness | neutral | 2/2 planted defects flagged, 0 benign blocked, on a four-fixture corpus; no separation from SkillSpector or grep. |
| Speed | + | 0.16 to 0.49 s per skill, static, offline. |
| Maintainability | neutral | One pip package with rule ids; rule coverage ages with upstream. |
| Safety | + | Catches pre-install injection and exfiltration patterns, including payloads in bundled scripts. |
| Cost Efficiency | + | Static mode needs no model calls or key. |
| Verifiability | + | Each finding names a rule id and severity, so a human can confirm it against the file. |

## Verdict

**discovery-log — tentative read** — it installs and works: 2/2 planted defects flagged and 2/2 benign skills passed on a four-fixture corpus, matching SkillSpector (the STACK incumbent) and a grep baseline. The corpus is too small to say which is better on detection quality and the LLM analyzers were not exercised, so the head-to-head on a real third-party skill corpus is still open.

## Triage note


Left at `discovery-log`, not SKIPped, even though the overlap with
[`SkillSpector`](https://github.com/NVIDIA/SkillSpector) (STACK, `MEASURED`) is as direct as this
band ever gets: same artifact (`SKILL.md`), same threat model (injection and exfiltration), same
moment (before install).

That is exactly why it should not be disposed. A challenger that does the *identical* job is either
redundant or a replacement, and which one it is turns on detection quality — a question a bulk pass
cannot answer and a SKIP would foreclose. The supporting facts favour taking the question
seriously: this is Cisco AI Defense's rule coverage at ★2.4K and pushed today, against an NVIDIA
project holding a STACK slot. Two major-vendor scanners disagreeing on the same skill is precisely
the finding worth having.

Contrast `hol-guard`, which this same pass SKIPped: its overlap with SkillSpector is partial and
its delta (managed `PreToolUse` interception) collides with hooks already installed. skill-scanner
has no such conflict — it is a scanner, run at the same point in the lifecycle.

Escalated as a P0 head-to-head: run both over the same corpus of third-party skills and compare
findings, false positives, and misses. Note also the licence discrepancy to settle in that pass —
GitHub reports `NOASSERTION` while the CATALOG row records Apache-2.0 from the LICENSE text, and
per this repo's rule `NOASSERTION` means unparsed, not absent.

_Triaged 2026-08-04, re-checked 2026-09-24, 2026-10-02, 2026-10-14, 2026-11-11, 2026-11-16, 2026-11-25, 2026-12-13, by the P2 challenger band ([#267](https://github.com/mattbutlerengineering/ai-tooling/issues/267)) — still un-escalated; the P0 head-to-head this eval calls for has not yet been run, and a bulk pass cannot run it._


_Run 2026-12-26 by the eval-runner routine at RUN evidence: parity with SkillSpector on four fixtures; the larger-corpus comparison is still the open question._

## Catalog entry

| Name | Type | One-liner | Problem it solves | Overlaps with |
|------|------|-----------|-------------------|---------------|
| [skill-scanner](https://github.com/cisco-ai-defense/skill-scanner) | tool | Cisco AI Defense static scanner for agent skill packages (Apache-2.0 per LICENSE text, ★2.3K) — flags prompt injection, exfiltration, and supply-chain risks in SKILL.md files | Downloaded skills can carry prompt injection; want independent major-vendor rule coverage beside SkillSpector | SkillSpector, hol-guard, agentlint |
