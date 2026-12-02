# Frontend Integration Guide: Solana Gas Relayer Fee Tokens and Solana Fiat Minting

This guide covers two changes:

- **Gas relayer fee tokens.** Admins now choose which tokens can pay the Solana gas relayer fee.
- **Solana fiat minting.** A Solana wallet must have a token account (ATA) for the token before a fiat mint into it is executed.

Section 1 covers the app and admin calls to Sahal BE. Section 2 covers the coin manager admin panel (GraphQL).

## Checklist

| # | Who | What to do | Required? |
|---|-----|------------|-----------|
| 1 | App | Before executing a Solana fiat mint, check the wallet's token account (ATA) and create it if missing ([1.3](#13-solana-fiat-minting-the-wallet-needs-a-token-account)) | **Yes** |
| 2 | App | Handle the new errors `FIAT_TOKEN_ACCOUNT_MISSING` (422) and `FIAT_TOKEN_ACCOUNT_CHECK_UNAVAILABLE` (503) on `POST /fiat/mint` ([errors](#new-errors-on-post-fiatmint)) | **Yes** |
| 3 | App | When the user sets a Solana default wallet, create its token account. The backend doesn't check it there, but automatic conversions to that wallet can't happen without it ([default wallet](#default-wallet-for-automatic-conversion)). | **Yes** |
| 4 | App | Offer only allowed fee tokens in the gas relayer, then send `validateGasRelayerToken: true` ([1.1](#11-gas-relayer-post-solanagasrelayertx)) | Yes, after admins enable fee tokens |
| 5 | App / Admin | Read the new `isEnabledForSolanaGasRelayer` field and filter on supported tokens ([1.2](#12-supported-tokens-new-field-and-filter)) | As needed |
| 6 | Admin panel | Add a "Solana gas relayer" toggle on Solana chain rows ([2](#2-coin-manager-admin-panel-graphql)) | **Yes** |

**Deprecated or removed fields:** none, in either repo. Every change adds something, and existing requests keep working as they are.

---

## 1. Sahal BE (`sahal_be`)

### 1.1 Gas relayer: `POST /solana/gas/relayer/tx`

**New optional request field**

| Field | Type | Default | Meaning |
|-------|------|---------|---------|
| `validateGasRelayerToken` | boolean | `false` | `true`: the backend refuses a fee paid in a token that isn't allowed. `false` or left out: the transaction is relayed as before. |

Send it as a JSON boolean. A string such as `"true"` gets a 400.

**Which tokens can pay the fee**

1. **The token being sent.** A fee in the same token the transaction sends to someone else is always allowed. A zero-amount transfer, or a transfer back to the sender's own wallet, doesn't count.
2. **Any token an admin has enabled**, meaning `isEnabledForSolanaGasRelayer: true` on the supported token. This applies to native SOL too: SOL is never "the token being sent" here, so it must be enabled to pay fees.

**Example request**

```json
POST /solana/gas/relayer/tx
{
  "serializedTxBase64": "AgAAAAAAAAAA...",
  "validateGasRelayerToken": true
}
```

**New error (only when `validateGasRelayerToken` is `true`)**

```json
{
  "statusCode": 406,
  "message": "Gas fee cannot be paid in this token: USDT",
  "error": "Not Acceptable"
}
```

The response on success is unchanged.

**What the app needs to do**

1. In the fee token picker, offer only:
   - the token being sent, and
   - tokens with `isEnabledForSolanaGasRelayer: true`. Get these from `GET /supported/tokens?blockChain=501&isEnabledForSolanaGasRelayer=true`.
2. Send `validateGasRelayerToken: true`. Release this only after admins have enabled the fee tokens users pay with, including SOL. Until then, those fees would be refused.
3. On a 406 with `Gas fee cannot be paid in this token`, ask the user to choose another fee token.

App versions that don't send the field are not affected.

### 1.2 Supported tokens: new field and filter

**New response field:** `isEnabledForSolanaGasRelayer` (boolean) is now returned on each token by:

| Endpoint | Where to find it |
|----------|------------------|
| `GET /supported/tokens` | on each token |
| `GET /admin/supported/tokens` | on each token |
| `GET /user/token` | inside `tokenId` |
| `GET /user/token/custom` | on each token |

**New optional query filter** on `GET /supported/tokens` and `GET /admin/supported/tokens`:

| Value | Result |
|-------|--------|
| `true` | only tokens that can pay the relayer fee |
| `false` | only tokens that can't |
| left out | no filter, so the list is the same as before |

Any other value is ignored, the same as the other flag filters.

```http
GET /supported/tokens?blockChain=501&isEnabledForSolanaGasRelayer=true
```

```json
{ "id": 120, "symbol": "USDC", "blockChain": 501, "address": "EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v", "isEnabledForSolanaGasRelayer": true, "...": "..." }
```

### 1.3 Solana fiat minting: the wallet needs a token account

**What changed.** A Solana wallet can only receive an SPL token (such as AUDD) if it has an associated token account (ATA) for that token. The backend now checks this when the mint is **executed** (`POST /fiat/mint`), before the user's balance is debited.

These endpoints do **not** check it:

- the mint quote (`POST /fiat/mint/quote`);
- setting the default wallet (`PUT /fiat/accounts/defaults`);
- opening an account (`POST /fiat/accounts`).

EVM wallets and native tokens are not affected.

#### Required flow

```
1. Check:   does the wallet have its token account for the mint?
2. Create:  if not, create it (the user's wallet signs and pays)
3. Wait:    until that transaction is confirmed
4. Quote:   POST /fiat/mint/quote
5. Mint:    POST /fiat/mint        <- the backend checks the token account here
```

Since the quote doesn't check, steps 1–3 can also run after the quote, as long as they finish before step 5. Doing them first is simpler: creating the account takes a few seconds, and the quote expires (`expiresAt` / `expiresInSeconds` in the quote response).

**Where the values come from**

- **Mint address:** `address` of the asset in `GET /fiat/conversion/assets` (`blockChain: 501`).
- **`tokenId`:** `id` of the same asset.
- **Wallet:** the wallet sent as `walletInfo.svm` in the quote.

**Example (TypeScript, `@solana/web3.js` and `@solana/spl-token`)**

```ts
import { Connection, PublicKey, Transaction } from '@solana/web3.js'
import { createAssociatedTokenAccountIdempotentInstruction, getAssociatedTokenAddressSync } from '@solana/spl-token'

/** Makes sure `owner` can receive `mint`. Resolves once the token account exists on chain. */
export async function ensureTokenAccount(
  connection: Connection,
  owner: PublicKey,
  mint: PublicKey,
  signTransaction: (tx: Transaction) => Promise<Transaction> // the app's wallet signer
): Promise<PublicKey> {
  // 1. The account that owns the mint is its token program (classic SPL Token or Token-2022)
  const mintInfo = await connection.getAccountInfo(mint, 'confirmed')
  if (!mintInfo) throw new Error('Token mint not found on this network')
  const tokenProgramId = mintInfo.owner

  // 2. Check the wallet's associated token account
  const ata = getAssociatedTokenAddressSync(mint, owner, false, tokenProgramId)
  if (await connection.getAccountInfo(ata, 'confirmed')) return ata // exists: nothing to do

  // 3. Create it. The wallet pays the rent and the fee. "Idempotent" means a retry can't fail because it already exists.
  const { blockhash, lastValidBlockHeight } = await connection.getLatestBlockhash('confirmed')
  const tx = new Transaction({ feePayer: owner, blockhash, lastValidBlockHeight }).add(
    createAssociatedTokenAccountIdempotentInstruction(owner, ata, owner, mint, tokenProgramId)
  )
  const signed = await signTransaction(tx)
  const signature = await connection.sendRawTransaction(signed.serialize())

  // 4. Wait for "confirmed". The backend reads at "confirmed", so the mint sees the new account.
  await connection.confirmTransaction({ signature, blockhash, lastValidBlockHeight }, 'confirmed')
  return ata
}
```

**Important**

- **Always derive the account with the mint's own token program,** as in step 1 above. A Token-2022 mint has a different account address from a classic SPL mint.
- **The user pays for the account.** Creating it costs about 0.0021 SOL in rent (kept in the account) plus a small network fee. If the wallet's SOL balance is too low, ask the user to add SOL first.
- **The gas relayer can't pay for this.** It only pays for a token account that receives a transfer in the same transaction, so it can't create a wallet's own account on its own.
- **The account doesn't expire.** Once created it stays until the user closes it, so create it once. It never needs recreating on a schedule.
- **Use the same Solana network as the backend:** devnet on staging and pre-prod, mainnet on production.

#### New errors on `POST /fiat/mint`

Each message starts with its error code, so match on that prefix. Both are returned before any money moves.

| Status | Code | Meaning | What the app should do |
|--------|------|---------|------------------------|
| 422 | `FIAT_TOKEN_ACCOUNT_MISSING` | The wallet has no token account for this token | Create it (steps 1–3), then call `POST /fiat/mint` again with the **same `quoteId`** and the same `IdempotencyKey`, while the quote is still valid. Only request a new quote if it has expired. |
| 503 | `FIAT_TOKEN_ACCOUNT_CHECK_UNAVAILABLE` | The backend couldn't check the account (Solana RPC or setup issue) | Not the user's fault. Show "please try again shortly" and allow a retry with the same quote. Don't ask the user to create anything. |

```json
{
  "statusCode": 422,
  "message": "FIAT_TOKEN_ACCOUNT_MISSING: this Solana wallet has no AUDD token account, so it cannot receive AUDD",
  "error": "Unprocessable Entity"
}
```

```json
{
  "statusCode": 503,
  "message": "FIAT_TOKEN_ACCOUNT_CHECK_UNAVAILABLE: could not check your wallet's AUDD token account, please try again",
  "error": "Service Unavailable"
}
```

**Example: recovering from a 422**

```
POST /fiat/mint   IdempotencyKey: 7c1e…   { "quoteId": "5581" }   ->  422 FIAT_TOKEN_ACCOUNT_MISSING
ensureTokenAccount(connection, wallet, mint, signTransaction)
POST /fiat/mint   IdempotencyKey: 7c1e…   { "quoteId": "5581" }   ->  200, mint executed
```

#### Default wallet for automatic conversion

The default wallet is where a held AUD balance is converted to automatically. It is set with `PUT /fiat/accounts/defaults`, or with `POST /fiat/accounts` when opening an account (`defaultWalletInfo.svm` with `defaultTokenId`).

**The backend doesn't check the token account when the default wallet is set,** so a Solana wallet without one is saved. The automatic conversion is a mint, so it is checked when it runs, and no tokens are minted to a wallet without the account. In that case:

1. The user gets a notification (`HOLDING_ACTION_NEEDED`) titled "Your wallet can't receive AUDD yet". It names the wallet and says how long they have.
2. The backend checks again every few minutes. If the user creates the token account in that time, the conversion goes ahead.
3. Otherwise the balance is withdrawn to the default bank account. With no bank account, it stays in the fiat account, usable as normal.

**What the app should do**

1. **When the user picks a Solana wallet as the default,** run `ensureTokenAccount` for that wallet and the default token's mint. The mint is the `address` of the asset in `GET /fiat/conversion/assets` whose `id` equals `defaultTokenId`.
2. **For users who already have a Solana default wallet,** run the same check. Their `defaults` block from `GET /fiat/accounts` shows it as `defaults.wallet.blockChain: 501`. Use `defaults.wallet.address` as the owner and `defaults.token.address` as the mint. A good time is when the user opens the fiat screen.

---

## 2. Coin Manager (admin panel, GraphQL)

### 2.1 New field

| Where | Field | Type |
|-------|-------|------|
| `input SahalSupportedChainsInput`, used in `AddNewShariahToken` and `UpdateShariahToken` | `isEnabledForSolanaGasRelayer` | `Boolean` (optional) |
| `type SupportedChainsType`, the `supportedChains` list of `ShariahToken` | `isEnabledForSolanaGasRelayer` | `Boolean` |

To read the current value, query `ShariahTokensListingForAdmin(id: <tokenId>)` and use `supportedChains[].isEnabledForSolanaGasRelayer`. Don't use the `sahalSupportedChains` JSON for this. It may not carry the flag.

### 2.2 Rules

- **Solana rows only (`chainId: 501`).** Setting it to `true` on any other chain refuses the whole save, and nothing is stored. Native SOL (address `0x0000000000dead`) can be enabled like any other Solana token.
- **Leaving it out on an update keeps the stored value.** New tokens start with `false`.
- **The save is checked again on the backend side** (Sahal BE), so a non-Solana token can't be switched on from anywhere.

**Error (GraphQL, read `errors[0].message`)**

```json
{
  "errors": [
    { "message": "Solana gas relayer can only be enabled for Solana tokens (chain 60, address 0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48)" }
  ]
}
```

### 2.3 What the admin panel needs to do

1. Show a "Can pay Solana gas relayer fee" toggle on **Solana chain rows only**.
2. Load its value from `supportedChains[].isEnabledForSolanaGasRelayer`.
3. Send `isEnabledForSolanaGasRelayer` in that chain entry on create or update. Leave it out on rows of other chains, or send `false`.
4. Keep sending the **whole chain entry**, as the form does today. An update sets the chain's other flags (`isEnabledForMrhbStore`, `enabledForScreening`, `isEnabledForSahalGive`, `screeningDiscount`) to off when they are left out. Only `isEnabledForSolanaGasRelayer` keeps its stored value when it is left out.
5. Show `errors[0].message` if the save is refused.

**Example: update**

```graphql
mutation {
  UpdateShariahToken(
    args: {
      id: 310
      sahalSupportedChains: [
        {
          chainId: 501
          address: "AUDDttiEpCydTm7joUMbYddm72jAWXZnCpPZtDoxqBSw"
          decimals: 6
          # ...the chain's other fields, as the form already sends them...
          isEnabledForSolanaGasRelayer: true
        }
      ]
    }
  ) {
    id
  }
}
```

**Example: create**

```graphql
mutation {
  AddNewShariahToken(
    args: [
      {
        name: "USD Coin"
        symbol: "USDC"
        # ...the other fields the form already sends...
        sahalSupportedChains: [
          { chainId: 501, address: "EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v", decimals: 6, isEnabledForSolanaGasRelayer: true }
          { chainId: 60, address: "0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48", decimals: 6 }
        ]
      }
    ]
  ) {
    id
  }
}
```

---
