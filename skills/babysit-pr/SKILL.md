---
name: babysit-pr
description:
  Monitor a pull request through review and CI. Use when the user asks to
  monitor, watch, or babysit a PR.
---

# Babysit PR

## Waiting

Never write your own polling or `sleep` loop. Use one watcher per PR: handle
current checks and comments first, then run this skill's `scripts/pr-wait` with
the PR URL:
`<skill dir>/scripts/pr-wait <pr url> [--until ready|green|any-change]` (exit 0
= the `--until` condition is met or the PR merged, 1 = needs action, 2 = bad
input). A bare PR number takes the repo from the current directory. Stop the
watcher before handing off, blocking, or asking the user a question.

If a wake needs no action, end your turn silently (never post "still waiting").
If watching fails on GitHub rate limits, check
`gh api rate_limit --jq .resources.graphql` and use REST endpoints
(`gh api repos/<owner>/<repo>/pulls/<n>` and `.../commits/<sha>/check-runs`)
when GraphQL is low.

## Reviews and CI

- Act only on checks and comments newer than the latest push. Verify every bot
  finding against the code before changing anything, and separate real breaks
  from CI flakes.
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

- Run `git fetch` and check `main` before calling the PR ready or merging.
  Rebase if `BEHIND`, `DIRTY`, or if new base commits touch this PR's files.
- If another PR makes this one obsolete, stop the watcher, report it, and ask
  before closing unless closure was authorized.
- Merge only if explicitly requested; otherwise stop the watcher and report that
  the PR is ready.
