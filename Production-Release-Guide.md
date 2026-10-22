# Production Release Guide: Sahal Money (AUDD) and Transaction History Pricing

| | |
|---|---|
| **Release** | Merge `staging` into `main` in three repositories. A merge to `main` deploys to production automatically through GitHub Actions. |
| **PRs** | Coin Manager [#791](https://github.com/Marhaba-DeFi/crypto_coins_manager/pull/791) · Backend [#2913](https://github.com/Marhaba-DeFi/sahal_wallet_be/pull/2913) · Consumer [#565](https://github.com/Marhaba-DeFi/sahal-transactions-consumer/pull/565) |
| **AWS** | Account `293923300115` · region `eu-west-2` · ECS cluster `mrhb-prod-ecs` |

| Name in this guide | Repository | Task definitions deployed from `main` | ECS service |
|---|---|---|---|
| **Coin Manager** | `crypto_coins_manager` | `task_definitions/prod/task_definition.json` (cron app)<br>`task_definitions/prod/task_definition_api.json` (API)<br>`task_definitions/prod/task_definition_tijarx_streams.json` (TijarX streams consumer, definition unchanged, redeployed with the new shared library) | `coins-manager-svc`<br>`coins-manager-api-svc`<br>`tijarx-streams-consumer-svc` |
| **Backend** | `sahal_wallet_be` | `task_definitions/prod/task_definition.json` | `sahal-wallet-be-v2-svc` |
| **Consumer** | `sahal-transactions-consumer` | `task_definition_moralis_streams.json` (`moralis-streams` only) | `moralis-streams-consumer-svc` |

**Contents**
1. [Pre-deployment checklist](#1-pre-deployment-checklist)
2. [AWS SSM parameters](#2-aws-ssm-parameters)
3. [Task definition values (reference)](#3-task-definition-values-reference)
4. [Deployment runbook (in order)](#4-deployment-runbook-in-order)
5. [Database steps](#5-database-steps)
6. [Configure Sahal Money](#6-configure-sahal-money)
7. [Transaction history backfill](#7-transaction-history-backfill)
8. [Post-deployment verification](#8-post-deployment-verification)
9. [Emergency controls and rollback](#9-emergency-controls-and-rollback)

---

## 1. Pre-deployment checklist

Every item must be done before the first merge.

| # | Item | Owner | Done |
|---|---|---|---|
| 1 | All **13 new SSM parameters** exist ([Section 2.1](#21-new-parameters-create-before-merging-13)) and the check command in 2.3 returns `[]`. A missing parameter stops the ECS task from starting. | DevOps | ☐ |
| 2 | `APP_AUTH_PROD` holds **exactly** the value of `app_auth` (command in 2.1). | DevOps | ☐ |
| 3 | The execution role `ecsTaskExecutionRole` can read the new parameters: `ssm:GetParameters` on `arn:aws:ssm:eu-west-2:293923300115:parameter/*`, plus `kms:Decrypt` if they use a customer-managed KMS key. | DevOps | ☐ |
| 4 | **audd.digital production access is ready:** API keys issued, the mTLS client certificate is registered with AUDD, and the Backend's static egress IP is on AUDD's allow-list. | DevOps / Business | ☐ |
| 5 | **AUDD webhook path is live:** the webhook relay is deployed and the FIFO queue `audd-digital-event-listener-prod-audd-digital-events-queue.fifo` exists. The prod webhook URL is registered with AUDD. Only the relay may send to the queue (queue policy). The Consumer task role has `sqs:ReceiveMessage` and `sqs:DeleteMessage` on it. | DevOps | ☐ |
| 5a | **AUDD webhook token is brand new:** the relay checks a freshly generated prod token stored in SSM, and the same value is registered with AUDD ([Section 2.4](#24-audd-webhook-token-read-by-the-webhook-relay)). It is **not** any value that has ever been committed or used in another environment. | DevOps | ☐ |
| 6 | **Admin roles** `FIAT-ADMIN` (configuration) and `FIAT-OPS` (operations) exist in the admin service and are assigned to the people doing Section 6. The backfill in Section 7 uses the normal Sahal admin role. | Admin service | ☐ |
| 7 | **Backend task count:** `sahal-wallet-be-v2-svc` runs **1 task**, or the load balancer has sticky sessions enabled. Redis runs inside each Backend container, so signed auth messages and fiat quotes exist only on the task that issued them. | DevOps | ☐ |
| 8 | **Reference data:** the AUDD (Ethereum mainnet) row exists in `supported_tokens`, Australia exists in `country`, and an `aud` rate exists in the Coin Manager `fiat` table (filled by the hourly OpenExchange cron). | Data | ☐ |
| 9 | **RDS snapshots** of `sahal_db` and `coins_manager_db` taken just before step 2 of the runbook. | DevOps | ☐ |
| 10 | **Change freeze announced:** no Shariah-token edits in the admin panel from the Coin Manager deploy (runbook step 3) until the Backend deploy finishes (runbook step 5). | Product | ☐ |
| 11 | The database steps in [Section 5](#5-database-steps) have been rehearsed on pre-prod. | Backend | ☐ |
| 12 | **Backend task definition survives the merge:** the check in [Section 3.5](#35-backend-task-definition-merge-check) passes on the head branch of PR #2913. Without it, the Backend deploys with no `AUDD_*` / `FIAT_*` / `TX_HISTORY_*` entries and `APP_AUTH` still on `app_auth`. | Backend | ☐ |
| 13 | **Manual migration setup is ready:** a machine that can reach the production RDS instance, the `sahal_wallet_be` release code (head of PR #2913) checked out with `npm ci` done, and `config/production.env` filled with the production `DB_*` values ([Section 5](#5-database-steps)). A `psql` session to `sahal_db` and `coins_manager_db` is open for the SQL steps. | Backend / DevOps | ☐ |

---

## 2. AWS SSM parameters

All parameters are **SecureString** in `eu-west-2`.

Create a parameter:

```bash
aws ssm put-parameter --region eu-west-2 --type SecureString \
  --name <NAME> --value '<value>'
```

### 2.1 NEW parameters: create before merging (13)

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
  FIAT_BLIND_INDEX_KEY_PROD COIN_GECKO_HISTORY_API_KEY_PROD \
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

---

## 3. Task definition values (reference)

Every value below is set in the prod task definitions on the `staging` branches. For the Coin Manager and the Consumer, the merge into `main` keeps them as they are. For the Backend, `main` contains a commit that removes these entries from `task_definitions/prod/task_definition.json`, so a plain merge of `staging` into `main` removes them too: run the check in [Section 3.5](#35-backend-task-definition-merge-check) before merging. Use this section to recognise the new entries and to check values after the deploy (ECS console → task definition → latest revision).

### 3.1 Values shared between services

| Variable | Backend | Consumer | Coin Manager | Prod value |
|---|---|---|---|---|
| `FIAT_BLIND_INDEX_KEY` | ✓ | ✓ | | SSM `FIAT_BLIND_INDEX_KEY_PROD` |
| `APP_AUTH` | ✓ | | ✓ cron and API | SSM `APP_AUTH_PROD` |
| `SAHAL_API_KEY` | ✓ | ✓ | | SSM `SAHAL_API_KEY_PROD` |
| `SHARIAH_APIS_ACCESS_KEY` / `ACCESS_SECRET` | ✓ | ✓ | ✓ (`ACCESS_SECRET`) | SSM `coins_manager_access_secret_prod` |
| `FIAT_BENEFICIARY_COOLDOWN_HOURS` | ✓ | ✓ | | `0`. Confirm this with compliance. If unset, the default is 24. |
| `TOKEN_PRICE_MAX_TX_AGE_SECONDS` / `TOKEN_PRICE_MAX_PRICE_AGE_SECONDS` | ✓ | ✓ | | `300` / `300` |
| `HISTORICAL_PRICES_API_TIMEOUT_MS` | ✓ | ✓ | | `120000` |

### 3.2 Backend (new entries)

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
| SSM: `AUDD_*`, `FIAT_IDENTIFIERS_ENCRYPTION_KEY`, `FIAT_BLIND_INDEX_KEY`, `APP_AUTH` | Section 2 |

The remaining `FIAT_*` entries (sweeper, quote TTLs, wallet, sync) are set as they appear in the task definition.

These optional variables are not in the task definition and use their code defaults: `AUDD_IP_FAMILY` (unset; set it to `4` only if AUDD calls time out because the IPv6 route drops packets), `EVM_DELEGATION_RULES` (unset = EIP-7702 on every EVM chain), `ADDRESS_TYPE_CHECK_TIMEOUT_MS` (`3000`), `TOKEN_PRICE_MAX_CONCURRENT_JOBS` (`5`).

### 3.3 Consumer `moralis-streams` (new entries)

| Variable | Prod value |
|---|---|
| `AUDD_DIGITAL_STREAMS_SQS_URL` | `https://sqs.eu-west-2.amazonaws.com/293923300115/audd-digital-event-listener-prod-audd-digital-events-queue.fifo` |
| `SAHAL_WALLET_BE_BASE_URL` | `https://api-sahal.mrhb.network` |
| `FIAT_BENEFICIARY_COOLDOWN_HOURS` | `0` (same as the Backend) |
| `TOKEN_PRICE_CACHE_TTL_SECONDS` | `60` |
| `TOKEN_PRICE_RECOVERY_DISABLED` / `TOKEN_PRICE_RECOVERY_EVERY_HOURS` / `TOKEN_PRICE_RECOVERY_MAX_PRICE_DISTANCE_MINUTES` | `false` / `8` / `60` |
| SSM: `FIAT_BLIND_INDEX_KEY`, `SAHAL_API_KEY` | Section 2 |

### 3.4 Coin Manager API (new entries)

| Variable | Prod value |
|---|---|
| `COIN_GECKO_HISTORY_API_KEY` (SSM) | Section 2 |
| `COIN_GECKO_HISTORY_BASE_URL` | `https://api.coingecko.com/api/v3/coins` |
| `COIN_GECKO_MAX_HISTORY_DAYS` | `365` |
| `COIN_GECKO_HISTORY_MONTHLY_CALL_LIMIT` | `9000` |
| `FIAT_PRICE_STALE_AFTER_MINUTES` | `180` |

The Coin Manager cron task definition only changes `APP_AUTH`, which now points to `APP_AUTH_PROD`. The API task definition no longer has `UPDATE_SAHAL_SUPPORTED_TOKENS_URL`; the new code does not read it.

### 3.5 Backend task definition merge check

Run this in `sahal_wallet_be` before merging PR #2913. Replace `staging` with the PR's head branch if it is a different branch.

```bash
git fetch origin main staging
T=$(git merge-tree --write-tree origin/main origin/staging | head -1)
git show "${T}:task_definitions/prod/task_definition.json" | grep -c -E '"(AUDD_|FIAT_|TX_HISTORY_|TOKEN_PRICE_)'
git show "${T}:task_definitions/prod/task_definition.json" | grep -A1 '"APP_AUTH"'
```

Expected: `36`, and `APP_AUTH` reads `parameter/APP_AUTH_PROD`.

If the result is `0` and `app_auth`, bring `main` into the head branch and keep the release task definitions:

```bash
git checkout staging && git pull origin staging
git merge origin/main
git checkout ORIG_HEAD -- task_definitions/prod/task_definition.json task_definitions/staging/task_definition.json
git commit -m "Keep release task definitions after merging main"
git push origin staging
```

Run the check again; it must return `36` and `APP_AUTH_PROD`. Then confirm in the PR's **Files changed** tab that `task_definitions/prod/task_definition.json` adds the `AUDD_*`, `FIAT_*` and `TX_HISTORY_*` entries.

After the Backend deploy, confirm the running revision:

```bash
TD=$(aws ecs describe-services --region eu-west-2 --cluster mrhb-prod-ecs --services sahal-wallet-be-v2-svc \
  --query 'services[0].taskDefinition' --output text)
aws ecs describe-task-definition --region eu-west-2 --task-definition "$TD" \
  --query "{auddEnv: length(taskDefinition.containerDefinitions[0].environment[?starts_with(name,'AUDD_')]), appAuth: taskDefinition.containerDefinitions[0].secrets[?name=='APP_AUTH'].valueFrom}"
```

Expected: `auddEnv` is `6` and `appAuth` ends with `APP_AUTH_PROD`.

---

## 4. Deployment runbook (in order)

Follow the steps in order. Do not start a step until the check in the right-hand column passes.

| Step | Action | Check before moving on |
|---|---|---|
| 1 | Complete the [pre-deployment checklist](#1-pre-deployment-checklist). Take the RDS snapshots. | All items ticked |
| 2 | **Database, before any deploy (run by hand):** `sahal_db` Steps 1–4 and `coins_manager_db` Step 1 ([Section 5](#5-database-steps)). | The check queries in Section 5 return the expected results |
| 3 | **Merge Coin Manager #791.** Wait until `coins-manager-svc`, `coins-manager-api-svc` and `tijarx-streams-consumer-svc` finish rolling out. | `GET <coin manager API>/fiat/price?currency=AUD` with header `Authorization: <coins_manager_access_secret_prod>` returns `isStale: false`. No errors in the API logs. |
| 4 | **Coin Manager data steps on the new code (run by hand):** `coins_manager_db` Steps 2–4 ([Section 5.2](#52-coins_manager_db)). | Merge results reviewed; both unique indexes created and valid |
| 5 | **Merge Backend #2913** (only after the check in [3.5](#35-backend-task-definition-merge-check) passes). Wait until `sahal-wallet-be-v2-svc` finishes rolling out. | The running task definition check in 3.5 passes; health endpoint OK; no startup errors in the logs; `GET /user/token` and `POST /user/assets` work for a test user. End the change freeze. |
| 6 | **Run the supported-token sync once by hand:** `POST /supported/tokens/sync` with body `{}` and an admin token. The same job runs every night at 00:00. | The `chain_id` query in [8.2](#82-existing-features-still-working) returns no rows |
| 7 | **Configure Sahal Money:** [Section 6](#6-configure-sahal-money), steps 1–10. | The provider sync (step 9) succeeds |
| 8 | **Merge Consumer #565.** Wait until `moralis-streams-consumer-svc` finishes rolling out. | Consumer log shows `AUDD.Digital reference data primed`; no repeating SQS errors; checks in [8.2](#82-existing-features-still-working) pass |
| 9 | **Start the backfill:** [Section 7](#7-transaction-history-backfill). | Both jobs reach `COMPLETED` |
| 10 | Run the smoke test with an internal Australian user ([8.1](#81-sahal-money-smoke-test)). Open to users, then ramp the holding rule (Section 6 step 12). | All smoke-test items pass |

Do steps 5 to 8 close together. AUDD deposits are credited only once the Consumer runs; until then AUDD events wait safely in the SQS queue.

Watch a rollout:

```bash
aws ecs describe-services --region eu-west-2 --cluster mrhb-prod-ecs \
  --services coins-manager-svc coins-manager-api-svc tijarx-streams-consumer-svc sahal-wallet-be-v2-svc moralis-streams-consumer-svc \
  --query 'services[].{svc:serviceName,running:runningCount,desired:desiredCount,rollout:deployments[0].rolloutState}'
```

---

## 5. Database steps

> **Migrations are run manually.** The GitHub Actions deploy only builds images and updates the ECS services. No service runs migrations on startup (`synchronize: false` everywhere, no `migrationsRun`). Every step in this section is run by hand by the release engineer, at the point the runbook in Section 4 names, and only after the RDS snapshots exist. If a step is skipped, the new code starts against a schema it does not match and requests fail.

Rehearse every step on pre-prod first.

How to run them:
- TypeORM steps: from the `sahal_wallet_be` repository on the release code (head of PR #2913), after `npm ci`, with the production `DB_*` values in `config/production.env` and `NODE_ENV=production`. Do not commit `config/production.env` or anything under `src/migration/`.
- SQL steps: in `psql` (or another client in autocommit mode) connected to the database named in the heading. `CREATE INDEX CONCURRENTLY`, `DROP INDEX CONCURRENTLY` and `ALTER TYPE ... ADD VALUE` must not run inside a transaction block.
- A `CONCURRENTLY` statement that fails leaves an invalid index. Find it with `SELECT indexrelid::regclass FROM pg_index WHERE NOT indisvalid;`, drop it with `DROP INDEX CONCURRENTLY <name>;`, fix the cause, and run the statement again.

### 5.1 `sahal_db`

**Pre-check (read only).** Only `unique_supported_tokens_address_blockchain` should be listed. If any other unique constraint appears, stop and contact the Backend team.

```sql
SELECT conname, pg_get_constraintdef(oid) FROM pg_constraint
WHERE conrelid = 'supported_tokens'::regclass AND contype = 'u';
```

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
- Remove anything unrelated to this release.

**Step 4: GIN index on `bank_beneficiary.provider_refs`.** TypeORM cannot generate this index (it is declared with `synchronize: false` on the entity), so Step 3 does not create it. AUDD `BANK_ACCOUNT_UPDATE` webhooks look beneficiaries up through it. Run after Step 3, outside a transaction:

```sql
CREATE INDEX CONCURRENTLY IF NOT EXISTS "idx_bank_beneficiary_provider_refs_gin"
  ON "bank_beneficiary" USING GIN ("provider_refs" jsonb_path_ops);
```

**Checks:**

```sql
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
```

### 5.2 `coins_manager_db`

**Step 1 (before any deploy): allow several addresses per chain.** This is safe for the code that is currently running.

```sql
SELECT conname, pg_get_constraintdef(oid) FROM pg_constraint
WHERE conrelid = 'token'::regclass AND contype = 'u';
-- drop the constraint on (block_chain, token_metadata_id); keep the one on (address, block_chain)
ALTER TABLE "token" DROP CONSTRAINT "<name from the query above>";
```

**Steps 2–4 run after the Coin Manager deploy (runbook step 4)**, so that they use the new code.

**Step 2:** run the GraphQL mutation `SyncTokenChainIds`. It fills `token.chain_id`.

**Step 3:** run the GraphQL mutation `MergeDuplicateShariahTokens` twice, first with `matchBy: CMC_ID` and then with `matchBy: COIN_GECKO_ID`. Pass the `reviewStatuses` to include. For each one:
1. Run with `dryRun: true` and review the result.
2. Run again with `dryRun: false`.
3. Run `SyncTokensWithShariahTokens(shariahTokenIds: [<survivor ids from the result>])` to re-create the token rows for the surviving tokens.

**Step 4: unique indexes.** Run only after Step 3 has removed the duplicates; otherwise index creation fails.

Pre-check (read only). Both queries must return no rows; if either does, repeat Step 3 for that `matchBy`.

```sql
SELECT cmc_id, count(*) FROM "shariah-tokens"
WHERE cmc_id IS NOT NULL GROUP BY cmc_id HAVING count(*) > 1;
SELECT coin_gecko_id, count(*) FROM "shariah-tokens"
WHERE coin_gecko_id IS NOT NULL AND coin_gecko_id <> '' GROUP BY coin_gecko_id HAVING count(*) > 1;
```

Create the indexes, outside a transaction:

```sql
CREATE UNIQUE INDEX CONCURRENTLY IF NOT EXISTS uq_shariah_tokens_cmc_id
  ON "shariah-tokens" (cmc_id) WHERE cmc_id IS NOT NULL;
CREATE UNIQUE INDEX CONCURRENTLY IF NOT EXISTS uq_shariah_tokens_coin_gecko_id
  ON "shariah-tokens" (coin_gecko_id) WHERE coin_gecko_id IS NOT NULL AND coin_gecko_id <> '';
```

**Checks:**

```sql
-- expect 2 rows
SELECT indexname FROM pg_indexes
WHERE indexname IN ('uq_shariah_tokens_cmc_id','uq_shariah_tokens_coin_gecko_id');
-- expect 0 rows (no invalid indexes)
SELECT indexrelid::regclass FROM pg_index WHERE NOT indisvalid;
-- expect 0 rows: no contract stored twice on one chain with different letter case
SELECT lower(address), block_chain, count(*) FROM token
GROUP BY lower(address), block_chain HAVING count(*) > 1;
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
```

- [ ] An incoming ERC-20 transfer and an incoming native transfer to a test wallet appear in history, each with exactly one push notification.
- [ ] `GET /user/token`, a swap quote, adding a custom token, and approving/toggling a Shariah token in the admin panel all work.
- [ ] Wallet sign-in with a signed message works. Re-using the same signed message is rejected.

### 8.3 Log lines to watch (first 24 hours)

| Service | Log pattern | Meaning and action |
|---|---|---|
| Consumer | `AUDD.Digital reference data not provisioned` | AUDD provider or AUD currency not created yet. Do Section 6 steps 1 and 3. |
| Consumer | `transaction history not saved (database failure)` | Database unavailable or a migration is missing. SQS messages are kept and retried. Check Section 5. |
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
| Nightly token sync misbehaving | Redeploy the previous Backend task-definition revision. The job has no on/off switch. |
| Roll back a service | Redeploy its previous task-definition revision. The database steps only add tables, columns, indexes and enum values, so older code keeps working.<br>**Pause the provider first** if real money has moved.<br>Do **not** re-create the old `token (block_chain, token_metadata_id)` constraint once a token has two addresses on one chain. |
