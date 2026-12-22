# roborev-pr-review

Posts [roborev](https://roborev.io) findings on a GitHub pull request as review
threads, each reviewer under its own GitHub App. The `roborev` pack in the
dotfiles repo puts this directory on `PATH`.

From a local checkout of the repository, give the calling agent one command.
Replace the URL with the PR to review. Codex can request Claude and Claude can
request Codex. `--agent agy` selects Antigravity.

```sh
roborev-pr-review https://github.com/OWNER/REPO/pull/123 --agent claude
roborev-pr-review https://github.com/OWNER/REPO/pull/123 --agent codex
```

Any other option goes to `roborev review` unchanged, so the wrapper needs no
flag of its own for each roborev setting:

```sh
roborev-pr-review https://github.com/OWNER/REPO/pull/123 --agent agy --reasoning max
roborev-pr-review https://github.com/OWNER/REPO/pull/123 --agent codex --type security
```

Without options, Claude and Codex review through the `claude_peer` and
`codex_peer` panels in `~/.roborev/config.toml`. roborev applies a panel's
configured model and reasoning and ignores `--model` and `--reasoning`, so
either flag (or `--fast`) runs that agent with `--panel none` instead. The
wrapper refuses `--branch`, `--base`, `--dirty`, `--since`, `--sha`, `--wait`
and `--local`: it sets the reviewed range itself, and publishing checks that the
review covers exactly the PR diff. It also refuses `--quiet`, because it reads
the job ID from roborev's output.

Add `--repo /path/to/checkout` when calling from elsewhere. The command uses
`gh` to read the PR, fetches missing commits, and queues the diff between its
merge base and head. It prints the job ID before waiting. To preview the GitHub
payload or recover after an interruption, use the same PR and job ID.

```sh
roborev-pr-review https://github.com/OWNER/REPO/pull/123 --job 42 --dry-run
roborev-pr-review https://github.com/OWNER/REPO/pull/123 --job 42
```

The publisher reads each panel member's structured review. Each finding on a
visible diff line gets its own review thread. A finding elsewhere in a changed
file gets a file thread. Findings without a changed file appear in that App's
review body. A review with no findings submits a comment-only review. A retry
checks which reviews and file comments the same bot already posted. If the PR
diff changed, request a fresh review.

RoboRev retains the findings locally even when GitHub or Doppler is unavailable.
Once the publisher has checked the diff, it saves the exact outgoing payload in
`~/.roborev/pr-reviews/OWNER/REPO/PR/REVIEW-UUID/review.json` and prints the
path. With `ROBOREV_DATA_DIR` set, the file is under that directory. The native
`roborev review` command still queues local reviews. Use `roborev-pr-review` for
jobs whose findings should go to GitHub.

## Reviewer identities

The publisher reads the selected App's ID and signing key from Doppler project
`github`, config `prd`, when publishing. It requests a short-lived installation
token scoped to the target repository and revokes it afterward. Preview uses a
read-only token. Each App needs an installation on the target repository with
**Pull requests → Read and write**.

| RoboRev reviewer                             | GitHub App          | Doppler key prefix   |
| -------------------------------------------- | ------------------- | -------------------- |
| Claude Code                                  | `adr-claude-review` | `CLAUDE_REVIEW_APP_` |
| Codex                                        | `adr-codex-review`  | `CODEX_REVIEW_APP_`  |
| Antigravity (`gemini` adapter running `agy`) | `adr-agy-review`    | `AGY_REVIEW_APP_`    |

The Mac needs authenticated `gh` and `doppler` CLIs, Python 3.9 or later, and
OpenSSL. The dotfiles `roborev` pack configures RoboRev's Gemini adapter to run
`agy`.
