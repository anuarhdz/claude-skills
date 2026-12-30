# Publish pull request artifacts

Artifacts are managed with the `gh-pr-artifact` extension for GitHub CLI. It is in preview: `gh pr-artifact <command> --help` is authoritative. These are not GitHub Actions artifacts.

## Before publishing

1. The PR must exist. Open it first, then publish. If the user only asked for the text of a PR body, do not publish anything.
2. Check that the extension is installed with `gh pr-artifact --help`. If it is missing, ask before installing it:

   ```bash
   gh extension install github/gh-pr-artifact
   ```

3. List what is already there. Publishing under a name you already used replaces that artifact's content.

   ```bash
   gh pr-artifact list 123 --repo OWNER/REPO --commit all
   ```

4. Check the report and every image or video for secrets, tokens, customer data and internal URLs. Publishing has no dry run, and uploaded attachments cannot be removed through the extension.

Only report what you ran or observed. State the command or steps that produced each result.

## Publish

Markdown report with screenshots. Reference each file in the report with a relative path and alt text, and pass each one with its own `--attach`:

```bash
gh pr-artifact publish 123 --repo OWNER/REPO \
  --name ui-walkthrough --body-file ./report.md \
  --attach ./screenshots/before.png \
  --attach ./screenshots/after.png
```

HTML report, such as coverage. HTML artifacts do not accept attachments, so the file must be self-contained:

```bash
gh pr-artifact publish 123 --repo OWNER/REPO ./coverage.html
```

- Use a stable, descriptive name, such as `test-report`, so a later run updates it instead of adding another. An artifact's type cannot change under the same name.
- The artifact is associated with the PR's current head commit. If the evidence comes from another commit, pass its full ID with `--commit`.
- Write report files outside the repository, or remove them afterwards. Do not commit them.
- Limits: 50 attachments per command, images up to 10 MiB, videos up to 100 MiB. Uploading attachments requires write access to the repository.

## Verify

A full success exits with zero and prints `created` or `updated`, with an empty reason. A non-zero exit with one of those statuses means the report was saved but an attachment failed. Do not retry blindly: inspect the result first, because a retry uploads the files again.

Get the URL and link it from the **Evidence** section of the PR body:

```bash
gh pr-artifact list 123 --repo OWNER/REPO --json name,number,url
```

After pushing commits that change the result, publish the report again under the same name.

## One or two images

They don't need an artifact. Reference them in the body and upload them with the PR:

```bash
gh pr create --title "TITLE" --body-file ./body.md --attach ./before.png --attach ./after.png
```

## Documentation

- [Adding artifacts to a pull request](https://docs.github.com/en/pull-requests/how-tos/review-pull-requests/adding-artifacts-to-a-pull-request)
- [Pull request artifacts reference](https://docs.github.com/en/pull-requests/reference/pull-request-artifacts)
