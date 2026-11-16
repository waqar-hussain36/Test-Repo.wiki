# Production Deployment Guide: AUDD (Sahal Money)

| | |
|---|---|
| **Goal** | Switch on the AUDD fiat on/off-ramp (Sahal Money, provider `AUDD_DIGITAL`, currency `AUD`) in production. |
| **Code** | Already on `main` and running in production in every repository. It is loaded only when `FIAT_ENABLED=true`. No code change and no new application image are needed. |
| **What changes** | `FIAT_ENABLED` goes from `false` to `true` in two task definitions (Backend, Consumer), plus secrets, the webhook relay, IAM, the AUDD configuration rows (admin API) and one SQL update. |
| **What does not change** | Coin Manager (cron, API, TijarX), every other consumer and listener, every non-fiat environment variable, every existing table. |
| **AWS** | Account `293923300115` · region `eu-west-2` · ECS cluster `mrhb-prod-ecs` |

**Contents**
1. [How AUDD runs in production](#1-how-audd-runs-in-production)
2. [Prerequisites](#2-prerequisites)
3. [AWS SSM parameters](#3-aws-ssm-parameters)
4. [Environment variables and task definitions](#4-environment-variables-and-task-definitions)
5. [AUDD production API (third party)](#5-audd-production-api-third-party)
6. [Webhook relay](#6-webhook-relay)
7. [Database](#7-database)
8. [Deployment runbook (in order)](#8-deployment-runbook-in-order)
9. [Configure AUDD through the admin API](#9-configure-audd-through-the-admin-api)
10. [Post-deployment verification](#10-post-deployment-verification)
11. [Troubleshooting](#11-troubleshooting)
12. [Emergency controls and rollback](#12-emergency-controls-and-rollback)
13. [Quick reference](#13-quick-reference)

---

## 1. How AUDD runs in production

```
                     mTLS client certificate + allow-listed egress IP
 Mobile app ──► Backend ─────────────────────────────────────────────► AUDD API  https://api.mint.audd.digital
   /fiat/*       │  ▲                                                      │
                 │  │ GET /fiat/internal/* (SAHAL_API_KEY)                 │ webhooks
                 │  │                                                      ▼  Authorization: Secret <token>
                 │  └──────── Consumer ◄── SQS FIFO queue ◄── Lambda ◄── API Gateway  POST /prod/audd-digital/events
                 │            (moralis-streams)               (checks the token in SSM)
                 ▼
   Coin Manager API  GET /fiat/price?currency=AUD  (AUD → USD rate)
```

| Component | Repository | Production resource | Role in AUDD | Change |
|---|---|---|---|---|
| **Backend** | `sahal_wallet_be` | ECS service `sahal-wallet-be-v2-svc`, task family `sahal-wallet-be-v2-prod`, container `sahal-wallet-be-v2`, file `task_definitions/prod/task_definition.json` | User routes `/fiat/*`, admin routes `/admin/fiat/*`, `/fiat/internal/*` for the Consumer, fiat background jobs. **The only service that calls AUDD.** | `FIAT_ENABLED=true` |
| **Consumer** | `sahal-transactions-consumer` | ECS service `moralis-streams-consumer-svc`, task family `moralis-streams-consumer-prod`, container `moralis-streams-consumer`, file `task_definitions/prod/task_definition_moralis_streams.json` | Reads AUDD webhook events from SQS and applies them to the fiat ledger. | `FIAT_ENABLED=true` |
| **Webhook relay** | `event-listener-serverless`, service `audd-digital-event-listener` | CloudFormation stack `audd-digital-event-listener-prod`: HTTP API, Lambda `audd-digital-event-listener-prod-auddDigitalEvents`, two SQS FIFO queues | Receives AUDD webhooks, checks the shared token, queues them. | Deploy or confirm; token in SSM |
| **Coin Manager API** | `crypto_coins_manager` | `coins-manager-api-svc` (`https://shariah.mrhb.network`) | `GET /fiat/price?currency=AUD`, read from the `fiat` table (filled hourly by the cron app's OpenExchange job). | None (check only) |
| **Admin service** | admin service | `https://api.mrhb.network/admin-auth/verify` | Authorises every `/admin/fiat/*` call by role. | Roles `FIAT-ADMIN`, `FIAT-OPS` |
| **Database** | schema owned by `sahal_wallet_be` | RDS `sahal_db` | 32 fiat tables plus columns on `user_kyc`. | Check only, then configuration rows |

What `FIAT_ENABLED=true` turns on:
- **Backend:** loads `FiatModule`: the `/fiat/*`, `/admin/fiat/*` and `/fiat/internal/*` routes, and 14 fiat background jobs (`FIAT_CRONS_ENABLED=true`). Each job takes a Postgres advisory lock, so only one Backend task runs it at a time. `POST /user/assets` returns a `fiat` section instead of `fiat: null`; if the fiat read fails or takes longer than `USER_ASSETS_FIAT_TIMEOUT_MS` (10 s), the crypto section is still returned (`isPartial: true`).
- **Consumer:** loads `AuddDigitalModule`: three SQS pollers on the AUDD queue (every second), its retry job, and `GET /cache/fiat/audd-provider`. With the flag off, nothing reads the AUDD queue.

> **There is no per-user allow-list.** Once the provider is `ACTIVE` and its capabilities are enabled (Section 9), every user whose account country is Australia can use Sahal Money from an app build that shows it. Do the configuration and the smoke test in an agreed window, or keep the entry point hidden on the app side until the smoke test passes (see prerequisite I2).

---

## 2. Prerequisites

Tick every **Mandatory** item before runbook step 3. Items marked *Optional* can be done later.

### 2.1 From AUDD (third party)

| # | Item | Required | Owner | Done |
|---|---|---|---|---|
| A1 | Production **Customer API key** (`AUDD_CUSTOMER_API_KEY`). | **Mandatory** | Business | ☐ |
| A2 | Production **Mint (institutional) API** credentials: API key, username, password and TOTP seed (`AUDD_API_KEY`, `AUDD_USERNAME`, `AUDD_PASSWORD`, `AUDD_TOTP_SECRET`). The Mint login is a human user login; ask AUDD for a machine credential if they offer one. | **Mandatory** | Business | ☐ |
| A3 | Production **company ID** (`AUDD_COMPANY_ID`). Virtual accounts and wallets are created under it. | **Mandatory** | Business | ☐ |
| A4 | **mTLS client certificate** for production, registered with AUDD, with its private key (and the key passphrase, if any). | **Mandatory** | DevOps / Business | ☐ |
| A5 | The Backend's **egress IP(s)** are on AUDD's production allow-list ([5.2](#52-egress-ip-allow-list)). | **Mandatory** | DevOps | ☐ |
| A6 | The **webhook token** for production: either issued by AUDD or generated by us and registered with AUDD. Never a value used in any other environment or ever committed to a repository. | **Mandatory** | DevOps | ☐ |
| A7 | At least one **merchant group with its tiers** is set up for us in AUDD production (the KYC flow places customers in a group and tier). | **Mandatory** | Business | ☐ |
| A8 | AUDD confirms the **AUDD asset on `ETHEREUM_MAINNET`** is available to our company. | **Mandatory** | Business | ☐ |

### 2.2 Decisions (business and compliance)

| # | Decision | Where it is used | Required | Done |
|---|---|---|---|---|
| D1 | **Beneficiary cooldown.** A newly registered bank account cannot receive a withdrawal or burn payout until the cooldown has passed (`FIAT_BENEFICIARY_IN_COOLDOWN`). Both prod task definitions set `FIAT_BENEFICIARY_COOLDOWN_HOURS=0` (no cooldown). The code default is `24`. Confirm `0` or change it in **both** task definitions to the same value before enabling. | Backend and Consumer | **Mandatory** | ☐ |
| D2 | **Withdrawal review threshold** in cents (minor units): withdrawals at or above it wait for FIAT-OPS approval. | `fiat_provider.config.withdrawalReviewThreshold` ([9.3](#93-provider)) | **Mandatory** | ☐ |
| D3 | **Licence record:** licence type, regulator, register reference, valid-from date. | [9.4](#94-provider-licence) | **Mandatory** | ☐ |
| D4 | **Tier classification:** which of our tiers (`TIER_0`…`TIER_3`) each AUDD production tier is. | [9.10](#910-map-audd-tiers-to-our-tiers-sql) | **Mandatory** | ☐ |
| D5 | Whether this platform's own limit policies apply to AUDD (`platformLimitsEnabled`), and if so the caps per tier. | [9.3](#93-provider), [9.7](#97-limit-policies-optional) | Optional | ☐ |
| D6 | Holding policy: window and the ramp plan `OFF` → `SHADOW` → `NOTIFY_ONLY` → `ENFORCE`. | [9.8](#98-holding-policy-recommended) | Optional (recommended) | ☐ |

### 2.3 Internal

| # | Item | Required | Owner | Done |
|---|---|---|---|---|
| I1 | Roles **`FIAT-ADMIN`** (configuration, `/admin/fiat/config/*`) and **`FIAT-OPS`** (operations, `/admin/fiat/ops/*`) exist in the admin service and are assigned. The runbook needs both. | **Mandatory** | Admin service | ☐ |
| I2 | **Mobile app:** the build that shows Sahal Money is released (or ready), and the mobile team has confirmed how the app behaves once `POST /user/assets` returns `fiat` instead of `null`. | **Mandatory** | Mobile | ☐ |
| I3 | **Reference data** is present: the AUDD Ethereum token in `supported_tokens`, Australia in `country`, and a fresh `aud` rate in the Coin Manager ([7.4](#74-reference-data)). | **Mandatory** | Backend | ☐ |
| I4 | **Smoke-test user:** an internal user whose account country is Australia, with an Ethereum wallet, an Australian bank account to deposit from, and a small amount to move. | **Mandatory** | QA | ☐ |
| I5 | **Access and tools:** AWS CLI with rights on SSM, ECS, IAM (read and `iam:SimulatePrincipalPolicy`), CloudFormation, Lambda, API Gateway, SQS and RDS snapshots; `jq`; `node`; `psql` to `sahal_db` and `coins_manager_db`; Serverless Framework v3 signed in to the `marhaba` org (the relay's `serverless.yml` sets `org: marhaba`, `app: event-listener`). | **Mandatory** | DevOps | ☐ |
| I6 | An **RDS snapshot** of `sahal_db` is taken right before runbook step 3. | **Mandatory** | DevOps | ☐ |

---

## 3. AWS SSM parameters

All parameters are in `eu-west-2`, **SecureString**, encrypted with the default `aws/ssm` key. ECS injects them through the execution role `arn:aws:iam::293923300115:role/ecsTaskExecutionRole`, which already reads them today.

### 3.1 Parameter list

**Backend** (`task_definitions/prod/task_definition.json`, `secrets`):

| # | Parameter | Type | Read as | Expected value and format | Required |
|---|---|---|---|---|---|
| 1 | `AUDD_CUSTOMER_API_KEY_PROD` | SecureString | `AUDD_CUSTOMER_API_KEY` | AUDD production Customer API key. Sent as `X-API-Key` to `POST /customer/auth/token`. Must differ from #2. | **Mandatory** |
| 2 | `AUDD_API_KEY_PROD` | SecureString | `AUDD_API_KEY` | AUDD production Mint API key. Sent as the raw `Authorization` header (no `Bearer`) on `POST /mfa/login`. | **Mandatory** |
| 3 | `AUDD_USERNAME_PROD` | SecureString | `AUDD_USERNAME` | Mint API username. | **Mandatory** |
| 4 | `AUDD_PASSWORD_PROD` | SecureString | `AUDD_PASSWORD` | Mint API password. | **Mandatory** |
| 5 | `AUDD_TOTP_SECRET_PROD` | SecureString | `AUDD_TOTP_SECRET` | Base32 TOTP seed, as an authenticator app shows it (spaces and padding are accepted). | **Mandatory** |
| 6 | `AUDD_COMPANY_ID_PROD` | SecureString | `AUDD_COMPANY_ID` | AUDD production company ID. | **Mandatory** |
| 7 | `AUDD_CERTIFICATE_PROD` | SecureString | `AUDD_CERTIFICATE` | mTLS client certificate **content** (not a path): base64 of the whole PEM file (recommended), or the raw PEM starting with `-----BEGIN`. | **Mandatory** |
| 8 | `AUDD_PRIVATE_KEY_PROD` | SecureString | `AUDD_PRIVATE_KEY` | Private key of #7, same format. | **Mandatory** |
| 9 | `AUDD_CLIENT_KEY_PASSPHRASE_PROD` | SecureString | `AUDD_CLIENT_KEY_PASSPHRASE` | Passphrase of #8. The parameter must exist (the task definition references it) and SSM refuses an empty value. If the key has no passphrase, store a placeholder such as `none` and confirm with the check in [3.4](#34-validate-the-values) that the TLS context still builds. | **Mandatory** |
| 10 | `FIAT_IDENTIFIERS_ENCRYPTION_KEY_PROD` | SecureString | `FIAT_IDENTIFIERS_ENCRYPTION_KEY` | Output of `openssl rand -base64 32`; must decode to **exactly 32 bytes** (AES-256-GCM key for bank account numbers). **Never rotate it once fiat data exists**: stored bank identifiers cannot be read without it. Back it up in the team vault. | **Mandatory** |
| 11 | `FIAT_BLIND_INDEX_KEY_PROD` | SecureString | `FIAT_BLIND_INDEX_KEY` (Backend **and** Consumer) | A separate `openssl rand -base64 32` (at least 32 bytes decoded), **different from #10**. The Backend hashes registered bank accounts with it; the Consumer uses the same key to match deposit senders against those hashes, so both services must read this same parameter. | **Mandatory** |

**Webhook relay** (read at runtime by the Lambda, not by ECS):

| # | Parameter | Type | Expected value | Required |
|---|---|---|---|---|
| 12 | `/event-listener/prod/AUDD_DIGITAL_WEBHOOK_TOKEN` | SecureString (default `aws/ssm` key; the relay role has no `kms:Decrypt`) | The token AUDD sends on every webhook. During a rotation it may hold `old,new` (comma-separated). | **Mandatory** |

**Existing parameters AUDD also uses (no change):** `SAHAL_API_KEY_PROD` (Backend checks it on `/fiat/internal/*`; the Consumer sends it), `coins_manager_access_secret_prod` (Backend → Coin Manager `/fiat/price`), `REDIS_URL_PROD` (fiat caches and quotes), `rds_sahal_prod_db`.

**Not needed:** `AUDD_WEBHOOK_SECRET`, `AUDD_MERCHANT_GROUP_ID`, `AUDD_DEFAULT_TIER_ID`. The code does not read them (the Backend does not receive webhooks; merchant groups and tiers come from AUDD through the provider sync).

### 3.2 Check what exists

Parameters 1–11 already exist, because the running Backend task definition references them and a task does not start with a missing parameter. What must be confirmed is that they hold the **production** values and not placeholders.

```bash
aws ssm get-parameters --region eu-west-2 --query 'InvalidParameters' --names \
  AUDD_CUSTOMER_API_KEY_PROD AUDD_API_KEY_PROD AUDD_USERNAME_PROD AUDD_PASSWORD_PROD \
  AUDD_TOTP_SECRET_PROD AUDD_COMPANY_ID_PROD AUDD_CERTIFICATE_PROD AUDD_PRIVATE_KEY_PROD \
  AUDD_CLIENT_KEY_PASSPHRASE_PROD FIAT_IDENTIFIERS_ENCRYPTION_KEY_PROD FIAT_BLIND_INDEX_KEY_PROD \
  SAHAL_API_KEY_PROD coins_manager_access_secret_prod REDIS_URL_PROD \
  /event-listener/prod/AUDD_DIGITAL_WEBHOOK_TOKEN
```

Expected: `[]`. Any name printed is missing. To see type, tier, version and last change without printing values:

```bash
aws ssm describe-parameters --region eu-west-2 \
  --parameter-filters "Key=Name,Option=BeginsWith,Values=AUDD_,FIAT_,/event-listener/prod/" \
  --query 'Parameters[].{name:Name,type:Type,tier:Tier,version:Version,modified:LastModifiedDate}' --output table
```

### 3.3 Create or overwrite a value

Text values (prompts for the value so it stays out of shell history):

```bash
read -rs VALUE && aws ssm put-parameter --region eu-west-2 --type SecureString --overwrite \
  --name AUDD_CUSTOMER_API_KEY_PROD --value "$VALUE" && unset VALUE
```

Certificate and key (base64 of the whole PEM, on one line; works on macOS and Linux):

```bash
base64 < client.crt | tr -d '\n' | wc -c          # size check, see below
aws ssm put-parameter --region eu-west-2 --type SecureString --overwrite \
  --name AUDD_CERTIFICATE_PROD --value "$(base64 < client.crt | tr -d '\n')"
aws ssm put-parameter --region eu-west-2 --type SecureString --overwrite \
  --name AUDD_PRIVATE_KEY_PROD --value "$(base64 < client.key | tr -d '\n')"
```

> **Size limit:** a Standard parameter holds at most 4 KB. A base64 value over 4096 characters (for example an RSA-4096 key or a certificate with its chain) needs `--tier Advanced`, or store the raw PEM instead (`--value file://client.key`), which the Backend also accepts and which is about a quarter smaller.

Encryption and blind-index keys: generate them **only** if the current values are placeholders **and** the fiat tables hold no data yet (check in [7.3](#73-confirm-there-is-no-fiat-data-yet)). Once AUDD is live, never change them.

```bash
aws ssm put-parameter --region eu-west-2 --type SecureString --overwrite \
  --name FIAT_IDENTIFIERS_ENCRYPTION_KEY_PROD --value "$(openssl rand -base64 32)"
aws ssm put-parameter --region eu-west-2 --type SecureString --overwrite \
  --name FIAT_BLIND_INDEX_KEY_PROD --value "$(openssl rand -base64 32)"
```

Webhook token (Section 6.2 has the full procedure):

```bash
read -rs AUDD_TOKEN && aws ssm put-parameter --region eu-west-2 \
  --name /event-listener/prod/AUDD_DIGITAL_WEBHOOK_TOKEN \
  --type SecureString --value "$AUDD_TOKEN" --overwrite && unset AUDD_TOKEN
```

### 3.4 Validate the values

Run on a trusted machine. Nothing below prints a secret.

```bash
ssm() { aws ssm get-parameter --region eu-west-2 --with-decryption --name "$1" --query Parameter.Value --output text; }

ssm FIAT_IDENTIFIERS_ENCRYPTION_KEY_PROD | base64 -d | wc -c   # must print 32
ssm FIAT_BLIND_INDEX_KEY_PROD | base64 -d | wc -c              # must print 32 or more
[ "$(ssm FIAT_IDENTIFIERS_ENCRYPTION_KEY_PROD)" != "$(ssm FIAT_BLIND_INDEX_KEY_PROD)" ] && echo "keys differ: OK"
```

Certificate, key and passphrase, decoded exactly as the Backend decodes them (`audd_transport.ts`). This fails with `key values mismatch` if the key does not belong to the certificate, and with `bad decrypt` if the passphrase is wrong:

```bash
AUDD_CERTIFICATE="$(ssm AUDD_CERTIFICATE_PROD)" AUDD_PRIVATE_KEY="$(ssm AUDD_PRIVATE_KEY_PROD)" \
AUDD_CLIENT_KEY_PASSPHRASE="$(ssm AUDD_CLIENT_KEY_PASSPHRASE_PROD)" node -e '
const tls = require("tls"), { X509Certificate } = require("crypto");
const pem = (v) => { v = v.trim(); return v.startsWith("-----BEGIN") ? Buffer.from(v.replace(/\\n/g, "\n")) : Buffer.from(v, "base64"); };
const cert = pem(process.env.AUDD_CERTIFICATE), key = pem(process.env.AUDD_PRIVATE_KEY);
tls.createSecureContext({ cert, key, passphrase: process.env.AUDD_CLIENT_KEY_PASSPHRASE || undefined, minVersion: "TLSv1.2" });
const x = new X509Certificate(cert);
console.log("OK: key matches certificate. Subject:", x.subject.replace(/\n/g, ", "), "| valid to:", x.validTo);'
```

Check that `valid to` is well in the future, and confirm with AUDD that this is the certificate registered for **production** (sandbox certificates are not accepted there).

The AUDD credentials themselves (1–6) can only be proven against AUDD. The provider sync in [9.9](#99-load-the-audd-catalogue-provider-sync-fiat-ops) calls both API families and is that proof.

> **ECS reads secrets only when a task starts.** Finish this section before runbook step 3. If a value is changed after the Backend or Consumer is enabled, force a new deployment of that service (`aws ecs update-service --region eu-west-2 --cluster mrhb-prod-ecs --service <service> --force-new-deployment`).

---

## 4. Environment variables and task definitions

No new environment variable is introduced. The only value that changes is `FIAT_ENABLED`, in two files. Everything else below is already in the production task definitions on `main`; it is listed so you can check it.

### 4.1 Backend (`task_definitions/prod/task_definition.json`, container `sahal-wallet-be-v2`)

| Variable | Prod value | Required | Note |
|---|---|---|---|
| **`FIAT_ENABLED`** | `false` → **`true`** | **Mandatory** | The switch (runbook step 4). |
| `AUDD_API_BASE_URL` | `https://api.mint.audd.digital` | **Mandatory** | Production host. Sandbox is `https://api.sandbox.audd.digital`. |
| `AUDD_MTLS_REQUIRED` | `true` | **Mandatory** | Never `false` in production. Any value other than `false` means required. |
| `AUDD_API_TIMEOUT_MS` | `30000` | Mandatory (in place) | One AUDD request. |
| `AUDD_CONNECT_ATTEMPT_TIMEOUT_MS` | `3000` | Mandatory (in place) | Per TCP connection attempt. AUDD is in Sydney; Node's 250 ms default makes calls fail at random. |
| `AUDD_BANK_PROVIDER_TYPE` | `BANKING_CIRCLE` | Mandatory (in place) | Bank behind the virtual accounts. |
| `AUDD_CA_BUNDLE` | empty | Optional | Only if AUDD ever issues from a private CA. |
| `FIAT_CRONS_ENABLED` | `true` | **Mandatory** | Without it no sweeper, provisioning, KYC sync, reconciliation or burn payout runs. |
| `FIAT_SCHEDULER_MAX_CONCURRENT_JOBS` | `2` | Mandatory (in place) | Keep below `MAX_POOL_SIZE` (`10`). |
| `FIAT_BENEFICIARY_COOLDOWN_HOURS` | `0` | **Decision D1** | Must equal the Consumer's value. |
| `FIAT_SWEEPER_STALE_MINUTES` | `15` | In place | |
| `FIAT_MINT_QUOTE_TTL_SECONDS` / `FIAT_BURN_QUOTE_TTL_SECONDS` | `90` / `3600` | In place | |
| `FIAT_WALLET_REGISTRATION_BATCH` / `FIAT_WALLET_STATUS_REFRESH_BATCH` / `FIAT_WALLET_REGISTRATION_MAX_ATTEMPTS` | `50` / `100` / `5` | In place | |
| `FIAT_SYNC_MAX_PAGES_PER_PASS` / `FIAT_SYNC_ACCOUNTS_PER_PASS` / `FIAT_SYNC_LEASE_MS` | `20` / `50` / `600000` | In place | |
| `FIAT_MINIMUM_WHOLE_UNITS` | `1` | In place | Smallest mint, burn or withdrawal: 1 AUD / 1 AUDD. |
| `FIAT_USD_PRICE_CACHE_SECONDS` | `300` | In place | AUD→USD rate cache. |
| `DB_CONNECTION_TIMEOUT_MS` / `ADMIN_AUTH_TIMEOUT_MS` | `60000` / `10000` | In place | Shared settings the fiat routes rely on. |
| SSM `AUDD_*`, `FIAT_IDENTIFIERS_ENCRYPTION_KEY`, `FIAT_BLIND_INDEX_KEY` | Section 3 | **Mandatory** | |

Existing, non-fiat values AUDD depends on (no change): `NODE_ENV=production` (selects `ETHEREUM_MAINNET` as the default AUDD network), `ADMIN_URL=https://api.mrhb.network`, `SHARIAH_APIS_BASE_URL=https://shariah.mrhb.network`, `MORALIS_STREAMS_BASE_URL=http://streams-consumer.mrhb-prod.internal:4000` (the Backend calls the Consumer's `/cache/fiat/audd-provider` there after a config change), `REDIS_REQUIRED=true`.

Optional, not in the task definition, code defaults apply: `AUDD_IP_FAMILY` (unset; set `4` only if AUDD calls time out because the IPv6 route drops packets), `USER_ASSETS_FIAT_TIMEOUT_MS` (`10000`), `USER_ASSETS_CRYPTO_TIMEOUT_MS` (`25000`) and the other `FIAT_*` tunables listed in `.env.example`. Do not add them for this deployment.

### 4.2 Consumer (`task_definitions/prod/task_definition_moralis_streams.json`, container `moralis-streams-consumer`)

| Variable | Prod value | Required | Note |
|---|---|---|---|
| **`FIAT_ENABLED`** | `false` → **`true`** | **Mandatory** | The switch (runbook step 6). |
| `AUDD_DIGITAL_STREAMS_SQS_URL` | `https://sqs.eu-west-2.amazonaws.com/293923300115/audd-digital-event-listener-prod-audd-digital-events-queue.fifo` | **Mandatory** | The relay's queue. |
| `AWS_SQS_REGION` | `eu-west-2` | **Mandatory** | |
| `SAHAL_WALLET_BE_BASE_URL` | `https://api-sahal.mrhb.network` | **Mandatory** | Backend for `/fiat/internal/*` (provider account and beneficiary status). |
| `FIAT_BENEFICIARY_COOLDOWN_HOURS` | `0` | **Decision D1** | Same value as the Backend. |
| `MAX_NUMBER_OF_MESSAGES` | `10` | In place | SQS batch size (shared with the other queues). |
| SSM `FIAT_BLIND_INDEX_KEY` | `FIAT_BLIND_INDEX_KEY_PROD` | **Mandatory** | Same parameter as the Backend. Used only when deposit sender checks are switched on in code (`FIAT_DEPOSIT_COUNTERPARTY_RULE_ENFORCED`, currently `false`, so every sender is credited). If the checks are switched on with a different or blank key, no sender matches and deposits are held in suspense. |
| SSM `SAHAL_API_KEY` | `SAHAL_API_KEY_PROD` | **Mandatory** | |

### 4.3 Webhook relay (`audd-digital-event-listener/serverless.yml`, no edit)

`AUDD_DIGITAL_EVENTS_QUEUE` and `AUDD_DIGITAL_DEAD_LETTER_QUEUE` (resolved by the stack), `AUDD_DIGITAL_MESSAGE_ID=191`, `AUDD_DIGITAL_DLQ_MESSAGE_ID=192`, `AUDD_DIGITAL_WEBHOOK_TOKEN_PARAM=/event-listener/prod/AUDD_DIGITAL_WEBHOOK_TOKEN`, `reservedConcurrency: 10`.

*Optional:* the relay's README asks to confirm the message IDs `191`/`192` against wherever the team tracks listener message IDs before the first prod deploy.

### 4.4 Coin Manager (no change)

`GET /fiat/price` on the API marks a rate stale after `FIAT_PRICE_STALE_AFTER_MINUTES` (default `180`). Nothing to deploy.

### 4.5 Check the live task definitions

```bash
show_td() {   # $1 = ECS service, $2 = container name
  TD=$(aws ecs describe-services --region eu-west-2 --cluster mrhb-prod-ecs --services "$1" \
       --query 'services[0].taskDefinition' --output text)
  echo "$TD"
  aws ecs describe-task-definition --region eu-west-2 --task-definition "$TD" --output json \
    --query "taskDefinition.containerDefinitions[?name=='$2'] | [0].{image: image, env: environment[?starts_with(name,'FIAT_') || starts_with(name,'AUDD_')].[name, value]}"
}
show_td sahal-wallet-be-v2-svc sahal-wallet-be-v2
show_td moralis-streams-consumer-svc moralis-streams-consumer
```

**Save both task-definition ARNs it prints.** They are the rollback targets in Section 12.

---

## 5. AUDD production API (third party)

### 5.1 Endpoints and authentication

| Item | Production value |
|---|---|
| Host | `https://api.mint.audd.digital` (`AUDD_API_BASE_URL`) |
| Transport | **mTLS on every call** with the client certificate from SSM; TLS 1.2 or later; AUDD's server certificate is always verified. Calls must leave from an allow-listed IP. |
| Customer API auth | `POST /customer/auth/token` with header `X-API-Key: <AUDD_CUSTOMER_API_KEY>` → short-lived access token. |
| Customer API calls | `/customer/customers`, `/customer/customers/:customerId`, `/customer/customers/:customerId/assignment`, `/customer/customers/:customerId/kyc`, `/customer/groups`, `/customer/groups/:groupId/tiers` |
| Mint API auth | `POST /mfa/login` with header `Authorization: <AUDD_API_KEY>` and body `{username, password, mfaCode}` (TOTP from `AUDD_TOTP_SECRET`); `POST /login/jwt/refresh` to refresh. The JWT lasts 5 minutes and the refresh token 15 minutes; the Backend renews them on its own. |
| Mint API calls | `/networks`, `/assets`, `/bank-accounts` (and `/:id`, `/withdraw`, `/:id/balance-records`), `/wallets/external`, `/wallets/:walletId`, `/wallets/:walletId/sync`, `/trades/buy`, `/trades/sell`, `/trades/burn-wallet/:assetId`, `/transactions`, `/transactions/:transactionId` |
| Network | `ETHEREUM_MAINNET` |
| Bank provider | `BANKING_CIRCLE` |
| Webhooks | AUDD → relay URL ([6.4](#64-get-the-webhook-url)) with `Authorization: Secret <token>` or `X-API-KEY: <token>`. AUDD retries a non-2xx answer up to 10 times with backoff. |

> **Auth lockout:** the Backend's AUDD client is written around AUDD's limit of **20 authentication failures in 5 minutes**, after which the whole deployment is locked out. With wrong credentials every task keeps failing; fix the SSM value and redeploy rather than repeatedly restarting tasks.

### 5.2 Egress IP allow-list

Only the Backend calls AUDD. Its tasks run in `awsvpc` mode, so their outbound IP is the NAT gateway of their subnets. Find it:

```bash
aws ecs describe-services --region eu-west-2 --cluster mrhb-prod-ecs --services sahal-wallet-be-v2-svc \
  --query 'services[0].networkConfiguration.awsvpcConfiguration'
# for each subnet ID printed:
aws ec2 describe-route-tables --region eu-west-2 --filters Name=association.subnet-id,Values=<subnet-id> \
  --query 'RouteTables[].Routes[?DestinationCidrBlock==`0.0.0.0/0`].NatGatewayId' --output text
aws ec2 describe-nat-gateways --region eu-west-2 --nat-gateway-ids <nat-gateway-id> \
  --query 'NatGateways[].NatGatewayAddresses[].PublicIp' --output text
```

- A subnet with no explicit route-table association uses the VPC's main route table; look that one up instead.
- If `assignPublicIp` is `ENABLED` and there is no NAT gateway, the IP changes with every task and cannot be allow-listed. Move the service behind a NAT gateway with an Elastic IP first.
- If ECS Exec is enabled on the service, the real egress IP can be read from inside a task: `node -e "require('https').get('https://checkip.amazonaws.com', r => r.pipe(process.stdout))"`.

Send every NAT IP (one per AZ the service uses) to AUDD for the production allow-list.

---

## 6. Webhook relay

### 6.1 Is it deployed?

```bash
aws cloudformation describe-stacks --region eu-west-2 --stack-name audd-digital-event-listener-prod \
  --query 'Stacks[0].{status:StackStatus,updated:LastUpdatedTime}'
aws sqs get-queue-url --region eu-west-2 --queue-name audd-digital-event-listener-prod-audd-digital-events-queue.fifo
```

If the stack exists with `CREATE_COMPLETE` or `UPDATE_COMPLETE` and the queue URL matches the Consumer's `AUDD_DIGITAL_STREAMS_SQS_URL`, go to 6.2 and skip the deploy in 6.3 unless the relay code on `main` is newer than the stack.

### 6.2 Webhook token

1. Get the production token: issued by AUDD, or generated by us (`openssl rand -base64 32`) and registered with AUDD, whichever AUDD's process supports. Never reuse a value from staging or development, from a config file, or from git history (an older token was committed to the relay repository and must be treated as compromised).
2. Store it **before** deploying the relay (command in [3.3](#33-create-or-overwrite-a-value)). If the parameter is missing, the relay answers `500` and AUDD keeps retrying; if it holds no usable token, the relay answers `401` to everything.
3. The relay caches the value for 5 minutes. A change needs no redeploy.

### 6.3 Deploy (only if needed)

From a checkout of `event-listener-serverless` on `main`:

```bash
cd audd-digital-event-listener
serverless deploy --stage prod
```

This deploys only `audd-digital-event-listener`; no other listener is touched. The stack contains:
- HTTP API route `POST /prod/audd-digital/events`;
- Lambda `audd-digital-event-listener-prod-auddDigitalEvents` (Node.js 16 runtime, reserved concurrency 10);
- IAM role `audd-digital-event-listener-serverless-prod-eu-west-2-role`: `sqs:SendMessage` and `sqs:GetQueueUrl` on both queues, `ssm:GetParameter` on `/event-listener/prod/AUDD_DIGITAL_WEBHOOK_TOKEN` only;
- FIFO queues `audd-digital-event-listener-prod-audd-digital-events-queue.fifo` and `audd-digital-event-listener-prod-audd-digital-dead-letter-queue.fifo` (content-based deduplication, 14-day retention, 170 s visibility timeout).

Redeploying an existing stack leaves the queues and their messages in place.

### 6.4 Get the webhook URL

```bash
cd audd-digital-event-listener && serverless info --stage prod
# or
aws apigatewayv2 get-apis --region eu-west-2 \
  --query "Items[?Name=='audd-digital-event-listener-prod'].ApiEndpoint" --output text
```

The webhook URL is `<ApiEndpoint>/prod/audd-digital/events`, for example `https://xxxxxxxxxx.execute-api.eu-west-2.amazonaws.com/prod/audd-digital/events`.

### 6.5 Test the relay

Use only these two requests. **Do not send DEPOSIT, WITHDRAWAL or other real-looking payloads to the production queue**; the Consumer would apply them.

```bash
URL='<webhook URL from 6.4>'

# 1. Wrong token: expect HTTP 401, nothing queued
curl -s -o /dev/null -w '%{http_code}\n' -X POST "$URL" -H 'X-API-KEY: wrong' -H 'content-type: application/json' -d '{}'

# 2. Right token, harmless body without transType: expect HTTP 200
read -rs AUDD_TOKEN
curl -s -w '\n%{http_code}\n' -X POST "$URL" -H "X-API-KEY: $AUDD_TOKEN" -H 'content-type: application/json' \
  -d '{"relayCheck": true}'
unset AUDD_TOKEN

aws sqs get-queue-attributes --region eu-west-2 \
  --queue-url https://sqs.eu-west-2.amazonaws.com/293923300115/audd-digital-event-listener-prod-audd-digital-events-queue.fifo \
  --attribute-names ApproximateNumberOfMessages ApproximateNumberOfMessagesNotVisible
```

Request 2 leaves one message in the queue. Once the Consumer is enabled it drops it and logs `AUDD event with no transType, skipping`.

### 6.6 Register the webhook with AUDD

Give AUDD:
- the URL from 6.4;
- the token from 6.2;
- the event types. The Consumer handles `DEPOSIT`, `WITHDRAWAL`, `BANK_ACCOUNT_UPDATE`, `MINT`, `BURN` and `KYC_UPDATE`. Subscribe to `DEPOSIT`, `WITHDRAWAL` and `BANK_ACCOUNT_UPDATE` (**mandatory**), and to `MINT`, `BURN` and `KYC_UPDATE` where AUDD offers them (recommended; without them the Backend still learns the outcome from its own sweeper and the hourly KYC poll, only later).

Registering the webhook before the Consumer is enabled is safe: events wait in the queue (14-day retention).

### 6.7 IAM for the Consumer

The Consumer task role `arn:aws:iam::293923300115:role/mrhb-prod-ecs-ecsTaskExecutionRole` must be able to read and delete messages on the AUDD queue:

```bash
aws iam simulate-principal-policy \
  --policy-source-arn arn:aws:iam::293923300115:role/mrhb-prod-ecs-ecsTaskExecutionRole \
  --action-names sqs:ReceiveMessage sqs:DeleteMessage \
  --resource-arns arn:aws:sqs:eu-west-2:293923300115:audd-digital-event-listener-prod-audd-digital-events-queue.fifo \
  --query 'EvaluationResults[].{action:EvalActionName,decision:EvalDecision}'
```

Both must be `allowed`. If not, add this statement to the role:

```json
{
  "Effect": "Allow",
  "Action": ["sqs:ReceiveMessage", "sqs:DeleteMessage"],
  "Resource": "arn:aws:sqs:eu-west-2:293923300115:audd-digital-event-listener-prod-audd-digital-events-queue.fifo"
}
```

No other IAM change is needed: the Backend calls AUDD over HTTPS, and the execution role `ecsTaskExecutionRole` already reads the SSM parameters (add `kms:Decrypt` only if a parameter is moved to a customer-managed KMS key).

---

## 7. Database

> **Migrations are run by hand.** No service runs migrations on start (`synchronize: false`, no `migrationsRun`). This section is mostly read-only checks; run a write only where a check fails, and only after the RDS snapshot exists.

The fiat schema is defined by the entities in `sahal_wallet_be/src/fiat/entities` and `src/user/entities/user_kyc.entity.ts`. The Consumer reads and writes the same tables in `sahal_db`; it never changes the schema. `coins_manager_db` needs nothing for AUDD.

### 7.1 Snapshot

```bash
aws rds create-db-snapshot --region eu-west-2 \
  --db-instance-identifier <sahal_db instance identifier> \
  --db-snapshot-identifier sahal-db-before-audd-$(date +%Y%m%d%H%M)
```

### 7.2 Schema checks (read only, `sahal_db`)

```sql
-- 1. expect 32: the AUDD tables
SELECT count(*) FROM information_schema.tables
WHERE table_schema = 'public'
  AND (table_name LIKE 'fiat\_%'
       OR table_name IN ('account_scheme','bank_beneficiary','kyc_verification_session','user_provider_profile'));

-- 2. expect 9 rows: user_kyc columns used by AUDD KYC
SELECT column_name FROM information_schema.columns
WHERE table_name = 'user_kyc' AND column_name IN
  ('middle_name','verified_legal_name','dob','nationality','address','phone_number','document_type','document_ref','tier');

-- 3. expect 1 row: GIN index used for AUDD BANK_ACCOUNT_UPDATE webhooks (not generated by TypeORM)
SELECT indexname FROM pg_indexes WHERE indexname = 'idx_bank_beneficiary_provider_refs_gin';

-- 4. expect MINT, BURN (transaction_history_type_enum) and PROVIDER_EVENT (transaction_history_tx_source_enum)
SELECT t.typname, e.enumlabel FROM pg_enum e JOIN pg_type t ON t.oid = e.enumtypid
WHERE t.typname IN ('transaction_history_type_enum','transaction_history_tx_source_enum')
  AND e.enumlabel IN ('MINT','BURN','PROVIDER_EVENT');

-- 5. expect 0 rows: no invalid index
SELECT indexrelid::regclass FROM pg_index WHERE NOT indisvalid;
```

The 32 tables: `account_scheme`, `bank_beneficiary`, `kyc_verification_session`, `user_provider_profile` and `fiat_account`, `fiat_admin_action`, `fiat_currency`, `fiat_deposit`, `fiat_deposit_rail`, `fiat_holding_policy`, `fiat_idempotency_key`, `fiat_internal_transfer`, `fiat_ledger_entry`, `fiat_limit_policy`, `fiat_limit_usage`, `fiat_merchant_group`, `fiat_merchant_tier`, `fiat_order`, `fiat_provider`, `fiat_provider_capability`, `fiat_provider_event`, `fiat_provider_ledger_record`, `fiat_provider_licence`, `fiat_provider_request_log`, `fiat_provider_sync_cursor`, `fiat_quote`, `fiat_reconciliation_break`, `fiat_reconciliation_run`, `fiat_token_mapping`, `fiat_transaction`, `fiat_wallet_registration`, `fiat_withdrawal`.

**Definitive check (recommended):** compare every entity with the production schema. It only reads the schema.

```bash
# in sahal_wallet_be, on main, after npm ci; DB_* only in config/production.env, never in .env
NODE_ENV=production node -e "require('dotenv').config();require('dotenv').config({path:'config/production.env'});console.log(process.env.DB_HOST, process.env.DB_NAME)"
# must print the production RDS host and sahal_db
NODE_ENV=production npm run migration:generate
```

- `No changes in database schema were found - cannot generate a migration.` → the schema matches. This is the expected result. (The command exits with an error code in this case; that is normal.)
- A file under `src/migration/` → see 7.5. Do not run it without reviewing it. Remove it afterwards with `npm run migration:exit` if you do not run it.

### 7.3 Confirm there is no fiat data yet

```sql
SELECT (SELECT count(*) FROM fiat_provider)       AS providers,
       (SELECT count(*) FROM fiat_currency)       AS currencies,
       (SELECT count(*) FROM fiat_account)        AS accounts,
       (SELECT count(*) FROM bank_beneficiary)    AS beneficiaries,
       (SELECT count(*) FROM fiat_deposit_rail)   AS deposit_rails,
       (SELECT count(*) FROM fiat_provider_event) AS provider_events;
```

Expected before the first enable: all `0`.
- `beneficiaries` and `deposit_rails` must be `0` if you intend to (re)generate `FIAT_IDENTIFIERS_ENCRYPTION_KEY_PROD` or `FIAT_BLIND_INDEX_KEY_PROD`.
- If `providers` or `currencies` is not `0`, a row already exists: update it with `PUT` in Section 9 instead of creating it (`POST` returns a conflict for an existing `providerKey` or `code`).

### 7.4 Reference data

`sahal_db`:

```sql
-- AUDD on Ethereum mainnet: expect 1 row, block_chain = '60' (Ethereum), chain_id = '1', is_enabled = true
SELECT id, name, symbol, address, block_chain, chain_id, decimals, is_enabled
FROM supported_tokens WHERE upper(symbol) = 'AUDD';

-- Australia: expect 1 row
SELECT id, iso_code2 FROM country WHERE iso_code2 = 'AU';
```

- `address` must be AUDD's Ethereum mainnet contract (confirm with AUDD) and `decimals` the contract's decimals: the Backend checks burns on chain against them.
- If the AUDD row is missing, add AUDD the same way as any other token: approved as a Shariah token in the Coin Manager, which writes it to `supported_tokens` (Backend `POST /supported/tokens/upsert`, or `POST /supported/tokens/sync` from the admin panel). Do not insert it by hand.
- Note both `id` values: `supportedTokenId` and `countryId` in Section 9.

`coins_manager_db`:

```sql
-- expect 1 row, updated_at within the last 3 hours
SELECT symbol, price_in_usd, updated_at FROM fiat WHERE symbol = 'aud';
```

The same rate through the API the Backend uses:

```bash
read -rs CCM_KEY   # value of coins_manager_access_secret_prod
curl -sS 'https://shariah.mrhb.network/fiat/price?currency=AUD' -H "authorization: $CCM_KEY"; echo
# expect AUD with isStale: false, and AUD not listed under unsupported
```

### 7.5 Only if a check in 7.2 fails

Run from `sahal_wallet_be` on `main`, with the target check from 7.2 printing the production host.

**Tables or columns missing:**

```bash
NODE_ENV=production npm run migration:generate   # creates src/migration/<timestamp>-file.ts
# review the file (rules below), then:
NODE_ENV=production npm run migration:run        # runs it and then removes src/migration
```

Review rules:
- Keep only statements on the 32 tables in 7.2, the 9 `user_kyc` columns, and their own enum types, indexes and foreign keys.
- Remove anything on any other table or enum type. If such statements appear, **stop** and pass the file to the Backend team: running them would change live, unrelated features.
- Never commit anything under `src/migration/` or `config/production.env`.

**GIN index missing** (outside a transaction block):

```sql
CREATE INDEX CONCURRENTLY IF NOT EXISTS "idx_bank_beneficiary_provider_refs_gin"
  ON "bank_beneficiary" USING GIN ("provider_refs" jsonb_path_ops);
```

**Enum values missing** (outside a transaction block; safe while the current code runs):

```sql
ALTER TYPE "transaction_history_type_enum"      ADD VALUE IF NOT EXISTS 'MINT';
ALTER TYPE "transaction_history_type_enum"      ADD VALUE IF NOT EXISTS 'BURN';
ALTER TYPE "transaction_history_tx_source_enum" ADD VALUE IF NOT EXISTS 'PROVIDER_EVENT';
```

**A `CONCURRENTLY` statement failed:** it leaves an invalid index. Find it with query 5 in 7.2, drop it with `DROP INDEX CONCURRENTLY <name>;`, fix the cause, and run the statement again.

Run the checks in 7.2 again afterwards.

### 7.6 Data written during this deployment

- Configuration rows, through the admin API (Section 9): `fiat_currency`, `account_scheme`, `fiat_provider`, `fiat_provider_licence`, `fiat_provider_capability`, `fiat_token_mapping`, optional `fiat_limit_policy`, `fiat_holding_policy`. Every call is recorded in `fiat_admin_action`.
- Rows the provider sync fills from AUDD: `fiat_merchant_group`, `fiat_merchant_tier`, `fiat_token_mapping.provider_asset_ref`.
- One manual SQL step: `fiat_merchant_tier.tier` ([9.10](#910-map-audd-tiers-to-our-tiers-sql)).

Nothing is deleted.

---

## 8. Deployment runbook (in order)

Do not start a step until the check in the right-hand column passes. Steps 3 to 6 are done in one session.

| Step | Action | Check before moving on |
|---|---|---|
| 1 | **Prepare (no production impact, can be done days before):** Section 2 prerequisites; SSM values (Section 3); relay deployed, tested and registered with AUDD (Section 6); Consumer IAM (6.7); egress IPs allow-listed (5.2); database checks (7.2–7.4). | All mandatory items ticked; 3.4 checks pass; 7.2 checks return the expected results |
| 2 | **Confirm the starting state.** Run [4.5](#45-check-the-live-task-definitions) and save both task-definition ARNs. Compare each image tag with `main`: `git -C sahal_wallet_be rev-parse --short=7 origin/main` and `git -C sahal-transactions-consumer rev-parse --short=7 origin/main`. | Both services show `FIAT_ENABLED=false`; each image tag ends with the 7-character SHA of its repository's `main` |
| 3 | **RDS snapshot** of `sahal_db` (7.1). | Snapshot status `available` |
| 4 | **Enable the Backend:** `FIAT_ENABLED=true` on `sahal-wallet-be-v2-svc` ([8.1](#81-how-to-switch-fiat_enabled)). Wait for the rollout. | 4.5 shows `FIAT_ENABLED=true` and the same image as before; `GET https://api-sahal.mrhb.network/` answers; no errors at start in the logs; `GET /user/token` works; `POST /user/assets` returns `fiat` with `accounts: []`; `GET /admin/fiat/config/currencies` with a FIAT-ADMIN token returns `200` (the module is loaded) |
| 5 | **Configure AUDD:** Section 9, steps 9.1–9.11. | 9.9 sync has no `unresolved` mapping; `provider_asset_ref` is filled; every active tier has `tier` set (9.10); 9.11 summary is as expected |
| 6 | **Enable the Consumer:** `FIAT_ENABLED=true` on `moralis-streams-consumer-svc` ([8.1](#81-how-to-switch-fiat_enabled)). Wait for the rollout. | Log `AUDD.Digital reference data primed: provider #<id>, currency AUD (2 minor units)`; no SQS `AccessDenied`; the relay test message from 6.5 is consumed (queue depth `0`); Moralis stream events (history, notifications) still processed |
| 7 | **Smoke test** with the internal Australian user ([10.2](#102-smoke-test)). | Every item passes |
| 8 | **Go live:** announce; then ramp the holding policy over the agreed days (`PUT /admin/fiat/config/holding/policies`: `OFF` → `SHADOW` → `NOTIFY_ONLY` → `ENFORCE`). | Monitoring (10.4) clean for 24 hours |
| 9 | **Keep the repositories in line** (if Option B in 8.1 was used): merge the `FIAT_ENABLED` change into `main` of both repositories, then bring `main` back into `staging` and `develop`. | Task definition files on `main` say `"true"` |

Between steps 4 and 6 nothing is lost: any AUDD webhook waits in SQS, and account provisioning and KYC verdicts are picked up by the Backend's own jobs.

### 8.1 How to switch `FIAT_ENABLED`

Both options start a rolling deployment of one service. ECS keeps the old tasks serving until the new ones are healthy. Neither option changes the application code.

**Option A (recommended): through the repository.** The task definition file stays the source of truth, so a later merge to `main` cannot switch AUDD off by accident.

1. Branch from `main` (not from `staging`, which may hold unreleased work):

   ```bash
   git fetch origin && git switch -c audd-prod-enable origin/main
   ```

2. Change one line, `"value": "false"` → `"value": "true"` under `"name": "FIAT_ENABLED"`:
   - Backend: `task_definitions/prod/task_definition.json`
   - Consumer: `task_definitions/prod/task_definition_moralis_streams.json`

3. `git diff` must show exactly that one line. Open a PR to `main` with only this change.
4. Merging runs the `Deploy to Amazon ECS` workflow: job `sahal-wallet-be-v2-prod-deploy` (Backend) or `moralis-streams-consumer-prod-deploy` (Consumer). It builds an image from `main` (the code already running), renders the prod task definition and waits for the service to be stable.
5. Do the Backend PR at runbook step 4 and the Consumer PR at step 6, not together.

**Option B: register a new task-definition revision by hand.** Same image as now, only `FIAT_ENABLED` changes, no build. Afterwards the repository files must be changed too (runbook step 9), or the next merge to `main` switches AUDD off again.

```bash
set_fiat_enabled() {   # $1 = ECS service, $2 = container name, $3 = true | false
  local td out new
  td=$(aws ecs describe-services --region eu-west-2 --cluster mrhb-prod-ecs --services "$1" \
       --query 'services[0].taskDefinition' --output text)
  echo "current: $td"
  out="./$1-fiat-$3.json"
  aws ecs describe-task-definition --region eu-west-2 --task-definition "$td" --query taskDefinition \
  | jq --arg c "$2" --arg v "$3" '
      (.containerDefinitions[] | select(.name == $c) | .environment[] | select(.name == "FIAT_ENABLED") | .value) = $v
      | del(.taskDefinitionArn, .revision, .status, .requiresAttributes, .compatibilities,
            .registeredAt, .registeredBy, .deregisteredAt)' > "$out"
  jq -e --arg c "$2" --arg v "$3" \
    'any(.containerDefinitions[] | select(.name == $c) | .environment[]; .name == "FIAT_ENABLED" and .value == $v)' \
    "$out" >/dev/null || { echo "FIAT_ENABLED not found in $2"; return 1; }
  new=$(aws ecs register-task-definition --region eu-west-2 --cli-input-json "file://$out" \
        --query 'taskDefinition.taskDefinitionArn' --output text)
  echo "new: $new"
  aws ecs update-service --region eu-west-2 --cluster mrhb-prod-ecs --service "$1" --task-definition "$new" >/dev/null
  aws ecs wait services-stable --region eu-west-2 --cluster mrhb-prod-ecs --services "$1"
}

set_fiat_enabled sahal-wallet-be-v2-svc sahal-wallet-be-v2 true                 # runbook step 4
set_fiat_enabled moralis-streams-consumer-svc moralis-streams-consumer true     # runbook step 6
```

Watch a rollout:

```bash
aws ecs describe-services --region eu-west-2 --cluster mrhb-prod-ecs \
  --services sahal-wallet-be-v2-svc moralis-streams-consumer-svc \
  --query 'services[].{svc:serviceName,running:runningCount,desired:desiredCount,rollout:deployments[0].rolloutState,td:taskDefinition}'
```

---

## 9. Configure AUDD through the admin API

Rules for every call:
- Header `authorization: <admin token>`, exactly as the admin panel sends it. The Backend checks it with the admin service. `/admin/fiat/config/*` needs **FIAT-ADMIN**; `/admin/fiat/ops/*` needs **FIAT-OPS**.
- Every write needs a `reason` of 3–500 characters (it is stored in `fiat_admin_action`).
- Amounts are **minor units (cents) as strings**: `"100"` is A$1.00.
- IDs come from the previous responses (`data.id`) or from SQL (`SELECT id, code FROM fiat_currency;` and so on).
- A `PUT` replaces each field it sends. For `config` on the provider this means the **whole object**: always send every key.
- The template values come from `sahal_wallet_be/seeds/fiat/fiat.data.json` (the seed script itself refuses to run with `NODE_ENV=production`). Replace every `<...>`.

Helpers:

```bash
BE=https://api-sahal.mrhb.network
read -rs ADMIN_TOKEN   # FIAT-ADMIN token
api_get()  { curl -sS "$BE$1" -H "authorization: $ADMIN_TOKEN"; echo; }
api_send() { curl -sS -X "$1" "$BE$2" -H "authorization: $ADMIN_TOKEN" -H 'content-type: application/json' -d "$3"; echo; }
```

| Step | Call | Required |
|---|---|---|
| 9.1 | `POST /admin/fiat/config/currencies` | **Mandatory** |
| 9.2 | `POST /admin/fiat/config/account/schemes` | **Mandatory** |
| 9.3 | `POST /admin/fiat/config/providers` | **Mandatory** |
| 9.4 | `POST /admin/fiat/config/provider/licences` | **Mandatory** |
| 9.5 | `POST /admin/fiat/config/provider/capabilities` × 5 | **Mandatory** |
| 9.6 | `POST /admin/fiat/config/token/mappings` | **Mandatory** |
| 9.7 | `POST /admin/fiat/config/limit/policies` | Optional (D5) |
| 9.8 | `POST /admin/fiat/config/holding/policies` | Optional, recommended (D6) |
| 9.9 | `POST /admin/fiat/ops/providers/sync` (FIAT-OPS) | **Mandatory** |
| 9.10 | SQL: `fiat_merchant_tier.tier` | **Mandatory** |
| 9.11 | Summary check | **Mandatory** |

### 9.1 Currency

```bash
api_send POST /admin/fiat/config/currencies '{
  "code": "AUD", "name": "Australian Dollar", "minorUnits": 2, "symbol": "A$",
  "limitTimezone": "Australia/Sydney", "isEnabled": true,
  "reason": "Enable AUDD in production: AUD currency"
}'
```

### 9.2 Account scheme

`countryId` is the Australia `id` from 7.4.

```bash
api_send POST /admin/fiat/config/account/schemes '{
  "code": "AU_BSB", "name": "Australian BSB and account number", "schemeType": "ACCOUNT_NUMBER",
  "identifierShape": {
    "type": "object", "required": ["bsb", "accountNumber"],
    "properties": {
      "bsb": { "type": "string", "pattern": "^[0-9]{3}-?[0-9]{3}$" },
      "accountNumber": { "type": "string", "pattern": "^[0-9]{6,10}$" }
    }
  },
  "normalizationRules": { "stripChars": [" "] },
  "settlementNetworks": ["NPP", "DE"],
  "countryId": <AU country id>, "isEnabled": true,
  "reason": "Enable AUDD in production: AU BSB scheme"
}'
```

### 9.3 Provider

```bash
api_send POST /admin/fiat/config/providers '{
  "providerKey": "AUDD_DIGITAL", "name": "audd.digital", "status": "ACTIVE",
  "webhookSecretEnvKey": "AUDD_WEBHOOK_SECRET", "supportsBookTransfer": false, "kycMode": "HYBRID",
  "config": {
    "environment": "production",
    "withdrawalReviewThreshold": { "AUD": "<cents, decision D2>", "DEFAULT": "<cents, decision D2>" },
    "platformLimitsEnabled": false,
    "kycSchema": { "estimatedMinutes": 5, "documents": [] }
  },
  "reason": "Enable AUDD in production: provider"
}'
```

| Field | Meaning |
|---|---|
| `status` | Must be `ACTIVE`: the provider sync (9.9) only syncs active providers. `PAUSED` stops new operations (Section 12). |
| `webhookSecretEnvKey` | Required by the API, but only a label: the Backend does not receive webhooks. No such variable or parameter is needed. |
| `config.withdrawalReviewThreshold` | Per currency, in cents. A withdrawal at or above it waits in `GET /admin/fiat/ops/withdrawals` for FIAT-OPS. The template's `100000000` (A$1,000,000) means almost nothing is reviewed. |
| `config.platformLimitsEnabled` | `false`: this platform's `fiat_limit_policy` caps are not applied to AUDD. Omitted or `true`: they are (9.7). |
| `config.kycSchema` | `estimatedMinutes` and `documents` shown in the KYC requirements. |
| `config.companyProfile` | Optional: `{"companyType": ..., "companyBusinessName": ...}`. Without it customers are registered as `INDIVIDUAL`. |
| `config.environment` | Informational only. |

Do **not** add `config.tiers.tierMap` or `config.kycSchema.requiredTier`: the code no longer reads them. Tiers are mapped in 9.10.

Creating or editing this row (and the currency) makes the Backend tell the Consumer to reload it (`GET <MORALIS_STREAMS_BASE_URL>/cache/fiat/audd-provider`). While the Consumer still has fiat off, that call fails harmlessly.

### 9.4 Provider licence

Values from compliance (D3). The template has `ADI`, `APRA`, `2024-01-01`; use the real ones. `licenceType` is one of `BANK`, `ADI`, `EMI`, `PI`, `MSB`, `ISSUER`, `OTHER`.

```bash
api_send POST /admin/fiat/config/provider/licences '{
  "providerId": <provider id>, "countryId": <AU country id>,
  "licenceType": "<type>", "regulator": "<regulator>", "licenceRef": "<register reference>",
  "validFrom": "<YYYY-MM-DD>", "isPrimary": true,
  "reason": "Enable AUDD in production: AU licence"
}'
```

The licence is what makes the provider serve Australian users: capabilities without a `countryId` apply to every country the provider is licensed in.

### 9.5 Capabilities (5 requests)

```bash
P=<provider id>; C=<AUD currency id>; S=<AU_BSB scheme id>
for op in ACCOUNT_ISSUANCE:ANY DEPOSIT:REGISTERED_SELF WITHDRAW:REGISTERED_SELF; do
  api_send POST /admin/fiat/config/provider/capabilities "{
    \"providerId\": $P, \"currencyId\": $C, \"accountSchemeId\": $S,
    \"product\": \"FIAT_COLLECTION\", \"operation\": \"${op%%:*}\", \"counterpartyRule\": \"${op##*:}\",
    \"priority\": 1, \"isEnabled\": true, \"reason\": \"Enable AUDD in production: ${op%%:*}\" }"
done
api_send POST /admin/fiat/config/provider/capabilities "{
  \"providerId\": $P, \"currencyId\": $C, \"product\": \"TOKEN_ISSUANCE\", \"operation\": \"MINT\",
  \"counterpartyRule\": \"ANY\", \"priority\": 1, \"minAmount\": \"100\", \"isEnabled\": true,
  \"reason\": \"Enable AUDD in production: MINT\" }"
api_send POST /admin/fiat/config/provider/capabilities "{
  \"providerId\": $P, \"currencyId\": $C, \"product\": \"TOKEN_ISSUANCE\", \"operation\": \"BURN\",
  \"counterpartyRule\": \"ANY\", \"priority\": 1, \"isEnabled\": true,
  \"reason\": \"Enable AUDD in production: BURN\" }"
```

- `TOKEN_ISSUANCE` rows take no `accountSchemeId`.
- `REGISTERED_SELF` on `DEPOSIT` is the intended rule (deposits only from the user's own registered bank account). Sender checks are currently switched off in code (`FIAT_DEPOSIT_COUNTERPARTY_RULE_ENFORCED = false` in both the Backend and the Consumer), so today every deposit to a virtual account is credited, whoever sent it. `REGISTERED_SELF` on `WITHDRAW` is enforced: a withdrawal goes only to a registered bank account in the user's own verified name (otherwise `FIAT_COUNTERPARTY_RULE_VIOLATION`).

### 9.6 Token mapping

```bash
api_send POST /admin/fiat/config/token/mappings '{
  "providerId": <provider id>, "currencyId": <AUD currency id>,
  "supportedTokenId": <AUDD Ethereum supported_tokens id from 7.4>,
  "providerNetwork": "ETHEREUM_MAINNET", "mintEnabled": true, "burnEnabled": true,
  "reason": "Enable AUDD in production: AUDD on Ethereum"
}'
```

- Leave out `providerAssetRef`: the provider sync (9.9) fills it from AUDD. Until it is filled every mint and burn is refused.
- `providerNetwork` must be `ETHEREUM_MAINNET` (the sandbox value `ETHEREUM_SEPOLIA_TESTNET` does not exist in production).
- Map Ethereum only. The Backend's on-chain burn check is implemented for EVM chains only, so an AUDD mapping on Solana would refuse every burn.

### 9.7 Limit policies (optional)

Only applied when `config.platformLimitsEnabled` is not `false`. No policy means no cap. `effectiveFrom` must be in the future. One request per tier, operation and period, for example:

```bash
api_send POST /admin/fiat/config/limit/policies '{
  "currencyId": <AUD currency id>, "kycTier": "TIER_1", "operation": "DEPOSIT", "period": "DAILY",
  "maxAmount": "<cents>", "effectiveFrom": "<future ISO-8601 time, e.g. 2026-12-01T00:00:00Z>",
  "reason": "AUDD limits approved by compliance (<ticket>)"
}'
```

`kycTier`: `TIER_0`…`TIER_3`. `operation`: `DEPOSIT`, `WITHDRAW`, `TRANSFER`, `MINT`, `BURN`, `OUTFLOW` (withdrawals and mints together). `period`: `PER_TX`, `DAILY`, `MONTHLY`, `YEARLY`. The seed file has a starting set.

### 9.8 Holding policy (recommended)

Created switched off; the ramp is runbook step 8.

```bash
api_send POST /admin/fiat/config/holding/policies '{
  "providerId": <provider id>, "currencyId": <AUD currency id>,
  "holdingWindowSeconds": 43200, "autoActionLeadSeconds": 0, "reminderOffsetsSeconds": [21600, 3600, 900],
  "maxAutoAttempts": 5, "retryBackoffSeconds": 300, "noticeAfterChangeSeconds": 3600,
  "fallbackDelaySeconds": 3600, "overdueReportAfterSeconds": 3600, "reminderBufferSeconds": 300,
  "enforcementMode": "OFF", "isEnabled": true,
  "reason": "Enable AUDD in production: holding rule, off"
}'
```

`enforcementMode`: `OFF` (clock only), `SHADOW` (logs what it would do), `NOTIFY_ONLY` (reminders, no money moves), `ENFORCE` (automatic conversions and payouts; a burn then needs a withdrawal account). A `PUT` accepts `"dryRun": true` to preview a change.

### 9.9 Load the AUDD catalogue: provider sync (FIAT-OPS)

```bash
read -rs ADMIN_TOKEN   # now a FIAT-OPS token
api_send POST /admin/fiat/ops/providers/sync '{"reason": "Load AUDD production networks, assets, groups and tiers"}'
```

It reads `/networks` and `/assets` (Mint API) to fill `fiat_token_mapping.provider_asset_ref`, and `/customer/groups` and their tiers (Customer API) into `fiat_merchant_group` / `fiat_merchant_tier`. **Its success proves mTLS, the egress allow-list and both credential sets.** It is safe to repeat.

Check the result:
- in the response, the `AUDD_DIGITAL` entry of `data.catalogue` has an empty `unresolved` list (each entry names the mapping and the reason), and `data.merchantGroups` is `"synced"`;
- the Backend log has no `Merchant group sync failed` line (a failure for one provider is only logged, as `Merchant group sync failed for AUDD_DIGITAL: ...`, and the response still says `"synced"`);
- SQL:

  ```sql
  SELECT id, provider_network, provider_asset_ref, mint_enabled, burn_enabled FROM fiat_token_mapping;  -- provider_asset_ref filled
  SELECT id, provider_group_ref, name, is_default, active FROM fiat_merchant_group;                     -- at least one active group
  ```

### 9.10 Map AUDD tiers to our tiers (SQL)

AUDD tiers carry only an ID, a name and an order. Which of our tiers each one is (`TIER_0`…`TIER_3`) is set on the synced row, and there is no API for it. Do this before any real user finishes KYC.

```sql
SELECT t.id, g.name AS merchant_group, t.provider_tier_ref, t.name, t.sort_order, t.tier, t.active
FROM fiat_merchant_tier t JOIN fiat_merchant_group g ON g.id = t.merchant_group_id
ORDER BY g.id, t.sort_order;

-- one statement per AUDD tier, as decided in D4
UPDATE fiat_merchant_tier SET tier = 'TIER_1' WHERE id = <tier id>;
```

- A tier with `tier` `NULL` grants nothing: a user AUDD puts on it keeps their previous tier, and the Backend logs an error ending in `Set fiat_merchant_tier.tier for it`.
- A later sync never overwrites `tier`. A tier AUDD stops returning is marked `active = false`, never deleted.

### 9.11 Summary check

```sql
SELECT id, provider_key, status, kyc_mode FROM fiat_provider;                      -- AUDD_DIGITAL, ACTIVE, HYBRID
SELECT id, code, minor_units, is_enabled FROM fiat_currency;                       -- AUD, 2, true
SELECT operation, product, counterparty_rule, min_amount, is_enabled
FROM fiat_provider_capability ORDER BY operation;                                  -- 5 rows, all enabled
SELECT licence_type, licence_ref, valid_from, is_primary FROM fiat_provider_licence;
SELECT count(*) FILTER (WHERE active AND tier IS NULL) AS unmapped_active_tiers FROM fiat_merchant_tier;  -- 0
```

The Consumer reads the `AUDD_DIGITAL` provider and the `AUD` currency once it is enabled (runbook step 6). If it ever needs a manual reload, call from inside the VPC: `GET http://streams-consumer.mrhb-prod.internal:4000/cache/fiat/audd-provider` (`200` returns the IDs; `409` means a row is missing).

---

## 10. Post-deployment verification

### 10.1 Platform checks

- [ ] 4.5 shows `FIAT_ENABLED=true` on both services, and the images did not change unexpectedly.
- [ ] Backend log shows `obtained access token` (Customer API) and `Mint API session established via login` (Mint API) after the provider sync.
- [ ] Consumer log shows `AUDD.Digital reference data primed`, and the AUDD pollers log `... events from audd-digital sqs` without errors.
- [ ] AUDD queue depth goes back to `0` after events arrive (6.5 command).
- [ ] Relay Lambda logs (`/aws/lambda/audd-digital-event-listener-prod-auddDigitalEvents`) show `Event pushed to queue.` for real webhooks and no `401` for AUDD's own calls.
- [ ] `GET https://shariah.mrhb.network/fiat/price?currency=AUD` returns `isStale: false`.

### 10.2 Smoke test

With the internal Australian user (I4), on the app build that shows Sahal Money:

- [ ] `GET /fiat/currencies` lists AUD; `GET /fiat/kyc?view=REQUIREMENTS&currency=AUD` and `GET /fiat/kyc?view=MERCHANT_GROUPS&currency=AUD` answer.
- [ ] KYC: `POST /fiat/kyc/session` starts AUDD's hosted verification; after approval the user's tier is set (via the `KYC_UPDATE` webhook, or the hourly KYC sync).
- [ ] Account: `POST /fiat/accounts` opens an account; BSB and account number are shown (`GET /fiat/accounts`). If AUDD is slow, the provisioning job (every 30 minutes) completes it.
- [ ] Payee: `POST /fiat/beneficiary` registers the test user's own bank account.
- [ ] Deposit from that bank account is credited (`DEPOSIT` webhook → Consumer → `GET /fiat/transactions`).
- [ ] Mint: `POST /fiat/mint/quote`, then `POST /fiat/mint` for 1 AUD; AUDD arrives in the user's Ethereum wallet.
- [ ] Burn: `POST /fiat/burn/quote`, `POST /fiat/burn`, send the AUDD on chain, `PUT /fiat/burn` with the transaction; the AUD is credited or paid out.
- [ ] Withdrawal: `POST /fiat/withdrawal/preview` and `POST /fiat/withdrawal` to the registered account; the money arrives. A withdrawal at or above the review threshold appears in `GET /admin/fiat/ops/withdrawals` (FIAT-OPS) and can be approved there.
- [ ] `POST /user/assets` returns the fiat account in `fiat` and the merged total.
- [ ] `GET /admin/fiat/ops/events` (FIAT-OPS) shows no failed events.

```sql
-- no failed or stuck provider events (expect 0 rows)
SELECT id, raw_type, status, last_error, next_attempt_at FROM fiat_provider_event
WHERE status IN ('FAILED','PROCESSING','RECEIVED') AND created_at < now() - interval '15 minutes';
```

### 10.3 Existing features unaffected

Run right after each of runbook steps 4 and 6:

- [ ] `GET /user/token` and the crypto section of `POST /user/assets` return the same data as before for a test user.
- [ ] An incoming ERC-20 transfer and a native transfer to a test wallet appear in history with exactly one push notification (the Consumer's Moralis path).
- [ ] Wallet sign-in, a swap quote and the admin panel's existing pages work.
- [ ] Backend 5xx rate, latency, CPU and memory, and RDS connections are at their usual levels (each fiat job holds at most one pooled connection; at most 2 at a time per task).
- [ ] The Moralis SQS queues are not building up a backlog.

### 10.4 Log lines to watch (first 24 hours)

Logs are JSON; search the `message` field.

| Service | Log text | Meaning and action |
|---|---|---|
| Backend | `audd.digital requires mutual TLS on every request, and no client certificate is configured` | `AUDD_CERTIFICATE` / `AUDD_PRIVATE_KEY` empty. Fix SSM (3.3), force a new deployment. |
| Backend | `audd.digital client certificate or key decoded to empty content` | The value is not valid base64 or PEM. Fix SSM. |
| Backend | `token request failed with <status>` | Customer API auth failed. `403`: certificate not registered or IP not allow-listed. `401`: wrong `AUDD_CUSTOMER_API_KEY`. |
| Backend | `Mint API login failed with <status>` | Mint API login failed: username, password, TOTP seed or `AUDD_API_KEY`. Mind the lockout (5.1). |
| Backend | `audd.digital Mint API credentials are not configured` / `AUDD_CUSTOMER_API_KEY is not configured` / `AUDD_COMPANY_ID is not configured` | A parameter is empty. |
| Backend | `FIAT_IDENTIFIERS_ENCRYPTION_KEY must be 32 bytes, base64-encoded` / `FIAT_BLIND_INDEX_KEY must be at least 32 bytes, base64-encoded` | Key wrong length (3.4). Every beneficiary, withdrawal and deposit fails until fixed. |
| Backend | `Merchant group sync failed` | Customer API problem during the provider sync. |
| Backend | `has <n> token mapping(s) with no provider asset` | Mint or burn will be refused. Check `providerNetwork` and the token symbol, run 9.9 again. |
| Backend | `... Set fiat_merchant_tier.tier for it` | An AUDD tier is not mapped. Do 9.10. |
| Backend | `Scheduled <job> failed:` | A fiat background job failed; the message gives the cause. |
| Backend | `Admin service unreachable` / `Admin authorisation refused` | Admin API calls get `403`. Check the token and the roles (I1). |
| Consumer | `AUDD.Digital reference data not provisioned: ... does not exist` | Provider or currency row missing. Do 9.1 and 9.3. Events stay in SQS. |
| Consumer | `ACTION REQUIRED:` | A deposit, burn or withdrawal needs an operator (held in suspense, expired uncredited, or not reversed automatically). Handle it with FIAT-OPS. |
| Consumer | `Deposit rails for ... not requested: SAHAL_WALLET_BE_BASE_URL / SAHAL_API_KEY are not configured` | Consumer settings missing (4.2). |
| Relay | `No AUDD Digital webhook token is configured in SSM - rejecting request.` | Parameter 12 holds no usable token. |
| Relay | `Could not load the AUDD Digital webhook token from SSM.` | Parameter 12 missing or SSM unreachable; AUDD retries. |
| Relay | `An error has occurred while pushing to queue.` | SQS send failed; the relay answers `500` and AUDD retries. |

---

## 11. Troubleshooting

| Symptom | Likely cause | What to do |
|---|---|---|
| Provider sync or any AUDD call returns `403` | Client certificate not registered for production, or the request left from an IP that is not allow-listed | Confirm the certificate subject and expiry (3.4) with AUDD; confirm the NAT IPs (5.2) are on their list. |
| AUDD calls time out (`ETIMEDOUT` with AUDD's address) | IPv6 route dropping packets, or egress blocked | Check `AUDD_CONNECT_ATTEMPT_TIMEOUT_MS=3000` is set. If only IPv6 fails, add `AUDD_IP_FAMILY=4` to the Backend task definition. Check security group and NACL egress on 443. |
| `401` on Customer API token | Wrong or sandbox `AUDD_CUSTOMER_API_KEY`, or the Mint key stored in its place | Store the production Customer API key (3.3), force a new deployment. |
| Mint API login fails repeatedly | Wrong password or TOTP seed; clock skew; lockout after 20 failures in 5 minutes | Fix SSM, wait out the lockout, redeploy once. Do not restart tasks in a loop. |
| Admin calls return `403` | Token lacks `FIAT-ADMIN` / `FIAT-OPS`, or the admin service is unreachable | Check role assignment in the admin service; see the `Admin ...` log lines. |
| `POST /admin/fiat/config/providers` returns a conflict | The row already exists | `GET /admin/fiat/config/providers`, then `PUT` with its `id`. |
| Limit policy create is refused | `effectiveFrom` is not in the future | Use a future time. |
| Sync response lists `unresolved` | `providerNetwork` is not a network AUDD publishes, or no `AUDD` asset on it, or the mapped token has no symbol | Fix the mapping with `PUT /admin/fiat/config/token/mappings`, run 9.9 again. |
| Approved users cannot reach their limits / tier stays empty | Tier not mapped | 9.10. |
| User cannot open an account: `FIAT_KYC_REQUIRED` | AUDD has not approved the user yet (`403`), or the verified legal name is not stored yet (`422`) | Wait for the `KYC_UPDATE` webhook or the hourly KYC sync. |
| Mint or burn refused for every user | `provider_asset_ref` empty, or the MINT/BURN capability disabled | 9.9, 9.11. |
| Deposit not credited | Consumer still off, reference data missing, the event failed, or it needs an operator | 4.5; `GET /admin/fiat/ops/events` (FIAT-OPS); Consumer `ACTION REQUIRED:` and `not provisioned` log lines. Sender checks are switched off in code, so a deposit is not held because of who sent it. |
| Withdrawal or burn payout refused: `FIAT_BENEFICIARY_IN_COOLDOWN` | The bank account was registered less than `FIAT_BENEFICIARY_COOLDOWN_HOURS` ago | Expected while the cooldown runs (D1). |
| Consumer logs SQS `AccessDenied` | Task role lacks SQS permissions on the AUDD queue | 6.7. |
| AUDD queue keeps growing | Consumer still has `FIAT_ENABLED=false`, or reference data missing | 4.5; the `not provisioned` log line. |
| Relay answers `500` | Token parameter missing or SSM unreachable | Create parameter 12; check the Lambda role's `ssm:GetParameter`. |
| Relay answers `401` to AUDD | AUDD sends a different token | Put `old,new` in parameter 12 (both accepted), wait 5 minutes, align AUDD, then remove the old one. |
| `serverless deploy` refuses the `nodejs16.x` runtime | AWS Lambda no longer accepts that runtime for create/update | Raising the runtime is a code change in the relay repository (the handler uses `aws-sdk` v2, which newer runtimes do not include). Plan it with the team; the existing stack keeps running meanwhile. |
| `aws ecs wait services-stable` stops with `Max attempts exceeded` | The rollout takes longer than the waiter's 10 minutes | Run the wait again; check the service events (`aws ecs describe-services ... --query 'services[0].events[:5]'`). |
| New tasks keep stopping during the rollout | A secret cannot be read (missing parameter, KMS), or a start-up error | Service events and the stopped task's reason; ECS keeps the old tasks serving. Roll back (Section 12) if needed. |
| `migration:generate` proposes changes to non-fiat tables | Schema drift outside AUDD | Do not run them; pass the file to the Backend team (7.5). |

---

## 12. Emergency controls and rollback

Prefer the controls at the top: they stop new activity while the Consumer keeps applying AUDD webhooks. Switching the module off (bottom rows) also stops the Backend jobs that complete and reconcile money movements.

| Situation | Action |
|---|---|
| Stop all new Sahal Money activity | `PUT /admin/fiat/config/providers` with `{"id": <id>, "status": "PAUSED", "reason": "..."}`. New account openings, mints, burns and withdrawals are refused (`FIAT_CORRIDOR_UNAVAILABLE`). The Consumer still applies AUDD webhooks. The Backend's provider jobs (reconciliation, wallet registration, balance and transaction sync) and the provider sync skip a paused provider until it is `ACTIVE` again. |
| Stop one operation (for example minting) | `PUT /admin/fiat/config/provider/capabilities` with `{"id": <id>, "isEnabled": false, "reason": "..."}`. |
| Stop automatic conversions and payouts | `PUT /admin/fiat/config/holding/policies` with `enforcementMode: "OFF"`. |
| Stop all fiat background jobs | New Backend task-definition revision with `FIAT_CRONS_ENABLED=false`. |
| Webhook token leaked | Set parameter 12 to `old,new`, switch AUDD to the new token, then set it to the new token only. No redeploy. |
| Turn AUDD off completely | **Pause the provider first** if any real money has moved. Then Consumer and Backend back to `FIAT_ENABLED=false`: redeploy the task-definition ARNs saved in runbook step 2 (`aws ecs update-service --region eu-west-2 --cluster mrhb-prod-ecs --service <service> --task-definition <saved ARN>`), or `set_fiat_enabled <service> <container> false` (8.1), or revert the one-line PR. Turn the Consumer off first, then the Backend. AUDD webhooks keep waiting in SQS (14 days) and are applied when it is turned on again. |
| Database | Nothing in this deployment changes or removes existing data, so a code or flag rollback needs no database step. The fiat rows stay; they are unused while the module is off. Do not restore the snapshot after real users have transacted. |

---

## 13. Quick reference

| Item | Value |
|---|---|
| Backend | service `sahal-wallet-be-v2-svc`, container `sahal-wallet-be-v2`, `task_definitions/prod/task_definition.json`, workflow job `sahal-wallet-be-v2-prod-deploy`, public URL `https://api-sahal.mrhb.network` |
| Consumer | service `moralis-streams-consumer-svc`, container `moralis-streams-consumer`, `task_definitions/prod/task_definition_moralis_streams.json`, workflow job `moralis-streams-consumer-prod-deploy`, internal URL `http://streams-consumer.mrhb-prod.internal:4000` |
| Relay | stack `audd-digital-event-listener-prod`, route `POST /prod/audd-digital/events`, Lambda `audd-digital-event-listener-prod-auddDigitalEvents` |
| AUDD queue | `https://sqs.eu-west-2.amazonaws.com/293923300115/audd-digital-event-listener-prod-audd-digital-events-queue.fifo` |
| AUDD API | `https://api.mint.audd.digital`, network `ETHEREUM_MAINNET` |
| Coin Manager | `GET https://shariah.mrhb.network/fiat/price?currency=AUD` |
| Admin service | `https://api.mrhb.network/admin-auth/verify`, roles `FIAT-ADMIN`, `FIAT-OPS` |
| Task role / execution role | `mrhb-prod-ecs-ecsTaskExecutionRole` / `ecsTaskExecutionRole` |
| SSM (Backend) | `AUDD_CUSTOMER_API_KEY_PROD`, `AUDD_API_KEY_PROD`, `AUDD_USERNAME_PROD`, `AUDD_PASSWORD_PROD`, `AUDD_TOTP_SECRET_PROD`, `AUDD_COMPANY_ID_PROD`, `AUDD_CERTIFICATE_PROD`, `AUDD_PRIVATE_KEY_PROD`, `AUDD_CLIENT_KEY_PASSPHRASE_PROD`, `FIAT_IDENTIFIERS_ENCRYPTION_KEY_PROD`, `FIAT_BLIND_INDEX_KEY_PROD` |
| SSM (Consumer) | `FIAT_BLIND_INDEX_KEY_PROD`, `SAHAL_API_KEY_PROD` |
| SSM (relay) | `/event-listener/prod/AUDD_DIGITAL_WEBHOOK_TOKEN` |
| Switch | `FIAT_ENABLED` in the Backend and Consumer prod task definitions |
| Config template | `sahal_wallet_be/seeds/fiat/fiat.data.json` |
