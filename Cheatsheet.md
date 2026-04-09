# Ultimate Git Cheatsheet

> A practical, copy-paste-friendly Git README covering **what, why, when, and how** for real-world Git work.
>
> This is built to help you not just memorize commands, but understand **which command to use in which scenario**.

---

## Table of Contents

1. [Git Basics](#git-basics)
2. [Mental Model: Working Tree, Staging Area, Repository](#mental-model-working-tree-staging-area-repository)
3. [Initial Setup and Configuration](#initial-setup-and-configuration)
4. [Starting a Repository](#starting-a-repository)
5. [Checking Status and Changes](#checking-status-and-changes)
6. [Staging and Committing](#staging-and-committing)
7. [Branching and Switching](#branching-and-switching)
8. [Merging](#merging)
9. [Rebasing](#rebasing)
10. [Remote Repositories](#remote-repositories)
11. [Pull, Fetch, Push](#pull-fetch-push)
12. [Undo and Recovery](#undo-and-recovery)
13. [Stashing](#stashing)
14. [Cherry-pick](#cherry-pick)
15. [Tags and Releases](#tags-and-releases)
16. [Logs, History, and Inspection](#logs-history-and-inspection)
17. [Diff and Comparison](#diff-and-comparison)
18. [File Operations](#file-operations)
19. [Cleaning and Ignoring](#cleaning-and-ignoring)
20. [Submodules](#submodules)
21. [Worktrees](#worktrees)
22. [Hooks](#hooks)
23. [Advanced Useful Commands](#advanced-useful-commands)
24. [Common Git Scenarios](#common-git-scenarios)
25. [Copy-Paste Input Section](#copy-paste-input-section)
26. [Git Command Quick Index](#git-command-quick-index)
27. [Mistakes to Avoid](#mistakes-to-avoid)

---

## Git Basics

Git is a **distributed version control system**.

It helps you:

* track code changes
* collaborate safely
* create branches for features
* merge work back together
* recover from mistakes
* inspect history cleanly

---

## Mental Model: Working Tree, Staging Area, Repository

Before commands, understand this:

### 1. Working Tree

Your actual files on disk.

### 2. Staging Area (Index)

A preparation area where you choose what goes into the next commit.

### 3. Repository

The committed history stored by Git.

### Flow

```bash
edit files -> git add -> git commit -> git push
```

### Why this matters

Because many Git mistakes happen when people do not understand the difference between:

* changed but not staged
* staged but not committed
* committed but not pushed

---

## Initial Setup and Configuration

## `git config`

Configure Git settings like username, email, default editor, aliases, and behavior.

### Why

Git uses this information in commits and command behavior.

### When

Run this once on a new machine, or whenever you want to update settings.

### Common commands

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
git config --global core.editor "vim"
git config --global color.ui auto
git config --global --list
git config --list
git config user.name
git config --system --list
```

### Scenario

You installed Git on a new laptop and need your commits to show the correct author.

### Full example

```bash
git config --global user.name "Chirag Sharma"
git config --global user.email "chirag@example.com"
git config --global init.defaultBranch main
```

---

## `git help`

Get help for any command.

### Commands

```bash
git help
git help commit
git commit --help
git help config
```

### Scenario

You forgot what `--amend` does in `git commit`.

---

## Starting a Repository

## `git init`

Create a new Git repository in the current directory.

### Why

Turns a normal folder into a Git-tracked project.

### When

When starting a new local project.

### Commands

```bash
git init
git init my-project
git init -b main
```

### Scenario

You created a new backend service and want version control from day one.

---

## `git clone`

Copy an existing remote repository to your local machine.

### Why

Used when the repo already exists on GitHub/GitLab/Bitbucket.

### When

When joining an existing project.

### Commands

```bash
git clone <repo-url>
git clone <repo-url> my-folder
git clone -b dev <repo-url>
git clone --depth 1 <repo-url>
```

### Argument meaning

* `-b dev` -> clone and check out a specific branch
* `--depth 1` -> shallow clone with limited history

### Scenario

You want only the latest code to inspect a project quickly.

---

## Checking Status and Changes

## `git status`

Shows the current state of the working tree and staging area.

### Why

This is the safest command to run before almost anything.

### When

Before commit, before pull, before merge, before rebase, before push.

### Commands

```bash
git status
git status -s
git status --short
git status --branch
```

### Scenario

You are unsure whether your files are staged or not.

---

## `git diff`

Shows line-by-line changes.

### Why

Used to inspect what exactly changed.

### When

Before staging, before committing, during code review, while debugging.

### Commands

```bash
git diff
git diff --staged
git diff --cached
git diff HEAD
git diff branch1..branch2
git diff branch1...branch2
git diff -- file.txt
```

### Important

* `git diff` -> unstaged changes
* `git diff --staged` -> staged changes
* `git diff A..B` -> compare two endpoints
* `git diff A...B` -> compare B against merge-base of A and B

### Scenario

You staged some files and now want to verify exactly what will be committed.

---

## `git show`

Show details of an object, usually a commit.

### Commands

```bash
git show
git show HEAD
git show HEAD~1
git show <commit-hash>
git show <tag>
```

### Scenario

You want to inspect the exact patch introduced by a commit.

---

## Staging and Committing

## `git add`

Add file changes to the staging area.

### Why

Prepares selected changes for the next commit.

### When

After editing files and before committing.

### Commands

```bash
git add file.txt
git add .
git add -A
git add -u
git add *.js
git add -p
```

### Argument meaning

* `.` -> add changes under current directory
* `-A` -> add all changes including deletions
* `-u` -> stage modified/deleted tracked files only
* `-p` -> patch mode, stage hunks interactively

### Scenario

You changed three files but only want to commit part of one file.

### Best command

```bash
git add -p
```

---

## `git commit`

Create a snapshot of staged changes.

### Why

Saves a meaningful checkpoint in project history.

### When

Once your staged changes are logically complete.

### Commands

```bash
git commit -m "Add login API"
git commit
git commit -a -m "Fix typo in config"
git commit --amend
git commit --amend -m "Correct commit message"
git commit --no-verify
```

### Argument meaning

* `-m` -> commit message inline
* `-a` -> auto stage tracked modified/deleted files
* `--amend` -> modify the last commit
* `--no-verify` -> skip hooks

### Scenario 1

You forgot to include one file in the last commit.

```bash
git add missed-file.txt
git commit --amend
```

### Scenario 2

You only want to fix the last commit message.

```bash
git commit --amend -m "Better message"
```

### Warning

Do not amend commits already pushed to shared branches unless your team is okay with history rewrite.

---

## `git restore`

Restore file content in the working tree or unstage files.

### Why

Useful for undoing local file changes safely.

### Commands

```bash
git restore file.txt
git restore .
git restore --staged file.txt
git restore --source=HEAD~1 file.txt
```

### Scenario

You staged a file accidentally and want to remove it from staging without deleting changes.

```bash
git restore --staged file.txt
```

---

## `git reset`

Move HEAD and optionally adjust staging area and working tree.

### Why

Used for unstage, undo commit, or rewrite local history.

### Modes

```bash
git reset file.txt
git reset --soft HEAD~1
git reset --mixed HEAD~1
git reset --hard HEAD~1
git reset --hard <commit>
```

### Meaning

* `--soft` -> move HEAD, keep staged changes
* `--mixed` -> move HEAD, unstage changes, keep files
* `--hard` -> move HEAD and discard local changes

### Scenario

You made a commit too early and want the changes back in staging.

```bash
git reset --soft HEAD~1
```

### Danger

`git reset --hard` can destroy local uncommitted work.

---

## Branching and Switching

## `git branch`

Manage branches.

### Commands

```bash
git branch
git branch -a
git branch -r
git branch feature/login
git branch -d feature/login
git branch -D feature/login
git branch -m old-name new-name
git branch -vv
```

### Meaning

* `-a` -> all local and remote-tracking branches
* `-r` -> remote branches only
* `-d` -> delete if merged
* `-D` -> force delete
* `-m` -> rename branch
* `-vv` -> show tracking and last commit info

### Scenario

Your feature branch is merged and now you want to clean it up.

```bash
git branch -d feature/login
```

---

## `git switch`

Switch branches in a modern, clearer way.

### Commands

```bash
git switch main
git switch -c feature/auth
git switch -
```

### Meaning

* `-c` -> create and switch to new branch
* `-` -> switch to previous branch

### Scenario

You want to create a feature branch from current branch.

```bash
git switch -c feature/payment
```

---

## `git checkout`

Older multi-purpose command used for switching branches and restoring files.

### Commands

```bash
git checkout main
git checkout -b feature/api
git checkout -- file.txt
git checkout <commit>
```

### Note

Still widely used, but `git switch` and `git restore` are clearer for day-to-day work.

---

## Merging

## `git merge`

Combine histories from another branch into the current branch.

### Why

Used to integrate completed work.

### When

After feature work is reviewed/test ready.

### Standard flow

```bash
git switch main
git pull origin main
git merge feature/login
git push origin main
```

### Useful commands

```bash
git merge feature/login
git merge --no-ff feature/login
git merge --squash feature/login
git merge --abort
```

### Meaning

* `--no-ff` -> always create a merge commit
* `--squash` -> combine feature branch commits into one staged change
* `--abort` -> cancel merge in progress

### Scenario 1: Normal merge

Use when branch history should stay visible.

```bash
git merge feature/login
```

### Scenario 2: Team wants explicit merge commits

```bash
git merge --no-ff feature/login
```

### Scenario 3: Feature branch has many messy commits, but you want one clean commit

```bash
git merge --squash feature/login
git commit -m "Add login feature"
```

### Conflict resolution flow

```bash
git merge feature/login
# resolve files manually
git add .
git commit
```

---

## Rebasing

## `git rebase`

Reapply commits on top of another base.

### Why

Keeps history cleaner and more linear.

### When

Before merging feature branches, or when updating your branch with latest main.

### Commands

```bash
git rebase main
git rebase -i HEAD~3
git rebase --continue
git rebase --abort
git rebase --skip
```

### Meaning

* `-i` -> interactive rebase for squash/reword/reorder/drop
* `--continue` -> continue after conflict fix
* `--abort` -> cancel rebase
* `--skip` -> skip problematic commit

### Scenario 1: Update your feature branch with latest main

```bash
git switch feature/login
git fetch origin
git rebase origin/main
```

### Scenario 2: Squash last 3 commits into cleaner history

```bash
git rebase -i HEAD~3
```

### Warning

Avoid rebasing shared public history unless everyone agrees.

---

## Remote Repositories

## `git remote`

Manage remotes.

### Commands

```bash
git remote -v
git remote add origin <repo-url>
git remote remove origin
git remote rename origin upstream
git remote set-url origin <new-url>
git remote show origin
```

### Scenario

You forked a repo and want to keep your fork as `origin` and original repo as `upstream`.

```bash
git remote add upstream <original-repo-url>
```

---

## Pull, Fetch, Push

## `git fetch`

Download remote changes without merging them.

### Why

Safer than pull when you first want to inspect incoming changes.

### Commands

```bash
git fetch
git fetch origin
git fetch --all
git fetch --prune
```

### Meaning

* `--all` -> fetch all remotes
* `--prune` -> remove stale remote-tracking references

### Scenario

You want the latest remote branches but do not want automatic merge.

---

## `git pull`

Fetch + integrate changes into current branch.

### Commands

```bash
git pull
git pull origin main
git pull --rebase
git pull --ff-only
```

### Meaning

* `--rebase` -> replay your local commits on top of fetched branch
* `--ff-only` -> only update if fast-forward is possible

### Scenario 1

You are on `main` and want latest remote changes.

```bash
git pull origin main
```

### Scenario 2

You want to avoid an unnecessary merge commit.

```bash
git pull --rebase origin main
```

---

## `git push`

Upload local commits to a remote.

### Commands

```bash
git push
git push origin main
git push -u origin feature/login
git push --force
git push --force-with-lease
git push --tags
git push origin --delete feature/login
```

### Meaning

* `-u` -> set upstream tracking
* `--force` -> overwrite remote history
* `--force-with-lease` -> safer force push
* `--tags` -> push all tags

### Scenario 1

First push of a new branch.

```bash
git push -u origin feature/login
```

### Scenario 2

You rebased your feature branch and need to update remote safely.

```bash
git push --force-with-lease
```

### Warning

Prefer `--force-with-lease` over `--force`.

---

## Undo and Recovery

## `git revert`

Create a new commit that undoes an earlier commit.

### Why

Safest way to undo changes already pushed/shared.

### Commands

```bash
git revert <commit>
git revert HEAD
git revert --no-commit <commit>
```

### Scenario

A bad commit is already in the shared main branch.

```bash
git revert <bad-commit>
```

### Why not reset?

Because `reset` rewrites history, while `revert` preserves shared history.

---

## `git reflog`

Shows where HEAD and branch references have been.

### Why

Lifesaver for recovering lost commits, resets, rebases, deleted branch tips.

### Commands

```bash
git reflog
git reflog show main
```

### Recovery example

```bash
git reflog
git reset --hard <old-head-hash>
```

### Scenario

You ran `git reset --hard` and think your commit is gone.

---

## `git fsck`

Verify object/database integrity and find dangling objects.

### Commands

```bash
git fsck
git fsck --full
```

### Scenario

Repository history seems broken or you want to inspect recoverable dangling objects.

---

## Stashing

## `git stash`

Temporarily save uncommitted work without committing it.

### Why

Useful when you need to switch tasks quickly.

### Commands

```bash
git stash
git stash push -m "WIP auth"
git stash -u
git stash list
git stash show
git stash show -p stash@{0}
git stash apply
git stash apply stash@{1}
git stash pop
git stash drop stash@{0}
git stash clear
```

### Meaning

* `-u` -> include untracked files
* `apply` -> apply stash, keep stash entry
* `pop` -> apply and remove stash entry

### Scenario

You are halfway through a feature, but production issue came in and you must switch branches.

```bash
git stash push -u -m "WIP payment fix"
git switch main
```

---

## Cherry-pick

## `git cherry-pick`

Apply a specific commit from one branch onto another.

### Why

Useful when you want one commit, not the entire branch.

### Commands

```bash
git cherry-pick <commit>
git cherry-pick <commit1> <commit2>
git cherry-pick A..B
git cherry-pick --continue
git cherry-pick --abort
```

### Scenario

A hotfix is on `develop`, but you need only one commit on `main`.

```bash
git switch main
git cherry-pick <hotfix-commit>
```

---

## Tags and Releases

## `git tag`

Mark specific commits, commonly for releases.

### Commands

```bash
git tag
git tag v1.0.0
git tag -a v1.0.0 -m "Release v1.0.0"
git tag -d v1.0.0
git push origin v1.0.0
git push origin --tags
git show v1.0.0
```

### Meaning

* lightweight tag -> `git tag v1.0.0`
* annotated tag -> `git tag -a ...`

### Scenario

You want to mark the production release point.

---

## Logs, History, and Inspection

## `git log`

Inspect commit history.

### Commands

```bash
git log
git log --oneline
git log --graph --oneline --decorate --all
git log --stat
git log -p
git log --author="Chirag"
git log --since="7 days ago"
git log -- file.txt
```

### Scenario

You want a clean, visual history of all branches.

```bash
git log --graph --oneline --decorate --all
```

---

## `git blame`

Show who last changed each line of a file.

### Commands

```bash
git blame file.txt
git blame -L 10,20 file.txt
```

### Scenario

You need to know who introduced a line and in which commit.

---

## `git bisect`

Binary search through commits to find which commit introduced a bug.

### Why

Faster than checking commits one by one.

### Commands

```bash
git bisect start
git bisect bad
git bisect good <good-commit>
# test current revision
git bisect good
git bisect bad
git bisect reset
```

### Scenario

A bug exists now, but you know it did not exist two weeks ago.

---

## `git shortlog`

Summarized commit history grouped by author.

### Commands

```bash
git shortlog
git shortlog -sn
```

### Scenario

You want author contribution summary.

---

## Diff and Comparison

## Useful compare commands

```bash
git diff
git diff --staged
git diff main..feature/login
git diff main...feature/login
git show <commit>
git log main..feature/login --oneline
git log feature/login..main --oneline
```

### Understand this properly

* `A..B` -> what is in `B` not in `A`
* `A...B` -> compare `B` to common ancestor of `A` and `B`

### Scenario

You want to see what your branch changed since it diverged from main.

```bash
git diff main...feature/login
```

---

## File Operations

## `git rm`

Remove files from working tree and index.

### Commands

```bash
git rm file.txt
git rm -r folder/
git rm --cached .env
```

### Scenario

You accidentally committed `.env` and want Git to stop tracking it but keep the file locally.

```bash
git rm --cached .env
```

---

## `git mv`

Rename or move files while keeping history understandable.

### Commands

```bash
git mv old.txt new.txt
git mv src/old.js src/new.js
```

### Scenario

You renamed a config file and want Git to record it cleanly.

---

## Cleaning and Ignoring

## `.gitignore`

Prevent files from being tracked.

### Example

```gitignore
node_modules/
.env
*.log
__pycache__/
*.pyc
dist/
coverage/
.vscode/
```

### Scenario

You do not want secrets, generated files, or dependencies committed.

---

## `git clean`

Delete untracked files from the working tree.

### Commands

```bash
git clean -n
git clean -f
git clean -fd
git clean -fx
```

### Meaning

* `-n` -> dry run
* `-f` -> force
* `-d` -> include directories
* `-x` -> include ignored files

### Scenario

Your repo has many generated files and you want a clean working tree.

### Warning

Always run `git clean -n` first.

---

## Submodules

## `git submodule`

Manage repositories nested inside another repository.

### Commands

```bash
git submodule add <repo-url> path/to/submodule
git submodule init
git submodule update
git submodule update --init --recursive
git clone --recurse-submodules <repo-url>
```

### Scenario

Your project depends on another repository but wants to pin it to a specific commit.

---

## Worktrees

## `git worktree`

Check out multiple branches from the same repository into separate folders.

### Why

Useful when you want two branches open at once without constant switching.

### Commands

```bash
git worktree list
git worktree add ../repo-main main
git worktree add ../repo-feature -b feature/auth
git worktree remove ../repo-feature
```

### Scenario

You want `main` and `feature` running in separate folders simultaneously.

---

## Hooks

## `githooks`

Scripts that run automatically on Git events.

### Common hooks

* `pre-commit`
* `commit-msg`
* `pre-push`
* `post-merge`

### Scenario

You want linting/tests before commits or pushes.

### Sample idea

```bash
# .git/hooks/pre-commit
#!/bin/sh
npm test
```

---

## Advanced Useful Commands

## `git fetch --prune`

Remove stale remote-tracking branches locally.

## `git remote prune origin`

Also cleans stale remote refs.

## `git archive`

Create archive from repository content.

```bash
git archive --format zip --output latest.zip HEAD
```

## `git describe`

Show nearest tag + additional commit info.

```bash
git describe --tags
```

## `git grep`

Search text in tracked files.

```bash
git grep "TODO"
git grep "function login"
```

## `git rev-parse`

Show/resolve revision info.

```bash
git rev-parse HEAD
git rev-parse --abbrev-ref HEAD
```

## `git ls-files`

List tracked files.

```bash
git ls-files
```

## `git ls-remote`

List refs on a remote.

```bash
git ls-remote origin
```

## `git merge-base`

Find common ancestor between branches.

```bash
git merge-base main feature/login
```

## `git notes`

Attach notes to commits without changing commit hash.

```bash
git notes add -m "Reviewed in prod incident"
git notes show <commit>
```

## `git bundle`

Bundle repository history into a portable file.

```bash
git bundle create repo.bundle --all
```

---

## Common Git Scenarios

## Scenario 1: First time pushing a project to GitHub

```bash
git init -b main
git add .
git commit -m "Initial commit"
git remote add origin <repo-url>
git push -u origin main
```

---

## Scenario 2: Create a feature branch and push it

```bash
git switch -c feature/login
git add .
git commit -m "Add login page"
git push -u origin feature/login
```

---

## Scenario 3: Update feature branch with latest main using rebase

```bash
git switch feature/login
git fetch origin
git rebase origin/main
```

If conflict happens:

```bash
# fix files
git add .
git rebase --continue
```

Abort if needed:

```bash
git rebase --abort
```

---

## Scenario 4: Merge feature branch into main

```bash
git switch main
git pull origin main
git merge feature/login
git push origin main
```

---

## Scenario 5: Squash merge a feature branch

```bash
git switch main
git merge --squash feature/login
git commit -m "Add login feature"
git push origin main
```

---

## Scenario 6: Undo last commit but keep changes

```bash
git reset --soft HEAD~1
```

---

## Scenario 7: Undo last commit and unstage changes

```bash
git reset --mixed HEAD~1
```

---

## Scenario 8: Throw away local changes completely

```bash
git reset --hard HEAD
git clean -fd
```

---

## Scenario 9: Unstage a file

```bash
git restore --staged file.txt
```

---

## Scenario 10: Bring one commit from another branch

```bash
git switch main
git cherry-pick <commit-hash>
```

---

## Scenario 11: Hotfix directly from production branch

```bash
git switch main
git pull origin main
git switch -c hotfix/login-crash
# make fix
git add .
git commit -m "Fix login crash"
git push -u origin hotfix/login-crash
```

---

## Scenario 12: Recover lost commit after hard reset

```bash
git reflog
git reset --hard <lost-commit-hash>
```

---

## Scenario 13: Save work temporarily without commit

```bash
git stash push -u -m "WIP checkout flow"
```

Bring it back:

```bash
git stash pop
```

---

## Scenario 14: Remove file from Git but keep locally

```bash
git rm --cached .env
echo ".env" >> .gitignore
git add .gitignore
git commit -m "Stop tracking .env"
```

---

## Scenario 15: Delete branch locally and remotely

```bash
git branch -d feature/login
git push origin --delete feature/login
```

---

## Copy-Paste Input Section

> This section is intentionally written as a **clean README snippet** so you can copy it directly into your GitHub repo.

````markdown
# Git Cheatsheet

## Setup
```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
git config --global --list
````

## Start Repository

```bash
git init -b main
git clone <repo-url>
git clone -b <branch-name> <repo-url>
```

## Status and Inspection

```bash
git status
git status -s
git diff
git diff --staged
git show HEAD
git log --oneline
git log --graph --oneline --decorate --all
```

## Staging and Commit

```bash
git add file.txt
git add .
git add -A
git add -p
git commit -m "your message"
git commit --amend
git restore --staged file.txt
```

## Branching

```bash
git branch
git branch -a
git switch -c feature/branch-name
git switch main
git checkout -b feature/branch-name
git branch -d feature/branch-name
```

## Merge

```bash
git switch main
git pull origin main
git merge feature/branch-name
git merge --no-ff feature/branch-name
git merge --squash feature/branch-name
git merge --abort
```

## Rebase

```bash
git fetch origin
git rebase origin/main
git rebase -i HEAD~3
git rebase --continue
git rebase --abort
```

## Remote

```bash
git remote -v
git remote add origin <repo-url>
git remote add upstream <repo-url>
git remote set-url origin <new-url>
git remote show origin
```

## Fetch / Pull / Push

```bash
git fetch
git fetch --all
git fetch --prune
git pull origin main
git pull --rebase origin main
git push origin main
git push -u origin feature/branch-name
git push --force-with-lease
git push origin --delete feature/branch-name
git push --tags
```

## Undo / Recovery

```bash
git restore file.txt
git reset file.txt
git reset --soft HEAD~1
git reset --mixed HEAD~1
git reset --hard HEAD~1
git revert <commit-hash>
git reflog
git fsck --full
```

## Stash

```bash
git stash
git stash push -m "WIP"
git stash -u
git stash list
git stash show -p stash@{0}
git stash apply
git stash pop
git stash drop stash@{0}
```

## Cherry-pick

```bash
git cherry-pick <commit-hash>
git cherry-pick --continue
git cherry-pick --abort
```

## Tags

```bash
git tag
git tag v1.0.0
git tag -a v1.0.0 -m "Release v1.0.0"
git push origin v1.0.0
git push origin --tags
git show v1.0.0
```

## File Operations

```bash
git rm file.txt
git rm --cached .env
git mv old-name new-name
```

## Clean

```bash
git clean -n
git clean -f
git clean -fd
git clean -fx
```

## Submodules

```bash
git submodule add <repo-url> path/to/submodule
git submodule update --init --recursive
git clone --recurse-submodules <repo-url>
```

## Worktrees

```bash
git worktree list
git worktree add ../repo-main main
git worktree add ../repo-feature -b feature/new-work
git worktree remove ../repo-feature
```

## Search / Debug / Useful

```bash
git grep "TODO"
git blame file.txt
git bisect start
git shortlog -sn
git describe --tags
git rev-parse HEAD
git rev-parse --abbrev-ref HEAD
git ls-files
git ls-remote origin
git merge-base main feature/branch-name
```

````

---

## Git Command Quick Index

### Most used daily commands
- `git status`
- `git add`
- `git commit`
- `git switch`
- `git branch`
- `git pull`
- `git push`
- `git fetch`
- `git merge`
- `git rebase`
- `git log`
- `git diff`
- `git stash`
- `git restore`
- `git reset`
- `git revert`

### Important but slightly advanced
- `git cherry-pick`
- `git reflog`
- `git blame`
- `git bisect`
- `git tag`
- `git remote`
- `git clean`
- `git worktree`
- `git submodule`
- `git grep`
- `git show`
- `git shortlog`
- `git archive`
- `git merge-base`
- `git rev-parse`
- `git notes`
- `git bundle`
- `git fsck`

---

## Mistakes to Avoid

### 1. Using `git push --force` carelessly
Prefer:
```bash
git push --force-with-lease
````

### 2. Using `git reset --hard` without checking

This can permanently remove local uncommitted changes.

### 3. Rebasing shared branches casually

Rebase local/private branches freely, but be careful with shared branches.

### 4. Pulling without checking status

Always run:

```bash
git status
```

first.

### 5. Committing everything blindly with `git add .`

Sometimes use:

```bash
git add -p
```

for cleaner commits.

---

## Final Advice

If you remember only one practical workflow, remember this:

```bash
git status
git add -p
git commit -m "clear message"
git fetch origin
git rebase origin/main
git push -u origin <branch>
```

That one workflow alone will save you from a lot of messy Git history.

---

## Optional Personal Tip

When confused in Git, ask yourself these 3 questions:

1. Is my change only in the working tree?
2. Is it staged?
3. Is it committed already?

That usually tells you which command to use next.
