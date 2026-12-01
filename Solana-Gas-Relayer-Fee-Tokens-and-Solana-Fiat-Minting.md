# Frontend Integration Guide: Solana Gas Relayer Fee Tokens and Solana Fiat Minting

This guide covers two changes:

- **Gas relayer fee tokens.** Admins now choose which tokens can pay the Solana gas relayer fee.
- **Solana fiat minting.** A Solana wallet must have a token account (ATA) for the token before fiat can be minted into it, or before it can be set as the default wallet.

Section 1 covers the app and admin calls to Sahal BE. Section 2 covers the coin manager admin panel (GraphQL).

## Checklist

| # | Who | What to do | Required? |
|---|-----|------------|-----------|
| 1 | App | Before a Solana fiat mint, check the wallet's token account (ATA), create it if missing, then quote and mint ([1.3](#13-solana-fiat-minting-the-wallet-needs-a-token-account)) | **Yes** |
| 2 | App | Handle the new errors `FIAT_TOKEN_ACCOUNT_MISSING` (422) and `FIAT_TOKEN_ACCOUNT_CHECK_UNAVAILABLE` (503) on the mint and default-wallet endpoints ([errors](#new-errors)) | **Yes** |
| 3 | App | Before setting a Solana default wallet (`PUT /fiat/accounts/defaults`, or `POST /fiat/accounts` with a default wallet), create its token account. The backend now refuses the wallet without one ([default wallet](#default-wallet-put-fiataccountsdefaults-and-post-fiataccounts)). | **Yes** |
| 3a | App | For users who already have a Solana default wallet, create its token account if it's missing. These defaults were saved before the check existed. | **Yes** |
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

**What changed.** A Solana wallet can only receive an SPL token (such as AUDD) if it has an associated token account (ATA) for that token. The backend now checks this:

- when quoting (`POST /fiat/mint/quote`);
- again when minting (`POST /fiat/mint`), because the account can be closed after the quote;
- when a Solana wallet is set as the default wallet ([see below](#default-wallet-put-fiataccountsdefaults-and-post-fiataccounts)).

A wallet without the account is refused before anything is charged or saved.

EVM wallets and native tokens are not affected.

#### Required flow

```
1. Check:   does the wallet have its token account for the mint?
2. Create:  if not, create it (the user's wallet signs and pays)
3. Wait:    until that transaction is confirmed
4. Quote:   POST /fiat/mint/quote
5. Mint:    POST /fiat/mint
```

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
  if (await connection.getAccountInfo(ata, 'confirmed')) return ata // exists: go straight to the quote

  // 3. Create it. The wallet pays the rent and the fee. "Idempotent" means a retry can't fail because it already exists.
  const { blockhash, lastValidBlockHeight } = await connection.getLatestBlockhash('confirmed')
  const tx = new Transaction({ feePayer: owner, blockhash, lastValidBlockHeight }).add(
    createAssociatedTokenAccountIdempotentInstruction(owner, ata, owner, mint, tokenProgramId)
  )
  const signed = await signTransaction(tx)
  const signature = await connection.sendRawTransaction(signed.serialize())

  // 4. Wait for "confirmed". The backend reads at "confirmed", so the quote sees the new account.
  await connection.confirmTransaction({ signature, blockhash, lastValidBlockHeight }, 'confirmed')
  return ata
}
```

**Important**

- **Always derive the account with the mint's own token program,** as in step 1 above. A Token-2022 mint has a different account address from a classic SPL mint.
- **The user pays for the account.** Creating it costs about 0.0021 SOL in rent (kept in the account) plus a small network fee. If the wallet's SOL balance is too low, ask the user to add SOL first.
- **The gas relayer can't pay for this.** It only pays for a token account that receives a transfer in the same transaction, so it can't create a wallet's own account on its own.
- **Use the same Solana network as the backend:** devnet on staging and pre-prod, mainnet on production.

#### New errors

These come from `POST /fiat/mint/quote`, `POST /fiat/mint`, `PUT /fiat/accounts/defaults` and `POST /fiat/accounts`. Each message starts with its error code, so match on that prefix.

| Status | Code | Meaning | What the app should do |
|--------|------|---------|------------------------|
| 422 | `FIAT_TOKEN_ACCOUNT_MISSING` | The wallet has no token account for this token | Run the create step above, then request a **new** quote, or send the defaults again |
| 503 | `FIAT_TOKEN_ACCOUNT_CHECK_UNAVAILABLE` | The backend couldn't check the account (Solana RPC or setup issue) | Not the user's fault. Show "please try again shortly" and allow a retry. Don't ask the user to create anything. |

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

#### Default wallet: `PUT /fiat/accounts/defaults` and `POST /fiat/accounts`

The default wallet is where a held AUD balance is converted to automatically. Setting a Solana wallet as the default (`defaultWalletInfo.svm` with `defaultTokenId`) now runs the same check. This applies when updating the defaults and when opening an account with a default wallet.

| Request | Result |
|---------|--------|
| Solana wallet with its token account | Saved as before |
| Solana wallet without it | 422 `FIAT_TOKEN_ACCOUNT_MISSING`. Nothing is saved, and an account being opened is not created. |
| The check can't be made | 503 `FIAT_TOKEN_ACCOUNT_CHECK_UNAVAILABLE`. Nothing is saved. |
| Only `defaultTokenId` changes | The stored wallet is checked against the new token |
| Only `defaultBeneficiaryRef` changes | No check |
| EVM wallet | No check, unchanged |

**Examples**

```json
PUT /fiat/accounts/defaults
{
  "accountRef": "acc_7Kd92mQx",
  "defaultWalletInfo": { "svm": "DAdmbuHd5Viw7bhtpLCYHxq2pf655GHAkaU3AS5JwJff" },
  "defaultTokenId": 43
}
```

```json
POST /fiat/accounts        (with the IdempotencyKey header, as before)
{
  "currency": "AUD",
  "defaultWalletInfo": { "svm": "DAdmbuHd5Viw7bhtpLCYHxq2pf655GHAkaU3AS5JwJff" },
  "defaultTokenId": 43
}
```

**What the app should do**

1. When the user picks a Solana wallet as the default, first run `ensureTokenAccount` for that wallet and the default token's mint. The mint is the `address` of the asset in `GET /fiat/conversion/assets` whose `id` equals `defaultTokenId`.
2. Then send the request. On a 422 or 503, handle it as in [New errors](#new-errors).
3. **Defaults saved before this release were not checked.** The account's `defaults` block from `GET /fiat/accounts` shows a Solana default as `defaults.wallet.blockChain: 501`. In that case, run `ensureTokenAccount` with `defaults.wallet.address` as the owner and `defaults.token.address` as the mint. A good time is when the user opens the fiat screen. Without the token account, their automatic conversions fail.

The automatic conversion checks again when it mints. If the token account is missing at that point, the conversion fails and is retried. Once the retries run out, the balance goes to the default bank account.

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
4. Show `errors[0].message` if the save is refused.

**Example: update**

```graphql
mutation {
  UpdateShariahToken(
    args: {
      id: 310
      sahalSupportedChains: [
        { chainId: 501, address: "AUDDttiEpCydTm7joUMbYddm72jAWXZnCpPZtDoxqBSw", decimals: 6, isEnabledForSolanaGasRelayer: true }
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
