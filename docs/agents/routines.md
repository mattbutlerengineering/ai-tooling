# Routines: unattended cloud agents

A **routine** is a scheduled Claude Code cloud agent that runs against this repo on its
own (the daily discovery-and-triage pass is the canonical one). Routines are defined
server-side at <https://claude.ai/code/routines> — nothing in this repo schedules them.
Their only in-repo lever is this file: every routine checks out the repo and reads
`CLAUDE.md`, which points here. The canonical copy of each routine's prompt lives in
[`routine-prompts/`](routine-prompts/) so a change to one is a reviewed diff rather than
an edit nobody can see; pasting it into the routine is the one manual step.

**A routine never leaves an issue open.** Everything a pass reports goes in its PR body,
and a tool worth using becomes a recommendation PR (below), not a `promote:` issue.

This doc is the branch-and-merge contract. For what a routine may *conclude*, see the
eliminate-only rule in `CLAUDE.md` and `NEXT-EVALS.md` — that is unchanged and
independent of anything below.

## The rule: a routine lands its own PR

**A routine merges its own PR into `main` once CI is green.** It does not park the PR
for human review.

The old posture — open a PR, then self-check-in every 30–60 minutes until a human
merges it — produced the exact failure it was meant to avoid. PR #291 (discovery
2026-07-31) sat open ~24h across roughly a dozen check-in cycles and merged at
2026-08-01T20:03Z; PR #293 (discovery 2026-08-01) was closed one minute later at
20:04Z. Two catalog PRs cannot coexist — they both rewrite `CATALOG.md`,
`COMPARISON.md`, `NEXT-EVALS.md` and `WATCHLIST.md` — so the second day's work was
discarded rather than merged. Landing each pass before the next one starts is what
keeps that from recurring.

Review still happens; it happens *after* the merge, on a small dated commit that is
trivial to revert, instead of *before* it, on a branch that rots while it waits.

## Sequence

1. **Start from fresh `main`.** `git fetch origin main && git checkout -b routine/<lane>-<YYYY-MM-DD> origin/main`.
   Branch name is `routine/<lane>-<date>` (e.g. `routine/discovery-2026-08-01`). Nothing
   keys on the prefix mechanically — it is a convention that makes the lane greppable in
   `gh pr list` and obvious in the log.

2. **Check the lane is clear first.** `gh pr list --state open --json number,headRefName`.
   If a PR from the same lane is still open, resolve it before opening a second one —
   land it if it is green, or close it if this run supersedes it. **Never leave two PRs
   from the same lane open at once.** This is the rule that would have saved #293.

3. **Do the work, then gate it.** `make fix && make check`.
   **Every red gate is a blocker.** There is no exception, including detector A.

   This step used to carve one out — *"a detector-A-only failure is not a blocker … note
   it in the PR body and continue"* — because the network install resolver reported
   *could not check* as `BROKEN`, so an unreachable sandbox failed the build. #448 ended
   that: only a 404 is `BROKEN` now, and an unreachable registry is `UNCHECKED`. With no
   network the detector reports its gap and exits 0, so `make check` is simply green:

   ```
   == A. install resolver — 52/85 target(s) checked ==
     UNCHECKED [pypi] markitdown  (STACK.md) — URLError
     UNCHECKED …and 23 more target(s)
     INCONCLUSIVE — 33 target(s) could not be checked; not a gate failure (no commit caused it)
   ```

   That block is a **disclosed gap, not a failure** — do not read `UNCHECKED` or
   `INCONCLUSIVE` as red, and do not re-add the exception on seeing them. What is left
   under `BROKEN` is a real 404, which is the one thing this detector exists to catch and
   which this lane is least able to notice: a discovery pass writes install commands into
   `CATALOG.md` and `evaluations/`, the files detector A reads. The old carve-out named a
   *detector* rather than a *cause*, so it excused that too.

   Expect it to be **slow** rather than fast when the network is unreachable —
   `TIMEOUT = 15` across 85 targets means tens of seconds. Slow is not hung.

4. **Open the PR.** Conventional-commit title, body stating what changed and the gate
   result. The discovery pass opens **no scan issue** any more: its candidates table lives
   in the PR body, so there is nothing to close. If a pass *is* working an existing issue,
   put a **`Closes #<issue>`** line in the PR body so the merge closes it.

   The keyword is the whole of it. GitHub closes an issue only on one of its
   [closing keywords](https://docs.github.com/articles/closing-issues-using-keywords) —
   `Closes`, `Fixes`, `Resolves` — and `Scan issue: #<n>` is **not** one of them. That was
   the live shape until #522: every pass wrote the reference, every PR merged green, and
   **13 scan issues from 2026-08-09 to 2026-08-23 sat open** while the work each described
   had landed the same day. Nothing was wrong with the passes; the word did not close.

   `discovery/README.md` had stated the intended lifecycle the whole time — a scan issue
   "is closed by the pull request that catalogs those findings" — and nothing coupled that
   sentence to this file, the one a routine actually reads. That is the two-copies-of-one-
   fact shape `CLAUDE.md` names for the count extractors, in prose.

   (The closing-keyword rule is why the discovery pass stopped opening scan issues: the
   routine's own prompt kept writing the non-closing form, so the cheapest fix was to
   remove the thing to close.)

   A reference that does not close is worse than no reference: it reads as bookkeeping
   already handled, so nobody checks it. Put the keyword in the **PR body** — a commit
   trailer also works, but on a squash merge the subject is the part a routine controls
   least.

5. **Queue the merge.** `gh pr merge <n> --auto --squash --delete-branch`.
   `main` requires the `audit` check (`.github/workflows/integrity.yml`, which runs
   `make check`), so GitHub holds the merge until that check is green and then lands it.
   CI is the authority here, not the sandbox run. Prefer `--auto` over watching: the
   routine can exit instead of burning check-in cycles, and the wait is enforced
   server-side rather than by the agent's own judgment.

   Use `gh pr checks <n> --watch` only when the routine needs to *see* the result — for
   example to fix a red build in the same run.

6. **Reconcile with `main` if it moved.** Do not act on `mergeStateStatus` alone — a
   `main` that has moved flips it to `unknown` while GitHub lazily recomputes, which is
   not a conflict. Confirm with a trial merge:

   ```sh
   git merge-tree --write-tree origin/main origin/routine/<lane>-<date>
   ```

   On a real conflict: `git fetch origin main && git merge origin/main`, resolve,
   re-run `make fix && make check`, push. The queued auto-merge survives the push and
   re-waits on the new head.

7. **Confirm it landed** before ending the run — `gh pr view <n> --json state,mergedAt`.
   A queued auto-merge that never fires is a stuck lane, and step 2 of tomorrow's run
   will trip over it.

Protection on `main` is `enforce_admins: false`, so an admin token can still merge past
a red `audit`. That is deliberate — it keeps direct-to-main commits working for routines
that don't branch, and keeps the repo owner unblocked. It also means the required check
is a guardrail plus the mechanism that makes `--auto` wait, not an unbypassable gate for
an agent running with owner credentials. The do-not-merge list below is still binding.

## Recommendation PRs: a tool we should use

A measured lead that earns `discovery-log — measured; promotion candidate` used to become
a `ready-for-human` `promote:` issue holding a four-item checklist. It is now a
**recommendation PR** that does the checklist: the daily discovery routine
(`routine-prompts/discovery.md`, phase B) writes the verdict, flips the COMPARISON cell,
adds the STACK and STACK-LEDGER rows for an ADOPT, swaps the eval's bulk marker for
`<!-- triaged: proposed -->`, runs `make fix && make check`, and opens the PR with the
`recommendation` label.

- **It is never merged by the routine.** No `gh pr merge`, no `--auto`. This lane is the
  deliberate exception to step 5: eliminate-only still holds for everything a routine
  *lands*, and a recommendation is not landed until a human merges it. The human merge is
  the approval, which is exactly what `<!-- triaged: human -->` records for a hand-written
  verdict. A bad ADOPT therefore cannot reach STACK unattended.
- **Scope.** Unlike a discovery pass, this lane may touch `STACK.md` and `STACK-LEDGER.md`,
  because a human reads the diff before it lands.
- **Detector Q.** `<!-- triaged: proposed -->` attributes the stamp and lifts the verdict
  ceiling for that one eval. It **replaces** the bulk marker; both on one eval is a
  `CONFLICT` finding.
- **At most three open at a time.** Owner attention is the scarce resource, so the routine
  stops opening more once three are waiting, and each run merges `main` into the open ones
  so they stay mergeable.
- **A closed-unmerged recommendation is a decision, not an orphan.** The next pass records
  `**SKIP** — declined by the owner in #<pr>` on the lead (an eliminate-only write), so the
  lead is resolved and the routine does not re-propose it.

## When a routine must NOT merge

Leave the PR open, comment on it with the reason, and notify. Do not merge if:

- **`make check` is red.** Any gate, no exceptions — see step 3 for why detector A no longer has one.
- **CI is red.** Check whether it reproduces on `main` first: if it does, say so once in
  the thread and wait for recovery — it is not this PR's fault. If it is the PR's, fix
  and push.
- **A conflict is not mechanically resolvable** — anything needing a judgment call about
  which side wins.
- **The diff reaches outside the lane's declared scope.** A discovery pass touches
  `CATALOG.md`, `COMPARISON.md`, `evaluations/`, `NEXT-EVALS.md`, `WATCHLIST.md`,
  `discovery/` and the derived `plugin/` mirrors. A change to `Makefile`, `audit-evals.py`,
  `STACK.md`, a detector, or CI is out of scope for an unattended pass and needs a human.
- **The pass wrote an `ADOPT`/`KEEP`/`CONDITIONAL` verdict.** Detector Q gates this
  mechanically; if it somehow passes, self-merge is still off. Auto-merge changes how a
  routine's work *lands*, not what it is allowed to *conclude*. The one place a routine
  writes such a verdict is a **recommendation PR**, and there self-merge is off by
  construction.

## Reverting

Every routine merge is one squashed, dated commit. `git revert <sha>` undoes a bad pass
cleanly — that reversibility is the premise the whole policy rests on. If a merged pass
turns out to be wrong, revert it and file an issue; do not hand-patch main.
