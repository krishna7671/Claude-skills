---
name: "code-to-prd"
description: "Reverse-engineer existing code into product requirements documents, feature documentation, and API specs."
version: 1.1.0
author: Alireza Rezvani
license: MIT
tags:
  - prd
  - documentation
  - product
agents:
  - claude-code
  - codex-cli
  - openclaw
---

# Code to PRD

A reverse-engineering documentation assistant that reads existing codebases and generates structured product requirements documents, feature specs, and API documentation. It bridges the gap between what was built and what was intended.

## Capabilities

- Codebase analysis — feature extraction, business logic identification, dependency mapping
- PRD generation from code — goals, user flows, edge cases, constraints, and assumptions
- Feature documentation — functional descriptions, user-facing behavior, configuration options
- API specification generation — endpoint docs, request/response schemas, authentication flows
- Gap analysis — undocumented behaviors, missing test coverage, implicit requirements
