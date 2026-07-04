# Claude Code Skills & Plugins Library

> 234+ production-ready skills and plugins for Claude Code and 10 other AI coding tools.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Skills](https://img.shields.io/badge/skills-234+-blue)](https://github.com/alirezarezvani/claude-skills)
[![Platforms](https://img.shields.io/badge/platforms-11-green)](https://github.com/alirezarezvani/claude-skills)

## Marketplace Source

This repository mirrors the [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) marketplace.

```
/plugin marketplace add alirezarezvani/claude-skills
```

## Installed Skill Bundles

| Bundle | Skills | Domain |
|--------|--------|--------|
| `engineering-skills` | 37 | Core engineering: architecture, frontend, backend, QA, DevOps, security, AI/ML |
| `engineering-advanced-skills` | 25 | Advanced: agents, RAG, MCP, CI/CD, database design, observability |
| `product-skills` | 14 | Product management, UX research, design systems, SaaS scaffolding |
| `marketing-skills` | 44 | Content, SEO, CRO, channels, growth, intelligence, sales enablement |
| `ra-qm-skills` | 12 | Regulatory affairs & quality management (ISO 13485, MDR, FDA, GDPR) |
| `pm-skills` | 6 | Project management: senior PM, scrum master, Jira/Confluence, Atlassian |
| `c-level-skills` | 28 | Full C-suite advisory: CEO, CTO, COO, CPO, CMO, CFO, CRO, CISO, CHRO |
| `business-growth-skills` | 4 | Customer success, sales engineering, revenue ops, contracts |
| `finance-skills` | 3 | Financial analyst, SaaS metrics coach, business investment advisor |

## Quick Install

```
# Install by domain
/plugin install engineering-skills@claude-code-skills          # 37 core engineering
/plugin install engineering-advanced-skills@claude-code-skills  # 25 POWERFUL-tier
/plugin install product-skills@claude-code-skills               # 14 product skills
/plugin install marketing-skills@claude-code-skills             # 44 marketing skills
/plugin install ra-qm-skills@claude-code-skills                 # 12 regulatory/quality
/plugin install pm-skills@claude-code-skills                    # 6 project management
/plugin install c-level-skills@claude-code-skills               # 28 C-level advisory
/plugin install business-growth-skills@claude-code-skills       # 4 business & growth
/plugin install finance-skills@claude-code-skills               # 3 finance skills

# Or install individual skills
/plugin install skill-security-auditor@claude-code-skills       # Security scanner
/plugin install playwright-pro@claude-code-skills               # Playwright testing
/plugin install self-improving-agent@claude-code-skills         # Auto-memory curation
/plugin install content-creator@claude-code-skills              # Content creation
```

## Directory Structure

```
.
├── .claude/                          # Claude Code configuration
│   └── commands/                     # Slash commands
│       ├── git/                      # Git workflow commands
│       ├── plugin-audit.md           # 8-phase plugin audit
│       ├── review.md                 # Pre-push review gate
│       ├── security-scan.md          # Security validation
│       ├── focused-fix.md            # Feature repair protocol
│       ├── update-docs.md            # Doc sync pipeline
│       └── seo-auditor.md            # SEO audit command
├── engineering-team/                 # 37 core engineering skills
├── engineering/                      # 25 advanced engineering skills
├── product-team/                     # 14 product skills
├── marketing-skill/                  # 44 marketing skills
├── ra-qm-team/                       # 12 regulatory/QM skills
├── project-management/               # 6 project management skills
├── c-level-advisor/                  # 28 C-level advisory skills
├── business-growth/                  # 4 business & growth skills
└── finance/                          # 3 finance skills
```

## Features

- **305 Python CLI tools** — all stdlib-only, zero external dependencies
- **11 supported platforms** — Claude Code, Cursor, Aider, Windsurf, Kilo Code, OpenCode, Augment, Antigravity, OpenClaw, Codex CLI, Gemini CLI
- **Security auditor** — scan skills before installation for malicious code
- **Personas** — pre-configured agent identities (Startup CTO, Growth Marketer, Solo Founder)
- **Orchestration** — multi-agent coordination protocols

## Using Skills

```
/read engineering-team/senior-architect/SKILL.md
/read engineering/rag-architect/SKILL.md
/read c-level-advisor/cto-advisor/SKILL.md
```

Load only the specific skill you need — don't bulk-load all skills at once.

## License

MIT — authored by [Alireza Rezvani](https://alirezarezvani.com)
