# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

`rcompton78/gh-actions` has no application code. It exists solely to host
`workflow_call` reusable GitHub Actions workflows (currently just
`.github/workflows/open-code-review.yml`) that other repos in the
`rcompton78` org pull in via `uses: rcompton78/gh-actions/.github/workflows/<file>.yml@<tag>`.

There is no build, lint, or test suite — the only way to "test" a change is
to bump a tag and watch it run in a consuming repo's CI.

## Versioning model (important — read before touching a workflow file)

Consumers pin to a moving major-alias tag (e.g. `@v1`), never to `main` or a
branch. Releases are git tags only — there is no `plugin.json`/`package.json`
version manifest to bump.

- Immutable per-version tags: `v1.0.0`, `v1.1.0`, `v2.0.0`, ... — created once, never moved.
- Moving major-alias tags: `v1`, `v2`, ... — force-moved on minor/patch releases so
  existing consumers auto-pick-up the change; a new alias is created (old one left alone)
  on a major/breaking release, so `@v1` consumers are never silently broken.

**Any change to a workflow file's inputs, outputs, secrets, or behavior needs a release
(new tag) to actually reach consumers** — editing the file on `main` alone does nothing
for anyone pinned to `@v1`/`@v2`. Use the `release` skill (`.claude/skills/release/`) to
cut releases; it walks conventional-commit-based version bump detection (`feat!:`/`BREAKING
CHANGE` → major, `feat:` → minor, else patch) and the two-tag (exact + alias) push sequence.

Known consuming repo: `rcompton78/compton-diy`.

## Design constraints specific to this repo

- **Fork-PR secret/skip guarding must live in the *caller's* wrapper workflow, not here.**
  A reusable `workflow_call` workflow doesn't get the calling repo's `github.repository`
  context in a way that lets it distinguish "PR is from a fork of the caller," so that
  `if:` guard has to be written once per consumer, in their own wrapper workflow (see the
  example in README.md).
- Pin third-party actions (e.g. `alibaba/open-code-review`) to a full commit SHA with a
  version comment, not a tag, inside this repo's own workflow files.
- The `open-code-review.yml` workflow implements reply-driven per-finding suppression
  (`/ocr-accept`, `/ocr-defer TICKET-ID`) on top of the upstream `alibaba/open-code-review`
  action, since that action has no native way to let a human silence a specific finding
  for just one PR. It correlates a finding to its posted PR review-comment thread by
  hashing `path + content` (not line numbers, which drift across pushes) and matching that
  content as a substring of the comment body — nothing is persisted outside the PR's own
  comment thread, so a new PR always starts with a clean slate. Only replies from
  `OWNER`/`MEMBER`/`COLLABORATOR` authors count, and the *last* matching reply in a thread
  wins (so a correction can override an earlier suppression command).
