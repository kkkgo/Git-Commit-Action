# Git Commit Action

Commit and push the changes made during a workflow run.

## Usage

```yaml
- uses: kkkgo/Git-Commit-Action@main
```

That's it. It stages everything (`git add .`), commits, and pushes to the current branch.

Only one optional input:

```yaml
- uses: kkkgo/Git-Commit-Action@main
  with:
    add: Cargo.lock
```

The job needs write permission and a checkout that keeps its credentials
(the default for `actions/checkout`):

```yaml
permissions:
  contents: write

steps:
  - uses: actions/checkout@v5
  # ... do something that changes files ...
  - uses: kkkgo/Git-Commit-Action@main
    with:
      add: Cargo.lock
```

## Input

| Name  | Required | Default | Description |
| ----- | -------- | ------- | ----------- |
| `add` | no       | `.`     | Pathspecs / arguments passed to `git add`. |

A single-line value is split on whitespace, so `src dist`, `-A`, and `'*.lock'` all
work. If a path contains spaces, use one pathspec per line:

```yaml
with:
  add: |
    some file.txt
    another file.txt
```

Everything else is fixed on purpose — there is nothing else to configure:

| | |
| --- | --- |
| Author    | `Github Actions <actions@github.com>` |
| Committer | `Github Actions <actions@github.com>` |
| Message   | `Commit from GitHub Actions (<workflow name>)` |
| Push      | always, to the branch that is checked out |

The identity is applied per command (`git -c user.name=… commit`), so your
repository's git config is never modified.

## Outputs

| Name         | Description |
| ------------ | ----------- |
| `committed`  | `true` if a commit was created, otherwise `false`. |
| `pushed`     | `true` if the commit was pushed, otherwise `false`. |
| `commit_sha` | SHA of the new commit (empty when nothing was committed). |

## Behaviour

- **Nothing to commit** → logs it, sets `committed=false`, and succeeds. Workflows
  that run on a schedule do not go red just because there was no change.
- **A pathspec that matches nothing** → a warning, not a failure.
- **Detached `HEAD`** (for example on `pull_request` events) → the branch is taken
  from `GITHUB_HEAD_REF` / `GITHUB_REF_NAME` and pushed as `HEAD:refs/heads/<branch>`.
- **Rejected push** (someone else pushed first) → fetch, rebase, and retry, up to
  3 attempts.
- **No `origin` remote** → commits locally and warns instead of failing.
- **Not a git repository / push denied** → fails loudly with a clear message.
- `commit --no-verify`, so local hooks cannot block a CI commit.
- `safe.directory` is set for the workspace, so it also works in containers and on
  self-hosted runners where the checkout is owned by another user.
