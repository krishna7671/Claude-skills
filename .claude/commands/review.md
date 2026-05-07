# Review Gate

Run a local review pass before pushing changes.

**Usage:** `/review`

## Steps

### 1. Workspace Preparation
Save progress and ensure a clean working tree with only intentional changes staged.

### 2. Tool Installation (first run only)
```bash
pip install yamllint==1.35.1 check-jsonschema==0.28.4 safety==3.2.4
npm install -g markdown-link-check@3.12.2
```

### 3. GitHub Workflow Validation
Lint GitHub workflows using yamllint with strict configuration and schema validation via check-jsonschema.

### 4. Python Compilation Check
Verify syntax across all skill directories:
```bash
python3 -m compileall -q <skill-dir>/scripts/
```

### 5. Markdown Verification
Sanity check README.md and SKILL.md using markdown-link-check.

### 6. Dependency Security Audit (optional)
Run safety checks against any requirements files discovered in the project.

### 7. Documentation
Summarize results. Fix any failures before continuing.

## Required Tools

| Tool | Version |
|------|---------|
| yamllint | 1.35.1 |
| check-jsonschema | 0.28.4 |
| safety | 3.2.4 |
| markdown-link-check | 3.12.2 |

## Pass Criteria

- No YAML lint errors in workflows
- All Python scripts compile without syntax errors
- No broken markdown links in documentation
- No known vulnerabilities in dependencies
