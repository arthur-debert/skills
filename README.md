# skills

Personal agent skills in the [Agent Skills](https://agentskills.io) format.

```bash
npx skills add arthur-debert/skills
```

[![skills.sh](https://skills.sh/b/arthur-debert/skills)](https://skills.sh/arthur-debert/skills)

The catalog lives in [`skills/`](skills/). Each skill is a directory whose name
matches the `name` field in `SKILL.md`.

## Skills

| Skill                                                                    | What it does                                                                                                             |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ |
| [`babysit-pr`](skills/babysit-pr/SKILL.md)                               | Watch a PR through CI and review bots, and fix the real findings.                                                        |
| [`catch-up`](skills/catch-up/SKILL.md)                                   | Get back into an old thread: drop obsolete work, or modernize it and summarize where it stands.                          |
| [`council`](skills/council/SKILL.md)                                     | Review a change with Claude, Codex, and Gemini through roborev, and loop until all pass.                                 |
| [`dejargon`](skills/dejargon/SKILL.md)                                   | Replace vague mechanical-metaphor jargon with the concrete actor, mechanism, and consequence.                            |
| [`file-pr`](skills/file-pr/SKILL.md)                                     | File a short PR that leads with the problem, not an inventory of changes.                                                |
| [`full-send`](skills/full-send/SKILL.md)                                 | Take a change to a merged PR with nobody watching: prove, review, file, babysit, merge.                                  |
| [`full-stop`](skills/full-stop/SKILL.md)                                 | Same as `full-send`, but stop when the PR is ready for a human to merge.                                                 |
| [`interface-first`](skills/interface-first/SKILL.md)                     | Decide whether a feature's interface should land as its own workstream, and how to build one when it does.               |
| [`leaving-pr-comments`](skills/leaving-pr-comments/SKILL.md)             | Format comments that an agent posts on the user's behalf.                                                                |
| [`loc-refactor`](skills/loc-refactor/SKILL.md)                           | Split oversized source and test files into cohesive modules without changing behavior.                                   |
| [`modernize`](skills/modernize/SKILL.md)                                 | Rebase an old PR and decide whether it should still exist.                                                               |
| [`slop-clean`](skills/slop-clean/SKILL.md)                               | Remove session sediment from persisted comments, docs, scripts, and config without changing executable behavior.         |
| [`sol-loop`](skills/sol-loop/SKILL.md)                                   | Review a change with Codex (GPT Sol) through roborev in a loop until it passes.                                          |
| [`takeover`](skills/takeover/SKILL.md)                                   | Finish someone else's PR, branch, or agent thread, and keep their credit.                                                |
| [`technical-drawing`](skills/technical-drawing/SKILL.md)                 | Model a part in FreeCAD and produce an ISO manufacturing drawing (views, section, dimensions, title block) plus renders. |
| [`testing-gravity-inversion`](skills/testing-gravity-inversion/SKILL.md) | Keep domain coverage at its owning layer and preserve the reasoning behind test placement.                               |
| [`writing`](skills/writing/SKILL.md)                                     | Write descriptions, not meta-analysis: actors, constraints, and consequences instead of verdicts about a design.         |

`babysit-pr`, `catch-up`, `council`, `file-pr`, `full-send`, `full-stop`,
`leaving-pr-comments`, `modernize`, `sol-loop`, and `takeover` are adapted from
Theo Browne's [tstack](https://github.com/t3dotgg/tstack) under the MIT license
in [`LICENSE-tstack`](LICENSE-tstack). Some call others:

- `full-send` and `full-stop` use `council` and `babysit-pr`.
- `file-pr` uses `babysit-pr`.
- `takeover` uses `modernize`, `file-pr`, and `babysit-pr`.
- `babysit-pr`, `catch-up`, `council`, `file-pr`, `modernize`, and `takeover`
  use `leaving-pr-comments`.

They need an authenticated [GitHub CLI](https://cli.github.com) with
`gh event listen`. `council` and `sol-loop` run their reviews through
[roborev](https://roborev.io) with the Claude Code, Codex, and Antigravity
(`agy`) CLIs logged in. On an open PR, `council` posts findings with
[`bin/roborev-pr-review`](bin/README.md), which needs `python3`.

## Install

User-level (available in every project):

```bash
npx skills add arthur-debert/skills -g
```

Project-level (committed with the repo):

```bash
npx skills add arthur-debert/skills
```

Install one skill:

```bash
npx skills add arthur-debert/skills --skill dejargon
```

The CLI discovers every `SKILL.md` under `skills/`. A typical global install
puts the canonical copy in `~/.agents/skills/` and symlinks it into
`~/.claude/skills/`.

## Checks

lefthook runs on every commit:

1. A docs warner reports word deltas and slop tells on staged markdown (warn
   only).
2. Prettier `--check` on tracked markdown, JSON, and YAML.
3. markdownlint on tracked markdown.

Both format and lint run against the whole tree so an unstaged edit cannot hide
from the check.

```bash
prettier --write '**/*.{md,json,yml,yaml}'
markdownlint '**/*.md'
```

Requires [lefthook](https://github.com/evilmartians/lefthook), Prettier, and
markdownlint on `PATH`. After clone: `lefthook install`.

## License

MIT
