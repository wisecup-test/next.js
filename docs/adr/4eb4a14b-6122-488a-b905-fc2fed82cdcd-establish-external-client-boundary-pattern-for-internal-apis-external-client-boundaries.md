# Establish External Client Boundary Pattern for Internal APIs: External Client Boundaries

Status: proposed
Date: 2024-01-15
Deciders: Detection Pipeline (automated)

## Context

- The next-api crate implements internal APIs that require clear boundaries between external clients and internal implementation details
- Pattern detected across dynamic imports, operation handling, and analysis modules suggests a consistent approach to managing external client interactions
- Internal APIs need to expose controlled interfaces while maintaining flexibility for internal refactoring and evolution
- The boundaries.external_clients facet indicates a deliberate architectural pattern for managing client-facing API surfaces

## Problem Statement

Internal APIs must balance exposing necessary functionality to external clients while maintaining encapsulation of implementation details. Without clear boundary patterns, internal changes can break external clients, and the API surface can become overly coupled to internal structures, limiting refactoring opportunities and increasing maintenance burden.

## Decision

1. SHOULD: External client boundaries SHOULD be consistent across related modules (dynamic imports, operations, analysis) to provide uniform API patterns

## Policy Block

- SHOULD External client boundaries SHOULD be consistent across related modules (dynamic imports, operations, analysis) to provide uniform API patterns

In scope:
- All modules within the next-api crate that expose functionality to external clients
- Public types, traits, and functions that form the stable API contract
- Dynamic import handling, operation processing, and analysis interfaces
- Client-facing error types and result structures

Out of scope:
- Internal helper functions and utilities not exposed beyond crate boundaries
- Private implementation details within individual modules
- Test-only interfaces and mock implementations
- Experimental or unstable features not yet part of the public API

## Rationale

- Pattern detected with 88.90% confidence across 3 critical API modules (dynamic_imports, operation, analyze) indicates a deliberate architectural approach
- The boundaries.external_clients facet suggests this is a conscious design pattern rather than accidental code organization
- Clear external client boundaries enable internal refactoring without breaking changes, reducing maintenance costs and improving API stability
- Consistent boundary patterns across modules improve developer experience by providing predictable API interaction models

## Consequences

Positive:
- Internal implementation can evolve independently without breaking external clients
- API surface remains stable and predictable, improving client developer experience
- Compile-time enforcement of boundaries prevents accidental exposure of internal details
- Consistent patterns across modules reduce cognitive load and improve maintainability

Negative:
- Additional abstraction layers may introduce slight performance overhead
- Requires discipline to maintain boundary separation as codebase evolves
- May require adapter or facade code to bridge internal and external representations
- Initial development effort increases due to explicit boundary design requirements

## Alternatives

- Expose internal types directly without boundary abstraction (rejected)
  Rejected because: Direct exposure couples external clients to internal implementation details, making refactoring difficult and increasing breaking change risk
  When valid: Only appropriate for internal-only crates with no external clients
- Use runtime boundary checks instead of compile-time visibility controls (rejected)
  Rejected because: Runtime checks cannot prevent accidental coupling and provide weaker guarantees than compile-time enforcement
  When valid: May be necessary for dynamic plugin systems or FFI boundaries where compile-time checks are insufficient
- Create separate client-facing crate with re-exported stable API (deferred)
  Rejected because: Not rejected, but deferred pending evaluation of whether the additional crate overhead is justified
  When valid: Appropriate when API stability guarantees need to be extremely strong or when versioning internal and external APIs independently

## Risks

- Boundary abstractions may become leaky, exposing internal details through error messages, type signatures, or documentation
  Mitigation: Regular API surface audits and automated tooling to detect unintended exposure of internal types
  Owner: API design team
- Inconsistent application of boundary patterns across modules could create confusion and maintenance burden
  Mitigation: Establish clear guidelines and code review checklist items for boundary pattern compliance
  Owner: Engineering team
- Over-abstraction may make the API harder to use or understand for legitimate client use cases
  Mitigation: Balance boundary enforcement with pragmatic API design; gather client feedback on API usability
  Owner: API design team

## Implementation Notes

- Use Rust visibility modifiers (pub, pub(crate), pub(super)) to enforce boundaries at compile time
- Document public API surfaces with clear stability guarantees and versioning policies
- Consider using the 'sealed trait' pattern for traits that should not be implemented by external clients
- Implement integration tests from the perspective of external clients to validate boundary effectiveness
- Use #[doc(hidden)] or similar attributes to hide implementation details from generated documentation

## Continuation Context


Verify commands:
- grep -r 'pub(crate)' crates/next-api/src/ | wc -l
- cargo doc --no-deps --package next-api && echo 'Documentation generated successfully'
- rg 'pub\s+(struct|enum|trait|fn)' crates/next-api/src/ --count

Accept when:
- All public API types in next-api modules use explicit visibility modifiers
- Documentation clearly distinguishes between stable external APIs and internal implementation details
- No internal implementation types are directly exposed in public function signatures without wrapper types

## Enforcement

- Verified by: Code review checklist includes verification of proper boundary separation
- Verified by: CI pipeline runs cargo doc to ensure documentation builds without exposing unintended internals
- Verified by: Automated linting rules check for proper use of visibility modifiers on public APIs
- Violation handling: Code review blocks merge if public APIs expose internal types without justification
- Violation handling: CI fails if documentation generation reveals unintended public API surface
- Violation handling: Architecture review required for any changes that expand the external client boundary
- Exception process: Document exception rationale in code comments and ADR amendments
- Exception process: Obtain approval from API design team lead for boundary exceptions
- Exception process: Create tracking issue for future refactoring to eliminate exception if temporary