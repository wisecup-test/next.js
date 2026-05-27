# Adopt Resilient Test Isolation with Boundary-Aware Error Handling: Tests Not Share

These rules are ALWAYS ACTIVE for all test files that validate behavior at architectural boundaries (deployment contexts, routing boundaries, action origins) in end-to-end, production-mode, and integration test suites.

### Rules

- **R-BOUNDARY-001** MUST: Tests MUST NOT share state across boundary contexts without explicit cleanup mechanisms.

### Verify

```bash
# Count test files demonstrating boundary-aware patterns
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
Clause R-BOUNDARY-001 MUST be verified during code review for all changes affecting architectural boundaries. CI pipeline checks MUST validate test coverage of boundary scenarios. Violations trigger automated comments with guidance on boundary-aware testing. Exceptions require architectural review approval with documented rationale and are time-limited to 2 sprints maximum.
</enforcement>