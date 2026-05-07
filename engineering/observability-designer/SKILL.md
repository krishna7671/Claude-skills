---
name: "observability-designer"
description: "Design SLOs, alerting rules, Grafana dashboards, distributed tracing, and log aggregation for production systems."
version: 1.1.0
author: Alireza Rezvani
license: MIT
tags:
  - observability
  - monitoring
  - sre
agents:
  - claude-code
  - codex-cli
  - openclaw
---

# Observability Designer

Build a full observability stack from metrics to traces to logs. Follows SRE principles to define meaningful SLOs and actionable alerts.

## Capabilities

- Define SLIs, SLOs, and error budgets aligned to business objectives
- Write Prometheus alerting rules with proper severity and routing
- Design Grafana dashboards for golden signals (latency, traffic, errors, saturation)
- Configure OpenTelemetry instrumentation and trace sampling strategies
- Set up log aggregation pipelines (Loki, Elasticsearch, CloudWatch)

## Usage

```
"Design an observability setup for our payment service: SLOs, Prometheus alerts, and a Grafana dashboard."
```
