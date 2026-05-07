# Claude Code Skills Library — CLAUDE.md

This repository contains 173+ production-ready skills and plugins for Claude Code, organized across 9 domains.

## Repository Structure

```
.
├── engineering-team/         # 36 core engineering skills
├── engineering/              # 25 advanced engineering skills (POWERFUL tier)
├── product-team/             # 15 product skills
├── marketing-skill/          # 44 marketing skills (7 pods)
├── ra-qm-team/               # 13 regulatory & quality management skills
├── project-management/       # 8 project management skills
├── c-level-advisor/          # 28 C-level advisory skills
├── business-growth/          # 4 business & growth skills
└── finance/                  # 3 finance skills
```

Each domain has:
- `.claude-plugin/plugin.json` — plugin metadata for the marketplace
- `SKILL.md` — domain index with skill table and usage guide
- Individual skill directories, each with their own `SKILL.md`

## Marketplace Source

```
/plugin marketplace add alirezarezvani/claude-skills
```

## Using Skills

Load only the specific skill you need:

```
/read engineering-team/senior-architect/SKILL.md
/read engineering/rag-architect/SKILL.md
/read c-level-advisor/cto-advisor/SKILL.md
/read marketing-skill/seo-audit/SKILL.md
```

**Do NOT bulk-load all skills.** Load only what you need for the current task.

## Slash Commands

| Command | Description |
|---------|-------------|
| `/git:cm` | Stage and commit without pushing |
| `/git:cp` | Commit and push with quality checks |
| `/git:pr [branch]` | Create pull request |
| `/review` | Pre-push quality gate |
| `/security-scan` | Secret and vulnerability detection |
| `/plugin-audit <path>` | 8-phase skill audit |
| `/focused-fix <path>` | Systematic feature repair |
| `/update-docs` | Post-change doc sync |
| `/seo-auditor` | SEO audit |

## Development Standards

- Python scripts must use stdlib only (no pip dependencies)
- All SKILL.md files must have valid YAML frontmatter
- Commit messages follow Conventional Commits: `<type>(<scope>): <subject>`
- Run `/review` and `/security-scan` before pushing

## Adding New Skills

1. Create `<domain>/<skill-name>/SKILL.md` with required frontmatter
2. Add Python scripts to `<domain>/<skill-name>/scripts/` (stdlib only)
3. Update domain `SKILL.md` table
4. Update `.claude-plugin/plugin.json` skill count
5. Run `/update-docs` to sync all indices
6. Run `/plugin-audit <domain>/<skill-name>` to validate

## License

MIT — [Alireza Rezvani](https://alirezarezvani.com) | [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills)
