---
name: babysit-pr
description:
  Monitor a pull request through review and CI. Use when the user asks to
  monitor, watch, or babysit a PR.
---

# Babysit PR

## Waiting

Never write your own polling or `sleep` loop. Handle current checks and comments
first, then wait for the next PR event in the background:

```sh
gh event listen --resource <pr url> --timeout 30m --event \
  com.github.pull_request.check_suite.status.changed.v1,com.github.pull_request.review.submitted.v1,com.github.pull_request.comment.created.v1,com.github.pull_request.state.changed.v1,com.github.pull_request.merge_conflict.v1
```

It exits after one event, or with status 8 on timeout. It does not replay
earlier events, and events carry no details, so after every wake read the PR's
current state (`gh pr checks`, reviews, unresolved threads) and listen again.
Stop it before handing off, blocking, or asking the user a question.

If a wake needs no action, end your turn silently (never post "still waiting").
If watching fails on GitHub rate limits, check
`gh api rate_limit --jq .resources.graphql` and use REST endpoints
(`gh api repos/<owner>/<repo>/pulls/<n>` and `.../commits/<sha>/check-runs`)
when GraphQL is low.

## Reviews and CI

- Act on checks from the latest push and on every unresolved review thread,
  however old. Verify every finding against the current code before changing
  anything (a later push may already fix it), and separate real breaks from CI
  flakes.
- Reviewers, human or bot, usually know less about the plan and history than you
  do. Push back on asks that are out of scope, like work a later step already
  covers, and say why.
- For each real finding, ask what caused it before you fix it, and fix the cause
  everywhere it shows up in the PR. Patching only the line a reviewer pointed at
  means the next review finds the same problem one file over.
- Read `.macroscope/check-run-agents/*.md` if present before replying to
  Macroscope findings.
- CodeRabbit is advisory: fix real bugs it catches, but never wait for it or
  hold a merge on it.
- Dismiss false positives or low-value asks with a written reason and resolve
  the thread (`leaving-pr-comments`).
- Keep the PR small: prove each fix, keep a permanent test only if it clears the
  repo's testing bar, and prefer deleting or narrowing code. If review fixes
  start growing the PR meaningfully, stop immediately and check with the user.

## Base branch and merge

- Run `git fetch` and check the PR's base branch before calling the PR ready or
  merging; `gh event listen` does not report the base branch moving. Rebase if
  `BEHIND`, `DIRTY`, or if new base commits touch this PR's files.
- If another PR makes this one obsolete, stop the watcher, report it, and ask
  before closing unless closure was authorized.
- When reviews are addressed and required checks are green, mark a draft PR
  ready (`gh pr ready`), unless `full-send` or `full-stop` is driving the PR:
  their gate does that. Some CI jobs and review bots skip drafts, so keep
  watching after the flip until the checks and reviews it starts finish. Merge
  only if explicitly requested; otherwise stop the watcher and report that the
  PR is ready.
