# Base chain: frontend integration guide (`chainsVersion`)

Base is an EVM chain with `blockChain = 8453`. The backend returns Base only to an app build that asks for it. A
build that supports Base must send **`chainsVersion=2`** on the requests listed in this guide.

| `chainsVersion`         | What the app gets                                                                                    |
| ----------------------- | ---------------------------------------------------------------------------------------------------- |
| omitted (or `1`)        | The chains supported before Base. Base is left out of every list that covers all chains. Every build already in the stores gets this. |
| `2`                     | Everything above **plus Base**.                                                                      |
| `3` and higher (future) | Treated as "at least 2", so a newer app never loses chains.                                          |

## 1. Rules for the app

1. **Use the name `chainsVersion`, never `version`.** Older builds still send a `version` parameter to some of these
   endpoints. The backend ignores `version`, and reusing that name would turn Base on for those older builds.
2. **Send it as a number:**
   - GET requests: `chainsVersion=2` in the query string.
   - POST requests: `"chainsVersion": 2` in the JSON body.
   - GraphQL: `chainsVersion: 2` as an argument.
3. **Keep the value in one app constant** (for example `CHAINS_VERSION = 2`) and use it everywhere below. When
   another chain is added later, the backend raises the version and the app only bumps this constant.
4. **Let the backend decide which chains to show.** Build the chain picker, token lists and chain filters from
   `GET /supported/chains/wallet?chainsVersion=2`, not from a hard-coded list. If Base is in that response, show
   it. If it is not (for example while Base is switched off), hide it. No extra code is needed for either case.
5. **REST: sending it to extra requests is harmless.** The REST API ignores query and body fields an endpoint does
   not use. A shared HTTP helper that adds `chainsVersion` to every REST request is fine.
6. **GraphQL: send it only where this guide lists it.** GraphQL rejects an argument that an operation does not
   declare. Adding `chainsVersion` to any other query or mutation fails the whole request.

## 2. How Base availability works

The backend registers a Base address for every EVM wallet and records Base transfers. Without `chainsVersion`, an
app build that cannot display Base would receive Base tokens, balances, totals, history, NFTs and on-ramp
networks. The backend therefore filters Base out of the responses:

- **Without `chainsVersion=2`:** the app sees exactly the chains it saw before Base existed.
- **With `chainsVersion=2`:** the app also gets Base.
- **Explicit chain filters are always answered.** Base is hidden only from responses that cover **all** chains.
  When the app asks for a chain explicitly with a `blockChain` or `chainIds` filter, the backend answers for that
  chain. Only a Base-aware build sends `8453`.

### 2.1 Wallets registered before Base was enabled

**No app changes are needed for this.** Do not call the registration endpoints again to add Base.

| Wallet | How it gets its Base address | What a `chainsVersion=2` build sees |
| ------ | ---------------------------- | ----------------------------------- |
| Registered, imported or added after Base was enabled | Automatically, when the app registers it (`POST /user/bulk/register`, `POST /user/bulk/register/wallet`, `POST /v2/user/bulk/register`). These endpoints take no `chainsVersion`. | Everything: Base address, Base ETH, and Base tokens the wallet held at registration. |
| Registered before Base was enabled | A one-time backend update during the Base release gives every existing EVM wallet its Base address. | Base history, NFTs, push notifications for Base transfers, and automatic enabling of a received Base token. Base ETH and other Base tokens appear in the token list and totals once the wallet receives them on Base, or once the user enables them (`POST /user/token/enable` with `blockChain: 8453`). |

Before that backend update runs, a wallet registered before Base was enabled shows Base history only. History is
looked up by address, and an EVM address is the same on Base.

---

## 3. Wallet backend (`sahal_wallet_be`, REST)

### 3.1 Endpoints that need `chainsVersion=2`

| # | Method & path | Where to send it | What `chainsVersion=2` adds |
| - | ------------- | ---------------- | --------------------------- |
| 1 | `GET /supported/chains/wallet` | query | Base in the chain list |
| 2 | `GET /supported/tokens` | query | Base tokens, when no `blockChain` filter is sent (search, commodity, native and stablecoin lists, …) |
| 3 | `GET /user/token` | query | Base tokens, their balances, and their USD worth in every total (`allWalletsWorthInUsd`, halal/other breakdowns, 7-day change) |
| 4 | `POST /user/assets` | JSON body | The same as `GET /user/token`, for the crypto section |
| 5 | `GET /user/token/custom` | query | Base custom tokens, when no `blockChain` filter is sent |
| 6 | `GET /transaction/history` | query | Base transactions, when neither `blockChain` nor `chainIds` is sent |
| 7 | `GET /supported/addresses/nfts` | query | Base NFTs, when no `blockChain` is sent (production only; staging returns EVM NFTs for Ethereum, BSC and Polygon only) |
| 8 | `GET /transak/widget/url` | query | `base` in the Transak widget networks for the EVM address |
| 9 | `GET /coinbase/session/token` | query | `base` in the Coinbase on-ramp blockchains for the EVM address |

Without `chainsVersion=2`, every response above is the same as before Base existed.

#### 1. `GET /supported/chains/wallet`

```
GET /supported/chains/wallet?chainsVersion=2
```

Base appears in the list as:

```json
{
  "name": "Base",
  "chainValueForMob": 8453,
  "nativeTokenSymbol": "ETH",
  "nativeTokenAddress": "0x000000000000dead",
  "isEvmChain": true,
  "chainId": "8453",
  "explorerUrl": "https://basescan.org",
  "providers": [ ... ]
}
```

On staging, `chainId` is `84532` and the explorer is `https://sepolia.basescan.org`.

#### 2. `GET /supported/tokens`

```
GET /supported/tokens?pageNumber=0&pageSize=100&searchValue=usdc&chainsVersion=2
```

Send it on every call that has no `blockChain` filter: token search, commodity tokens, native-token lookups and
stablecoin lists. A call with `blockChain=8453` returns Base tokens with or without `chainsVersion`.

#### 3. `GET /user/token`

```
GET /user/token?walletsInfo=[...]&chainsVersion=2
```

Without it, Base ETH and any Base token the user holds are left out of `userEnabledTokens` and out of every worth
total. The portfolio value then matches what an older build shows.

#### 4. `POST /user/assets`

```json
{
  "walletsInfo": [ ... ],
  "fiatView": "SUMMARY",
  "chainsVersion": 2
}
```

#### 5. `GET /user/token/custom`

```
GET /user/token/custom?walletInfo={...}&pageSize=20&pageNumber=0&chainsVersion=2
```

Custom tokens are also created automatically from the wallet's on-chain balances. A Base token the user holds can
appear here even if the user never added it.

#### 6. `GET /transaction/history`

```
GET /transaction/history?walletAddresses=[...]&pageSize=10&pageNumber=0&chainsVersion=2
```

Send it on every history request:
- main history;
- token detail history (filtered by `tokenSymbol` / `tokenAddr`);
- contact history;
- pool history.

A `tokenSymbol=ETH` filter is **not** a chain filter. Without `chainsVersion=2`, it returns ETH history on every
chain except Base.

#### 7. `GET /supported/addresses/nfts`

```
GET /supported/addresses/nfts?walletsInfo={...}&pageNumber=0&pageSize=20&chainsVersion=2
```

#### 8. `GET /transak/widget/url` and 9. `GET /coinbase/session/token`

```
GET /transak/widget/url?evm=0x...&svm=...&chainsVersion=2
GET /coinbase/session/token?evm=0x...&svm=...&chainsVersion=2
```

Without it, the on-ramps do not offer the Base network. This stops a build that cannot show Base from buying
crypto delivered on Base.

### 3.2 Endpoints that need no change

These endpoints already accept Base when the app sends `8453` explicitly. The app needs Base in its own chain
mappings, not `chainsVersion`.

| Endpoint | What to send for Base |
| -------- | --------------------- |
| `GET /supported/chains/gas/price` | `blockChain=8453` |
| `GET /user/token/balances` | `blockChain=8453` |
| `POST /user/token/enable`, `PUT /user/token/disable`, `POST /user/token/bulk/enable`, `PUT /user/token/favourite` | `blockChain: 8453` |
| `POST /transaction/history/bulk/insert` | `tokenId` of the Base token (the chain comes from the token); `gasFee` in wei; `gasFeeTokenId` = the token id of Base ETH |
| `GET /supported/tokens/address` | `blockChain=8453` |
| `GET /swap/quote` | `fromToken` / `toToken`: ids of Base tokens, taken from the `chainsVersion=2` token lists (the chain comes from the token) |
| `GET /swap/status` | `fromChain=8453` and/or `toChain=8453`, with `protocol`, `txHash`, `swapId` and `fromAddress` as for any chain |
| `GET /swap/range` (ChangeNOW) | `fromTokenId` / `toTokenId`: ids of Base tokens |
| `POST /user/bulk/register`, `POST /user/bulk/register/wallet`, `POST /v2/user/bulk/register` | Nothing: the EVM address is registered for Base automatically (for older wallets, see section 2.1) |
| `GET /transaction/history/recent/addresses` | Nothing: it returns addresses only, and an EVM address is the same on every chain |

### 3.3 Base chain values

| Field | Value |
| ----- | ----- |
| `blockChain` / `chainValueForMob` | `8453` |
| `chainId` | `8453` (mainnet), `84532` (Base Sepolia on staging) |
| Chain type | EVM: same address, keys and signing as Ethereum |
| Native token | `ETH`, 18 decimals, address `0x000000000000dead` |
| Explorer | `https://basescan.org` (production), `https://sepolia.basescan.org` (staging); also returned as `explorerUrl` |
| Transak network / Coinbase blockchain | `base` (set by the backend) |
| GraphQL `EvmBlockchain` / `Blockchain` | `BASE` |
| GraphQL `BLOCKCHAIN_NAMES` | `Base` |

Add Base everywhere the app maps chains, next to the other EVM chains such as Arbitrum and Optimism. That includes:
- icons and explorer links;
- RPC selection and gas;
- address validation;
- chain types;
- swap chain maps.

---

## 4. Coin manager (`crypto_coins_manager`, GraphQL)

### 4.1 `CreatePortfolioAccount`: optional `chainsVersion` argument

When an EVM wallet is imported **without** `evmBlockChains`, the server creates one portfolio account per EVM
chain. Base is included in that default only when `chainsVersion: 2` is sent. An explicit `evmBlockChains` list is
always used as sent.

```graphql
mutation CreatePortfolioAccount(
  $portfolioId: Int
  $title: String
  $description: String
  $btc: String
  $svm: String
  $evm: String
  $evmBlockChains: [EvmBlockchain!]
  $walletsInfo: [WalletAddressInput!]
  $accountsInfo: [AccountsInfoInput!]
  $chainsVersion: Int
) {
  CreatePortfolioAccount(
    portfolioId: $portfolioId
    title: $title
    description: $description
    btc: $btc
    svm: $svm
    evm: $evm
    evmBlockChains: $evmBlockChains
    walletsInfo: $walletsInfo
    accountsInfo: $accountsInfo
    chainsVersion: $chainsVersion
  ) { ... }
}
```

What the app should do:

- Send `chainsVersion: 2` with every `CreatePortfolioAccount` call.
- When the app sends its own `evmBlockChains` list built from `GET /supported/chains/wallet?chainsVersion=2`, that
  list contains Base. Send it as the GraphQL enum value `BASE`.
- **Release order:** the coin manager accepts `$chainsVersion` only after the backend release that adds it is live.
  Before that, GraphQL rejects the argument, so release the app after the backend.

### 4.2 Everything else in the coin manager: no change

- Do **not** add `chainsVersion` to any other query or mutation. It is not declared there and fails the request.
- `GetPortfolios`, `GetPortfolioAccounts`, `GetPortfoliosSummary`, assets and transactions return whatever
  accounts the portfolio has. A portfolio has Base accounts only if a Base-aware build created them (section 6).
- `Blockchain`, `EvmBlockchain` and `BLOCKCHAIN_NAMES` already contain `BASE` / `Base`. `CryptoInsights` may list
  Base in a token's `supported_chains` (market data), a field the app does not read today.

---