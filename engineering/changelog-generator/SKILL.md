---
name: "changelog-generator"
description: "Parse git history and generate a structured CHANGELOG.md following the Keep a Changelog format."
version: 1.1.0
author: Alireza Rezvani
license: MIT
tags:
  - git
  - changelog
  - automation
agents:
  - claude-code
  - codex-cli
  - openclaw
---

# Changelog Generator

Turn raw git commit history into a clean, human-readable CHANGELOG.md. Groups entries by type (Added, Changed, Fixed, Removed) and release tag.

## Capabilities

- Parse conventional commits (`feat:`, `fix:`, `chore:`, etc.) from git log
- Group changes by semantic version tag and release date
- Produce Keep a Changelog-compliant Markdown output
- Filter noise commits (merge commits, version bumps, CI changes)
- Support monorepo scoped changelogs per package

## Usage

```bash
# Run inside a git repo, then ask:
"Generate a changelog for all commits since v1.2.0."
```
