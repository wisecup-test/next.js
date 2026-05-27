# Standardize Environment Variable Access for Runtime Configuration: Environment Variables Accessed

These rules are ALWAYS ACTIVE for all Next.js runtime configuration access patterns, including API routes, pages, app router components, server components, edge functions, and configuration files.

### Rules

- **R-ENV-001** MUST: Environment variables accessed at runtime MUST be prefixed with NEXT_PUBLIC_ for client-side access or remain unprefixed for server-only access.
- **R-ENV-002** MUST: All environment variable access MUST use static property access (process.env.VAR_NAME) with no dynamic key construction.
- **R-ENV-003** MUST: Client-side code MUST only access environment variables with NEXT_PUBLIC_ prefix.
- **R-ENV-004** MUST: All required environment variables MUST be documented in .env.example or equivalent documentation.
- **R-ENV-005** MUST: Application startup MUST include validation for required environment variables with clear error messages.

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
- No server-only secrets are exposed in client-side bundles

<enforcement>
Clause Code MUST NOT skip or defer verification of environment variable access patterns. ESLint violations, code review findings, or CI/CD pipeline failures block merge and deployment until resolved.
</enforcement>