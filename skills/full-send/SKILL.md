---
name: full-send
description: Trigger this if the user says 'full send'.
---

# Full Send

Complete the task end-to-end unattended, from current state to a merged PR. Only
assume this autonomy when the user explicitly says "full send".

## Permissions granted

- Merge the PR once the merge gate passes.
- Force-push this task's branch with `--force-with-lease` after a rebase.
- Run whatever direct proof or tests the change needs without asking first
  (including browser, simulator/device, app, or dev-server checks). This
  overrides ask-first test rules, not repo rules on _how_ to test or what
  permanent CI tests to keep.

## Steps

1. **Finish the change:** Create a branch if on the default branch. Make the
   smallest change that solves the goal.
2. **Prove it:** Verify every change directly (repro before/after, repo checks,
   or running the app for UI/runtime work). Delete temporary repro tests unless
   they clear the repo's testing bar.
3. **Open the PR:** Rebase onto the latest default branch and open a draft PR
   with a short problem/fix summary, a Verification note (`Tests kept: none` is
   fine), and your model/harness blurb. Attach screenshots when they help and
   you have a way to upload them.
4. **Review:** Run `council` on the PR and fix its real findings.
5. **Babysit to green:** Use `babysit-pr` to stay active through CI and review
   bots. Prove any fixes before pushing.
6. **Merge:** When the merge gate passes for every check and bot that runs on a
   draft, mark the PR ready (`gh pr ready`). Some CI jobs and review bots start
   only then: wait for them (`babysit-pr`) and check the full gate again. If
   they fail or bring real findings, convert back to draft
   (`gh pr ready --undo`), fix, and repeat this step. Then merge via the repo's
   normal method (never `--admin`). If a merge queue or auto-merge is used, wait
   until GitHub shows the PR as merged.
7. **Report:** Share the PR link, merge commit, proof, and decisions made.

## Merge gate

All true on the latest commit:

- Proof covers every change in the diff.
- The last `council` round passed: every reviewer returned `pass`, or only has
  findings you verified as nits or disputed with evidence. If behavior code
  changed after that round, run another.
- Required checks are green and review bots finished (each finding fixed or
  dismissed with a reason; ignore bot "needs human review" stamps if confident).
- No human review still requests changes.
- Branch is up to date with the default branch and mergeable (`BEHIND` or
  `DIRTY` means rebase and re-verify).

## Asking the user

If blocked (cannot prove the change, merge gate cannot pass, ambiguous goal,
obsolete PR, or out-of-scope action like prod/data deletion), stop watching the
PR and use the harness question tool with the PR link, blocker, and options
(recommendation first). Decide everything else yourself and list those calls in
the final report.
