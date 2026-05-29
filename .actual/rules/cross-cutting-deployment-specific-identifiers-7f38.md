# Standardize Environment Variable Access for Runtime Configuration: Deployment Specific Identifiers

These rules are ALWAYS ACTIVE for all Next.js runtime configuration access patterns, including API routes, pages, app router components, server components, edge functions, middleware, and build-time configuration files.

### Rules

- **R-ENV-001** SHOULD: Deployment-specific identifiers (deployment IDs, environment names) SHOULD be accessed through dedicated environment variables rather than hardcoded values.
- **R-ENV-002** MUST: All environment variable access MUST use static property access (process.env.VAR_NAME) with no dynamic key construction.
- **R-ENV-003** MUST: Client-side code MUST only access environment variables with the NEXT_PUBLIC_ prefix.
- **R-ENV-004** SHOULD: Create a centralized env.ts or config.ts module that exports typed configuration objects derived from process.env.
- **R-ENV-005** SHOULD: Use TypeScript declaration merging to extend ProcessEnv interface with application-specific environment variables for type safety.
- **R-ENV-006** SHOULD: Implement environment variable validation at application startup using schema validation libraries (zod, joi, etc.) to fail fast on misconfiguration.
- **R-ENV-007** SHOULD: Document all environment variables in README.md or .env.example with descriptions, required/optional status, and default values.
- **R-ENV-008** SHOULD: For deployment-id-handling patterns, use NEXT_PUBLIC_DEPLOYMENT_ID or similar for tracking deployment versions across environments.

### Verify

```bash
# Check for dynamic environment variable access patterns
grep -r 'process\.env\[' --include='*.ts' --include='*.tsx' --include='*.js' --include='*.jsx' . | grep -v 'test' | wc -l | awk '{if ($1 == 0) print "PASS: No dynamic env access"; else print "FAIL: Found dynamic env access"}'

# Verify client components use NEXT_PUBLIC_ prefix
grep -r 'NEXT_PUBLIC_' --include='*.tsx' --include='*.jsx' app/components pages/components | grep 'process\.env' || echo 'PASS: Client components use NEXT_PUBLIC_ prefix'

# Check for environment variable documentation
test -f .env.example && echo 'PASS: Environment variable documentation exists' || echo 'WARN: Missing .env.example'
```

**Accept when:**
- All environment variable access uses static property access (process.env.VAR_NAME) with no dynamic key construction
- Client-side code only accesses environment variables with NEXT_PUBLIC_ prefix
- All required environment variables are documented in .env.example or equivalent documentation
- Application startup includes validation for required environment variables with clear error messages
- A centralized configuration module (env.ts or config.ts) provides typed access to environment variables
- No server-side secrets are exposed in client-side code bundles

<enforcement>
Clause Code MUST NOT skip or defer verification. ESLint rules checking for dynamic process.env access patterns, code review checklist verification for environment variable changes, CI/CD pipeline tests validating environment variable configuration, and TypeScript type checking for environment variable access through typed configuration modules are mandatory before merge.
</enforcement>