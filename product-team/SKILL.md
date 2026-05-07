---
name: "product-skills"
description: "14 production-ready product skills for Claude Code, Codex, Gemini CLI, Cursor, OpenClaw. Product management, UX research, design systems, competitive intelligence, landing pages, SaaS scaffolding."
version: 1.1.0
author: Alireza Rezvani
license: MIT
tags:
  - product
  - product-management
  - ux
  - design
  - agile
agents:
  - claude-code
  - codex-cli
  - openclaw
---

# Product Skills

14 production-ready product skills for product managers, designers, and founders.

## Quick Start

### Claude Code
```
/read product-team/product-manager-toolkit/SKILL.md
```

### Codex CLI
```bash
npx agent-skills-cli add alirezarezvani/claude-skills/product-team
```

## Skills Overview

| Skill | Folder | Focus |
|-------|--------|-------|
| Product Manager Toolkit | `product-manager-toolkit/` | RICE prioritization, customer discovery, PRDs |
| Agile Product Owner | `agile-product-owner/` | User stories, sprint planning, backlog grooming |
| Product Strategist | `product-strategist/` | OKR frameworks, market evaluation |
| Product Discovery | `product-discovery/` | User research, problem validation |
| Product Analytics | `product-analytics/` | Metrics, dashboards, funnel analysis |
| Experiment Designer | `experiment-designer/` | A/B test design, statistical significance |
| UX Researcher Designer | `ux-researcher-designer/` | Personas, journey mapping, usability tests |
| UI Design System | `ui-design-system/` | Component libraries, responsive design |
| Competitive Teardown | `competitive-teardown/` | Systematic competitor analysis |
| Landing Page Generator | `landing-page-generator/` | High-converting landing page creation |
| SaaS Scaffolder | `saas-scaffolder/` | SaaS boilerplate and architecture |
| Roadmap Communicator | `roadmap-communicator/` | Roadmap presentation and stakeholder comms |
| Code to PRD | `code-to-prd/` | Reverse-engineer code into product requirements |
| Research Summarizer | `research-summarizer/` | User research synthesis |
| Spec to Repo | `spec-to-repo/` | Convert product specs to repository scaffolding |

## Python Tools

10 scripts, all stdlib-only:
```bash
python3 product-manager-toolkit/scripts/rice_prioritizer.py --help
python3 product-strategist/scripts/okr_cascade_generator.py --help
```

## Rules

- Load only the specific skill SKILL.md you need
- Use Python tools for scoring and prioritization, not manual estimates
