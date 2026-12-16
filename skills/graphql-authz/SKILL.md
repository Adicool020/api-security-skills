---
name: graphql-authz
description: "Test GraphQL authorization, introspection, and batching abuse."
---

# Graphql Authz

Test GraphQL authorization, introspection, and batching abuse.


## Workflow

1. Check field-level authorization with two test accounts.
2. Test nested object traversal for ownership checks on child resources.
3. Measure batching and alias amplification against rate limits.

## Falsifiers

- Introspection alone is usually informational without data exposure.

## Boundaries

- Authorized testing only, inside program scope and rules.
- Disposable test accounts and wallets; never real user data or funds.
- A lead is not a finding until proven live with a control case.
