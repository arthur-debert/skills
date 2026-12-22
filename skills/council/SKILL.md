---
name: council
description: Trigger this if the user says 'council'.
---

# Council

Before auditing, address outstanding PR comments, fix known issues, and run
checks (skip fixes to code being replaced).

Run three roborev reviews in parallel, one per provider, at high reasoning
effort: Claude, Codex (GPT Sol), and Antigravity (Gemini), or whichever agents
the user names.

- **PR open:** Run `roborev-pr-review <pr url> --agent claude`, `--agent codex`,
  and `--agent agy --reasoning high`, in the background. Claude and Codex
  already review at high effort. Each posts its findings as review threads from
  its own GitHub App and prints its job ID. Other options, such as
  `--reasoning max` or `--type security`, go straight to `roborev review`.
- **No PR:** Run
  `roborev review --repo <abs path> --branch --base <base sha> --agent <claude-code|codex|gemini> --panel none --reasoning high`
  once per agent, note each job ID from `Enqueued job N`, and wait for each with
  `roborev job wait --job N`.

Read each result with `roborev job show --job N`.

## Running rounds

- Verify each reviewer's findings against the code as results arrive, but do not
  edit files until all reviewers finish the round.
- The reviewers know much less than you do: not the plan, not the history, not
  what the user asked for. When one asks for something out of scope, like work
  the next step of the plan already covers, say so and decline. That call is
  yours.
- For each real finding, ask what caused it before you fix it. One line that
  breaks on Windows usually means paths are handled the wrong way all through
  the code you changed. Fix the cause everywhere it shows up, so the next round
  doesn't find the same bug somewhere else.
- Treat asks for permanent tests on narrow fixes or UI polish as nits when proof
  is provided. Flag low-value or redundant tests yourself.
- Fix real bugs and run fresh rounds until every reviewer returns `pass`, or
  only has findings you verified as nits or disputed with evidence. Commit the
  fixes before each round, and push them when a PR is open: reviewers only see
  committed code, and `roborev-pr-review` reviews the PR's head on GitHub. Reply
  to each PR thread you decline (`leaving-pr-comments`).
- Fight scope creep: never add tests or helpers just to chase nits. If the PR
  size starts to grow meaningfully from review changes, stop immediately and
  check with the user.

## Reporting

Report all results in the thread. If a PR is open, edit the PR description (do
not post a comment) to place this table before the final attribution line:

```markdown
## Council review

Rounds: 2

| Reviewer    | Round 1                 | Round 2 |
| ----------- | ----------------------- | ------- |
| Claude Opus | fail (1 high, 2 medium) | pass    |
| GPT Sol     | fail (1 critical)       | pass    |
| Gemini Pro  | pass (1 low)            | pass    |
```

Write `no verdict` if a review returns none; never invent one.
