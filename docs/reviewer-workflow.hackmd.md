---
title: LumensPay · How the app works (Reviewer Workflow)
tags: LumensPay, Stellar, Soroban, Lumens-pay Labs
description: End-to-end workflow of LumensPay for reviewers
---

# ✦ LumensPay: How the App Works

> **Your remittances are your credit.**
> A reviewer's guide to the LumensPay workflow, from the first wallet connection to a repaid loan.

[TOC]

:::info
**Reviewer TL;DR**
LumensPay is a **non-custodial lending protocol on Stellar**. Migrant workers build a **Lumen Score** from their remittance and repayment history and borrow from **Lumen Pools** funded by lenders. Soroban smart contracts hold the rules and the money. This backend **builds unsigned transactions, indexes on-chain events, and serves scores, loans and notifications**. It never holds user keys or funds.
:::

---

## 1. Who uses LumensPay

| Actor | Goal | Main touchpoints |
|---|---|---|
| 👷 **Borrower** (remittance sender) | Turn a reliable sending history into fair credit | Remittances, Lumen Score, loan request and repayment |
| 💰 **Lender** | Earn transparent yield | Lumen Pools: deposit, withdraw, portfolio |
| 🛡️ **Admin / Operator** | Keep the protocol healthy | Loan approval, defaults, disputes, re-indexing, webhooks |
| ⛓️ **Soroban contracts** | Source of truth for money and state | Loan manager, lending pool, Remittance Passport NFT |

---

## 2. System at a glance

```mermaid
flowchart LR
    W["👛 Wallet<br/>(Freighter / Albedo)"] -->|signs XDR| FE["🖥️ LumensPay Web App<br/>Next.js"]
    FE -->|REST + SSE| API["⚙️ LumensPay Backend<br/>Express · TypeScript"]
    API -->|build unsigned tx / submit signed tx| RPC["🛰️ Soroban RPC"]
    RPC --> SC["📜 Soroban Contracts<br/>Loans · Pools · Remittance Passport"]
    IDX["🔄 Event Indexer"] -->|getEvents polling| RPC
    IDX --> DB[("🗄️ PostgreSQL")]
    API --> DB
    API --> CACHE[("⚡ Cache")]
    IDX -->|notifications + webhooks| API
    CRON["⏰ Cron jobs<br/>loan due check · score decay"] --> DB
```

:::success
**Core design principle: non-custodial.** The backend only ever returns an `unsignedTxXdr`. The user signs it in their own wallet, and the backend relays the `signedTxXdr` to Stellar.
:::

---

## 3. Workflow 1: Sign in with a Stellar wallet

No passwords. The user proves they own a wallet by signing a challenge.

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant W as Wallet
    participant API as Backend
    U->>API: POST /api/auth/challenge { publicKey }
    API-->>U: challenge message (nonce)
    U->>W: sign challenge
    W-->>U: signature (ed25519, base64)
    U->>API: POST /api/auth/login { publicKey, signature }
    API->>API: verify 64-byte signature against publicKey
    API-->>U: JWT session token
    U->>API: GET /api/auth/verify (Bearer JWT)
```

---

## 4. Workflow 2: Remittances build the Lumen Score

```mermaid
flowchart TD
    A["Borrower records a remittance<br/>POST /api/remittances"] --> B["Signs & submits on-chain<br/>POST /api/remittances/:id/submit"]
    B --> C["Contracts emit ScoreUpdated"]
    C --> D["Indexer stores event"]
    D --> E["Lumen Score updated<br/>(clamped 300–850)"]
    E --> F["GET /api/score/:userId<br/>GET /api/score/:userId/breakdown"]
    G["⏰ Daily 02:00 score decay<br/>−5 pts per inactive month, floor 300"] --> E
```

- **Lumen Score** ranges from **300 to 850**, like a familiar credit score.
- The **Remittance Passport** NFT is the on-chain proof of a sender's track record.
- Inactivity slowly lowers the score, so it always reflects *recent* reliability.
- New users can try it with mocked data: `POST /api/simulate`, `GET /api/history/:userId`.

---

## 5. Workflow 3: Borrowing a Fair Loan

```mermaid
sequenceDiagram
    autonumber
    actor B as Borrower
    participant API as Backend
    participant W as Wallet
    participant SC as Loan Contract
    participant IDX as Indexer
    B->>API: GET /api/loans/config
    B->>API: POST /api/loans/amortization-preview
    API-->>B: repayment schedule (no hidden fees)
    B->>API: POST /api/loans/request
    API-->>B: unsignedTxXdr
    B->>W: sign
    B->>API: POST /api/loans/submit { signedTxXdr }
    API->>SC: submit transaction
    SC-->>IDX: LoanRequested
    Note over API,SC: Admin reviews: POST /api/admin/approve-loan
    SC-->>IDX: LoanApproved → funds sent from the Lumen Pool
    IDX-->>B: notification (SSE /api/notifications/stream)
```

**Loan lifecycle (on-chain events indexed by the backend):**

```mermaid
stateDiagram-v2
    [*] --> Requested: LoanRequested
    Requested --> Approved: LoanApproved
    Requested --> Rejected: LoanRejected
    Requested --> Cancelled: LoanCancelled
    Approved --> Repaid: LoanRepaid
    Approved --> Extended: LoanExtended
    Approved --> Refinanced: LoanRefinanced
    Extended --> Repaid
    Refinanced --> Repaid
    Approved --> Defaulted: LoanDefaulted
    Defaulted --> Liquidated: LoanLiquidated
    Defaulted --> Contested: borrower contests
    Contested --> Approved: dispute resolved
    Repaid --> [*]
```

---

## 6. Workflow 4: Repaying, defaults and disputes

1. **Repay:** `POST /api/loans/:loanId/repay` returns an unsigned tx. The borrower signs and submits it via `/api/loans/:loanId/submit`, and the contract emits `LoanRepaid`, which raises the Lumen Score.
2. **Due checks:** a cron job runs **hourly**, behind a distributed lock so only one instance runs. It finds overdue loans and flags them.
3. **Default:** overdue loans can be marked defaulted (`/mark-defaulted`, `/api/admin/check-defaults`), and the contract emits `LoanDefaulted`.
4. **Fairness by design:** borrowers can **contest a default** (`POST /api/loans/:loanId/contest-default`). Admins review it under `/api/admin/disputes` and resolve or reject it.

---

## 7. Workflow 5: Lenders and Lumen Pools

```mermaid
flowchart LR
    L["💰 Lender"] -->|POST /api/pool/build-deposit| U1["unsignedTxXdr"]
    U1 -->|sign in wallet| S1["POST /api/pool/submit"]
    S1 --> P[("Lumen Pool contract")]
    P -->|funds| LOANS["Approved loans"]
    LOANS -->|repayments + interest| P
    L -->|GET /api/pool/stats<br/>GET /api/pool/depositor/:address| V["Yield & portfolio"]
    L -->|POST /api/pool/build-withdraw| P
```

Pool safety events are indexed too: `PoolPaused`, `PoolUnpaused`, `DepositCapUpdated` and `WithdrawalCooldownUpdated`.

---

## 8. Workflow 6: Indexer, notifications and webhooks

```mermaid
flowchart TD
    RPC["Soroban RPC getEvents"] --> IDX["Event Indexer<br/>resumes from last ledger"]
    IDX -->|dedupe + decode XDR| DB[("PostgreSQL")]
    IDX -->|bad events| Q["Quarantine<br/>/api/admin/quarantine-events"]
    Q -->|reprocess| IDX
    IDX --> N["In-app notifications<br/>SSE /api/notifications/stream"]
    IDX --> WH["Webhooks with retries<br/>/api/admin/webhooks"]
```

---

## 9. How to review it locally

```bash
git clone https://github.com/Lumens-pay-Labs/lumenspay-backend.git
cd lumenspay-backend
npm install
cp .env.example .env        # set DATABASE_URL to a local PostgreSQL
npm run migrate:up
npm run dev                 # API on http://localhost:3001 (PORT in .env)
npm test                    # Jest + Supertest suite
```

Most routes (auth, score, loans, indexer, admin, remittances) are also available under the versioned prefix `/api/v1/...`.

### Reviewer checklist

- [ ] Sign in with a wallet challenge and receive a JWT
- [ ] Simulate remittances and watch the **Lumen Score** change
- [ ] Preview an amortization schedule, then request a loan (unsigned XDR returned)
- [ ] Confirm the backend **never** asks for a secret key
- [ ] Check `GET /api/indexer/status` and recent events
- [ ] Open the notifications SSE stream and trigger an event
- [ ] Review the dispute flow for contested defaults

---

:::warning
**Scope note:** LumensPay is under active development. The workflows above describe the current `main` branch. Open work is tracked as GitHub Issues (see [Types of work we post](contribution-work-types.md)).
:::

*✦ Built by [Lumens-pay Labs](https://github.com/Lumens-pay-Labs). Your remittances are your credit.*
