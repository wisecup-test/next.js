# Adopt Resilient Test Isolation with Boundary-Aware Error Handling: Test Utilities Provide

These rules are ALWAYS ACTIVE for all test files and test utilities that validate behavior at architectural boundaries (deployment contexts, routing boundaries, action origins) in end-to-end, production-mode, and integration test scenarios.

### Rules

- **R-RESILIENCE-001** SHOULD: Test utilities SHOULD provide boundary-specific helpers that encapsulate resilience validation logic.
- **R-RESILIENCE-002** SHOULD: Test files SHOULD use clear naming conventions reflecting the boundary type being validated (e.g., `*-boundary-type.test.ts`, `*-handling.test.ts`, `*-origin.test.ts`, `*-router.test.ts`).
- **R-RESILIENCE-003** SHOULD: Test suites SHOULD explicitly validate resilience characteristics (error handling, state isolation, recovery) at architectural boundaries.
- **R-RESILIENCE-004** SHOULD: Boundary-specific test utilities SHOULD encapsulate common resilience validation patterns to reduce duplication and improve maintainability.
- **R-RESILIENCE-005** SHOULD: Test fixtures or factories SHOULD be used to create consistent boundary contexts across test suites.
- **R-RESILIENCE-006** MUST: New architectural boundaries introduced in code changes MUST have corresponding resilience tests before merge.

### Verify

```bash
# Count test files demonstrating boundary-aware patterns
grep -r "deployment-id.*test\.ts" test/ | wc -l

# Search for boundary, resilience, and isolation keywords in test files
grep -r "boundaries\|resilience\|isolation" test/**/*.test.ts | head -20

# Find test files with boundary-type naming conventions
find test/ -name "*-handling.test.ts" -o -name "*-origin.test.ts" -o -name "*-router.test.ts" | wc -l

# Verify boundary-specific test utilities exist
find test/ -name "*boundary*" -type f | head -10

# Check for test fixtures/factories supporting boundary contexts
grep -r "fixture\|factory" test/**/*.ts | grep -i boundary | head -10
```

**Accept when:**
- At least 6 test files demonstrate boundary-aware isolation patterns
- Test files explicitly validate resilience characteristics (error handling, state isolation) at architectural boundaries
- Test file naming reflects the boundary type being validated
- Boundary-specific test utilities are present and encapsulate resilience validation logic
- Test fixtures or factories create consistent boundary contexts

<enforcement>
Clause Code MUST NOT skip or defer verification. Pull requests introducing new boundaries without corresponding resilience tests MUST be flagged for review. Quarterly audits of test coverage for all documented architectural boundaries are mandatory. Test pattern violations trigger automated comments with guidance on boundary-aware testing.
</enforcement>