# Update Docs

Post-creation sync pipeline — run after creating or modifying skills, agents, or commands.

**Usage:** `/update-docs`

## Pipeline Steps

### 1. Inventory Changes
Run `git status` and classify each modification:
- New skill
- Modified skill
- New agent
- New command
- Deletion

Report findings before proceeding.

### 2. Cross-Platform Synchronization

**Codex CLI:**
- Regenerate symlinks and skills index
- Update `.codex/skills-index.json`

**Gemini CLI:**
- Update `skills-index.json` and symlinks

**OpenClaw:**
- Uses existing directory structure (no regeneration needed)

### 3. Claude Code Plugin Marketplace Updates
- Update domain-level `plugin.json` with accurate skill count
- Update root `marketplace.json`
- Verify all source paths exist

### 4. Documentation Updates

| File | What to Update |
|------|----------------|
| Root `CLAUDE.md` | Scope, structure, roadmap |
| Domain `CLAUDE.md` | Skill and tool counts |
| `README.md` | Badges and overview tables |
| `docs/index.md` | GitHub Pages content |

### 5. Verification
- Confirm identical counts across all documentation files
- Validate all referenced paths exist
- Test any new Python scripts with `--help`

### 6. Summary Report
Present changes made and prompt for commit/push confirmation.
