#  Branching Strategy & GitFlow

##  Why Branching Matters
Without a clear strategy, teams face:
- Frequent merge conflicts
- Unstable production code
- Slow bug fixes

##  GitFlow Model

### Core Branches
| Branch | Purpose |
|---|---|
| `main` | Production-ready code only |
| `develop` | Latest development changes |

### Supporting Branches
| Branch | Prefix | Branched From | Merges Into |
|---|---|---|---|
| Feature | `feature/` | `develop` | `develop` |
| Release | `release/` | `develop` | `main` + `develop` |
| Hotfix | `hotfix/` | `main` | `main` + `develop` |



##Common GitFlow Commands

### Start a Feature
```bash
git checkout develop
git checkout -b feature/your-feature
# ... do work ...
git checkout develop
git merge --no-ff feature/your-feature
git branch -d feature/your-feature
```

### Emergency Hotfix
```bash
git checkout main
git checkout -b hotfix/fix-name
# ... apply fix ...
git checkout main
git merge --no-ff hotfix/fix-name
git checkout develop
git merge --no-ff hotfix/fix-name
git branch -d hotfix/fix-name
```

## ranch Naming Rules
- Lowercase only: `feature/user-login` ✅
- Hyphens not underscores: `fix/broken-redirect` ✅
- Reference issues: `feature/issue-42-dark-mode` ✅

##  Best Practices
1. Never commit directly to `main`
2. Keep branches short-lived
3. One feature per branch
4. Delete branches after merging
5. Always pull before branching
