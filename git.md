# 🐱 The Ultimate Git Command Guide — From Basics to Power User

A **complete Git command reference**, starting with **basic commands** and progressing to **advanced workflows and automation tricks**. Includes **comments for each command**, a **clickable index**, and **examples with arguments**.

-----

## 📜 Table of Contents

1.  [🚀 Getting Started](https://www.google.com/search?q=%23-1-getting-started)
2.  [🤝 Collaboration](https://www.google.com/search?q=%23-2-collaboration)
3.  [🌳 Branching](https://www.google.com/search?q=%23-3-branching)
4.  [🕰️ History and Reverting](https://www.google.com/search?q=%23-4-history-and-reverting)
5.  [⚙️ Configuration](https://www.google.com/search?q=%23-5-configuration)
6.  [⚡ Part 2 — Advanced Workflows and Power Moves](https://www.google.com/search?q=%23-part-2--advanced-workflows-and-power-moves)

-----

## 🚀 1. Getting Started

### `git init` — **Initialize a Repository**

```bash
git init        # Creates a new Git repository in the current directory
```

### `git clone` — **Clone a Repository**

```bash
git clone <url> # Clones a remote repository to your local machine
```

### `git status` — **Check Status**

```bash
git status      # Shows the status of files (modified, staged, etc.)
```

### `git add` — **Add Files to Staging Area**

```bash
git add file.txt # Adds a specific file to the staging area
git add .        # Adds all modified files to the staging area
```

### `git commit` — **Commit Changes**

```bash
git commit -m "Commit message" # Creates a new commit with the message
git commit -a -m "Message"     # Adds all tracked files and commits in one step
```

-----

## 🤝 2. Collaboration

### `git remote` — **Manage Remote Repositories**

```bash
git remote add origin <url> # Adds a new remote repository named 'origin'
git remote -v               # Shows the list of remote repositories
```

### `git push` — **Push Changes**

```bash
git push origin main # Sends local commits to the 'main' branch of 'origin'
git push -u origin main # Sets the remote branch as upstream (for future pushes)
```

### `git pull` — **Pull Changes**

```bash
git pull origin main # Fetches and merges changes from the remote repository
```

### `git fetch` — **Fetch Changes (without merging)**

```bash
git fetch origin # Downloads changes from the remote but does not merge them
```

-----

## 🌳 3. Branching

### `git branch` — **Manage Branches**

```bash
git branch         # Lists all local branches
git branch new-feature # Creates a new branch called 'new-feature'
git branch -d old-branch # Deletes a branch
```

### `git checkout` — **Switch Branches**

```bash
git checkout new-feature # Switches to the 'new-feature' branch
git checkout -b new-feature # Creates and switches to a new branch in one command
```

### `git merge` — **Merge Branches**

```bash
git merge new-feature # Merges the 'new-feature' branch into the current branch
```

-----

## 🕰️ 4. History and Reverting

### `git log` — **View History**

```bash
git log                # Shows the commit history
git log --oneline      # A summarized history
git log --graph --oneline # History as a graph
```

### `git diff` — **View Differences**

```bash
git diff               # Shows differences in unstaged files
git diff --staged      # Shows differences in staged files
git diff HEAD~1..HEAD  # Difference between the last two commits
```

### `git reset` — **Undo Changes**

```bash
git reset HEAD file.txt # Unstages a file
git reset --hard HEAD^  # Discards the last commit (be careful, this is destructive)
```

### `git revert` — **Revert Commits**

```bash
git revert <commit-hash> # Creates a new commit that undoes the changes of the target commit
```

-----

## ⚙️ 5. Configuration

### `git config` — **Configure Git**

```bash
git config --global user.name "Your Name"  # Sets the user's name
git config --global user.email "your@email.com" # Sets the user's email
git config --list                 # Lists all configurations
```

-----

## ⚡ Part 2 — Advanced Workflows and Power Moves

### 🔗 1. Stash

```bash
git stash save "temporary changes" # Saves uncommitted changes
git stash list                     # Lists all stashes
git stash pop                      # Applies and removes the last stash
git stash apply stash@{1}          # Applies a specific stash
```

### 🔨 2. Rebasing

```bash
git rebase main                       # Merges changes from 'main' without a merge commit
git rebase -i HEAD~3                  # Reorganizes, edits, or squashes the last 3 commits
```

### 🗑️ 3. Cleaning Up

```bash
git clean -n                          # Shows untracked files that would be removed
git clean -f                          # Removes untracked files
```

### 📝 4. Reflog

```bash
git reflog                            # Shows a log of all actions in the repository
git reset HEAD@{1}                    # Recovers a previous state using the reflog
```

### 🤝 5. Merging and Conflicts

```bash
git merge --abort                     # Aborts a merge in progress
git status                            # Identifies files with conflicts
# ... edit the file ...
git add conflicting-file.txt          # Marks the conflict as resolved
git commit                            # Completes the merge
```

-----

✍ **Author:** Gabiel Rocha de Souza
📅 **Last update:** 2025
🔗 **License:** Free to use and distribute