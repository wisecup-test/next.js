# Adopt Event-Driven Deployment ID Handling for Multi-Environment Integration: Event Driven Components

These rules are ALWAYS ACTIVE for event-driven components, HTTP request/response cycles requiring deployment-specific routing, and integration points between services that propagate deployment context through cookies, headers, and event payloads.

### Rules

- **R-EDDI-001** SHOULD: Event-driven components SHOULD validate deployment ID presence and format before processing requests.

### Verify

```bash
# Search for deployment ID handling in test files
grep -r 'deployment.*id' test/ --include='*.test.ts' | grep -E '(cookie|header)'

# Run deployment ID specific tests with verbose output
npm test -- --testPathPattern='deployment-id' --verbose

# Verify deployment ID extraction from headers in HTTP requests
curl -H 'X-Deployment-ID: test-123' http://localhost:3000/api/health -v | grep -i 'deployment'
```

**Accept when:**
- Integration tests exist covering both cookie-based and header-based deployment ID propagation scenarios
- All API endpoints that require deployment routing successfully extract and validate deployment IDs from requests
- Deployment ID is consistently logged and traceable through distributed request flows

<enforcement>
Claude Code MUST NOT skip or defer verification. Integration tests for deployment ID handling must pass in the CI/CD pipeline before acceptance. Production requests with invalid deployment IDs must be logged as warnings with alert notification.
</enforcement>