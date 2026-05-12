# User Registration and Tenant Enablement Design

This document presents two design options for registration and multi-tenant onboarding.  
It is written for engineering, product, and client-facing discussion.

---

## Flow 1: Tenant Extension on Current Registration Model

### Purpose

Enable partner/tenant usage quickly with minimal changes to the current backend structure.

### ERD diagram (Flow 1)

- [Flow 1 ERD](https://asaan-dealing-develop.s3.ap-southeast-1.wasabisys.com/1778576078373-3bd107ed-74a6-44d5-a919-b640bb67038c.webp?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=IO2HV2W9DHA61ZW57DCS%2F20260512%2Fap-southeast-1%2Fs3%2Faws4_request&X-Amz-Date=20260512T085439Z&X-Amz-Expires=604800&X-Amz-Signature=d14d3c6dff728f88222aea6a651c69d1a0445d66eef24704bd772f223393fad0&X-Amz-SignedHeaders=host)
)



- `User` links each user record to:
  - `UserWallet`
  - `UserDevice`
- `UserDevice` links to:
  - `UserAccount`
  - `SocialLogin` (optional)
  - `Tenant` (**new relation in this flow**)
- `UserAccount` remains the primary account anchor used across the system.
- `Tenant` stores partner identity, plan, API limits, and credit balance.

### Key data model updates

- Add `tenantId` relation in `UserDevice`.
- Make selected device fields nullable for partner flexibility (for example `fcmToken` and other non-critical metadata).
- Keep current account-based relation strategy (`userAccountId`) unchanged.

### Registration flow summary

1. Partner request is authenticated and mapped to a `Tenant`.
2. `UserDevice` is created/updated with `tenantId`.
3. `UserAccount`, `UserWallet`, and `User` relations continue with the current logic.
4. Credits are validated and deducted per API usage.

### Impact

- Low-to-medium implementation effort.
- Low migration risk.
- Fastest path for partner onboarding.

---

## Flow 2: Identity-Centric Registration Model

### Purpose

Introduce a clean identity layer for long-term scalability, stronger auth control, and future JWT adoption.

### ERD diagram (Flow 2)

![Flow 2 ERD - Identity-centric registration model](Screenshot_2026-05-12_at_1.16.53_PM-2f16470f-3e3b-4a4e-a631-074457169093.png)

### ERD structure (Flow 2)

- New entity: `UserIdentity`.
- `User` links to:
  - `UserWallet`
  - `UserIdentity` (replacing direct dependency on device as identity anchor)
- `UserIdentity` links to:
  - `UserAccount`
  - `UserDevice`
  - `Tenant`
- `UserDevice` becomes a device/session container (not primary identity owner).
- `Tenant` is associated with identity ownership and API usage context.

### Key data model updates

- Move `callSecret` from `UserDevice` to `UserIdentity`.
- Move `userApp` from `UserDevice` to `UserIdentity`.
- Use `UserIdentity` for auth verification and request-level identity checks.
- Keep compatibility for migration from `callSecret` auth to JWT auth.

### Authentication direction

- Short term: validate `callSecret` through `UserIdentity`.
- Medium/long term: issue and validate JWT with `UserIdentity` as subject.
- This avoids re-architecture later when JWT is introduced.

### Registration flow summary

1. Resolve tenant from API credentials.
2. Create or update `UserIdentity` (tenant-aware).
3. Link/create `UserAccount` through `UserIdentity`.
4. Link device records under `UserIdentity`.
5. Link wallets and user mappings.
6. Validate and deduct tenant credits.

### Impact

- High implementation effort.
- Requires broad backend refactor across modules currently dependent on `userAccountId` join paths.
- Recommended as a planned migration release.

---

## Tenant Credits Model (Applies to Both Flows)

### Goal

Support external tenant API usage with controlled billing and usage governance.

### Credit policy

- Each tenant receives a credit balance.
- Each API call consumes credits based on endpoint rules.
- If credits are insufficient, the request is rejected before write operations.

### Recommended calculation approach for user APIs

- Single-user endpoint: fixed cost.
- Bulk endpoint: base cost + per-user cost.
- Heavy endpoint (large read/sync operations): weighted cost.

Recommended formula for bulk registration:

`credits = base_cost + (users_count * per_user_cost)`

Optional extension:

- Add extra cost per additional wallet/address type processed.

### Audit and billing visibility

Maintain a credit ledger for each charge event:

- `tenantId`
- endpoint
- request id
- units processed (example: number of users)
- credits deducted
- remaining credits
- timestamp

---

## Recommendation

- **Near-term delivery:** adopt **Flow 1** for quick and safe tenant onboarding.
- **Strategic architecture:** implement **Flow 2** as a planned migration to identity-centric auth and JWT readiness.
- Practical roadmap: **Flow 1 first, Flow 2 second**.
