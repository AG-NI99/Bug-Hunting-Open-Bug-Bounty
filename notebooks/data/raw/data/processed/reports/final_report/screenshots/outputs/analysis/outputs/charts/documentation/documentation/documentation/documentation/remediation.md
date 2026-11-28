
# Security Remediation Guidelines

This document describes general recommendations for addressing common web application security weaknesses.

## 1. Cross-Site Scripting (XSS)
- Apply context-aware output encoding.
- Validate and sanitize untrusted input.
- Use a suitable Content Security Policy.

## 2. SQL Injection
- Use parameterized queries.
- Avoid building SQL queries through string concatenation.
- Apply least-privilege database permissions.

## 3. Cross-Site Request Forgery (CSRF)
- Use anti-CSRF tokens.
- Configure secure SameSite cookie attributes.
- Verify request origin where appropriate.

## 4. Authentication and Session Security
- Use secure session management.
- Set HttpOnly, Secure, and appropriate SameSite cookie attributes.
- Apply strong authentication and session expiration controls.

## 5. Verification
- Retest fixes only with authorization.
- Record the verification date and outcome.
- Document any remaining limitations.

These are general recommendations, not claims that these vulnerabilities were discovered in the target.
