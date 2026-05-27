# Enforce Input Validation and Sanitization for Security-Critical Operations: Additional Context Specific

These rules are ALWAYS ACTIVE for all code paths handling external input, user-provided data, or data crossing trust boundaries in security-sensitive contexts.

### Rules

- **R-VALIDATION-001** MUST: Validate all external input from API requests, user actions, and configuration files before processing in security-critical code paths.
- **R-VALIDATION-002** MUST: Sanitize user-provided data crossing trust boundaries before use in file system operations, database queries, or command execution.
- **R-VALIDATION-003** MUST: Implement whitelist validation (allow known-good patterns) rather than blacklist validation (block known-bad patterns) wherever possible.
- **R-VALIDATION-004** MUST: Perform validation as early as possible in request handlers, ideally before routing to business logic.
- **R-VALIDATION-005** SHOULD: Create centralized validation utility modules for common patterns (path validation, URL validation, identifier validation) to ensure consistency.
- **R-VALIDATION-006** SHOULD: Use schema validation libraries (Zod, Joi, JSON Schema) for structured data validation to reduce boilerplate and improve maintainability.
- **R-VALIDATION-007** SHOULD: Document validation rules and assumptions in code comments, especially for complex or security-critical validation logic.
- **R-VALIDATION-008** MAY: Apply additional context-specific validation rules based on the specific use case and security requirements of each component.

### Verify

```bash
# Check for unvalidated external input patterns
grep -r "req\.body\|req\.query\|req\.params" --include="*.ts" --include="*.js" | grep -v "validate\|sanitize\|schema" | head -20

# Check for file system operations with user input
rg "fs\.readFile\|fs\.writeFile\|path\.join" -A 3 | grep -B 3 "req\|input\|user" | head -30

# Check for validation test coverage
npm test -- --grep "validation|sanitization" --reporter json | jq '.tests[] | select(.title | contains("input"))'
```

**Accept when:**
- All external input handling code paths include explicit validation before processing, with no direct use of unvalidated user input in security-sensitive operations.
- Validation tests exist for all identified input validation points, covering both valid and invalid input cases including edge cases and attack vectors.
- Code review checklist includes input validation verification, and security scanning tools report no unvalidated input vulnerabilities.

<enforcement>
Claude Code MUST NOT skip or defer verification. Static analysis scanning for unvalidated input patterns MUST pass in CI/CD pipeline. Mandatory security-focused code review MUST verify validation is present for all changes touching input handling or API endpoints. Violations block merge and trigger security team triage.
</enforcement>