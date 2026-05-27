# Adopt Core Library Module Pattern for Framework Integration: Core Library Dependencies

These rules are ALWAYS ACTIVE for all Next.js app directory components, layouts, middleware implementations, custom adapters, server actions, API route handlers, and test files that validate framework integration behavior.

### Rules

- **R-CORE-001** SHOULD: Core library dependencies SHOULD be explicitly declared in package manifests rather than relying on transitive dependencies.
- **R-CORE-002** MUST: Use static imports for core framework libraries (React, Next.js) in production code.
- **R-CORE-003** SHOULD: Use dynamic imports only for route-level code splitting and non-critical paths.
- **R-CORE-004** SHOULD: Organize library imports at the top of files in consistent order: framework imports, third-party libraries, internal modules.
- **R-CORE-005** MUST: Prohibit CommonJS require() statements in app/ and middleware/ directories; use ES module syntax exclusively.
- **R-CORE-006** SHOULD: Leverage TypeScript's module resolution settings to ensure proper type checking across ES module boundaries.
- **R-CORE-007** SHOULD: Configure build tools (webpack, turbopack) to optimize ES module bundling and tree-shaking for production builds.

### Verify

```bash
# Check for CommonJS require statements in production code
grep -r "require(" --include="*.{js,jsx,ts,tsx,mjs}" app/ middleware/ 2>/dev/null | grep -v node_modules | wc -l | awk '{if ($1 == 0) print "PASS: No CommonJS require found"; else print "FAIL: Found " $1 " CommonJS require statements"}'

# Verify ES module imports are present in app and test directories
find app/ test/ -name "*.mjs" -o -name "*.tsx" -o -name "*.ts" 2>/dev/null | xargs grep -l "^import " 2>/dev/null | wc -l

# Check build process completes without module-related errors
npm run build 2>&1 | grep -i "module" | grep -i "error" && echo "FAIL: Module build errors" || echo "PASS: Clean module build"
```

**Accept when:**
- All core library imports use ES module syntax (import/export) with zero CommonJS require() statements in production code (app/ and middleware/ directories)
- Build process completes successfully with proper ES module resolution and no module-related errors
- Test coverage includes integration tests for all framework integration points (middleware, adapters, route handlers) using the standardized pattern
- Bundle analysis confirms proper tree-shaking effectiveness and module structure optimization

<enforcement>
Claude Code MUST NOT skip or defer verification. All rules in this file are mandatory for code in scope. Violations in app/ or middleware/ directories MUST cause CI build failure. Pull requests with violations MUST be automatically flagged for architecture team review.
</enforcement>