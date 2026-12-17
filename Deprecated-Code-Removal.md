# FE Migration Guide — Deprecated APIs and Fields

Every replacement in this guide is live now. Each old API, request attribute or response attribute keeps working, side by side with its replacement, until you have migrated and the updated app or admin panel is released. Only then do we remove it.

**What we need from you**

1. Move each row to its replacement.
2. Confirm each row by its ID once it's done, with the app version or admin-panel release that ships it.
3. Tell us about any row you never used. We can remove those sooner.

**Kinds of change**

- **API:** the whole endpoint or GraphQL operation is removed.
- **Request:** a header, query or body parameter, or GraphQL argument or input field is removed.
- **Response:** a returned field is removed.

GraphQL rejects unknown arguments, so stop sending a removed GraphQL argument before we remove it.


---

## 1. `sahal_wallet` (REST)

### User (app)

#### Authentication

**Why:** the 12-character `callSecret` is a permanent per-device secret. It is replaced by short-lived, revocable access tokens (JWT).

| # | Old (to be removed) | Use instead |
|---|---|---|
| SU1 | **Request (header):** `Authorization: <callSecret>` (12 characters, no `Bearer`). It is sent:<ul><li>on every user REST route;</li><li>on every `coin_manager` user GraphQL operation;</li></ul> | `Authorization: Bearer <accessToken>` everywhere the callSecret is sent today.<ul><li>Get the token from `POST /v2/user/bulk/register` or `POST /user/login`.</li><li>Renew it with `POST /auth/refresh`.</li></ul> |
| SU20 | **Response:** `userDeviceId.callSecret`, returned by `PUT /user/toggleNotification` and `POST /user/bulk/register/wallet` | Nothing. Stop storing or reading it and use the access token (SU1) |
| SU19 | **Behaviour change:** `POST /auth/logout` will clear the device's `fcmToken`, so a logged-out device stops receiving push notifications | **Request (body):** send `fcmToken` on every `POST /user/login`. `POST /v2/user/bulk/register` already accepts it. Without it, the device gets no push notifications after logging back in |

#### Account: `username` replaces `customReferralCode`

**Why:** `username` is now the single handle of an account. Unlike the custom referral code, it can be changed at any time. Referral codes that users have already shared keep working.

| # | Old (to be removed) | Use instead |
|---|---|---|
| SU3 | **API:** `PUT /user/custom/referral/code`, body `{ customReferralCode }` | `PUT /user/account`, body `{ username }`.<ul><li>3–20 characters, no spaces, unique.</li><li>It can be changed at any time.</li><li>The response returns the account with `username`.</li></ul> |
| SU21 | **Response:** `customReferralCode` on the user account. It is returned by:<ul><li>`GET /user/kyc`</li><li>`POST /user/account/lookup`</li><li>`PUT /user/account`</li><li>`GET /user/referral/stats`</li><li>`GET /sub/orgs/user/accounts`</li><li>the account object (`userDeviceId.userAccountId`) in `POST /v2/user/bulk/register` and `POST /user/bulk/register/wallet`</li></ul> | `username`, which is already returned next to it |

#### Tokens

**Why:**

- `graph` only repeats the last 7 prices of the 24h history.
- `balance` is rounded, so it loses precision. `bal` is the exact amount, as a string.

| # | Old (to be removed) | Use instead |
|---|---|---|
| SU4 | **Response (per token)** in `GET /user/token`: `graph`, `balance` | `historicalPrices24h` (`[timestamp, price]` pairs; `graph` was the prices of its last 7 entries) and `bal` (string). The `commodityTokens` query flag is not affected |
| SU5 | **Response (per token)** in `GET /user/token/balances`: `balance` | `bal` (string) |

**No action needed (behaviour change):** when `POST /v2/user/bulk/register` or `POST /user/bulk/register/wallet` answers, the default tokens are already enabled, so `GET /user/token` returns them right away. Tokens the wallet holds, and custom tokens, still follow in the background a few seconds later. Registering a wallet again (for example, restoring it on a new phone) no longer re-enables a token the user disabled. `POST /user/login` doesn't change tokens.

#### Swap

**Why:** a swap provider tracks a swap by its own id, not by the transaction hash, and we match each swap's fee by that id. So every protocol now returns a `swapId` when the swap is created, and `GET /swap/status` will require it for every protocol. Today it is required only for `STON_FI`.

| # | Old (to be removed) | Use instead |
|---|---|---|
| SU6a | **Request (query)** in `GET /swap/status`: calling it **without `swapId`**. Today that is allowed for every protocol except `STON_FI`:<ul><li>`CHANGE_NOW` and `SKIP_GO` fall back to `txHash` as the provider's swap id;</li><li>`LIFI` tracks the swap by `txHash` alone.</li></ul> | Send `swapId` for **every** protocol (`LIFI`, `CHANGE_NOW`, `STON_FI`, `SKIP_GO`).<ul><li>Use the `swapId` that `POST /swap/transactions` returns. Every protocol now returns it on each transaction; for `LIFI`, each step transaction has its own.</li><li>`swapId` becomes required for every protocol, not only `STON_FI`.</li><li>`txHash` stays required.</li></ul> |
| SU6b | **Response (per route)** in `GET /swap/quote` (LI.FI routes): `steps` | Nothing. `POST /swap/transactions` builds the transaction from the quoted route by `routesId` |

#### Transaction history

**Why:** a Zakat payment is a Sahal Give donation. Sahal Give records the donation and its fee itself.

| # | Old (to be removed) | Use instead |
|---|---|---|
| SU8 | Value `ZAKAT` of the transaction `type`:<ul><li>**Request (body)** in `POST /transaction/history/bulk/insert`: `type: "ZAKAT"`</li><li>**Request (query)** in `GET /transaction/history`: `type=ZAKAT`</li></ul> | `type: "SAHAL GIVE"` (request body and query filter).<br>History rows saved earlier as `ZAKAT` can still come back with `type: "ZAKAT"`. Show them as Sahal Give |

#### Sahal Give

**Why:** the donation history is now grouped by cause, with totals for the whole history.

| # | Old (to be removed) | Use instead |
|---|---|---|
| SU9 | **Response** of `GET /sahal/give/user/donation` called without `version`: a flat list of donations, `{ total: { donationUsdAmount, tipUsdAmount }, userDonations: [] }` | Send `version=1` and use the grouped response:<br>`{ total: { donationUsdAmount, tipUsdAmount, totalTypes, peopleReached }, orgDonationTypes: [], fundingInitiatives: [] }`<ul><li>Each cause carries its own `userDonations`.</li><li>The filters work the same: `id`, `txHash`, `status`, `subStatus`, `walletAddressId`, `tokenId` and the dates.</li><li>`pageNum` and `pageSize` page the causes.</li><li>After the removal, the grouped response becomes the default and `version=1` is ignored, so nothing else changes on your side.</li></ul> |

#### Fiat

**Why:**

- One standard residential address replaces the old two-line address, for every provider.
- Counterparty rules are read-only and come from one object.
- Fields that only duplicate another field are dropped.

| # | Old (to be removed) | Use instead |
|---|---|---|
| SU10 | **API:** `GET /fiat/provider/wallets` | None. Mint and burn quotes already refuse an unregistered wallet with a `WALLET_*` error code |
| SU11 | **API:** `PUT /fiat/accounts/close` (body `{ accountRef }`) | None |
| SU12 | **API:** `PUT /fiat/kyc/session` | None. The provider doesn't accept KYC submitted by API |
| SU13 | **Request (body)** in `POST /fiat/kyc/session` and `PUT /fiat/kyc/profile`:<ul><li>`address { line1, line2, city, postcode }`</li><li>top-level `state`</li><li>top-level `countryId`</li></ul> | `residentialAddress { unit?, level?, buildingName?, buildingNumber?, streetNumber?, streetName, city, state, postcode, countryId }`.<br>When both are sent, `residentialAddress` wins |
| SU14 | **Response** of `GET /fiat/kyc`:<ul><li>`view=STATUS`: `address { line1, line2, city, state, postcode }`</li><li>`view=REQUIREMENTS`: the `address.*`, `state` and `countryId` entries of `fields` / `optionalFields`</li></ul> | <ul><li>`view=STATUS`: `residentialAddress`.</li><li>`view=REQUIREMENTS`: `residentialAddress.fields` (each part in form order, with whether it is required, its type and its maximum length) and `residentialAddress.replaces` (the `fields` / `optionalFields` entries it stands in for).</li></ul> |
| SU15 | **Response (account object)** in `POST /fiat/accounts` and `GET /fiat/accounts` (`view=SUMMARY`, `view=WITH_RAILS`): `depositRule`, `withdrawalRule` | `counterpartyRules { deposit, withdrawal }` |
| SU16 | **Response:** `instructions`, in each `rails[]` entry of `GET /fiat/accounts?view=WITH_RAILS` and in `GET /fiat/accounts?view=RAIL_INSTRUCTIONS` | `depositInstructions` (same value) |
| SU17 | **Response** of `PUT /fiat/accounts`: `requested`, `effective`, `ceiling` (each `{ depositRule, withdrawalRule }`) | Read the rules from `counterpartyRules` in `GET /fiat/accounts`. The rules are read-only now. The PUT response keeps `accountRef` and `primaryRailId` |
| SU18 | **Response** of `GET /fiat/currencies`: `available` | `isEnabled` (same value) |

**Not affected:** `counterpartyCeiling { depositRule, withdrawalRule }` in `GET /fiat/currencies` stays. It is not part of SU15 or SU17.

### Admin (admin panel)

**Why:** `username` replaces `customReferralCode`, as in SU3 and SU21.

| # | Old (to be removed) | Use instead |
|---|---|---|
| SA2 | **Response:** `customReferralCode` on the user account. It is returned by:<ul><li>`GET /admin/kyc`</li><li>`PUT /admin/kyc/status`</li><li>`GET /admin/user/accounts`</li><li>`PUT /admin/user/account`</li><li>`GET /admin/ambassador/request`</li><li>`PUT /admin/ambassador/request`</li><li>`PUT /admin/account/ambassador`</li><li>`GET /admin/revenue/list` (with or without `id`)</li><li>`GET /admin/revenue/withdrawal/requests`</li></ul>**Request (query):** `search` on `GET /admin/user/accounts` and `GET /admin/active/users/account/graph` stops matching `customReferralCode` | **Response:** `username`, which is already returned next to it.<br>**Request (query):** `search` keeps matching `referralCode` and `username` |

---

## 2. `coin_manager` (GraphQL)

### User (app)

| # | Old (to be removed) | Use instead |
|---|---|---|
| CU1 | **API:** query `getPoolsByBlockChain(blockChain, pageNum, pageSize)` (lower-case `g`), which returns a bare `[CommodityPool]` | Query `GetPoolsByBlockChain(blockChain, pageNum, pageSize)` (same arguments). It returns `{ total, commodityPools: [CommodityPool] }` |
| CU2 | Query `GetPortfoliosSummary`:<ul><li>**Request:** calling it without `version`</li><li>**Response:** `assets: [PortfolioAssetMetrics]`</li></ul> | Pass `version: 1` and read `groupedAssets { approved, debatable, pending, rejected }`. `overall` and `graphData` are unchanged |
| CU3 | Query `GetPortfolioAssets`:<ul><li>**Request:** calling it without `version`</li><li>**Response:** `portfolioAssets: [PortfolioAssetListing]`</li></ul> | Pass `version: 1` and read `groupedAssets { approved, debatable, pending, rejected }` and `overall` |
| CU4 | Queries `GetPortfolios` and `GetPortfolioAccounts`: **Request:** calling them without `version` | Pass `version: 1`. No field is removed. v1 adds the halal-meter breakdown (`overall` and the per-item breakdown), and `GetPortfolios` v1 works out worth and PnL from the real cost basis.<br>Keep sending `version: 1` to all four portfolio queries (CU2–CU4). It stays accepted after the removal |
| CU5 | Mutation `CreatePortfolioAccount`: **Request:** arguments `btc`, `svm`, `evm` and `walletsInfo: [WalletAddressInput { evm, svm, btc, cosmos }]` | Argument `accountsInfo: [AccountsInfoInput { evm: { address, title }, svm: { address, title }, btc: { address, title }, cosmos: [{ address, title, blockChain }] }]` |
| CU6 | Query `CryptoInsights`:<ul><li>**Request:** argument `chainName: BLOCKCHAIN_NAMES`</li><li>**Response:** `CryptoInsights` (capital `C`), a duplicate of the list</li></ul> | Argument `blockChain: Int`, and read `cryptoInsights` (same data) |
| CU7 | Queries `PoolPriceById`, `GetPoolsByBlockChain` and `getPoolsByBlockChain`: in `commodityTokenDetails` and `stableTokenDetails` (type `CommodityToken`), **Response:** `sahalSupportedChains: [JSON]`, `commoditySupportedChains: [JSON]` | `supportedChains: [SupportedChainsType]`: every chain of the token (`id`, `address`, `blockChain`, `decimals`, `tokenType`, `isEnabled`, …). Pick a chain by `blockChain`.<ul><li>Returned on every pool by all three queries.</li><li>In `GetPoolsByBlockChain`, the requested chain's `address`, `decimals` and `chainId` stay on the token details as today.</li><li>New, optional: `GetPoolsByBlockChain(…, id: String)` takes a pool's address to return only that pool.</li></ul> |

**Why:**

- CU1–CU6: each old form has a newer one that returns the same data or more, so the old form goes.
- CU7: chain data now comes from one source, `supportedChains`, the same as on `ShariahToken` (CA2).

### Admin (admin panel)

**Why:** chain data now comes from one source, `supportedChains`, the token's own chain records. The two JSON copies (`sahalSupportedChains`, `commoditySupportedChains`) go from responses. All of a token's chains, commodity chains included, are sent in `sahalSupportedChains`.

Every response that returns the two deprecated fields now returns `supportedChains` next to them, with one exception: `ShariahTokens` and `ShariahTokensListingForAdmin` return it only for a token fetched by `id`. In their list results (no `id`), fetch a token by `id` to get its chains.

| # | Old (to be removed) | Use instead |
|---|---|---|
| CA1 | Mutations `AddNewShariahToken(args: [AddTokenInput])` and `UpdateShariahToken(args: UpdateTokenInput)`: **Request:** input field `commoditySupportedChains: [JSON]` | Send every chain, commodity chains included, in `sahalSupportedChains: [SahalSupportedChainsInput]`.<ul><li>`commoditySupportedChains` is optional now: leave it out.</li><li>A token added with `isEnabledForCommodity: true` needs at least one entry in `sahalSupportedChains`.</li></ul> |
| CA2 | Type `ShariahToken`, **Response:** `sahalSupportedChains: [JSON]`, `commoditySupportedChains: [JSON]`. It is returned by:<ul><li>queries `ShariahTokensListingForAdmin` and `ShariahTokens`</li><li>query `CommodityTokens` (`commodityTokens`, `stableTokens`)</li><li>mutations `AddNewShariahToken`, `UpdateShariahToken`, `ReviewShariahToken`, `ToggleSahalWalletStatus`, `ToggleCommodityStatus`</li></ul> | `supportedChains: [SupportedChainsType { id, address, blockChain, decimals, tokenType, isEnabled, enabledForScreening, screeningDiscount, isEnabledForMrhbStore, isEnabledForSahalGive, isEnabledForSolanaGasRelayer, … }]`, returned by:<ul><li>`ShariahTokensListingForAdmin(id)` and `ShariahTokens(id)`: only for the token fetched by `id`, not in their list results;</li><li>`CommodityTokens`: on every token that has a chain (`null` for a token with none yet: treat it as an empty list);</li><li>all five mutations (an empty list when the token has no chain yet).</li></ul> |
| CA4 | Query `GetApprovedTokens` (its `ShariahToken`), **Response:** `sahalSupportedChains: [JSON]`, `commoditySupportedChains: [JSON]` | `supportedChains: [SupportedChainsType]`, as in CA2, on every token.<br>New, optional: `GetApprovedTokens(…, id: Int)` takes a token's `id` to return only that token. Without `fromDate`/`toDate`, the default last-7-days window doesn't apply to it |
| CA3 | **API:** mutations `SyncScreeningReqWalletsWithAccuounts`, `SyncScreeningReqMasterPubKeysWithWalletsAndAccuounts`, `SyncTokenChainIds`, `SyncTokensWithShariahTokens` (one-time data backfills) | None. Please confirm the admin panel doesn't call them |

`sahalSupportedChains` stays as the **request** input of `AddNewShariahToken` and `UpdateShariahToken`. Only the response fields go.
