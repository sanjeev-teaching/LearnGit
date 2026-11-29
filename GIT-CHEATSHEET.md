# Git cheat sheet

## 1. Basics: repository, commit, staging area

- **Repository**: a folder plus a hidden `.git` folder that holds its history.
- **Commit**: a saved snapshot of your files, with a message.
- **Staging area**: the changes you have picked for the next commit.

Flow: **edit files → `git add` → `git commit`**

| Command | What it does |
|---|---|
| `git --version` | Show the installed Git version |
| `git init` | Turn the current folder into a repository |
| `git status` | Show the branch and which files are changed, staged or untracked |
| `git config user.name "Name"` | Set your name for this repo only |
| `git config user.email "you@example.com"` | Set your email for this repo only |
| `git config --global user.name "Name"` | Set it for every repo on this computer |
| `git config user.name` | Print the current value |
| `git branch -m main` | Rename the current branch to `main` |
| `git config --global init.defaultBranch main` | Make new repos start on `main` |

Settings in the repo (no `--global`) win over global ones.
`master` and `main` work the same; `main` matches GitHub.

## 2. Making commits

| Command | What it does |
|---|---|
| `git add file.html` | Stage one file for the next commit |
| `git add .` | Stage every changed and new file in this folder |
| `git commit -m "Add home page"` | Save the staged changes as a commit |
| `git commit -am "message"` | Stage all modified tracked files and commit (skips new files) |
| `git commit --amend -m "New message"` | Fix the last commit's message (only before pushing!) |
| `git diff` | Show changes not yet staged |
| `git diff --staged` | Show what will go into the next commit |
| `git log` | Full history: ID, author, date, message (press `q` to quit) |
| `git log --oneline` | Short history, one line per commit |

**File states:** untracked (**U**) → staged (**A**) → committed. After an edit: modified (**M**) → staged → committed.

**In `git diff`:** `+` = line added, `-` = line removed.

**Good commit messages** say what the commit does, starting with a verb: "Add intro paragraph", "Fix typo in heading".

**`HEAD -> main`** in the log = "you are here".

## 3. Branches and merging

| Command | What it does |
|---|---|
| `git branch` | List branches (`*` = the one you're on) |
| `git switch -c new-branch` | Create a branch and switch to it |
| `git switch main` | Switch to an existing branch |
| `git merge new-branch` | Bring that branch's commits into the branch you're on |
| `git branch -d new-branch` | Delete a merged branch (refuses if not merged) |
| `git log --oneline --all --graph` | Picture of all branches |

- Your files change to match the branch you switch to. Nothing is lost.
- Uncommitted changes aren't on any branch: they come with you when you switch. Commit first.
- **Fast-forward**: `main` had nothing new, so Git just moves the label forward.
- **Merge commit**: both branches had new commits, so Git joins them.

**Fixing a merge conflict** (both branches changed the same line):

1. Open the file and find the markers:
   ```
   <<<<<<< HEAD
   your version (branch you're on)
   =======
   their version (branch being merged)
   >>>>>>> new-branch
   ```
2. Edit it to the final version you want and delete all three marker lines.
3. `git add file.html` marks it resolved.
4. `git commit -m "Merge ..."` finishes the merge.

To give up instead: `git merge --abort` puts everything back as it was before the merge.

## 4. GitHub: remotes, push, pull, fetch

A **remote** is a copy of the repo on another computer (GitHub). **origin** is its usual nickname.

| Command | What it does |
|---|---|
| `git remote add origin https://github.com/you/repo.git` | Connect this repo to a GitHub repo |
| `git remote -v` | Show remotes and their addresses |
| `git remote set-url origin <url>` | Fix a wrong remote address |
| `git push -u origin main` | First push: send `main` and link it to `origin/main` |
| `git push` | Send new commits (after the first time) |
| `git fetch` | Download new commits, but don't change your files |
| `git pull` | `fetch` + `merge`: bring GitHub's commits into your files |
| `git log --oneline main..origin/main` | Commits on GitHub that you don't have yet |

- `git status` tells you if you're **ahead** (push needed) or **behind** (pull needed).
- **HTTPS** = sign in once through the browser window. **SSH** = key pair, used by servers and deploys.
- Create the GitHub repo **empty** (no README) when you already have a local repo.
- **Habit:** `git pull` before you start work, `git push` when you finish.
- Never `--amend` a commit you've already pushed.
