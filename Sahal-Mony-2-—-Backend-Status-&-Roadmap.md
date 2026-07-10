# Sahal Wallet — Backend Status & Roadmap    
    
*What's already built, what's in progress, what's pending, and how long the rest will take.*    
    
9 July 2026    
    
---    
    
## Table of Contents    
    
1. [Summary](#1-summary)    
2. [Questions We Need Answered](#2-questions-we-need-answered)    
3. [Feature Status: Done / Partial / Pending](#3-feature-status-done--partial--pending)    
   - [3.1 Home](#31-home)    
   - [3.2 Halalytix](#32-halalytix)    
   - [3.3 Invest](#33-invest)    
   - [3.4 Available](#34-available)    
   - [3.5 Sahal Money](#35-sahal-money)    
   - [3.6 Wallets](#36-wallets)    
   - [3.7 Give](#37-give)    
   - [3.8 Profile & Settings](#38-profile--settings)    
   - [3.9 Notifications](#39-notifications)    
4. [System Diagram](#4-system-diagram)    
5. [Data Model](#5-data-model)    
6. [Roadmap & Timeline](#6-roadmap--timeline)    
7. [Recommendation](#7-recommendation)    
    
---    
    
## 1. Summary    
    
This document compares the Sahal Wallet app design against what the backend can already do today, screen by screen. Every balance, calculation, and record is a backend job — the app should only display data, never calculate or store it on its own.    
    
Most of the wallet is already built: multi-currency crypto balances, swaps, transaction history, giving, pool investing, Cosmos staking, the store, and the price/screening service are all live and working.    
    
The one big piece missing is Sahal Money — sending, receiving and holding regular currency (USD/EUR/GBP) the way a bank account would. That needs new backend work plus a banking partner, and it's the main reason the timeline below isn't shorter.    
    
**Total remaining work: roughly 2–2.5 months** (40–50 days) of calendar time with a team of 2–3 backend developers — **60–75 developer-days** (8-hour days) in total. The range depends on the 7 questions in Section 2 — once those are answered we can commit to one number instead of a range.    
    
---    
    
## 2. Questions We Need Answered    
    
Seven questions, each affecting cost and timeline directly:    
    
**Q1. What should the backend track for mini-apps (Wholesome, TijarX, empliFai)?**    
    
The backend currently stores transaction history for supported mini-apps; however, it does not maintain a real-time view of a user's holdings, balances, investments, or net worth within those mini-apps. As a result, metrics such as the Home screen's "At Work" total cannot be calculated from the backend today.    
    
To support these features, the backend would need to track user-level portfolio data, including current holdings, balances, investments, and relevant permissions for each mini-app. Transaction history alone is insufficient to derive accurate real-time balances in all cases.    
    
**Q2. Withdraw and Convert — what should they actually allow?**    
    
Send shows the user a full review screen (rate, fees, confirm) before sending; Withdraw and Convert currently skip straight to "done." We need to know: which account(s) can a user withdraw from, and which destination accounts are allowed? Can Convert move money between two bank currencies, or also into crypto? And should Convert reuse the same engine as crypto swaps, or be built separately?    
    
**Q3. Which banking partner should power Sahal Money, and how open should Send be?**    
    
This is the single biggest cost driver in this roadmap, and it's a business decision, not an engineering one. Specifically: should a user be able to send money from their Sahal Money balance to any bank account they choose (any bank, any recipient), or only to pre-approved/saved recipients? That answer decides which banking partner we need and what it will cost.    
    
**Q4. How should scheduled & recurring payments work?**    
    
The app shows a "Scheduled payments" option (recurring and future-dated transfers) under Sahal Money, but there's no backend logic behind it yet. We need to know: should the backend trigger these payments itself on a schedule, or does the app just tell the backend when to fire each one? And does this work the same way for both crypto and fiat transfers, or differently for each?    
    
**Q5. Does "Connect an outside wallet" mean bank accounts, crypto wallets, or both?**    
    
Today the prototype's connected wallets are view-only crypto addresses. Should users also be able to link an external bank account for viewing, or is this crypto-only? The answer changes what the backend needs to store, verify, and sync.    
    
**Q6. Does "41 people reached" mean beneficiaries, or something else?**    
    
On the Give screen, the "Given this year" summary shows "$312 · Supporting 3 causes · 41 people reached." We need to confirm what this counts: the number of individual beneficiaries impacted by the causes this user supported, the total number of donors (including others) who gave to those same causes, or something else. The answer decides whether the backend stores a per-cause impact/beneficiary count or a donor-count aggregate.    
    
**Q7. What should the idle-funds earning nudge ("$8–$11/mo") be based on?**    
    
The Home screen tells the user their idle money "could earn around $8–11 a month," but the prototype doesn't specify which product or rate this is based on. Should it be a single configurable rate the backend sets (an assumed low-risk APY), or calculated dynamically from a specific real product's current rate (e.g. Sahal Pools)? And should it always be based on the user's full Available balance, or only the portion genuinely sitting idle?    
    
---    
    
## 3. Feature Status: Done / Partial / Pending    
    
🟢 Green = already working. 🟡 Amber = partly working — the table spells out exactly what part is done and what part is still needed. 🔴 Pink = not started.    
    
```mermaid
flowchart LR
    classDef done fill:#E7F5EF,stroke:#1D9E75,color:#1D9E75;
    classDef partial fill:#F6E9D8,stroke:#B5892C,color:#B5892C;
    classDef pending fill:#FBEAF0,stroke:#993556,color:#993556;

    Home["Home Dashboard"]:::partial

    subgraph MONEY["SAHAL MONEY"]
        AddMoney["Add Money (virtual account)"]:::pending
        Send["Send Money"]:::partial
        Receive["Receive / QR"]:::partial
        Withdraw["Withdraw"]:::pending
        Convert["Convert (FX)"]:::partial
        Recipients["Recipients"]:::pending
    end

    subgraph INVEST["INVEST"]
        Halalytix["Halalytix Screening"]:::partial
        Stake["Sahal Stake"]:::partial
        Emplifai["Emplifai"]:::pending
        Pools["Sahal Pools"]:::partial
    end

    subgraph GIVE["GIVE"]
        Give["Sahal Give"]:::done
    end

    subgraph WALLETS["WALLETS"]
        Wallets["Sahal Wallets"]:::done
        Connected["Connected / View-only Wallets"]:::pending
        Markets["Markets / Coinmarkets"]:::done
    end

    subgraph APPS["APPS / MINI-APPS"]
        MiniApps["Mini-apps -- see Q1"]:::partial
    end

    subgraph PROFILE["PROFILE"]
        Kyc["KYC / Verification"]:::pending
        Plus["Sahal Plus Subscription"]:::pending
        Notif["Notifications"]:::done
    end

    Home --> AddMoney
    Home --> Send
    Home --> Receive
    Home --> Halalytix
    Home --> Stake
    Home --> Emplifai
    Home --> Pools
    Home --> Give
    Home --> Wallets
    Home --> MiniApps
    Home --> Kyc
    Home --> Notif
    AddMoney --> Withdraw
    AddMoney --> Convert
    Send --> Recipients
    Wallets --> Connected
    Wallets --> Markets
    Kyc --> Plus

    subgraph LEGEND["Legend"]
        L1["Done -- implemented, ready to wire up"]:::done
        L2["Partial -- core exists, needs completion"]:::partial
        L3["Pending -- new build required"]:::pending
    end
```
    
*Figure 1 — Every screen, colour-coded by status.*    
    
### 3.1 Home    
    
| Feature | Status | What's done / what's pending | ETA |    
|---|---|---|---|    
| Total balance on Home | Partial | Done: crypto balances. Pending: fiat balance (needs Sahal Money, see 3.5). | 0 days (bundled in Sahal Money) |    
| Weekly balance change / sparkline | Partial | Done: balance-history data already updates hourly, going back a year. Pending: a weekly view that includes fiat, wired to this screen. | 1–2 days |    
| Idle-funds earning nudge ("$8–$11/mo") | Pending | No projection logic exists yet; needs a config-driven rate — see Q7. | 1–2 days |    
| Halalytix score shown on Home | Pending | Depends on the Halalytix scoring work below. | 0 days (bundled in Halalytix) |    
    
### 3.2 Halalytix    
    
| Feature | Status | What's done / what's pending | ETA |    
|---|---|---|---|    
| Per-holding halal status + reason | Partial | Done: each token already has a real screening status and a written reason. Pending: connecting that to a user's actual holdings. | 0 days (folded into total below) |    
| Portfolio-wide halal score + breakdown | Pending | No single score/breakdown exists yet — needs a new aggregation step. | 0 days (folded into total below) |    
| Per-wallet halal % | Pending | Same aggregation, just scoped to one wallet. | 0 days (folded into total below) |    
| Halalytix — total for this section | Pending | Faster than expected since the underlying holdings and screening data already exist. | 3–4 days |    
    
### 3.3 Invest    
    
| Feature | Status | What's done / what's pending | ETA |    
|---|---|---|---|    
| Sahal Stake earnings (Cosmos) | Done | Live today. | 0 days |    
| Sahal Stake earnings (Ethereum) | Pending | Not built yet. | 3–4 days |    
| Sahal Stake earnings (Polkadot) | Pending | Not built yet. | 3–4 days |    
| Emplifai earnings | Pending | Unclear if this should be a full in-house engine or a link to a partner platform — cost differs a lot depending on the answer. | 2–14 days (link to partner vs. build in-house) |    
| Sahal Pools earnings | Done | Live today. | 0 days |    
| Combined "money at work" total | Pending | No single summary of Stake + Pools + Emplifai exists yet. | 1–2 days |    
    
### 3.4 Available    
    
| Feature | Status | What's done / what's pending | ETA |    
|---|---|---|---|    
| Cash vs. digital-asset split | Partial | Done: crypto side. Pending: fiat side (needs Sahal Money). | 0 days (bundled in Sahal Money) |    
| Growth-simulator rate | Pending | Currently hardcoded in the app; should be set from the backend instead. | 1 day |    
    
### 3.5 Sahal Money    
    
| Feature | Status | What's done / what's pending | ETA |    
|---|---|---|---|    
| Multi-currency balances (USD/EUR/GBP) | Pending | No fiat balance system exists yet. | 0 days (counted in section total) |    
| Named bank account ("Get paid") | Pending | Needs a banking partner — see Q3. | 0 days (counted in section total) |    
| Add money — card / digital dollars | Pending | UI exists, but no live payment processor is integrated yet — nothing is actually charged or credited today. | 2–3 days |    
| Add money — bank transfer | Pending | No deposit-by-bank-transfer flow exists yet. | 0 days (counted in section total) |    
| Send — crypto (Sahal-to-Sahal or to any external wallet) | Done | Live today — covers both sending to another Sahal user and to any external wallet address. | 0 days |    
| Send — to a bank account / mobile money | Pending | No payout rail exists yet — see Q3. | 0 days (counted in section total) |    
| Send — fee & rate quote before confirming | Pending | Current fee logic is placeholder; needs a real backend quote. | 0 days (counted in section total) |    
| Withdraw | Pending | No confirm/review step before it completes — see Q2. | 0 days (counted in section total) |    
| Convert between currencies | Pending | Rate data already exists; the conversion itself still needs building — see Q2. | 2–3 days |    
| Saved recipients | Pending | No saved-recipient list exists yet. | 1–2 days |    
| **Sahal Money — total for this section** | Pending | The single largest item. Depends on choosing a banking partner — see Q3. | **19–23 days** |    
    
### 3.6 Wallets    
    
| Feature | Status | What's done / what's pending | ETA |    
|---|---|---|---|    
| Sahal wallets, multi-chain balances | Done | Live today. | 0 days |    
| Digital Assets screen | Done | Live today. | 0 days |    
| Connect an outside wallet (view-only) | Pending | Can't watch a third-party address yet — see Q5. | 3–4 days (see Q5) |    
| Markets / screened token prices | Done | Live today; just needs a final check. | 1 day |    
    
### 3.7 Give    
    
| Feature | Status | What's done / what's pending | ETA |    
|---|---|---|---|    
| Causes, campaigns, giving categories | Done | Live today. | 0 days |    
| "Given this year" total | Done | Just needs a small reporting endpoint. | 1 day |    
| Impact numbers ("41 people reached") | Pending | No field for this exists yet — see Q6. | 1–2 days |    
    
### 3.8 Profile & Settings    
    
| Feature | Status | What's done / what's pending | ETA |    
|---|---|---|---|    
| Identity verification status shown | Partial | Done: a basic profile record. Pending: real document capture and verification levels. | 0 days (folded into KYC below) |    
| KYC document capture | Pending | No document upload or verification partner yet. | 4–6 days |    
| Devices & sessions | Done | Live today. | 0 days |    
| Sahal Plus subscription | Pending | Only referenced once, in a notification example, with no plan or billing screens — needs scope confirmed before a full estimate. | 4–7 days |    
    
### 3.9 Notifications    
    
| Feature | Status | What's done / what's pending | ETA |    
|---|---|---|---|    
| Notification feed, read/unread | Done | Live today. | 0 days |    
| Alerts for new features (e.g. Sahal Plus) | Depends | Ready to go — just needs the source feature to exist first. | 0 days (included above) |    
    
---    
    
## 4. System Diagram    
    
Green = already built. Amber = exists but needs extending. Pink = new. The two pink boxes near the bottom are outside vendors we still need to choose (see Q3).    
    
```mermaid
flowchart TD
    classDef core fill:#E7F5EF,stroke:#1D9E75,color:#1D9E75;
    classDef newsvc fill:#FBEAF0,stroke:#993556,color:#993556,stroke-dasharray: 4 2;
    classDef enhance fill:#F6E9D8,stroke:#B5892C,color:#B5892C,stroke-dasharray: 4 2;
    classDef ext fill:#F2EFEA,stroke:#8a8177,color:#514a42;
    classDef mobile fill:#FFF7EE,stroke:#CD9341,color:#2E2A26;

    Mobile["Sahal Wallet App -- iOS / Android / Web"]:::mobile

    Core["Core API Gateway -- Auth, User, KYC (partial)"]:::core
    MoneyMod["Wallet / Swap / Transaction History"]:::core
    GiveStakePool["Sahal Give / Pool / Stake (Cosmos)"]:::core
    StoreRev["MRHB Store / Revenue / Config"]:::core

    FiatGW["Sahal Money Service [NEW]"]:::newsvc
    Halalytix["Halalytix Aggregator [NEW]"]:::newsvc
    Engagement["Rewards / Sahal Plus / Mini-App Gateway [NEW]"]:::newsvc
    Enhance["Stake Ext ETH/DOT + KYC Docs [ENHANCE]"]:::enhance

    CoinMgr["Market Data & Portfolio Service -- Prices, Shariah registry, portfolio tracking"]:::core
    Tijarx["TijarX Commodity DEX -- Moralis stream"]:::core

    Chains["Blockchain Networks -- EVM/Solana/Cosmos/TON/BTC"]:::ext
    RPC["RPC / Indexers -- Alchemy, Moralis, QuickNode"]:::ext
    OnOff["On/Off-Ramp -- Transak, Coinbase CDP"]:::ext
    Price["Price & FX Feeds -- CoinGecko, Open Exch. Rates"]:::ext

    BaaS["Banking-as-a-Service [VENDOR TO SELECT]"]:::newsvc
    KYCV["KYC Vendor [VENDOR TO SELECT]"]:::newsvc
    Admin["Admin Service -- sub-orgs, SBT, admin auth"]:::ext
    DB[("PostgreSQL + Redis")]:::ext

    Mobile --> Core
    Mobile --> MoneyMod
    Mobile --> GiveStakePool
    Mobile --> StoreRev

    Core -.-> FiatGW
    Core -.-> Halalytix
    Core -.-> Engagement
    GiveStakePool -.-> Enhance

    FiatGW -.-> CoinMgr
    Halalytix --> CoinMgr
    MoneyMod -- "token catalog" --> CoinMgr
    GiveStakePool --> Chains
    MoneyMod --> Chains
    MoneyMod --> RPC
    MoneyMod --> OnOff
    CoinMgr --> Price
    CoinMgr --> Tijarx
    Tijarx --> Chains

    FiatGW -.-> BaaS
    Enhance -.-> KYCV
    Core --> Admin
    Core --> DB
    CoinMgr --> DB
```
    
*Figure 2 — How the pieces fit together today, and what's still needed.*    
    
---    
    
## 5. Data Model    
    
### 5.1 What's already there    
    
```mermaid
flowchart LR
    classDef existing fill:#E7F5EF,stroke:#1D9E75,color:#1D9E75;
    classDef enhance fill:#F6E9D8,stroke:#B5892C,color:#B5892C;

    User["UserAccount -- id, email, referralCode, referralLevels, ambassadorTier"]:::existing
    UserWallet["UserWallet -- masterPubKey, cosmosPublicKey"]:::existing
    UserKyc["UserKyc -- name, email (no document fields)"]:::existing
    UserToken["UserToken -- userAccountId, tokenId, balance"]:::existing
    SupportedTokens["SupportedTokens -- symbol, chain, decimals"]:::existing
    TxHistory["TransactionHistory -- protocol, status, gasFee, tokenPrice, txHash"]:::existing
    SahalPool["SahalPool -- targetYield, settlementRateBps, operatorFeeBps, protocolFeeBps"]:::existing
    SahalPoolHistory["SahalPoolHistory -- event ledger (on-chain derived)"]:::existing
    UserDonation["UserDonation -- tokenAmount, usdAmount, status"]:::existing
    FundingInitiative["FundingInitiative -- goalAmountUsd, fundsBreakdown, org, donationType"]:::existing
    EarningBalance["EarningBalance / Revenue -- balanceStatus, treasury conv."]:::existing
    AddressWorthMonthly["AddressWorthMonthly -- totalValueUsd (cron disabled)"]:::enhance
    ShariahTokens["ShariahTokens, Market Data Service -- reviewStatus, shariahComments"]:::existing
    Portfolio["PortfolioAsset/Snapshot, Market Data Service -- tokenBalance, snapshots"]:::existing
    StoreOrder["StoreOrder, MRHB Store -- platformFee, providerFee, status"]:::existing

    User --> UserWallet
    User --> UserKyc
    User --> UserToken --> SupportedTokens
    User --> TxHistory
    User --> UserDonation --> FundingInitiative
    User --> SahalPool --> SahalPoolHistory
    User --> EarningBalance
    User --> AddressWorthMonthly
    UserToken -.->|"screened by"| ShariahTokens
    User -.->|"synced from Coin Mgr"| Portfolio
    User --> StoreOrder
```
    
*Figure 3 — The core records already being stored today.*    
    
### 5.2 What still needs to be built    
    
```mermaid
flowchart LR
    classDef existing fill:#E7F5EF,stroke:#1D9E75,color:#1D9E75;
    classDef newitem fill:#FBEAF0,stroke:#993556,color:#993556;
    classDef enhance fill:#F6E9D8,stroke:#B5892C,color:#B5892C;

    User["UserAccount -- existing"]:::existing
    FiatAccount["FiatAccount [NEW] -- currency, balance, status"]:::newitem
    VirtualBankAccount["VirtualBankAccount [NEW] -- acctNumber, routing, SWIFT, provider"]:::newitem
    Recipient["Recipient [NEW] -- name, rail, country, reference"]:::newitem
    MoneyTransfer["MoneyTransfer [NEW] -- refNo, feeBreakdown, status timeline"]:::newitem
    FxRateQuote["FxRateQuote [NEW] -- pair, rate, lockedUntil"]:::newitem
    HalalScore["HalalPortfolioScore [NEW] -- userId, pctHalal, breakdown jsonb"]:::newitem
    StakePositionExt["StakingPosition [ENHANCE] -- chain(ETH/DOT/ATOM), unbondEnd"]:::enhance
    EmplifaiPosition["EmplifaiPosition [NEW-LIGHT] -- strategy, allocatedUsd, pnlUsd"]:::newitem
    Eligibility["PoolEligibilityCheck [NEW] -- kycLevel, geoOk, suitabilityOk"]:::newitem
    PoolDocument["PoolDocument [NEW] -- poolId, docType, version, url"]:::newitem
    RewardsLedger["RewardsLedger [NEW] -- points, source, redeemedAt"]:::newitem
    Subscription["Subscription [NEW] -- plan(SahalPlus), renewsAt, price"]:::newitem
    MiniAppGrant["MiniAppGrant [NEW] -- appId, scope, grantedAt"]:::newitem
    KycDocument["UserKyc [ENHANCE] -- + docType, docUrl, vendorRef, level"]:::enhance
    BalanceSnapshotWeekly["BalanceSnapshot [ENHANCE] -- weekly cadence + fiat included"]:::enhance

    User --> FiatAccount --> VirtualBankAccount
    User --> Recipient
    FiatAccount --> MoneyTransfer --> FxRateQuote
    User --> HalalScore
    User --> StakePositionExt
    User --> EmplifaiPosition
    User --> Eligibility -.-> PoolDocument
    User --> RewardsLedger
    User --> Subscription
    User --> MiniAppGrant
    User --> KycDocument
    User --> BalanceSnapshotWeekly
```
    
*Figure 4 — New records needed, colour-coded the same way.*    
    
---    
    
## 6. Roadmap & Timeline    
    
Six phases. Phase 3 (Sahal Money) is the critical path — most other work can run alongside it.    
    
| Phase | Scope | Duration | Notes |    
|---|---|---|---|    
| **Phase 1 Quick Wins** | Weekly balance view, idle-funds nudge, simulator rate. | 4–5 days | Q7 |    
| **Phase 2 Identity** | KYC document capture + verification partner; Halalytix scoring. | 8–10 days | — |    
| **Phase 3 Sahal Money** | Fiat balances, bank account, send/withdraw/convert, saved recipients, scheduled payments. Critical path. | 19–23 days | Q2, Q3, Q4 |    
| **Phase 4 Investments** | Ethereum + Polkadot staking, Emplifai, Sahal Pools completion. | 12–15 days | Emplifai model |    
| **Phase 5 Engagement** | Sahal Plus, Wholesome Coins, mini-app tracking & impact numbers. | 12–15 days | Q1, Q6 |    
| **Phase 6 Testing & Hardening** | End-to-end testing, security review, staged rollout. | 5–7 days | — |    
    
- One developer, working alone: roughly 60–75 days.    
- Team of 2: roughly 40–50 days (2–2.5 months), including final testing.    
- Team of 3: roughly 30–38 days of building, plus final testing — the fastest realistic path, and only possible once the 7 questions in Section 2 are answered.    
    
---    
    
## 7. Recommendation          
    
Most of the app is already backed by working, tested backend functionality. The real work ahead is Sahal Money (the biggest item, and the one that needs a banking partner), identity verification, staking on more networks, and the engagement features (Sahal Plus, rewards, mini-apps).    
    
We'd like to align on the 7 questions in Section 2 first — they don't block starting Phase 1, but they do block committing to a single number instead of the ranges shown above. Once we have answers, we'll turn Section 6 into a fixed schedule.    
    
---    
*Sahal Wallet — Backend Status & Roadmap | Confidential*    
    