# Standardize Public API Contract Design with Type-Safe Export Patterns: Public Implement Rate

These rules are ALWAYS ACTIVE for all REST API endpoints under `pages/api/` or `app/api/` directories, React components exported from public-facing packages or modules, third-party integration adapters and SDK wrappers, server actions and route handlers exposed to external consumers, and GraphQL schemas and resolvers serving external clients.

### Rules

- **R-PUBLIC-001** MAY: Public APIs MAY implement rate limiting, authentication, and authorization middleware based on security requirements.
- **R-PUBLIC-002** MUST: All public API endpoints have explicit TypeScript interface definitions for request and response types.
- **R-PUBLIC-003** MUST: Public API exports must not expose internal implementation types or utilities.
- **R-PUBLIC-004** SHOULD: Establish shared TypeScript type libraries for common API patterns (pagination, error responses, authentication) to ensure consistency.
- **R-PUBLIC-005** SHOULD: Create API design templates and code generators to reduce boilerplate and ensure new APIs follow established patterns.

### Verify

```bash
# Verify all public API exports are documented
grep -r "export.*function" pages/api app/api | grep -v "// @public" | wc -l  # Should be 0

# Verify all API files have request/response types defined
find pages/api app/api -name '*.ts' -o -name '*.tsx' | xargs grep -L "interface.*Request\|type.*Request" | wc -l  # Should be 0

# Run type checking and contract validation
npm run type-check && npm run test:api-contracts
```

**Accept when:**
- All public API endpoints have explicit TypeScript interface definitions for request and response types
- CI pipeline successfully validates API contracts and detects breaking changes before merge
- API documentation is automatically generated from type definitions and matches actual implementation
- No public API exports expose internal implementation types or utilities
- TypeScript compiler runs in strict mode with zero errors in public API files
- ESLint rules enforcing public API export patterns pass without violations

<enforcement>
Claude Code MUST NOT skip or defer verification. All TypeScript type checks and API contract tests MUST pass before accepting changes to public API endpoints. Breaking changes MUST be caught by automated tooling in the CI/CD pipeline.
</enforcement>