---
name: "api-design-reviewer"
description: "Review REST and GraphQL API designs for breaking changes, OpenAPI compliance, and versioning strategy."
version: 1.1.0
author: Alireza Rezvani
license: MIT
tags:
  - api
  - design
  - review
agents:
  - claude-code
  - codex-cli
  - openclaw
---

# API Design Reviewer

Lint and critique API designs before they ship. Catches breaking changes, naming inconsistencies, missing error codes, and versioning gaps in REST and GraphQL schemas.

## Capabilities

- Validate OpenAPI 3.x / Swagger specs against best-practice rules
- Detect breaking changes between two API versions
- Check HTTP method semantics, status codes, and pagination patterns
- Review GraphQL schemas for N+1 risks and naming conventions
- Recommend versioning strategy (URI, header, content-type negotiation)

## Usage

```
Paste your OpenAPI spec or two versions of a schema:
"Review this OpenAPI spec for breaking changes vs the previous version."
```
