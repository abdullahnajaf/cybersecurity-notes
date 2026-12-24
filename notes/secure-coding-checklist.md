# Secure Coding Checklist

The checklist I apply to my own projects.

## Input handling
- [ ] Validate all input (type, length, format, range) on the server side
- [ ] Use parameterised queries — never build SQL with string concatenation
- [ ] Encode output to prevent XSS
- [ ] Never pass user input directly to shell commands

## Authentication & sessions
- [ ] Hash passwords with bcrypt/Argon2 — never plain text, never MD5/SHA1
- [ ] Enforce strong passwords + support MFA
- [ ] Rate-limit login attempts
- [ ] Expire sessions; use secure, HttpOnly cookies

## Authorisation
- [ ] Check permissions on every request, server-side
- [ ] Deny by default
- [ ] Test as a low-privilege user (can I see others' data?)

## Secrets & configuration
- [ ] No secrets in code or git history — use environment variables / secret stores
- [ ] `.gitignore` covers `.env`, keys, credentials
- [ ] Remove default credentials; disable unused features
- [ ] Error messages don't leak stack traces or internal details

## Dependencies & updates
- [ ] Keep dependencies minimal and updated
- [ ] Scan for known vulnerabilities (Dependabot, pip-audit)
- [ ] Verify hashes/signatures of downloaded software

## Testing & pipeline
- [ ] Unit tests run automatically before deployment
- [ ] CI/CD credentials stored in the pipeline's credential store
- [ ] Add SAST (e.g. Bandit for Python) to the pipeline

## Logging & monitoring
- [ ] Log authentication successes and failures
- [ ] Alert on repeated failures (possible brute force)
- [ ] Never log passwords or tokens
