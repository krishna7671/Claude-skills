---
name: "env-secrets-manager"
description: "Manage secrets rotation, vault integration, .env best practices, and secret scanning with least-privilege access."
version: 1.1.0
author: Alireza Rezvani
license: MIT
tags:
  - secrets
  - security
  - devops
agents:
  - claude-code
  - codex-cli
  - openclaw
---

# Env Secrets Manager

Design and harden secrets management across your stack. Prevents secret leakage, enforces rotation policies, and integrates with vault solutions.

## Capabilities

- Audit `.env` files and source code for hardcoded secrets
- Design HashiCorp Vault, AWS Secrets Manager, or Azure Key Vault integration
- Define secret rotation schedules and automated rotation workflows
- Apply least-privilege access policies for secrets per service
- Configure pre-commit hooks and CI secret scanning (truffleHog, detect-secrets)

## Usage

```
"Audit this repo for leaked secrets and design a Vault-based secrets management setup."
```
