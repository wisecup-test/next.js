# Adopt Async/Await Concurrency Model for Server Actions and Route Handlers: Parallel Independent Operations

These rules are ALWAYS ACTIVE for all JavaScript/TypeScript code in app-dir routes, server actions, API handlers, server components, middleware, instrumentation hooks, and metadata generation functions.

### Rules

- **R-ASYNC-001** SHOULD: Parallel independent operations SHOULD use Promise.all() or Promise.allSettled() with await.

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
Claude Code MUST NOT skip or defer verification. ESLint pre-commit hooks with @typescript-eslint/no-floating-promises and @typescript-eslint/require-await rules are mandatory. CI pipeline must run linting checks and fail on violations. Code review must verify async/await patterns before approval.
</enforcement>