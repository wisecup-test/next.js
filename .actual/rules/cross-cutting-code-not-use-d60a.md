# Adopt Async/Await Concurrency Model for Server Actions and Route Handlers: Code Not Use

These rules are ALWAYS ACTIVE for all server actions defined with 'use server' directive, Next.js App Router route handlers (page.tsx, layout.tsx, route.ts), API route handlers in app directory, server components performing data fetching or I/O, middleware and instrumentation hooks, and generateStaticParams and generateMetadata functions.

### Rules

- **R-ASYNC-001** SHOULD NOT: Code SHOULD NOT use raw Promise constructors when async/await can express the same logic.

### Verify

```bash
# Count async functions in app directory
grep -r "function.*async" app/ --include="*.ts" --include="*.tsx" --include="*.js" | wc -l

# Run ESLint with async/await rules
eslint app/ --rule '@typescript-eslint/no-floating-promises: error' --rule '@typescript-eslint/require-await: warn'

# Count remaining promise chain usage
grep -r "\.then(" app/ --include="*.ts" --include="*.tsx" | grep -v node_modules | wc -l
```

**Accept when:**
- All server actions and route handlers use async/await syntax (verified by grep showing >90% async function usage)
- ESLint checks pass with no-floating-promises and require-await rules enabled
- Code review checklist includes verification of async/await patterns and parallel execution opportunities
- Legacy promise chain usage is minimal (<10% of async operations) and documented with justification

<enforcement>
Clause Code MUST NOT skip or defer verification. ESLint pre-commit hooks with @typescript-eslint/no-floating-promises and @typescript-eslint/require-await rules are mandatory. CI pipeline must run linting checks and fail on violations. Code review must include async/await pattern verification before approval.
</enforcement>