# Adopt Core Library Module Pattern for Framework Integration: Library Modules Organized

These rules are ALWAYS ACTIVE for all Next.js app directory components, middleware implementations, custom adapters, server actions, API route handlers, and test files that validate framework integration behavior.

### Rules

- **R-LIB-001** SHOULD: Library modules SHOULD be organized by architectural concern (routing, middleware, adapters) to maintain clear separation of responsibilities.
- **R-LIB-002** MUST: Core library imports MUST use ES module syntax (import/export) with zero CommonJS require() statements in production code within app/ and middleware/ directories.
- **R-LIB-003** SHOULD: Static imports SHOULD be used for core framework libraries (React, Next.js) and dynamic imports SHOULD only be used for route-level code splitting.
- **R-LIB-004** SHOULD: Library imports SHOULD be organized at the top of files in consistent order: framework imports, third-party libraries, internal modules.
- **R-LIB-005** SHOULD: TypeScript module resolution settings SHOULD be leveraged to ensure proper type checking across ES module boundaries.
- **R-LIB-006** SHOULD: Build tools (webpack, turbopack) SHOULD be configured to optimize ES module bundling and tree-shaking for production builds.

### Verify

```bash
# Check for CommonJS require statements in production code
grep -r "require(" --include="*.{js,jsx,ts,tsx,mjs}" app/ middleware/ | grep -v node_modules | wc -l | awk '{if ($1 == 0) print "PASS: No CommonJS require found"; else print "FAIL: Found " $1 " CommonJS require statements"}'

# Verify ES module imports are present
find app/ test/ -name "*.mjs" -o -name "*.tsx" -o -name "*.ts" | xargs grep -l "^import " | wc -l

# Check build process completes without module errors
npm run build 2>&1 | grep -i "module" | grep -i "error" && echo "FAIL: Module build errors" || echo "PASS: Clean module build"
```

**Accept when:**
- All core library imports use ES module syntax (import/export) with zero CommonJS require() statements in production code
- Build process completes successfully with proper ES module resolution and no module-related errors
- Test coverage includes integration tests for all framework integration points (middleware, adapters, route handlers) using the standardized pattern
- Library modules are organized by architectural concern with clear separation between routing, middleware, and adapter implementations

<enforcement>
Claude Code MUST NOT skip or defer verification. All rules in this file are mandatory for code within the specified scope. Violations in app/ or middleware/ directories MUST trigger CI build failure and architecture team review.
</enforcement>