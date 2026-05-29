# Adopt Core Library Module Pattern for Framework Integration: Framework Integration Points

These rules are ALWAYS ACTIVE for all Next.js app directory components, middleware implementations, custom adapters, server actions, API route handlers, and test files that validate framework integration behavior.

### Rules

- **R-FWK-001** MUST: Framework integration points (middleware, adapters, route handlers) MUST use the standardized library module pattern with ES module syntax (import/export).
- **R-FWK-002** MUST: All core library imports (React, Next.js) MUST use static imports at the top of files in a consistent order: framework imports, third-party libraries, internal modules.
- **R-FWK-003** MUST: Production code in `app/` and `middleware/` directories MUST NOT contain CommonJS `require()` statements.
- **R-FWK-004** SHOULD: Dynamic imports MAY be used only for route-level code splitting and non-critical paths, not for core framework libraries.
- **R-FWK-005** SHOULD: TypeScript module resolution settings SHOULD be leveraged to ensure proper type checking across ES module boundaries.
- **R-FWK-006** SHOULD: Build tools (webpack, turbopack) SHOULD be configured to optimize ES module bundling and tree-shaking for production builds.

### Verify

```bash
# Check for CommonJS require statements in production code
grep -r "require(" --include="*.{js,jsx,ts,tsx,mjs}" app/ middleware/ 2>/dev/null | grep -v node_modules | wc -l | awk '{if ($1 == 0) print "PASS: No CommonJS require found"; else print "FAIL: Found " $1 " CommonJS require statements"}'

# Verify ES module imports are present in app and test directories
find app/ test/ -name "*.mjs" -o -name "*.tsx" -o -name "*.ts" 2>/dev/null | xargs grep -l "^import " | wc -l

# Check for module-related build errors
npm run build 2>&1 | grep -i "module" | grep -i "error" && echo "FAIL: Module build errors" || echo "PASS: Clean module build"
```

**Accept when:**
- All core library imports use ES module syntax (import/export) with zero CommonJS require() statements in production code (app/ and middleware/ directories)
- Build process completes successfully with proper ES module resolution and no module-related errors
- Test coverage includes integration tests for all framework integration points (middleware, adapters, route handlers) using the standardized pattern
- ESLint verification confirms no CommonJS patterns in specified directories

<enforcement>
Claude Code MUST NOT skip or defer verification. All three verify commands MUST pass before accepting changes to framework integration points. Violations in app/ or middleware/ directories MUST trigger CI build failure.
</enforcement>