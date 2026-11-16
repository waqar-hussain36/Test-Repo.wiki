# AUDD Production Deployment Guide

**Scope:** switch on AUDD (provider `AUDD_DIGITAL`, currency `AUD`) in production. The code is already on `main` and deployed, but switched off (`FIAT_ENABLED=false`). No other feature or service changes.

**AWS:** account `293923300115` · region `eu-west-2` · ECS cluster `mrhb-prod-ecs`

| Component | Repository | Production resource | Task definition file / container |
|---|---|---|---|
| Backend | `sahal_wallet_be` | ECS `sahal-wallet-be-v2-svc` | `task_definitions/prod/task_definition.json` / `sahal-wallet-be-v2` |
| Consumer | `sahal-transactions-consumer` | ECS `moralis-streams-consumer-svc` | `task_definitions/prod/task_definition_moralis_streams.json` / `moralis-streams-consumer` |
| Webhook relay | `event-listener-serverless` (`audd-digital-event-listener`) | CloudFormation `audd-digital-event-listener-prod` | `serverless.yml` |

---

## 1. Prerequisites

All mandatory unless marked *optional*.

**From AUDD**
- [ ] Customer API key
- [ ] Mint API key, username, password and TOTP seed
- [ ] Company ID
- [ ] mTLS client certificate and private key (plus passphrase, if any), registered with AUDD for production
- [ ] Backend egress IP(s) on AUDD's production allow-list ([4.2](#42-egress-ip-for-the-allow-list))
- [ ] Merchant group(s) and tiers set up for us in AUDD production
- [ ] AUDD asset available to us on `ETHEREUM_MAINNET`
- [ ] Webhook token agreed with AUDD (a new value, not used in any other environment)

**Decisions**
- [ ] Withdrawal review threshold, in cents (withdrawals at or above it wait for FIAT-OPS approval)
- [ ] Licence details: licence type, regulator, licence reference, valid-from date
- [ ] Which of our tiers (`TIER_0`–`TIER_3`) each AUDD tier maps to
- [ ] `FIAT_BENEFICIARY_COOLDOWN_HOURS`: both prod task definitions set `0` (code default `24`). Keep the same value in both.
- [ ] *Optional:* platform limit policies; holding-policy ramp (`OFF` → `SHADOW` → `NOTIFY_ONLY` → `ENFORCE`)

**Internal**
- [ ] Admin roles `FIAT-ADMIN` (configuration) and `FIAT-OPS` (operations) assigned
- [ ] Mobile app build that shows Sahal Money is ready. There is no per-user allow-list: once the provider is `ACTIVE`, every user whose account country is Australia can use it.
- [ ] Test user: account country Australia, Ethereum wallet, Australian bank account
- [ ] Reference data present ([6.2](#62-reference-data))

---

## 2. SSM parameters

All are **SecureString** in `eu-west-2`, encrypted with the default `aws/ssm` key. The Backend parameters already exist because the task definition references them. Confirm they hold **production** values.

| Parameter | Read as | Value / format |
|---|---|---|
| `AUDD_CUSTOMER_API_KEY_PROD` | Backend `AUDD_CUSTOMER_API_KEY` | AUDD Customer API key |
| `AUDD_API_KEY_PROD` | Backend `AUDD_API_KEY` | AUDD Mint API key |
| `AUDD_USERNAME_PROD` | Backend `AUDD_USERNAME` | Mint API username |
| `AUDD_PASSWORD_PROD` | Backend `AUDD_PASSWORD` | Mint API password |
| `AUDD_TOTP_SECRET_PROD` | Backend `AUDD_TOTP_SECRET` | Base32 TOTP seed |
| `AUDD_COMPANY_ID_PROD` | Backend `AUDD_COMPANY_ID` | AUDD company ID |
| `AUDD_CERTIFICATE_PROD` | Backend `AUDD_CERTIFICATE` | Client certificate: base64 of the PEM file on one line (or the raw PEM) |
| `AUDD_PRIVATE_KEY_PROD` | Backend `AUDD_PRIVATE_KEY` | Private key, same format |
| `AUDD_CLIENT_KEY_PASSPHRASE_PROD` | Backend `AUDD_CLIENT_KEY_PASSPHRASE` | Key passphrase. If there is none, store a placeholder such as `none` (SSM rejects an empty value) |
| `FIAT_IDENTIFIERS_ENCRYPTION_KEY_PROD` | Backend `FIAT_IDENTIFIERS_ENCRYPTION_KEY` | `openssl rand -base64 32`; must decode to exactly 32 bytes. **Never change after go-live.** |
| `FIAT_BLIND_INDEX_KEY_PROD` | Backend **and** Consumer `FIAT_BLIND_INDEX_KEY` | `openssl rand -base64 32`; at least 32 bytes; different from the encryption key. **Never change after go-live.** |
| `/event-listener/prod/AUDD_DIGITAL_WEBHOOK_TOKEN` | Relay Lambda | Webhook token (`old,new` during a rotation) |

- **Already in place, no change:** `SAHAL_API_KEY_PROD`, `coins_manager_access_secret_prod`, `REDIS_URL_PROD`, `rds_sahal_prod_db`.
- **Not needed:** `AUDD_WEBHOOK_SECRET`, `AUDD_MERCHANT_GROUP_ID`, `AUDD_DEFAULT_TIER_ID`.

```bash
# 1. Missing parameters (expect [])
aws ssm get-parameters --region eu-west-2 --query InvalidParameters --names \
  AUDD_CUSTOMER_API_KEY_PROD AUDD_API_KEY_PROD AUDD_USERNAME_PROD AUDD_PASSWORD_PROD AUDD_TOTP_SECRET_PROD \
  AUDD_COMPANY_ID_PROD AUDD_CERTIFICATE_PROD AUDD_PRIVATE_KEY_PROD AUDD_CLIENT_KEY_PASSPHRASE_PROD \
  FIAT_IDENTIFIERS_ENCRYPTION_KEY_PROD FIAT_BLIND_INDEX_KEY_PROD /event-listener/prod/AUDD_DIGITAL_WEBHOOK_TOKEN

# 2. Set a text value (prompts, keeps it out of shell history)
read -rs V && aws ssm put-parameter --region eu-west-2 --type SecureString --overwrite --name <PARAMETER> --value "$V"; unset V

# 3. Set certificate and key (values over 4096 characters need --tier Advanced)
aws ssm put-parameter --region eu-west-2 --type SecureString --overwrite --name AUDD_CERTIFICATE_PROD --value "$(base64 < client.crt | tr -d '\n')"
aws ssm put-parameter --region eu-west-2 --type SecureString --overwrite --name AUDD_PRIVATE_KEY_PROD --value "$(base64 < client.key | tr -d '\n')"

# 4. Check key lengths: expect 32, then 32 or more
ssm() { aws ssm get-parameter --region eu-west-2 --with-decryption --name "$1" --query Parameter.Value --output text; }
ssm FIAT_IDENTIFIERS_ENCRYPTION_KEY_PROD | base64 -d | wc -c
ssm FIAT_BLIND_INDEX_KEY_PROD | base64 -d | wc -c

# 5. Check certificate, key and passphrase belong together; prints the expiry date
AUDD_CERTIFICATE="$(ssm AUDD_CERTIFICATE_PROD)" AUDD_PRIVATE_KEY="$(ssm AUDD_PRIVATE_KEY_PROD)" \
AUDD_CLIENT_KEY_PASSPHRASE="$(ssm AUDD_CLIENT_KEY_PASSPHRASE_PROD)" node -e '
const tls = require("tls"), { X509Certificate } = require("crypto");
const pem = (v) => { v = v.trim(); return v.startsWith("-----BEGIN") ? Buffer.from(v.replace(/\\n/g, "\n")) : Buffer.from(v, "base64"); };
const cert = pem(process.env.AUDD_CERTIFICATE), key = pem(process.env.AUDD_PRIVATE_KEY);
tls.createSecureContext({ cert, key, passphrase: process.env.AUDD_CLIENT_KEY_PASSPHRASE || undefined });
console.log("OK, valid to:", new X509Certificate(cert).validTo);'
```

> ECS reads secrets only when a task starts. Set every value before step 4 of the deployment. If you change one later, run `aws ecs update-service --region eu-west-2 --cluster mrhb-prod-ecs --service <service> --force-new-deployment`.

---

## 3. Environment variables

**The only change is `FIAT_ENABLED`: `"false"` → `"true"` in both task definition files.** All other values below are already in the prod task definitions; just confirm them.

**Backend** (`task_definitions/prod/task_definition.json`)

| Variable | Value |
|---|---|
| `FIAT_ENABLED` | **`true`** (change) |
| `AUDD_API_BASE_URL` | `https://api.mint.audd.digital` |
| `AUDD_MTLS_REQUIRED` | `true` |
| `AUDD_BANK_PROVIDER_TYPE` | `BANKING_CIRCLE` |
| `AUDD_API_TIMEOUT_MS` / `AUDD_CONNECT_ATTEMPT_TIMEOUT_MS` | `30000` / `3000` |
| `FIAT_CRONS_ENABLED` | `true` |
| `FIAT_BENEFICIARY_COOLDOWN_HOURS` | `0` (decision; same as Consumer) |
| `NODE_ENV` | `production` |
| `ADMIN_URL` | `https://api.mrhb.network` |
| `SHARIAH_APIS_BASE_URL` | `https://shariah.mrhb.network` |
| `MORALIS_STREAMS_BASE_URL` | `http://streams-consumer.mrhb-prod.internal:4000` |
| Secrets | the 11 Backend parameters in Section 2 |

The other `FIAT_*` values in this file stay as they are.

**Consumer** (`task_definitions/prod/task_definition_moralis_streams.json`)

| Variable | Value |
|---|---|
| `FIAT_ENABLED` | **`true`** (change) |
| `AUDD_DIGITAL_STREAMS_SQS_URL` | `https://sqs.eu-west-2.amazonaws.com/293923300115/audd-digital-event-listener-prod-audd-digital-events-queue.fifo` |
| `AWS_SQS_REGION` | `eu-west-2` |
| `SAHAL_WALLET_BE_BASE_URL` | `https://api-sahal.mrhb.network` |
| `FIAT_BENEFICIARY_COOLDOWN_HOURS` | `0` (same as Backend) |
| Secrets | `FIAT_BLIND_INDEX_KEY` ← `FIAT_BLIND_INDEX_KEY_PROD`, `SAHAL_API_KEY` ← `SAHAL_API_KEY_PROD` |

Check what is running (also gives the task-definition ARNs to roll back to):

```bash
check() {  # $1 = service, $2 = container
  td=$(aws ecs describe-services --region eu-west-2 --cluster mrhb-prod-ecs --services "$1" --query 'services[0].taskDefinition' --output text)
  echo "$td  FIAT_ENABLED=$(aws ecs describe-task-definition --region eu-west-2 --task-definition "$td" \
    --query "taskDefinition.containerDefinitions[?name=='$2'] | [0].environment[?name=='FIAT_ENABLED'] | [0].value" --output text)"
}
check sahal-wallet-be-v2-svc sahal-wallet-be-v2
check moralis-streams-consumer-svc moralis-streams-consumer
```

---

## 4. AUDD production API

### 4.1 Endpoints and credentials

| Item | Value |
|---|---|
| Base URL | `https://api.mint.audd.digital` |
| Transport | mTLS on every call (certificate and key from SSM), TLS 1.2+, from an allow-listed IP |
| Customer API auth | `POST /customer/auth/token`, header `X-API-Key: <AUDD_CUSTOMER_API_KEY>` |
| Mint API auth | `POST /mfa/login`, header `Authorization: <AUDD_API_KEY>`, body `{ "username", "password", "mfaCode" }` (TOTP from `AUDD_TOTP_SECRET`). Refresh: `POST /login/jwt/refresh` |
| Network | `ETHEREUM_MAINNET` |
| Customer API paths used | `/customer/customers`, `/customer/customers/:customerId`, `/customer/customers/:customerId/assignment`, `/customer/customers/:customerId/kyc`, `/customer/groups`, `/customer/groups/:groupId/tiers` |
| Mint API paths used | `/networks`, `/assets`, `/bank-accounts`, `/bank-accounts/:bankAccountId`, `/bank-accounts/withdraw`, `/bank-accounts/:bankAccountId/balance-records`, `/wallets/external`, `/wallets/:walletId`, `/wallets/:walletId/sync`, `/trades/buy`, `/trades/sell`, `/trades/burn-wallet/:assetId`, `/transactions`, `/transactions/:transactionId` |

> AUDD locks the account after 20 authentication failures in 5 minutes. If credentials are wrong, fix SSM and redeploy once; do not keep restarting tasks.

### 4.2 Egress IP for the allow-list

Only the Backend calls AUDD. Send AUDD the NAT gateway IP(s) of its subnets:

```bash
aws ecs describe-services --region eu-west-2 --cluster mrhb-prod-ecs --services sahal-wallet-be-v2-svc \
  --query 'services[0].networkConfiguration.awsvpcConfiguration.subnets'
aws ec2 describe-route-tables --region eu-west-2 --filters Name=association.subnet-id,Values=<subnet-id> \
  --query 'RouteTables[].Routes[?DestinationCidrBlock==`0.0.0.0/0`].NatGatewayId' --output text
aws ec2 describe-nat-gateways --region eu-west-2 --nat-gateway-ids <nat-gateway-id> \
  --query 'NatGateways[].NatGatewayAddresses[].PublicIp' --output text
```

---

## 5. Webhook relay

AUDD → `POST /prod/audd-digital/events` (API Gateway) → Lambda checks the token → SQS FIFO queue → Consumer.

1. **Store the token** in `/event-listener/prod/AUDD_DIGITAL_WEBHOOK_TOKEN` (Section 2) before deploying.
2. **Check whether the stack exists:**
   ```bash
   aws cloudformation describe-stacks --region eu-west-2 --stack-name audd-digital-event-listener-prod --query 'Stacks[0].StackStatus'
   ```
   If it says `CREATE_COMPLETE` or `UPDATE_COMPLETE`, skip step 3.
3. **Deploy** (Serverless Framework v3, signed in to org `marhaba`), from `event-listener-serverless` on `main`:
   ```bash
   cd audd-digital-event-listener && serverless deploy --stage prod
   ```
   This creates the HTTP API, Lambda `audd-digital-event-listener-prod-auddDigitalEvents`, its IAM role, and the queues `audd-digital-event-listener-prod-audd-digital-events-queue.fifo` and `audd-digital-event-listener-prod-audd-digital-dead-letter-queue.fifo`. If AWS refuses the `nodejs16.x` runtime, the relay needs a code change first.
4. **Get the webhook URL:**
   ```bash
   aws apigatewayv2 get-apis --region eu-west-2 --query "Items[?Name=='audd-digital-event-listener-prod'].ApiEndpoint" --output text
   ```
   Webhook URL = `<ApiEndpoint>/prod/audd-digital/events`
5. **Test.** Send only these two requests; never send real event payloads to production.
   ```bash
   URL='<webhook URL>'
   curl -s -o /dev/null -w '%{http_code}\n' -X POST "$URL" -H 'X-API-KEY: wrong' -H 'content-type: application/json' -d '{}'   # expect 401
   read -rs T; curl -s -o /dev/null -w '%{http_code}\n' -X POST "$URL" -H "X-API-KEY: $T" -H 'content-type: application/json' -d '{"relayCheck":true}'; unset T   # expect 200
   ```
   The Consumer later drops this test message (`AUDD event with no transType, skipping`).
6. **Register with AUDD:**
   - URL from step 4.
   - Auth header: `Authorization: Secret <token>` or `X-API-KEY: <token>`.
   - Events: `DEPOSIT`, `WITHDRAWAL` and `BANK_ACCOUNT_UPDATE` (mandatory); `MINT`, `BURN` and `KYC_UPDATE` (recommended).
7. **Consumer IAM.** Both actions must be `allowed`:
   ```bash
   aws iam simulate-principal-policy \
     --policy-source-arn arn:aws:iam::293923300115:role/mrhb-prod-ecs-ecsTaskExecutionRole \
     --action-names sqs:ReceiveMessage sqs:DeleteMessage \
     --resource-arns arn:aws:sqs:eu-west-2:293923300115:audd-digital-event-listener-prod-audd-digital-events-queue.fifo \
     --query 'EvaluationResults[].[EvalActionName,EvalDecision]' --output text
   ```
   If either is denied, add `sqs:ReceiveMessage` and `sqs:DeleteMessage` on that queue ARN to the role.

---

## 6. Database

**No migration is expected:** the AUDD schema is already in `sahal_db`. Run the checks below (read only). Change something only if a check fails, and only after the RDS snapshot (deployment step 3).

### 6.1 Schema checks (`sahal_db`)

```sql
-- expect 32
SELECT count(*) FROM information_schema.tables WHERE table_schema = 'public'
  AND (table_name LIKE 'fiat\_%' OR table_name IN ('account_scheme','bank_beneficiary','kyc_verification_session','user_provider_profile'));

-- expect 9
SELECT count(*) FROM information_schema.columns WHERE table_name = 'user_kyc' AND column_name IN
  ('middle_name','verified_legal_name','dob','nationality','address','phone_number','document_type','document_ref','tier');

-- expect 1
SELECT count(*) FROM pg_indexes WHERE indexname = 'idx_bank_beneficiary_provider_refs_gin';

-- expect 3 (MINT, BURN, PROVIDER_EVENT)
SELECT count(*) FROM pg_enum e JOIN pg_type t ON t.oid = e.enumtypid
WHERE (t.typname = 'transaction_history_type_enum' AND e.enumlabel IN ('MINT','BURN'))
   OR (t.typname = 'transaction_history_tx_source_enum' AND e.enumlabel = 'PROVIDER_EVENT');

-- expect 0 (no AUDD data yet; otherwise update rows with PUT in Section 7 instead of POST)
SELECT (SELECT count(*) FROM fiat_provider) + (SELECT count(*) FROM fiat_currency) + (SELECT count(*) FROM bank_beneficiary);
```

Full schema comparison (recommended). Run from `sahal_wallet_be` on `main` with the production DB settings in `config/production.env`:

```bash
NODE_ENV=production npm run migration:generate
# expected: "No changes in database schema were found - cannot generate a migration."
```

### 6.2 Reference data

```sql
-- sahal_db: AUDD Ethereum mainnet token. Expect 1 row: block_chain '60', chain_id '1', is_enabled true,
-- address = AUDD's Ethereum mainnet contract (confirm with AUDD). Note the id for Section 7.6.
SELECT id, symbol, address, block_chain, chain_id, decimals, is_enabled FROM supported_tokens WHERE upper(symbol) = 'AUDD';

-- sahal_db: Australia. Note the id for Sections 7.2 and 7.4.
SELECT id FROM country WHERE iso_code2 = 'AU';

-- coins_manager_db: AUD rate. Expect updated_at within the last 3 hours.
SELECT symbol, price_in_usd, updated_at FROM fiat WHERE symbol = 'aud';
```

If the AUDD token is missing, add it through the normal Coin Manager token flow, not by hand.

### 6.3 Only if a check in 6.1 fails

| Failed check | Fix |
|---|---|
| Tables or `user_kyc` columns | `NODE_ENV=production npm run migration:generate`. Review the file and keep only statements on the fiat tables and `user_kyc`; stop if it touches anything else. Then `NODE_ENV=production npm run migration:run`. Never commit `src/migration/`. |
| GIN index | `CREATE INDEX CONCURRENTLY IF NOT EXISTS "idx_bank_beneficiary_provider_refs_gin" ON "bank_beneficiary" USING GIN ("provider_refs" jsonb_path_ops);` |
| Enum values | `ALTER TYPE "transaction_history_type_enum" ADD VALUE IF NOT EXISTS 'MINT';` · `ALTER TYPE "transaction_history_type_enum" ADD VALUE IF NOT EXISTS 'BURN';` · `ALTER TYPE "transaction_history_tx_source_enum" ADD VALUE IF NOT EXISTS 'PROVIDER_EVENT';` |

Run `CONCURRENTLY` and `ADD VALUE` outside a transaction block.

---

## 7. AUDD configuration (admin API)

Run this at deployment step 5. Notes:
- `/admin/fiat/config/*` needs a **FIAT-ADMIN** token, and `/admin/fiat/ops/*` needs **FIAT-OPS**.
- Every write needs a `reason`.
- Amounts are cents, as strings.
- IDs come from the previous responses (`data.id`).
- Values come from `seeds/fiat/fiat.data.json`. Replace every `<...>`.

```bash
BE=https://api-sahal.mrhb.network
read -rs ADMIN_TOKEN   # FIAT-ADMIN token
api() { curl -sS -X "$1" "$BE$2" -H "authorization: $ADMIN_TOKEN" -H 'content-type: application/json' -d "$3"; echo; }
```

**7.1 Currency**
```bash
api POST /admin/fiat/config/currencies '{"code":"AUD","name":"Australian Dollar","minorUnits":2,"symbol":"A$","limitTimezone":"Australia/Sydney","isEnabled":true,"reason":"AUDD production go-live"}'
```

**7.2 Account scheme** (`countryId` = AU id from 6.2)
```bash
api POST /admin/fiat/config/account/schemes '{"code":"AU_BSB","name":"Australian BSB and account number","schemeType":"ACCOUNT_NUMBER",
 "identifierShape":{"type":"object","required":["bsb","accountNumber"],"properties":{"bsb":{"type":"string","pattern":"^[0-9]{3}-?[0-9]{3}$"},"accountNumber":{"type":"string","pattern":"^[0-9]{6,10}$"}}},
 "normalizationRules":{"stripChars":[" "]},"settlementNetworks":["NPP","DE"],"countryId":<AU id>,"isEnabled":true,"reason":"AUDD production go-live"}'
```

**7.3 Provider**
```bash
api POST /admin/fiat/config/providers '{"providerKey":"AUDD_DIGITAL","name":"audd.digital","status":"ACTIVE","webhookSecretEnvKey":"AUDD_WEBHOOK_SECRET",
 "supportsBookTransfer":false,"kycMode":"HYBRID",
 "config":{"environment":"production","withdrawalReviewThreshold":{"AUD":"<cents>","DEFAULT":"<cents>"},"platformLimitsEnabled":false,
           "kycSchema":{"estimatedMinutes":5,"documents":[]}},
 "reason":"AUDD production go-live"}'
```
- `webhookSecretEnvKey` is required but is only a label.
- A `PUT` on `config` replaces the whole object, so always send every key.

**7.4 Licence** (decision values; `licenceType` is one of `BANK`, `ADI`, `EMI`, `PI`, `MSB`, `ISSUER`, `OTHER`)
```bash
api POST /admin/fiat/config/provider/licences '{"providerId":<provider id>,"countryId":<AU id>,"licenceType":"<type>","regulator":"<regulator>",
 "licenceRef":"<reference>","validFrom":"<YYYY-MM-DD>","isPrimary":true,"reason":"AUDD production go-live"}'
```

**7.5 Capabilities (5)**
```bash
P=<provider id>; C=<AUD currency id>; S=<AU_BSB scheme id>
for op in ACCOUNT_ISSUANCE:ANY DEPOSIT:REGISTERED_SELF WITHDRAW:REGISTERED_SELF; do
  api POST /admin/fiat/config/provider/capabilities "{\"providerId\":$P,\"currencyId\":$C,\"accountSchemeId\":$S,\"product\":\"FIAT_COLLECTION\",
   \"operation\":\"${op%%:*}\",\"counterpartyRule\":\"${op##*:}\",\"priority\":1,\"isEnabled\":true,\"reason\":\"AUDD production go-live\"}"
done
api POST /admin/fiat/config/provider/capabilities "{\"providerId\":$P,\"currencyId\":$C,\"product\":\"TOKEN_ISSUANCE\",\"operation\":\"MINT\",
 \"counterpartyRule\":\"ANY\",\"priority\":1,\"minAmount\":\"100\",\"isEnabled\":true,\"reason\":\"AUDD production go-live\"}"
api POST /admin/fiat/config/provider/capabilities "{\"providerId\":$P,\"currencyId\":$C,\"product\":\"TOKEN_ISSUANCE\",\"operation\":\"BURN\",
 \"counterpartyRule\":\"ANY\",\"priority\":1,\"isEnabled\":true,\"reason\":\"AUDD production go-live\"}"
```

**7.6 Token mapping** (Ethereum only; leave out `providerAssetRef`, because the sync in 7.8 fills it)
```bash
api POST /admin/fiat/config/token/mappings '{"providerId":<provider id>,"currencyId":<AUD currency id>,"supportedTokenId":<AUDD token id from 6.2>,
 "providerNetwork":"ETHEREUM_MAINNET","mintEnabled":true,"burnEnabled":true,"reason":"AUDD production go-live"}'
```

**7.7 Holding policy** (recommended; starts `OFF`)
```bash
api POST /admin/fiat/config/holding/policies '{"providerId":<provider id>,"currencyId":<AUD currency id>,"holdingWindowSeconds":43200,
 "autoActionLeadSeconds":0,"reminderOffsetsSeconds":[21600,3600,900],"maxAutoAttempts":5,"retryBackoffSeconds":300,"noticeAfterChangeSeconds":3600,
 "fallbackDelaySeconds":3600,"overdueReportAfterSeconds":3600,"reminderBufferSeconds":300,"enforcementMode":"OFF","isEnabled":true,"reason":"AUDD production go-live"}'
```
*Optional:* limit policies (`POST /admin/fiat/config/limit/policies`). These apply only if `platformLimitsEnabled` is not `false`, and `effectiveFrom` must be in the future.

**7.8 Provider sync** (needs a **FIAT-OPS** token; safe to repeat)
```bash
read -rs ADMIN_TOKEN   # FIAT-OPS token
api POST /admin/fiat/ops/providers/sync '{"reason":"Load AUDD production catalogue"}'
```
Expect `data.catalogue[].unresolved` to be `[]` and `data.merchantGroups` to be `"synced"`. A success here proves mTLS, the IP allow-list and both credential sets.

**7.9 Tier mapping (SQL, `sahal_db`)**
```sql
SELECT t.id, g.name AS merchant_group, t.name, t.sort_order, t.tier
FROM fiat_merchant_tier t JOIN fiat_merchant_group g ON g.id = t.merchant_group_id WHERE t.active ORDER BY g.id, t.sort_order;

UPDATE fiat_merchant_tier SET tier = '<TIER_0..TIER_3>' WHERE id = <tier id>;   -- one per AUDD tier
```

**7.10 Final check (SQL)**
```sql
SELECT provider_key, status FROM fiat_provider;                                          -- AUDD_DIGITAL, ACTIVE
SELECT operation, is_enabled FROM fiat_provider_capability ORDER BY operation;           -- 5 rows, all true
SELECT provider_network, provider_asset_ref FROM fiat_token_mapping;                     -- ETHEREUM_MAINNET, filled
SELECT count(*) FROM fiat_merchant_tier WHERE active AND tier IS NULL;                   -- 0
```

---

## 8. Deployment steps

| # | Step | Done when |
|---|---|---|
| 1 | Complete Sections 1, 2, 4.2, 5 and 6. These steps don't affect live services. | All checks pass |
| 2 | Run the `check` commands in Section 3 and **save both task-definition ARNs** (rollback). | Both show `FIAT_ENABLED=false` |
| 3 | RDS snapshot: `aws rds create-db-snapshot --region eu-west-2 --db-instance-identifier <sahal_db instance> --db-snapshot-identifier sahal-db-before-audd-$(date +%Y%m%d%H%M)` | Snapshot `available` |
| 4 | **Enable Backend.** In `sahal_wallet_be`, branch from `origin/main` (not `staging`). Change only `FIAT_ENABLED` to `"true"` in `task_definitions/prod/task_definition.json`. PR to `main` and merge; the job `sahal-wallet-be-v2-prod-deploy` deploys it. | `check` shows `true`; service stable; `GET /admin/fiat/config/currencies` (FIAT-ADMIN) returns `200` |
| 5 | **Configure AUDD:** Section 7. | 7.8 and 7.10 as expected |
| 6 | **Enable Consumer.** Same change in `sahal-transactions-consumer`, file `task_definitions/prod/task_definition_moralis_streams.json`. PR to `main` and merge; the job `moralis-streams-consumer-prod-deploy` deploys it. | Consumer log: `AUDD.Digital reference data primed`; AUDD queue empties |
| 7 | Post-deployment verification: Section 9. | All items pass |
| 8 | Merge `main` back into `staging` and `develop` in both repositories. | Done |

AUDD webhooks received between steps 4 and 6 wait in SQS (14-day retention).

---

## 9. Post-deployment verification

**Platform**
- [ ] Section 3 `check` shows `FIAT_ENABLED=true` on both services.
- [ ] Backend log: `obtained access token` and `Mint API session established via login`.
- [ ] Consumer log: `AUDD.Digital reference data primed`, no SQS `AccessDenied`.
- [ ] Relay Lambda log (`/aws/lambda/audd-digital-event-listener-prod-auddDigitalEvents`): `Event pushed to queue.` for AUDD webhooks.
- [ ] `GET https://shariah.mrhb.network/fiat/price?currency=AUD` (header `authorization: <coins_manager_access_secret_prod>`) returns `isStale: false`.

**Smoke test (test user)**
- [ ] KYC: `POST /fiat/kyc/session` → complete AUDD verification → `GET /fiat/kyc` shows approved.
- [ ] Account: `POST /fiat/accounts` → `GET /fiat/accounts` shows BSB and account number.
- [ ] Bank account: `POST /fiat/beneficiary` (the user's own account).
- [ ] Deposit from the bank → appears in `GET /fiat/transactions`.
- [ ] Mint 1 AUD: `POST /fiat/mint/quote` → `POST /fiat/mint` → AUDD arrives in the Ethereum wallet.
- [ ] Burn: `POST /fiat/burn/quote` → `POST /fiat/burn` → send AUDD on chain → `PUT /fiat/burn` with the transaction.
- [ ] Withdrawal: `POST /fiat/withdrawal/preview` → `POST /fiat/withdrawal` → money arrives.
- [ ] `POST /user/assets` includes the fiat account.
- [ ] `GET /admin/fiat/ops/events` (FIAT-OPS) shows no `FAILED` events.

**Existing features (after steps 4 and 6)**
- [ ] `GET /user/token` and `POST /user/assets` return crypto balances as before.
- [ ] Incoming token transfers appear in history with one notification.
- [ ] Backend error rate, CPU, memory and DB connections are normal.

---

## 10. Rollback

- **Stop new AUDD activity (preferred once real money has moved):** `api PUT /admin/fiat/config/providers '{"id":<provider id>,"status":"PAUSED","reason":"..."}'`.
- **Switch AUDD off:** Consumer first, then Backend.
  - `aws ecs update-service --region eu-west-2 --cluster mrhb-prod-ecs --service <service> --task-definition <ARN saved in step 2>`
  - Then revert the `FIAT_ENABLED` PR so the next merge to `main` keeps it off.
- **Database:** no rollback needed. The AUDD rows stay unused while the module is off.
- **Never rotate** `FIAT_IDENTIFIERS_ENCRYPTION_KEY_PROD` or `FIAT_BLIND_INDEX_KEY_PROD` after go-live.

---

## 11. Common errors

| Error / symptom | Fix |
|---|---|
| AUDD returns `403` | Certificate not registered for production, or egress IP not allow-listed (4.2) |
| `token request failed with 401` | Wrong `AUDD_CUSTOMER_API_KEY_PROD` |
| `Mint API login failed with <status>` | Wrong username, password, TOTP seed or `AUDD_API_KEY_PROD`. Mind the lockout. |
| `audd.digital requires mutual TLS ...` / `decoded to empty content` | Certificate or key parameter empty or badly encoded |
| `FIAT_IDENTIFIERS_ENCRYPTION_KEY must be 32 bytes` / `FIAT_BLIND_INDEX_KEY must be at least 32 bytes` | Regenerate the key (only before go-live) |
| Sync shows `unresolved` / `with no provider asset` | `providerNetwork` must be `ETHEREUM_MAINNET`; rerun 7.8 |
| `... Set fiat_merchant_tier.tier for it` | Tier not mapped: 7.9 |
| `AUDD.Digital reference data not provisioned` (Consumer) | Currency or provider row missing: 7.1 / 7.3 |
| Consumer SQS `AccessDenied` | Section 5, step 7 |
| Relay returns `500` | Token parameter missing |
| Relay returns `401` to AUDD | Token mismatch; set `old,new` in the parameter, then align AUDD |
| Admin API returns `403` | Token lacks `FIAT-ADMIN` / `FIAT-OPS` |
