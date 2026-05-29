# Adopt Resilient Test Isolation with Boundary-Aware Error Handling: Test File Naming

These rules are ALWAYS ACTIVE for end-to-end tests, production-mode tests, integration tests for routing and action handling, and test utilities that support boundary-aware validation across architectural boundaries.

### Rules

- **R-BOUNDARY-001** SHOULD: Test file naming SHOULD reflect the boundary type being validated (e.g., deployment-id-handling, action-in-pages-router).

### Verify

```bash
# Count test files with deployment-id pattern
grep -r "deployment-id.*test\.ts" test/ | wc -l

# Search for boundary, resilience, and isolation keywords in test files
grep -r "boundaries\|resilience\|isolation" test/**/*.test.ts | head -20

# Find test files organized by boundary type
find test/ -name "*-handling.test.ts" -o -name "*-origin.test.ts" -o -name "*-router.test.ts" | wc -l
```

**Accept when:**
- At least 6 test files demonstrate boundary-aware isolation patterns
- Test files explicitly validate resilience characteristics (error handling, state isolation) at architectural boundaries
- Test file naming reflects the boundary type being validated

<enforcement>
Claude Code MUST NOT skip or defer verification. All test files affecting architectural boundaries MUST follow boundary-aware naming conventions and include explicit resilience validation. Code review checklist MUST require boundary resilience tests for changes affecting architectural boundaries. CI pipeline MUST check for test coverage of boundary scenarios. Violations trigger automated comments with guidance on boundary-aware testing patterns.
</enforcement>