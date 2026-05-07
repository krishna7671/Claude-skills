---
name: "git-worktree-manager"
description: "Manage git worktrees for parallel branch workflows, multi-context development, and branch isolation."
version: 1.1.0
author: Alireza Rezvani
license: MIT
tags:
  - git
  - workflow
  - branching
agents:
  - claude-code
  - codex-cli
  - openclaw
---

# Git Worktree Manager

Use git worktrees to work on multiple branches simultaneously without stashing or switching contexts. Ideal for parallel feature development and hotfix workflows.

## Capabilities

- Create and remove worktrees for feature branches, hotfixes, and experiments
- Design directory conventions for multi-worktree repos
- Manage shared vs. isolated dependencies across worktrees
- Script worktree creation with branch setup and environment prep
- Explain worktree lifecycle: creation, sync, pruning, and cleanup

## Usage

```
"Set up a worktree workflow so I can develop feature/auth in parallel with a hotfix branch."
```
