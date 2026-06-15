# Git Command Reference 🚀

A practical collection of the most useful Git commands for beginners, students, and professional developers.

---

# Repository Setup

## Initialize a Git repository

```bash
git init
# Creates a new Git repository in the current directory
```

## Clone an existing repository

```bash
git clone <repository-url>
# Downloads a repository from GitHub/GitLab/etc.
```

## Clone into a custom folder

```bash
git clone <repository-url> my-project
# Clone and rename local folder
```

---

# Status & Information

## Check repository status

```bash
git status
# Shows modified, staged, and untracked files
```

## Show commit history

```bash
git log
# Displays full commit history
```

## Compact commit history

```bash
git log --oneline
# Shows one commit per line
```

## Graph view

```bash
git log --oneline --graph --all
# Visual branch history
```

## Show current branch

```bash
git branch
# Lists local branches
```

## Show all branches

```bash
git branch -a
# Lists local and remote branches
```

---

# Configuration

## Set username

```bash
git config --global user.name "Your Name"
# Sets Git username globally
```

## Set email

```bash
git config --global user.email "you@example.com"
# Sets Git email globally
```

## View configuration

```bash
git config --list
# Displays Git settings
```

---

# Staging Files

## Stage one file

```bash
git add file.txt
# Adds file to staging area
```

## Stage all files

```bash
git add .
# Stages all modified files
```

## Stage everything

```bash
git add -A
# Adds all changes including deletions
```

---

# Commits

## Create commit

```bash
git commit -m "Added login page"
# Creates a snapshot of staged changes
```

## Amend previous commit

```bash
git commit --amend
# Modify last commit
```

## Amend commit message

```bash
git commit --amend -m "New message"
# Change previous commit message
```

---

# Branches

## Create branch

```bash
git branch feature-login
# Creates branch
```

## Switch branch

```bash
git switch main
# Moves to another branch
```

## Create and switch

```bash
git switch -c feature-login
# Creates and switches branch
```

## Old syntax

```bash
git checkout feature-login
# Older branch switching command
```

## Delete branch

```bash
git branch -d feature-login
# Deletes merged branch
```

## Force delete branch

```bash
git branch -D feature-login
# Deletes branch even if unmerged
```

## Rename current branch

```bash
git branch -M main
# Renames branch
```

---

# Merging

## Merge branch

```bash
git merge feature-login
# Combines branch changes
```

## Abort merge

```bash
git merge --abort
# Cancels merge operation
```

---

# Remote Repositories

## Add remote

```bash
git remote add origin <url>
# Connects local repository to remote
```

## Show remotes

```bash
git remote -v
# Lists configured remotes
```

## Change remote URL

```bash
git remote set-url origin <url>
# Updates remote repository URL
```

## Remove remote

```bash
git remote remove origin
# Deletes remote connection
```

---

# Push

## First push

```bash
git push -u origin main
# Pushes branch and tracks remote
```

## Push changes

```bash
git push
# Uploads commits
```

## Push specific branch

```bash
git push origin feature-login
# Uploads selected branch
```

## Push tags

```bash
git push origin --tags
# Uploads tags
```

## Force push

```bash
git push --force
# Overwrites remote history (dangerous)
```

---

# Pull

## Pull latest changes

```bash
git pull
# Downloads and merges changes
```

## Pull specific branch

```bash
git pull origin main
# Pulls selected branch
```

---

# Fetch

## Fetch changes

```bash
git fetch
# Downloads changes without merging
```

## Fetch all

```bash
git fetch --all
# Downloads all remote updates
```

---

# Diff

## Show unstaged changes

```bash
git diff
# Compare working directory with staging area
```

## Show staged changes

```bash
git diff --staged
# Compare staging area with last commit
```

## Compare branches

```bash
git diff main feature-login
# Compare two branches
```

---

# Restore

## Restore file

```bash
git restore file.txt
# Discards file changes
```

## Unstage file

```bash
git restore --staged file.txt
# Removes file from staging area
```

---

# Reset

## Unstage everything

```bash
git reset
# Removes staged files
```

## Reset to previous commit

```bash
git reset HEAD~1
# Moves HEAD back one commit
```

## Hard reset

```bash
git reset --hard HEAD
# Deletes uncommitted changes
```

## Reset to commit

```bash
git reset --hard <commit-id>
# Returns repository to commit
```

---

# Revert

## Revert commit safely

```bash
git revert <commit-id>
# Creates a new commit that undoes changes
```

---

# Stash

## Save work

```bash
git stash
# Temporarily stores changes
```

## Named stash

```bash
git stash save "WIP Login Feature"
# Save stash with description
```

## List stashes

```bash
git stash list
# Displays saved stashes
```

## Apply stash

```bash
git stash apply
# Restores stash without deleting it
```

## Pop stash

```bash
git stash pop
# Restores and removes stash
```

## Delete stash

```bash
git stash drop
# Deletes stash
```

---

# Tags

## Create tag

```bash
git tag v1.0
# Creates version tag
```

## Annotated tag

```bash
git tag -a v1.0 -m "Version 1.0"
# Creates tag with message
```

## List tags

```bash
git tag
# Shows all tags
```

---

# Inspection

## Show commit details

```bash
git show
# Displays commit information
```

## Show specific commit

```bash
git show <commit-id>
# Displays selected commit
```

## Find author history

```bash
git shortlog -sn
# Shows contributor statistics
```

---

# Cleanup

## Remove untracked files

```bash
git clean -f
# Deletes untracked files
```

## Remove untracked files and folders

```bash
git clean -fd
# Deletes untracked files and directories
```

---

# Useful Professional Commands

## View who changed each line

```bash
git blame file.txt
# Shows author per line
```

## Search commit messages

```bash
git log --grep="login"
# Searches commits
```

## Search code history

```bash
git log -S "functionName"
# Finds commits containing text
```

## Create temporary worktree

```bash
git worktree add ../feature feature-login
# Work on multiple branches simultaneously
```

---

# Daily Developer Workflow

```bash
git pull

git switch -c feature-name

git add .

git commit -m "Implemented feature"

git push origin feature-name
```

---

# Golden Git Rules

1. Commit often.
2. Pull before starting work.
3. Never work directly on main.
4. Write meaningful commit messages.
5. Use branches for every feature.
6. Use git status frequently.
7. Use git revert instead of force deleting shared history.
8. Push code regularly.
9. Review before merging.
10. Keep commits small and focused.

```
```
