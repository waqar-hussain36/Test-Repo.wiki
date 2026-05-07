# Partner Bulk User Registration - Hurdles (Simple Note)

## What this API does

- Partner sends users in bulk through `/user/bulk/register`.
- System creates/updates user profile, wallet links, and wallet addresses.
- If same data comes again, system tries to update existing records instead of creating full duplicates.

## Minimum required data from partner

- `deviceId`
- `deviceType`
- `fcmToken` (currently required by API)
- For each user wallet item:
  - `masterPubKey`
  - at least **one** wallet address (EVM, BTC, SVM, TVM, or Cosmos)

## Current pain points / hurdles

- Duplicate records inside one bulk request are silently skipped, so partner may send 20 users but fewer get registered.
- Unsupported blockchain addresses are dropped automatically, which can confuse partner teams.
- `fcmToken` is mandatory even for partner onboarding flows where push is not immediately needed.
- API has legacy behavior mixed with new account model, so response shape can vary based on version usage.
- Some identity fields are tightly coupled (`deviceId + deviceType + masterPubKey`), making partial data onboarding hard.
- Decide if product wants strict rejection vs silent skip for duplicates (current behavior is silent skip).


## What we can relax quickly

- Make `fcmToken` optional (low effort, safest quick win).
- Make `usersWalletsInfo` optional (low effort, safest quick win).

## Changes that need more planning

- Make `deviceType` optional -> high effort (affects identity matching).
- Make `deviceId` optional -> high effort (affects identity matching).
- Make `masterPubKey` optional -> high effort (affects wallet uniqueness logic).
- Allow registration without any wallet address -> low effort (changes business flow).

## One-line summary

Main blocker for partner onboarding is not data creation itself, but **strict required identity fields + silent skipping behavior**, which reduces visibility and causes confusion during bulk uploads.

---

# Core Entity Model & Constraints    

- **Note:** During a single user registration process, user-related data is stored across the following four tables:
    1. User Entity
    2. User Wallet Entity
    3. User Device Entity
    4. User Account Entity

### 1. User Entity
- **Unique Constraint:** `['userWalletId', 'userDeviceId']`
- **Logic:** User records are created or updated (upserted) based on the unique combination of a Wallet and a Device. Both attributes are mandatory during registration to establish the link.

### 2. User Wallet Entity
- **Unique Constraint:** `['masterPubKey']`
- **Logic:** Each wallet entry is validated against the `masterPubKey`. 
    - If the `masterPubKey` already exists, the existing record is updated.
    - Otherwise, a new wallet record is created.
- **Requirement:** The `masterPubKey` is required for registration. However, providing specific blockchain addresses (EVM, SVM, etc.) can be made optional if only the identity record is needed.

### 3. User Device Entity
- **Unique Constraint:** `['deviceId', 'deviceType']`
- **Logic:** Device records are upserted based on the uniqueness of `deviceId` and `deviceType`. Both attributes are mandatory to identify the physical hardware.

### 4. User Account Entity
- **Unique Constraint:** `['accountId']`
- **Logic:** A new account is always generated for a new user. The system automatically generates a unique `accountId` and associates it with the respective user.
    - If an existing `accountId` is not provided in the payload of the user registration, the system treats the user as a new user and generates a new `accountId`.
    - If provided, it attempts to link the new device/wallet to that existing account.

---

# User Registration Flow Analysis

## 1. API Overview
**Endpoint:** `POST /user/bulk/register`  

This API handles registration for multiple users (up to 20) in a single transactional request, ensuring that device, account, and wallet data are synchronized correctly.

## 2. Technical Execution Flow

1.  **Request Sanitization**: `checkBulkRegistrationDuplicates` filters out duplicate public keys and unsupported blockchain addresses within the request payload.
2.  **Device & Account Upsert**: 
    - Finds or creates a `UserDevice`. 
    - Generates a unique `callSecret` and sets the `lastActiveTimestamp`.
    - Automatically handles `UserAccount` creation if no valid `accountId` is provided.
3.  **Wallet Processing**:
    - For each wallet entry, `addOrUpdateUserWallet` ensures a `UserWallet` exists for the given `masterPubKey`.
    - Links to referral system if a `referralCode` is present.
4.  **User Linkage**: Creates/Updates the `User` record as the bridge between the Wallet and Device.
5.  **Address Binding**: Maps provided blockchain addresses (EVM, SVM, etc.) to the `UserWallet`.

## 3. Required Fields & Optionality Analysis

| Field | Current Status | Recommendation | Change Effort |
| :--- | :--- | :--- | :--- |
| **deviceId** | Required | Keep Required | N/A (Identity core) |
| **deviceType** | Required | Keep Required | N/A (Identity core) |
| **fcmToken** | Required | **Make Optional** | **Low** (Safe quick win) |
| **usersWalletsInfo** | Required | **Make Optional** | **Low** (Safe quick win) |
| **masterPubKey** | Required | Keep Required | N/A (Wallet core) |
| **referralCode** | Optional | Keep Optional | N/A |
| **countryId** | Optional | Keep Optional | N/A |
| **userAccountId** | Optional | Keep Optional | N/A |


