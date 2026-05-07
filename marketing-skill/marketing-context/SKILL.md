---
name: "marketing-context"
description: "Marketing context router — loads company context, brand voice, ICP, and routes to the right specialist marketing skill for each task."
version: 1.0.0
author: Alireza Rezvani
license: MIT
tags:
  - context
  - routing
  - brand-voice
  - icp
agents:
  - claude-code
  - codex-cli
  - openclaw
---

# Marketing Context

Marketing context router — loads company context, brand voice, ICP, and routes to the right specialist marketing skill for each task.

## Quick Start

```
/read marketing-skill/marketing-context/SKILL.md
```

## Usage

Load this skill when you need to work on marketing context tasks. Provide context about your specific situation and goals.

## Rules

- Load only this specific SKILL.md, not all skills
- Provide relevant context for best results
- Use Python tools when available for data-driven outputs
