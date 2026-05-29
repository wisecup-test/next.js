# Adopt Event-Driven Deployment ID Handling for Multi-Environment Integration: Cookie Based Deployment

These rules are ALWAYS ACTIVE for all HTTP request/response cycles, event-driven integration points, and cookie-based session management code that requires deployment-specific routing across multiple environments.

### Rules

- **R-DEPLOY-001** MUST: Cookie-based deployment ID handling MUST preserve deployment context across multiple request-response cycles.
- **R-DEPLOY-002** MUST: Deployment ID validation MUST occur early in the request pipeline to fail fast on invalid or missing identifiers.
- **R-DEPLOY-003** MUST: Deployment ID MUST be consistently logged and traceable through distributed request flows.
- **R-DEPLOY-004** MUST: Middleware or interceptors MUST automatically extract deployment IDs from both cookies and headers with configurable precedence.
- **R-DEPLOY-005** SHOULD: Deployment ID SHOULD be implemented as a context object that propagates through the application's execution context (e.g., thread-local, async context).
- **R-DEPLOY-006** SHOULD: Structured logging SHOULD include deployment ID in all log entries for improved observability and debugging.
- **R-DEPLOY-007** MAY: Deployment ID format MAY use compact representations to avoid cookie size limit conflicts.

### Verify

```bash
# Search for deployment ID handling in test files
grep -r 'deployment.*id' test/ --include='*.test.ts' | grep -E '(cookie|header)'

# Run deployment ID specific tests
npm test -- --testPathPattern='deployment-id' --verbose

# Verify deployment ID propagation in HTTP responses
curl -H 'X-Deployment-ID: test-123' http://localhost:3000/api/health -v | grep -i 'deployment'
```

**Accept when:**
- Integration tests exist covering both cookie-based and header-based deployment ID propagation scenarios
- All API endpoints that require deployment routing successfully extract and validate deployment IDs from requests
- Deployment ID is consistently logged and traceable through distributed request flows
- Middleware successfully extracts deployment IDs from both cookies and headers with proper precedence handling
- Deployment ID validation fails fast and is logged appropriately for invalid or missing identifiers

<enforcement>
Claude Code MUST NOT skip or defer verification. All R-DEPLOY rules marked MUST are non-negotiable. Integration tests validating deployment ID handling in CI/CD pipeline are mandatory. Code review must enforce deployment ID propagation for new integration points. Runtime monitoring and alerting on missing or invalid deployment IDs in production is required.
</enforcement>