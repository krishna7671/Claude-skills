---
name: "self-improving-agent"
description: "Auto-memory curation — promotes patterns from MEMORY.md to CLAUDE.md and extracts proven skills."
version: 1.1.0
author: Alireza Rezvani
license: MIT
tags:
  - engineering
  - memory
  - agent
agents:
  - claude-code
  - codex-cli
  - openclaw
---

# Self-Improving Agent

Reviews accumulated memory entries in MEMORY.md, identifies promotion-worthy patterns, and escalates proven heuristics into CLAUDE.md or `.claude/rules/` for persistent use. Extracts high-value patterns into reusable skills to continuously improve agent performance over time.

## Capabilities

- Memory review and promotion candidate identification (`/si:review`)
- Pattern promotion to CLAUDE.md or rules directory (`/si:promote`)
- Skill extraction from proven patterns (`/si:extract`)
- Memory status and health reporting (`/si:status`)
- Manual memory recording (`/si:remember`)
- Curation of stale or redundant memory entries

## Usage

Run `/si:review` to see promotion candidates, then `/si:promote` to escalate high-confidence patterns to persistent agent rules.
