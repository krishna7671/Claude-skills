---
name: "spec-to-repo"
description: "Converts product specifications to repository structure — scaffolds project files, sets up CI/CD, and generates initial codebase from a PRD."
version: 1.0.0
author: Alireza Rezvani
license: MIT
tags:
  - scaffolding
  - spec
  - prd
  - repository
  - automation
agents:
  - claude-code
  - codex-cli
  - openclaw
---

# Spec To Repo

Converts product specifications to repository structure — scaffolds project files, sets up CI/CD, and generates initial codebase from a PRD.

## Quick Start

```
/read product-team/spec-to-repo/SKILL.md
```

## Usage

Load this skill when you need to work on spec to repo tasks. Provide context about your specific situation and goals.

## Rules

- Load only this specific SKILL.md, not all skills
- Provide relevant context for best results
- Use Python tools when available for data-driven outputs
