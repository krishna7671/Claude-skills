---
name: "dependency-auditor"
description: "Scan npm, pip, go, and cargo dependencies for CVEs, license violations, and outdated packages; generate SBOMs."
version: 1.1.0
author: Alireza Rezvani
license: MIT
tags:
  - security
  - dependencies
  - audit
agents:
  - claude-code
  - codex-cli
  - openclaw
---

# Dependency Auditor

Audit your dependency graph for security vulnerabilities, problematic licenses, and stale packages across all major ecosystems.

## Capabilities

- Scan `package.json`, `requirements.txt`, `go.mod`, `Cargo.toml` for known CVEs
- Flag dependencies with incompatible licenses (GPL in proprietary projects, etc.)
- Identify outdated packages and recommend safe upgrade paths
- Generate CycloneDX or SPDX Software Bill of Materials (SBOM)
- Prioritize findings by CVSS score and transitive exposure

## Usage

```
"Run a full dependency audit on this Python project and generate an SBOM."
```
