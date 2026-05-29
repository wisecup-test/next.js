# Adopt Event-Driven Deployment ID Handling for Multi-Environment Integration: Deployment Specific Requests

These rules are ALWAYS ACTIVE for all HTTP request/response cycles requiring deployment-specific routing, event-driven integration points between services, cookie-based session management for deployment contexts, and header-based deployment identification mechanisms in production and staging environments.

### Rules

- **R-DEPLOY-001** MUST: All deployment-specific requests MUST include a deployment identifier that uniquely identifies the target deployment instance.

### Verify

```bash
# Search for deployment ID handling in test files
grep -r 'deployment.*id' test/ --include='*.test.ts' | grep -E '(cookie|header)'

# Run deployment ID specific tests with verbose output
npm test -- --testPathPattern='deployment-id' --verbose

# Verify deployment ID is present in HTTP headers and responses
curl -H 'X-Deployment-ID: test-123' http://localhost:3000/api/health -v | grep -i 'deployment'
```

**Accept when:**
- Integration tests exist covering both cookie-based and header-based deployment ID propagation scenarios
- All API endpoints that require deployment routing successfully extract and validate deployment IDs from requests
- Deployment ID is consistently logged and traceable through distributed request flows

<enforcement>
Claude Code MUST NOT skip or defer verification. All deployment-specific requests must be validated to include proper deployment identifiers before code is accepted. CI/CD pipeline must fail if integration tests for deployment ID handling are missing or failing.
</enforcement>