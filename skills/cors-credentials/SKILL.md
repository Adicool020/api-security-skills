---
name: cors-credentials
description: "Test CORS with credentials for real cross-origin data access."
---

# Cors Credentials

Test CORS with credentials for real cross-origin data access.


## Workflow

1. Send actual requests with a hostile Origin; check Allow-Origin and Allow-Credentials together.
2. Confirm the response is readable cross-origin and carries sensitive data or actions.
3. Note auth style: bearer tokens are not exposed by CORS alone.

## Falsifiers

- Preflight reflection alone is not a finding.

## Boundaries

- Authorized testing only, inside program scope and rules.
- Disposable test accounts and wallets; never real user data or funds.
- A lead is not a finding until proven live with a control case.
