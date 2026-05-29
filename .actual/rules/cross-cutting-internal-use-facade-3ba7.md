# Establish External Client Boundary Pattern for Internal APIs: Internal Use Facade

These rules are ALWAYS ACTIVE for all modules within the next-api crate that expose functionality to external clients, including public types, traits, functions, and client-facing error types that form the stable API contract.

### Rules

- **R-BOUNDARY-001** MUST: Use Rust visibility modifiers (pub, pub(crate), pub(super)) to enforce boundaries at compile time.
- **R-BOUNDARY-002** MUST: Ensure all public API types in next-api modules use explicit visibility modifiers.
- **R-BOUNDARY-003** SHOULD: Use facade or adapter patterns to provide stable external interfaces over evolving internal implementations.
- **R-BOUNDARY-004** SHOULD: Document public API surfaces with clear stability guarantees and versioning policies.
- **R-BOUNDARY-005** SHOULD: Consider using the 'sealed trait' pattern for traits that should not be implemented by external clients.
- **R-BOUNDARY-006** SHOULD: Implement integration tests from the perspective of external clients to validate boundary effectiveness.
- **R-BOUNDARY-007** SHOULD: Use #[doc(hidden)] or similar attributes to hide implementation details from generated documentation.
- **R-BOUNDARY-008** MUST: Avoid exposing internal implementation types in public function signatures without wrapper types.

### Verify

```bash
# Count pub(crate) usage to verify boundary enforcement
grep -r 'pub(crate)' crates/next-api/src/ | wc -l

# Generate documentation to ensure no unintended internals are exposed
cargo doc --no-deps --package next-api && echo 'Documentation generated successfully'

# Count public API surface
rg 'pub\s+(struct|enum|trait|fn)' crates/next-api/src/ --count
```

**Accept when:**
- All public API types in next-api modules use explicit visibility modifiers
- Documentation clearly distinguishes between stable external APIs and internal implementation details
- No internal implementation types are directly exposed in public function signatures without wrapper types
- cargo doc builds successfully without exposing unintended internals
- Code review verification confirms proper boundary separation

<enforcement>
Claude Code MUST NOT skip or defer verification. Code review MUST block merge if public APIs expose internal types without justification. CI MUST fail if documentation generation reveals unintended public API surface. Architecture review is REQUIRED for any changes that expand the external client boundary.
</enforcement>