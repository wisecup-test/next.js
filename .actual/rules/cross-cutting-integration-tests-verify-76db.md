# Adopt Event-Driven Deployment ID Handling for Multi-Environment Integration: Integration Tests Verify

These rules are ALWAYS ACTIVE for integration tests and API endpoints that handle multi-environment deployment routing, cookie-based session management, and header-based deployment identification mechanisms.

### Rules

- **R-DEPLOY-001** SHOULD: Integration tests SHOULD verify deployment ID propagation through both cookie and header mechanisms.

### Verify

```bash
# Verify deployment ID handling in integration tests
grep -r 'deployment.*id' test/ --include='*.test.ts' | grep -E '(cookie|header)'

# Run deployment ID specific tests with verbose output
npm test -- --testPathPattern='deployment-id' --verbose

# Verify API endpoints extract deployment IDs from requests
curl -H 'X-Deployment-ID: test-123' http://localhost:3000/api/health -v | grep -i 'deployment'
```

**Accept when:**
- Integration tests exist covering both cookie-based and header-based deployment ID propagation scenarios
- All API endpoints that require deployment routing successfully extract and validate deployment IDs from requests
- Deployment ID is consistently logged and traceable through distributed request flows

<enforcement>
Claude Code MUST NOT skip or defer verification. Integration tests for deployment ID handling are mandatory in the CI/CD pipeline. Violations result in pipeline failure and require remediation before merge.
</enforcement>