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
