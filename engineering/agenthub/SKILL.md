---
name: "agenthub"
description: "Manage an agent registry, route requests to the right agents, and coordinate skill discovery across a multi-agent hub."
version: 1.1.0
author: Alireza Rezvani
license: MIT
tags:
  - agents
  - hub
  - management
agents:
  - claude-code
  - codex-cli
  - openclaw
---

# AgentHub

Centralize agent registration, capability indexing, and request routing across a fleet of agents. Enables dynamic skill discovery and load-aware dispatch.

## Capabilities

- Maintain an agent registry with capabilities, versions, and health status
- Route incoming tasks to the best-fit agent based on skill tags
- Implement skill discovery protocols for dynamic agent enrollment
- Monitor agent utilization and surface bottlenecks
- Generate hub configuration files and routing rule sets

## Usage

```
"Set up an AgentHub that routes code review tasks to the PR Review Expert and security tasks to the Dependency Auditor."
```
