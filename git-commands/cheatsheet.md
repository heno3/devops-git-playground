#  Git Commands Cheatsheet

## Setup
```bash
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
```

## Starting a Repo
```bash
git init                        # new local repo
git clone <url>                 # clone remote repo
```

## Staging & Committing
```bash
git status                      # check changes
git add <file>                  # stage a file
git add .                       # stage everything
git commit -m "message"         # commit
```

## Branching
```bash
git branch                      # list branches
git checkout -b feature/name    # create & switch
git merge feature/name          # merge branch
git branch -d feature/name      # delete branch
```

## Remote
```bash
git remote add origin <url>     # add remote
git push origin main            # push
git pull origin main            # pull
```

##Undoing
```bash
git reset --soft HEAD~1         # undo last commit (keep changes)
git reset --hard HEAD~1         # undo last commit (discard) ⚠️
git revert <hash>               # safe undo for shared branches
```

##History
```bash
git log --oneline               # compact history
git log --oneline --graph --all # visual branch graph
git diff                        # see unstaged changes
```
