# Development Workflows

## Git Workflow

We use **Git Flow** with feature branches.

### Branch Structure
```
main            # Production-ready code
develop         # Integration branch
    feature/auth-system
    feature/event-creation
    feature/marketplace
```

### Daily Workflow
```bash
# 1. Update develop
git checkout develop
git pull origin develop

# 2. Create feature branch
git checkout -b feature/your-feature-name

# 3. Make changes and commit
git add .
git commit -m "feat: add user profile editing"

# 4. Push to remote
git push origin feature/your-feature-name

# 5. Create Pull Request on GitHub
```

### Commit Message Convention

We use **Conventional Commits:**
```
feat: add new feature
fix: bug fix
docs: documentation changes
style: formatting, no code change
refactor: code restructuring
test: add or update tests
chore: maintenance tasks
```

**Examples:**
```bash
git commit -m "feat(auth): add password reset functionality"
git commit -m "fix(events): resolve date validation error"
git commit -m "docs: update API documentation"
git commit -m "refactor(backend): organize folder structure"
```

## Code Review Process

1. Create PR with description
2. Request 2 reviewers
3. Address feedback
4. Merge after approval

## Sprint Planning

- **Sprint Duration:** 2 weeks
- **Sprint Planning:** Sundays
- **Daily Standups:** Async in Discord
- **Sprint Review:** End of sprint