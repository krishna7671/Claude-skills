---
name: "helm-chart-builder"
description: "Create Kubernetes Helm charts with values templating, chart testing, and Artifact Hub publishing."
version: 1.1.0
author: Alireza Rezvani
license: MIT
tags:
  - kubernetes
  - helm
  - devops
agents:
  - claude-code
  - codex-cli
  - openclaw
---

# Helm Chart Builder

Scaffold and refine Helm charts for Kubernetes workloads. Covers chart structure, values abstraction, linting, testing, and registry publishing.

## Capabilities

- Generate Helm chart skeletons for Deployments, StatefulSets, Jobs, and CronJobs
- Design `values.yaml` hierarchies for multi-environment configuration
- Write `_helpers.tpl` templates for DRY, maintainable charts
- Configure `helm lint`, `helm unittest`, and ct (chart-testing) pipelines
- Prepare `Chart.yaml` and `artifacthub.io` annotations for publishing

## Usage

```
"Create a Helm chart for a Node.js microservice with configurable replicas, ingress, and HPA."
```
