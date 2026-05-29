# Standardize Public API Contract Design with Type-Safe Export Patterns: Public Routes Placed

These rules are ALWAYS ACTIVE for all REST API endpoints under pages/api/ or app/api/ directories, React components exported from public-facing packages or modules, third-party integration adapters and SDK wrappers, server actions and route handlers exposed to external consumers, and GraphQL schemas and resolvers serving external clients.

### Rules

- **R-PUB-001** MUST: Public API routes MUST be placed in designated public contract directories (e.g., pages/api/, app/api/) with clear path-based versioning.
- **R-PUB-002** MUST: All public API endpoints have explicit TypeScript interface definitions for request and response types.
- **R-PUB-003** MUST: All public API exports MUST be documented with explicit type annotations and MUST NOT expose internal implementation types or utilities.
- **R-PUB-004** SHOULD: Establish shared TypeScript type libraries for common API patterns (pagination, error responses, authentication) to ensure consistency.
- **R-PUB-005** SHOULD: Create API design templates and code generators to reduce boilerplate and ensure new APIs follow established patterns.

### Verify

```bash
# Verify all public API exports are documented
grep -r "export.*function" pages/api app/api | grep -v "// @public" | wc -l  # Should be 0

# Verify all public API files have request/response types defined
find pages/api app/api -name '*.ts' -o -name '*.tsx' | xargs grep -L "interface.*Request\|type.*Request" | wc -l  # Should be 0

# Run type checking and contract validation
npm run type-check && npm run test:api-contracts
```

**Accept when:**
- All public API endpoints have explicit TypeScript interface definitions for request and response types
- CI pipeline successfully validates API contracts and detects breaking changes before merge
- API documentation is automatically generated from type definitions and matches actual implementation
- No public API exports expose internal implementation types or utilities
- All TypeScript type checks pass in strict mode
- All API contract tests pass

<enforcement>
Claude Code MUST NOT skip or defer verification. TypeScript compiler checks in CI/CD pipeline with strict mode enabled, ESLint rules enforcing public API export patterns, and automated API contract testing are mandatory. Pull requests modifying public APIs require architecture team review. Breaking changes trigger automated notifications to API consumers.
</enforcement>