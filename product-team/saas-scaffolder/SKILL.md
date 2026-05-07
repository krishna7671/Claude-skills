---
name: "saas-scaffolder"
description: "SaaS application boilerplate generator for multi-tenancy, auth, Stripe billing, admin panels, and onboarding flows."
version: 1.1.0
author: Alireza Rezvani
license: MIT
tags:
  - saas
  - scaffolding
  - fullstack
agents:
  - claude-code
  - codex-cli
  - openclaw
---

# SaaS Scaffolder

A full-stack SaaS boilerplate assistant that generates production-ready application scaffolding with the core infrastructure every SaaS needs from day one. It covers architecture decisions and implementation patterns for rapid, scalable SaaS launches.

## Capabilities

- Multi-tenancy architecture — tenant isolation strategies, schema-per-tenant vs. row-level security
- Authentication and authorization — OAuth, JWT, RBAC, session management
- Stripe billing integration — subscription plans, usage billing, webhooks, customer portal
- Admin panel scaffolding — user management, impersonation, feature flags, audit logs
- Onboarding flow design — email sequences, in-app checklists, activation milestones
