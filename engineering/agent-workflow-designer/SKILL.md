---
name: "agent-workflow-designer"
description: "Design agent workflows with state machines, conditional routing, and human-in-the-loop checkpoints."
version: 1.1.0
author: Alireza Rezvani
license: MIT
tags:
  - agents
  - workflow
  - orchestration
agents:
  - claude-code
  - codex-cli
  - openclaw
---

# Agent Workflow Designer

Model complex agent workflows as explicit state machines with branching logic and approval gates. Ensures workflows are deterministic, auditable, and recoverable.

## Capabilities

- Define workflow states, transitions, and terminal conditions
- Design conditional routing based on agent output or confidence scores
- Insert human-in-the-loop review steps at critical decision points
- Handle retries, timeouts, and fallback paths
- Output workflow definitions compatible with LangGraph, Temporal, or custom runners

## Usage

```
"Design a workflow for an AI code review agent that escalates low-confidence findings to a human."
```
