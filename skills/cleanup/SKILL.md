---
name: cleanup
description: Git hygiene for a repo. Report stale worktrees, merged or dead branches and local-versus-GitHub drift, then remove only the safe ones. Use when the user says cleanup, tidy, clean up worktrees or branches, sync local with remote, or git hygiene. Also called by ship after a PR is queued.
---

Two phases. Report first, act second. Never skip the report.

Scope: the current repo. If the user says "all repos", repeat for every git repo under `~/repos/{products,lab,tools,system}`. Use `git -C <abs path>` and absolute paths; never `cd`.

## 1. Report (read-only)

1. `git fetch --prune origin`.
2. Main checkout: branch name, dirty files, commits ahead of or behind `origin/main`.
3. `git worktree list --porcelain`. For each worktree besides the main checkout: path, branch (or detached), locked or not, dirty files, unpushed commits.
4. For each local branch: the PR state from `gh pr list --state all --head <branch> --json number,state,mergedAt`, whether its upstream is gone (`git branch -vv`), and whether it has commits that are on no PR and not on `origin/main`. Squash-merge hides merged work from `git branch --merged`, so trust `gh`, not git, for "merged".
5. Remote branches on `origin` whose PR is merged or closed.

Classify each item and print one table, grouped by class:

- **Safe:** worktree is clean, has no unpushed commits, is not locked, and its PR is merged or closed (or its branch is fully on `origin/main`). Branch is merged, local copy matches the remote or the remote is gone. Remote branch's PR is merged.
- **Ask:** dirty worktree, unpushed commits, open PR, locked worktree, or a branch with work that is on no PR.
- **Keep:** `main`, the current worktree, the branch of the session you are running in, any worktree another session may be using (modified in the last hour).

## 2. Act (safe items only)

- `git worktree remove <path>` (no `--force`), then `git branch -D <branch>` for a squash-merged branch you proved merged with `gh`; `-d` otherwise.
- Delete merged remote branches: `git push origin --delete <branch>`. Skip this when GitHub already auto-deletes head branches on merge.
- Fast-forward the main checkout: `git pull --ff-only` when it is on `main`, clean and only behind. If it is ahead, report it and do not push.
- `git worktree prune` at the end.

Ask once, in one list, about the **Ask** items. Do the ones Piotrek approves. Never use `--force`, `reset --hard`, `clean -f` or `push --force`. Never touch a locked worktree. Never push to `main`.

## 3. Report back

Three lines: removed (count and names), kept and why, still needs a decision. If the main checkout is ahead of origin or has dirty files, say so; do not fix it here.
