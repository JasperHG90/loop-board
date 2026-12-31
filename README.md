# loop-board

A reusable GitHub workflow that shows a repository's `loopctl` tickets on a
GitHub Projects board, with one issue per ticket. It builds the board too: the
project, its fields and its two views.

The copy goes one way. The workflow only reads the `loop-state` branch, and it
overwrites edits made to its issues and cards.

## Set up a repository

You need the [GitHub CLI](https://cli.github.com), signed in with write access
to the repository, and a `loop-state` branch on GitHub. `loopctl state push`
pushes that branch. If the tickets are still on the main branch, run
`loopctl state move-off-main` first.

1. Create a [classic personal access token](https://github.com/settings/tokens/new)
   with the account that should own the board. Tick `project`. For a public
   repository, tick nothing else.

   A private repository also needs `repo`, or GitHub refuses to put its issues
   on the board. That scope can read and write every repository the account
   can reach, so use a separate token there.

2. Store it in the repository, and paste it when asked:

   ```bash
   gh secret set LOOP_BOARD_TOKEN --repo OWNER/NAME
   ```

3. Add `.github/workflows/loop-board-sync.yaml` to the default branch:

   ```yaml
   name: loop-board-sync

   on:
     schedule:
       - cron: "17 * * * *"
     workflow_dispatch:

   jobs:
     sync:
       permissions:
         contents: read
         issues: write
       uses: JasperHG90/loop-board/.github/workflows/sync.yaml@v1
       secrets:
         LOOP_BOARD_TOKEN: ${{ secrets.LOOP_BOARD_TOKEN }}
   ```

   Never add a `pull_request` trigger: code nobody has reviewed could then run
   beside the token.

4. Start the first run:

   ```bash
   gh workflow run loop-board-sync.yaml --repo OWNER/NAME
   ```

The log ends with a line such as `65 of 171 tickets in sync`. A run opens at
most 50 issues for closed tickets, and the next runs open the rest. The issues
notify everyone who watches the repository.

The board shows what `loopctl state push` last pushed. When the token expires,
the runs fail until you do steps 1 and 2 again.

To rebuild a board that was closed or deleted, do step 4 again.

## Input and secret

| Name | Kind | Required | Meaning |
| --- | --- | --- | --- |
| `project` | input | no | The project's title. Default: the repository's name, then ` loop` |
| `LOOP_BOARD_TOKEN` | secret | yes | The token from step 1. GitHub does not let `GITHUB_TOKEN` reach a project |

The workflow finds the project by its title. If you rename the project, the next
run builds a second one. Two repositories with the same title share a board.

## What it writes

| Ticket | GitHub |
| --- | --- |
| Open | One open issue with the slug as title, and a card |
| Done or dropped | One closed issue, and a card |
| `depends_on` | A "blocked by" link, while both tickets are open |
| Stage, epic, priority | The fields Stage, Epic and Priority |

The workflow adds two views. Kanban has a column per stage. Roadmap has the columns
Now (an open ticket past `stub`), Next (a stub with no open blocker) and Later (a
stub with an open blocker).

An issue holds the plan's one-sentence description, how the ticket ended, and a
list of its files, reviews, spikes and judgements. On a public repository that
text is public.

The workflow changes only issues that `github-actions[bot]` opened and that
carry its marker on the first line. It leaves other issues, other cards, other
views and archived cards alone.

## Develop

```bash
uv run ruff check .
uv run mypy .
uv run pytest
```

The tests use a fake GitHub and need no token.
