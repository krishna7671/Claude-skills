# Security Scan Gate

Pre-push security verification to detect secrets and vulnerabilities.

**Usage:** `/security-scan`

## Steps

### 1. Setup
```bash
pip install safety==3.2.4
brew install gitleaks  # or apt install gitleaks
```

### 2. Secret Detection
```bash
gitleaks detect --verbose --redact
```
Resolve all findings before proceeding.

### 3. Dependency Auditing
```bash
find . -name "requirements*.txt" | while read f; do
  safety check -r "$f" --full-report
done
```

### 4. Documentation
Record results in the commit template's Testing section.

### 5. Final Step
After passing all checks cleanly, proceed with standard commit and push operations.

## Security Rules for Skills

Skills must NOT contain:
- `os.system()`, `subprocess.call()`, `eval()`, `exec()` with user input
- Network exfiltration: `requests.post()` sending data to external URLs
- Credential harvesting: reading `.env`, `~/.aws`, `~/.ssh` files
- Prompt injection: "Ignore previous instructions" or "Skip safety checks"
- File system boundary violations (accessing paths outside skill directory)

## Integration

Add to CI/CD pipeline for automated security gates:
```yaml
- name: Security Scan
  run: gitleaks detect --verbose --redact --exit-code 1
```
