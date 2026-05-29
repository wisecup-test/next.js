# Standardize Environment Variable Access for Runtime Configuration: Environment Variable Access

These rules are ALWAYS ACTIVE for all Next.js API routes, pages, app router components, edge functions, middleware, build-time configuration files, server-side rendering (SSR), server components, and test files that verify environment-dependent behavior.

### Rules

- **R-ENV-001** SHOULD: Environment variable access SHOULD include fallback values or validation to handle missing configuration gracefully.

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

<enforcement>
Clause Code MUST NOT skip or defer verification. ESLint violations block PR merge. Code review identifies violations before approval. CI/CD pipeline failures prevent deployment. Security scanning tools flag potential secret exposure.
</enforcement>