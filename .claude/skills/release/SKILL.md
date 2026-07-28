---
name: release
description: Release a new version of a reusable workflow in this repo. Use when the user wants to cut a release, publish a new version, bump a workflow's version, or push an update that consumers pinning a major tag (e.g. @v1) should pick up.
allowed-tools: [Bash, Read]
---

# Release

Cut a new version of a reusable workflow in this repo by tagging an immutable
per-version tag, then updating the moving major-version alias tag that
consumers pin against (e.g. `uses: rcompton78/gh-actions/.github/workflows/open-code-review.yml@v1`).

This repo has no version manifest file to bump (no `plugin.json`/`package.json`
equivalent) — the only artifacts of a release are git tags.

## Step 1: Pre-flight checks

Verify the repo is in a clean, fully-pushed state:

```bash
git status --short
git log origin/main..HEAD --oneline
```

If there are **uncommitted changes**: stop and tell the user what's uncommitted,
then ask whether to commit those first or continue without them.

If there are **unpushed commits**: stop and tell the user which commits haven't
been pushed, then ask whether to push those first before releasing.

Only continue once the user confirms they're happy to proceed. This repo's
default branch is `main`.

## Step 2: Find the last release tag

```bash
git describe --tags --match 'v[0-9]*.[0-9]*.[0-9]*' --abbrev=0
```

The `--match` pattern restricts this to immutable per-version tags like
`v1.0.0` — it deliberately excludes the moving major-alias tags like `v1`.

If no matching tag exists yet, this is the first release — use all commits
on `main`.

## Step 3: Collect commits since that tag

```bash
git log <last-tag>..HEAD --pretty=format:"%s"
```

(Or `git log --pretty=format:"%s"` for the whole history if there's no prior tag.)

## Step 4: Determine the version bump

Parse the collected commit subjects/bodies using these rules, highest priority
first:

| Condition | Bump |
|-----------|------|
| Any commit with `feat!:` prefix, or `BREAKING CHANGE` in a commit body | **major** |
| Any `feat:` commit | **minor** |
| Everything else (`fix:`, `docs:`, `chore:`, `refactor:`, etc.) | **patch** |

Compute the new version `vX.Y.Z` from the last release tag and the bump.

Present the suggestion clearly, e.g.:
> "Since v1.0.0 there are 2 commits: 1 `feat:` and 1 `fix:`. I suggest a
> **minor** bump: `v1.0.0 → v1.1.0`. Proceed?"

Wait for confirmation. The user can accept, override the bump type, or specify
an exact version.

## Step 5: Tag the release

Create the immutable, exact-version tag. This tag is never reused or moved
once pushed:

```bash
git tag vX.Y.Z
```

## Step 6: Push it

```bash
git push origin vX.Y.Z
```

## Step 7: Update the moving major-alias tag

What happens here depends on whether this was a **major** bump.

**Minor or patch bump** (major version unchanged from the prior release):
force-move the existing major alias to the new commit so existing consumers
pinning `@v<major>` pick up the change automatically, with nothing to do on
their end:

```bash
git tag -f v<major> vX.Y.Z
git push -f origin v<major>
```

**Major bump** (e.g. `v1.x.x → v2.0.0`): do **not** move the old major alias —
leave `v1` exactly where it was. Existing consumers pinned to `@v1` must be
unaffected by a breaking change; that's the entire point of a semver major.
Instead, create a **new** major alias tag for the new major version:

```bash
git tag v<new-major> vX.Y.Z
git push origin v<new-major>
```

Then explicitly tell the user that any consuming repos (known: `rcompton78/compton-diy`)
will need a **manual, deliberate** update to their `uses: ...@v<new-major>`
reference when they're ready to adopt the breaking change — it will not
happen automatically, by design.

## Step 8: Verify

```bash
git fetch --tags
git rev-parse v<major>
git rev-parse vX.Y.Z
```

Confirm both resolve to the same commit SHA.

## Step 9: Report

Tell the user:
- The new immutable version tag that was created (`vX.Y.Z`).
- Which major alias was moved (minor/patch bump) or newly created (major bump).
- For a **major bump only**: a reminder of which known consuming repos
  (`rcompton78/compton-diy`) still need a manual update to adopt the new
  major version, since it will not happen automatically.
