# Lab: Merge Conflict Practice

##  Objective
Practice creating and resolving Git merge conflicts.

##  Lab Steps

### Step 1 — Create a fresh repo
```bash
mkdir conflict-lab && cd conflict-lab
git init
```

### Step 2 — Create a base file on main
```bash
echo "Hello from main branch" > greetings.txt
git add greetings.txt
git commit -m "feat: add greetings file"
```

### Step 3 — Edit the file on a feature branch
```bash
git checkout -b feature/update-greeting
echo "Hello from feature branch" > greetings.txt
git add greetings.txt
git commit -m "feat: update greeting"
```

### Step 4 — Edit the same line on main
```bash
git checkout main
echo "Hello from main - updated" > greetings.txt
git add greetings.txt
git commit -m "fix: update greeting on main"
```

### Step 5 — Merge and see the conflict
```bash
git merge feature/update-greeting
```

You will see:
CONFLICT (content): Merge conflict in greetings.txt
### Step 6 — Understand the conflict markers
<<<<<<< HEAD
Hello from main - updated
Hello from feature branch







feature/update-greeting

| Marker | Meaning |
|---|---|
| `<<<<<<< HEAD` | Your current branch changes |
| `=======` | Divider between versions |
| `>>>>>>> branch` | Incoming branch changes |

### Step 7 — Resolve and complete
1. Edit the file, remove markers, keep what you want
2. Stage the file: `git add greetings.txt`
3. Complete merge: `git commit`

##  Success Checklist
- [ ] Created conflicting changes on two branches
- [ ] Observed conflict markers
- [ ] Resolved the conflict manually
- [ ] Completed the merge successfully
