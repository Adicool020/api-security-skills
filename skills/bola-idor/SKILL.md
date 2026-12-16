---
name: bola-idor
description: "Test broken object-level authorization with two policy-legal test accounts."
---

# Bola Idor

Test broken object-level authorization with two policy-legal test accounts.


## Workflow

1. Create own and second test accounts under program rules.
2. Swap object IDs across accounts for read and write paths, including nested resources.
3. Save real requests and responses with version and date.

## Falsifiers

- Never enumerate real user objects to prove an IDOR.
- Header-only or scanner-only claims fail without data crossing the boundary.

## Boundaries

- Authorized testing only, inside program scope and rules.
- Disposable test accounts and wallets; never real user data or funds.
- A lead is not a finding until proven live with a control case.
