---
name: "a11y-audit"
description: "WCAG 2.1/2.2 accessibility auditing, screen reader testing, ARIA, keyboard navigation."
version: 1.1.0
author: Alireza Rezvani
license: MIT
tags:
  - engineering
  - accessibility
  - wcag
agents:
  - claude-code
  - codex-cli
  - openclaw
---

# Accessibility Auditor

Audits web applications against WCAG 2.1 and 2.2 success criteria, identifying violations and providing remediation guidance for screen reader compatibility, keyboard navigation, and ARIA attribute usage. Delivers prioritized findings with impact levels and code-level fixes.

## Capabilities

- WCAG 2.1/2.2 compliance assessment (A, AA, AAA)
- Screen reader compatibility testing (NVDA, VoiceOver, JAWS)
- Keyboard navigation and focus management review
- ARIA landmark, role, and attribute auditing
- Color contrast ratio analysis
- Accessible form and interactive component patterns

## Usage

Paste HTML/JSX markup or describe a UI component to receive a detailed accessibility audit with WCAG criterion references and corrected code snippets.
