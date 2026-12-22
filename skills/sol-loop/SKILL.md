---
name: sol-loop
description: Use when the user says "sol loop".
---

# sol-loop

Have a second model review your code in a loop before (or after) opening a PR.

Make the smallest possible changes to satisfy the reviewer. Push back on scope
creep. If the PR size starts to grow meaningfully from review changes, stop
immediately.

## Reviewer

Use roborev with Codex, which runs OpenAI's GPT Sol, unless the user names
another agent or model (`--agent`, `--model`). One review at a time.

Commit your work locally first, then queue the review:

```sh
roborev review --repo <abs path> --branch --base <base sha> --agent codex --panel none --reasoning high
```

For uncommitted work only, use `--dirty` instead of `--branch --base`. Note the
job ID from `Enqueued job N`, wait with `roborev job wait --job N`, and read the
findings with `roborev job show --job N`.

## Budget

- Up to 3 rounds (up to 5 for security, auth, permissions, data loss, or
  concurrency, or if the user asks).
- Stop early if a round only has nits, or if your edits are only docs, comments,
  formatting, or deleting redundant tests.

## 1. Scope

Check `git status --short` and keep unrelated changes out of scope (stop and ask
if they overlap). Find the base commit
(`git merge-base HEAD origin/<base-branch>` after `git fetch origin`). Run the
relevant checks before queuing the review.

## 2. Handle findings

The reviewer knows much less than you do. It hasn't seen the plan, the history,
or what the user asked for. If you're doing step A of a plan and it asks for
what steps B and C will bring, say so and decline. Push back on anything out of
scope whenever you know better: that call is yours, not the reviewer's.

When a finding is real, don't just patch the line it points at. Ask what caused
it. A path that breaks on Windows usually means paths aren't handled in an
OS-independent way anywhere in the code you changed. Fix the cause everywhere it
shows up in your change, or the next round finds the same bug one line further
down.

Verify each finding and its severity against the code:

- `critical`: the change does not do what it is meant to do.
- `high`: a real bug that callers will hit.
- `medium` and `low`: nits, unless you confirm a real bug callers will hit.

Rare edge cases, other paths, style, or bare "add a test" asks are nits however
they are labeled, unless you confirm data loss, a security hole, or corruption.
Only take a test request if you can name the realistic regression and why
existing checks miss it.

- **Agree:** Make the smallest fix (prefer deleting or narrowing code over
  adding helpers, caches, or options) and prove it works. Keep a permanent test
  only if it clears the repo's testing bar.
- **Disagree:** Record the evidence (`file:line`, test, or output) with
  `roborev job comment --job N "<evidence>"`.
- **Nit or out of scope:** Decline in one line and note it as a follow-up.

Re-run checks and `git diff --shortstat <base>`. If the PR grew meaningfully
from review changes, stop immediately and check with the user before doing more.

## 3. Follow-up rounds

Run another round only if a `critical` or `high` finding is still open, or if
behavior code changed after the last review.

Commit the fixes, close the last job with `roborev job close N`, and queue a
fresh review of the branch. The reviewer starts fresh each round and does not
remember earlier findings. Treat a finding you already disputed with evidence as
settled unless the new review brings new evidence.

## 4. Finish

- **Approved:** The latest verdict is `pass`, or every remaining finding is one
  you verified as a nit or disputed with evidence. An empty verdict is not a
  pass.
- **Stuck or out of rounds:** Summarize both sides in 2-3 lines each and let the
  user decide. Hitting the round limit is not approval.

Do not push during the loop. Push after approval only if asked. When pushing to
a PR, add above the model blurb:

`Reviewed with sol-loop: <N> rounds with <model display name>. Verdict: approved.`

Summarize: rounds, model used, diff size before/after, what changed, declined
findings, and whether you pushed.
