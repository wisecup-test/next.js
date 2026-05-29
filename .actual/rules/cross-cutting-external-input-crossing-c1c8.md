# Enforce Input Validation and Sanitization for Security-Critical Operations: External Input Crossing

These rules are ALWAYS ACTIVE for all code paths handling external input, user-provided data, or data crossing trust boundaries in security-sensitive contexts.

### Rules

- **R-EIS-001** MUST: All external input crossing trust boundaries MUST be validated against a whitelist of acceptable values, formats, or patterns before processing.

### Verify

```bash
# Check for unvalidated req.body, req.query, req.params usage
grep -r "req\.body\|req\.query\|req\.params" --include="*.ts" --include="*.js" | grep -v "validate\|sanitize\|schema" | head -20

# Check for unvalidated file system operations with user input
rg "fs\.readFile\|fs\.writeFile\|path\.join" -A 3 | grep -B 3 "req\|input\|user" | head -30

# Run validation-focused tests
npm test -- --grep "validation|sanitization" --reporter json | jq '.tests[] | select(.title | contains("input"))'
```

**Accept when:**
- All external input handling code paths include explicit validation before processing, with no direct use of unvalidated user input in security-sensitive operations
- Validation tests exist for all identified input validation points, covering both valid and invalid input cases including edge cases and attack vectors
- Code review checklist includes input validation verification, and security scanning tools report no unvalidated input vulnerabilities

<enforcement>
Claude Code MUST NOT skip or defer verification. All external input crossing trust boundaries MUST be validated before use. Violations block CI/CD pipeline and code review merge.
</enforcement>