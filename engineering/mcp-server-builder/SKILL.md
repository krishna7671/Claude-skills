---
name: "mcp-server-builder"
description: "Build Model Context Protocol servers with tool schemas, resource handlers, and prompt templates."
version: 1.1.0
author: Alireza Rezvani
license: MIT
tags:
  - mcp
  - tools
  - integration
agents:
  - claude-code
  - codex-cli
  - openclaw
---

# MCP Server Builder

Scaffold and implement MCP (Model Context Protocol) servers that expose tools, resources, and prompt templates to AI agents.

## Capabilities

- Generate MCP server boilerplate in Python (FastMCP) or TypeScript
- Define tool schemas with accurate input/output JSON Schema types
- Implement resource handlers for file, database, and API resources
- Create reusable prompt templates with argument injection
- Write transport configuration (stdio, SSE) and client registration

## Usage

```
"Build an MCP server that exposes tools to query our PostgreSQL database and read from S3."
```
