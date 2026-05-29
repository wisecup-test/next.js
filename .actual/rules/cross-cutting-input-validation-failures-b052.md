# Enforce Input Validation and Sanitization for Security-Critical Operations: Input Validation Failures

These rules are ALWAYS ACTIVE for all code paths handling external input, user-provided data, or data crossing trust boundaries in security-sensitive contexts.

### Rules

- **R-INPUT-001** SHOULD: Input validation failures SHOULD be logged with sufficient detail for security monitoring while avoiding exposure of sensitive data.

### Verify

```bash
# Check for unvalidated request body, query, and params usage
grep -r "req\.body\|req\.query\|req\.params" --include="*.ts" --include="*.js" | grep -v "validate\|sanitize\|schema" | head -20

# Check for file system operations with user input
rg "fs\.readFile\|fs\.writeFile\|path\.join" -A 3 | grep -B 3 "req\|input\|user" | head -30

# Run validation-focused tests
npm test -- --grep "validation|sanitization" --reporter json | jq '.tests[] | select(.title | contains("input"))'
```

**Accept when:**
- All external input handling code paths include explicit validation before processing, with no direct use of unvalidated user input in security-sensitive operations
- Validation tests exist for all identified input validation points, covering both valid and invalid input cases including edge cases and attack vectors
- Code review checklist includes input validation verification, and security scanning tools report no unvalidated input vulnerabilities

<enforcement>
Claude Code MUST NOT skip or defer verification of input validation rules. Static analysis scanning, mandatory security-focused code review, and test coverage verification are required before accepting changes that touch input handling or API endpoints.
</enforcement>