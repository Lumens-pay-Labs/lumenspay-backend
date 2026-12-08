---
title: Lumens-pay Labs · How the App Works (Full Reviewer Guide)
tags: LumensPay, FlowFi, Stellar, Soroban, Lumens-pay Labs
description: A detailed explanation of LumensPay and FlowFi covering use case, architecture, contracts, backend, frontend, current state, roadmap and contribution
---

# ✦ How the App Works: Lumens-pay Labs

> **Your remittances are your credit.**
> A complete guide for reviewers to everything Lumens-pay Labs builds on Stellar: what it is, who it's for, how it's built, where it stands today, and where it's going.

[TOC]

:::info
**Reviewer TL;DR**
- **Lumens-pay Labs** builds open-source, **non-custodial payment infrastructure on Stellar/Soroban** across **4 repositories**.
- **LumensPay** (`lumenspay`, `lumenspay-backend`, `lumenspay-frontend`) turns a migrant worker's **remittance history into credit** (the **Lumen Score**) and lets them borrow fairly from **Lumen Pools** funded by lenders.
- **FlowFi** (`flowfi`) streams money **by the second**: salaries, vesting, grants and subscriptions.
- Smart contracts hold all money and rules. Backends only **build unsigned transactions, index events and serve data**. Users always sign in their own wallets.
:::

---

## 1. The problem we solve

### 1.1 Remittances are invisible to credit
Migrant workers send money home every month, often for years. That is strong evidence of financial reliability, yet:
- Banks don't count it, so senders are **"credit invisible"**.
- When they need a loan, the options are often **predatory lenders** with hidden fees.
- Cross-border transfers themselves are **slow and expensive**.

### 1.2 Payments still move in monthly batches
Salaries, vesting and grants are paid in lumps. Workers wait weeks for money they have already earned, and payers can't easily automate or pause payments.

### 1.3 Our answer

| Problem | Lumens-pay Labs answer |
|---|---|
| Remittance history isn't counted as credit | **LumensPay** turns it into an on-chain **Lumen Score** (300–850) and a **Remittance Passport** NFT |
| Predatory loans | **Fair Loans**: transparent amortization, bounded interest rates, grace periods, and the right to **contest a default** |
| Idle capital with no transparent yield | **Lumen Pools**: lenders deposit and earn yield they can verify on-chain |
| Batch payroll and slow payouts | **FlowFi**: real-time payment streams, vesting and subscriptions |
| Custodial risk | Everything is **non-custodial**: users sign every transaction in their own wallet |

---

## 2. Who it's for (use cases)

| Persona | Story | Product |
|---|---|---|
| 👷 **Maria, a migrant worker** | Sends money home every month. Wants a small loan for school fees without a loan shark. | LumensPay: build a Lumen Score, request a Fair Loan, repay on a clear schedule |
| 💰 **Ade, a lender** | Has idle stablecoins and wants transparent yield that does real-world good. | LumensPay: deposit into a Lumen Pool and track yield and share price |
| 🛡️ **Protocol operator** | Keeps the protocol safe: approvals, defaults, disputes, upgrades. | LumensPay admin tools plus multisig governance |
| 🏢 **A DAO or employer** | Pays contributors continuously instead of monthly, with vesting cliffs. | FlowFi: streams, cliffs, step vesting, batch payroll |
| 🎓 **A grant program** | Releases funds as milestones are verified. | FlowFi: conditional, milestone-based streams |

> 🌍 The LumensPay app already ships in **English, Spanish and Tagalog**, the languages of some of the largest remittance-sending communities.

---

## 3. The ecosystem: 4 repositories, one organization

All work lives in the **[Lumens-pay Labs](https://github.com/Lumens-pay-Labs)** GitHub organization.

| Repository | Product | What's inside | Stack |
|---|---|---|---|
| [`lumenspay`](https://github.com/Lumens-pay-Labs/lumenspay) | LumensPay | **Monorepo**: Soroban contracts, backend, frontend, security tooling (`soroban-guard`), fuzzing, docs and runbooks | Rust · TypeScript |
| [`lumenspay-backend`](https://github.com/Lumens-pay-Labs/lumenspay-backend) | LumensPay | Standalone API, event indexer, scoring, cron jobs, webhooks | Node.js · Express 5 · PostgreSQL |
| [`lumenspay-frontend`](https://github.com/Lumens-pay-Labs/lumenspay-frontend) | LumensPay | Standalone web app for borrowers and lenders | Next.js 16 · React 19 · Tailwind 4 |
| [`flowfi`](https://github.com/Lumens-pay-Labs/flowfi) | FlowFi | Streaming contract, backend, frontend, SDKs (TS, React, Python) and docs site | Rust · TypeScript · Python |

---

## 4. Architecture

### 4.1 The big picture

```mermaid
flowchart TB
    subgraph Users
      W["👛 Stellar wallet<br/>Freighter · Albedo"]
    end
    subgraph LumensPay
      LFE["🖥️ LumensPay Web<br/>Next.js"]
      LAPI["⚙️ LumensPay API<br/>Express · Zod · JWT"]
      LIDX["🔄 Event indexer + cron"]
      LDB[("🗄️ PostgreSQL")]
    end
    subgraph FlowFi
      FFE["🖥️ FlowFi Web<br/>Next.js"]
      FAPI["⚙️ FlowFi API<br/>Express · Prisma · GraphQL"]
      FW["🔄 Workers<br/>events · runway · notifications"]
      FDB[("🗄️ PostgreSQL + Redis")]
      SDK["🧩 SDKs<br/>TS · React · Python"]
    end
    subgraph Stellar["✦ Stellar / Soroban"]
      LM["Loan Manager"]
      LP["Lending Pool"]
      NFT["Remittance NFT"]
      GOV["Multisig Governance"]
      SC["Stream Contract"]
    end
    W --> LFE & FFE
    LFE --> LAPI
    LAPI --> LDB
    LIDX --> LDB
    LAPI -->|"unsigned XDR / submit signed"| LM & LP & NFT
    LIDX -->|getEvents| LM & LP & NFT
    GOV -.admin.-> LM & LP & NFT
    FFE --> FAPI
    SDK --> FAPI
    FAPI --> FDB
    FW --> FDB
    FAPI --> SC
    FW -->|events| SC
```

### 4.2 Design principles

1. **Non-custodial by design.** Backends return an `unsignedTxXdr`. The user signs it in their wallet, and the backend only relays the `signedTxXdr`. No secret keys ever touch our servers.
2. **Contracts are the source of truth.** Balances, loans, scores and streams live on-chain. Databases are fast **read models** rebuilt from indexed events.
3. **Event-driven.** Indexers poll Soroban RPC `getEvents`, deduplicate and decode XDR, store the results, then fan out notifications (SSE) and webhooks.
4. **Fairness is encoded.** Interest rate floors and ceilings, grace periods, default windows and dispute flows are contract parameters, not promises.
5. **Safe upgrades.** Contracts are upgradeable through **timelocked multisig governance** with two-step admin transfers.

### 4.3 The universal transaction flow

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant FE as Web app
    participant API as Backend
    participant W as Wallet
    participant RPC as Soroban RPC
    participant IDX as Indexer
    U->>FE: action (borrow, deposit, stream…)
    FE->>API: build request
    API->>RPC: simulate & prepare
    API-->>FE: unsignedTxXdr
    FE->>W: sign
    W-->>FE: signedTxXdr
    FE->>API: submit
    API->>RPC: send transaction
    RPC-->>IDX: contract events
    IDX-->>FE: live update (SSE / notification)
```

---

## 5. LumensPay in depth

### 5.1 Smart contracts (Soroban, `soroban-sdk` 22, Rust 1.85)

| Contract | Responsibility | Key capabilities |
|---|---|---|
| **Remittance NFT** (Remittance Passport) | A sender's on-chain reputation | `mint`, score storage (`get_score`, `update_score`, `apply_score_delta`, `decrease_score`), remittance `update_history_hash`, defaults (`record_default`, `clear_default`), collateral `seize_collateral`, authorized minters |
| **Loan Manager** | Full loan lifecycle | `request_loan`, `approve_loan` / `approve_loans_batch`, `reject_loan`, `cancel_loan`, `repay`, `extend_loan`, `refinance_loan`, collateral deposit and release, `get_loan_health`, `liquidate`, `check_default` / `process_defaults_batch`, `reverse_default` |
| **Lending Pool** (Lumen Pools) | Lender liquidity and yield | Share-based `deposit` / `withdraw`, `preview_deposit` / `preview_redeem`, `get_share_price`, `distribute_yield`, withdrawal cooldown, pool size cap, `emergency_withdraw`, `disburse_loan` to the Loan Manager |
| **Multisig Governance** | Safe administration | Proposals with approvals and **timelock**, `propose_upgrade` / `execute`, cross-contract admin transfer, emergency cancel and expiry |
| **`money`** (library) | Exact money math | `round_div`, `split_pro_rata` for fair rounding |

**Risk and fairness parameters in the Loan Manager:** `min_score`, `max_loan_amount`, `max_loans_per_borrower`, interest rate with a pluggable **rate oracle** and `min_rate_bps` / `max_rate_bps` bounds, `default_term` and term limits, **grace period**, **default window**, **late fee rate**, **liquidation threshold and bonus**, and `pause` / `unpause`.

**Loan state machine:**

```mermaid
stateDiagram-v2
    [*] --> Requested: request_loan
    Requested --> Approved: approve_loan (funds from Lending Pool)
    Requested --> Rejected: reject_loan
    Requested --> Cancelled: cancel_loan
    Approved --> Repaid: repay (full)
    Approved --> Extended: extend_loan
    Approved --> Refinanced: refinance_loan
    Extended --> Repaid
    Refinanced --> Repaid
    Approved --> Defaulted: check_default (after grace + default window)
    Defaulted --> Approved: reverse_default (dispute upheld)
    Defaulted --> Liquidated: liquidate (collateral seized)
    Repaid --> [*]
```

**Supporting security tooling in the monorepo:**
- **Fuzzing campaign** (`contracts/fuzz`) with documented invariants.
- **`soroban-guard`** (`crates/soroban-guard-core`, `-cli`): an in-house static checker for Soroban contracts.
- A storage audit (`STORAGE_AUDIT.md`), a security model and operational runbooks.

### 5.2 The plan for building and shipping the contracts

:::warning
**Current status:** all four contracts and the `money` library are written and tested in the repo. **They are not yet deployed**: the [deployed-contracts registry](https://github.com/Lumens-pay-Labs/lumenspay/blob/main/docs/deployed-contracts.md) has no testnet IDs recorded yet.
:::

```mermaid
flowchart LR
    A["🛠️ Phase A<br/>Hardening"] --> B["🧪 Phase B<br/>Testnet"] --> C["🔍 Phase C<br/>Audit & bounty"] --> D["🚀 Phase D<br/>Mainnet rollout"]
```

**Phase A: Hardening (now).** These are the quality findings tracked from the code review:
- Authenticate `initialize()` on all contracts so nobody can front-run the admin takeover
- Fix check-effects-interactions ordering in `lending_pool::deposit` and around `check_default`
- Route repayment interest and fees through `distribute_yield` so the LP share price accrues correctly
- Enforce the global debt cap on interest accrual, and guard `due_date` ledger math against overflow
- Bound `BorrowerLoans` growth, and replace the unauthorized transfer in `reverse_default` with a pool-gated release
- Restore the `rounding_tests` module, and replace CI "echo stubs" with real contract checks

**Phase B: Testnet.** Deploy with `scripts/deploy.ts`, record the IDs in the registry, wire the backend env vars (`LOAN_MANAGER_CONTRACT_ID`, `LENDING_POOL_CONTRACT_ID`, `REMITTANCE_NFT_CONTRACT_ID`, `MULTISIG_GOVERNANCE_CONTRACT_ID`, `POOL_TOKEN_ADDRESS`), and run end-to-end flows against the real network.

**Phase C: Audit.** Get a third-party security audit, run a bug bounty program, and extend the fuzzing invariants.

**Phase D: Mainnet.** Roll out gradually behind **multisig governance**, with conservative pool caps and loan limits that rise as the protocol proves itself.

### 5.3 Backend (`lumenspay-backend`, also `lumenspay/backend`)

**Stack:** Node.js 18+, Express 5, TypeScript, Zod validation, PostgreSQL with migrations, a cache layer, node-cron, Jest and Supertest, Sentry.

| Module | What it does | Routes |
|---|---|---|
| **Auth** | Wallet sign-in: challenge → ed25519 signature → JWT | `/api/auth/challenge`, `/login`, `/verify` |
| **Remittances** | Record remittances and submit them on-chain | `/api/remittances`, `/:id/submit`, `/:walletAddress/history` |
| **Lumen Score** | Score, breakdown and updates (clamped 300–850) | `/api/score/:userId`, `/:userId/breakdown`, `/update` |
| **Simulation** | Mock remittance history for demos and tests | `/api/simulate`, `/api/history/:userId` |
| **Loans** | Config, amortization preview, request, repay, submit, contest default | `/api/loans/...` |
| **Lumen Pools** | Stats, depositor portfolio, build deposit and withdraw, submit | `/api/pool/...` |
| **Indexer** | Status and event queries per borrower and loan | `/api/indexer/...` |
| **Notifications** | In-app notifications plus a **Server-Sent Events** stream | `/api/notifications`, `/stream` |
| **Admin** | Approve loans, check defaults, disputes, re-index, quarantine, webhooks | `/api/admin/...` |

**Background jobs:**
- ⏰ **Loan due check:** runs **hourly**, behind a distributed lock so only one instance runs at a time.
- ⏰ **Score decay:** runs **daily at 02:00** and takes **5 points per inactive month** off the score, with a floor of 300.
- 🔄 **Event indexer:** resumes from the last ledger, deduplicates, quarantines bad events for reprocessing, and dispatches notifications and **retried webhooks**.

**Indexed events:** `LoanRequested`, `LoanApproved`, `LoanRejected`, `LoanCancelled`, `LoanRepaid`, `LoanExtended`, `LoanRefinanced`, `LoanDefaulted`, `LoanLiquidated`, `ScoreUpdated`, `PoolPaused`, `PoolUnpaused`, `DepositCapUpdated` and `WithdrawalCooldownUpdated`.

**Wallet sign-in flow:**

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant W as Wallet
    participant API as Backend
    U->>API: POST /api/auth/challenge { publicKey }
    API-->>U: challenge (nonce)
    U->>W: sign challenge
    W-->>U: ed25519 signature
    U->>API: POST /api/auth/login { publicKey, signature }
    API-->>U: JWT
```

**Borrowing flow:**

```mermaid
sequenceDiagram
    autonumber
    actor B as Borrower
    participant API as Backend
    participant W as Wallet
    participant LM as Loan Manager
    participant LP as Lending Pool
    B->>API: GET /api/loans/config
    B->>API: POST /api/loans/amortization-preview
    API-->>B: full schedule (no hidden fees)
    B->>API: POST /api/loans/request
    API-->>B: unsignedTxXdr
    B->>W: sign
    B->>API: POST /api/loans/submit
    API->>LM: request_loan
    Note over API,LM: Operator: POST /api/admin/approve-loan
    LM->>LP: disburse_loan
    LP-->>B: funds
    LM-->>API: LoanApproved → SSE notification
```

**Lender flow:** `build-deposit` → sign → `submit`. Then track `GET /api/pool/stats` and `/depositor/:address`, and use `build-withdraw` once the cooldown has passed.

### 5.4 Frontend (`lumenspay-frontend`, also `lumenspay/frontend`): ongoing build

**Stack:** Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4 (custom design system, dark mode), Zustand stores, TanStack Query, Freighter wallet API, `next-intl`, Sentry, Jest and Playwright.

**Screens already built:**

| Area | Screens |
|---|---|
| Borrower | Dashboard, **Request loan**, **Loans** list and **loan detail**, **Repay**, **Send remittance** (simulated), **Remittances** history |
| Lender | **Lend** (Lumen Pools) |
| Insight | **Activity** feed, **Analytics** |
| Account | **Wallet**, **Settings** |
| Engagement | **Kingdom**: a gamified progress system with XP, level-ups and a progress widget that rewards good financial habits |
| i18n | English, Spanish, Tagalog |

**In progress now (open frontend work):**
- Full CI pipeline: lint, typecheck, unit, e2e, build and accessibility
- Unit tests for data and contract hooks and stores, plus a coverage gate
- Expanded **Playwright e2e** coverage of the core money flows
- `prefers-reduced-motion` support and a sound and animation mute setting
- Avatar upload in settings (currently "coming soon")
- Type safety cleanup (theme union, removing unsafe casts)
- Production Sentry setup (releases, source maps, PII scrubbing)
- README rewrite to match the actual stack and env vars

**Planned:** multi-wallet support through Stellar Wallets Kit (Albedo, Rabet, xBull), EURC and USDC stablecoins, and richer score insights.

---

## 6. FlowFi in depth (`flowfi`)

**FlowFi** is programmable payment streaming on Stellar: funds unlock **every second** instead of in monthly lumps.

### 6.1 Stream contract capabilities

| Category | Functions |
|---|---|
| **Create** | `create_stream`, `batch_create_streams`, `create_stream_with_cliff`, `create_step_vesting_stream`, `create_hybrid_cliff_stream`, `create_conditional_stream` (milestones), `create_allowance_stream` |
| **Manage** | `top_up_stream`, `top_up_from`, `pause_stream`, `resume_stream`, `modify_rate`, `transfer_recipient`, `cancel_stream`, `close_stream` |
| **Claim** | `withdraw`, `batch_withdraw`, `withdraw_and_swap`, `get_claimable_amount` |
| **Milestones & disputes** | `verify_and_unlock_milestone`, `set_stream_arbiter`, `request_dispute`, `resolve_dispute` |
| **Positions** | Stream positions as transferable assets (`mint_stream_position`, `get_positions_by_owner`) |
| **Protocol** | Protocol fees, protocol and emergency pause, emergency guardian, `upgrade` / `migrate`, TTL management |

```mermaid
stateDiagram-v2
    [*] --> Active: create_stream
    Active --> Paused: pause_stream
    Paused --> Active: resume_stream
    Active --> Active: top_up / modify_rate / withdraw
    Active --> Disputed: request_dispute
    Disputed --> Active: resolve_dispute
    Active --> Cancelled: cancel_stream (refund the unstreamed rest)
    Active --> Completed: fully streamed
    Completed --> Closed: close_stream
    Cancelled --> [*]
    Closed --> [*]
```

### 6.2 Backend, frontend and SDKs
- **Backend:** Express, Prisma, PostgreSQL, Redis, REST `v1` plus a **GraphQL** endpoint, health and metrics routes. Workers handle **Soroban events**, **stream runway** (warns before a stream runs dry), a **notification bot** and idempotency pruning.
- **Frontend:** Next.js with Tailwind. Screens include a dashboard, streams, incoming streams, activity, analytics and settings, plus a **batch stream wizard** with CSV upload.
- **SDKs:** `flowfi-sdk` (TypeScript), `flowfi-react` (hooks) and `flowfi-py` (Python).
- **Docs site:** Docusaurus, covering core concepts, quickstart, contract reference, API reference and SDK guides.
- **Local mode:** new contributors can run it with no wallet, no testnet funds and no RPC.

**In progress now:** GraphQL query cost limits, a broad test expansion (auth challenge expiry, admin replay, health readiness, graceful shutdown, CORS), and UX polish (streamed vs refunded progress bars, paused-stream badges, a CSV template download).

---

## 7. How LumensPay and FlowFi fit together

Today they are **two independent products sharing one philosophy and one stack**: non-custodial, Soroban-native, event-indexed.

**Proposed integrations** (future, not built yet):
- 💸 **Streamed loan disbursement:** pay out a LumensPay loan as a FlowFi stream.
- 🔁 **Auto-repayment streams:** repay a loan continuously from a salary stream.
- 📈 **Streams as credit signal:** a steady incoming FlowFi stream raises the Lumen Score.

---

## 8. Where everything stands today

| Component | Status |
|---|---|
| LumensPay contracts | ✅ Written and tested · 🛠️ hardening · ⏳ testnet deployment pending |
| LumensPay backend | ✅ Feature-complete API, indexer, cron jobs and webhooks · 🛠️ test and quality work |
| LumensPay frontend | ✅ Core borrower and lender screens, gamification, i18n · 🛠️ CI, tests, accessibility and polish ongoing |
| FlowFi contract | ✅ Rich streaming feature set |
| FlowFi backend, frontend and SDKs | ✅ Working · 🛠️ test coverage and UX polish ongoing |
| Governance | ✅ Multisig with timelock in place for LumensPay |

---

## 9. Future development (roadmap)

```mermaid
flowchart LR
    N["🛠️ NOW<br/>Contract hardening<br/>Frontend CI, tests, a11y<br/>FlowFi test expansion"] --> X["🧪 NEXT<br/>LumensPay testnet launch<br/>Multi-wallet support<br/>USDC and EURC"]
    X --> T["🔍 THEN<br/>Security audit and bounty<br/>Remittance API integrations<br/>IPFS metadata · Mobile app"]
    T --> L["🚀 LATER<br/>Risk-based auto-approval<br/>Dynamic rates · Insurance fund<br/>DAO governance"]
```

- **Phase 2, enhanced features:** real remittance API integrations, IPFS metadata for Remittance Passports, multi-currency (USDC, EURC), a mobile app.
- **Phase 3, advanced:** automated approvals from risk models, dynamic interest rates through the rate oracle, loan consolidation, score improvement tracking, off-chain ML scoring.
- **Phase 4, governance and scale:** DAO-governed protocol parameters, institutional lenders, cross-chain bridges.
- **Security track:** multisig approval for large loans, time-locked lender withdrawals, an insurance fund, a third-party audit and a bug bounty.
- **Ecosystem track:** the LumensPay × FlowFi integrations in section 7.

---

## 10. Contributing

Contribution work is posted **only** in the Lumens-pay Labs repositories, **[`flowfi`](https://github.com/Lumens-pay-Labs/flowfi)** and the LumensPay repos **[`lumenspay`](https://github.com/Lumens-pay-Labs/lumenspay)**, **[`lumenspay-backend`](https://github.com/Lumens-pay-Labs/lumenspay-backend)** and **[`lumenspay-frontend`](https://github.com/Lumens-pay-Labs/lumenspay-frontend)**, and always as **GitHub Issues**.

| Area | Typical issues |
|---|---|
| 📜 Contracts | Phase A hardening items, tests, fuzz invariants, gas and storage optimizations |
| ⚙️ Backend | Endpoints, indexer events, scoring, webhooks, test coverage |
| 🖥️ Frontend | Screens, wallet UX, accessibility, i18n, e2e tests |
| 🌊 FlowFi | Stream features, SDKs, GraphQL, docs site, tests |
| 📚 Docs | Guides, API references, diagrams |

➡️ See **[Types of work we post](contribution-work-types.md)** for issue types, labels, difficulty levels and the issue lifecycle.

---

## 11. How to review locally

**LumensPay backend**
```bash
git clone https://github.com/Lumens-pay-Labs/lumenspay-backend.git && cd lumenspay-backend
npm install && cp .env.example .env     # set DATABASE_URL
npm run migrate:up && npm run dev       # http://localhost:3001
npm test
```

**LumensPay frontend**
```bash
git clone https://github.com/Lumens-pay-Labs/lumenspay-frontend.git && cd lumenspay-frontend
npm install && npm run dev              # http://localhost:3000
```

**Contracts**
```bash
git clone https://github.com/Lumens-pay-Labs/lumenspay.git && cd lumenspay/contracts
cargo test
```

**FlowFi:** follow [`docs/DEVELOPMENT.md`](https://github.com/Lumens-pay-Labs/flowfi/blob/main/docs/DEVELOPMENT.md). Local mode needs no wallet and no testnet.

### Reviewer checklist
- [ ] Sign in with a wallet challenge and receive a JWT
- [ ] Simulate remittances and watch the **Lumen Score** change
- [ ] Preview an amortization schedule and request a loan (unsigned XDR returned)
- [ ] Confirm **no endpoint ever asks for a secret key**
- [ ] Check `GET /api/indexer/status` and the notifications SSE stream
- [ ] Walk through the dispute flow for a contested default
- [ ] Run `cargo test` on the contracts
- [ ] Create, pause and withdraw from a FlowFi stream in local mode

---

*✦ Built by [Lumens-pay Labs](https://github.com/Lumens-pay-Labs). Your remittances are your credit. Stream it. Send it. Lend it.*
