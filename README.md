# api-security-skills

API security testing skills for authorized targets: authorization, CORS, GraphQL, SSRF, and business logic.

## Skills

| Skill | What it covers |
|---|---|
| [bola-idor](skills/bola-idor/SKILL.md) | Test broken object-level authorization with two policy-legal test accounts. |
| [bfla](skills/bfla/SKILL.md) | Test broken function-level authorization on role-sensitive endpoints. |
| [mass-assignment](skills/mass-assignment/SKILL.md) | Test hidden writable fields in create and update payloads. |
| [cors-credentials](skills/cors-credentials/SKILL.md) | Test CORS with credentials for real cross-origin data access. |
| [rate-limit-auth](skills/rate-limit-auth/SKILL.md) | Test rate limiting and lockout on authentication endpoints. |
| [graphql-authz](skills/graphql-authz/SKILL.md) | Test GraphQL authorization, introspection, and batching abuse. |
| [ssrf-boundary](skills/ssrf-boundary/SKILL.md) | Test SSRF boundaries toward internal services and cloud metadata. |
| [business-logic-invariants](skills/business-logic-invariants/SKILL.md) | Test business-logic flaws and race conditions scanners cannot find. |

## Use

Each skill is a self-contained `SKILL.md` playbook. Load the one matching your task, follow its workflow, and apply its falsifiers before claiming a result.

## Safety

Authorized testing only. Stay inside program scope, use disposable test accounts and wallets, and never touch real user data or funds.

## License

MIT. See [LICENSE](LICENSE).
