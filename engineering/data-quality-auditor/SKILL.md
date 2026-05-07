---
name: "data-quality-auditor"
description: "Audit datasets for completeness, consistency, accuracy, and anomalies using data profiling techniques."
version: 1.1.0
author: Alireza Rezvani
license: MIT
tags:
  - data
  - quality
  - validation
agents:
  - claude-code
  - codex-cli
  - openclaw
---

# Data Quality Auditor

Systematically evaluate dataset health across the core data quality dimensions. Surfaces issues before they reach production pipelines or ML models.

## Capabilities

- Profile columns for null rates, cardinality, distribution, and outliers
- Check referential integrity and consistency across related tables
- Detect duplicates, format violations, and out-of-range values
- Run statistical anomaly detection on numeric and temporal fields
- Generate a data quality report with severity ratings and remediation steps

## Usage

```
"Audit this CSV dataset for quality issues before we load it into the data warehouse."
```
