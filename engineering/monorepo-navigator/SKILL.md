---
name: "monorepo-navigator"
description: "Configure and optimize Nx or Turborepo monorepos with dependency graphs, affected commands, and build caching."
version: 1.1.0
author: Alireza Rezvani
license: MIT
tags:
  - monorepo
  - tooling
  - devops
agents:
  - claude-code
  - codex-cli
  - openclaw
---

# Monorepo Navigator

Set up and tune monorepo tooling to keep large codebases fast and maintainable. Covers workspace structure, task orchestration, and remote caching.

## Capabilities

- Scaffold Nx or Turborepo workspace configuration from scratch
- Define project graph and implicit/explicit dependency declarations
- Configure `affected` commands to run only impacted tests and builds
- Set up remote caching (Nx Cloud, Turborepo Remote Cache, self-hosted)
- Establish code ownership boundaries and shared library conventions

## Usage

```
"Set up Turborepo for our monorepo with apps/api, apps/web, and packages/ui — include remote caching."
```
