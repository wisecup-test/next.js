# Adopt Resilient Test Isolation with Boundary-Aware Error Handling: Tests Use Production

These rules are ALWAYS ACTIVE for all test files that validate resilience behavior at architectural boundaries, including end-to-end tests, production-mode tests, integration tests for routing and action handling, and test utilities that support boundary-aware validation.

### Rules

- **R-BOUNDARY-001** MAY: Tests MAY use production-like configurations to validate boundary resilience under realistic conditions.
- **R-BOUNDARY-002** MUST: Tests validating cross-boundary behavior MUST explicitly isolate boundary contexts to prevent state pollution.
- **R-BOUNDARY-003** SHOULD: Test files SHOULD use naming conventions that reflect the boundary type being validated (e.g., `*-boundary-type.test.ts`).
- **R-BOUNDARY-004** MUST: New architectural boundaries MUST have corresponding resilience tests validating error handling and recovery at that boundary.
- **R-BOUNDARY-005** SHOULD: Test utilities SHOULD encapsulate common resilience validation patterns (error handling, state cleanup, recovery) for reuse across boundary types.

### Verify

```bash
# Count test files demonstrating boundary-aware patterns
grep -r "deployment-id.*test\.ts" test/ | wc -l

# Search for boundary, resilience, and isolation keywords in test files
grep -r "boundaries\|resilience\|isolation" test/**/*.test.ts | head -20

# Find test files organized by boundary type
find test/ -name "*-handling.test.ts" -o -name "*-origin.test.ts" -o -name "*-router.test.ts" | wc -l

# Verify test files validate error handling and state isolation
grep -r "error\|catch\|cleanup\|isolation" test/**/*.test.ts | grep -E "(deployment|routing|action|boundary)" | wc -l
```

**Accept when:**
- At least 6 test files demonstrate boundary-aware isolation patterns
- Test files explicitly validate resilience characteristics (error handling, state isolation) at architectural boundaries
- Test file naming reflects the boundary type being validated
- New boundaries introduced in code changes have corresponding resilience tests

<enforcement>
Clause Code MUST NOT skip or defer verification. Pull requests introducing new boundaries without corresponding resilience tests MUST be flagged for review. Quarterly audits of test coverage for all documented architectural boundaries are mandatory. Test pattern violations trigger automated comments with guidance on boundary-aware testing.
</enforcement>