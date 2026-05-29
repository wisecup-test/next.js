# Establish External Client Boundary Pattern for Internal APIs: Internal Define Explicit

These rules are ALWAYS ACTIVE for all modules within the next-api crate that expose functionality to external clients, including public types, traits, functions, and client-facing error types that form the stable API contract.

### Rules

- **R-EX-001** MUST: Internal APIs MUST define explicit external client boundaries that separate public-facing interfaces from internal implementation details.
- **R-EX-002** MUST: All public API types in next-api modules use explicit visibility modifiers (pub, pub(crate), pub(super)).
- **R-EX-003** MUST: No internal implementation types are directly exposed in public function signatures without wrapper types.
- **R-EX-004** SHOULD: Use Rust visibility modifiers to enforce boundaries at compile time.
- **R-EX-005** SHOULD: Document public API surfaces with clear stability guarantees and versioning policies.
- **R-EX-006** SHOULD: Consider using the 'sealed trait' pattern for traits that should not be implemented by external clients.
- **R-EX-007** SHOULD: Implement integration tests from the perspective of external clients to validate boundary effectiveness.
- **R-EX-008** MAY: Use #[doc(hidden)] or similar attributes to hide implementation details from generated documentation.

### Verify

```bash
# Count pub(crate) usage to verify explicit visibility modifiers
grep -r 'pub(crate)' crates/next-api/src/ | wc -l

# Generate documentation to ensure no unintended internals are exposed
cargo doc --no-deps --package next-api && echo 'Documentation generated successfully'

# Count public API surface to track boundary exposure
rg 'pub\s+(struct|enum|trait|fn)' crates/next-api/src/ --count
```

**Accept when:**
- All public API types in next-api modules use explicit visibility modifiers
- Documentation clearly distinguishes between stable external APIs and internal implementation details
- No internal implementation types are directly exposed in public function signatures without wrapper types
- Code review checklist includes verification of proper boundary separation
- CI pipeline runs cargo doc to ensure documentation builds without exposing unintended internals
- Automated linting rules check for proper use of visibility modifiers on public APIs

<enforcement>
Claude Code MUST NOT skip or defer verification. Code review MUST block merge if public APIs expose internal types without justification. CI MUST fail if documentation generation reveals unintended public API surface. Architecture review is REQUIRED for any changes that expand the external client boundary.
</enforcement>