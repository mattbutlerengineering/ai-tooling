# Evaluation: agent-secrets-hooks

**Repo:** [Sh0oya/agent-secrets-hooks](https://github.com/Sh0oya/agent-secrets-hooks)
**Stars:** 3 | **Last updated:** 2026-12-07 (pushed) | **License:** MIT
**Last verified:** 2026-12-14
**Last triaged:** 2026-12-14  <!-- triaged: bulk -->
**Dev loop stage:** Review
**Layer:** Tooling

---

## What it does

A small, zero-dependency set of Claude Code hooks that let the agent see environment variable
*names* but never their *values*. It blocks the tool calls that would print a secret into the
chat transcript — `cat .env`, `printenv`, `vercel env pull`, and documented workarounds — and
suggests a names-only command instead.

## How we tested it

**Evidence:** SOURCE-ONLY

We did **not** install or run this tool. This evaluation is source-grounded only: the repo's
README. Sufficient to place it against catalogued credential-handling tools, not to confirm the
hook coverage is complete against novel workarounds.

## Triage note

New today (P3 backlog). Adjacent to `keyhandoff` (credential handling) and `declaude` (secret-leak
forensics), but narrower and more mechanical: a hook blocklist for one specific leak path
(secrets into the transcript via ordinary shell commands) rather than a keyring or an audit scan.
Very early (★3) with no clear redundant incumbent at this granularity; left at `discovery-log`.
