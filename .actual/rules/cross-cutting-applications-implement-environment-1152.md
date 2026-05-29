# Standardize Environment Variable Access for Runtime Configuration: Applications Implement Environment

These rules are ALWAYS ACTIVE for all Next.js applications, including API routes, pages, app router components, configuration files, edge functions, middleware, and server components.

### Rules

- **R-ENV-001** MUST: Use static property access for environment variables (e.g., `process.env.VAR_NAME`) with no dynamic key construction.
- **R-ENV-002** MUST: Ensure client-side code only accesses environment variables with the `NEXT_PUBLIC_` prefix.
- **R-ENV-003** MUST: Document all required environment variables in `.env.example` or equivalent documentation with descriptions, required/optional status, and default values.
- **R-ENV-004** MUST: Implement application startup validation for required environment variables with clear error messages.
- **R-ENV-005** MAY: Implement environment variable validation layers or configuration schemas for type safety and documentation.
- **R-ENV-006** SHOULD: Create a centralized `env.ts` or `config.ts` module that exports typed configuration objects derived from `process.env`.
- **R-ENV-007** SHOULD: Use TypeScript declaration merging to extend `ProcessEnv` interface with application-specific environment variables for type safety.

### Verify

```bash
# Check for dynamic environment variable access
grep -r 'process\.env\[' --include='*.ts' --include='*.tsx' --include='*.js' --include='*.jsx' . | grep -v 'test' | wc -l | awk '{if ($1 == 0) print "PASS: No dynamic env access"; else print "FAIL: Found dynamic env access"}'

# Verify client components use NEXT_PUBLIC_ prefix
grep -r 'NEXT_PUBLIC_' --include='*.tsx' --include='*.jsx' app/components pages/components | grep 'process\.env' || echo 'PASS: Client components use NEXT_PUBLIC_ prefix'

# Check for environment variable documentation
test -f .env.example && echo 'PASS: Environment variable documentation exists' || echo 'WARN: Missing .env.example'
```

**Accept when:**
- All environment variable access uses static property access (`process.env.VAR_NAME`) with no dynamic key construction
- Client-side code only accesses environment variables with `NEXT_PUBLIC_` prefix
- All required environment variables are documented in `.env.example` or equivalent documentation
- Application startup includes validation for required environment variables with clear error messages
- A centralized configuration module exports typed configuration objects (optional but recommended)

<enforcement>
Clause Code MUST NOT skip or defer verification. ESLint rules checking for dynamic `process.env` access patterns, code review checklist verification, CI/CD pipeline tests, and TypeScript type checking are mandatory before merge.
</enforcement>