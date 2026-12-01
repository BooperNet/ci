# BooperNet CI

Shared GitHub Actions workflows for BooperNet's repositories. The checks are
kept here so that a pull request in an app repository can't change them.

**Agents must never have write access to this repository.** Don't install their
GitHub App here. The repository is public because secrecy isn't what protects
it, so never put secrets in it.

## `container.yml`

Builds `Containerfile`, requires a numeric non-root user, runs the tests in the
built image, and checks that the container starts and answers. Containers run
read-only, with no capabilities. Tests have no network access.

```yaml
name: CI
on:
  pull_request:
  push:
    branches: [main]
permissions:
  contents: read
jobs:
  ci:
    uses: BooperNet/ci/.github/workflows/container.yml@<full commit SHA>
    with:
      port: 8000
      health-path: /
      test-command: python3 -m unittest
```

Name the job `ci`, and require only the check **`ci / result`**, with GitHub
Actions as its source. Pin the workflow to a full commit SHA. A change here only
reaches an app repository once its SHA is updated there.

## Rules for changes

- **Code from a pull request only runs in containers.** On the runner, it could
  change what later steps do and make a failing check pass. Build steps run in
  containers too.
- **No secrets, and a read-only token.** Don't use `pull_request_target`,
  self-hosted runners or shared caches.
- **Check out the PR's exact commit.** The app repository's ruleset must require
  branches to be up to date. Together, these mean that what was tested is what
  gets merged.
- **`result` must need every other job.** GitHub counts a skipped job as passing.
- **Pass inputs through `env`,** never straight into a script.
- **Pin actions to a full commit SHA.**

Passing checks don't prove that code is safe. Pull requests can change the tests
themselves, so `main` is never trusted just because it passed.
