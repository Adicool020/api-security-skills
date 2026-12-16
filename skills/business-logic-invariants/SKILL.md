---
name: business-logic-invariants
description: "Test business-logic flaws and race conditions scanners cannot find."
---

# Business Logic Invariants

Test business-logic flaws and race conditions scanners cannot find.


## Workflow

1. Model invariants: conservation of value, uniqueness, monotonicity, exclusivity.
2. Build an actor by action by resource matrix; abuse state machines by skipping, reordering, replaying steps.
3. Prove concurrency bugs with controlled parallel requests on own test data.

## Falsifiers

- Effects that cancel to net zero in the real formulas are not findings.

## Boundaries

- Authorized testing only, inside program scope and rules.
- Disposable test accounts and wallets; never real user data or funds.
- A lead is not a finding until proven live with a control case.
