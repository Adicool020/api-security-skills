---
name: ssrf-boundary
description: "Test SSRF boundaries toward internal services and cloud metadata."
---

# Ssrf Boundary

Test SSRF boundaries toward internal services and cloud metadata.


## Workflow

1. Probe URL-fetch features with controlled external endpoints first.
2. Test redirect chains, DNS rebinding defenses, and allowlist parsing.
3. Confirm what internal response data actually returns.

## Falsifiers

- A blind callback without data or action is lower severity; say so.

## Boundaries

- Authorized testing only, inside program scope and rules.
- Disposable test accounts and wallets; never real user data or funds.
- A lead is not a finding until proven live with a control case.
