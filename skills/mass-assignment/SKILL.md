---
name: mass-assignment
description: "Test hidden writable fields in create and update payloads."
---

# Mass Assignment

Test hidden writable fields in create and update payloads.


## Workflow

1. Add fields such as role, balance, owner, or verified flags to requests.
2. Compare stored state, not just the response body.

## Falsifiers

- Accepted-but-ignored fields are not findings; prove state change.

## Boundaries

- Authorized testing only, inside program scope and rules.
- Disposable test accounts and wallets; never real user data or funds.
- A lead is not a finding until proven live with a control case.
