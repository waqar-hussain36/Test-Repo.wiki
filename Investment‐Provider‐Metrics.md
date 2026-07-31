# Investment Providers — Additional Performance Metrics

Scope: **only** metrics not already returned by `mrhbInvest` today (invested amount and current value are already exposed for every provider and are excluded from this document).

**Definitions:**
- **Profit/Loss = Total Earnings (All-Time):** current value − invested amount. Same figure.
- **Period Earnings (7d/30d/1y):** the portion of that profit/loss attributable to a specific window, measured against what was invested.
- **APY/APR/Yield:** forward-looking expected % return shown before investing. Not a guarantee.
- **Portfolio/Holdings Value Change:** how much a position's market value moved over a window — not the same as earnings, since it ignores invested amount and can be skewed by deposits/withdrawals in that window.

---

## Table 1 — Yield, Profit/Loss & Earnings by Period

| Provider | APY/APR/Yield | Profit/Loss = Total Earnings (All-Time) | Last 7 Days | Last 30 Days | Last 1 Year |
|---|---|---|---|---|---|
| Sahal Stake | Yes — live rate | Partial — unclaimed rewards only | No | No | No |
| Sahal Pool | Yes — published rate | Yes | Yes | Yes | Yes |
| Emplifai | Yes — 7d/30d/90d + annualized | Yes | Yes | Yes | Yes |
| Miro | No | No | No | No | No |
| Coinformance | No | No | No | No | No |

---

## Notes per Provider

**Sahal Stake:** APY is calculated directly from public blockchain (network) data — no SDK needed. Unclaimed rewards (partial earnings) come from the same on-chain source. Period earnings would require a new process to record reward balances over time, since the network only exposes the current balance.

**Sahal Pool:** APY is a published rate, not calculated. Profit/loss and period earnings are calculated from settlement records already recorded on-chain and stored with a timestamp — no new integration needed, just aggregating existing records.

**Emplifai (Arkonix):** APY and vault performance metrics are available through the vault provider's API/SDK. User earnings can be derived by combining that provider's transaction-history endpoint (deposits/withdrawals) with the user's current position value. Requires connecting to this API/SDK, which isn't in use yet.

**Miro:** Nothing usable comes from the smart contract we currently read from. If a connected rewards contract exists, APY and earnings would need to come from that contract directly (on-chain) or from a partner API — to be confirmed with the Miro team.

**Coinformance:** No APY/APR/Yield is provided — the platform only offers a historical backtest simulation for a coin set, which is not a genuine expected-return rate. Profit/loss and real earnings would need the platform to expose an invested-amount figure, or be reconstructed from full trade history — neither is available via the API today.

---

## Recommendation

Sahal Pool and Emplifai can support all of these metrics using data that already exists or is already accessible. Sahal Stake and Miro need new work (historical tracking, and rewards-contract discovery, respectively) before any earnings metric is possible. None of these metrics are currently available for Coinformance.
