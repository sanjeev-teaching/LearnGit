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
