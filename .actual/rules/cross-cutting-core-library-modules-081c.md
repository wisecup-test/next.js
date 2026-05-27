# Adopt Core Library Module Pattern for Framework Integration: Core Library Modules

These rules are ALWAYS ACTIVE for all Next.js app directory components, layouts, middleware implementations, custom adapters, server actions, API route handlers, and test files that validate framework integration behavior.

### Rules

- **R-CORE-001** MUST: All core library modules MUST be imported using ES module syntax (import/export) rather than CommonJS (require/module.exports) in production code within app/, middleware/, and adapter directories.
- **R-CORE-002** MUST: Static imports for core framework libraries (React, Next.js) MUST be placed at the top of files before third-party libraries and internal modules.
- **R-CORE-003** SHOULD: Dynamic imports SHOULD be used only for route-level code splitting and non-critical paths, not for core framework dependencies.
- **R-CORE-004** SHOULD: Library imports SHOULD be organized in consistent order: framework imports, third-party libraries, then internal modules.

### Verify

```bash
# Check for CommonJS require statements in production code
grep -r "require(" --include="*.{js,jsx,ts,tsx,mjs}" app/ middleware/ 2>/dev/null | grep -v node_modules | wc -l | awk '{if ($1 == 0) print "PASS: No CommonJS require found"; else print "FAIL: Found " $1 " CommonJS require statements"}'

# Verify ES module imports are present in app and test directories
find app/ test/ -name "*.mjs" -o -name "*.tsx" -o -name "*.ts" 2>/dev/null | xargs grep -l "^import " | wc -l

# Check build process completes without module errors
npm run build 2>&1 | grep -i "module" | grep -i "error" && echo "FAIL: Module build errors" || echo "PASS: Clean module build"
```

**Accept when:**
- All core library imports use ES module syntax (import/export) with zero CommonJS require() statements in production code (app/, middleware/ directories)
- Build process completes successfully with proper ES module resolution and no module-related errors
- Test coverage includes integration tests for all framework integration points (middleware, adapters, route handlers) using the standardized ES module pattern
- Static imports for core framework libraries appear at the top of files in consistent order

<enforcement>
Claude Code MUST NOT skip or defer verification. ESLint rules and CI/CD pipeline checks MUST enforce ES module syntax. Violations trigger automated build failures and architecture team review.
</enforcement>