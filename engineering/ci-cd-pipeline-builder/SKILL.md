---
name: "ci-cd-pipeline-builder"
description: "Generate CI/CD pipelines for GitHub Actions, GitLab CI, and CircleCI with build, test, security scan, and deploy stages."
version: 1.1.0
author: Alireza Rezvani
license: MIT
tags:
  - ci-cd
  - devops
  - automation
agents:
  - claude-code
  - codex-cli
  - openclaw
---

# CI/CD Pipeline Builder

Scaffold production-ready CI/CD pipelines tailored to your stack and platform. Includes build, test, SAST/DAST, and multi-environment deploy stages.

## Capabilities

- Generate GitHub Actions workflows, GitLab CI YAML, or CircleCI configs
- Add security scanning stages (Trivy, Snyk, OWASP ZAP)
- Configure caching strategies for faster builds
- Set up matrix builds and parallelized test runs
- Include staging and production deploy gates with approvals

## Usage

```
"Create a GitHub Actions pipeline for a Node.js app with test, Docker build, Trivy scan, and deploy to ECS."
```
