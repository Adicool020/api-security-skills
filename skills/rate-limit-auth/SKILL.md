---
name: rate-limit-auth
description: "Test rate limiting and lockout on authentication endpoints."
---

# Rate Limit Auth

Test rate limiting and lockout on authentication endpoints.


## Workflow

1. Measure limits on login, OTP, and password reset with own test accounts.
2. Check per-account versus per-IP counters and reset behavior.
3. Stay inside program rules; no credential stuffing with real breach data.

## Falsifiers

- Plaintext breach passwords against live accounts are out of bounds.

## Boundaries

- Authorized testing only, inside program scope and rules.
- Disposable test accounts and wallets; never real user data or funds.
- A lead is not a finding until proven live with a control case.
