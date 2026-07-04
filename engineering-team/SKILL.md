---
name: "engineering-skills"
description: "37 production-ready engineering skills for Claude Code, Codex, Gemini CLI, Cursor, OpenClaw. Architecture, frontend, backend, fullstack, QA, DevOps, security, AI/ML, data engineering."
version: 1.1.0
author: Alireza Rezvani
license: MIT
tags:
  - engineering
  - architecture
  - frontend
  - backend
  - devops
  - security
  - ai-ml
agents:
  - claude-code
  - codex-cli
  - openclaw
---

# Engineering Skills

37 production-ready engineering skills for software teams.

## Quick Start

### Claude Code
```
/read engineering-team/senior-architect/SKILL.md
```

### Codex CLI
```bash
npx agent-skills-cli add alirezarezvani/claude-skills/engineering-team
```

## Skills Overview

### Core Engineering (16 skills)

| Skill | Folder | Focus |
|-------|--------|-------|
| Senior Architect | `senior-architect/` | System design, architecture patterns |
| Senior Frontend | `senior-frontend/` | React, Next.js, TypeScript, Tailwind |
| Senior Backend | `senior-backend/` | API design, database optimization |
| Senior Fullstack | `senior-fullstack/` | End-to-end feature development |
| Senior QA | `senior-qa/` | Test strategy, automation, quality gates |
| Senior DevOps | `senior-devops/` | CI/CD, infrastructure, containers |
| Senior Security | `senior-security/` | AppSec, vulnerability assessment |
| Senior SecOps | `senior-secops/` | Security operations, SIEM, incident response |
| Code Reviewer | `code-reviewer/` | PR reviews, code quality |
| TDD Guide | `tdd-guide/` | Test-driven development patterns |
| Tech Stack Evaluator | `tech-stack-evaluator/` | Technology selection frameworks |
| A11y Audit | `a11y-audit/` | Accessibility auditing (WCAG) |
| Epic Design | `epic-design/` | Epic scoping, story mapping |
| Email Template Builder | `email-template-builder/` | HTML email templates |
| Google Workspace CLI | `google-workspace-cli/` | Sheets, Docs, Drive automation |
| MS365 Tenant Manager | `ms365-tenant-manager/` | Microsoft 365 administration |

### Security Suite (6 skills)

| Skill | Folder | Focus |
|-------|--------|-------|
| Adversarial Reviewer | `adversarial-reviewer/` | Hostile code review persona |
| AI Security | `ai-security/` | Prompt injection, LLM security |
| Cloud Security | `cloud-security/` | Cloud vulnerability detection |
| Incident Response | `incident-response/` | NIST IR framework |
| Red Team | `red-team/` | MITRE ATT&CK mapping |
| Threat Detection | `threat-detection/` | Hypothesis-driven hunting |

### AI/ML/Data Skills (5 skills)

| Skill | Folder | Focus |
|-------|--------|-------|
| Senior Data Scientist | `senior-data-scientist/` | Experiment design, feature engineering |
| Senior Data Engineer | `senior-data-engineer/` | Pipeline orchestration, ETL |
| Senior ML Engineer | `senior-ml-engineer/` | Model deployment, MLOps |
| Senior Prompt Engineer | `senior-prompt-engineer/` | RAG systems, agent orchestration |
| Senior Computer Vision | `senior-computer-vision/` | Model training, inference optimization |

### Specialized Tools (9 skills)

| Skill | Folder | Focus |
|-------|--------|-------|
| Playwright Pro | `playwright-pro/` | End-to-end testing (9 commands) |
| Self-Improving Agent | `self-improving-agent/` | Auto-memory curation |
| AWS Solution Architect | `aws-solution-architect/` | AWS architecture patterns |
| Azure Cloud Architect | `azure-cloud-architect/` | Azure architecture patterns |
| GCP Cloud Architect | `gcp-cloud-architect/` | GCP architecture patterns |
| Incident Commander | `incident-commander/` | Incident coordination |
| Snowflake Development | `snowflake-development/` | Snowflake SQL, data warehousing |
| Stripe Integration | `stripe-integration-expert/` | Payments, webhooks, subscriptions |
| Google Maps Scraper | `google-maps-scraper/` | Local Docker scraper, lead-list extraction |

## Python Tools

30+ scripts, all stdlib-only:
```bash
python3 senior-architect/scripts/architecture_diagram.py --help
python3 senior-qa/scripts/test_coverage_analyzer.py --help
```

## Rules

- Load only the specific skill SKILL.md you need
- Use Python tools for analysis instead of manual assessment
- Consult CLAUDE.md for implementation examples
