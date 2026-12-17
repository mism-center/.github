# Contributing to MISM

These rules apply to each repository that uses the shared CI workflows.
A repository can add its own rules in its own `CONTRIBUTING.md`.

## Branches

- Make a feature branch from `develop`.
- Open a PR into `develop`. Use a squash merge.
- A release is a PR from `develop` into `main`. Use a merge commit.

## PR titles

The PR title must be a Conventional Commit: `<type>[(scope)][!]: <description>`.
The `PR title` check stops a PR with a different format.

The title of the PR into `main` selects the version increase.

| PR title | Increase | Example |
| --- | --- | --- |
| `<type>!: ...`, or a title that contains `BREAKING CHANGE` | Major | `feat!: remove Python 3.10` |
| `feat: ...` | Minor | `feat: add a domain filter` |
| `fix: ...` or `perf: ...` | Patch | `fix: clear the build error` |
| `refactor`, `docs`, `test`, `ci`, `build`, `chore`, `style`, `revert` | No release | `docs: update the guide` |

A repository with no release starts from `0.0.0`. The first `feat!:` title gives `1.0.0`.

## Images

CI builds and scans the image on each PR. CI pushes the image only in these conditions.

| Event | Tag |
| --- | --- |
| Merge to `develop` | `develop-<sha7>` |
| PR with the `publish-image` label | `<branch>-<sha7>` |
| Release | `X.Y.Z` and `latest` |

- To get an image from a PR, add the `publish-image` label. Each new commit then pushes a new image.
- A chart or a deployment must use an exact tag. Do not use `latest`.

## Releases

When a PR is merged into `main`, the release workflow calculates the version,
pushes the image, and then makes the git tag `vX.Y.Z` and the GitHub Release.
The version is only in the git tag. CI commits nothing to the repository.

## Shared workflows

The workflows are in `.github/workflows/` of this repository. A repository calls them at `@v1`.

| Workflow | Function |
| --- | --- |
| `ci-python.yml` | Runs the install, lint and test commands of the caller |
| `image.yml` | Builds, scans and pushes one image |
| `pr-title.yml` | Examines the PR title |
| `release-version.yml` | Calculates the next version |
| `release-tag.yml` | Makes the git tag and the GitHub Release |

To change a shared workflow, call it from a branch of one repository first
(`@<branch>` in place of `@v1`). Move the `v1` tag only after that test.
