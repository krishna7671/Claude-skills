---
name: "finance-skills"
description: "3 finance skills for Claude Code, Codex, Gemini CLI, Cursor, OpenClaw. Financial analyst (DCF, ratio analysis, forecasting), SaaS metrics coach (ARR/MRR, churn, CAC/LTV), business investment advisor."
version: 1.0.0
author: Alireza Rezvani
license: MIT
tags:
  - finance
  - saas-metrics
  - valuation
  - forecasting
  - investment
agents:
  - claude-code
  - codex-cli
  - openclaw
---

# Finance Skills

3 production-ready financial analysis skills for strategic decision-making.

## Quick Start

### Claude Code
```
/read finance/financial-analyst/SKILL.md
```

### Codex CLI
```bash
npx agent-skills-cli add alirezarezvani/claude-skills/finance
```

## Skills Overview

| Skill | Folder | Focus |
|-------|--------|-------|
| Financial Analyst | `financial-analyst/` | Ratio analysis, DCF valuation, budget variance, rolling forecasts |
| SaaS Metrics Coach | `saas-metrics-coach/` | ARR, MRR, churn, CAC, LTV, NRR, Quick Ratio, 12-month projections |
| Business Investment Advisor | `business-investment-advisor/` | Investment evaluation, due diligence |

## Python Tools

7 scripts, all stdlib-only:
```bash
python3 financial-analyst/scripts/ratio_calculator.py --help
python3 financial-analyst/scripts/dcf_valuation.py --help
python3 financial-analyst/scripts/budget_variance_analyzer.py --help
python3 financial-analyst/scripts/forecast_builder.py --help
python3 saas-metrics-coach/scripts/saas_metrics_dashboard.py --help
```

## Rules

- Load only the specific skill SKILL.md you need
- Validate financial outputs against source data
