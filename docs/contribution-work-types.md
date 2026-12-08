# ✦ Types of Work We Post: LumensPay

> **Your remittances are your credit.** Help us build it.

All LumensPay and FlowFi work is posted as **GitHub Issues** in the [Lumens-pay Labs](https://github.com/Lumens-pay-Labs) repositories. Every issue states the problem, the expected outcome, the files involved and clear **acceptance criteria**, so a contributor knows exactly when the work is done.

---

## 🧭 Where work is posted

| Repository | Typical work |
|---|---|
| [`lumenspay-backend`](https://github.com/Lumens-pay-Labs/lumenspay-backend) | API endpoints, Soroban event indexer, Lumen Score logic, cron jobs, webhooks |
| [`lumenspay-frontend`](https://github.com/Lumens-pay-Labs/lumenspay-frontend) | Borrower and lender dashboards, wallet UX, accessibility, i18n |
| [`lumenspay`](https://github.com/Lumens-pay-Labs/lumenspay) | Soroban contracts (loans, Lumen Pools, Remittance Passport NFT) and full-stack integration |
| [`flowfi`](https://github.com/Lumens-pay-Labs/flowfi) | Payment streaming contract, backend, frontend, SDKs (TS, React, Python) and docs site |

> Contribution work is posted **only** in these four Lumens-pay Labs repositories.

---

## 🛠️ The types of work

### 🐛 1. Bug fixes · label `bug`
Something behaves differently from what the code, docs or contract promise.
- Lumen Score not clamped correctly, or decay applied twice
- Indexer missing or duplicating events after a restart
- Loan amortization rounding errors
- Wrong HTTP status codes or validation messages
- 🌊 FlowFi: claimable-amount drift after `pause`/`resume`, or runway warnings firing late

**Each issue includes:** steps to reproduce, expected vs actual behaviour, logs or a failing request, and the affected endpoint or file.

### ✨ 2. New features · label `enhancement`
New capabilities that move the product forward.
- New endpoints, e.g. a Lumen Score history timeline or a lender yield breakdown
- New indexed contract events and the notifications they trigger
- Remittance Passport NFT metadata improvements
- Admin tooling for disputes, quarantine and webhooks
- 🌊 FlowFi: new stream types, batch payroll UX, SDK methods in TS, React and Python

**Each issue includes:** user story, proposed API shape or UI, data model changes and acceptance criteria.

### 📚 3. Documentation · label `documentation`
Making LumensPay easy to understand, run and review.
- API reference for each route group (`/api/loans`, `/api/pool`, …)
- Architecture and workflow diagrams (see the [reviewer workflow](reviewer-workflow.hackmd.md))
- Setup guides, environment variable reference, troubleshooting
- Code comments and JSDoc for core services

### 🧪 4. Testing · label `testing`
Raising confidence in money-handling code.
- Unit tests for scoring, decay and amortization logic
- Integration tests (Jest + Supertest) for loan, pool and auth flows
- Indexer tests with mocked Soroban RPC responses
- Regression tests for every fixed bug
- 🌊 FlowFi: stream contract tests, API edge cases (auth expiry, CORS, graceful shutdown)

**Each issue includes:** the target module, scenarios to cover and an expected coverage goal.

### 🔐 5. Security & reliability · label `security`
- Input validation hardening (Zod schemas)
- Rate limiting and abuse prevention
- Signature and JWT verification edge cases
- Making sure the backend **never** handles secret keys (non-custodial guarantee)

> Real vulnerabilities are **not** posted publicly. Report them privately via the repository's **Security → Report a vulnerability** tab.

### ⚙️ 6. DevOps & performance · label `infra`
- CI improvements (GitHub Actions), Docker images, migrations
- Caching, query optimisation, indexer throughput
- Observability: logging, metrics, health checks

### ♿ 7. UX & accessibility (frontend) · label `accessibility`
- Accessible components, keyboard navigation, contrast
- Clear wallet signing flows and error states
- Translations for the communities LumensPay serves

---

## 🎯 Difficulty levels

| Level | Who it's for | Example |
|---|---|---|
| 🟢 `good first issue` | First-time contributors | Fix a validation message, add a missing test, improve a README section |
| 🟡 `help wanted` | Contributors who know the stack | New endpoint, indexer event support, integration tests |
| 🔴 complex | Experienced Stellar/Soroban developers | Contract integration, score model changes, refinancing flows |

---

## 📝 How an issue moves

```mermaid
flowchart LR
    A["📝 Issue posted<br/>with labels + acceptance criteria"] --> B["🙋 Contributor comments<br/>to be assigned"]
    B --> C["👤 Maintainer assigns"]
    C --> D["🍴 Fork → branch → code + tests"]
    D --> E["🔁 Pull request<br/>'Closes #issue'"]
    E --> F["✅ CI passes + review"]
    F --> G["🎉 Merged & issue closed"]
```

### Issue template we use

```markdown
## Summary
What needs to be done and why it matters for LumensPay users.

## Context
Relevant files, endpoints, contracts or screenshots.

## Tasks
- [ ] ...
- [ ] ...

## Acceptance criteria
- [ ] Behaviour X works as described
- [ ] Tests added or updated and passing
- [ ] Docs updated if behaviour changed
```

### Ground rules
- **One issue per pull request**, and link it with `Closes #<number>`.
- Ask to be assigned before starting, so nobody duplicates work.
- Add or update tests for any logic you change.
- Keep pull requests focused. Small and reviewable beats large and risky.

---

*✦ Built by [Lumens-pay Labs](https://github.com/Lumens-pay-Labs). Every issue helps someone turn their remittances into credit.*
