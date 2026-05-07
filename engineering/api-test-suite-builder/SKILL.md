---
name: "api-test-suite-builder"
description: "Generate comprehensive API test suites covering contract tests, load tests, and mutation testing from an OpenAPI spec."
version: 1.1.0
author: Alireza Rezvani
license: MIT
tags:
  - api
  - testing
  - automation
agents:
  - claude-code
  - codex-cli
  - openclaw
---

# API Test Suite Builder

Generate ready-to-run API tests from an OpenAPI spec or existing endpoints. Covers happy paths, edge cases, contract validation, and load scenarios.

## Capabilities

- Generate Pytest / Jest / Postman collections from OpenAPI specs
- Build Pact contract tests for consumer-driven contract testing
- Create k6 or Locust load test scripts with realistic traffic profiles
- Produce mutation tests to verify validation and error handling
- Output CI-ready test configurations with coverage thresholds

## Usage

```
"Generate a full test suite for this OpenAPI spec, including contract tests and a k6 load test."
```
