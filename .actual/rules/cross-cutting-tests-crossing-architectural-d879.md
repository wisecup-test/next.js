# Adopt Resilient Test Isolation with Boundary-Aware Error Handling: Tests Crossing Architectural

These rules are ALWAYS ACTIVE for all test files that cross architectural boundaries (deployment contexts, routing boundaries, action origins) in the Next.js application.

### Rules

- **R-BRES-001** MUST: Tests crossing architectural boundaries MUST explicitly validate resilience characteristics (error handling, state isolation, recovery).

### Verify

```bash
# Count test files with deployment-id handling patterns
grep -r "deployment-id.*test\.ts" test/ | wc -l

# Search for boundary, resilience, and isolation patterns in test files
grep -r "boundaries\|resilience\|isolation" test/**/*.test.ts | head -20

# Find test files organized by boundary type
find test/ -name "*-handling.test.ts" -o -name "*-origin.test.ts" -o -name "*-router.test.ts" | wc -l
```

**Accept when:**
- At least 6 test files demonstrate boundary-aware isolation patterns
- Test files explicitly validate resilience characteristics (error handling, state isolation) at architectural boundaries
- Test file naming reflects the boundary type being validated

<enforcement>
Clause R-BRES-001 MUST be verified before accepting changes to test files crossing architectural boundaries. Code review checklist, CI pipeline checks, and automated pattern analysis are mandatory. Violations trigger automated comments with guidance. Exceptions require architectural review approval with documented rationale and are time-limited to 2 sprints maximum.
</enforcement>