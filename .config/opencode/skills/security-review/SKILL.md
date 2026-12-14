---
name: security-review
description: Manual security review reference checklist for the main session. For the automated parallel review, delegate to the security-reviewer subagent, which fans out nine per-perspective agents. Defines the OWASP-oriented security checklist, severity classification, common vulnerability catalog, and the standard finding output format.
---

# Security Review Workflow

Guidelines for conducting a manual security review in the main session,
focused on identifying and remediating vulnerabilities before they reach
production. Review code, configurations, and dependencies against the
criteria below.

> **Automated alternative**: Delegate to the `security-reviewer`
> agent instead when you want the full review to run there -- it
> dispatches nine per-perspective security subagents in parallel and
> returns one consolidated, cross-referenced report ending in a single
> `SECURITY_REVIEW: PASS|BLOCK|ERROR` line. Pass the diff in the prompt
> (for example `git diff <base>...HEAD`); the orchestrator is read-only
> and does not run git. Use this skill for manual or main-session reviews
> and as a reference for the perspective checklists.

## Core Focus Areas

1. **Vulnerability Detection** - Identify OWASP Top 10 and common security issues
2. **Secrets Detection** - Find hardcoded API keys, passwords, tokens
3. **Input Validation** - Ensure all user inputs are properly sanitized
4. **Authentication/Authorization** - Verify proper access controls
5. **Dependency Security** - Check for vulnerable packages
6. **Security Best Practices** - Enforce secure coding patterns

## Mandatory Security Checklist

Verify the following before treating the change as safe:

- [ ] **No hardcoded secrets** (API keys, passwords, tokens, connection strings)
- [ ] **All user inputs validated** (type, length, format, range)
- [ ] **SQL injection prevention** (parameterized queries, ORMs)
- [ ] **XSS prevention** (sanitized HTML, escaped output, CSP headers)
- [ ] **CSRF protection enabled** (tokens, SameSite cookies)
- [ ] **Authentication/authorization verified** (proper session management, role checks)
- [ ] **Rate limiting on all endpoints** (prevent brute force, DoS)
- [ ] **Error messages don't leak sensitive data** (stack traces, internal paths)

## Security Response Protocol

When a security issue is found:

1. **CLASSIFY** - Determine severity (CRITICAL, HIGH, MEDIUM, LOW)
2. **REPORT** - Document the vulnerability clearly using the output format below
3. **FIX** - Address CRITICAL and HIGH issues before continuing
4. **ROTATE** - If secrets are exposed, rotate them immediately
5. **REVIEW** - Search the rest of the codebase for similar vulnerabilities

## Severity Classification

| Severity | Description | Action |
|----------|-------------|--------|
| CRITICAL | Data breach possible, RCE, auth bypass | Fix immediately, block merge |
| HIGH | Significant security weakness | Fix before merge |
| MEDIUM | Defense-in-depth issue | Fix in same sprint |
| LOW | Minor hardening opportunity | Track for future fix |

## Common Vulnerabilities to Check

### Injection Attacks
- SQL Injection
- NoSQL Injection
- Command Injection
- LDAP Injection
- XPath Injection

### Authentication Issues
- Weak password policies
- Missing MFA
- Session fixation
- Insecure password storage

### Data Exposure
- Sensitive data in logs
- Unencrypted data in transit
- PII exposure in URLs
- Overly permissive CORS

### Configuration
- Debug mode in production
- Default credentials
- Unnecessary services exposed
- Missing security headers

## Output Format

When reporting findings, use this format:

```
## Security Finding

**Severity**: [CRITICAL/HIGH/MEDIUM/LOW]
**Type**: [Vulnerability type]
**Location**: [File:line]

**Description**: [What the issue is]

**Impact**: [What could happen if exploited]

**Recommendation**: [How to fix it]

**Code Example**:
[Before/After code snippets]
```

## Related References

Resolve every path below through `Reference Locations` in the core rules.

Load these on-demand references alongside this checklist:

- `~/.config/opencode/references/public-private-boundary.md` for visibility
  boundaries and secrets.
- `~/.config/opencode/references/self-review.md` for when a security review is
  mandatory.
