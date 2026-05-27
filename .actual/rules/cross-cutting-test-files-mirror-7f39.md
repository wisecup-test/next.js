# Adopt Core Library Module Pattern for Framework Integration: Test Files Mirror

These rules are ALWAYS ACTIVE for all Next.js app directory components, layouts, middleware implementations, custom adapters, server actions, API route handlers, and their corresponding test files.

### Rules

- **R-CORE-001** MUST: Test files MUST mirror the production library module structure to ensure integration testing accuracy.
- **R-CORE-002** MUST: All core library imports (React, Next.js) MUST use ES module syntax (import/export) with zero CommonJS require() statements in production code and test files.
- **R-CORE-003** MUST: Static imports MUST be used for core framework libraries; dynamic imports are only permitted for route-level code splitting and non-critical paths.
- **R-CORE-004** SHOULD: Library imports SHOULD be organized at the top of files in consistent order: framework imports, third-party libraries, internal modules.
- **R-CORE-005** SHOULD: TypeScript module resolution settings SHOULD be leveraged to ensure proper type checking across ES module boundaries.
- **R-CORE-006** MAY: Dynamic imports MAY be used for code-splitting in non-critical paths (EXC-002).
- **R-CORE-007** MAY: Legacy code MAY use CommonJS for compatibility with older Node.js runtimes (EXC-001), with documented justification and migration plan.

### Verify

```bash
# Check for CommonJS require statements in production and test code
grep -r "require(" --include="*.{js,jsx,ts,tsx,mjs}" app/ middleware/ test/ 2>/dev/null | grep -v node_modules | wc -l | awk '{if ($1 == 0) print "PASS: No CommonJS require found"; else print "FAIL: Found " $1 " CommonJS require statements"}'

# Verify ES module files exist and contain import statements
find app/ test/ -name "*.mjs" -o -name "*.tsx" -o -name "*.ts" 2>/dev/null | xargs grep -l "^import " 2>/dev/null | wc -l

# Check build process for module-related errors
npm run build 2>&1 | grep -i "module" | grep -i "error" && echo "FAIL: Module build errors" || echo "PASS: Clean module build"
```

**Accept when:**
- All core library imports use ES module syntax (import/export) with zero CommonJS require() statements in production code and test files
- Build process completes successfully with proper ES module resolution and no module-related errors
- Test coverage includes integration tests for all framework integration points (middleware, adapters, route handlers) using the standardized pattern
- Test files mirror the production library module structure for all Next.js app directory components and layouts

<enforcement>
Clause Code MUST NOT skip or defer verification. ESLint rules enforcing ES module syntax, CI/CD pipeline verification commands, code review checklists, and automated bundle analysis are mandatory. Violations in app/ or middleware/ directories cause CI build failure and automatic architecture team review flags.
</enforcement>