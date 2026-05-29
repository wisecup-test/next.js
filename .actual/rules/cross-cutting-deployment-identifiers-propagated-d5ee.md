# Adopt Event-Driven Deployment ID Handling for Multi-Environment Integration: Deployment Identifiers Propagated

These rules are ALWAYS ACTIVE for all HTTP request/response cycles, event-driven integration points, and service-to-service communication requiring deployment-specific routing and context propagation.

### Rules

- **R-DEPLOY-001** MUST: Deployment identifiers MUST be propagated through both HTTP cookies and request headers to maintain context across integration boundaries.
- **R-DEPLOY-002** MUST: Deployment ID validation MUST occur early in the request pipeline to fail fast on invalid or missing identifiers.
- **R-DEPLOY-003** MUST: Deployment ID MUST be consistently logged and included in all log entries for improved observability and debugging.
- **R-DEPLOY-004** SHOULD: Implement deployment ID as a context object that propagates through the application's execution context (e.g., thread-local, async context).
- **R-DEPLOY-005** SHOULD: Use structured logging to include deployment ID in all distributed request flows for traceability.
- **R-DEPLOY-006** MAY: Health check and monitoring endpoints may respond regardless of deployment ID validation (EXC-001).
- **R-DEPLOY-007** MAY: Emergency fallback routing may be applied when deployment ID validation fails but service continuity is critical (EXC-002).

### Verify

```bash
# Search for deployment ID handling in test files
grep -r 'deployment.*id' test/ --include='*.test.ts' | grep -E '(cookie|header)'

# Run deployment ID specific tests
npm test -- --testPathPattern='deployment-id' --verbose

# Verify header-based deployment ID propagation
curl -H 'X-Deployment-ID: test-123' http://localhost:3000/api/health -v | grep -i 'deployment'
```

**Accept when:**
- Integration tests exist covering both cookie-based and header-based deployment ID propagation scenarios
- All API endpoints that require deployment routing successfully extract and validate deployment IDs from requests
- Deployment ID is consistently logged and traceable through distributed request flows
- Middleware or interceptors automatically extract deployment IDs from both cookies and headers with configurable precedence
- Deployment ID validation fails fast on invalid or missing identifiers in the request pipeline

<enforcement>
Claude Code MUST NOT skip or defer verification. All R-DEPLOY rules must be validated through integration tests and code review before acceptance. CI/CD pipeline MUST fail if deployment ID handling tests are missing or failing. Production requests with invalid deployment IDs MUST be logged as warnings with alert notification.
</enforcement>