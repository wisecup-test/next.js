# Enforce Input Validation and Sanitization for Security-Critical Operations: Validation Logic Centralized

These rules are ALWAYS ACTIVE for all code paths handling external input, user-provided data, or data crossing trust boundaries in security-sensitive contexts.

### Rules

- **R-VAL-001** SHOULD: Validation logic SHOULD be centralized in reusable functions or modules to ensure consistency across the codebase.

### Verify

```bash
# Check for unvalidated external input in security-critical code paths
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
Claude Code MUST NOT skip or defer verification. Automated static analysis scanning for unvalidated input patterns in CI/CD pipeline is mandatory. Mandatory security-focused code review for all changes touching input handling or API endpoints is required. Violation handling includes CI/CD pipeline failure if static analysis detects unvalidated input in security-critical code paths.
</enforcement>