# Establish External Client Boundary Pattern for Internal APIs: External Client Facing

These rules are ALWAYS ACTIVE for all public types, traits, functions, and modules within the next-api crate that expose functionality to external clients, including dynamic import handling, operation processing, and analysis interfaces.

### Rules

- **R-EXT-001** MUST: External client-facing types and functions MUST be clearly marked and documented as part of the stable API surface.
- **R-EXT-002** MUST: All public API types in next-api modules use explicit visibility modifiers (pub, pub(crate), pub(super)).
- **R-EXT-003** MUST: Documentation clearly distinguish between stable external APIs and internal implementation details.
- **R-EXT-004** MUST: No internal implementation types are directly exposed in public function signatures without wrapper types.
- **R-EXT-005** SHOULD: Use Rust visibility modifiers to enforce boundaries at compile time.
- **R-EXT-006** SHOULD: Consider using the 'sealed trait' pattern for traits that should not be implemented by external clients.
- **R-EXT-007** SHOULD: Implement integration tests from the perspective of external clients to validate boundary effectiveness.
- **R-EXT-008** MAY: Use #[doc(hidden)] or similar attributes to hide implementation details from generated documentation.

### Verify

```bash
# Count pub(crate) usage to verify explicit visibility modifiers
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
- Code review checklist verification of proper boundary separation is complete

<enforcement>
Claude Code MUST NOT skip or defer verification. Code review MUST block merge if public APIs expose internal types without justification. CI MUST fail if documentation generation reveals unintended public API surface. Architecture review is REQUIRED for any changes that expand the external client boundary.
</enforcement>