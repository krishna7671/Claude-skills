---
name: "database-schema-designer"
description: "Create entity-relationship diagrams, apply normalization rules, and design constraints for relational databases."
version: 1.1.0
author: Alireza Rezvani
license: MIT
tags:
  - database
  - erd
  - schema
agents:
  - claude-code
  - codex-cli
  - openclaw
---

# Database Schema Designer

Produce rigorous ERDs and DDL from business requirements. Applies normalization theory (1NF through BCNF) and designs integrity constraints.

## Capabilities

- Generate Mermaid or PlantUML ERDs from natural-language requirements
- Apply 1NF, 2NF, 3NF, and BCNF normalization with rationale
- Select appropriate data types for correctness and storage efficiency
- Define primary keys, foreign keys, unique, and check constraints
- Identify junction tables, inheritance patterns, and polymorphic associations

## Usage

```
"Design a normalized ERD for an e-commerce platform with products, orders, and inventory."
```
