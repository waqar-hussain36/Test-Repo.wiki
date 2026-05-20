# AccountId Recovery and Email Verification Workflow

## Purpose

This document explains the proposed workflow to prevent users from losing access to their historical data when they no longer have their original `accountId`.

---

## Background

### Current behavior

- On user registration/import, backend creates or links a `UserAccount`.
- Backend generates a unique `accountId` and returns it to frontend.
- Frontend stores this `accountId` (not shown to end user).
- If user creates a Sahal backup, `accountId` is included in backup.
- On restore from Sahal backup, same `accountId` is reused and historical data is restored correctly.

### Current problem

- If user only has seed phrase (no Sahal backup), they do not have old `accountId`.
- Import flow creates/assigns a new `accountId`.
- Since most user-linked data is now keyed by `accountId`, old data becomes inaccessible from the new session.

---

## Proposed solution (high-level)

Introduce **email ownership + 2FA verification** as a secure accountId recovery channel.

### Implementation status (important)

- Currently, we **do not have** a complete production flow for:
  - email set and verification,
  - recovery OTP/2FA challenge,
  - accountId recovery response for import/registration binding.
- Everything in this document is the **proposed implementation plan** to be built now.
- Until this is implemented, users who lose their `accountId` and only have seed phrase may still face data-link issues.

### Core idea

1. User sets and verifies email on their account.
2. Later, if user loses original `accountId`, frontend asks for email.
3. Backend verifies identity with OTP/2FA challenge.
4. Backend returns original `accountId` (or a short-lived recovery token that resolves to it).
5. Frontend sends recovered `accountId` during registration/import.
6. Backend links user to existing `UserAccount`; all historical data is restored.

---

## Why this approach works

- Uses a stable user identifier (email) that users can remember.
- Introduces a formal email + 2FA recovery capability that we are implementing now.
- Keeps current registration/import model intact (just adds secure recovery path).
- Also aligns with marketing requirement: users should be able to set email.
- Future-ready for products/integrations needing email identity (e.g., Across-like flows).

---

## Detailed flow

## A) Normal registration/import

1. FE sends registration/import request.
2. If FE has known `accountId`, include it.
3. BE links to existing account if found; otherwise creates new account.

Result: unchanged current behavior.

---

## B) Email setup and verification (new implementation)

1. User opens profile/security settings.
2. FE calls `set email` endpoint.
3. BE sends OTP to email.
4. User submits OTP.
5. BE marks email as verified.

Result: account becomes eligible for future recovery.

---

## C) AccountId recovery when user lost backup

1. User selects "Recover existing account" on import screen.
2. User enters email.
3. FE calls recovery-init endpoint.
4. BE:
   - checks if email exists and is verified,
   - triggers OTP/2FA challenge.
5. User submits OTP code.
6. BE validates challenge and returns:
   - preferred: short-lived `recoveryToken`,
   - optional: direct `accountId`.
7. FE continues registration/import by sending recovered `accountId` or `recoveryToken`.
8. BE resolves account and binds user session to original `UserAccount`.

Result: old account context restored, associated data visible again.

---

## Recommended API design

> Note: these endpoints are proposed and need to be implemented.

## 1) Email setup (new implementation)

- `POST /user/email/set`
  - input: `email`
  - output: challenge initiated

- `POST /user/email/verify`
  - input: `email`, `otp`
  - output: email verified

> If any partial email APIs already exist internally, they should be refactored into this standardized flow.

## 2) Recovery flow (new implementation)

- `POST /user/account/recovery/init`
  - input: `email`
  - output: masked response + challengeId (do not expose whether email exists in detail)

- `POST /user/account/recovery/verify`
  - input: `challengeId`, `otp`
  - output: `recoveryToken` or `accountId` (short expiry: e.g., 5 minutes)

- Registration/import endpoint enhancement
  - accept one of:
    - `userAccountId` (existing behavior), or
    - `recoveryToken` (new behavior)
  - backend resolves token -> original `accountId`.

---

## Rollout plan

1. Phase 1: Implement email set + verify APIs and DB fields.
2. Phase 2: Implement recovery-init and recovery-verify (OTP/2FA) APIs.
3. Phase 3: Implement registration/import enhancement with `recoveryToken`.
4. Phase 4: FE screens for email setup and account recovery.
5. Phase 5: Monitoring, abuse controls, and admin support tooling.

---

## Success metrics

- Recovery success rate (% of verified users completing restore).
- Number of duplicate/new accounts created after import (should decrease).
- Support tickets related to "lost data after import" (should decrease).
- OTP abuse/fraud metrics (should remain low with controls).

---

## Final summary

This proposal defines a secure and user-friendly implementation plan to recover original `accountId` using verified email and 2FA, preventing loss of access to account-linked data when backup code is unavailable. It satisfies both product reliability and marketing requirements, while preparing the platform for future integrations that depend on verified email identity.

