# Production Release Guide: Sahal Money (AUDD), Base Chain, Shared Redis and Transaction History Pricing

| | |
|---|---|
| **Release** | Merge `staging` into `main` in three repositories. A merge to `main` deploys to production automatically through GitHub Actions, **except the Coin Manager TijarX streams consumer** ([Section 4.1](#41-deploy-the-tijarx-streams-consumer-by-hand)). |
| **PRs** | `staging` → `main`: Coin Manager [crypto_coins_manager#791](https://github.com/Marhaba-DeFi/crypto_coins_manager/pull/791) · Backend [sahal_wallet_be#2913](https://github.com/Marhaba-DeFi/sahal_wallet_be/pull/2913) · Consumer [sahal-transactions-consumer#565](https://github.com/Marhaba-DeFi/sahal-transactions-consumer/pull/565) |
| **AWS** | Account `293923300115` · region `eu-west-2` · ECS cluster `mrhb-prod-ecs` |

**What this release contains.** `main` has none of the work below yet; all of it ships in this one merge:

| Change | Repositories | Deployment impact |
|---|---|---|
| Sahal Money (AUDD fiat on/off-ramp) | Backend, Consumer, Coin Manager | New SSM parameters, 32 new tables, AUDD setup (Sections 2, 5, 6). **Ships switched off in production** (`FIAT_ENABLED=false`), see the note below. |
| Transaction history token pricing and backfill | all three | `transaction_history.supported_token_id`, backfill jobs (Sections 5, 7) |
| **Base chain** (`BLOCKCHAINS.BASE = 8453`, chain IDs `8453` / `84532`) | all three | New enum values in **both** databases **before any deploy**, a `supported_chains` row, the Moralis stream (Sections 5.0, 5.2, 6A) |
| **Shared Redis (AWS ElastiCache)** | all three | Redis is no longer started inside the containers. A prod ElastiCache and the SSM parameter `REDIS_URL_PROD` must exist, or the Backend does not start (Sections 1, 2) |
| Structured logging, request tracing, log redaction | all three | New `LOG_*` task-definition values (Section 3.1) |
| Coin Manager: one token on several addresses per chain, Shariah token de-duplication | Coin Manager | Constraint change and unique indexes (Section 5.2) |
| Solana gas relayer, transaction gas fee in base units, contract-address rejection in bulk register, auth logs | Backend, Consumer | Code only, no deployment step |

> **Sahal Money is off in production in this release.** The prod Backend task definition sets `FIAT_ENABLED=false`, so the Backend does not load the fiat module: no `/fiat/*` or `/admin/fiat/*` routes, no fiat background jobs, and `POST /user/assets` returns `fiat: null`. Still do everything the other sections need (the SSM parameters in 2.1, because the task definition references them; the database steps in Section 5). **Skip** runbook step 7, Section 6, Section 8.1 and the Sahal Money parts of runbook step 11 until fiat is turned on. Until then the Consumer logs `AUDD.Digital reference data not provisioned` once a minute; that is expected, and no AUDD event is lost (they stay in the SQS queue).

| Name in this guide | Repository | Task definitions deployed from `main` | ECS service |
|---|---|---|---|
| **Coin Manager** | `crypto_coins_manager` | `task_definitions/prod/task_definition.json` (cron app)<br>`task_definitions/prod/task_definition_api.json` (API) | `coins-manager-svc`<br>`coins-manager-api-svc` |
| **Coin Manager TijarX** | `crypto_coins_manager` | `task_definitions/prod/task_definition_tijarx_streams.json`. **Not deployed by a merge to `main`**: its workflow job only runs on a branch named `prod`. Deploy it by hand ([4.1](#41-deploy-the-tijarx-streams-consumer-by-hand)). | `tijarx-streams-consumer-svc` |
| **Backend** | `sahal_wallet_be` | `task_definitions/prod/task_definition.json` | `sahal-wallet-be-v2-svc` |
| **Consumer** | `sahal-transactions-consumer` | `task_definition_moralis_streams.json` (`moralis-streams` only) | `moralis-streams-consumer-svc` |

> The Consumer's other prod task definitions (`task_definition.json` for `sahal-trans-lstnr-svc`, `task_definition_bcoin.json` for `bcoin-consumer-svc`) were also changed (Redis and logging), but no workflow deploys them to prod. If those services run in production, they keep their current image and task definition after this release.

**Contents**
1. [Pre-deployment checklist](#1-pre-deployment-checklist)
2. [AWS SSM parameters](#2-aws-ssm-parameters)
3. [Task definition values (reference)](#3-task-definition-values-reference)
4. [Deployment runbook (in order)](#4-deployment-runbook-in-order)
5. [Database steps](#5-database-steps)
6. [Configure Sahal Money](#6-configure-sahal-money) and [enable Base](#6a-enable-the-base-chain)
7. [Transaction history backfill](#7-transaction-history-backfill)
8. [Post-deployment verification](#8-post-deployment-verification)
9. [Emergency controls and rollback](#9-emergency-controls-and-rollback)

---

## 1. Pre-deployment checklist

Every item must be done before the first merge.

| # | Item | Owner | Done |
|---|---|---|---|
| 1 | All **14 new SSM parameters** exist ([Section 2.1](#21-new-parameters-create-before-merging-14)) and the check command in 2.3 returns `[]`. A missing parameter stops the ECS task from starting. | DevOps | ☐ |
| 2 | `APP_AUTH_PROD` holds **exactly** the value of `app_auth` (command in 2.1). | DevOps | ☐ |
| 3 | The execution role `ecsTaskExecutionRole` can read the new parameters: `ssm:GetParameters` on `arn:aws:ssm:eu-west-2:293923300115:parameter/*`, plus `kms:Decrypt` if they use a customer-managed KMS key. | DevOps | ☐ |
| 4 | **Prod ElastiCache is ready** ([Section 2.5](#25-shared-redis-elasticache)): Valkey or Redis OSS 7.x, **cluster mode disabled** (the code uses a single-node client), encryption in transit, AUTH token, 1 primary + 1 replica in another AZ. Its security group allows TCP 6379 from the security groups of **all five** services in the tables above. `REDIS_URL_PROD` points to its **primary** endpoint. | DevOps | ☐ |
| 5 | **audd.digital production access is ready:** API keys issued, the mTLS client certificate is registered with AUDD, and the Backend's static egress IP is on AUDD's allow-list. | DevOps / Business | ☐ |
| 6 | **AUDD webhook path is live:** the webhook relay is deployed and the FIFO queue `audd-digital-event-listener-prod-audd-digital-events-queue.fifo` exists. The prod webhook URL is registered with AUDD. Only the relay may send to the queue (queue policy). The Consumer task role has `sqs:ReceiveMessage` and `sqs:DeleteMessage` on it. | DevOps | ☐ |
| 6a | **AUDD webhook token is brand new:** the relay checks a freshly generated prod token stored in SSM, and the same value is registered with AUDD ([Section 2.4](#24-audd-webhook-token-read-by-the-webhook-relay)). It is **not** any value that has ever been committed or used in another environment. | DevOps | ☐ |
| 7 | **Admin roles** `FIAT-ADMIN` (configuration) and `FIAT-OPS` (operations) exist in the admin service and are assigned to the people doing Section 6. The backfill in Section 7 uses the normal Sahal admin role. | Admin service | ☐ |
| 8 | **Backend task count:** with the shared Redis, signed auth messages and fiat quotes are visible to every Backend task, so the old "1 task or sticky sessions" rule is lifted **once every task runs the new revision**. Keep the current task count during the rollout; scale out only after step 5 of the runbook. | DevOps | ☐ |
| 9 | **Reference data:** the AUDD (Ethereum mainnet) row exists in `supported_tokens`, Australia exists in `country`, and an `aud` rate exists in the Coin Manager `fiat` table (filled by the hourly OpenExchange cron). | Data | ☐ |
| 10 | **Base prerequisites** ([Section 6A](#6a-enable-the-base-chain)): (a) the prod Moralis stream includes chain `0x2105`; (b) the prod Base RPC URL for the mobile app is encrypted the same way as the other prod chains' `providers` values; (c) the Ethereum Shariah token is approved, so the Base native ETH can be linked. `BASE_BALANCE_FETCH_CONTRACT` (`0xb348E48deF096378Aa30a871217973c5Cee7Fb2D`) is already deployed on Base mainnet (checked with `eth_getCode`). | Backend / Mobile | ☐ |
| 11 | **RDS snapshots** of `sahal_db` and `coins_manager_db` taken just before step 2 of the runbook. | DevOps | ☐ |
| 12 | **Change freeze announced:** from the Coin Manager deploy (runbook step 3) until the supported-token sync (runbook step 6): no Shariah-token edits in the admin panel, no Sahal info (`sahalinfo`) edits and no supported-chain edits. During the Backend rollout an edit served by an old task is not written to the shared Redis, so new tasks can keep serving the old value for up to 1 hour. | Product | ☐ |
| 13 | The database steps in [Section 5](#5-database-steps) have been rehearsed on pre-prod (or a restored copy of the prod snapshot). | Backend | ☐ |
| 14 | **Manual migration setup is ready:** a machine that can reach the production RDS instance, the release code (head of `staging`) of `sahal_wallet_be` **and** `crypto_coins_manager` checked out with `npm ci` done, and `config/production.env` filled with the production `DB_*` values in each ([Section 5](#5-database-steps)). In `crypto_coins_manager` this file must be **created**: the repository's own prod file is `config/prod.env`, which the `NODE_ENV=production` commands in Section 5 do not read. Neither checkout may have `DB_*` values in its `.env` file (they would win over `config/production.env`). A `psql` session to `sahal_db` and `coins_manager_db` is open for the SQL steps. | Backend / DevOps | ☐ |
| 15 | **Log volume agreed:** the Consumer and Coin Manager prod task definitions now set `LOG_LEVEL=verbose,debug,log,warn,error,fatal`, the Backend sets `LOG_LEVEL=debug,log,warn,error`, and all five set `LOG_HTTP_CLIENT_SUCCESS=true` (one line per outgoing HTTP call). Either accept the CloudWatch / Logz.io volume and cost, or lower them in the task definitions **before** merging (for example `LOG_LEVEL=log,warn,error,fatal` and `LOG_HTTP_CLIENT_SUCCESS=false`). | Backend / DevOps | ☐ |
| 16 | **TijarX manual deploy ready:** the person running runbook step 3 has `aws` and `jq` set up and can register task definitions and update `tijarx-streams-consumer-svc` ([4.1](#41-deploy-the-tijarx-streams-consumer-by-hand)). The workflow stays on `refs/heads/prod`, so the merge does not deploy TijarX. | DevOps | ☐ |

---

## 2. AWS SSM parameters

All parameters are **SecureString** in `eu-west-2`.

Create a parameter:

```bash
aws ssm put-parameter --region eu-west-2 --type SecureString \
  --name <NAME> --value '<value>'
```

### 2.1 NEW parameters: create before merging (14)

| # | Parameter | Read by (service → env var) | Value |
|---|---|---|---|
| 1 | `APP_AUTH_PROD` | Backend → `APP_AUTH`<br>Coin Manager API → `APP_AUTH`<br>Coin Manager cron → `APP_AUTH` | **Exactly the current value of `app_auth`.** Copy it with the command below. |
| 2 | `AUDD_CUSTOMER_API_KEY_PROD` | Backend → `AUDD_CUSTOMER_API_KEY` | AUDD Customer API key |
| 3 | `AUDD_API_KEY_PROD` | Backend → `AUDD_API_KEY` | AUDD Mint API key |
| 4 | `AUDD_USERNAME_PROD` | Backend → `AUDD_USERNAME` | AUDD Mint API username |
| 5 | `AUDD_PASSWORD_PROD` | Backend → `AUDD_PASSWORD` | AUDD Mint API password |
| 6 | `AUDD_TOTP_SECRET_PROD` | Backend → `AUDD_TOTP_SECRET` | AUDD Mint API TOTP seed |
| 7 | `AUDD_COMPANY_ID_PROD` | Backend → `AUDD_COMPANY_ID` | AUDD company ID |
| 8 | `AUDD_CERTIFICATE_PROD` | Backend → `AUDD_CERTIFICATE` | mTLS client certificate, **base64 of the whole PEM file** (`base64 -w0 client.crt`; on macOS `base64 -i client.crt`) |
| 9 | `AUDD_PRIVATE_KEY_PROD` | Backend → `AUDD_PRIVATE_KEY` | mTLS private key, **base64 of the whole PEM file** (same command) |
| 10 | `AUDD_CLIENT_KEY_PASSPHRASE_PROD` | Backend → `AUDD_CLIENT_KEY_PASSPHRASE` | Passphrase of the private key. SSM does not accept an empty value. If the key has no passphrase, ask the Backend team to remove this entry from the Backend task definition before merging. |
| 11 | `FIAT_IDENTIFIERS_ENCRYPTION_KEY_PROD` | Backend → `FIAT_IDENTIFIERS_ENCRYPTION_KEY` | Output of `openssl rand -base64 32` (must decode to exactly 32 bytes). **Back it up securely and never rotate it**: stored bank account numbers cannot be read without it. |
| 12 | `FIAT_BLIND_INDEX_KEY_PROD` | Backend → `FIAT_BLIND_INDEX_KEY`<br>Consumer → `FIAT_BLIND_INDEX_KEY` | A **new** output of `openssl rand -base64 32`. One value read by both services. It must be **different** from parameter 11. |
| 13 | `COIN_GECKO_HISTORY_API_KEY_PROD` | Coin Manager API → `COIN_GECKO_HISTORY_API_KEY` | Free CoinGecko **Demo** key (`api.coingecko.com`). This is separate from the existing paid key `COIN_GECKO_API_KEYS_PROD`. |
| 14 | `REDIS_URL_PROD` | Backend, Consumer `moralis-streams`, Coin Manager cron, API and TijarX → `REDIS_URL` | `rediss://:<auth-token>@<primary-endpoint>:6379` of the prod ElastiCache ([2.5](#25-shared-redis-elasticache)). `rediss://` (two `s`) means TLS and is required with encryption in transit. Use the **primary** endpoint, never a reader or a node endpoint. URL-encode the AUTH token if it contains `@`, `:` or `/`. |

Copy `app_auth` into `APP_AUTH_PROD`:

```bash
aws ssm put-parameter --region eu-west-2 --type SecureString --name APP_AUTH_PROD \
  --value "$(aws ssm get-parameter --region eu-west-2 --name app_auth --with-decryption \
            --query Parameter.Value --output text)"
```

> **Why the values must be equal:** the Coin Manager is deployed before the Backend. During that window the new Coin Manager sends `APP_AUTH_PROD` to the old Backend, which still checks `app_auth`. Other clients that already use `app_auth` also keep working.

### 2.2 EXISTING parameters: do not recreate

These parameters are already in production task definitions. They are listed only so you recognise them when you compare the task definitions with SSM.

| Parameter | Already used by | New use in this release |
|---|---|---|
| `SAHAL_API_KEY_PROD` | Backend `SAHAL_API_KEY` | Consumer `SAHAL_API_KEY` |
| `coins_manager_access_secret_prod` | Backend and Consumer `SHARIAH_APIS_ACCESS_KEY`; Coin Manager `ACCESS_SECRET` | none |
| `COIN_GECKO_API_KEYS_PROD` | Coin Manager | none |
| `SES_ACCESS_KEY_PROD`, `SES_SECRET_KEY_PROD` | Backend | none |
| `app_auth` | Backend, Coin Manager cron and Coin Manager API (current production) | Source value for `APP_AUTH_PROD`; prod task definitions switch to `APP_AUTH_PROD` in this release. **Keep it.** Pre-prod and the previous task-definition revisions (rollback) still read it. |

### 2.3 Check that everything exists

```bash
aws ssm get-parameters --region eu-west-2 --query 'InvalidParameters' --names \
  APP_AUTH_PROD AUDD_CUSTOMER_API_KEY_PROD AUDD_API_KEY_PROD AUDD_USERNAME_PROD \
  AUDD_PASSWORD_PROD AUDD_TOTP_SECRET_PROD AUDD_COMPANY_ID_PROD AUDD_CERTIFICATE_PROD \
  AUDD_PRIVATE_KEY_PROD AUDD_CLIENT_KEY_PASSPHRASE_PROD FIAT_IDENTIFIERS_ENCRYPTION_KEY_PROD \
  FIAT_BLIND_INDEX_KEY_PROD COIN_GECKO_HISTORY_API_KEY_PROD REDIS_URL_PROD \
  SAHAL_API_KEY_PROD coins_manager_access_secret_prod app_auth
```

Expected output: `[]`. Any name printed is missing.

### 2.4 AUDD webhook token (read by the webhook relay)

AUDD authenticates every webhook with one static shared token, sent as `Authorization: Secret <token>` or `X-API-KEY: <token>`. Anyone holding that token can send the relay fake deposit and withdrawal events. This parameter is read by the webhook relay (`audd-digital-event-listener`), not by the three task definitions above.

1. Generate a **brand-new** value for production only:

   ```bash
   openssl rand -hex 32
   ```

   Never reuse a value that has been committed to any repository, written in a config file, or used in staging or development.
2. Store it as a SecureString in the parameter the **prod** relay reads for its webhook token (overwrite the existing value if there is one):

   ```bash
   aws ssm put-parameter --region eu-west-2 --type SecureString --overwrite \
     --name <prod relay webhook-token parameter> --value '<new token>'
   ```

3. Register the same value with AUDD as the token for the prod webhook URL.
4. Redeploy or restart the relay so that it reads the new value.
5. Check: an AUDD test webhook reaches the queue, and a request with a wrong or missing token is rejected by the relay and does not reach the queue.

### 2.5 Shared Redis (ElastiCache)

Until now every container started its own Redis (`redis-server` in the image or the task `command`). In this release the images no longer contain Redis, and all three repositories share **one** prod ElastiCache. Keys are prefixed by owner: `be:` (Backend), `ccm:` (Coin Manager), `consumer:` (Consumer), and `shared:` (one copy read by several repositories, written only by its owner, for example `shared:sahal-info` and `shared:price:token:<id>`).

| Setting | Required value |
|---|---|
| Engine | Valkey or Redis OSS 7.x, node-based (not Serverless) |
| Cluster mode | **Disabled.** Serverless or cluster-mode-enabled would need a cluster client, which the code does not use. |
| Replication | 1 primary + 1 replica in another AZ, Multi-AZ automatic failover on |
| Encryption in transit | On (hence `rediss://`) |
| AUTH | On; the token goes in `REDIS_URL_PROD` |
| Security group | Inbound TCP 6379 from the security groups of `sahal-wallet-be-v2-svc`, `moralis-streams-consumer-svc`, `coins-manager-svc`, `coins-manager-api-svc` and `tijarx-streams-consumer-svc` |
| CloudWatch alarms | `DatabaseMemoryUsagePercentage` > 75 %, `Evictions` > 0, `EngineCPUUtilization` > 80 %, a drop in `CurrConnections` |

What happens when Redis is missing:
- **Backend** (`REDIS_REQUIRED=true`): if `REDIS_URL` is not set, or Redis cannot be reached within `REDIS_CONNECT_WAIT_MS` (10 s) at start, the task **refuses to start** (`... and REDIS_REQUIRED=true: not starting`). ECS keeps the old tasks running, so the rollout stalls instead of breaking production.
- **Coin Manager and Consumer** do not set `REDIS_REQUIRED`. They start, log `REDIS_URL is not set: starting without Redis` or `Redis error: ...`, and read every cached value from its source (database or API). That is slower but correct. Treat either log line as a failed deploy.

Operational rules:
- **Never run `FLUSHALL` or `FLUSHDB`**: the data of all three repositories is in this one Redis.
- Use `SCAN`, never `KEYS`.
- Every key has a TTL. `TTL <key>` returning `-1` is a bug; report it to the owning team.

Quick check from a host in the VPC (for example an ECS Exec session into a new Backend task, or a bastion):

```bash
redis-cli -u "$REDIS_URL" --tls PING                         # PONG
redis-cli -u "$REDIS_URL" --tls --scan --count 1000 | cut -d: -f1 | sort | uniq -c   # only be, ccm, consumer, shared
```

---

## 3. Task definition values (reference)

Every value below is set in the prod task definitions in the release branches. Use this section to recognise the new entries and to check values after the deploy (ECS console → task definition → latest revision, or the command in [Section 3.6](#36-check-the-deployed-backend-task-definition)).

### 3.1 Values in every service (Redis and logging)

Set in the Backend, Consumer `moralis-streams`, and Coin Manager cron, API and TijarX task definitions.

| Variable | Prod value | Note |
|---|---|---|
| `REDIS_URL` (SSM) | `REDIS_URL_PROD` | Replaces `redis://localhost:6379` in the Coin Manager task definitions. |
| `REDIS_CONNECT_WAIT_MS` | `10000` | How long a task waits for Redis at start. |
| `REDIS_STRICT_RECONNECT_WAIT_MS` | `500` | |
| `REDIS_REQUIRED` | `true` (**Backend only**) | See [2.5](#25-shared-redis-elasticache). |
| `REDIS_CACHE_LOGS` | `false` (Backend and Coin Manager; the Consumer has no per-key cache logs) | Turns off one log line per cache read, write and delete. |
| `LOG_LEVEL` | Backend: `debug,log,warn,error` (previously `error,log,warn`)<br>Consumer and Coin Manager: `verbose,debug,log,warn,error,fatal` | See checklist item 15. |
| `LOG_FORMAT` | `json` | One JSON object per line, with request ID. Update log searches and Logz.io parsing rules that expect plain text. |
| `LOG_HTTP_CLIENT_SUCCESS` | `true` | One line per successful outgoing HTTP call. |
| `LOG_HTTP_CLIENT_SLOW_MS` | `5000` | |
| `LOG_HTTP_BODIES` / `LOG_HTTP_BODY_MAX_CHARS` | `errors` / `2000` | Bodies are logged only for failed requests, with secrets and personal data redacted. |

The Coin Manager task definitions no longer have a `command` that starts `redis-server`; they run `npm run start <app>` directly. The Backend image now runs `npm start`.

Optional, not in the task definitions, code defaults apply: `LOG_HTTP_BODY_EXCLUDE_PATHS`, `LOG_HTTP_CLIENT_BODIES`, `LOG_HTTP_CLIENT_QUIET_HOSTS`, `LOG_PROPAGATE_REQUEST_ID_URLS`, and for the Consumer `TON_IN_PROGRESS_MAX_DELIVERIES`.

### 3.2 Values shared between services

| Variable | Backend | Consumer | Coin Manager | Prod value |
|---|---|---|---|---|
| `FIAT_BLIND_INDEX_KEY` | ✓ | ✓ | | SSM `FIAT_BLIND_INDEX_KEY_PROD` |
| `APP_AUTH` | ✓ | | ✓ cron and API | SSM `APP_AUTH_PROD` |
| `SAHAL_API_KEY` | ✓ | ✓ | | SSM `SAHAL_API_KEY_PROD` |
| `SHARIAH_APIS_ACCESS_KEY` / `ACCESS_SECRET` | ✓ | ✓ | ✓ (`ACCESS_SECRET`) | SSM `coins_manager_access_secret_prod` |
| `FIAT_BENEFICIARY_COOLDOWN_HOURS` | ✓ | ✓ | | `0`. Confirm this with compliance. If unset, the default is 24. |
| `TOKEN_PRICE_MAX_TX_AGE_SECONDS` / `TOKEN_PRICE_MAX_PRICE_AGE_SECONDS` | ✓ | ✓ | | `300` / `300` |
| `TOKEN_PRICE_CACHE_TTL_SECONDS` / `TOKEN_PRICE_FAILURE_COOLDOWN_SECONDS` | ✓ | ✓ | | `60` / `30` |
| `HISTORICAL_PRICES_API_TIMEOUT_MS` | ✓ | ✓ | | `120000` |
| `BASE_PROVIDER` | ✓ | ✓ | ✓ cron and API | Chainstack Base mainnet RPC (in the task definitions) |

### 3.3 Backend (new entries)

| Variable | Prod value |
|---|---|
| `AUDD_API_BASE_URL` | `https://api.mint.audd.digital` |
| `AUDD_MTLS_REQUIRED` | `true` (never `false` in prod) |
| `AUDD_API_TIMEOUT_MS` | `30000` |
| `AUDD_CONNECT_ATTEMPT_TIMEOUT_MS` | `3000` |
| `AUDD_BANK_PROVIDER_TYPE` | `BANKING_CIRCLE` |
| `AUDD_CA_BUNDLE` | empty |
| `FIAT_CRONS_ENABLED` | `true` |
| `FIAT_SCHEDULER_MAX_CONCURRENT_JOBS` | `2` (keep below `MAX_POOL_SIZE=10`) |
| `FIAT_MINIMUM_WHOLE_UNITS` | `1` |
| `FIAT_USD_PRICE_CACHE_SECONDS` | `300` |
| `DB_CONNECTION_TIMEOUT_MS` | `60000` |
| `ADMIN_AUTH_TIMEOUT_MS` | `10000` |
| `TX_HISTORY_BACKFILL_CRON_ENABLED` | `false` (the backfill is started by hand in Section 7) |
| `TX_HISTORY_PRICE_BACKFILL_DAYS` / `TX_HISTORY_PRICE_SWEEP_EVERY_DAYS` | `365` / `7` |
| **Base:** `MORALIS_BASE_CHAIN` / `MORALIS_BASE_CHAIN_ID` | `base` / `0x2105` |
| **Base:** `COVALEN_BASE_CHAIN` | `base-mainnet` |
| **Base:** `BASE_BALANCE_FETCH_CONTRACT` | `0xb348E48deF096378Aa30a871217973c5Cee7Fb2D` |
| SSM: `AUDD_*`, `FIAT_IDENTIFIERS_ENCRYPTION_KEY`, `FIAT_BLIND_INDEX_KEY`, `APP_AUTH`, `REDIS_URL` | Section 2 |

The remaining `FIAT_*` entries (sweeper, quote TTLs, wallet, sync) are set as they appear in the task definition.

These optional variables are not in the task definition and use their code defaults: `AUDD_IP_FAMILY` (unset; set it to `4` only if AUDD calls time out because the IPv6 route drops packets), `EVM_DELEGATION_RULES` (unset = EIP-7702 on every EVM chain), `ADDRESS_TYPE_CHECK_TIMEOUT_MS` (`3000`), `TOKEN_PRICE_MAX_CONCURRENT_JOBS` (`5`).

### 3.4 Consumer `moralis-streams` (new entries)

| Variable | Prod value |
|---|---|
| `AUDD_DIGITAL_STREAMS_SQS_URL` | `https://sqs.eu-west-2.amazonaws.com/293923300115/audd-digital-event-listener-prod-audd-digital-events-queue.fifo` |
| `SAHAL_WALLET_BE_BASE_URL` | `https://api-sahal.mrhb.network` |
| `FIAT_BENEFICIARY_COOLDOWN_HOURS` | `0` (same as the Backend) |
| `TOKEN_PRICE_RECOVERY_DISABLED` / `TOKEN_PRICE_RECOVERY_EVERY_HOURS` / `TOKEN_PRICE_RECOVERY_MAX_PRICE_DISTANCE_MINUTES` | `false` / `8` / `60` |
| **Base:** `MORALIS_STREAMS_BASE_CHAIN_ID` | `0x2105` |
| SSM: `FIAT_BLIND_INDEX_KEY`, `SAHAL_API_KEY`, `REDIS_URL` | Section 2 |

### 3.5 Coin Manager (new entries)

API (`task_definition_api.json`):

| Variable | Prod value |
|---|---|
| `COIN_GECKO_HISTORY_API_KEY` (SSM) | Section 2 |
| `COIN_GECKO_HISTORY_BASE_URL` | `https://api.coingecko.com/api/v3/coins` |
| `COIN_GECKO_MAX_HISTORY_DAYS` | `365` |
| `COIN_GECKO_HISTORY_MONTHLY_CALL_LIMIT` | `9000` |
| `FIAT_PRICE_STALE_AFTER_MINUTES` | `180` |
| **Base:** `MORALIS_BASE_CHAIN_ID` / `BASE_BALANCE_FETCH_CONTRACT` | `0x2105` / `0xb348E48deF096378Aa30a871217973c5Cee7Fb2D` |

The API task definition no longer has `UPDATE_SAHAL_SUPPORTED_TOKENS_URL`; the new code does not read it.

Cron (`task_definition.json`): `APP_AUTH` now points to `APP_AUTH_PROD`; new `MORALIS_BASE_CHAIN_ID`, `BASE_PROVIDER`, `ARBITRUM_PROVIDER`, `OPTIMISM_PROVIDER`; plus the Redis and logging values in 3.1.

TijarX (`task_definition_tijarx_streams.json`): only the Redis and logging values in 3.1, and the `command` without `redis-server`.

### 3.6 Check the deployed Backend task definition

After the Backend deploy, confirm the running revision:

```bash
TD=$(aws ecs describe-services --region eu-west-2 --cluster mrhb-prod-ecs --services sahal-wallet-be-v2-svc \
  --query 'services[0].taskDefinition' --output text)
aws ecs describe-task-definition --region eu-west-2 --task-definition "$TD" \
  --query "{auddEnv: length(taskDefinition.containerDefinitions[0].environment[?starts_with(name,'AUDD_')]), appAuth: taskDefinition.containerDefinitions[0].secrets[?name=='APP_AUTH'].valueFrom, redis: taskDefinition.containerDefinitions[0].secrets[?name=='REDIS_URL'].valueFrom, base: taskDefinition.containerDefinitions[0].environment[?name=='MORALIS_BASE_CHAIN_ID'].value}"
```

Expected: `auddEnv` is `6`, `appAuth` ends with `APP_AUTH_PROD`, `redis` ends with `REDIS_URL_PROD`, and `base` is `["0x2105"]`.

---

## 4. Deployment runbook (in order)

Follow the steps in order. Do not start a step until the check in the right-hand column passes.

| Step | Action | Check before moving on |
|---|---|---|
| 1 | Complete the [pre-deployment checklist](#1-pre-deployment-checklist). Take the RDS snapshots. | All items ticked |
| 2 | **Database, before any deploy (run by hand):** `sahal_db` Steps 0–4 and `coins_manager_db` Steps 0–1 ([Section 5](#5-database-steps)). Step 0 in both databases adds the Base enum values; **without it the new code cannot write any Base row** (Postgres rejects an unknown enum value). | The check queries in Section 5 return the expected results |
| 3 | **Merge the Coin Manager `staging` → `main` PR.** Wait until `coins-manager-svc` and `coins-manager-api-svc` finish rolling out. Then **deploy TijarX by hand** ([4.1](#41-deploy-the-tijarx-streams-consumer-by-hand)). | `GET <coin manager API>/fiat/price?currency=AUD` with header `Authorization: <coins_manager_access_secret_prod>` returns `isStale: false`. Each of the three services logs `Redis client connected successfully` and no `REDIS_URL is not set` / `Redis error`. No errors in the API logs. |
| 4 | **Coin Manager data step on the new code (run by hand):** `coins_manager_db` Step 2 ([Section 5.2](#52-coins_manager_db)). | `SyncTokenChainIds` reports its totals and no error |
| 5 | **Merge the Backend `staging` → `main` PR.** Wait until `sahal-wallet-be-v2-svc` finishes rolling out. | The task definition check in [3.6](#36-check-the-deployed-backend-task-definition) passes; health endpoint OK; `Redis client connected successfully` in the logs and no `not starting` error; `GET /user/token` and `POST /user/assets` work for a test user. |
| 6 | **Shariah-token merge, then the supported-token sync (run by hand):** first `coins_manager_db` Steps 3–4 ([Section 5.2](#52-coins_manager_db)). They must run **after** step 5: each merge tells the new Backend which token survived (`POST /supported/tokens/shariah/merged`, which the old Backend does not have). Then `POST /supported/tokens/sync` with body `{}` and an admin token, which refreshes the Backend tokens from the survivors. The same sync runs every night at 00:00 UTC; every Backend task starts it, but a Redis lock lets only one run it and the others log `Supported tokens sync skipped`. A `/sync` call made while it runs returns `Supported tokens sync is already in process, please wait.` End the change freeze when this step's checks pass. | Every merged group shows `sahalBeSynced: true`; all three unique indexes are created and valid; the `chain_id` query and the removed-Shariah-id query in [8.2](#82-existing-features-still-working) return no rows |
| 7 | **Configure Sahal Money:** [Section 6](#6-configure-sahal-money), steps 1–10. **Skip while fiat is off in production** (`FIAT_ENABLED=false`, see the note at the top). | The provider sync (step 9) succeeds |
| 8 | **Merge the Consumer `staging` → `main` PR.** Wait until `moralis-streams-consumer-svc` finishes rolling out. | Consumer logs `Redis client connected successfully` (and `AUDD.Digital reference data primed` once Sahal Money is configured; with fiat off it logs `not provisioned` instead, which is expected); no repeating SQS errors; checks in [8.2](#82-existing-features-still-working) pass |
| 9 | **Enable Base:** [Section 6A](#6a-enable-the-base-chain). | The Base checks in [8.3](#83-base-chain) pass |
| 10 | **Start the backfill:** [Section 7](#7-transaction-history-backfill). | Both jobs reach `COMPLETED` |
| 11 | Run the smoke test with an internal Australian user ([8.1](#81-sahal-money-smoke-test)). Open to users, then ramp the holding rule (Section 6 step 12). Skip both while fiat is off. Scale the Backend out if needed (checklist item 8). | All smoke-test items pass |

Do steps 5 to 8 close together. AUDD deposits are credited only once the Consumer runs; until then AUDD events wait safely in the SQS queue. Until the Consumer is deployed it still runs its old code without Redis; that is fine, because every reader falls back to its source until a shared key exists.

During a rolling deploy, old tasks use their own in-container Redis and new tasks use ElastiCache. A user who gets a sign-in message or a fiat quote from an old task and submits it to a new task (or the other way round) gets an "expired" error and has to retry. This lasts only for the rollout.

Watch a rollout:

```bash
aws ecs describe-services --region eu-west-2 --cluster mrhb-prod-ecs \
  --services coins-manager-svc coins-manager-api-svc tijarx-streams-consumer-svc sahal-wallet-be-v2-svc moralis-streams-consumer-svc \
  --query 'services[].{svc:serviceName,running:runningCount,desired:desiredCount,rollout:deployments[0].rolloutState,td:taskDefinition}'
```

### 4.1 Deploy the TijarX streams consumer by hand

The workflow job `tijarx-streams-consumer-prod-deploy` runs only on `refs/heads/prod`, so merging to `main` builds the image but does not deploy TijarX. Without this step, TijarX keeps its old image, which still starts its own Redis, and it misses the new shared library (Base, logging, Redis keys).

Run from the `crypto_coins_manager` checkout on the merged `main`, after the Coin Manager API has finished rolling out (it reuses the image the API now runs):

```bash
API_TD=$(aws ecs describe-services --region eu-west-2 --cluster mrhb-prod-ecs --services coins-manager-api-svc \
  --query 'services[0].taskDefinition' --output text)
IMAGE=$(aws ecs describe-task-definition --region eu-west-2 --task-definition "$API_TD" \
  --query "taskDefinition.containerDefinitions[?!contains(image,'fluentbit')].image | [0]" --output text)
echo "$IMAGE"   # must end with the 7-character SHA of the main merge commit

jq --arg img "$IMAGE" '(.containerDefinitions[] | select(.name=="tijarx-streams-consumer") | .image) = $img' \
  task_definitions/prod/task_definition_tijarx_streams.json > /tmp/tijarx-td.json
NEW_TD=$(aws ecs register-task-definition --region eu-west-2 --cli-input-json file:///tmp/tijarx-td.json \
  --query 'taskDefinition.taskDefinitionArn' --output text)
aws ecs update-service --region eu-west-2 --cluster mrhb-prod-ecs \
  --service tijarx-streams-consumer-svc --task-definition "$NEW_TD"
aws ecs wait services-stable --region eu-west-2 --cluster mrhb-prod-ecs --services tijarx-streams-consumer-svc
```

Check: the TijarX log shows `Redis client connected successfully` and keeps processing stream events.

---

## 5. Database steps

> **Migrations are run manually.** The GitHub Actions deploy only builds images and updates the ECS services. No service runs migrations on startup (`synchronize: false` everywhere, no `migrationsRun`). Every step in this section is run by hand by the release engineer, at the point the runbook in Section 4 names, and only after the RDS snapshots exist. If a step is skipped, the new code starts against a schema it does not match and requests fail.

Rehearse every step on pre-prod (or a restored copy of the prod snapshot) first.

How to run them:
- TypeORM steps: from the named repository on the release code (head of `staging`), after `npm ci`, with the production `DB_*` values in `config/production.env` and `NODE_ENV=production`. Do not commit `config/production.env` or anything under `src/migration/`.
- Both `ormconfig.ts` files load `.env` **before** `config/<NODE_ENV>.env`, and dotenv never overrides a value that is already set. So a `DB_*` (or `NODE_ENV`) value in `.env` or in your shell wins over `config/production.env`. Always prefix the command with `NODE_ENV=production`, keep `DB_*` out of `.env`, and before the first TypeORM step in each repository confirm the target:

  ```bash
  NODE_ENV=production node -e "require('dotenv').config();require('dotenv').config({path:'config/production.env'});console.log(process.env.DB_HOST, process.env.DB_NAME)"
  ```

  It must print the production RDS host and `sahal_db` (Backend) or `coins_manager_db` (Coin Manager).
- SQL steps: in `psql` (or another client in autocommit mode) connected to the database named in the heading. `CREATE INDEX CONCURRENTLY`, `DROP INDEX CONCURRENTLY` and `ALTER TYPE ... ADD VALUE` must not run inside a transaction block (a `DO` block is fine: it is its own transaction).
- A `CONCURRENTLY` statement that fails leaves an invalid index. Find it with `SELECT indexrelid::regclass FROM pg_index WHERE NOT indisvalid;`, drop it with `DROP INDEX CONCURRENTLY <name>;`, fix the cause, and run the statement again.

### 5.0 Why the Base enum values are added by hand

Chain columns (`block_chain`, `chain_id`, `from_chain`, `to_chain`) are Postgres enum types. TypeORM's generated migration adds Base by **renaming every type, creating a new one and retyping the column** (`ALTER TABLE ... ALTER COLUMN ... TYPE ... USING ...`). In production that:
- rewrites `transaction_history` and the other tables under an `ACCESS EXCLUSIVE` lock, blocking reads and writes for the whole run, and rebuilds their indexes;
- **fails** with `cannot alter type of a column used by a view or rule` (detail: `materialized view mv_weekly_tx_stats depends on column "block_chain"`), because `mv_weekly_tx_stats` and `mv_monthly_tx_stats` read `transaction_history.block_chain` and `supported_tokens.block_chain`.

`ALTER TYPE ... ADD VALUE IF NOT EXISTS` instead adds the value in place: no rewrite, no long lock, no conflict with the views, and safe for the code that is currently running. TypeORM compares enum values regardless of order, so a later `migration:generate` does not see a difference.

### 5.1 `sahal_db`

**Pre-check (read only).** Only `unique_supported_tokens_address_blockchain` should be listed. If any other unique constraint appears, stop and contact the Backend team.

```sql
SELECT conname, pg_get_constraintdef(oid) FROM pg_constraint
WHERE conrelid = 'supported_tokens'::regclass AND contype = 'u';
```

**Step 0: Base enum values.** Safe to run online. It finds every chain enum type by its existing Arbitrum and Optimism values, so no type is missed:

```sql
DO $$
DECLARE t record;
BEGIN
  -- BLOCKCHAINS enums (block_chain, from_chain, to_chain): add BASE = '8453'
  FOR t IN SELECT DISTINCT n.nspname, ty.typname FROM pg_type ty
           JOIN pg_enum e ON e.enumtypid = ty.oid JOIN pg_namespace n ON n.oid = ty.typnamespace
           WHERE e.enumlabel IN ('10042221', '10000070') LOOP
    EXECUTE format('ALTER TYPE %I.%I ADD VALUE IF NOT EXISTS %L', t.nspname, t.typname, '8453');
    RAISE NOTICE 'BLOCKCHAINS: %.%', t.nspname, t.typname;
  END LOOP;
  -- CHAIN_IDS enums (chain_id): add BASE_MAINNET = '8453' and BASE_TESTNET = '84532'
  FOR t IN SELECT DISTINCT n.nspname, ty.typname FROM pg_type ty
           JOIN pg_enum e ON e.enumtypid = ty.oid JOIN pg_namespace n ON n.oid = ty.typnamespace
           WHERE e.enumlabel IN ('42161', '421614', '11155420') LOOP
    EXECUTE format('ALTER TYPE %I.%I ADD VALUE IF NOT EXISTS %L', t.nspname, t.typname, '8453');
    EXECUTE format('ALTER TYPE %I.%I ADD VALUE IF NOT EXISTS %L', t.nspname, t.typname, '84532');
    RAISE NOTICE 'CHAIN_IDS: %.%', t.nspname, t.typname;
  END LOOP;
END $$;
```

Expected notices include `supported_addresses_block_chain_enum`, `supported_tokens_block_chain_enum`, `transaction_history_block_chain_enum`, `change_now_crypto_asset_block_chain_enum`, `nft_metadata_block_chain_enum`, `sahal_pool_block_chain_enum`, `sahal_pool_history_block_chain_enum`, `swap_revenue_from_chain_enum`, `swap_revenue_to_chain_enum`, `store_order_block_chain_enum`, `payment_block_chain_enum`, `refund_contract_block_chain_enum`, `transact_history_block_chain_enum`, `feegrant_transactions_block_chain_enum` (BLOCKCHAINS) and `supported_tokens_chain_id_enum`, `transaction_history_chain_id_enum`, `supported_chains_chain_id_enum`, `sahal_pool_chain_id_enum`, `sahal_pool_history_chain_id_enum`, `feegrant_transactions_chain_id_enum` (CHAIN_IDS). The `fiat_*` types do not exist yet; Step 3 creates them with Base already included.

**Step 1: `transaction_history.supported_token_id` and removal of the duplicate index.** This is safe to run online (the foreign key is `NOT VALID` and the index uses `CONCURRENTLY`).

```bash
mkdir -p src/migration && cp src/utils/migrations/tx-history-*-migration.ts src/migration/
NODE_ENV=production npx typeorm-ts-node-commonjs migration:run -d ./ormconfig.ts -t each && npm run migration:exit
```

**Step 2: new enum values.** Run by hand, outside a transaction.

```sql
ALTER TYPE "transaction_history_type_enum"      ADD VALUE IF NOT EXISTS 'MINT';
ALTER TYPE "transaction_history_type_enum"      ADD VALUE IF NOT EXISTS 'BURN';
ALTER TYPE "transaction_history_tx_source_enum" ADD VALUE IF NOT EXISTS 'PROVIDER_EVENT';
```

**Step 3: Sahal Money tables.**

```bash
NODE_ENV=production npm run migration:generate   # review the generated file before running it
NODE_ENV=production npm run migration:run
```

When you review the generated file:
- Keep the 32 new tables (`fiat_*`, `account_scheme`, `bank_beneficiary`, `kyc_verification_session`, `user_provider_profile`) and the 9 new nullable `user_kyc` columns.
- Remove anything on `transaction_history`, because Steps 1–2 already did it.
- **Remove every `ALTER TYPE ... RENAME TO ..._old` / `CREATE TYPE ...` / `ALTER COLUMN ... TYPE ...` / `DROP TYPE ..._old` block for an existing chain enum**, and the `DROP INDEX` / `DROP CONSTRAINT` / `CREATE INDEX` / `ADD CONSTRAINT` lines TypeORM adds around them. Step 0 already added Base. If Step 0 was run, TypeORM should not generate them at all; if it does, Step 0 did not cover that type, so stop and check it. Running them fails on `mv_weekly_tx_stats` (5.0).
- Remove anything unrelated to this release.

**Step 4: GIN index on `bank_beneficiary.provider_refs`.** TypeORM cannot generate this index (it is declared with `synchronize: false` on the entity), so Step 3 does not create it. AUDD `BANK_ACCOUNT_UPDATE` webhooks look beneficiaries up through it. Run after Step 3, outside a transaction:

```sql
CREATE INDEX CONCURRENTLY IF NOT EXISTS "idx_bank_beneficiary_provider_refs_gin"
  ON "bank_beneficiary" USING GIN ("provider_refs" jsonb_path_ops);
```

**Checks:**

```sql
-- expect 0 rows: every chain enum type has Base
SELECT ty.typname FROM pg_type ty
WHERE EXISTS (SELECT 1 FROM pg_enum e WHERE e.enumtypid = ty.oid AND e.enumlabel IN ('10042221','42161'))
  AND NOT EXISTS (SELECT 1 FROM pg_enum e WHERE e.enumtypid = ty.oid AND e.enumlabel = '8453');
-- expect 32
SELECT count(*) FROM information_schema.tables
WHERE table_name LIKE 'fiat\_%'
   OR table_name IN ('account_scheme','bank_beneficiary','kyc_verification_session','user_provider_profile');
-- expect 1 row
SELECT column_name FROM information_schema.columns
WHERE table_name = 'transaction_history' AND column_name = 'supported_token_id';
-- expect 9 rows (new user_kyc columns)
SELECT column_name FROM information_schema.columns
WHERE table_name = 'user_kyc' AND column_name IN ('middle_name','verified_legal_name','dob','nationality',
  'address','phone_number','document_type','document_ref','tier');
-- expect 1 row
SELECT indexname FROM pg_indexes WHERE indexname = 'idx_bank_beneficiary_provider_refs_gin';
-- expect 0 rows (no invalid indexes)
SELECT indexrelid::regclass FROM pg_index WHERE NOT indisvalid;
-- expect MINT, BURN and PROVIDER_EVENT
SELECT enumlabel FROM pg_enum WHERE enumlabel IN ('MINT','BURN','PROVIDER_EVENT');
-- expect 2 rows: the tx-stats materialized views are still there
SELECT matviewname, ispopulated FROM pg_matviews WHERE matviewname IN ('mv_weekly_tx_stats','mv_monthly_tx_stats');
```

### 5.2 `coins_manager_db`

**Step 0 (before any deploy): Base enum values.** From the `crypto_coins_manager` repository on the release code. The migration finds every chain enum type by its Arbitrum and Optimism values (expected: `commodity_chains_block_chain`, `portfolio_account_block_chain`, `portfolio_transaction_block_chain`, `screening_request_block_chain`, `token_block_chain` and `token_chain_id`), is idempotent and safe to run online. It prints the types it changed.

```bash
mkdir -p src/migration && cp src/utils/migrations/add-base-chain-enum-values-migration.ts src/migration/
NODE_ENV=production npm run migration:run
```

Check (expect 0 rows):

```sql
SELECT ty.typname FROM pg_type ty
WHERE EXISTS (SELECT 1 FROM pg_enum e WHERE e.enumtypid = ty.oid AND e.enumlabel IN ('10042221','42161'))
  AND NOT EXISTS (SELECT 1 FROM pg_enum e WHERE e.enumtypid = ty.oid AND e.enumlabel = '8453');
```

**Step 1 (before any deploy): allow several addresses per chain.** This is safe for the code that is currently running.

```sql
SELECT conname, pg_get_constraintdef(oid) FROM pg_constraint
WHERE conrelid = 'token'::regclass AND contype = 'u';
-- drop the constraint on (block_chain, token_metadata_id); keep the one on (address, block_chain)
ALTER TABLE "token" DROP CONSTRAINT "<name from the query above>";
```

**Step 2 runs after the Coin Manager deploy (runbook step 4). Steps 3–4 run after the Backend deploy (runbook step 6)**: the merge calls an endpoint that only the new Backend has.

**Step 2:** run the GraphQL mutation `SyncTokenChainIds`. It fills `token.chain_id`.

**Step 3:** run the GraphQL mutation `MergeDuplicateShariahTokens` twice, first with `matchBy: CMC_ID` and then with `matchBy: COIN_GECKO_ID`. Pass the `reviewStatuses` to include. For each one:
1. Run with `dryRun: true` and review the result.
2. Run again with `dryRun: false` and request the `sahalBeSynced` field of each group. **Save the result**: every group's `survivorId` and `removedIds` are needed for the check in [8.2](#82-existing-features-still-working). The removed rows are deleted; only the RDS snapshot can bring them back.
3. Check `sahalBeSynced` on every group with `status: merged`. `true` means the Backend has already moved its `supported_tokens` rows of the `removedIds` to the `survivorId` (Backend prices are looked up by that id, so a row left on a removed id shows no USD price). For a group with `false` (the Coin Manager logs `Sahal BE not updated after merging shariah tokens`), send the same update yourself from a host that can reach the Backend; it is safe to repeat:

   ```bash
   curl -sS -X POST https://api-sahal.mrhb.network/supported/tokens/shariah/merged \
     -H "authorization: $(aws ssm get-parameter --region eu-west-2 --name APP_AUTH_PROD --with-decryption --query Parameter.Value --output text)" \
     -H 'content-type: application/json' \
     -d '{"survivorId": <survivorId>, "removedIds": [<removedIds>]}'
   # expect "status":200 and "remapped": <number of rows moved>
   ```
4. Run `SyncTokensWithShariahTokens(shariahTokenIds: [<survivor ids from the result>])` to re-create the token rows for the surviving tokens.

**Step 4: unique indexes.** Run only after Step 3 has removed the duplicates; otherwise index creation fails.

- `uq_shariah_tokens_cmc_id` / `uq_shariah_tokens_coin_gecko_id`: one Shariah token per CoinMarketCap id and per CoinGecko id.
- `uq_token_evm_address_block_chain_ci`: the same contract address cannot be stored twice on one chain. Different addresses on the same chain are still allowed (a token may have several). The existing `(address, block_chain)` constraint already blocks an exact repeat; this index also blocks the same EVM address in a different letter case (`0xABC…` and `0xabc…` are one contract on EVM chains). Non-EVM addresses (Solana, TON, Bitcoin, Cosmos) are case-sensitive, so they are left to the existing constraint. The `IN` list is every EVM chain (`EVM_BLOCKCHAINS_ENUM`); when a new EVM chain is added later, re-create the index with that chain in the list.

Pre-check (read only). All three queries must return no rows. If one of the first two does, repeat Step 3 for that `matchBy`. If the third does, stop and pass the rows to the Coin Manager team; do not delete or edit them by hand.

```sql
SELECT cmc_id, count(*) FROM "shariah-tokens"
WHERE cmc_id IS NOT NULL GROUP BY cmc_id HAVING count(*) > 1;
SELECT coin_gecko_id, count(*) FROM "shariah-tokens"
WHERE coin_gecko_id IS NOT NULL AND coin_gecko_id <> '' GROUP BY coin_gecko_id HAVING count(*) > 1;
-- the same EVM contract stored twice on one chain, in different letter case
SELECT lower(address), block_chain, count(*), array_agg(id) FROM token
WHERE block_chain IN ('60','20000714','966','10009000','10000025','10000250','10042221','10000070','8453')
GROUP BY lower(address), block_chain HAVING count(*) > 1;
```

Create the indexes, outside a transaction:

```sql
CREATE UNIQUE INDEX CONCURRENTLY IF NOT EXISTS uq_shariah_tokens_cmc_id
  ON "shariah-tokens" (cmc_id) WHERE cmc_id IS NOT NULL;
CREATE UNIQUE INDEX CONCURRENTLY IF NOT EXISTS uq_shariah_tokens_coin_gecko_id
  ON "shariah-tokens" (coin_gecko_id) WHERE coin_gecko_id IS NOT NULL AND coin_gecko_id <> '';
CREATE UNIQUE INDEX CONCURRENTLY IF NOT EXISTS uq_token_evm_address_block_chain_ci
  ON token (lower(address), block_chain)
  WHERE block_chain IN ('60','20000714','966','10009000','10000025','10000250','10042221','10000070','8453');
```

The third index is an expression index, which TypeORM cannot generate. The `Token` entity declares it with `synchronize: false`, so a later `migration:generate` neither creates nor drops it.

**Checks:**

```sql
-- expect 3 rows
SELECT indexname FROM pg_indexes
WHERE indexname IN ('uq_shariah_tokens_cmc_id','uq_shariah_tokens_coin_gecko_id','uq_token_evm_address_block_chain_ci');
-- expect 0 rows (no invalid indexes)
SELECT indexrelid::regclass FROM pg_index WHERE NOT indisvalid;
```

---

## 6. Configure Sahal Money

Use the Backend admin API. Every request needs:
- an admin token with `FIAT-ADMIN` (for `/admin/fiat/config/*`) or `FIAT-OPS` (for `/admin/fiat/ops/*`);
- a `reason` of 3–500 characters;
- amounts in cents.

Template values are in `sahal_wallet_be/seeds/fiat/fiat.data.json`.

| Step | Request | Key values |
|---|---|---|
| 1 | `POST /admin/fiat/config/currencies` | `AUD`, `minorUnits: 2`, `limitTimezone: Australia/Sydney` |
| 2 | `POST /admin/fiat/config/account/schemes` | `AU_BSB`, linked to Australia |
| 3 | `POST /admin/fiat/config/providers` | `AUDD_DIGITAL`, `status: ACTIVE`, `kycMode: HYBRID`, `config.environment: production`, `withdrawalReviewThreshold` |
| 4 | `POST /admin/fiat/config/provider/licences` | Australia, `ADI`, `APRA`, the real licence number, `isPrimary: true` |
| 5 | `POST /admin/fiat/config/provider/capabilities` (5 requests) | `ACCOUNT_ISSUANCE`; `DEPOSIT`; `WITHDRAW` (on `AU_BSB`); `MINT` (`minAmount: "100"`); `BURN` |
| 6 | `POST /admin/fiat/config/token/mappings` | the AUDD `supportedTokenId`, **`providerNetwork: ETHEREUM_MAINNET`** |
| 7 | `POST /admin/fiat/config/limit/policies` | daily limits per KYC tier, as approved by compliance |
| 8 | `POST /admin/fiat/config/holding/policies` | `holdingWindowSeconds: 43200`, **`enforcementMode: OFF`** |
| 9 | `POST /admin/fiat/ops/providers/sync` | Loads the AUDD asset ID and tiers. Success also proves that mTLS and the egress allow-list work. |
| 10 | `PUT /admin/fiat/config/providers` | Set `config.tiers.tierMap` to the prod tier IDs returned by step 9. Approved users cannot open accounts until this is set. |
| 11 | Smoke test ([8.1](#81-sahal-money-smoke-test)) | |
| 12 | `PUT /admin/fiat/config/holding/policies` | Ramp `enforcementMode` from `OFF` to `SHADOW`, then `NOTIFY_ONLY`, then `ENFORCE` |

**The Consumer only reads the `AUDD_DIGITAL` provider and `AUD` currency; it never creates them.** Steps 1 and 3 must therefore be done before AUDD events can be processed. If the Consumer is already running without them, it:
- logs `AUDD.Digital reference data not provisioned: ... does not exist` once a minute;
- leaves every AUDD event in the SQS queue;
- loads the rows automatically as soon as they are created or edited through this API.

Manual reload if ever needed, from inside the VPC: `GET http://streams-consumer.mrhb-prod.internal:4000/cache/fiat/audd-provider` (the Backend's `MORALIS_STREAMS_BASE_URL`). A `200` response returns the provider and currency IDs. A `409` response means a row is still missing.

## 6A. Enable the Base chain

Base code is live after steps 3–8, but users see Base only once it has a `supported_chains` row and tokens. Do this after the Consumer deploy, so incoming Base transfers are recorded from the moment wallets show Base.

1. **Moralis stream (before the row is enabled).** In the Moralis dashboard, add chain **Base (`0x2105`)** to the prod stream the Consumer receives. Addresses already on the stream are watched on Base automatically.
2. **`supported_chains` row.** There is no API to create a chain, so insert it in `sahal_db`, **disabled**. It copies the Optimism row (another EVM L2 with ETH as native token) and overrides the Base fields:

   ```sql
   INSERT INTO supported_chains
     (name, chain_value_for_mob, native_token_name, native_token_symbol, native_token_address, is_evm_chain,
      is_cosmos_chain, is_staking_enabled, icon, chain_id, is_enabled, is_enabled_for_sbt, providers,
      staking_providers, gas_price, moralis_support, is_enabled_for_mrhb_store, display_sequence, explorer_url)
   SELECT 'Base', 8453, native_token_name, 'ETH', '0x000000000000dead', true,
      false, false, 'https://raw.githubusercontent.com/trustwallet/assets/master/blockchains/base/info/logo.png',
      '8453', false, false, '<prod-encrypted providers JSON for the Base mainnet RPC>'::json,
      NULL, NULL, moralis_support, false, NULL, 'https://basescan.org'
   FROM supported_chains WHERE chain_value_for_mob = 10000070
     AND NOT EXISTS (SELECT 1 FROM supported_chains WHERE chain_value_for_mob = 8453);
   ```

   - `providers` is sent to the mobile app. Build it like the other prod chains' values: the Chainstack Base **mainnet** RPC, encrypted with the prod key (checklist item 10). Do **not** copy the staging value: it is the Base Sepolia RPC.
   - `chain_id` must be `8453` (mainnet). The staging seed uses `84532` (Base Sepolia).
   - `gas_price` is filled by the Backend gas-price cron within a few minutes.
3. **Native ETH on Base.** After the nightly or manual token sync (runbook step 6), check that it exists:

   ```sql
   SELECT id, symbol, address, chain_id, is_enabled, shariah_token_id FROM supported_tokens
   WHERE block_chain = '8453' AND is_native_token;
   ```

   If no row is returned, insert it by copying the native ETH on Optimism:

   ```sql
   INSERT INTO supported_tokens (name, symbol, unit, block_chain, erc_type, decimals, logo_uri, address,
     is_native_token, is_enabled, is_commodity_token, is_stable_token, is_default_enabled, is_moonpay_enabled,
     shariah_token_id, chain_id, token_type)
   SELECT name, symbol, unit, '8453', erc_type, decimals, logo_uri, '0x000000000000dead',
     true, true, is_commodity_token, is_stable_token, is_default_enabled, false,
     shariah_token_id, '8453', token_type
   FROM supported_tokens WHERE block_chain = '10000070' AND is_native_token LIMIT 1;
   ```

   Check the column names against `\d supported_tokens` before running it; columns not listed take their defaults.
4. **Enable the chain:** `PUT /supported/chains/` (admin token) with `{"blockChain": 8453, "IsEnabled": true}`. The Backend caches supported chains in each task's memory and refreshes only the task that handled the request, so **restart the Backend tasks** afterwards (`aws ecs update-service ... --force-new-deployment`) to make every task see Base.
5. Run the checks in [8.3](#83-base-chain).

---

## 7. Transaction history backfill

Use an admin token with the normal Sahal admin role. Run job 1 until it reports `COMPLETED`, then start job 2.

```http
### 1. Link existing rows to their tokens (also converts old Cosmos millisecond timestamps to seconds)
POST /admin/transaction/history/supported-tokens/sync
GET  /admin/transaction/history/supported-tokens/sync      # poll until COMPLETED

### 2. Fill missing prices (daily CoinGecko prices, last 365 days)
POST /admin/transaction/history/token-prices/sync
GET  /admin/transaction/history/token-prices/sync          # poll until COMPLETED
```

- To stop a job: `POST .../sync/stop`. Starting it again resumes where it stopped.
- Both jobs only fill empty values, are throttled, and run on one Backend task at a time.
- The prices job uses the CoinGecko Demo quota (one call per token). The Consumer's price recovery job uses the same quota every 8 hours.

---

## 8. Post-deployment verification

### 8.1 Sahal Money smoke test

- [ ] Coin Manager `GET /fiat/price?currency=AUD` returns `isStale: false`.
- [ ] The provider sync (Section 6, step 9) succeeds.
- [ ] The Consumer log shows `AUDD.Digital reference data primed`, and the AUDD queue is polled without errors.
- [ ] A test user completes KYC and an account opens (BSB and account number shown).
- [ ] A deposit from the registered payee is credited.
- [ ] Minting 1 AUDD arrives in the wallet. A burn completes the withdrawal.
- [ ] A withdrawal at or above the review threshold appears in `GET /admin/fiat/ops/withdrawals`.

### 8.2 Existing features still working

Run these right after each deploy.

```sql
-- sahal_db: new history rows in the last hour are linked to a token and priced
SELECT count(*) AS total,
       count(*) FILTER (WHERE supported_token_id IS NULL) AS not_linked,
       count(*) FILTER (WHERE token_price IS NULL)        AS not_priced
FROM transaction_history WHERE created_at > now() - interval '1 hour';

-- sahal_db: supported tokens created after the Backend deploy must have a chain_id (expect 0 rows)
SELECT id, address, block_chain, shariah_token_id FROM supported_tokens
WHERE chain_id IS NULL AND created_at > '<backend deploy time>';

-- sahal_db, after runbook step 6: no supported token still points to a Shariah token removed by the merge (expect 0 rows)
-- <removed ids> = every removedIds value from the MergeDuplicateShariahTokens results (Section 5.2 Step 3)
SELECT id, symbol, address, block_chain, shariah_token_id FROM supported_tokens
WHERE shariah_token_id IN (<removed ids>);
```

If that last query returns rows, the merge could not update the Backend for their group (`sahalBeSynced: false`). Send the update for that group with the command in [5.2](#52-coins_manager_db) Step 3, then run the query again. Do not edit the rows by hand.

- [ ] An incoming ERC-20 transfer and an incoming native transfer to a test wallet appear in history, each with exactly one push notification.
- [ ] `GET /user/token`, a swap quote, adding a custom token, and approving/toggling a Shariah token in the admin panel all work. Toggling a token's Sahal status now reaches the Backend at once (before this release it waited for the midnight sync).
- [ ] Wallet sign-in with a signed message works. Re-using the same signed message is rejected.
- [ ] With 2 or more Backend tasks: sign in, then log out, several times; every request succeeds whichever task serves it (proves the shared Redis).
- [ ] The weekly/monthly transaction stats in the admin panel load (the materialized views are intact).
- [ ] ElastiCache: `PING` returns `PONG`, a `--scan` shows only `be:`, `ccm:`, `consumer:` and `shared:` keys, `Evictions` is 0 and memory use is well below 75 % ([2.5](#25-shared-redis-elasticache)).

### 8.3 Base chain

- [ ] `GET /supported/chains/wallet?chainsVersion=2` lists Base with `chainId` `8453`, and `GET /supported/chains/wallet` (no `chainsVersion`, what store builds send) does **not** list Base. See `BASE-CHAIN-VERSIONING-FE-GUIDE.md`.
- [ ] A test wallet registered after Base was enabled shows its Base ETH balance and a Base ERC-20 balance (USDC on Base: `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`) on a Base-aware app build (it sends `chainsVersion=2`).
- [ ] An incoming Base transfer to that wallet appears in history (Base-aware build) with exactly one push notification. This proves the Moralis stream includes `0x2105`.
- [ ] Sending ETH on Base works, and the gas estimate is shown (`supported_chains.gas_price` for Base is filled).
- [ ] A swap quote involving Base returns a route.

### 8.4 Log lines to watch (first 24 hours)

All services now log JSON (`LOG_FORMAT=json`). Search on the `message` field.

| Service | Log pattern | Meaning and action |
|---|---|---|
| All | `Redis client connected successfully` | Expected once per task start. Its absence after a deploy means the task cannot reach ElastiCache. |
| All | `REDIS_URL is not set` | `REDIS_URL_PROD` missing from the task definition or SSM. The Backend refuses to start; the others run without cache. Fix SSM (Section 2) and redeploy. |
| All | `Redis error:` | ElastiCache unreachable or refusing the AUTH token. Check the security group, the `rediss://` scheme and the token in `REDIS_URL_PROD`. |
| Backend | `REDIS_REQUIRED=true: not starting` | Same as above; the new Backend tasks exit and ECS keeps the old ones. |
| Consumer | `AUDD.Digital reference data not provisioned` | AUDD provider or AUD currency not created yet. Do Section 6 steps 1 and 3. |
| Consumer | `transaction history not saved (database failure)` | Database unavailable or a migration is missing. SQS messages are kept and retried. Check Section 5. An `invalid input value for enum` error mentioning `8453` means Step 0 of Section 5 was skipped. |
| Consumer | `token price recovery done:` | Summary every 8 hours. Watch `rateLimited` and `coinManagerUnavailable`. |
| Consumer | `ACTION REQUIRED` | A deposit is held in suspense or expired uncredited. Ops action needed. |
| Consumer | `PAYOUT_REVERSAL_REFUSED` | A withdrawal FAILED/REFUNDED webhook arrived, but AUDD reports the payout as paid, so nothing was credited back. Treat it as a possibly forged webhook: check the relay's logs and the webhook token (2.4). The Backend sweeper settles the withdrawal from AUDD's own status. |
| Consumer | `PAYOUT_REVERSAL_UNCONFIRMED` | AUDD did not confirm a withdrawal failure within about 5 minutes, so nothing was credited back yet. The Backend sweeper reverses it once AUDD reports it failed. To resolve it straight away, run `POST /admin/fiat/ops/sweep` (FIAT-OPS), which asks AUDD now. |
| Consumer | `MINT_REVERSAL_REFUSED` | A MINT failure webhook arrived, but AUDD reports the mint as completed, so the AUD was not returned. Treat it as a possibly forged webhook, as above. The Backend sweeper completes the mint from AUDD's own status. |
| Consumer | `MINT_REVERSAL_UNCONFIRMED` | AUDD did not confirm a mint failure within about 5 minutes, so the AUD was not returned yet. The Backend sweeper reverses it once AUDD reports it failed; `POST /admin/fiat/ops/sweep` (FIAT-OPS) does it now. |
| Consumer | `UNRECOGNISED_AUDD_STATUS` | AUDD sent a webhook status this release has no meaning for. Nothing was applied; the event is in the failed-events inbox (`GET /admin/fiat/ops/events`, FIAT-OPS) with the raw status. Pass it to the Backend team. |
| Backend | `UNRECOGNISED_PROVIDER_STATUS` | The sweeper or reconciliation got a status from AUDD that this release has no meaning for. Nothing was moved and the operation is asked about again on the next pass. Pass the logged status to the Backend team. |
| Backend | `Scheduled .* failed` | A fiat background job failed. |
| Backend | `SES send failed` | An email was not delivered. |
| Backend | `Address replacement skipped` | An admin address replacement was not applied. |
| Backend | `Supported tokens sync skipped: it is already running on another task` | Expected at 00:00 UTC on every Backend task but one. |
| Backend | `Supported tokens sync skipped: Redis is unavailable` / `Supported tokens sync lock lost` | The nightly token sync did not run, or stopped early. Fix Redis, then run `POST /supported/tokens/sync` by hand. |
| Coin Manager | `Sahal BE not updated after merging shariah tokens` | A merge group's Backend update failed. Send it by hand ([5.2](#52-coins_manager_db) Step 3). |
| Coin Manager | `CoinGecko history: monthly limit` / `request refused` | Historical-price quota or throttling. Check usage on the CoinGecko dashboard. |

---

## 9. Emergency controls and rollback

| Situation | Action |
|---|---|
| Stop all new Sahal Money activity | `PUT /admin/fiat/config/providers` with `status: PAUSED`. Operations already in flight still complete. |
| Stop one operation (for example mint) | `PUT /admin/fiat/config/provider/capabilities` with `isEnabled: false` |
| Stop automatic conversions and burn payouts | `PUT /admin/fiat/config/holding/policies` with `enforcementMode: OFF` |
| Stop all fiat background jobs | Deploy a new Backend task-definition revision with `FIAT_CRONS_ENABLED=false`. It takes effect on the next tick. |
| Backfill or price recovery is loading the database | `POST .../sync/stop`; for the Consumer, set `TOKEN_PRICE_RECOVERY_DISABLED=true` |
| Nightly token sync misbehaving | Redeploy the previous Backend task-definition revision. The job has no on/off switch (one task runs it at a time; see 8.4). |
| Hide Base from users | `PUT /supported/chains/` with `{"blockChain": 8453, "IsEnabled": false}`, then restart the Backend tasks (supported chains are cached per task). Leave the enum values and rows in place. |
| Log volume or cost too high | Register a new task-definition revision with a lower `LOG_LEVEL` (for example `log,warn,error,fatal`) and `LOG_HTTP_CLIENT_SUCCESS=false`, and deploy it. No code change needed. |
| ElastiCache unavailable | The Backend keeps running on its existing connection and retries; new Backend tasks will not start until Redis is back. The Coin Manager and Consumer fall back to the database and APIs. **Do not** roll back only to get Redis back; fix ElastiCache. Never `FLUSHALL`. |
| Roll back a service | Redeploy its previous task-definition revision. The previous revisions use the previous images, which still start their own in-container Redis, so a rollback does not depend on ElastiCache. The database steps only add tables, columns, indexes and enum values, so older code keeps working. **Exception:** the Shariah-token merge (5.2 Step 3) deletes rows; a code rollback does not bring them back, only the `coins_manager_db` snapshot does.<br>**Pause the provider first** if real money has moved.<br>Do **not** re-create the old `token (block_chain, token_metadata_id)` constraint once a token has two addresses on one chain.<br>Enum values (including Base) cannot be removed from Postgres; they are harmless to old code.<br>Roll back the Backend and Consumer together if possible: a mix of old and new tasks does not share auth messages, quotes or caches. |
