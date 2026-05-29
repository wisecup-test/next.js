# Standardize Environment Variable Access for Runtime Configuration: Deployment Specific Identifiers

Status: proposed
Date: 2024-01-15
Deciders: Detection Pipeline (automated)

## Activation

This ADR is ACTIVE for all runtime configuration access patterns in Next.js applications, including API routes, pages, app router components, and configuration files.

## Context

- Next.js applications require consistent access to environment variables across multiple runtime contexts including API routes, server components, edge functions, and build-time configuration
- The deployment-id-handling pattern demonstrates a need for standardized environment variable access to support deployment tracking, feature flags, and runtime configuration
- Different execution environments (Node.js runtime, Edge runtime, build-time) require unified patterns for accessing process.env and configuration values
- Test evidence shows 13 files accessing environment variables with 87.07% confidence, indicating a well-established architectural pattern
- Configuration management spans both next.config.js build-time settings and runtime environment variable access in application code

## Problem Statement

Applications need a consistent, reliable mechanism to access environment variables and configuration values across heterogeneous runtime environments (Node.js, Edge, build-time) without introducing inconsistencies, security vulnerabilities, or deployment-specific coupling that would make code difficult to test, deploy, or maintain across different environments.

## Decision

1. SHOULD: Deployment-specific identifiers (deployment IDs, environment names) SHOULD be accessed through dedicated environment variables rather than hardcoded values

## Policy Block

- SHOULD Deployment-specific identifiers (deployment IDs, environment names) SHOULD be accessed through dedicated environment variables rather than hardcoded values

In scope:
- All Next.js API routes (pages/api/*)
- All Next.js pages and app router components
- Edge runtime functions and middleware
- next.config.js and other build-time configuration files
- Server-side rendering (SSR) and server components
- Test files that verify environment-dependent behavior

Out of scope:
- Third-party library internal configuration mechanisms
- Node.js native modules that require different configuration approaches
- Build tool configurations (webpack, babel) that use their own configuration systems
- Development-only tooling that doesn't affect production runtime

Exceptions:
- EXC-001: Dynamic environment variable access is required for framework internals or plugin systems that must iterate over unknown variable names
- EXC-002: Legacy code migration where immediate refactoring would introduce unacceptable risk

## Rationale

- Pattern detected across 13 files with 87.07% confidence indicates this is a well-established, proven approach in the Next.js ecosystem
- Explicit environment variable access enables Next.js build-time optimization and tree-shaking, improving bundle size and performance
- The NEXT_PUBLIC_ prefix convention provides clear security boundaries between server and client code, preventing accidental exposure of secrets
- Consistent environment variable access patterns improve testability by making dependencies explicit and mockable across different runtime contexts

## Consequences

Positive:
- Clear security boundaries between server-side and client-side environment variables reduce risk of credential exposure
- Build-time optimization through static analysis of environment variable usage improves application performance
- Consistent patterns across API routes, pages, and app router components reduce cognitive load and onboarding time
- Explicit environment variable references improve code searchability and refactoring safety

Negative:
- Requires discipline to maintain NEXT_PUBLIC_ prefix convention and avoid accidental exposure of server variables
- Static environment variable access limits flexibility for dynamic configuration scenarios
- May require additional abstraction layers for complex configuration validation and type safety
- Build-time environment variable resolution can create confusion when values differ between build and runtime

## Alternatives

- Use a centralized configuration service (e.g., AWS AppConfig, Consul) for all runtime configuration (rejected)
  Rejected because: Introduces external dependencies, increases latency for configuration access, and adds operational complexity for simple environment variable needs. The detected pattern shows direct process.env access is sufficient for the majority of use cases.
  When valid: Consider for applications with complex multi-environment configuration requirements, frequent runtime configuration changes, or need for centralized configuration auditing
- Implement a custom configuration loader that reads from multiple sources (env files, JSON, remote APIs) (rejected)
  Rejected because: Adds unnecessary abstraction layer that conflicts with Next.js built-in environment variable handling and optimization capabilities. Pattern evidence shows direct process.env access is the established convention.
  When valid: Valid for applications that must support multiple configuration sources or have complex configuration inheritance requirements
- Use runtime configuration injection through request headers or cookies (rejected)
  Rejected because: Creates security risks by allowing client-controlled configuration, increases complexity, and bypasses Next.js optimization. Not aligned with detected pattern of build-time and server-side environment variable access.
  When valid: Only valid for user-specific preferences or feature flags that must vary per-request, not for application-level configuration

## Risks

- Developers may accidentally expose server-side secrets by forgetting to check for NEXT_PUBLIC_ prefix before using variables in client code
  Mitigation: Implement linting rules to detect server-only environment variable usage in client-side code. Add code review checklist items for environment variable changes. Use TypeScript types to enforce separation.
  Owner: Security team and engineering leads
- Environment variable values may differ between build time and runtime, causing unexpected behavior in deployed applications
  Mitigation: Document which variables are resolved at build time vs runtime. Implement deployment validation tests that verify critical environment variables. Use deployment-id pattern to track environment-specific builds.
  Owner: DevOps and platform engineering team
- Missing or misconfigured environment variables may cause silent failures or degraded functionality
  Mitigation: Implement startup validation that checks for required environment variables. Provide clear error messages with remediation steps. Use schema validation libraries for complex configuration.
  Owner: Engineering team

## Implementation Notes

- Create a centralized env.ts or config.ts module that exports typed configuration objects derived from process.env, providing a single source of truth
- Use TypeScript declaration merging to extend ProcessEnv interface with application-specific environment variables for type safety
- Implement environment variable validation at application startup using libraries like zod or joi to fail fast on misconfiguration
- Document all environment variables in README.md or .env.example with descriptions, required/optional status, and default values
- For deployment-id-handling pattern specifically, use NEXT_PUBLIC_DEPLOYMENT_ID or similar for tracking deployment versions across environments

## Continuation Context


Verify commands:
- grep -r 'process\.env\[' --include='*.ts' --include='*.tsx' --include='*.js' --include='*.jsx' . | grep -v 'test' | wc -l | awk '{if ($1 == 0) print "PASS: No dynamic env access"; else print "FAIL: Found dynamic env access"}'
- grep -r 'NEXT_PUBLIC_' --include='*.tsx' --include='*.jsx' app/components pages/components | grep 'process\.env' || echo 'PASS: Client components use NEXT_PUBLIC_ prefix'
- test -f .env.example && echo 'PASS: Environment variable documentation exists' || echo 'WARN: Missing .env.example'

Accept when:
- All environment variable access uses static property access (process.env.VAR_NAME) with no dynamic key construction
- Client-side code only accesses environment variables with NEXT_PUBLIC_ prefix
- All required environment variables are documented in .env.example or equivalent documentation
- Application startup includes validation for required environment variables with clear error messages

## Enforcement

- Verified by: ESLint rules checking for dynamic process.env access patterns
- Verified by: Code review checklist verification for environment variable changes
- Verified by: CI/CD pipeline tests that validate environment variable configuration
- Verified by: TypeScript type checking for environment variable access through typed configuration module
- Violation handling: ESLint violations block PR merge until resolved
- Violation handling: Code review identifies violations and requests changes before approval
- Violation handling: CI/CD pipeline failures prevent deployment of misconfigured applications
- Violation handling: Security scanning tools flag potential secret exposure in client bundles
- Exception process: Developer submits exception request with justification to architecture review board
- Exception process: Security team reviews for potential credential exposure risks
- Exception process: Exception approval requires documented mitigation plan and timeline for remediation if temporary
- Exception process: Approved exceptions are tracked in ADR amendments or exception registry