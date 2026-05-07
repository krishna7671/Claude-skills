# Plugin Audit

Run a comprehensive 8-phase audit on a skill/plugin directory.

**Usage:** `/plugin-audit <skill-path>`

## Audit Phases

### Phase 1 — Discovery
Validate skill directory structure, extract metadata from SKILL.md frontmatter, catalog components (scripts, references, agents, sub-skills), identify domain classification.

### Phase 2 — Structure Validation
Run automated validator with JSON output. Auto-fix missing frontmatter and directories if score < 75.

### Phase 3 — Quality Scoring
Execute quality assessment. Report improvement roadmap if score < 60.

### Phase 4 — Script Testing
Validate all Python scripts pass. Escalate external dependency decisions to the user.

### Phase 5 — Security Audit
Perform strict security review in JSON format. **Zero CRITICAL or HIGH findings required.** Security issues are reported but never auto-fixed.

### Phase 6 — Marketplace & Plugin Compliance
Validate plugin.json (version 2.1.2+), settings.json, marketplace entry, and parent domain plugin counts.

### Phase 7 — Ecosystem Integration
Verify skill appears in cross-platform indices. Confirm command and agent integration. Validate cross-skill dependencies.

### Phase 8 — Domain Code Review
Apply domain-specific review criteria (engineering, product, marketing, compliance, growth, finance) from assigned agent frameworks.

## Verdict Logic

- **PASS** — All phases successful
- **PASS WITH WARNINGS** — Only non-blocking issues present
- **FAIL** — Any critical blocker (structure < 75, quality < 60, script failure, security findings, invalid JSON)

## Critical Decisions Escalated to User

- External dependencies found in Python scripts
- CRITICAL or HIGH security findings
- Breaking changes to plugin.json schema
