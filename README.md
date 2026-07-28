# gh-actions

Reusable GitHub Actions workflows shared across rcompton78's repos.

This repo has no application code of its own — it's just a home for `workflow_call`
reusable workflows that other repos can pull in via `uses:`, so common CI logic
(like PR review gating) is defined and maintained in one place instead of being
copy-pasted into every repo.

## Workflows

### `open-code-review.yml` — Open Code Review (DeepSeek)

Gates a pull request using [alibaba/open-code-review](https://github.com/alibaba/open-code-review),
an AI code reviewer, wired to DeepSeek's API (`deepseek-chat` via `https://api.deepseek.com`).
It posts review comments on the PR and fails the check if any findings are reported.

This is a *reusable* workflow (`on: workflow_call`), not a workflow that runs directly —
a caller repo adds its own small wrapper workflow that triggers on `pull_request` and
calls this one.

#### Usage

In the consuming repo, add a wrapper workflow, e.g. `.github/workflows/code-review.yml`:

```yaml
on:
  pull_request:

jobs:
  review:
    if: github.event.pull_request.head.repo.full_name == github.repository
    uses: rcompton78/gh-actions/.github/workflows/open-code-review.yml@v1
    secrets: inherit
```

Notes:

- **The fork-PR skip condition must live in the caller's wrapper workflow, not in this
  reusable workflow.** The reusable workflow itself has no access to the calling repo's
  `github.repository` context in a way that lets it distinguish "PR from a fork of this repo"
  correctly — that check has to run in the caller, where `github.repository` resolves to the
  caller's own repo. Fork PRs never receive repo secrets on the `pull_request` event anyway,
  so without this guard the job would just fail for external contributors.
- The caller repo needs its own `DEEPSEEK_API_KEY` repository secret (or organization secret)
  for `secrets: inherit` to pass through.
- Pin to a tag (e.g. `@v1`) rather than a branch, so changes to this repo don't silently
  change behavior in consumers until they choose to bump the tag.
