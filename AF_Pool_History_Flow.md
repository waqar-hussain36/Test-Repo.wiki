# AF Pool — History Flow Documentation

---

## Table of Contents

1. [Pool Lifecycle Overview](#1-pool-lifecycle-overview)
2. [Application-Level Status Reference](#2-application-level-status-reference)
3. [All Transaction Types](#3-all-transaction-types)
4. [User Journey Scenarios](#4-user-journey-scenarios)
5. [Maximum Records Per User — Summary](#5-maximum-records-per-user--summary)
6. [Key Rules & Idempotency](#6-key-rules--idempotency)

---

## 1. Pool Lifecycle Overview

A pool moves through these states in order. User interactions are only possible during specific states.

| State | Description | User Actions |
|---|---|---|
| `INACTIVE` | Pool deployed, not yet open | None |
| `SUBSCRIPTION_OPEN` | Investors can submit reservations | `reserve()` |
| `SUBSCRIPTION_CLOSED` | Window closed; KYC operator confirms/rejects pending slots | Await KYC outcome |
| `CYCLE_ACTIVE` | Capital deployed off-chain; cycle running | None (locked) |
| `EXPIRY_PENDING_RECONCILIATION` | Flagged for end-of-cycle reconciliation | None |
| `DECISION_WINDOW` | 14-day window to choose cash-out or reinvest | `recordDecision()` |
| `SETTLEMENT` | Payouts being processed batch-by-batch | None (wait for batch) |
| `CLOSED` | Pool fully wound down — terminal state | None |

---

## 2. Application-Level Status Reference

Each history record carries one of these statuses.

| Status | Meaning | Assigned for types |
|---|---|---|
| `PENDING` | Reservation submitted; awaiting KYC confirmation | `RESERVATION_CREATED` |
| `CONFIRMED` | KYC operator confirmed the reservation | `RESERVATION_CONFIRMED`, `CAPITAL_ROUTED_TO_TREASURY`, `ROLLOVER_CONFIRMED` |
| `REJECTED` | Reservation explicitly rejected by KYC operator | `RESERVATION_INVALIDATED` (when `status = REJECTED`) |
| `EXPIRED` | Reservation not confirmed within `reservationDuration` | `RESERVATION_INVALIDATED` (when `status = EXPIRED`) |
| `COMPLETED` | Action fully completed on-chain | `DECISION_RECORDED`, `DECISION_DEFAULTED`, `SETTLEMENT_PROCESSED`, `REFUND_PROCESSED`, `ROLLOVER_CONSUMED` |
| `FAILED` | On-chain transaction reverted — stored for audit | Any type when `txStatus = FAILED` |

---

## 3. All Transaction Types

There are **10 event types**. Each maps to one specific on-chain event.

---

### 1. `RESERVATION_CREATED`

| Field | Value |
|---|---|
| **Status** | `PENDING` |
| **Pool State** | `SUBSCRIPTION_OPEN` |
| **Trigger** | Member calls `reserve()` on the pool contract. A slot is created and locked pending KYC review. **No funds move at this point.** |
| **Metadata** | `member`, `amount`, `expiresAt` |

---

### 2. `RESERVATION_CONFIRMED`

| Field | Value |
|---|---|
| **Status** | `CONFIRMED` |
| **Pool State** | `SUBSCRIPTION_OPEN` / `SUBSCRIPTION_CLOSED` |
| **Trigger** | KYC operator calls `confirmReservation()`. Reservation moves from PENDING → CONFIRMED. Capital transfer fires in the **same transaction** (see type 3). |
| **Metadata** | `member`, `amount`, `actor` |

---

### 3. `CAPITAL_ROUTED_TO_TREASURY`

| Field | Value |
|---|---|
| **Status** | `CONFIRMED` |
| **Pool State** | `SUBSCRIPTION_OPEN` / `SUBSCRIPTION_CLOSED` |
| **Trigger** | Emitted in the **same tx** as `RESERVATION_CONFIRMED`. Member's gross principal is transferred to the treasury Safe. Always paired 1:1 with `RESERVATION_CONFIRMED`. |
| **Metadata** | `member`, `amount`, `actor` |

---

### 4. `RESERVATION_INVALIDATED`

| Field | Value |
|---|---|
| **Status** | `REJECTED` or `EXPIRED` |
| **Pool State** | `SUBSCRIPTION_OPEN` / `SUBSCRIPTION_CLOSED` |
| **Trigger** | **REJECTED:** KYC operator calls `rejectReservation()`. **EXPIRED:** `reservationDuration` elapsed without confirmation — triggered by `expireReservations()` or lazy expiry. No funds move (reservation was still pending). Mutually exclusive with `RESERVATION_CONFIRMED`. |
| **Metadata** | `member`, `amount`, `status` (`REJECTED`\|`EXPIRED`), `actor` |

---

### 5. `ROLLOVER_CONFIRMED`

| Field | Value |
|---|---|
| **Status** | `CONFIRMED` |
| **Pool State** | `SUBSCRIPTION_OPEN` / `SUBSCRIPTION_CLOSED` **(destination pool)** |
| **Trigger** | Member's entitlement from a previous cycle is rolled over to this pool via `confirmRollover()`. **No USDC moves on-chain** — capital already sits at the shared treasury. Recorded in the **destination pool**. |
| **Metadata** | `member`, `grossRollover`, `sourcePool`, `actor` |

---

### 6. `DECISION_RECORDED`

| Field | Value |
|---|---|
| **Status** | `COMPLETED` |
| **Pool State** | `DECISION_WINDOW` |
| **Trigger** | Member explicitly calls `recordDecision()` during the 14-day window. Valid presets: `WITHDRAW_ALL` \| `WITHDRAW_HALF` \| `WITHDRAW_PROFIT_ONLY` \| `REINVEST_EVERYTHING`. Mutually exclusive with `DECISION_DEFAULTED`. |
| **Metadata** | `member`, `decision` (preset), `actor` |

---

### 7. `DECISION_DEFAULTED`

| Field | Value |
|---|---|
| **Status** | `COMPLETED` |
| **Pool State** | `SETTLEMENT` (at batch processing time) |
| **Trigger** | No decision was recorded during the window. The system automatically applies `REINVEST_EVERYTHING` at `processSettlementBatch()` time. Mutually exclusive with `DECISION_RECORDED`. |
| **Metadata** | `member`, `decision` (always `REINVEST_EVERYTHING`), `actor` |

---

### 8. `SETTLEMENT_PROCESSED`

| Field | Value |
|---|---|
| **Status** | `COMPLETED` |
| **Pool State** | `SETTLEMENT` |
| **Trigger** | `processSettlementBatch()` settles the member's position. `cashPayout` is transferred treasury → member wallet. `rolloverAmount` stays at treasury for next cycle. Receipt tokens are burned. Mutually exclusive with `REFUND_PROCESSED`. |
| **Metadata** | `member`, `principal`, `entitlement`, `cashPayout`, `rolloverAmount`, `decision`, `actor` |

---

### 9. `REFUND_PROCESSED`

| Field | Value |
|---|---|
| **Status** | `COMPLETED` |
| **Pool State** | `SETTLEMENT` (failed-raise path) |
| **Trigger** | The raise closed below `minPoolSize`. `processFailedRaiseRefunds()` returns 100% of the member's principal from the treasury. Mutually exclusive with `SETTLEMENT_PROCESSED`. |
| **Metadata** | `member`, `amount`, `actor` |

---

### 10. `ROLLOVER_CONSUMED`

| Field | Value |
|---|---|
| **Status** | `COMPLETED` |
| **Pool State** | `SUBSCRIPTION_OPEN` / `SUBSCRIPTION_CLOSED` **(source pool)** |
| **Trigger** | `consumeRollover()` zeroes the member's rollover slot in the **source pool** once the destination pool has confirmed the rollover. Double-claim defense. Recorded in the **source pool**. |
| **Metadata** | `member`, `amount`, `destinationPool` |

---

## 4. User Journey Scenarios

### Scenario A — Reservation Rejected
> User submits a reservation but the KYC operator rejects it. **Capital never leaves the user.**

| # | Transaction Type | Status | When |
|---|---|---|---|
| 1 | `RESERVATION_CREATED` | `PENDING` | User calls `reserve()` during `SUBSCRIPTION_OPEN` |
| 2 | `RESERVATION_INVALIDATED` | `REJECTED` | KYC operator calls `rejectReservation()` |

**Total: 2 records**

---

### Scenario B — Reservation Expired
> Reservation window elapses before KYC confirmation. Slot released automatically. **Capital never leaves the user.**

| # | Transaction Type | Status | When |
|---|---|---|---|
| 1 | `RESERVATION_CREATED` | `PENDING` | User calls `reserve()` during `SUBSCRIPTION_OPEN` |
| 2 | `RESERVATION_INVALIDATED` | `EXPIRED` | `reservationDuration` elapsed; lazy expiry or explicit `expireReservations()` |

**Total: 2 records**

---

### Scenario C — Failed Raise (Full Refund)
> Reservation is confirmed and capital is deposited, but the raise closes below `minPoolSize`. **Full principal is returned.**

| # | Transaction Type | Status | When |
|---|---|---|---|
| 1 | `RESERVATION_CREATED` | `PENDING` | User calls `reserve()` |
| 2 | `RESERVATION_CONFIRMED` | `CONFIRMED` | KYC operator calls `confirmReservation()` |
| 3 | `CAPITAL_ROUTED_TO_TREASURY` | `CONFIRMED` | Principal transferred to treasury (same tx as #2) |
| 4 | `REFUND_PROCESSED` | `COMPLETED` | `processFailedRaiseRefunds()` — 100% principal returned to user |

**Total: 4 records**

---

### Scenario D — Successful Cycle, User Records Decision
> Normal happy path. Raise succeeds, cycle completes, user explicitly picks cash-out or reinvest during the decision window.

| # | Transaction Type | Status | When |
|---|---|---|---|
| 1 | `RESERVATION_CREATED` | `PENDING` | User calls `reserve()` |
| 2 | `RESERVATION_CONFIRMED` | `CONFIRMED` | KYC operator confirms |
| 3 | `CAPITAL_ROUTED_TO_TREASURY` | `CONFIRMED` | Principal sent to treasury (same tx as #2) |
| 4 | `DECISION_RECORDED` | `COMPLETED` | User calls `recordDecision()` during `DECISION_WINDOW` |
| 5 | `SETTLEMENT_PROCESSED` | `COMPLETED` | `processSettlementBatch()` — `cashPayout` + `rolloverAmount` split applied per decision |

**Total: 5 records**

---

### Scenario E — Successful Cycle, Decision Defaulted
> User does not record a decision. System auto-applies `REINVEST_EVERYTHING` at settlement time.

| # | Transaction Type | Status | When |
|---|---|---|---|
| 1 | `RESERVATION_CREATED` | `PENDING` | User calls `reserve()` |
| 2 | `RESERVATION_CONFIRMED` | `CONFIRMED` | KYC operator confirms |
| 3 | `CAPITAL_ROUTED_TO_TREASURY` | `CONFIRMED` | Principal sent to treasury (same tx as #2) |
| 4 | `DECISION_DEFAULTED` | `COMPLETED` | No decision recorded during window; `REINVEST_EVERYTHING` auto-applied at settlement batch |
| 5 | `SETTLEMENT_PROCESSED` | `COMPLETED` | `cashPayout = 0`, full entitlement kept as `rolloverAmount` |

**Total: 5 records**

---

### Scenario F — Successful Cycle + Full Rollover to Next Pool
> User reinvests into a new pool. Records span **two pools**.  
> **Pool A** = source pool · **Pool B** = destination pool.

| # | Transaction Type | Status | When |
|---|---|---|---|
| 1 | `RESERVATION_CREATED` *(Pool A)* | `PENDING` | User calls `reserve()` in Pool A |
| 2 | `RESERVATION_CONFIRMED` *(Pool A)* | `CONFIRMED` | KYC confirms in Pool A |
| 3 | `CAPITAL_ROUTED_TO_TREASURY` *(Pool A)* | `CONFIRMED` | Principal to Pool A treasury |
| 4 | `DECISION_RECORDED` *(Pool A)* | `COMPLETED` | User records `REINVEST_EVERYTHING` in Pool A |
| 5 | `SETTLEMENT_PROCESSED` *(Pool A)* | `COMPLETED` | Settled in Pool A; `rolloverAmount > 0`, `cashPayout = 0` |
| 6 | `ROLLOVER_CONFIRMED` *(Pool B)* | `CONFIRMED` | KYC confirms rollover in Pool B — no USDC moves on-chain |
| 7 | `ROLLOVER_CONSUMED` *(Pool A)* | `COMPLETED` | `consumeRollover()` zeroes Pool A slot (double-claim guard) |

**Total: 7 records across 2 pools (5 in Pool A · 2 in Pool B)**

---

## 5. Maximum Records Per User — Summary

| Scenario | Records / pool | Records total | Exit outcome |
|---|:---:|:---:|---|
| A — Reservation Rejected | 2 | 2 | No capital moved |
| B — Reservation Expired | 2 | 2 | No capital moved |
| C — Failed Raise / Full Refund | 4 | 4 | 100% principal returned |
| D — Successful cycle, with decision | 5 | 5 | `cashPayout` + optional `rolloverAmount` |
| E — Successful cycle, defaulted | 5 | 5 | Full reinvest (`cashPayout = 0`) |
| F — Rollover to next pool | 5 + 2 | 7 (across 2 pools) | Rollover confirmed in new pool |

> **Note:** `FAILED` txStatus records can exist for any type for audit purposes and do not affect the above counts. A multi-cycle user who keeps rolling over adds **+2 records per additional pool** (one `ROLLOVER_CONFIRMED` in the new pool + one `ROLLOVER_CONSUMED` in the previous pool).

---

