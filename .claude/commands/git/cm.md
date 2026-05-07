# Git Commit (No Push)

Stage changes and create a conventional commit without pushing.

**Usage:** `/git:cm`

## Steps

### 1. Review Changes
```bash
git status --short
git diff --stat
```
Verify no sensitive information (API keys, passwords, `.env` files) is staged.

### 2. Stage Intentionally
```bash
git add path/to/specific/file
```
Avoid `git add .` — stage files individually to prevent accidentally including generated or sensitive files.

### 3. Craft Commit Message

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <subject under 72 chars>

[optional body]
[optional footer]
```

**Types:** feat, fix, docs, style, refactor, perf, test, build, ci, chore, revert

**Scope examples:** `senior-architect`, `content-creator`, `plugin-audit`, `engineering-team`

### 4. Commit
```bash
git commit
```
Use `.github/commit-template.txt` if available for structured context blocks (Testing / Reviewers).

### 5. Verify
```bash
git log -1 --stat
```
Preserve the commit hash for reference.

**Note:** Push is deferred — use `/git:cp` when ready to push.
