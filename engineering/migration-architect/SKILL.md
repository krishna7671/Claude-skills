---
name: "migration-architect"
description: "Plan system and data migrations with phased strategies, rollback plans, and zero-downtime cut-over procedures."
version: 1.1.0
author: Alireza Rezvani
license: MIT
tags:
  - migration
  - architecture
  - planning
agents:
  - claude-code
  - codex-cli
  - openclaw
---

# Migration Architect

Design safe, reversible migration plans for legacy system modernization, database moves, and platform transitions with minimal downtime.

## Capabilities

- Choose between big-bang, strangler fig, and parallel-run migration strategies
- Plan data migration pipelines with validation and reconciliation steps
- Define feature flags and dark launch patterns for incremental cut-over
- Write rollback procedures and go/no-go decision criteria
- Produce migration runbooks and stakeholder communication templates

## Usage

```
"Design a zero-downtime migration plan from our monolith PostgreSQL to a microservices Aurora setup."
```
