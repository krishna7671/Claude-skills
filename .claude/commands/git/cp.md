# Git Commit and Push

Stage, commit, and push with quality checks.

**Usage:** `/git:cp`

## Pre-Commit Phase

1. Run `/review` — verify linting, tests, and security checks locally
2. Stage changes selectively:
   ```bash
   git add path/to/file
   ```
   Exclude generated files, build artifacts, and sensitive data.

## Commit Phase

Create a message following [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <subject>
```

- Use `.github/commit-template.txt` for Context / Testing / Reviewers blocks
- Do NOT add AI attribution to commit messages
- Run `git commit` and address any commitlint validation failures

## Push and Verification Phase

```bash
git push origin $(git branch --show-current)
```

Trigger remote quality checks:
```bash
gh workflow run ci-quality-gate.yml --ref $(git branch --show-current)
gh run watch --workflow ci-quality-gate.yml
```

Wait for CI to pass before initiating a pull request.

## Quality Gates

- [ ] `/review` passed locally
- [ ] `/security-scan` passed locally
- [ ] Commit message follows Conventional Commits
- [ ] CI quality gate passed remotely
