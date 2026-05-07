# Create Pull Request

Create a pull request from the current branch.

**Usage:** `/git:pr [target-branch]`

Default target branch: `main`

## Pre-PR Checklist

- [ ] `/review` passed locally
- [ ] `/security-scan` passed locally
- [ ] `ci-quality-gate` workflow completed successfully for the source branch

## PR Creation

```bash
SOURCE=$(git branch --show-current)
TARGET=${1:-main}

gh pr create \
  --title "feat(scope): description" \
  --body "$(cat .github/pull_request_template.md 2>/dev/null || echo 'See commit messages for context.')" \
  --base "$TARGET" \
  --head "$SOURCE"
```

If no PR template exists, include:
- Context: what changed and why
- Testing: how it was validated
- Security: any security considerations

## Post-Creation

1. Add review-related labels
2. Request review from designated reviewers
3. Obtain at least one human approval before merging

## PR Title Format

Follow Conventional Commits for the PR title:
```
feat(engineering-team): add senior-ml-engineer skill
fix(marketing-skill): update content-creator routing
docs(readme): refresh installation instructions
```
