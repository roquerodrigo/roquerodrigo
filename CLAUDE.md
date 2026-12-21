# CLAUDE.md

This is the GitHub profile repository: `README.md` is rendered on the `roquerodrigo` profile page. There is no code, build or test step.

## README

- The integration table, SDK list and tooling list link to sibling repositories by name. When a repository is added, renamed or archived, update its link here; nothing checks these links.

## Commits and CI

- Every commit subject on a pull request must be a Conventional Commit, not only the PR title: `.github/workflows/commit-lint.yml` calls `roquerodrigo/workflows`' reusable `commit-lint.yml`, which checks each commit (accepted types are defined there).
- `auto-assign.yml` triggers on `workflow_run` of the workflow named `Commit lint`. Renaming that workflow's `name:` silently breaks auto-assignment for fork pull requests.
- Both workflows use the reusable workflows at `@main`, so behavior can change without a commit in this repository.
