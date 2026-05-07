---
name: "database-designer"
description: "Design database schemas, plan migrations, define indexing strategies, and optimize queries."
version: 1.1.0
author: Alireza Rezvani
license: MIT
tags:
  - database
  - schema
  - design
agents:
  - claude-code
  - codex-cli
  - openclaw
---

# Database Designer

Design relational and NoSQL database schemas from domain requirements. Covers entity modeling, migration sequencing, index planning, and query tuning.

## Capabilities

- Translate domain models into normalized relational schemas
- Plan incremental migration scripts with up/down operations
- Recommend indexes based on access patterns and query plans
- Identify denormalization opportunities for read-heavy workloads
- Review existing schemas for performance and integrity issues

## Usage

```
"Design a PostgreSQL schema for a multi-tenant SaaS billing system with usage-based pricing."
```
