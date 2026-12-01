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

## `node.yml`

Installs a Node project's packages from its lockfile without running their
install scripts, and fails on high-severity advisories. Then it runs `script`
**without network access**. Both run in containers, with an image pinned by
digest.

```yaml
jobs:
  node:
    uses: BooperNet/ci/.github/workflows/node.yml@<full commit SHA>
    with:
      image: docker.io/library/node:26-alpine@sha256:<digest>
      directory: .
      script: npm run typecheck && npm test && npm run build
```

It has no `result` job. Repositories with several jobs need one final job of
their own, named `result`, as their only required check. It must use
`if: always()`, need **every** other job, and fail unless all of them succeeded:

```yaml
  result:
    if: always()
    needs: [node, container]
    runs-on: ubuntu-24.04
    permissions: {}
    steps:
      - env:
          RESULTS: ${{ toJSON(needs.*.result) }}
        run: jq -e 'length > 0 and all(.[]; . == "success")' <<<"$RESULTS"
```

## Rules for changes

- **Code from a pull request only runs in containers.** On the runner, it could
  change what later steps do and make a failing check pass. Build steps run in
  containers too. The exception is Swift on macOS runners, which can't use
  containers. Keep it in its own job: a pull request could fake that job's
  result, but not the others'.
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
