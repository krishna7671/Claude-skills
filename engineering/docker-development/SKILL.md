---
name: "docker-development"
description: "Optimize Dockerfiles, design multi-stage builds, configure docker-compose, and scan container images for vulnerabilities."
version: 1.1.0
author: Alireza Rezvani
license: MIT
tags:
  - docker
  - containers
  - devops
agents:
  - claude-code
  - codex-cli
  - openclaw
---

# Docker Development

Build lean, secure, and reproducible container images. Covers Dockerfile best practices, multi-stage builds, compose orchestration, and image security.

## Capabilities

- Refactor Dockerfiles to minimize layer count and image size
- Design multi-stage builds to separate build and runtime environments
- Write docker-compose files for local development stacks
- Apply container security hardening (non-root user, read-only FS, capabilities)
- Integrate Trivy or Grype image scanning into CI pipelines

## Usage

```
"Optimize this Dockerfile for a Python FastAPI app and add a Trivy scan step."
```
