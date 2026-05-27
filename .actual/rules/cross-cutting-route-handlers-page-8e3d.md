# Adopt Async/Await Concurrency Model for Server Actions and Route Handlers: Route Handlers Page

These rules are ALWAYS ACTIVE for all JavaScript/TypeScript code in app-dir routes, server actions, and API handlers in both development and production environments.

### Rules

- **R-ASYNC-001** MUST: Route handlers (page.tsx, route.ts) that perform I/O operations MUST use async/await syntax.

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
Claude Code MUST NOT skip or defer verification. Pre-commit hooks and CI pipeline MUST enforce @typescript-eslint/no-floating-promises and @typescript-eslint/require-await rules. Code review MUST verify async/await patterns before approval. Violations block commits and PR merges. Exceptions require tech lead approval and documentation with EXC-001 or EXC-002 reference.
</enforcement>