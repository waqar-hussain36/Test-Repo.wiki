# Shared AWS Redis (ElastiCache) for all three repos

Status: implemented in code (all three repos). Still to do in AWS: section 7.
Date: 19 Oct 2026

Short names used in this document:

- BE = sahal_wallet_be
- CCM = crypto_coins_manager (3 apps: crypto_coins_manager, coin_manager_api, tijarx_streams_consumer)
- Consumer = sahal-transactions-consumer (3 apps: moralis-streams, sahal-transactions-listener, bcoin-events-listener)


## 1. The rules in short

1. One Redis per environment, used by all three repos:
   - local: your system Redis, `redis://127.0.0.1:6379` (all three repos share it, exactly like AWS)
   - staging: ElastiCache, URL in SSM parameter `REDIS_URL_STAGING`
   - prod: ElastiCache, URL in SSM parameter `REDIS_URL_PROD`
   - pre-prod: not used, left unchanged
2. Inside every container the variable is `REDIS_URL` (task-definition secret). The code reads only `REDIS_URL` and has no default URL: if it is not set, the app logs "REDIS_URL is not set" and runs without Redis (every cache read goes to its source). It never falls back to localhost.
3. Every key starts with its owner: `be:`, `ccm:`, `consumer:` or `shared:`. Keys are built only in the repo's `cache_keys.ts`.
4. Data needed by more than one repo is stored once. Only its owner writes it; the others only read it.
5. Every key has a TTL.
6. If a key is missing or expired, the reader gets the data from its source (DB, API, the other repo) and, if it is the owner, stores it again. Only one task loads the same key at a time.
7. If Redis is down, nothing hangs and nothing breaks: reads go to the source, writes are skipped.
8. Redis is no longer started inside any Docker image or task.
9. Never run FLUSHALL / FLUSHDB on staging or prod: the data of all three repos is in it.


## 2. Who owns which data

| Data | Key | Owner (writes) | Readers | Source when missing |
|---|---|---|---|---|
| sahal_info row | `shared:sahal-info` | BE | BE (every task), Consumer | DB |
| token price (per shariahTokenId) | `shared:price:token:{id}` | BE and Consumer (same function, same shape) | BE, Consumer | coin manager API |
| supported tokens (enabled SYSTEM tokens) | `consumer:supported-tokens` | Consumer | all 3 consumer apps | DB |
| Solana supported addresses | `consumer:supported-addresses:501` | Consumer | consumer (helius) | DB |
| Cosmos / Akash / Osmosis addresses | `ccm:cosmos:supported-addresses` | CCM | CCM | BE API |
| everything else | `be:...` / `ccm:...` | that repo | that repo | as before (DB / API) |

Why it is split this way:

- sahal_info: BE and the consumer read the same row (the two entity files map the same columns). It is now stored once. BE writes it; the consumer only reads it, so a future change to one entity file can never put a different shape in the shared key.
- Supported tokens and Solana addresses: only the consumer uses them in this shape. Before, each consumer app (and each task) loaded its own copy into memory. Now there is one copy in Redis for all of them. When tokens or addresses change, BE still calls the consumer's `/cache/supported-tokens` and `/cache/solana/addresses` endpoints, and the consumer rebuilds the key.
- Cosmos addresses (CCM) and Solana addresses (consumer) are different chains, so they are not the same data.
- Token prices: BE and the consumer both price tokens with the same coin manager query. Before, the BE kept them in Redis and each consumer process kept its own copy in memory. Now there is one entry per token for both repos (section 10). It is the one key with two writers, so both write it only through `toSharedTokenPriceEntries` in the shared block of `cache_keys.ts`.


## 3. All keys

### shared

| Key | Type | TTL | Notes |
|---|---|---|---|
| `shared:sahal-info` | STRING | 1 h | BE writes it on read-miss and right after every update |
| `shared:price:token:{shariahTokenId}` | STRING | 60 s (`TOKEN_PRICE_CACHE_TTL_SECONDS`) | written by BE and consumer after asking the coin manager (section 10) |

### be (sahal_wallet_be)

| Key | Was | TTL |
|---|---|---|
| `be:auth:denylist:{familyId}` | `auth_access_denylist_family_{familyId}` | access-token lifetime |
| `be:auth:msg:{messageKey}` | `auth_msg_{messageKey}` | 300 s |
| `be:user:email-verify:{userAccountId}:{email}` | `email_verify_{id}_{email}` | 300 s |
| `be:fiat:quote:mint:{quoteId}` | `fiat:quote:mint:{quoteId}` | provider expiry |
| `be:fiat:quote:burn:{quoteId}` | `fiat:quote:burn:{quoteId}` | provider expiry |
| `be:fiat:usd-prices` (hash) | `fiat_usd_prices` | 24 h |
| `shared:price:token:{shariahId}` (price, shared) + `be:price:token-graph:{shariahId}` (24h/1m history, BE only) | `token:{shariahId}` (both in one value) | 60 s |
| `be:swap:route:{uuid}` | `{uuid}` (no prefix) | route expiry |
| `be:swap:skip-venues` | `skip-go-swap-venue` | 24 h |
| `be:mrhb:vault-meta:{blockChain}:{vault}` | `mrhbInvest:vaultMeta:...` | 6 h |
| `be:mrhb:max-apr:{sourceKey}` | `mrhbInvest:maxReturnApr:...` | 30 min |
| `be:coin-exams:portfolio-trades` | `coinformance_portfolio_trades` | 120 s |
| `be:coin-exams:portfolio-totals` | `coinformance_portfolio_trading_totals` | 120 s |
| `be:transak:access-token` | `transak_access_token` | token expiry |
| `be:sub-orgs` | `subOrgsCache` | 1 h |
| `be:sahal-pool:enabled-pools` | `sahalPool:enabledPoolsForHoldings` | 30 min |
| `be:tx-history:token-price-sync:status` / `:stop` | `tx-history:token-price-sync` / `:stop` | 30 days / 24 h |
| `be:tx-history:supported-token-sync:status` / `:stop` | `tx-history:supported-token-sync` / `:stop` | 30 days / 24 h |
| `be:last-active:addresses` / `devices` / `accounts` (SETs) | `lastActive...` (JSON strings/arrays) | 50 h |
| `be:referral:ios:{deviceId}` | `ios_referral_{deviceId}` | 10 min |
| `be:sahal-config` | in-process memory, forever | 1 h |
| `be:stake:validator:{chainId}:{validatorAddress}` | in-process memory | 4 h |

### ccm (crypto_coins_manager)

| Key | Was | TTL |
|---|---|---|
| `ccm:cosmos:supported-addresses` | `cosmos:supported_addresses` | 5 min |
| `ccm:cosmos:tx-buffer:{chainId}` (LIST) | `cosmos:tx_buffer:{chainId}` (JSON array) | 1 h |
| `ccm:solana-token-list:{chainId}` (hash) | `solana_token_list:{chainId}` | 12 h |
| `ccm:coingecko:market-chart:{id}:{interval}:{period}` | `coingecko:market-chart:...` | 6 h / 120 s |
| `ccm:coingecko:history:call-slot` | `coingecko:history:call-slot` | 2 s / 15 s |
| `ccm:coingecko:history:cooldown` | `coingecko:history:cooldown` | 60 s |
| `ccm:coingecko:history:calls:{YYYY-MM}` | `coingecko:history:calls:...` | 40 days |

### consumer (sahal-transactions-consumer)

| Key | Was | TTL |
|---|---|---|
| `consumer:supported-tokens` (hash, field = address + chainId) | Map in memory, one per app/task | 24 h |
| `consumer:supported-addresses:501` (SET) | Map in memory, one per app/task | 24 h |
| `consumer:supported-tokens:version`, `consumer:supported-addresses:501:version` | - | same as their cache | what the DB looked like when the cache was built (section 9) |
| `consumer:lock:cache-freshness` | - | 50 s | the once-a-minute DB comparison runs on one task only |

Locks: `<key>:lock` (for example `consumer:supported-tokens:lock`), 30 to 120 s, released only by the task that holds them.

The old key names did not need a migration: the old Redis was wiped on every deploy.


## 4. How a read works (expired key, fallback, no duplicates)

All three repos have the same `RedisService` methods (BE on node-redis v4, CCM and consumer on v5).

`getOrSetRedisCache(key, ttl, loadFromSource)`:

1. Key found: return it.
2. Key missing or expired: take `<key>:lock`. The task that gets the lock calls `loadFromSource` (DB / API) and stores the result with the TTL. The other tasks wait up to 2 s for that result instead of loading the same data again.
3. Redis down: call `loadFromSource` and return its result; nothing is stored.

Used for `shared:sahal-info`, `be:sahal-config` and `be:stake:validator:...`. The other BE caches already worked this way (read, miss, fetch from the source, set).

Consumer lookups (`getCachedSupportedTokens`, `getSupportedSolanaAddresses`, `getSahalInfo`):

- One Redis round trip per event: all tokens of the event in one HMGET, all from/to addresses in one SMISMEMBER.
- The hash/set holds a marker (`__cache_populated__`), so "not supported" and "not built yet" are told apart in that same round trip.
- Not built yet (expired, new Redis): built from the DB under the lock, then read. With 3 apps and several tasks starting together, only one builds.
- Redis down: tokens come from a DB copy kept for 1 minute, addresses are looked up in the DB with exactly the addresses of the event, sahal info is read from the DB. Transactions keep being processed.
- A rebuild replaces the whole hash/set at once (temp key + RENAME), so a reader never sees a half-built list.

Connection (all repos):

- `disableOfflineQueue`: while Redis is unreachable a command fails at once, so the caller uses the source instead of waiting.
- App start waits at most 10 s for Redis (`REDIS_CONNECT_WAIT_MS`), then starts without it; the client keeps reconnecting.
- Redis errors are logged at most once a minute.

Other changes that remove duplicates or lost updates:

- `upsertRedisCache` keeps the key's TTL (KEEPTTL) and gives a TTL back to a key that lost it.
- Last-active ids (BE) are Redis SETs (SADD): each id is stored once, and two tasks writing at the same moment don't overwrite each other.
- The Cosmos tx buffer (CCM) is a Redis LIST: RPUSH to add, read-and-empty in one step. Before, two transactions buffered at the same moment could overwrite each other. If Redis is down, the transaction goes to the Lambda on its own instead of being lost.
- CCM's Solana token-list lock is released only by its owner.


## 5. What was changed, by repo

### BE (sahal_wallet_be)

- New `src/shared/cache/cache_keys.ts` (all keys).
- `src/shared/services/redis_cache.service.ts`: connection settings, `getOrSetRedisCache`, locks with owner token, set/list/hash helpers, KEEPTTL fix.
- Key renames in: token.service, auth-message.service, user.service, fiat_mint / fiat_burn / fiat_usd_valuation, sahal_crypto_coin_manager (and its spec), swap providers (change_now, lifi, stonfi, skip), arkonix_vault_reader, mrhb_invest, coin-exams, transak, sub-organizations, sahal_pool_crud, tx-history sync services, app.service.
- `sahalinfo.service.ts`, `sahal_config.service.ts`, `sahal_stake_validator.service.ts`: from in-process cache-manager to Redis.
- `user-token.service.ts`: last-active ids as SETs; the retry no longer saves addresses into the devices/accounts keys.
- `Dockerfile`: Redis, the overcommit sysctl, netcat and port 6379 removed; `CMD ["npm", "start"]`.
- `task_definitions/staging|prod/task_definition.json`: `REDIS_URL` secret added.
- `.env.example`, `config/*.env`: only `REDIS_URL` (REDIS_HOST / REDIS_PORT were not used); `config/development.docker.env` uses `host.docker.internal`.

### CCM (crypto_coins_manager)

- New `libs/shared-library/src/cache_keys.ts`.
- `libs/shared-library/src/redis_cache.service.ts`: same as BE (node-redis v5).
- Key renames in cosmos_config, custom-token.service, historical-token-prices.service (and its spec).
- `cosmos_lambda.service.ts`: tx buffer as a LIST, with the Redis-down fallback.
- `Dockerfile`: Redis and port 6379 removed; `CMD ["npm", "start"]`.
- `docker-compose.yaml`: port 6379 removed; `REDIS_URL=redis://host.docker.internal:6379`.
- `task_definitions/staging|prod/*.json` (6 files): `REDIS_URL` secret added; command is now `npm run start <app>` (no `redis-server`); `REDIS_URL=redis://localhost:6379` removed from `environment`.
- `.env.example`, `config/*.env`: only `REDIS_URL`.

### Consumer (sahal-transactions-consumer)

- `package.json` / `package-lock.json`: `redis` ^5.11.0 (same as CCM).
- New `libs/utils/src/cache_keys.ts` and `libs/utils/src/redis_cache.service.ts`; RedisService added to UtilsModule.
- `utils.service.ts`: the in-memory `supportedTokensCache`, `solanaAddressesCache` and `sahalInfoCache` are gone. They are replaced by `getCachedSupportedToken(s)`, `getSupportedSolanaAddresses` and `getSahalInfo` (section 4). The `/cache/...` endpoints rebuild the Redis keys.
- Call sites made async: moralis-streams, ton-api-streams, cosmos-streams, helius-streams, sahal_pool.service, bcoin-events-listener (its own token map is gone too).
- Specs updated for the new constructor parameter.
- `task_definitions/staging|prod/*.json` (6 files): `REDIS_URL` secret added.
- `.env.example`, `config/development.env`: `REDIS_URL=redis://127.0.0.1:6379`.
- Dockerfile: nothing to remove (it never had Redis).


## 6. Checked

- Type-check: BE and consumer clean; CCM build config clean (the remaining errors are old ones in CCM spec files).
- Unit tests: BE all 101 suites pass; CCM custom-token and historical-prices suites pass; consumer all suites pass (the DB-only suite is skipped, as before).
- Against a real Redis (v4 and v5 clients): cache-aside with lock (8 concurrent misses load the source once), TTLs, locks, sets, lists, atomic hash/set replace, Redis shut down and started again.
- Consumer caches against a real Redis: 5 tasks starting cold build the tokens hash once; TON tokens keyed in raw form; forced rebuild; expired key rebuilt; Redis down falls back to the DB and recovers.
- CCM tx buffer: 200 transactions buffered at the same time from 2 instances, all 200 kept and sent in one batch; Lambda down re-buffers; Redis down sends directly.
- The three consumer apps build with webpack (`redis` stays an external package).


## 7. Still to do (AWS and deploy)

1. Create ElastiCache for staging and prod: Valkey or Redis OSS 7.x, node-based, cluster mode disabled, 1 primary + 1 replica in another AZ, encryption in transit, AUTH token. (Serverless or cluster mode enabled would need a cluster client in the code.)
2. Security group of ElastiCache: allow TCP 6379 from the BE, CCM and consumer ECS services.
3. SSM SecureString parameters `REDIS_URL_STAGING` and `REDIS_URL_PROD`, value like `rediss://:<auth-token>@<primary-endpoint>:6379`.
4. Allow the ECS task execution role `ssm:GetParameters` on those two parameters (plus `kms:Decrypt` if a custom KMS key is used).
5. Consumer, on your machine: run `npm install` once (the `redis` package was added).
6. Deploy BE, CCM and consumer to staging together. Order does not matter: every reader falls back to its source until the key exists.
7. On staging, check:
   - the logs show "Redis client connected successfully"
   - `redis-cli --scan --pattern '*'` shows only `be:`, `ccm:`, `consumer:`, `shared:` keys
   - `TTL <key>` is never -1
   - login/logout across two BE tasks, a fiat quote, a swap
8. Then prod.

Pre-prod was left as it is. Its task definitions have no `REDIS_URL`, and the images no longer start Redis, so Redis-backed features there will not work until pre-prod gets its own `REDIS_URL`.


## 8. Keep it clean

- New key: add it to `cache_keys.ts` with its owner prefix and a TTL. Never use inline key strings.
- Shared key: add it to the `SHARED_CACHE_KEYS` block, and keep that block identical in all three repos. Only the owner writes it.
- Changing the shape of a cached value: give the key a new version (`:v2`).
- Many tasks writing the same key: use SADD / RPUSH / INCR, not GET + merge + SET.
- Reading many entries: HMGET / SMISMEMBER / MGET in one call, not one call per item.
- Don't cache what is tiny and never changes per task (supported chains, viem clients): memory is fine there.
- CloudWatch alarms per cluster: DatabaseMemoryUsagePercentage > 75 %, Evictions > 0, EngineCPUUtilization > 80 %, CurrConnections drop.
- On AWS use SCAN, never KEYS. Never FLUSHALL / FLUSHDB.
- Handy: `redis-cli --scan --pattern 'consumer:*'`, `TTL <key>` (-1 = bug), `MEMORY USAGE <key>`, `redis-cli --bigkeys`.

Not changed (still in each process's memory, small and short-lived): BE's HTTP response cache (CacheInterceptor, 5 s to 5 min), CCM's custom-token info (5 min), the consumer's AUDD provider/currency rows. Note that cache-manager has no size limit here (CCM's `max: 100` is ignored by cache-manager v6+).

Found but not changed (outside this task):

- BE `supportedChainsCache` (supported chains, in each task's memory) is refreshed only on the task that handled an admin chain update, and never drops a chain that was disabled. It is built from `supported_chains`, not from supported tokens.
- The `token_registry` midnight cron runs on every BE task at the same time. It is safe (the refreshes it triggers are merged into one rebuild), but a Redis lock would make the sync itself run once.

- BE `updateLastActiveTimestamps` is commented out (`//@Cron`), so the last-active sets are written but not read yet. When it is turned back on: the addresses set holds supported-address ids, while `updateLastActiveAddressesTimestamp` filters on the `address` column.
- BE `ios_referral` is read, but its write is commented out.


## 9. Supported tokens and addresses: size and changes

### How a change reaches the cache

| Change | What updates the cache | How fast |
|---|---|---|
| Coin manager pushes 1 or many tokens (`POST /supported/tokens/upsert`), admin `/sync`, midnight sync | `token_registry` calls the consumer `GET /cache/supported-tokens` | at once |
| Same, but that call failed (consumer deploying, network), or any other path (direct DB edit) | the once-a-minute check: row count + md5 of every column of every enabled SYSTEM token, compared with the cache's version | within 1 minute |
| Token disabled, address replaced, any column of one token changed | the same check sees a different md5 and rebuilds the whole hash | within 1 minute (at once with the call) |
| Several refresh calls at the same moment (the midnight cron runs on every BE task) | the first rebuilds; the others find the cache already built from the same DB state and skip | one rebuild |
| New Solana addresses (hourly Helius sync calls `GET /cache/solana/addresses`) | only the rows with an id above the newest one in the set are read and added (SADD) | at once / within 1 minute |
| Solana address removed, or committed late below the newest id | every 10 minutes the DB count is compared with the set size; a difference rebuilds the set | within 10 minutes |
| Cache expired (24 h) | the next read rebuilds it from the DB (one task, the others wait) | first read |

Readers never see a gap: a rebuild writes a temporary key and swaps it in with RENAME. In the test, 741 reads ran during a rebuild of 5,000 tokens and all of them found their token.

`token_registry.service.ts` needed no change. It writes only `supported_tokens` rows, and the only cache built from those rows is `consumer:supported-tokens`, covered above. Token prices are keyed by shariahTokenId and come from the coin manager, not from these rows. The supported-chains map it refreshes is built from `supported_chains`.

### Measured (real Postgres 16 + Redis 7, the consumer's own code)

| | 5,000 tokens / 5,000 addresses | 50,000 tokens / 500,000 addresses |
|---|---|---|
| Redis memory | tokens 4.1 MB, addresses 0.4 MB | tokens 41 MB, addresses 38 MB |
| Cold start, 5 tasks at once | 0.56 s, DB read once | 5.9 s, DB read once |
| Token lookup (21 tokens of one event) | 0.3-0.4 ms | 0.4 ms |
| Address lookup (11 addresses of one event) | 0.2-0.3 ms | 0.2 ms |
| Minute check, nothing changed | 29 ms (24 ms of it the token md5 query) | ~0.2 s |
| One token changed: detect + full rebuild | 0.37 s | 2.9 s |
| 25 new Solana addresses | 6 ms, no full reload | 10 ms, no full reload |
| Full address rebuild (count mismatch) | 40-60 ms | 3.6 s |

Lookup time does not grow with the list size: each event reads only its own tokens and addresses. On a 1-million-row address table the "newest id" check takes 0.07 ms; the full count (71 ms) runs only every 10 minutes.


## 10. Token prices: one cache for BE and consumer

Files: `sahal_wallet_be/src/shared/providers/sahal_crypto_coin_manager.ts` and `sahal-transactions-consumer/libs/utils/src/sahal_crypto_coin_manager.service.ts`.

Before:

- BE: Redis per token (price + 24h/1m history in one value). Every request waited the full timeout while the coin manager was down. A too-old price was asked for again on every request.
- Consumer: a copy in each process's memory, so the same price was fetched once per task.

Now both work the same way:

1. All requested tokens are read from `shared:price:token:{id}` in ONE Redis round trip (MGET).
2. Missing, expired or (transaction pricing) too-old tokens: ONE coin manager request for all of them. Concurrent callers asking for the same tokens share that request.
3. The answer is written back in one round trip, for 60 s. A token the coin manager has no price for is stored with `price: null`, so it is not asked for again on every call.
4. A too-old price is asked for again at most once per 15 s.
5. After a failed request, no new one is made for 30 s (`TOKEN_PRICE_FAILURE_COOLDOWN_SECONDS`); cached prices are returned at once.
6. Redis down: the coin manager is asked directly (nothing cached).

The entry has one shape for both repos (`SharedTokenPriceCacheType`, shared block of `cache_keys.ts`): the price as the coin manager sent it (a decimal string, no float rounding), symbol, updatedAt, priceLastUpdatedAt, percentChange24h / 7d, checkedAt. Both repos ask the same fields (`SHARED_TOKEN_PRICE_QUERY_FIELDS`) and build entries with the same function (`toSharedTokenPriceEntries`).

The BE's 24h/1m price history lives in its own key, `be:price:token-graph:{id}`. Price lookups (most of them, and all of the consumer's) never read those arrays, and a price-only refresh no longer wipes the graph data.

Return values are unchanged for callers: BE `fetchTokensPriceByShariahIds` (cached tokens with a numeric price, fetched tokens as the coin manager sent them) and consumer `getTokenPrices` (Map of `{ price, priceLastUpdatedAt }`). BE `fetchTokenPriceByShariahId` no longer has its own second cache layer; it goes through the shared one.

Checked: backend and consumer services run together on one real Redis, each with its own client (node-redis v4 / v5):

- The BE read prices the consumer had cached, with no coin manager call.
- The consumer read prices the BE had cached.
- Entries written by either side have the same fields and TTL.
- A tiny price (`0.000000012345678901234`) stayed exact.
