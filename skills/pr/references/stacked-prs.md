# Create stacked pull requests

Stacks are managed with the `gh-stack` extension for GitHub CLI. `gh stack <command> --help` is authoritative. If GitHub's own `gh-stack` skill is installed, follow it for the commands and use this file for how the PRs are written.

## Requirements

- Check that the extension is installed with `gh stack --help`. If it is missing, ask before installing it:

  ```bash
  gh extension install github/gh-stack
  ```

- Every branch must live in the same repository. Stacks across forks are not supported.
- If the repository has several remotes, pass `--remote NAME` to `submit`, `push`, `sync` and `rebase`.

## Plan the layers

- Put foundations at the bottom. Code can only depend on its own layer or a lower one.
- Give each layer one concern that fits in one sentence. If it doesn't fit, it is probably two layers.
- Each layer must build and pass its checks without the layers above it.
- Keep unrelated work out of the stack.
- Follow the repository's branch naming. Without a convention, use `<topic>/<concern>`, such as `billing/schema` and `billing/api`.

## Build and submit

Always pass branch names and the flags shown here. Without them, several commands open an interactive screen and block.

```bash
gh stack init billing/schema
# implement and commit the first layer
gh stack add billing/api
# implement and commit the next layer
gh stack view --json
```

`init` also adopts existing branches, listed from bottom to top.

When the user has asked to open the PRs:

```bash
gh stack submit --auto
```

This pushes every branch and opens draft PRs with generated titles and bodies. Replace both on each PR, using this skill's template:

```bash
gh pr edit 41 --title "TITLE" --body-file ./body-schema.md
```

Leave the PRs as drafts until every layer passes its checks. Then mark them ready with `gh stack submit --auto --open`, if the user wants reviews.

## Change a layer

Commit each fix in the layer that owns it, then carry it upward:

```bash
gh stack checkout billing/schema
# fix and commit
gh stack rebase --upstack
gh stack push
```

On a conflict, resolve the files, run `git add` on them, then `gh stack rebase --continue`. To restore every branch instead, run `gh stack rebase --abort`.

`push` force-pushes with a lease. If someone else has pushed to the branches, run `gh stack sync` first. If it prints `Sync aborted`, the local and remote stacks have diverged: stop and tell the user, even though the command exits with zero.

## Merge

Merge only when the user asks. PRs merge from the bottom up, and merging one also merges every unmerged PR below it, so name all the affected PRs before running it. `gh pr merge` does not merge a stack.

```bash
gh stack merge 42 --yes
```

## Documentation

- [Stack code changes in pull requests](https://docs.github.com/en/pull-requests/tutorials/stack-code-changes-in-pull-requests)
- [Stacked pull requests CLI commands](https://docs.github.com/en/pull-requests/reference/stacked-prs-cli-commands)
