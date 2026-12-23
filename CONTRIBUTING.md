# Contributing to Solidora

Thanks for your interest in contributing. This guide applies to every repository of the
[solidora](https://github.com/solidora) organization. What is specific to one repository, its
setup, commands and local checks, is in that repository's `DEVELOPMENT.md`.

## Reporting Bugs and Requesting Features

**Found a security vulnerability?** Don't open a public issue - see
[SECURITY.md](./SECURITY.md) for private reporting instead.

For anything else, check the repository's open issues first to avoid filing a duplicate, then
open a new issue there:

- **Bug report:** the form asks for the affected package(s) and version, a minimal
  reproduction, expected vs. actual behavior, and your runtime. The more of that you can fill
  in, the faster it's actionable.
- **Feature request:** describe the problem you're trying to solve rather than just the API you
  have in mind. It's easier to evaluate and may already be solvable another way.
- **Something else, or neither form fits:** open a blank issue.

## Making Changes

1. Fork the repository and create a branch from `main`.
2. Name the branch `<type>/<description>`, where `<type>` is one of `bugfix`, `chore`, `ci`,
   `docs`, `feat`, `feature`, `fix`, `hotfix`, `perf`, `release`, `refactor` or `test` (see
   [conventionalbranch.org](https://conventionalbranch.org)). `ai` and `dependabot` are
   accepted too, but they belong to the automated contributors. CI enforces this.
3. Write or update tests for your changes. Every bug fix needs a regression test.
4. Run the repository's full local gate before pushing (see its `DEVELOPMENT.md`).
5. Commit using [Conventional Commits](https://www.conventionalcommits.org/) (e.g.
   `feat(core): ...`, `fix(adapter-luxon): ...`), with a header of at most 100 characters.
   CI enforces this with commitlint, and the commit history drives automated versioning and the
   changelog (see [Releasing](#releasing)).
6. Open a pull request against `main`.

## Pull Request Guidelines

- Keep PRs focused. One change per PR.
- Write a clear title and description explaining what and why.
- The PR title is linted as a Conventional Commit too, since a squash-merge uses it as the final
  commit message on `main`. GitHub appends ` (#<number>)` to it, and the result must still fit
  in 100 characters.
- Ensure CI passes. The checks run on every push and on the pull request itself.

## Releasing

Releases are automated by [release-please](https://github.com/googleapis/release-please),
driven entirely by the Conventional Commit messages on `main`: there is no manual version bump
or changelog edit.

1. Every commit merged to `main` updates an open release PR with the next version of each
   package it touches and its changelog entry. Packages are versioned and released
   independently. When a release takes a package outside the peer dependency range of another
   package of the same repository, that range moves to the new version and the dependent gets a
   patch release in the same PR.
2. Merging a release PR dry-runs every released package's publish, then publishes them from
   CI, the packages others depend on first. Publishing authenticates through GitHub OIDC, so no
   registry token is stored in any repository, and npm versions carry a provenance
   attestation.
3. A maintainer approves each staged npm version (2FA required) before it becomes installable.
4. If a TypeScript repository has a `playground/` folder, check it once the new version is on
   npm. When the range in `playground/package.json` doesn't accept the new version (a minor
   release before 1.0, a major one after), update the range, adapt the scripts to the new API
   and run them.

`hotfix/*` branches follow the same pipeline, for releasing a fix independently of whatever is
queued on `main`.
