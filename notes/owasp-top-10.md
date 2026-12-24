# OWASP Top 10 — Study Notes

The OWASP Top 10 lists the most critical web application security risks. For each: what it is, and how to defend.

## 1. Broken Access Control
Users can act outside their permissions (e.g. viewing another user's data by changing an ID in the URL).
**Defend:** Enforce authorisation on the server for every request; deny by default; test with different user roles.

## 2. Cryptographic Failures
Sensitive data exposed due to weak or missing encryption (plain-text passwords, HTTP, weak hashing like MD5).
**Defend:** TLS everywhere; hash passwords with bcrypt/Argon2; never invent your own crypto.

## 3. Injection
Untrusted input reaches an interpreter — SQL injection, command injection, XSS is related.
**Defend:** Parameterised queries/prepared statements; validate and sanitise input; least-privilege DB accounts.

## 4. Insecure Design
Security flaws baked into the design itself, not just the code.
**Defend:** Threat modelling; secure design patterns; abuse-case thinking during requirements.

## 5. Security Misconfiguration
Default credentials, verbose errors, open cloud storage, unnecessary features enabled.
**Defend:** Harden configs; remove defaults; automate configuration checks; minimal installs.

## 6. Vulnerable and Outdated Components
Using libraries/frameworks with known CVEs.
**Defend:** Track dependencies; update regularly; scan with tools like Dependabot / pip-audit.

## 7. Identification and Authentication Failures
Weak passwords allowed, credential stuffing, broken session handling.
**Defend:** MFA; strong password policy; rate limiting; secure session tokens with expiry.

## 8. Software and Data Integrity Failures
Untrusted updates, compromised CI/CD pipelines, unsigned code.
**Defend:** Verify signatures/hashes of downloads; secure the build pipeline; review dependency changes.

## 9. Security Logging and Monitoring Failures
Attacks go undetected because nothing is logged or watched.
**Defend:** Log auth events and failures; alert on anomalies; protect logs from tampering.

## 10. Server-Side Request Forgery (SSRF)
The server is tricked into fetching attacker-controlled URLs (e.g. internal metadata endpoints).
**Defend:** Allow-list destinations; block private IP ranges; validate and sanitise URLs.

---
*Key takeaway: most breaches come from well-known, preventable issues. Secure defaults + testing + updates stop the majority.*
