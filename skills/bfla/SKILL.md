---
name: bfla
description: "Test broken function-level authorization on role-sensitive endpoints."
---

# Bfla

Test broken function-level authorization on role-sensitive endpoints.


## Workflow

1. Map admin and privileged functions; call them with low-privilege and anonymous sessions.
2. Check method variants and versioned routes for missing role checks.

## Falsifiers

- A hidden UI button is not an authorization control.

## Boundaries

- Authorized testing only, inside program scope and rules.
- Disposable test accounts and wallets; never real user data or funds.
- A lead is not a finding until proven live with a control case.
