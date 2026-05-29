# Standardize Public API Contract Design with Type-Safe Export Patterns: Public Endpoints Exported

These rules are ALWAYS ACTIVE for all public API endpoints, external API integrations, and exported component interfaces, including REST API routes under `pages/api/` or `app/api/` directories, React components exported from public-facing packages, third-party integration adapters, server actions and route handlers exposed to external consumers, and GraphQL schemas serving external clients.

### Rules

- **R-PUB-001** MUST: All public API endpoints and exported components MUST define explicit TypeScript interfaces or type definitions for request/response contracts.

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

<enforcement>
Claude Code MUST NOT skip or defer verification. TypeScript compiler checks in CI/CD pipeline with strict mode enabled, ESLint rules enforcing public API export patterns, and automated API contract testing are mandatory. Pull requests modifying public APIs require architecture team review. Breaking changes trigger automated notifications to API consumers.
</enforcement>