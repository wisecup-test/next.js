# Adopt Event-Driven Deployment ID Handling for Multi-Environment Integration: Systems Implement Fallback

These rules are ALWAYS ACTIVE for all HTTP request/response cycles, event-driven integration points, cookie-based session management, and header-based deployment identification mechanisms across production and staging environments.

### Rules

- **R-DEPLOY-001** MAY: Systems MAY implement fallback mechanisms when deployment IDs are missing or invalid.

### Verify

```bash
# Search for deployment ID handling in test files
grep -r 'deployment.*id' test/ --include='*.test.ts' | grep -E '(cookie|header)'

# Run deployment ID specific tests with verbose output
npm test -- --testPathPattern='deployment-id' --verbose

# Verify deployment ID propagation in HTTP headers
curl -H 'X-Deployment-ID: test-123' http://localhost:3000/api/health -v | grep -i 'deployment'
```

**Accept when:**
- Integration tests exist covering both cookie-based and header-based deployment ID propagation scenarios
- All API endpoints that require deployment routing successfully extract and validate deployment IDs from requests
- Deployment ID is consistently logged and traceable through distributed request flows
- Fallback mechanisms are tested and documented for missing or invalid deployment ID scenarios

<enforcement>
Claude Code MUST NOT skip or defer verification. CI pipeline MUST fail if integration tests for deployment ID handling are missing or failing. Production requests with invalid deployment IDs MUST be logged as warnings and routed to default deployment with alert notification.
</enforcement>