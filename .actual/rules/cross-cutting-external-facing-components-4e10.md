# Standardize Public API Contract Design with Type-Safe Export Patterns: External Facing Components

These rules are ALWAYS ACTIVE for all REST API endpoints under pages/api/ or app/api/ directories, React components exported from public-facing packages or modules, third-party integration adapters and SDK wrappers, server actions and route handlers exposed to external consumers, and GraphQL schemas and resolvers serving external clients.

### Rules

- **R-EX-001** MUST: External-facing components MUST export only stable, documented interfaces and MUST NOT expose internal implementation details.

### Verify

```bash
# Verify all public API exports are documented
grep -r "export.*function" pages/api app/api | grep -v "// @public" | wc -l  # Should be 0 - all exports documented

# Verify all API files have explicit request/response types
find pages/api app/api -name '*.ts' -o -name '*.tsx' | xargs grep -L "interface.*Request\|type.*Request" | wc -l  # Should be 0 - all have types

# Run type checking and contract validation
npm run type-check && npm run test:api-contracts  # All type checks and contract tests pass
```

**Accept when:**
- All public API endpoints have explicit TypeScript interface definitions for request and response types
- CI pipeline successfully validates API contracts and detects breaking changes before merge
- API documentation is automatically generated from type definitions and matches actual implementation
- No public API exports expose internal implementation types or utilities

<enforcement>
Claude Code MUST NOT skip or defer verification. TypeScript compiler checks in CI/CD pipeline with strict mode enabled, ESLint rules enforcing public API export patterns, automated API contract testing suite, and code review checklists are mandatory. Violations trigger CI pipeline failures, require architecture team review, and generate automated notifications to API consumers.
</enforcement>