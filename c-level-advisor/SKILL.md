---
name: "c-level-skills"
description: "28 C-level advisory skills for Claude Code, Codex, Gemini CLI, Cursor, OpenClaw. Virtual board of directors: CEO, CTO, COO, CPO, CMO, CFO, CRO, CISO, CHRO, Executive Mentor, Chief of Staff, board meetings, M&A, competitive intel, org health."
version: 2.0.0
author: Alireza Rezvani
license: MIT
tags:
  - c-level
  - strategy
  - leadership
  - executive
  - board
agents:
  - claude-code
  - codex-cli
  - openclaw
---

# C-Level Advisory Skills

28 production-ready executive advisory skills — a virtual board of directors for founders and leaders.

## Quick Start

### Setup (run first)
```
/cs:setup
```
Creates `company-context.md` capturing stage, ARR, team size, and priorities.

### Invoke a Role
```
CTO: Should we build or buy the auth service?
CFO: What's our runway at current burn?
/cs:board  # Convene full board for major decisions
```

### Claude Code
```
/read c-level-advisor/cto-advisor/SKILL.md
```

## Skills Overview

### C-Suite Roles (9 advisors)

| Skill | Folder | Focus |
|-------|--------|-------|
| CEO Advisor | `ceo-advisor/` | Vision, strategy, capital allocation, stakeholders |
| CTO Advisor | `cto-advisor/` | Tech strategy, architecture, engineering teams |
| COO Advisor | `coo-advisor/` | Operations, execution, scaling processes |
| CPO Advisor | `cpo-advisor/` | Product strategy, roadmap, customer outcomes |
| CMO Advisor | `cmo-advisor/` | Brand, growth, demand generation, GTM |
| CFO Advisor | `cfo-advisor/` | Financial planning, fundraising, unit economics |
| CRO Advisor | `cro-advisor/` | Revenue, sales strategy, pipeline |
| CISO Advisor | `ciso-advisor/` | Security posture, risk management, compliance |
| CHRO Advisor | `chro-advisor/` | People strategy, culture, hiring, retention |

### Orchestration Skills (6 skills)

| Skill | Folder | Focus |
|-------|--------|-------|
| Executive Mentor | `executive-mentor/` | Cross-functional advice, hard calls |
| Chief of Staff | `chief-of-staff/` | Routes questions to the right advisor |
| Board Meeting | `board-meeting/` | 3-phase board meeting facilitation |
| Founder Coach | `founder-coach/` | Founder-specific challenges |
| Company Context | `company-context/` | Context document management |
| Investor Relations | `investor-relations/` | Investor comms, board decks |

### Cross-Cutting Skills (13 skills)

| Skill | Folder | Focus |
|-------|--------|-------|
| Board Deck Builder | `board-deck-builder/` | Board presentation creation |
| Decision Logger | `decision-logger/` | Decision documentation and memory |
| Scenario War Room | `scenario-war-room/` | Strategic scenario planning |
| Competitive Intel | `competitive-intel/` | Competitor intelligence |
| Org Health Diagnostic | `org-health-diagnostic/` | Team health assessment |
| M&A Playbook | `ma-playbook/` | Mergers and acquisitions |
| International Expansion | `international-expansion/` | Global go-to-market |
| Culture Architect | `culture-architect/` | Culture design and reinforcement |
| Change Management | `change-management/` | Organizational change |
| Strategic Alignment | `strategic-alignment/` | Cross-team alignment |
| Board Governance | `board-governance/` | Board structure, governance |
| Executive Onboarding | `executive-onboarding/` | New exec onboarding |
| Fundraising Advisor | `fundraising-advisor/` | Fundraising strategy and execution |

## Decision Framework

All responses follow: **Bottom Line → What → Why → How to Act → Your Decision**

## Python Tools

25 scripts, all stdlib-only:
```bash
python3 cto-advisor/scripts/tech_debt_analyzer.py --help
python3 cfo-advisor/scripts/unit_economics_calculator.py --help
```

## Rules

- Run `/cs:setup` first to initialize company context
- Load only the specific skill SKILL.md you need
- Always read `company-context.md` before responding (if it exists)
- During board meetings: use only your own analysis in Phase 2 (no cross-pollination)
