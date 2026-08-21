# Frontend Integration Guide — Wallet-Signature + JWT Authentication

A wallet-signature + JWT authentication layer exists alongside the legacy `callSecret` flow. This
guide documents the full authenticated surface: endpoints, request/response fields, and headers.
**JWT is the standard credential for every authenticated endpoint in the API**, not just the ones
below.

## Headers used by this flow

| Header | Sent on | Value |
|---|---|---|
| `Authorization` | every authenticated request | `Bearer <accessToken>` |
| `signature` | requests that carry a wallet signature | the wallet's signature over `message` |
| `messageKey` | requests that carry a wallet signature | the `messageKey` returned alongside that `message` |

HTTP header names are case-insensitive, so `messageKey`, `messagekey` and `MESSAGEKEY` are all
accepted. The documented spelling is camelCase `messageKey`, matching the JSON field of the same
name in the `POST /user/auth/message` response — there is no `Message-Key` header.

## Handling auth errors (read this before writing your interceptor)

**Error responses do not use the `{ message, data, status }` envelope.** Successes do; failures come
back in NestJS's shape, so parse them differently:

```json
{ "statusCode": 401, "message": "The authorization wallet for this account has been changed. Please log in again using the new authorization wallet.", "error": "Unauthorized" }
```

Branch on `message`, not on `statusCode` alone — several distinct outcomes share `401`.

### The 401 table your interceptor needs

| `message` | What happened | Action |
|---|---|---|
| `Invalid or expired access token` | Normal expiry, or the session was ended by logout / by logging in again elsewhere on this device | Refresh **once**, retry the original request. If the refresh also 401s, re-authenticate. |
| `The authorization wallet for this account has been changed. Please log in again using the new authorization wallet.` | Another device switched the account's authorization wallet; this session was tied to the old one | **Do not refresh.** The refresh token was revoked in the same operation, so refreshing fails too. Send the user to `POST /user/login` with the new authorization wallet. |
| `Invalid or expired bearer token` | The `Authorization` header was missing or malformed — no `Bearer ` prefix, or not a recognised credential | A client bug, not an expiry. Do not refresh, do not retry; fix the header. |
| `Invalid or expired refresh token` | Only from `POST /auth/refresh`. The session hit its original expiry, was revoked, or the token was already rotated | Re-authenticate via `POST /user/login` or `POST /v2/user/bulk/register`. |

**Getting row 2 wrong is the expensive mistake.** `AUTHORIZATION_WALLET_CHANGED` arrives on *any*
authenticated endpoint, on every device that did **not** perform the switch — which is exactly the
device whose developer never read the authorization-wallet section. Treating it as a normal expiry produces
an infinite refresh loop on every secondary device after a wallet switch.

### Signature-flow errors (401/400, only on routes that take `signature` + `messageKey`)

| `message` | Cause |
|---|---|
| `signature and messageKey headers are required for this operation` | One or both headers missing, empty or whitespace-only |
| `Authentication message not found or expired` | `messageKey` already consumed (including by a failed attempt), or the TTL elapsed. Generate a new message — never retry with the same key |
| `Invalid wallet signature` | The signature didn't verify. See "Signature generation" → the per-ecosystem notes |
| `This authentication message was not issued for this operation` | `purpose` mismatch between the message and the endpoint |
| `This authentication message was not issued for the wallet being verified` | The body names a different wallet than the message was generated for |
| `This account's authorization wallet is not among the wallets available on this device…` | Valid signature, but that wallet is not the account's bound authorization wallet |

### Status codes changed on every authenticated route

The guard swap changed failure statuses across all migrated endpoints:

- **JWT failures now return `401`.** Previously every auth failure returned `403`.
- **Legacy `callSecret` failures still return `403`.**

If your client branches on `403` to mean "not authenticated", it will miss every JWT failure. Branch
on `401` for the JWT flow.

## Authenticating existing endpoints (all of them)

- **Primary method (use this):** `Authorization: Bearer <accessToken>` — the JWT obtained from `POST /v2/user/bulk/register`, `POST /user/login`, or `POST /auth/refresh`.
- **Legacy fallback (deprecated, do not build new integrations against this):** `Authorization: <callSecret>` — the bare 12-character `callSecret`, no `Bearer` prefix. It is accepted on ordinary authenticated endpoints only; `POST /auth/logout` requires a real JWT and rejects a `callSecret` with `401`.

## Authentication Flow

1. **New device, unknown whether the user has an existing account?** Call `GET /user/authorization/wallet?accountId=...` if you already have a candidate `accountId` stored locally (e.g. from a Sahal backup restore) — see "Multi-device account linking" below. Skip this step for a first-time install with no `accountId` to check.
2. Call `POST /user/auth/message` with the wallet's address (as `evm`/`svm`/`cosmos`) and a `purpose` to get back a `message` and a `messageKey`.
3. Sign `message` with the wallet, unmodified — sign the exact string the backend returned, byte for byte. Do not re-serialise, re-order, pretty-print or re-encode the JSON; any change invalidates the signature.
4. Depending on what you're doing:
   - **Registering a new account, or an existing account whose authorization wallet IS available on this device**: call `POST /v2/user/bulk/register` with the normal registration payload plus `signature`/`messageKey` headers (`purpose: "registration"`). See "Bulk User and Wallet Registration" below.
   - **Logging back in on a device the account is already registered on**: call `POST /user/login` instead (`purpose: "login"`) — no wallet re-registration needed. See "Login" below.
5. Send `Authorization: Bearer <accessToken>` on every authenticated request.
6. When the access token expires, call `POST /auth/refresh` with the current `refreshToken` to get a new access token **and a new refresh token** — store the new `refreshToken` and discard the old one immediately (the old one stops working the instant this call succeeds). Repeat this on every access-token expiry until `POST /auth/refresh` itself returns `401 INVALID_REFRESH_TOKEN`, which means the session has reached its original expiry (`JWT_REFRESH_EXPIRES_IN` from login/registration — refreshing does not extend it) or was revoked; re-authenticate via step 4 in that case. Treat refresh as single-flight per device — don't fire two `POST /auth/refresh` calls with the same token concurrently, since only one can win the rotation (see "Refresh Access Token" below).
7. Some sensitive endpoints (currently: authorization wallet update) require a fresh signature on top of the JWT. Repeat steps 2–3 to get a new `message`/`messageKey` for the relevant wallet — using that endpoint's required `purpose` — then send `Authorization`, `signature`, and `messageKey` together.
8. Call `POST /auth/logout` to end the current session (revokes the refresh token and every access token issued under the session).

Step 3 — actually producing the signature — differs per wallet type. See **"Signature generation"** at the end of this guide for the exact call to make on EVM, Solana and Cosmos, and how to put the result on the wire.

## Migrating installs that already exist

**Every account created before this release has no authorization wallet bound**, and `POST /user/login`
cannot bootstrap one. Login verifies the signature against the account's *already-bound* authorization
wallet; with nothing bound there is nothing to verify against, so it fails with
`AUTHORIZATION_WALLET_NOT_ON_THIS_DEVICE` for every legacy account, no matter which wallet signs.

**Registration must run once first.** On first launch after upgrading, call
`POST /v2/user/bulk/register` with the existing `userAccountId` and the device's wallets. That binds
the signing wallet as the account's authorization wallet and returns a token pair. From then on
`POST /user/login` works normally on that device.

This is not an edge case — on release day it is the state of the entire existing user base. Do not
ship a login-first flow.

## Multi-device account linking

An account can be registered on multiple devices (iOS, Android, ...). Each device only knows its own locally-available wallets — it doesn't automatically know which wallet the account's authorization wallet is if that wallet isn't one of them. Use this flow whenever you have a candidate `accountId` for the current user (e.g. restored from a Sahal backup, or entered manually) and want to determine what to do next:

1. Call `GET /user/authorization/wallet?accountId=<candidate>`.
2. **`hasAuthorizationWallet: false`** — this `accountId` has no authorization wallet bound yet (a brand-new account, or an account that hasn't touched this flow). Proceed to register normally; any wallet may become the authorization wallet.
3. **`hasAuthorizationWallet: true`** — compare the returned `masterPubKey`/`addresses` against the wallets available on this device (e.g. from a restored Sahal backup):
   - **A match exists locally**: proceed with `BulkRegister`/`login`, including `userAccountId: <candidate>`, signing with the matching wallet.
   - **No match exists locally**: do NOT attempt to register with this `accountId` using a different wallet — it will be rejected with `AUTHORIZATION_WALLET_NOT_ON_THIS_DEVICE`. Instead, prompt the user to either (a) restore their existing Sahal backup on this device so the correct wallet becomes available, or (b) create a brand-new account instead (omit `userAccountId` entirely).

# Auth Message

## Generate Authentication Message

**Method:** POST
**API:** `{{baseUrl}}/user/auth/message`

No authentication required — this is the entry point for registration, login, and any later signature-authorization step.

**Request payload — exactly one of `evm` / `svm` / `cosmos`, plus `purpose`**

- `evm` (string, optional) — EVM wallet address the message is for.
- `svm` (string, optional) — Solana wallet address the message is for.
- `cosmos` (object, optional) — `{ address: string, blockChain: number }` (SLIP-44 coin type of the specific Cosmos chain, e.g. `118` = Cosmos Hub, `17000118` = Akash, `18000118` = Osmosis).
- `purpose` (string, required) — what the resulting signature will authorize. One of:
  - `registration` — for `POST /v2/user/bulk/register`.
  - `login` — for `POST /user/login`.
  - `authorization_wallet_update` — for `PUT /user/authorization/wallet`.
  - `sensitive_operation` — default for any other `JwtSignatureAuth`-protected route.

  The purpose is baked into the signed message and enforced server-side: a message generated for one purpose is rejected by every other endpoint. Request the message with the purpose matching the endpoint you're about to call.

Sending zero or more than one of `evm`/`svm`/`cosmos` returns a `400`.

**Example — EVM:**
```json
{ "evm": "0x9B56F5Ae39Ac5677346ed03bF6f3cea44E7Be489", "purpose": "registration" }
```

**Example — Cosmos:**
```json
{ "cosmos": { "address": "cosmos14jvxcaw3p333uznmv5jah7sm9mp5jfq03fha29", "blockChain": 118 }, "purpose": "login" }
```

**Response**

- `message` (string) — the exact string the wallet must sign, unmodified.
- `messageKey` (string, UUID) — single-use key; send back as the `messageKey` header on the follow-up request.
- `expiresIn` (number) — lifetime of the `message`/`messageKey` in **seconds** (default `300`).
- `expiresAt` (number) — Unix timestamp in **milliseconds** for when both `message` and `messageKey` stop being accepted.

**Complete response**

```json
{
  "message": "Success",
  "data": {
    "message": "{\"type\":\"SAHAL_AUTH_MESSAGE\",\"domain\":\"sahalwallet.com\",\"purpose\":\"registration\",\"address\":\"0x9b56f5ae39ac5677346ed03bf6f3cea44e7be489\",\"blockChain\":60,\"messageKey\":\"6f1c9d2a-9a0e-4f3b-9c1d-2f7a5b8e4c10\",\"issuedAt\":\"2026-08-11T09:15:00.000Z\",\"expiresAt\":\"2026-08-11T09:20:00.000Z\"}",
    "messageKey": "6f1c9d2a-9a0e-4f3b-9c1d-2f7a5b8e4c10",
    "expiresIn": 300,
    "expiresAt": 1786440000000
  },
  "status": 200
}
```

`message` is a JSON **string**, not an object — sign it exactly as received. Note the address inside it is the *normalised* form the backend stored (EVM addresses are lower-cased), which may differ in case from what you sent.

**Single use is enforced** — the `messageKey` is consumed on the first request that presents it, whether that request succeeds or fails. Request a new message before retrying after any failure.

**Mind the TTL against slow approvals.** The message expires 5 minutes after it is issued (`AUTH_MESSAGE_TTL_SECONDS`). A biometric prompt, a hardware-wallet confirmation, or a user who puts the phone down can outrun that. Generate the message *immediately* before asking for the signature, not when the screen opens — and if the submit fails with `MESSAGE_NOT_FOUND_OR_EXPIRED`, generate a fresh message and re-sign. Never retry with the same `messageKey`: it is burned either way.

**Errors to handle**

- `SIGNATURE_CHAIN_NOT_SUPPORTED` (400) — signature authentication isn't available for the requested `blockChain`. Only EVM, Solana and Cosmos chains have verifiers; BTC and other addresses are rejected here rather than failing later at verification time.
- `EXACTLY_ONE_WALLET_TYPE_REQUIRED` (400) — zero, or more than one, of `evm`/`svm`/`cosmos` was provided.

# User

## Get Authorization Wallet Details

**Method:** GET
**API:** `{{baseUrl}}/user/authorization/wallet?accountId=...`

No authentication required (same trust model as `BulkRegister`'s `userAccountId` field — see "Multi-device account linking" above). Call this before registering/logging in on a device where the user might already have an account.

Because it is public and returns account-identifying data, treat `accountId` as sensitive on the client: don't log it and don't put it in a shareable URL.

**Query parameters**

- `accountId` (string, required, exactly 12 characters) — the account's public `accountId`.

**Response** — flattened: `id`/`masterPubKey`/`cosmosPubKey`/`addresses` sit directly alongside `hasAuthorizationWallet` (this is the exact same payload shape embedded as `authorizationWalletId` in the BulkRegister response below — the two are always identical for a given wallet).

- `hasAuthorizationWallet` (boolean) — whether this account has a authorization wallet bound yet.
- `id` (number, present only if `hasAuthorizationWallet`) — internal wallet id (`UserWallet.id`).
- `masterPubKey` (string, present only if `hasAuthorizationWallet`) — the authorization wallet's HD master public key.
- `cosmosPubKey` (string, present only if `hasAuthorizationWallet` and a Cosmos public key was registered).
- `addresses` (object, present only if `hasAuthorizationWallet`) — only chains the wallet actually has a registered, non-blocked address on are included, no null/empty placeholders:
  - `evm` (string, optional)
  - `svm` (string, optional)
  - `cosmos` (array of `{ address, blockChain }`, optional)

**Complete response — authorization wallet bound**

```json
{
  "message": "Authorization wallet details retrieved successfully",
  "data": {
    "hasAuthorizationWallet": true,
    "id": 706,
    "masterPubKey": "034b701064a3de97abd92da6c3e37e3c69faffb953efe4b7847143e03e9bb415ed",
    "cosmosPubKey": "037a283a0aeec7120a369c42dcbab3479737373dc91716bd7877aab2752d84bc31",
    "addresses": {
      "evm": "0x34e2f5c1e4d903294cb2714095678e716f97dfe4",
      "svm": "FTgLEP8gZ9rBa36y6M8WgCe9LFKnuSxPZY1rG1xQ82wm",
      "cosmos": [
        {
          "address": "akash1ayfajvkpcw5sep6x8kq78k7eluqj20j926qgld",
          "blockChain": 17000118
        },
        {
          "address": "cosmos1ayfajvkpcw5sep6x8kq78k7eluqj20j98pd0xh",
          "blockChain": 118
        },
        {
          "address": "osmo1ayfajvkpcw5sep6x8kq78k7eluqj20j9067ls9",
          "blockChain": 18000118
        }
      ]
    }
  },
  "status": 200
}
```

**Complete response — no authorization wallet bound yet.** This is a normal `200`, not an error. Handle it
as a distinct case: the account exists but any wallet may still become its authorization wallet.

```json
{
  "message": "Authorization wallet details retrieved successfully",
  "data": {
    "hasAuthorizationWallet": false
  },
  "status": 200
}
```

**Errors to handle**

- `USER_ACCOUNT_NOT_FOUND with accountId: <value>` (404) — no account exists for that `accountId`. Treat this the same as `hasAuthorizationWallet: false` for UX purposes: the user should create a new account.

## Login

**Method:** POST
**API:** `{{baseUrl}}/user/login`

Use this instead of `BulkRegister` when the device already has a registered account and you just need a fresh session — no wallet addresses are (re-)registered.

**Request payload**

- `accountId` (string, required, exactly 12 characters)
- `deviceId` (string, required) — same identifier used at registration time.
- `deviceType` (string, required) — `IOS` | `ANDROID` | ...

**Headers (required)**

- `signature` — signature over the message from `POST /user/auth/message` with `purpose: "login"`, produced by a wallet belonging to the account's authorization wallet (any of its registered evm/svm/cosmos addresses — not necessarily the exact one originally used to create the account).
- `messageKey`

**Response**

- `accessToken` (string) — JWT, sent as `Authorization: Bearer <accessToken>`.
- `refreshToken` (string) — opaque random string, only ever sent to `POST /auth/refresh`.
- `tokenType` (string) — always `"Bearer"`.
- `expiresIn` (number) — access-token lifetime in **seconds** (e.g. `1800` for the default 30m), not a duration string.
- `expiresAt` (number) — the same expiry as an absolute Unix timestamp in **milliseconds**. Compare it against `Date.now()` directly; prefer it over `expiresIn`, which is only correct if you also record the instant the response arrived.

**Complete response**

```json
{
  "message": "Logged in successfully",
  "data": {
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJhY2NvdW50SWQiOjEwMDMsInN1YiI6IjdncFFXb0oxVTNDSCIsImRldmljZUlkIjo4MzYsIm1hc3RlcldhbGxldElkIjo3MDYsImZhbWlseUlkIjoiYzFkMmUzZjQtNWE2Yi03YzhkLTllMGYtMWEyYjNjNGQ1ZTZmIiwianRpIjoiOWExMmI0YzYtN2Q4ZS00ZjBhLWIxYzItM2Q0ZTVmNmE3YjhjIiwidHlwIjoiYWNjZXNzIiwiaWF0IjoxNzYyMjUyMzY5LCJleHAiOjE3NjIyNTQxNjl9.qX7mN3pR8sT1uV2wX4yZ6aB8cD0eF2gH4iJ6kL8mN0o",
    "refreshToken": "8f14e45fceea167a5a36dedd4bea25438f14e45fceea167a5a36dedd4bea2543",
    "tokenType": "Bearer",
    "expiresIn": 1800,
    "expiresAt": 1762254169000
  },
  "status": 200
}
```

**Errors to handle**

- `AUTHORIZATION_WALLET_NOT_ON_THIS_DEVICE` (401) — the signing wallet isn't the account's authorization wallet (or the account has no authorization wallet bound yet). Call `GET /user/authorization/wallet` to check what wallet IS registered, and guide the user accordingly (see "Multi-device account linking").
- `User device not found with deviceId: <id>, deviceType: <type> and accountId: <value>` (404) — **this is the one you'll actually hit.** The lookup matches `accountId`, `deviceId` and `deviceType` in a single query, so *any* of the three being wrong — including a stale or mistyped `accountId` — produces this device-not-found message, not an account-not-found one. It also means the device has never registered on this account: register via `POST /v2/user/bulk/register` instead.
- `SIGNATURE_PURPOSE_MISMATCH` (401) — the message was generated with a `purpose` other than `login`.
- `MESSAGE_NOT_FOUND_OR_EXPIRED` (401) — the `messageKey` was already used, or the message's TTL elapsed. Generate a new one.

## Bulk User and Wallet Registration (wallet-signature + JWT)

**Method:** POST
**API:** `{{baseUrl}}/v2/user/bulk/register`

Same request body as v1. `signature`/`messageKey` headers required (message `purpose: "registration"`). Response adds `accessToken`/`refreshToken`/`tokenType`/`expiresIn`/`expiresAt` and omits `callSecret`.

**The signing wallet must be one of the wallets in this payload.** The address the message was generated for has to appear in `usersWalletsInfo` on the matching chain field (`evm`/`svm`, or a `cosmos` entry with the same `blockChain`), otherwise the request is rejected with `AUTHORIZATION_WALLET_NOT_IN_BULK_PAYLOAD` (400).

**Multi-device rejection.** If the request includes `userAccountId` and that account already has a authorization wallet bound, but none of the wallets in this request's `usersWalletsInfo` belong to that authorization wallet, the request is rejected with `AUTHORIZATION_WALLET_NOT_ON_THIS_DEVICE` (401) instead of silently binding a different wallet. Check `GET /user/authorization/wallet` first (see "Multi-device account linking") to avoid hitting this in the first place.

**`authorizationWalletId` shape (`user.userDeviceId.userAccountId.authorizationWalletId`, when the account has one bound):** the same `{id, masterPubKey, cosmosPubKey, addresses}` payload documented under "Get Authorization Wallet Details" above — only chains the wallet actually has a registered address on appear under `addresses`.

```json
"authorizationWalletId": {
  "id": 706,
  "masterPubKey": "034b701064a3de97abd92da6c3e37e3c69faffb953efe4b7847143e03e9bb415ed",
  "cosmosPubKey": "037a283a0aeec7120a369c42dcbab3479737373dc91716bd7877aab2752d84bc31",
  "addresses": {
    "evm": "0x34e2f5c1e4d903294cb2714095678e716f97dfe4",
    "svm": "FTgLEP8gZ9rBa36y6M8WgCe9LFKnuSxPZY1rG1xQ82wm",
    "cosmos": [
      { "address": "akash1ayfajvkpcw5sep6x8kq78k7eluqj20j926qgld", "blockChain": 17000118 },
      { "address": "cosmos1ayfajvkpcw5sep6x8kq78k7eluqj20j98pd0xh", "blockChain": 118 },
      { "address": "osmo1ayfajvkpcw5sep6x8kq78k7eluqj20j9067ls9", "blockChain": 18000118 }
    ]
  }
}
```

**Complete response.** Identical to the v1 registration payload — same builder, so every field v1
returns is present — with exactly two differences: `callSecret` is removed from `userDeviceId`, and
the four token fields are added at the top level of `data` alongside `user`.

```json
{
  "message": "User registered successfully with their wallet addresses",
  "data": {
    "user": {
      "id": "9923673548",
      "createdAt": "2025-11-04T23:22:29.731Z",
      "updatedAt": "2025-11-04T23:22:29.731Z",
      "userDeviceId": {
        "deviceId": "02f1rd88t06843",
        "deviceType": "ANDROID",
        "fcmToken": "dummy",
        "userApp": "SAHAL",
        "userAccountId": {
          "ambassadorTier": {
            "tierName": "TIER_1",
            "commission": 10,
            "maxTierLimitUsd": 1000
          },
          "referralLevels": {
            "level_1": 10,
            "level_2": 5,
            "level_3": 2
          },
          "countryId": {
            "id": 137,
            "name": "Jordan",
            "isoCode2": "jo",
            "isoCode3": "jor",
            "flagUrl": "https://s3.amazonaws.com/rld-flags/jo.svg",
            "currencySymbol": "JOD",
            "phoneCode": "+962",
            "isEnabled": true,
            "createdAt": "2025-02-17T12:41:04.893Z",
            "updatedAt": "2025-11-04T19:00:03.500Z"
          },
          "accountId": "7gpQWoJ1U3CH",
          "referralCode": "owrn2olmcgzs",
          "customReferralCode": "zaigham_javaid",
          "username": "zaigham_javaid",
          "firstName": "Zaigham",
          "lastName": "Javaid",
          "email": "zaigham.javaid@gmail.com",
          "isEmailVerified": false,
          "id": 1003,
          "referralType": "SIMPLE",
          "createdAt": "2025-11-04T23:22:29.731Z",
          "updatedAt": "2025-11-04T23:22:29.731Z",
          "authorizationWalletId": {
            "id": 706,
            "masterPubKey": "034b701064a3de97abd92da6c3e37e3c69faffb953efe4b7847143e03e9bb415ed",
            "cosmosPubKey": "037a283a0aeec7120a369c42dcbab3479737373dc91716bd7877aab2752d84bc31",
            "addresses": {
              "evm": "0x34e2f5c1e4d903294cb2714095678e716f97dfe4",
              "svm": "FTgLEP8gZ9rBa36y6M8WgCe9LFKnuSxPZY1rG1xQ82wm",
              "cosmos": [
                {
                  "address": "akash1ayfajvkpcw5sep6x8kq78k7eluqj20j926qgld",
                  "blockChain": 17000118
                },
                {
                  "address": "cosmos1ayfajvkpcw5sep6x8kq78k7eluqj20j98pd0xh",
                  "blockChain": 118
                },
                {
                  "address": "osmo1ayfajvkpcw5sep6x8kq78k7eluqj20j9067ls9",
                  "blockChain": 18000118
                }
              ]
            }
          }
        },
        "socialLoginId": {
          "id": 9,
          "socialId": "1862115887316369408",
          "displayName": "zaigham_mrhb",
          "username": "zaigham_mrhb",
          "email": "zaigham.javaid@gmail.com",
          "socialProvider": "Twitter",
          "createdAt": "2024-11-28T08:39:14.990Z",
          "updatedAt": "2024-11-28T08:39:14.990Z"
        },
        "id": 836,
        "isBlocked": false,
        "pushNotification": true,
        "lastActiveTimestamp": "1762252369281",
        "createdAt": "2025-11-04T23:22:29.731Z",
        "updatedAt": "2025-11-04T23:22:29.731Z"
      },
      "userWalletId": [
        {
          "id": 403,
          "masterPubKey": "xpub03dd3at82r371226adb588fbfd0247920745fe3fd2cf535f2becc5dbcc92ac30095bde36fa769",
          "cosmosPublicKey": "032ad30f7dfbed4e329a6734dcdb597b7b03227bc7c6700086e03dc1238f880c7b",
          "createdAt": "2025-11-04T23:22:29.731Z",
          "updatedAt": "2025-11-04T23:22:29.731Z",
          "walletAddresses": {
            "evm": "0xfd45742d17eef5fa754364253807989c675b6e17",
            "svm": "Fa9W7czbB3VCAbPteQ7vef7vAUyHKA42hoeu97aHocRt",
            "cosmos": [
              {
                "blockChain": 118,
                "address": "cosmos14jvxcaw3p333uznmv5jah7sm9mp5jfq03fha29"
              }
            ]
          }
        }
      ]
    },
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJhY2NvdW50SWQiOjEwMDMsInN1YiI6IjdncFFXb0oxVTNDSCIsImRldmljZUlkIjo4MzYsIm1hc3RlcldhbGxldElkIjo3MDYsImZhbWlseUlkIjoiYzFkMmUzZjQtNWE2Yi03YzhkLTllMGYtMWEyYjNjNGQ1ZTZmIiwianRpIjoiOWExMmI0YzYtN2Q4ZS00ZjBhLWIxYzItM2Q0ZTVmNmE3YjhjIiwidHlwIjoiYWNjZXNzIiwiaWF0IjoxNzYyMjUyMzY5LCJleHAiOjE3NjIyNTQxNjl9.qX7mN3pR8sT1uV2wX4yZ6aB8cD0eF2gH4iJ6kL8mN0o",
    "refreshToken": "8f14e45fceea167a5a36dedd4bea25438f14e45fceea167a5a36dedd4bea2543",
    "tokenType": "Bearer",
    "expiresIn": 1800,
    "expiresAt": 1762254169000
  },
  "status": 200
}
```

**Persisting `accountId`.** `user.userDeviceId.userAccountId.accountId` in this response is the
**only** place a client ever receives it, and both `POST /user/login` and
`GET /user/authorization/wallet` require it. Store it durably on first registration.
`POST /user/bulk/register/wallet` strips it from its own response, so it cannot be recovered there
later. Treat it as sensitive — see "Get Authorization Wallet Details".

**Errors to handle**

- `AUTHORIZATION_WALLET_NOT_IN_BULK_PAYLOAD` (400) — the signing wallet doesn't appear in `usersWalletsInfo` on the matching chain field.
- `AUTHORIZATION_WALLET_NOT_ON_THIS_DEVICE` (401) — `userAccountId` was supplied, that account already has a authorization wallet, and none of the wallets in this request belong to it. Check `GET /user/authorization/wallet` first.
- `USER_ACCOUNT_NOT_FOUND with userAccountId: <value>` (404) — no account exists for the supplied `userAccountId`.
- `SIGNATURE_PURPOSE_MISMATCH` (401) — the message was generated with a `purpose` other than `registration`.
- `MESSAGE_NOT_FOUND_OR_EXPIRED` (401) — the `messageKey` was already used, or its TTL elapsed. Generate a new one.
- `MISSING_SIGNATURE_HEADERS` (400) — `signature` and/or `messageKey` header missing.
- `INVALID_SIGNATURE` (401) — see "Signature generation".

## Register Wallet Addresses

**Method:** POST
**API:** `{{baseUrl}}/user/bulk/register/wallet`

Adds wallet addresses to the **already-authenticated** account. This is the prerequisite for
`PUT /user/authorization/wallet`: a wallet must be registered to the account before it can become the
authorization wallet, and the switch returns `WALLET_NOT_REGISTERED` until it is.

Unlike `POST /v2/user/bulk/register`, this does not create an account, does not take a signature, and
does not issue tokens. It is an ordinary JWT-authenticated call.

**Headers**

- `Authorization: Bearer <accessToken>` — required. No `signature`/`messageKey`.

**Request payload** — just the `usersWalletsInfo` array from the registration body. One entry per HD
wallet, each carrying whichever chain addresses that wallet owns.

```json
{
  "usersWalletsInfo": [
    {
      "masterPubKey": "xpub6CEfU6in9zWWjRyDgJke6wyuoAypf1a3q2Qw6KnNcBLUaJ6X9yLbNveDgH18N1fsSLxsg8JZ1YwHs94CpPzmFSPfe9oTmLViAr1TGFJbUMG",
      "cosmosPublicKey": "032ad30f7dfbed4e329a6734dcdb597b7b03227bc7c6700086e03dc1238f880c7b",
      "evm": "0xfd45742d17eef5fa754364253807989c675b6e17",
      "svm": "Fa9W7czbB3VCAbPteQ7vef7vAUyHKA42hoeu97aHocRt",
      "btc": "bc1qx4cawtq39z49nkzqut29djeuqclt0aca7y8ru4",
      "tvm": "0QCF0VFIF_Rv13ZNplUYQeF2hVGiOqslilhAelzvr5t6MJSH",
      "cosmos": [{ "address": "cosmos14jvxcaw3p333uznmv5jah7sm9mp5jfq03fha29", "blockChain": 118 }]
    }
  ]
}
```

Every address field is optional except that a wallet must carry at least one. Addresses are
normalised server-side (EVM lower-cased, BTC canonicalised) and validated per chain.

**Response** — the same `user` object registration returns, with two things to know:

- **`accountId` is deliberately stripped** from `user.userDeviceId.userAccountId`. You cannot recover
  it here — see "Persisting `accountId`" below.
- **`callSecret` is stripped for JWT callers.** Legacy `callSecret` callers still receive it.

**Errors to handle**

- `401` — see the interceptor table at the top.
- `400` — an address failed validation for its chain, or the same address appears twice in one request.

## Update Authorization Wallet

**Method:** PUT
**API:** `{{baseUrl}}/user/authorization/wallet`

Switches the caller's authorization wallet to a different wallet already registered to the account, proving ownership of the wallet being switched **to** via a fresh signature (`purpose: "authorization_wallet_update"`).

**Headers (all required)**

- `Authorization: Bearer <accessToken>`
- `signature` — over a message generated for the **new** wallet with `purpose: "authorization_wallet_update"`.
- `messageKey`

**Request payload — the same `{ evm | svm | cosmos }` shape `POST /user/auth/message` takes.** Exactly one of the three. Name the wallet here exactly as you named it when generating the message; a mismatch is rejected with `SIGNATURE_ADDRESS_MISMATCH`.

- `evm` (string, optional) — the EVM wallet address to switch to.
- `svm` (string, optional) — the Solana wallet address to switch to.
- `cosmos` (object, optional) — `{ address: string, blockChain: number }`.

The wallet must already be registered to this account (via `POST /user/bulk/register/wallet`).

```json
{ "evm": "0x9b56f5ae39ac5677346ed03bf6f3cea44e7be489" }
```

```json
{ "cosmos": { "address": "cosmos14jvxcaw3p333uznmv5jah7sm9mp5jfq03fha29", "blockChain": 118 } }
```

**Response — a fresh token pair plus the newly bound wallet.**

- `accessToken`, `refreshToken`, `tokenType`, `expiresIn`, `expiresAt` — a **new** pair for this device. Replace whatever you were holding; the tokens you authenticated this call with are already dead.
- `authorizationWallet` — `{ id, masterPubKey, cosmosPubKey, addresses }` for the newly bound wallet, so no follow-up call is needed to render the new state.

**Complete response**

```json
{
  "message": "Authorization wallet updated successfully",
  "data": {
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJhY2NvdW50SWQiOjEwMDMsInN1YiI6IjdncFFXb0oxVTNDSCIsImRldmljZUlkIjo4MzYsIm1hc3RlcldhbGxldElkIjo3MDYsImZhbWlseUlkIjoiYzFkMmUzZjQtNWE2Yi03YzhkLTllMGYtMWEyYjNjNGQ1ZTZmIiwianRpIjoiOWExMmI0YzYtN2Q4ZS00ZjBhLWIxYzItM2Q0ZTVmNmE3YjhjIiwidHlwIjoiYWNjZXNzIiwiaWF0IjoxNzYyMjUyMzY5LCJleHAiOjE3NjIyNTQxNjl9.qX7mN3pR8sT1uV2wX4yZ6aB8cD0eF2gH4iJ6kL8mN0o",
    "refreshToken": "8f14e45fceea167a5a36dedd4bea25438f14e45fceea167a5a36dedd4bea2543",
    "tokenType": "Bearer",
    "expiresIn": 1800,
    "expiresAt": 1762254169000,
    "authorizationWallet": {
      "id": 707,
      "masterPubKey": "02c6047f9441ed7d6d3045406e95c07cd85c778e4b8cef3ca7abac09b95c709ee5",
      "cosmosPubKey": "03f028892bad7ed57d2fb57bf33081d5cfcf6f9ed3d3d7f159c2e2fff579dc341a",
      "addresses": {
        "evm": "0xfd45742d17eef5fa754364253807989c675b6e17",
        "svm": "Fa9W7czbB3VCAbPteQ7vef7vAUyHKA42hoeu97aHocRt",
        "cosmos": [
          {
            "address": "cosmos14jvxcaw3p333uznmv5jah7sm9mp5jfq03fha29",
            "blockChain": 118
          }
        ]
      }
    }
  },
  "status": 200
}
```

**Every other device on the old authorization wallet is signed out.** They get `401 AUTHORIZATION_WALLET_CHANGED` on their next request, and `POST /auth/refresh` will not rescue them — send those users through `POST /user/login` with the new authorization wallet. Other accounts that merely share the same wallet are unaffected.

**Errors to handle**

- `SIGNATURE_ADDRESS_MISMATCH` (401) — the message was generated for a different address/chain than the one in the body.
- `WALLET_NOT_REGISTERED` (400) — the address isn't registered at all. Register it first via `POST /user/bulk/register/wallet`.
- `WALLET_NOT_LINKED_TO_ACCOUNT` (401) — the address is registered, but to a different account.
- `AUTHORIZATION_WALLET_NOT_BOUND` (401) — the caller's account has no authorization wallet bound yet, so there is nothing to switch.
- `AUTHORIZATION_WALLET_UPDATE_CONFLICT` (409) — another switch landed concurrently. Re-read state and retry with a fresh message.
- `SIGNATURE_PURPOSE_MISMATCH` (401) — the message was generated with a `purpose` other than `authorization_wallet_update`.
- `MESSAGE_NOT_FOUND_OR_EXPIRED` (401) — the `messageKey` was already used, or its TTL elapsed. Generate a new one.
- `MISSING_SIGNATURE_HEADERS` (400) — `signature` and/or `messageKey` header missing.
- `INVALID_SIGNATURE` (401) — the signature didn't verify against the wallet named in the body.
- `AUTHORIZATION_WALLET_CHANGED` (401) — another device switched the authorization wallet first; this session is already dead. Log in again with the new wallet.

**On a `500` from this endpoint, do not assume the switch failed.** The rebind commits before the tokens are issued, so an infrastructure failure part-way through can leave the switch applied while no new token pair comes back — and the tokens you called with are already dead. The recovery is always the same: call `POST /user/login` with the **new** wallet. If it succeeds, the switch went through and you now have a valid session. If it fails with `AUTHORIZATION_WALLET_NOT_ON_THIS_DEVICE`, the switch did not apply and the old wallet is still bound, so retry the update with a fresh `messageKey`. Do not surface a generic "something went wrong" and leave the user with no session — that is the one path where a `500` needs specific handling.

# Token

## Refresh Access Token

**Method:** POST
**API:** `{{baseUrl}}/auth/refresh`

No `Authorization` header — the refresh token in the body is the credential.

**The refresh token rotates on every call.** The token you send is invalidated the instant this call succeeds — replaying it afterward fails with `401 INVALID_REFRESH_TOKEN`, exactly as if it were unknown. Rotation does **not** extend the session's expiry: the newly issued refresh token expires at the same time the original one would have (set once, at login/registration) — refreshing repeatedly does not keep a session alive indefinitely.

**Request payload**

- `refreshToken` (string, required)

```json
{ "refreshToken": "8f14e45fceea167a5a36dedd4bea25438f14e45fceea167a5a36dedd4bea2543" }
```

**Response**

- `accessToken` (string) — a brand-new access token.
- `refreshToken` (string) — **a brand-new refresh token.** Store it and discard the one you just sent — do not reuse the old value.
- `tokenType` (string) — always `"Bearer"`.
- `expiresIn` (number) — the **access** token's lifetime in seconds, not the refresh token's.
- `expiresAt` (number) — the **access** token's absolute expiry as a Unix timestamp in milliseconds. Rotation does not extend the session, so this moves forward on every refresh while the refresh token's own expiry stays put.

**Complete response**

```json
{
  "message": "Token refreshed successfully",
  "data": {
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJhY2NvdW50SWQiOjEwMDMsInN1YiI6IjdncFFXb0oxVTNDSCIsImRldmljZUlkIjo4MzYsIm1hc3RlcldhbGxldElkIjo3MDYsImZhbWlseUlkIjoiYzFkMmUzZjQtNWE2Yi03YzhkLTllMGYtMWEyYjNjNGQ1ZTZmIiwianRpIjoiN2IzYzVkOGUtOWYwYS00YjFjLThkMmUtNGY1YTZiN2M4ZDllIiwidHlwIjoiYWNjZXNzIiwiaWF0IjoxNzYyMjU0MTY5LCJleHAiOjE3NjIyNTU5Njl9.rY8nO4qS9tU2vW3xY5zA7bC9dE1fG3hI5jK7lM9nO1p",
    "refreshToken": "3c9a1f7e52b84d06af13c5e8907b4d21ff6a8c3d15e79b024a6d8f31c507eb92",
    "tokenType": "Bearer",
    "expiresIn": 1800,
    "expiresAt": 1762255969000
  },
  "status": 200
}
```

**What to do:** always persist the `refreshToken` from the most recent successful response and use only that one next time. Keep calling `POST /auth/refresh` (with whatever the current stored token is) every time the access token expires, until this endpoint returns `401 INVALID_REFRESH_TOKEN` — meaning the session has reached its original expiry or was revoked (logout, or a fresh login/registration on this device). Re-authenticate via `POST /user/login` or `POST /v2/user/bulk/register` in that case.

**Concurrency note:** only one `POST /auth/refresh` call should be in flight per device at a time. If two calls race with the same not-yet-rotated token, only one can win — the other fails with `401 INVALID_REFRESH_TOKEN` even though the token was valid when it was sent. Serialize refreshes behind a single in-flight promise/mutex on the client rather than firing them in parallel or blindly retrying a timed-out request.

## Logout

**Method:** POST
**API:** `{{baseUrl}}/auth/logout`

> **Not to be confused with `POST /user/logout`.** Despite the name, that endpoint has nothing to do
> with sessions: it takes a `walletAddressInfo` array and *unlinks those wallet addresses from the
> account*. It will not end a session, and this endpoint will not unlink an address. Both are `POST`
> and both are JWT-guarded, so check the path.

**Headers:** `Authorization: Bearer <accessToken>` — a real JWT; a legacy `callSecret` is rejected with `401`.

**Request payload:** none.

**Complete response.** `data` is an empty object — this endpoint returns no payload, only the envelope.

```json
{
  "message": "Logged out successfully",
  "data": {},
  "status": 200
}
```

Logout ends the whole session, not just the credential you presented: the refresh token is revoked (further `POST /auth/refresh` calls with it return `401`) and **every** access token issued under this session stops working immediately — including any minted by an earlier `POST /auth/refresh`. Clear all stored tokens on the client anyway.

**Store both tokens in the platform secure store** — iOS Keychain, Android Keystore/EncryptedSharedPreferences. The refresh token is valid for 30 days and is a full session credential: anything that can read it can mint access tokens until the session expires. Do not put either token in plain `UserDefaults`/`SharedPreferences`, in logs, or in crash reports.

Logging in again also ends the previous session on that device: a fresh `POST /user/login` or `POST /v2/user/bulk/register` invalidates the access tokens from the session it replaces, not just its refresh token. Adopt the new pair from the response and drop the old one immediately — any in-flight request still carrying the previous access token will start returning `401`.

---

# Signature generation

Three ecosystems are supported: **EVM**, **SVM (Solana)** and **Cosmos**. Each has its own section
below with the complete, step-by-step method — packages, key derivation, signing and output format.
Read only the section for the wallet you are signing with; each one is self-contained.

BTC cannot be used for signature authentication — `POST /user/auth/message` rejects them
with `400 SIGNATURE_CHAIN_NOT_SUPPORTED`. They are still registered through the bulk-register
payload; they just can't be the signing wallet.

**Applies to all three:** sign the `message` string exactly as the API returned it, byte for byte.
It arrives as a JSON *string*, not an object. Do not `JSON.parse` and re-`stringify` it, reorder
keys, pretty-print, trim or re-encode it — any change produces a different byte sequence and the
signature is rejected. Treat it as an opaque blob.

---

## EVM

**Standard:** secp256k1 / EIP-191 (`personal_sign`).
**`blockChain` value in the message:** `60` — one value covers every EVM chain, since an EIP-191
signature is identical across Ethereum, BSC, Polygon, Arbitrum and the rest.

### Step 1 — Install

```bash
npm install ethers@^6
```

### Step 2 — Request the auth message

```js
// POST /user/auth/message
// body: { "evm": "<address>", "purpose": "registration" | "login" | "authorization_wallet_update" | "sensitive_operation" }
const { data } = await api.post('/user/auth/message', { evm: address, purpose: 'login' })
const { message, messageKey } = data
```

### Step 3 — Load the signing key

From the user's BIP-39 mnemonic (standard Ethereum path `m/44'/60'/0'/0/0`):

```js
import { ethers } from 'ethers'

const wallet = ethers.Wallet.fromPhrase(mnemonic)
const address = wallet.address.toLowerCase()   // matches the normalised form the API stores
```

Or from a raw private key the app already holds:

```js
const wallet = new ethers.Wallet(privateKey)   // 0x-prefixed 32-byte hex
```

### Step 4 — Sign the message

```js
const signature = await wallet.signMessage(message)
```

`signMessage` applies the EIP-191 prefix internally. Pass the `message` string unchanged — do not
hash, hex-encode or wrap it first.

### Step 5 — Send it

```js
await api.post('/user/login', body, {
  headers: { signature, messageKey },
})
```

### Complete method

```js
import { ethers } from 'ethers'

/**
 * @param {string} privateKey  0x-prefixed 32-byte hex private key
 * @param {string} message     the exact string from POST /user/auth/message
 * @returns {Promise<string>}  0x-prefixed 65-byte hex signature
 */
export async function signAuthMessageEvm(privateKey, message) {
  const wallet = new ethers.Wallet(privateKey)
  return wallet.signMessage(message)
}
```

### Output format

`0x` + 130 hex characters (132 total) — 65 bytes: `r` (32) + `s` (32) + `v` (1). Send the string
as-is in the `signature` header.

```
address:   0x391cae785ce7e56ace55d61f8401e6974dd160ea
signature: 0x04d3985ffd1fd3410c450e41a10d46f01a64a0008c5c702c29a99434fa030c0f634879cdf1383dd1efe9956faf6b691028aa2faff9882f3e9f15a50c4d68eefa1b
```

### EVM notes

- Use `signMessage` (EIP-191) only. `eth_sign` omits the prefix and `signTypedData` hashes a
  different structure — neither will be accepted.
- EVM addresses are lower-cased by the API. Send the lower-cased form in request bodies, and read
  `address` back out of the message rather than assuming the wallet's active account.
- If you use a lower-level signer that emits `v` as `00`/`01`, add 27 before hex-encoding. `ethers`
  already emits `1b`/`1c`.
- On ethers v5 the call is identical (`wallet.signMessage(message)`); only the import path differs.

---

## SVM (Solana)

**Standard:** Ed25519 over the raw UTF-8 bytes of the message — no prefix, no hashing, no envelope.
**`blockChain` value in the message:** `501`.

A Solana address *is* the base58 encoding of the 32-byte Ed25519 public key, so the address doubles
as the verification key — only the signature is sent.

### Step 1 — Install

```bash
npm install tweetnacl@^1 bs58@^6 @cosmjs/crypto@^0.32
```

`@cosmjs/crypto` is only needed for mnemonic derivation in Step 3. Under CommonJS, `bs58` is
ESM-first — use `const bs58 = require('bs58').default || require('bs58')`.

### Step 2 — Request the auth message

```js
// POST /user/auth/message
// body: { "svm": "<address>", "purpose": "login" }
const { data } = await api.post('/user/auth/message', { svm: address, purpose: 'login' })
const { message, messageKey } = data
```

### Step 3 — Load the signing keypair

**Use whatever derivation your app already uses to produce the registered address.** The backend
only checks that the signature verifies against the address inside the message — it does not care
which path produced it. The path below is the common Solana default, but wallets disagree (Phantom
and Solflare differ), and a mismatched path silently yields a *different, valid* keypair whose
signature will simply be rejected. If signatures fail while everything else looks right, this is the
first thing to check.

From the user's BIP-39 mnemonic (SLIP-0010 Ed25519 at `m/44'/501'/0'/0'` — every segment is hardened,
because Ed25519 only supports hardened derivation):

```js
import { Bip39, EnglishMnemonic, Slip10, Slip10Curve, stringToPath } from '@cosmjs/crypto'
import nacl from 'tweetnacl'
import bs58 from 'bs58'

const seed = await Bip39.mnemonicToSeed(new EnglishMnemonic(mnemonic))
const { privkey } = Slip10.derivePath(Slip10Curve.Ed25519, seed, stringToPath("m/44'/501'/0'/0'"))
const keyPair = nacl.sign.keyPair.fromSeed(privkey)   // privkey is the 32-byte seed

const address = bs58.encode(keyPair.publicKey)
```

Or from a secret key the app already holds:

```js
const keyPair = nacl.sign.keyPair.fromSecretKey(bs58.decode(secretKeyBase58))  // 64-byte secret key
```

### Step 4 — Sign the message

```js
const messageBytes = new TextEncoder().encode(message)
const signatureBytes = nacl.sign.detached(messageBytes, keyPair.secretKey)
const signature = bs58.encode(signatureBytes)
```

### Step 5 — Send it

```js
await api.post('/user/login', body, {
  headers: { signature, messageKey },
})
```

### Complete method

```js
import nacl from 'tweetnacl'
import bs58 from 'bs58'

/**
 * @param {Uint8Array} secretKey  64-byte nacl secret key (32-byte seed + 32-byte public key)
 * @param {string}     message    the exact string from POST /user/auth/message
 * @returns {string}              base58 signature, 64 bytes decoded
 */
export function signAuthMessageSolana(secretKey, message) {
  const messageBytes = new TextEncoder().encode(message)
  const signatureBytes = nacl.sign.detached(messageBytes, secretKey)
  return bs58.encode(signatureBytes)
}
```

### Output format

A base58 string (typically 86–88 characters) that decodes to exactly 64 bytes. Anything else is
rejected.

```
address:   F25s3DdjXdCxYBhh2z8FBusVEMT4b9bGNFVKJi3wFoF4
signature: 3hFimCmTmUBh9rT5MpdxepPKwWMJFahpdSaKCN2mrczmpNueTQMg4yDEy2ewRyvQ9QZiJ7ZGVXPhJvwoSGtLpyeb
```

### SVM notes

- **Base58, not hex or base64.** `nacl` returns a `Uint8Array` and the reflex is
  `Buffer.from(sig).toString('hex')` — it must be `bs58.encode`.
- **`nacl.sign.detached`, not `nacl.sign`.** The latter returns the signature concatenated with the
  message (64 + n bytes) and fails the 64-byte length check.
- **`secretKey` is 64 bytes, the seed is 32.** Passing a 32-byte seed straight to `sign.detached`
  throws — run it through `nacl.sign.keyPair.fromSeed()` first.
- **Derivation path must match the registered address.** Nothing server-side pins a path; a different
  path is a different keypair, and its signature is rejected as if it were a foreign key.
- Encode the message as UTF-8 bytes (`TextEncoder`). Do not base64 or hex it first.
- Solana addresses are case-sensitive base58 and are stored verbatim — nothing is lower-cased.

---

## Cosmos

**Standard:** secp256k1 / ADR-036 — the message is wrapped in a fixed `sign/MsgSignData` document
and signed with `signAmino`.
**`blockChain` values:** `118` Cosmos Hub · `17000118` Akash · `18000118` Osmosis.

This is the only ecosystem where the message is wrapped in an envelope before signing. The backend
rebuilds that exact envelope, so every field below must match.

### Step 1 — Install

```bash
npm install @cosmjs/amino@^0.32 @cosmjs/encoding@^0.32
```

### Step 2 — Request the auth message

```js
// POST /user/auth/message
// body: { "cosmos": { "address": "<bech32 address>", "blockChain": 118 }, "purpose": "login" }
const { data } = await api.post('/user/auth/message', {
  cosmos: { address, blockChain: 118 },
  purpose: 'login',
})
const { message, messageKey } = data
```

### Step 3 — Load the signer

From the user's BIP-39 mnemonic (standard Cosmos path `m/44'/118'/0'/0/0`). The `prefix` must match
the chain you are using: `cosmos`, `osmo` or `akash`.

```js
import { Secp256k1HdWallet, makeCosmoshubPath } from '@cosmjs/amino'

const signer = await Secp256k1HdWallet.fromMnemonic(mnemonic, {
  prefix: 'cosmos',                 // 'cosmos' | 'osmo' | 'akash'
  hdPaths: [makeCosmoshubPath(0)],
})

const [{ address }] = await signer.getAccounts()
```

Or from a raw 32-byte secp256k1 private key the app already holds:

```js
import { Secp256k1Wallet } from '@cosmjs/amino'

const signer = await Secp256k1Wallet.fromKey(privateKeyBytes, 'cosmos')
```

### Step 4 — Build the ADR-036 sign document

All of these values are fixed. Do not customise any of them.

| Field | Value |
|---|---|
| `chain_id` | `""` (empty) |
| `account_number` | `"0"` |
| `sequence` | `"0"` |
| `fee` | `{ "gas": "0", "amount": [] }` |
| `memo` | `""` |
| `msgs` | one `sign/MsgSignData` — `signer` is the address, `data` is the **base64 of the UTF-8 message** |

```js
import { makeSignDoc } from '@cosmjs/amino'
import { toBase64, toUtf8 } from '@cosmjs/encoding'

const signDoc = makeSignDoc(
  [{ type: 'sign/MsgSignData', value: { signer: address, data: toBase64(toUtf8(message)) } }],
  { gas: '0', amount: [] },  // fee
  '',                        // chainId
  '',                        // memo
  '0',                       // accountNumber
  '0'                        // sequence
)
```

### Step 5 — Sign the document

```js
const { signature } = await signer.signAmino(address, signDoc)
```

`signature` is a `StdSignature` object: `{ pub_key, signature }`.

### Step 6 — Send it

Stringify the whole object into the single `signature` header:

```js
await api.post('/user/login', body, {
  headers: { signature: JSON.stringify(signature), messageKey },
})
```

### Complete method

```js
import { makeSignDoc } from '@cosmjs/amino'
import { toBase64, toUtf8 } from '@cosmjs/encoding'

/**
 * @param {OfflineAminoSigner} signer   Secp256k1HdWallet / Secp256k1Wallet for this address
 * @param {string} address              bech32 address, exactly as it appears in the message
 * @param {string} message              the exact string from POST /user/auth/message
 * @returns {Promise<string>}           JSON-stringified StdSignature, ready for the header
 */
export async function signAuthMessageCosmos(signer, address, message) {
  const signDoc = makeSignDoc(
    [{ type: 'sign/MsgSignData', value: { signer: address, data: toBase64(toUtf8(message)) } }],
    { gas: '0', amount: [] },  // fee
    '',                        // chainId
    '',                        // memo
    '0',                       // accountNumber
    '0'                        // sequence
  )

  const { signature } = await signer.signAmino(address, signDoc)
  return JSON.stringify(signature)
}
```

### Output format

A `StdSignature` object, stringified into the header:

```json
{
  "pub_key": {
    "type": "tendermint/PubKeySecp256k1",
    "value": "Ax9AwloPMTshIL6Enn+6uiOGuL8QRjWIcWZ1yKYfj2Ye"
  },
  "signature": "QrQGWlMYQSsStDjSzeybUV9zx/SsLXHfo1gPMBBRP90PNji36I2FX2osD3Knbpzcb9+Pg3CSBnmoFv7HeLRA1Q=="
}
```

- `pub_key.value` — base64 of the 33-byte compressed secp256k1 public key.
- `signature` — base64 of the 64-byte compact signature (`r` ‖ `s`).

Both come straight from the signer; do not re-encode them. On the wire:

```
signature: {"pub_key":{"type":"tendermint/PubKeySecp256k1","value":"Ax9AwloPMTshIL6Enn+6uiOGuL8QRjWIcWZ1yKYfj2Ye"},"signature":"QrQGWlMYQSsStDjSzeybUV9zx/SsLXHfo1gPMBBRP90PNji36I2FX2osD3Knbpzcb9+Pg3CSBnmoFv7HeLRA1Q=="}
messageKey: 6f1c9d2a-9a0e-4f3b-9c1d-2f7a5b8e4c10
```

### Cosmos notes

- **Send the whole `StdSignature` JSON-stringified as one header value.** Do not split `pub_key` and
  `signature` into two headers, and do not base64 the JSON.
- **No `prefix` is sent.** It is derived from the address itself, so the address in the message must
  carry the right prefix for the chain you named.
- **The prefix must match the `blockChain`.** One secp256k1 key produces `cosmos1…`, `osmo1…` and
  `akash1…` — the same key, three encodings. Build the signer at the prefix for the chain you intend
  to use, and generate the message with that same address. A `cosmos1…` address sent with
  `blockChain: 18000118` will not resolve.
- **Do not add a fee, memo or real `chain_id`.** Any deviation changes the serialised document, its
  hash, and therefore the signature.
- **Do not hand-roll the JSON.** `makeSignDoc` plus `signAmino` produce the canonical key ordering;
  building the document by hand will not match.
