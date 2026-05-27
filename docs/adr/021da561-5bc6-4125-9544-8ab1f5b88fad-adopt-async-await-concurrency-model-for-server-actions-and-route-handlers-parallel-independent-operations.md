# Adopt Async/Await Concurrency Model for Server Actions and Route Handlers: Parallel Independent Operations

Status: proposed
Date: 2025-01-17
Deciders: Detection Pipeline (automated)

## Activation

This ADR is ACTIVE for all JavaScript/TypeScript code in app-dir routes, server actions, and API handlers. Applies to both development and production environments.

## Context

- Modern Next.js App Router architecture requires handling asynchronous operations for server actions, data fetching, and route handlers
- The codebase exhibits consistent use of async/await patterns across 15 files with 89.85% confidence, indicating a standardized concurrency approach
- Server-side rendering and server actions necessitate a clear concurrency model to handle parallel routes, dynamic parameters, and navigation state
- JavaScript's evolution from callback-based to Promise-based to async/await patterns provides native language support for structured concurrency
- The pattern appears in critical paths including parallel routes, catchall routes, server actions, and instrumentation code, suggesting architectural significance

## Problem Statement

Without a standardized concurrency model, asynchronous operations in server components, actions, and route handlers become inconsistent, error-prone, and difficult to maintain. Mixed paradigms (callbacks, promises, async/await) create cognitive overhead, complicate error handling, and reduce code reliability. The codebase needs a unified approach to handle concurrent operations, especially in complex scenarios like parallel routes, server actions with redirects, and dynamic route generation.

## Decision

1. SHOULD: Parallel independent operations SHOULD use Promise.all() or Promise.allSettled() with await

## Policy Block

- SHOULD Parallel independent operations SHOULD use Promise.all() or Promise.allSettled() with await

In scope:
- All server actions defined with 'use server' directive
- Next.js App Router route handlers (page.tsx, layout.tsx, route.ts)
- API route handlers in app directory
- Server components performing data fetching or I/O
- Middleware and instrumentation hooks
- generateStaticParams and generateMetadata functions

Out of scope:
- Legacy Pages Router API routes (may use existing patterns)
- Third-party library code not under direct control
- Build-time scripts and tooling configuration
- Pure synchronous utility functions with no I/O

Exceptions:
- EXC-001: Integrating with legacy callback-based APIs that cannot be promisified
- EXC-002: Performance-critical paths where Promise overhead is measured and significant

## Rationale

- Pattern detected across 15 files with 89.85% confidence indicates this is an established architectural standard in the codebase
- Async/await provides superior readability and maintainability compared to promise chains or callbacks, reducing cognitive load for developers
- Native language support in modern JavaScript/TypeScript ensures broad compatibility and tooling support without additional dependencies
- Consistent concurrency model simplifies code review, testing, and debugging by establishing predictable control flow patterns
- Next.js App Router architecture is designed around async server components and actions, making async/await the natural fit

## Consequences

Positive:
- Improved code readability with linear, synchronous-looking code for asynchronous operations
- Simplified error handling through standard try-catch blocks instead of promise rejection handling
- Better stack traces and debugging experience in async/await compared to promise chains
- Consistent patterns across the codebase reduce onboarding time for new developers
- Natural integration with Next.js App Router server components and actions architecture

Negative:
- Developers must understand async/await semantics and common pitfalls (e.g., forgetting await, sequential vs parallel execution)
- Potential performance issues if developers use sequential await instead of Promise.all() for independent operations
- Legacy code using callbacks or promise chains requires refactoring to align with the standard
- Async functions always return promises, which may add overhead for simple synchronous operations

## Alternatives

- Continue using mixed concurrency patterns (callbacks, promises, async/await) based on developer preference (rejected)
  Rejected because: Inconsistent patterns increase cognitive load, complicate code review, and make the codebase harder to maintain. The detection of 89.85% confidence in async/await usage indicates the codebase has already converged on this pattern.
  When valid: Never - consistency is critical for maintainability
- Use raw Promise chains with .then()/.catch() as the standard pattern (rejected)
  Rejected because: Promise chains are harder to read, especially with complex control flow. Error handling is more verbose and error-prone. Async/await is the modern standard with better tooling support.
  When valid: Only when integrating with legacy APIs that require promise chaining
- Adopt a reactive programming model (RxJS, observables) for concurrency (rejected)
  Rejected because: Adds significant complexity and learning curve. Overkill for the typical use cases in server actions and route handlers. Would require major refactoring and additional dependencies.
  When valid: For complex event streams or real-time data processing where reactive patterns provide clear benefits

## Risks

- Developers may forget to await async calls, leading to unhandled promise rejections and race conditions
  Mitigation: Enable ESLint rules (no-floating-promises, require-await) and TypeScript strict mode. Implement automated testing for async operations. Provide team training on async/await best practices.
  Owner: Engineering team with support from tech leads
- Sequential await usage instead of parallel execution may degrade performance in data-fetching scenarios
  Mitigation: Code review guidelines emphasizing Promise.all() for independent operations. Performance monitoring to detect slow routes. Document patterns for parallel execution in team wiki.
  Owner: Engineering team and performance monitoring
- Legacy code refactoring may introduce bugs when converting from callbacks/promises to async/await
  Mitigation: Require comprehensive test coverage before refactoring. Use incremental migration strategy. Peer review all refactoring PRs with focus on control flow correctness.
  Owner: Development team with QA validation

## Implementation Notes

- Configure ESLint with @typescript-eslint/no-floating-promises and @typescript-eslint/require-await rules to catch common mistakes
- For parallel operations, use Promise.all([op1(), op2()]) pattern. For operations where some may fail, use Promise.allSettled()
- When converting legacy code, ensure error handling is preserved: callbacks with error-first pattern need try-catch blocks in async/await
- Server actions should handle errors gracefully and return appropriate error states rather than throwing unhandled exceptions
- Document common patterns in team wiki: parallel execution, error handling, timeout handling, and cancellation patterns

## Continuation Context


Verify commands:
- grep -r "function.*async" app/ --include="*.ts" --include="*.tsx" --include="*.js" | wc -l
- eslint app/ --rule '@typescript-eslint/no-floating-promises: error' --rule '@typescript-eslint/require-await: warn'
- grep -r "\.then(" app/ --include="*.ts" --include="*.tsx" | grep -v node_modules | wc -l

Accept when:
- All server actions and route handlers use async/await syntax (verified by grep showing >90% async function usage)
- ESLint checks pass with no-floating-promises and require-await rules enabled
- Code review checklist includes verification of async/await patterns and parallel execution opportunities
- Legacy promise chain usage is minimal (<10% of async operations) and documented with justification

## Enforcement

- Verified by: ESLint pre-commit hooks with @typescript-eslint/no-floating-promises and @typescript-eslint/require-await rules
- Verified by: CI pipeline runs linting checks and fails on violations
- Verified by: Code review checklist includes async/await pattern verification
- Verified by: Automated tests verify async operations complete correctly and handle errors
- Violation handling: Pre-commit hooks block commits with floating promises or missing await statements
- Violation handling: CI pipeline fails and blocks PR merge if linting rules are violated
- Violation handling: Code review feedback requires refactoring to async/await before approval
- Violation handling: Post-merge violations trigger automated issues for remediation in next sprint
- Exception process: Developer documents exception rationale in code comments with EXC-001 or EXC-002 reference
- Exception process: Tech lead reviews and approves exception in PR review with explicit comment
- Exception process: Exception is logged in architecture decision log with justification and time-bound review date
- Exception process: Exceptions are reviewed quarterly to determine if they can be eliminated