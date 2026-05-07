# Focused Fix

Systematic feature/module repair protocol.

**Usage:** `/focused-fix <feature-path>`

If no path is provided, the system prompts for clarification.

## The Five Phases (Sequential)

### Phase 1 — SCOPE
Identify all relevant files and entry points within the feature boundary.

### Phase 2 — TRACE
Map dependencies flowing both into and out of the feature across the codebase.

### Phase 3 — DIAGNOSE
Examine code, runtime behavior, tests, and logs. Assign risk labels (HIGH/MED/LOW) with supporting evidence.

**Critical Rule: No fixes before completing Phase 3. No exceptions.**

### Phase 4 — FIX
Execute repairs in priority order:
1. Dependencies
2. Types
3. Logic
4. Tests
5. Integration

Validate each step before proceeding to the next.

### Phase 5 — VERIFY
Execute comprehensive tests for the feature and dependent systems. Document all modifications.

## Escalation Policy

If fixes generate cascading problems, a **three-strike escalation policy** triggers before proceeding further. On the third cascading failure, pause and report to the user with full diagnostic context.

## Output

After completing all five phases, produce:
- Summary of root cause
- List of files modified
- Test results
- Any remaining risks or follow-up items
