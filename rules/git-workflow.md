# Git Workflow Rules

- The **default branch** is whatever `origin/HEAD` points to — `main` or
  `master` (`git symbolic-ref refs/remotes/origin/HEAD`). Wherever these
  rules say `origin/<default>`, use that branch; never assume the name.
- Every task gets its own branch, created from the latest **remote**
  default branch (`origin/<default>`) — never from the local copy (which
  may be stale) and never stacked on top of another task's branch.
- Branch naming: `<type>/<short-kebab-case-description>`, matching the
  task's slug where one exists, e.g. `feature/export-streaming`,
  `bugfix/n-plus-one-nova-index`.
- Branch types:
  - `feature/` — new functionality or enhancement.
  - `bugfix/` — non-urgent fix for existing broken behavior.
  - `hotfix/` — urgent fix targeting production; still branches from
    the default branch and still gets its own branch, even when it skips
    the normal task queue.
  - `chore/` — tooling, dependencies, CI, config; no user-facing behavior
    change.
  - `refactor/` — internal restructuring with no behavior change.
  - `docs/` — documentation only.
- Before branching: `git fetch origin`, then branch explicitly from the
  remote default branch — `git checkout -b <type>/<name> origin/<default>`.

## The default branch is changed only through pull requests

- Never commit directly to the default branch, and never push to it.
- Never merge into the default branch directly — no local
  `git merge`/`rebase` followed by a push, no fast-forward push, no
  `gh pr merge`, no merge button. Work reaches the default branch only
  through a pull request that the owner reviews and merges.
- Claude pushes the task branch and opens (or links) the pull request;
  merging it is always the owner's action, even when asked to "ship" or
  "deploy". If a change truly has to land on the default branch without a
  PR, the owner does it themselves.
- Pushing to the default branch triggers deploys in many projects
  (CI/CD on push), which is one more reason the PR is the only door.
- One task = one branch = one pull request. If a task's scope grows into
  unrelated work, start a new task and a new branch rather than expanding
  the existing one.
- In away mode (`autonomous-mode.md`), commit locally on the task branch
  before switching to the next task; never push or merge unattended.
- Creating or closing a task file does not merge, push, or delete the
  branch — merging/PR review is a separate, explicit step outside this
  workflow.
