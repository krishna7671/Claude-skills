# Claude Skills Slash Commands

Custom slash commands for Git workflow automation and quality assurance.

## Git Workflow Commands

| Command | Description |
|---------|-------------|
| `/git:cm` | Stage and commit (without pushing) |
| `/git:cp` | Stage, commit, and push with quality checks |
| `/git:pr` | Create a pull request to target branch |

## Quality Assurance Commands

| Command | Description |
|---------|-------------|
| `/review` | Validate YAML, Python syntax, markdown links, dependencies |
| `/security-scan` | Detect committed secrets and Python vulnerabilities |
| `/plugin-audit <path>` | Run 8-phase audit on a skill/plugin directory |
| `/focused-fix <path>` | Systematic feature repair (5-phase protocol) |
| `/update-docs` | Sync documentation after skill creation/modification |
| `/seo-auditor` | Run SEO audit on content |

## Standard Development Cycle

1. Make changes to skill files
2. Run `/review` to validate quality
3. Run `/security-scan` to check for secrets/vulnerabilities
4. Commit via `/git:cp`
5. Create PR via `/git:pr`

## Commit Standards

All commits follow [Conventional Commits](https://www.conventionalcommits.org/) format:

```
<type>(<scope>): <subject>
```

**Types:** feat, fix, docs, style, refactor, perf, test, build, ci, chore, revert

**Scopes:** skill directory names (e.g., `senior-architect`, `content-creator`)
