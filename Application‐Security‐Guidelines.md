# Application Security Guidelines — TLS, API & Data Protection

Status: **Baseline Standard (applies app-wide)**
Scope: All APIs in `sahal_wallet_be`, regardless of module/provider. Apply wherever relevant — this is not tied to any single feature.

---

## 1. SSL vs TLS — Get the Terms Right

| | SSL | TLS |
|---|---|---|
| Current status | **Deprecated / insecure.** SSL 2.0 & 3.0 are broken (POODLE, etc.) and must never be used. | **Current standard.** TLS is the successor to SSL; "SSL" in common speech today almost always means TLS. |
| Versions in use today | None — do not support any SSL version. | TLS 1.2 (minimum) and TLS 1.3 (preferred/default). |
| Action item | Confirm no SSL versions are enabled anywhere (load balancer, Nginx, app server). | This is what we actually run — see §2 for what "secure TLS" requires. |

**Takeaway:** Stop referring to "SSL" as if it's a choice — we are, and should be, on TLS only. The rest of this document assumes TLS.

---

## 2. TLS — What "Correctly Configured" Means

We already have TLS enabled. Enabled is not the same as correctly configured. Checklist:

| Control | Requirement | Where to check/apply |
|---|---|---|
| Minimum version | TLS 1.2 minimum, **TLS 1.3 preferred/default**. Disable TLS 1.0/1.1 (formally deprecated, RFC 8996). | Load balancer / reverse proxy / API gateway TLS config |
| Cipher suites | TLS 1.3: AES-GCM or ChaCha20-Poly1305 only. TLS 1.2 (if kept for compatibility): AEAD suites only. Disable NULL, anonymous, export, and non-forward-secrecy (static RSA/DH) ciphers. | Same as above |
| Certificates | Min RSA-2048 (or ECDSA P-256), SHA-256+ signatures, correct `subjectAlternativeName`, avoid unnecessary wildcards, auto-renewal (no manual expiry risk). | Certificate issuance/renewal process |
| CAA DNS record | Restrict which CAs can issue certs for our domains. | DNS config |
| HSTS | `Strict-Transport-Security` header with a meaningful `max-age`, `includeSubDomains`, and `preload` once verified stable. Prevents downgrade to HTTP and cert-warning bypass. | App/gateway response headers |
| Certificate pinning | For mobile apps, pin the expected certificate/public key so a trusted-but-rogue CA can't MITM the app. | Mobile client |
| mTLS (mutual TLS) | Not needed for public client-facing APIs. **Use for service-to-service and provider-webhook traffic** where both ends are systems we control or trust (internal microservices, high-value provider integrations). | Service mesh / internal gateway / webhook ingress |
| TLS termination point | Know exactly where TLS ends (LB vs app server) and ensure traffic **inside** that boundary (LB → app) is also encrypted if it crosses network/VPC boundaries. | Infra/network diagram |

**Action for this repo:** audit the current LB/Nginx/API gateway TLS config against the table above. This alone tells us if "our TLS setup is sufficient" as infrastructure — but infrastructure-level TLS being correct does **not** answer the bigger question in §3.

---

## 3. Is TLS Alone Sufficient?

**No.** TLS protects data **only while it is moving between two direct endpoints** (client ↔ our edge). It does not protect against:

- Anything that terminates or inspects traffic in front of the app (gateways, WAFs, CDNs, corporate proxies, rooted/jailbroken devices with a trusted rogue CA).
- Logging/APM/error tools capturing raw request/response bodies after TLS is terminated.
- A valid, authenticated user/token being abused (TLS doesn't stop authorization bugs, brute force, or business-logic abuse).
- Data sitting at rest (DB, cache, queue, backups) after the TLS connection has ended.
- Replay of a captured (but TLS-decrypted-at-some-hop) request.

**Conclusion:** TLS is the mandatory foundation, not the whole solution. It must be layered with application-level controls (§4–6).

---

## 4. The Layered Model

```
Layer 1: Transport          → TLS (§2)                          — ALL traffic
Layer 2: Perimeter/Gateway  → Rate limiting, WAF, headers        — ALL APIs
Layer 3: Identity           → AuthN/AuthZ, session/token hygiene — ALL APIs
Layer 4: Input & Output     → Validation, output shaping         — ALL APIs
Layer 5: Payload            → App-level encryption / signing     — SENSITIVE endpoints only
Layer 6: Data at Rest       → Field/column encryption, masking   — SENSITIVE data only
Layer 7: Monitoring/Response→ Logging, alerting, key rotation    — ALL APIs, tuned per sensitivity
```

Each layer below states: **what to implement**, **where**, and **all APIs vs sensitive-only**.

---

## 5. Mandatory for ALL APIs

These are non-negotiable baseline controls — apply to every endpoint, public or internal, sensitive or not.

| # | Control | What to implement | Where |
|---|---|---|---|
| 1 | Authentication | Every non-public route requires a valid token (JWT/session). No implicit trust. | Guard/middleware layer |
| 2 | Authorization | Object- and function-level checks — verify the caller *owns* or *is permitted* to act on the specific resource ID (fixes OWASP API1/API5: Broken Object/Function Level Authorization). | Service layer, per-request, not just route-level |
| 3 | Input validation | Whitelist-based schema validation (DTO validation) on every request; reject unknown/extra fields. | Validation pipe, before business logic |
| 4 | Output shaping | Return only the fields the client needs — no internal IDs, stack traces, provider secrets, or debug data (fixes OWASP API3: Broken Object Property Level Authorization / excessive data exposure). | Response DTO / serializer |
| 5 | Rate limiting & throttling | Per-IP and per-user/token limits on all endpoints; stricter limits on auth, OTP, and money-movement endpoints (fixes OWASP API4: Unrestricted Resource Consumption). | Gateway/middleware |
| 6 | Security headers | `Strict-Transport-Security`, `X-Content-Type-Options: nosniff`, `X-Frame-Options`/`frame-ancestors`, `Content-Security-Policy` (where applicable), no cache headers on sensitive responses (`Cache-Control: no-store`). | Global middleware |
| 7 | CORS | Explicit allow-list of origins — never `*` for authenticated endpoints. | Gateway/app config |
| 8 | Error handling | Generic error messages to clients; full details only in internal logs. Never leak stack traces or DB errors. | Global exception filter |
| 9 | Dependency hygiene | Automated vulnerability scanning of npm packages (already have `snyk` in the repo — ensure it runs in CI, not just available). | CI pipeline |
| 10 | Secrets management | No secrets/keys in code, `.env` committed to git, or client bundles. Use a secrets manager/KMS. | Deployment/infra |
| 11 | Logging & audit trail | Log who/what/when for every state-changing request; never log full request/response bodies containing secrets or PII. | App logging layer |
| 12 | API inventory | Maintain an up-to-date list of all live endpoints/versions; no forgotten "shadow" or deprecated-but-still-live APIs (fixes OWASP API9: Improper Inventory Management). | API docs/registry (Swagger already in use) |
| 13 | Third-party call safety | Validate/allow-list outbound calls the API makes on a client's behalf (fixes OWASP API7: SSRF, API10: Unsafe Consumption of APIs). | Service layer calling external providers |

---

## 6. Additional Controls — Sensitive Endpoints / Sensitive Data Only

Apply on top of §5, only where the endpoint handles money movement, bank/wallet identifiers, KYC/PII, credentials, or anything directly usable for fraud.

| # | Control | What to implement | Where |
|---|---|---|---|
| 1 | Application-layer payload encryption | Encrypt request/response body (not just TLS) so captured/logged bytes are useless without a key that never leaves the client or a KMS. Standard approach: JWE (RFC 7516) hybrid encryption (AES-GCM content key + RSA-OAEP or ECDH-ES key wrap). | Middleware/interceptor, opt-in per route via a decorator/flag |
| 2 | Request signing / integrity | Sign the payload (HMAC or asymmetric signature) so tampering is detectable even if confidentiality is somehow broken. Encryption ≠ integrity by itself unless using an AEAD cipher (AES-GCM already gives this for the encrypted layer). | Same layer as #1, or existing signature guard pattern if already present |
| 3 | Step-up / stronger auth | Re-authentication, OTP, or biometric confirmation before high-risk actions (withdrawals, adding a payout account, changing security settings). | Business logic, before executing the action |
| 4 | Idempotency | Idempotency keys on all state-changing sensitive operations to prevent duplicate execution from retries/replays. | Service layer + short-TTL cache (Redis) |
| 5 | Stricter rate limits & anomaly detection | Lower thresholds + velocity checks (e.g., N withdrawal attempts per hour) specifically on sensitive endpoints. | Gateway/middleware, tuned per endpoint |
| 6 | Masking in responses | Never return full account numbers/IBAN/card numbers — mask all but the last few characters, even to the authenticated owner unless explicitly required. | Response DTO/serializer |
| 7 | Field/column-level encryption at rest | Encrypt sensitive DB columns (bank details, provider tokens, PII) using envelope encryption with a KMS-managed data key — separate from TLS/payload encryption, protects data even if the DB or a backup leaks. | DB layer / ORM entity |
| 8 | Key management | All encryption/signing keys held in a managed KMS/HSM, never in app memory as a static long-lived secret; rotation policy defined. | Infra (KMS), not application code |
| 9 | Restricted logging | Sensitive endpoints get a stricter log-redaction policy — not even masked previews of full payloads, only metadata (route, user id, outcome, correlation id). | Logging middleware, endpoint-specific config |
| 10 | Webhook/provider trust verification | Verify signature/mTLS from external providers before trusting inbound sensitive data (deposits, KYC callbacks, payment status). | Webhook ingress controller |

---

## 7. Decision Answers (Direct)

| Question | Answer |
|---|---|
| Is TLS alone sufficient for sensitive request/response data? | **No.** TLS secures the wire between two points; it does not protect against logging, intermediaries, or data at rest. |
| Should additional security be applied to all APIs or only sensitive ones? | **Both, at different depths.** §5 (baseline: auth, authz, validation, rate limits, headers, logging hygiene) is mandatory for **every** API. §6 (payload encryption, signing, masking, at-rest encryption, step-up auth) is added **only** where the data/action is sensitive. |
| Which controls are mandatory everywhere? | All 13 items in §5 — none of these are "sensitive-only," they are basic API hygiene. |
| Which controls are sensitive-only? | All 10 items in §6 — applying them everywhere adds cost/latency/complexity with no benefit on non-sensitive, non-PII endpoints. |
| What's the recommended overall approach? | Defense-in-depth: **correct TLS (§2)** as the non-negotiable floor, **baseline API hygiene (§5)** everywhere, and **targeted payload/data protection (§6)** layered on top only where money, identity, or credentials are involved. No single layer should be relied on alone. |

---

## 8. Where Each Layer Physically Lives

| Layer | Lives at |
|---|---|
| TLS (§2) | Load balancer / reverse proxy / API gateway — terminates and re-establishes encrypted transport |
| Rate limiting, WAF, CORS, security headers (§5) | Gateway or global app middleware, before business logic |
| AuthN/AuthZ, validation (§5) | Guards + validation pipes, per route/module |
| Payload encryption, signing, masking (§6) | App-level middleware/interceptor, opt-in per sensitive route |
| Field-level encryption at rest (§6) | ORM/entity layer, transparent to business logic |
| Key management (§6) | External KMS/HSM — never inside application code or `.env` |
| Logging & monitoring (§5/§6) | Centralized logging pipeline with redaction rules applied before storage |

---

## 9. Quick Self-Audit for "Is Our Current TLS Setup Enough?"

Answer these — if any answer is "no," that's the next action item, not a reason to add more layers first:

1. Is TLS 1.0/1.1 disabled everywhere (LB, app server)? — **Y/N**
2. Is TLS 1.3 the default, with 1.2 only for compatibility? — **Y/N**
3. Are weak/non-forward-secret cipher suites disabled? — **Y/N**
4. Is HSTS enabled with a real `max-age`? — **Y/N**
5. Are certificates ≥2048-bit RSA / SHA-256, auto-renewed? — **Y/N**
6. Is internal (LB → app) traffic also encrypted if it crosses network boundaries? — **Y/N**

If all six are **Yes**, TLS itself is sound — the remaining risk is entirely at the **application layer** (§5–6), which is the actual gap TLS was never designed to close.

---

## 10. Worked Example — Adding the Payload Encryption Layer

### 10.1 The analogy first

- **TLS** = sending a letter inside a **locked armored truck**. Nobody on the road can read it. But once the truck arrives and is unloaded, the letter itself is a plain, readable postcard — anyone with access at that end (a warehouse worker, a logging system, a misconfigured tool) can read it.
- **Payload encryption** = additionally sealing the **letter itself** in a locked box only the recipient has the key for. Even if someone opens the truck, or the letter sits in a warehouse log, the box is still locked.

TLS protects the truck. Payload encryption protects the letter. We need both for sensitive data.

### 10.2 Concrete example endpoint

`POST /api/wallet/withdraw` — a sensitive, state-changing, money-movement endpoint.

**Today (TLS only) — what the request body looks like at every hop:**
```json
{
  "userAccountId": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
  "bankAccountNumber": "12345678",
  "bsb": "062-000",
  "amount": 5000.00,
  "currency": "AUD"
}
```
This exact JSON is what appears in: the API gateway access log, the app's request logger, an APM tool's captured transaction, and any proxy sitting between TLS termination and the app. **Anyone with read access to any one of those systems can now see the bank account number and amount** — no code needs to be broken, no TLS needs to be cracked. This is the exact gap in §3.

**With the payload encryption layer — what the same request looks like at every hop:**
```json
{
  "payload": "eyJhbGciOiJSU0EtT0FFUC0yNTYiLCJlbmMiOiJBMjU2R0NNIiwia2lkIjoia21zLWtleS0yMDI2LTA4In0.
  X2s9ZkVtY3JIdjNKUm5vT3M4dXdlZ1p1...Q7ejN5T1p2WQ.k1Zt9nB7wYc2Vp5r.
  T3f8Lq2xR4vWp9zK6mNc0hD1jY7bQe5f...VwG2mLpXz.aTr8dW1oPkQeYh0mBnX9zQ"
}
```
This is a JWE (RFC 7516) string. It is the **same request, same endpoint, same TLS connection** — but now the body itself is ciphertext. If this exact string shows up in a log file, gateway trace, or APM tool, it's meaningless to whoever finds it. Only the app server (holding the matching private key in KMS) can turn it back into the JSON above.

### 10.3 What actually changes in code (minimal example)

**Client side** — encrypt before sending, using the server's public key:
```js
import { CompactEncrypt, importJWK } from 'jose';

const publicKey = await importJWK(serverPublicJwk, 'RSA-OAEP-256'); // fetched once from /encryption/public-key

const plaintext = JSON.stringify({
  userAccountId: '9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d',
  bankAccountNumber: '12345678',
  bsb: '062-000',
  amount: 5000.0,
  currency: 'AUD',
});

const jwe = await new CompactEncrypt(new TextEncoder().encode(plaintext))
  .setProtectedHeader({ alg: 'RSA-OAEP-256', enc: 'A256GCM', kid: 'kms-key-2026-08' })
  .encrypt(publicKey);

// POST { payload: jwe } to /api/wallet/withdraw — same endpoint, same TLS
```

**Server side** — a small middleware decrypts before the normal controller/DTO logic runs:
```ts
// payload-decrypt.middleware.ts
@Injectable()
export class PayloadDecryptMiddleware implements NestMiddleware {
  constructor(private readonly jwe: JweService) {}

  async use(req: Request, res: Response, next: NextFunction) {
    if (!req.body?.payload) throw new BadRequestException('INVALID_ENCRYPTED_PAYLOAD');
    const plaintext = await this.jwe.decrypt(req.body.payload); // KMS call happens inside here
    req.body = JSON.parse(plaintext);                            // controller sees normal JSON from here on
    next();
  }
}
```
```ts
// wallet.module.ts
export class WalletModule implements NestModule {
  configure(consumer: MiddlewareConsumer) {
    consumer.apply(PayloadDecryptMiddleware).forRoutes('api/wallet/withdraw'); // opt-in, one line, one route
  }
}
```
The controller, DTO validation, guards, and business logic **do not change at all** — they still receive plain `{ userAccountId, bankAccountNumber, ... }`. Only the transport wrapper around it changed.

### 10.4 Why this specifically closes the gap

| Without this layer | With this layer |
|---|---|
| Gateway/APM/log capture shows real bank account number | Capture shows unreadable ciphertext |
| Anyone with log/dashboard access can misuse the data | Only the app server's KMS-held key can decrypt |
| One leaked log file = real fraud data exposed | One leaked log file = useless ciphertext |

This is the "extra layer" referred to throughout this document — it sits **on top of** TLS (§2) and **in addition to** the mandatory controls (§5), applied only where §6 says the data is sensitive enough to warrant it.

---

## 11. Network Interception / MITM — Protecting JWTs & Confidential Data

Direct answer to: *"even if a hacker compromises/intercepts the user's network, they must not be able to steal the JWT or other confidential data."*

### 11.1 Attack scenarios → defense

| Attack | How it works | Defense | Status |
|---|---|---|---|
| Passive eavesdropping (public WiFi packet capture) | Attacker on the same network reads raw packets | Correct TLS (§2) already defeats this — traffic is encrypted end-to-end | Covered by §2, verify with §9 audit |
| SSL-stripping / downgrade to HTTP | Attacker forces the connection down to plain HTTP before TLS starts | HSTS with `preload` (§2) — browser/app refuses to ever connect over HTTP | Covered by §2 — confirm `preload` is actually set |
| DNS hijack / rogue AP redirecting to attacker's server | Attacker routes the app to a look-alike server | TLS certificate validation fails unless attacker also has a trusted cert — combine with pinning below | Needs pinning (§11.2) for full protection |
| **Rogue/malicious CA on the device** (corporate MITM proxy, malware-installed root cert) | Device is tricked into trusting an attacker-controlled CA, so TLS looks "valid" while being intercepted | **Certificate/public-key pinning** — the app refuses to trust *any* cert except the one it expects, regardless of device trust store | **Gap — not yet implemented, see §11.2** |
| Token replay after interception (attacker somehow obtains the JWT bytes) | A captured token is reused from a different device/location | **Short-lived + sender-constrained tokens** so a bare token is useless | **Gap — not yet implemented, see §11.3** |

**Bottom line:** correctly configured TLS (§2) already defeats plain network eavesdropping and downgrade attacks. The remaining real risk is an attacker who can get the device to trust *them* as if they were a valid server (rogue CA) — that's what pinning stops — plus making sure that **even if a token is somehow captured, it can't be reused elsewhere.**

### 11.2 Certificate Pinning (mobile apps)

| What | Detail |
|---|---|
| What to pin | The **public key hash (SPKI)** of our server certificate or its issuing intermediate — not the raw leaf certificate, so routine cert renewal doesn't break the app |
| Backup pin | Always ship at least one backup pin (e.g. a second intermediate) so a planned CA/cert change doesn't lock users out |
| Failure behavior | Fail **closed** — if the pin doesn't match, refuse the connection entirely, don't fall back to unpinned TLS |
| Where | Mobile app networking layer (iOS `URLSession`/Android `OkHttp` pinning config, or React Native equivalent) |
| Not needed for | Server-to-server calls we control — use mTLS there instead (§2) |
| Caveat | Pinning must be paired with an app-update path to rotate pins before certs expire — an expired pin with no update mechanism causes an outage, not a security win |

This single control is what stops an attacker who has planted a rogue CA on the user's device (common with malware or a hostile network operator) — without it, TLS alone can be silently intercepted in that specific scenario.

### 11.3 Making a Stolen/Intercepted JWT Worthless

Even with TLS + pinning, defense-in-depth assumes a token might still leak somehow (device malware, a debugging proxy, a backend log). These controls limit what a bare stolen token can do:

| Control | What to implement | Why it stops theft |
|---|---|---|
| Short-lived access tokens | Access token TTL of 5–15 minutes | A leaked token is only useful for a tiny window |
| Refresh token rotation + reuse detection | Every refresh issues a new refresh token and invalidates the old one; if an *old* (already-rotated) refresh token is ever presented again, treat it as theft and revoke the whole session chain immediately | Turns "attacker uses stolen refresh token" into an automatic, detectable kill-switch |
| **Sender-constrained tokens (DPoP — RFC 9449)** | Client generates a key pair on login; every request includes a signed proof (`DPoP` header) tied to that key; server checks the access/refresh token was issued to *that* key | A stolen token by itself is useless — the attacker would also need the client's private key, which never leaves the device |
| Secure client-side storage | Mobile: OS Keychain/Keystore only. Web: `httpOnly`, `Secure`, `SameSite=Strict` cookies — never `localStorage`/plain `AsyncStorage` | Removes the token from anywhere a network-level or script-level attacker could casually read it |
| Never in URL/query params or logs | Tokens only ever travel in the `Authorization` header or a secure cookie | Prevents accidental leakage via access logs, browser history, Referer headers |
| Device/session binding + anomaly alerts | Flag/step-up-auth when a token is suddenly used from a new device fingerprint, impossible-travel IP, or after a rotation-reuse event | Reduces damage window even if the above is bypassed |

**Priority order for implementation:** (1) confirm the §9 TLS audit passes, (2) add certificate pinning on mobile — this is the actual gap that lets a network attacker defeat TLS, (3) shorten access-token TTL + add refresh rotation/reuse detection, (4) add DPoP sender-constrained tokens for the highest-value flows (Sahal Money and anything money-moving), (5) confirm token storage on every client platform matches the table above.

---

## 12. Summary

TLS is mandatory and must be configured correctly (§2) — that's table stakes, not a security strategy. On top of it: every API gets baseline hygiene (§5) — auth, authorization, validation, rate limits, safe error handling, logging discipline. Sensitive endpoints additionally get application-level payload encryption, request signing, masking, at-rest encryption, and stricter monitoring (§6). Network-level attackers are stopped in layers too — correct TLS defeats passive interception, certificate pinning defeats a rogue CA, and short-lived, sender-constrained tokens (§11) mean even a captured JWT can't be reused. Apply this model wherever a new module or endpoint is added — mandatory controls always, sensitive-data controls when the data warrants it.

---

### References
- [OWASP Transport Layer Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Security_Cheat_Sheet.html)
- [OWASP API Security Top 10 (2023)](https://owasp.org/API-Security/editions/2023/en/0x11-t10/)
- [RFC 8996 — Deprecating TLS 1.0 and 1.1](https://www.rfc-editor.org/rfc/rfc8996)
- [RFC 7516 — JSON Web Encryption (JWE)](https://www.rfc-editor.org/rfc/rfc7516)
- [RFC 9449 — OAuth 2.0 Demonstrating Proof of Possession (DPoP)](https://www.rfc-editor.org/rfc/rfc9449)
