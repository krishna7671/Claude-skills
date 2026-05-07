---
name: "codebase-onboarding"
description: "Generate developer onboarding guides with architecture overviews, setup instructions, and coding standards."
version: 1.1.0
author: Alireza Rezvani
license: MIT
tags:
  - onboarding
  - documentation
agents:
  - claude-code
  - codex-cli
  - openclaw
---

# Codebase Onboarding

Accelerate new developer ramp-up by auto-generating onboarding guides from the codebase itself. Covers architecture, local setup, testing workflows, and team conventions.

## Capabilities

- Produce architecture overview with component relationships and data flows
- Write step-by-step local development setup instructions
- Document coding standards, branching strategy, and PR conventions
- Identify and explain key entry points, config files, and environment variables
- Generate a "first tasks" checklist to guide a new hire's first week

## Usage

```
"Generate an onboarding guide for a new backend engineer joining this repository."
```
