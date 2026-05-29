# Establish External Client Boundary Pattern for Internal APIs: Internal Implementation Details

These rules are ALWAYS ACTIVE for all modules within the next-api crate that expose functionality to external clients, including public types, traits, functions, and client-facing error types that form the stable API contract.

### Rules

- **R-BOUNDARY-001** MUST NOT: Internal implementation details MUST NOT be directly exposed to external clients without explicit boundary types or adapters.

### Verify

```bash
# Count pub(crate) visibility modifiers in use
grep -r 'pub(crate)' crates/next-api/src/ | wc -l

# Generate documentation to verify no unintended internals are exposed
cargo doc --no-deps --package next-api && echo 'Documentation generated successfully'

# Count public API surface (struct, enum, trait, fn)
rg 'pub\s+(struct|enum|trait|fn)' crates/next-api/src/ --count
```

**Accept when:**
- All public API types in next-api modules use explicit visibility modifiers (pub, pub(crate), pub(super))
- Documentation clearly distinguishes between stable external APIs and internal implementation details
- No internal implementation types are directly exposed in public function signatures without wrapper types
- Integration tests validate boundary effectiveness from the perspective of external clients
- Sealed trait patterns are applied where traits should not be implemented by external clients

<enforcement>
Claude Code MUST NOT skip or defer verification. All three verify commands MUST execute successfully before accepting changes. Code review MUST block merge if public APIs expose internal types without justification. CI MUST fail if documentation generation reveals unintended public API surface.
</enforcement>