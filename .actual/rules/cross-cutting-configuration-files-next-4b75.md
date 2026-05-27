# Standardize Environment Variable Access for Runtime Configuration: Configuration Files Next

These rules are ALWAYS ACTIVE for all Next.js runtime configuration access patterns, including API routes, pages, app router components, configuration files, server components, edge functions, and test files that verify environment-dependent behavior.

### Rules

- **R-CONFIG-001** MUST: Configuration files (next.config.js) MUST access environment variables during build/initialization phase using process.env with static property access (process.env.VAR_NAME), not dynamic key construction.
- **R-CONFIG-002** MUST: All environment variable access in application code MUST use static property access (process.env.VAR_NAME) with no dynamic key construction or bracket notation with variables.
- **R-CONFIG-003** MUST: Client-side code and components MUST only access environment variables with the NEXT_PUBLIC_ prefix.
- **R-CONFIG-004** MUST: All required environment variables MUST be documented in .env.example or equivalent documentation with descriptions, required/optional status, and default values.
- **R-CONFIG-005** MUST: Application startup MUST include validation for required environment variables with clear error messages using schema validation libraries (zod, joi, or equivalent).
- **R-CONFIG-006** SHOULD: Create a centralized env.ts or config.ts module that exports typed configuration objects derived from process.env, providing a single source of truth.
- **R-CONFIG-007** SHOULD: Use TypeScript declaration merging to extend ProcessEnv interface with application-specific environment variables for type safety.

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
- All environment variable access uses static property access (process.env.VAR_NAME) with no dynamic key construction
- Client-side code only accesses environment variables with NEXT_PUBLIC_ prefix
- All required environment variables are documented in .env.example or equivalent documentation
- Application startup includes validation for required environment variables with clear error messages
- No grep results show dynamic process.env[...] bracket notation access patterns

<enforcement>
Claude Code MUST NOT skip or defer verification. ESLint rules checking for dynamic process.env access patterns, code review checklist verification for environment variable changes, CI/CD pipeline tests validating environment variable configuration, and TypeScript type checking for environment variable access through typed configuration modules are mandatory before approval.
</enforcement>