# Standardize Public API Contract Design with Type-Safe Export Patterns: Public Not Break

These rules are ALWAYS ACTIVE for all REST API endpoints under `pages/api/` or `app/api/` directories, React components exported from public-facing packages or modules, third-party integration adapters and SDK wrappers, server actions and route handlers exposed to external consumers, and GraphQL schemas and resolvers serving external clients.

### Rules

- **R-PUBLIC-001** MUST_NOT: Public APIs MUST NOT break backward compatibility without major version increment and deprecation notice.

### Verify

```bash
# Verify all public API exports are documented
grep -r "export.*function" pages/api app/api | grep -v "// @public" | wc -l  # Should be 0 - all exports documented

# Verify all public API files have explicit type definitions
find pages/api app/api -name '*.ts' -o -name '*.tsx' | xargs grep -L "interface.*Request\|type.*Request" | wc -l  # Should be 0 - all have types

# Run type checking and contract validation
npm run type-check && npm run test:api-contracts  # All type checks and contract tests pass
```

**Accept when:**
- All public API endpoints have explicit TypeScript interface definitions for request and response types
- CI pipeline successfully validates API contracts and detects breaking changes before merge
- API documentation is automatically generated from type definitions and matches actual implementation
- No public API exports expose internal implementation types or utilities
- All REST API endpoints under pages/api/ or app/api/ directories maintain backward compatibility or follow versioning strategy
- React components exported from public-facing packages include type contracts
- Third-party integration adapters maintain stable external interfaces
- Server actions and route handlers exposed to external consumers have documented contracts

<enforcement>
Claude Code MUST NOT skip or defer verification. TypeScript compiler checks in CI/CD pipeline with strict mode enabled are mandatory. ESLint rules enforcing public API export patterns and documentation requirements must pass. Automated API contract testing suite must validate request/response schemas. Code review checklist requires explicit approval for public API changes. CI pipeline fails on TypeScript errors or missing type definitions in public API files. Pull requests modifying public APIs require architecture team review and approval.
</enforcement>