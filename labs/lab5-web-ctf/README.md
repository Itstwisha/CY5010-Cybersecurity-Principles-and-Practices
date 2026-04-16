# Lab 5 — Web Security CTF

**Platform:** https://cy5010.ctf.mscy.org

## Vulnerability Categories Covered

| Category | Description |
|----------|-------------|
| Input validation weaknesses | Server trusts user-supplied data without sanitizing |
| Authentication & access control | Bypassing login, IDOR (Insecure Direct Object Reference) |
| Improper input handling | XSS, injection — user input rendered/executed |
| Server-side logic flaws | Business logic bugs — correct auth but wrong authorization |
| Basic web exploitation | Combining techniques to achieve goals |

## Key Concepts

### IDOR (Insecure Direct Object Reference)
Server authorizes based on being logged in — but doesn't check if you're authorized for that specific object.
```
/profile?id=42  →  change to  →  /profile?id=43
```
Server serves another user's profile without checking ownership.  
Fix: server-side authorization check on every object, not just session check.

### Input Validation vs Server-Side Logic Flaw
| | Input Validation Failure | Server-Side Logic Flaw |
|--|--------------------------|----------------------|
| Root cause | User input not sanitized/validated | Business logic error in server code |
| Example | XSS via comment field, SQLi via login | Discount applies even when it shouldn't, negative quantity orders |
| Fix | Sanitize/validate all input | Fix the logic, not just the input |

### What makes a server-side logic flaw different from injection?
- **Injection:** Attacker supplies malicious input that gets interpreted as code/query
- **Logic flaw:** Input is valid but the server's decision-making process is flawed — attacker uses intended functionality in unintended ways

## General Web Exploitation Mindset
1. Every input is a potential attack surface
2. What the server EXPECTS ≠ what it should TRUST
3. Client-side controls (JS validation, hidden fields) provide zero security
4. Always check: what happens if I change this value? skip this step? supply negative input?
