# Establish External Client Boundary Pattern for Internal APIs: Modules Use Visibility

These rules are ALWAYS ACTIVE for all modules within the next-api crate that expose functionality to external clients, including public types, traits, functions, and client-facing error types.

### Rules

- **R-BOUNDARY-001** MUST: API modules MUST use visibility modifiers (pub, pub(crate), private) to enforce boundary separation at compile time.
- **R-BOUNDARY-002** SHOULD: Public API surfaces SHOULD be documented with clear stability guarantees and versioning policies.
- **R-BOUNDARY-003** SHOULD: Consider using the 'sealed trait' pattern for traits that should not be implemented by external clients.
- **R-BOUNDARY-004** SHOULD: Implement integration tests from the perspective of external clients to validate boundary effectiveness.
- **R-BOUNDARY-005** MAY: Use #[doc(hidden)] or similar attributes to hide implementation details from generated documentation.

### Verify

```bash
# Count pub(crate) usage in next-api modules
grep -r 'pub(crate)' crates/next-api/src/ | wc -l

# Generate documentation to verify no unintended internals are exposed
cargo doc --no-deps --package next-api && echo 'Documentation generated successfully'

# Count public API surface (struct, enum, trait, fn)
rg 'pub\s+(struct|enum|trait|fn)' crates/next-api/src/ --count
```

**Accept when:**
- All public API types in next-api modules use explicit visibility modifiers
- Documentation clearly distinguishes between stable external APIs and internal implementation details
- No internal implementation types are directly exposed in public function signatures without wrapper types
- cargo doc builds successfully without exposing unintended internals
- Code review checklist verification confirms proper boundary separation

<enforcement>
Claude Code MUST NOT skip or defer verification. All three verify commands MUST execute successfully before accepting changes to next-api modules. Code review MUST block merge if public APIs expose internal types without justification. CI MUST fail if documentation generation reveals unintended public API surface.
</enforcement>