# Evaluation: loop (R3DRUN3)

**Repo:** [R3DRUN3/loop](https://github.com/R3DRUN3/loop)
**Stars:** 156 | **Last updated:** 2026-12-16 (pushed) | **License:** Unlicense
**Last verified:** 2026-12-17
**Last triaged:** 2026-12-17  <!-- triaged: bulk -->
**Dev loop stage:** Review
**Layer:** Tooling

---

## What it does

A Kubernetes-native agentic offensive-security framework: runs AI red-team agents against live cluster workloads for authorized penetration testing, rather than against a single app or codebase.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the
repo's description, topics, and license/star metadata from the GitHub search API.
Sufficient to place it against catalogued offensive-security peers, not to confirm its
behaviour.

## Verdict

**discovery-log — tentative read** — not exercised; overlaps catalogued offensive-security tooling (ARTEX-CC, Zazy-Pentest-Plugin-for-Claude, ghostsecurity/skills), but targets Kubernetes cluster workloads specifically, a different surface than the Claude-Code-centric pentesting plugins already catalogued.

_Triaged 2026-12-17 by the daily discovery pass. Left at `discovery-log`: none of its
overlaps are STACK picks, and the k8s-specific scope is differentiated enough from the
existing pentest plugins to warrant a real eval rather than a redundancy SKIP._
