# Adopt Event-Driven Deployment ID Handling for Multi-Environment Integration: Deployment Identifiers Propagated

Status: proposed
Date: 2024-01-15
Deciders: Detection Pipeline (automated)

## Context

- The system operates across multiple deployment environments requiring unique identification and routing of requests to specific deployment instances
- Event-driven architectures necessitate reliable correlation between deployment contexts and runtime execution environments
- Cookie-based and header-based deployment ID propagation patterns emerged in production testing scenarios to maintain deployment context across request boundaries
- Integration testing revealed the need for consistent deployment identification mechanisms to support canary deployments, A/B testing, and multi-tenant scenarios

## Problem Statement

How should the system reliably identify, propagate, and handle deployment identifiers across event-driven integration boundaries to ensure requests are routed to the correct deployment instance while maintaining context through cookies, headers, and event payloads?

## Decision

1. MUST: Deployment identifiers MUST be propagated through both HTTP cookies and request headers to maintain context across integration boundaries

## Policy Block

- MUST Deployment identifiers MUST be propagated through both HTTP cookies and request headers to maintain context across integration boundaries

In scope:
- HTTP request/response cycles requiring deployment-specific routing
- Event-driven integration points between services
- Cookie-based session management for deployment contexts
- Header-based deployment identification mechanisms
- Production and staging environment request routing

Out of scope:
- Local development environments without multi-deployment requirements
- Single-tenant deployments with no routing ambiguity
- Internal service-to-service calls within the same deployment boundary
- Static asset delivery that does not require deployment context

Exceptions:
- EXC-001: Health check and monitoring endpoints that must respond regardless of deployment ID
- EXC-002: Emergency fallback routing when deployment ID validation fails but service continuity is critical

## Rationale

- Pattern detected with 90.70% confidence across 2 production test files specifically focused on deployment ID handling mechanisms
- Event-driven boundaries facet indicates this pattern addresses asynchronous integration challenges where deployment context must be maintained
- Cookie and header-based propagation provides redundancy and supports different client types (browsers vs. API clients)
- Production test coverage demonstrates this is an actively validated pattern critical to system reliability

## Consequences

Positive:
- Enables reliable canary deployments and A/B testing by ensuring requests consistently route to intended deployment instances
- Provides clear traceability for debugging multi-environment issues through explicit deployment identification
- Supports gradual rollout strategies and blue-green deployments with fine-grained routing control
- Facilitates multi-tenant architectures where different customers may target different deployment versions

Negative:
- Adds complexity to request handling logic requiring deployment ID extraction, validation, and propagation
- Increases testing surface area as both cookie and header mechanisms must be validated
- May introduce latency if deployment ID validation involves external lookups or complex routing logic
- Creates potential security considerations if deployment IDs are predictable or can be manipulated

## Alternatives

- Use only header-based deployment identification without cookie support (rejected)
  Rejected because: Browser-based clients and session persistence scenarios require cookie support for seamless user experience across multiple requests
  When valid: Pure API-to-API integrations where all clients can reliably set custom headers
- Embed deployment ID in URL path or query parameters (rejected)
  Rejected because: Exposes deployment topology in URLs, complicates caching, and creates poor user experience with deployment-specific URLs
  When valid: Administrative interfaces where explicit deployment selection is part of the user workflow
- Use DNS-based routing with deployment-specific subdomains (deferred)
  Rejected because: Requires more complex infrastructure changes and certificate management but may be considered for future architectural evolution
  When valid: When deployment isolation requirements justify infrastructure complexity and separate domain namespaces

## Risks

- Deployment ID spoofing or manipulation could allow unauthorized access to specific deployment instances
  Mitigation: Implement cryptographic signing or validation of deployment IDs, use allowlists for valid deployment identifiers, and monitor for suspicious routing patterns
  Owner: Security team with platform engineering support
- Inconsistent deployment ID handling across services could lead to routing failures or context loss
  Mitigation: Establish shared libraries or middleware for deployment ID handling, enforce through integration tests, and document standard propagation patterns
  Owner: Platform engineering team
- Cookie-based deployment IDs may conflict with existing session management or exceed cookie size limits
  Mitigation: Use compact deployment ID formats, namespace deployment cookies clearly, and implement cookie size monitoring
  Owner: Engineering team

## Implementation Notes

- Create middleware or interceptors that automatically extract deployment IDs from both cookies and headers with configurable precedence
- Implement deployment ID validation early in the request pipeline to fail fast on invalid or missing identifiers
- Use structured logging to include deployment ID in all log entries for improved observability and debugging
- Consider implementing deployment ID as a context object that propagates through the application's execution context (e.g., thread-local, async context)

## Continuation Context


Verify commands:
- grep -r 'deployment.*id' test/ --include='*.test.ts' | grep -E '(cookie|header)'
- npm test -- --testPathPattern='deployment-id' --verbose
- curl -H 'X-Deployment-ID: test-123' http://localhost:3000/api/health -v | grep -i 'deployment'

Accept when:
- Integration tests exist covering both cookie-based and header-based deployment ID propagation scenarios
- All API endpoints that require deployment routing successfully extract and validate deployment IDs from requests
- Deployment ID is consistently logged and traceable through distributed request flows

## Enforcement

- Verified by: Automated integration tests validating deployment ID handling in CI/CD pipeline
- Verified by: Code review checklist requiring deployment ID propagation for new integration points
- Verified by: Runtime monitoring and alerting on missing or invalid deployment IDs in production
- Violation handling: CI pipeline fails if integration tests for deployment ID handling are missing or failing
- Violation handling: Production requests with invalid deployment IDs are logged as warnings and routed to default deployment with alert notification
- Violation handling: Quarterly audit of deployment ID handling patterns with remediation plans for non-compliant services
- Exception process: Submit exception request to platform team with justification and alternative approach
- Exception process: Document exception in service's architecture documentation and API specification
- Exception process: Review exceptions during architecture review board meetings for pattern consistency