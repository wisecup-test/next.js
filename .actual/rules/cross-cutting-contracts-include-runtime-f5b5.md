# Standardize Public API Contract Design with Type-Safe Export Patterns: Contracts Include Runtime

These rules are ALWAYS ACTIVE for all REST API endpoints under `pages/api/` or `app/api/` directories, React components exported from public-facing packages or modules, third-party integration adapters and SDK wrappers, server actions and route handlers exposed to external consumers, and GraphQL schemas and resolvers serving external clients.

### Rules

- **R-API-001** SHOULD: API contracts SHOULD include runtime validation (e.g., zod, yup) in addition to compile-time TypeScript checks.

### Verify

```bash
# Verify all public API exports are documented
grep -r "export.*function" pages/api app/api | grep -v "// @public" | wc -l  # Should be 0

# Verify all API files have explicit request/response types
find pages/api app/api -name '*.ts' -o -name '*.tsx' | xargs grep -L "interface.*Request\|type.*Request" | wc -l  # Should be 0

# Run type checking and contract validation tests
npm run type-check && npm run test:api-contracts
```

**Accept when:**
- All public API endpoints have explicit TypeScript interface definitions for request and response types
- CI pipeline successfully validates API contracts and detects breaking changes before merge
- API documentation is automatically generated from type definitions and matches actual implementation
- No public API exports expose internal implementation types or utilities
- Runtime validation is implemented using schema validators (zod, yup, or equivalent) for all public API contracts

<enforcement>
Claude Code MUST NOT skip or defer verification of these rules. All public API contracts must include both compile-time TypeScript types and runtime validation before code is merged.
</enforcement>