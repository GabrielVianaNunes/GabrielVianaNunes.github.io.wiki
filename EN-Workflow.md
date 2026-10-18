[[Home|Português]] · **English** · [[DE-Home|Deutsch]] · [[ES-Home|Español]]

# Workflow (git flow)

## Branches

| Branch | Role |
|---|---|
| `main` | Production. This is the branch published on GitHub Pages. |
| `develop` | Integration. Receives the features. |
| `feature/*` | One change per branch, created from `develop`. |
| `release/*` | Preparation of a version, when needed. |
| `hotfix/*` | Urgent fix, created from `main`. |

Temporary branches are **deleted after the merge** (local and remote). Only `main` and `develop` are permanent.

## Branch protection

`main` and `develop` require a Pull Request and have: 0 required approvals (the repo has a single maintainer),
conversations resolved before merge, **no force push** and **no deletion**. The option to also apply to
administrators is turned off, to allow an emergency hotfix.

## Lifecycle of a change

1. `git switch -c feature/<tema> origin/develop`
2. Commits in Portuguese, small and with a clear message.
3. PR from `feature/<tema>` to `develop`; after the merge, delete the branch.
4. When `develop` is ready, release PR `develop` to `main`. Merging into `main` publishes the site.
5. PR `main` to `develop` with a **merge commit** (not squash), so the two become identical again.

## Conventions

- Commit messages and PR descriptions in Portuguese.
- One PR per topic; the PR text includes a summary and how it was tested.
- Specs and plans for larger changes live in `docs/superpowers/`.
