# Bank of Fiji — Demo Presentation Plan
### CS415 Group 3 | Semester 1, 2026 | Share with all team members before the demo

---

## Overview

**Total time target:** ~20–25 minutes
**Format:** Live system demo + design discussion
**Goal:** Show a working banking system, demonstrate each member's contribution, and highlight the software engineering principles applied

---

## Speaker Assignments at a Glance

| Segment | Speaker | Time |
|---|---|---|
| 1. Intro & Project Overview | Sanjeet Chand | ~2 min |
| 2. Architecture & Design Patterns (MVC + SOLID) | Sanjeet Chand | ~5 min |
| 3. Backend Demo — Auth, Accounts & Transfers | Nishal Prasad + Shyna Bi | ~6 min |
| 4. Backend Demo — Statements, Loans & Tax | Shyna Bi | ~3 min |
| 5. Frontend Demo — Full User Journey | Sultan Daniyal | ~5 min |
| 6. Agile Process & Testing | Sanjeet Chand | ~2 min |
| 7. Q&A | All | ~2 min |

---

## Segment 1 — Project Introduction
**Speaker: Sanjeet Chand**

- Introduce the team and their roles
- State the problem: "We built a full-stack online banking system for Bank of Fiji"
- Briefly list core features delivered:
  - Registration & login with JWT authentication
  - Account management (Simple Access & Savings)
  - Fund transfers with OTP security for amounts over $500
  - Bill payments and scheduled automatic payments
  - Bank statements in JSON and downloadable PDF
  - FRCS year-end tax summary for residents

**Talking point:** "Everything you see today is running on a real PostgreSQL database, a real REST API, and a React frontend — no mocking at the system level."

---

## Segment 2 — Architecture & Design Patterns
**Speaker: Sanjeet Chand**

This is the key technical segment for the lecturer. Walk through the design consciously.

### 2a — Layered Architecture (MVC)

Draw attention to the request flow diagram:

```
Browser (React SPA)
        |  HTTPS · JSON · HttpOnly Cookie
        v
Middleware Layer  →  Logger · Rate Limiter · JWT Auth
        v
Controller Layer  →  Parse HTTP, call service, return JSON
        v
Service Layer     →  ALL business logic lives here
        v
Data Layer        →  Sequelize ORM → PostgreSQL
```

**Key points to make:**
- Controllers are intentionally thin — they only parse the request and return a response
- ALL business rules live in services — balance checks, OTP validation, interest calculations
- Models only handle database schema and queries
- "This means if the lecturer wanted to replace our React frontend with a mobile app tomorrow, zero backend code changes would be needed"

**Concrete example to say out loud:**
> "When a user transfers money, the request hits `TransactionController`, which calls `TransferService`. The service checks the balance, validates the OTP if required, and opens an atomic database transaction. The controller never sees any of that logic — it just gets a result and sends JSON back."

---

### 2b — SOLID Principles

Walk through each principle with a real example from the codebase.

**S — Single Responsibility**
- `AuthService` does authentication only
- `TransferService` does money transfers only
- `NotificationService` does SMS/notifications only
- "Each service has exactly one reason to change"

**O — Open / Closed**
- `NotificationService` is the best example
- In development it logs OTPs to the console (no real SMS sent)
- In production it calls the Twilio API
- Adding an email notification channel in the future requires zero changes to existing code — just a new strategy class

**L — Liskov Substitution**
- Services depend on Sequelize model interfaces, not concrete database drivers
- Swapping PostgreSQL for MySQL requires no changes to any service file

**I — Interface Segregation**
- `BillPaymentService` has no knowledge of `AuthService`
- Controllers only import the specific service they need
- No monolithic "BankingService" class that does everything

**D — Dependency Inversion**
- Services call `Account.decrement(...)` — they do not write raw SQL
- They depend on the Sequelize abstraction, not the underlying DB engine

---

### 2c — GoF Design Patterns (quick mention)

| Pattern | Where |
|---|---|
| **Repository** | Sequelize ORM abstracts all DB access — services ask *what*, not *how* |
| **Singleton** | `config/db.ts` — one DB connection shared across the app |
| **Strategy** | `NotificationService` — console in dev, Twilio in prod |
| **Observer** | Transfer completion emits an event; NotificationService and audit logger react independently |
| **Factory** | `AccountService` — creates Simple Access or Savings accounts with their specific rules |
| **Chain of Responsibility** | Middleware chain: Logger → Rate Limiter → JWT Auth → Controller → Error Handler |

---

## Segment 3 — Backend Demo: Auth, Accounts & Transfers
**Speakers: Nishal Prasad (Auth + Transfers) | Shyna Bi (Accounts + Bill Payments)**

### Nishal Prasad presents:

**A. Authentication**
- Open Swagger UI (`http://localhost:3002/api-docs`)
- Show `POST /api/auth/register` — register a new user
- Show `POST /api/auth/login` — login and point out the JWT is set as an HttpOnly cookie
  - Explain: "The token is never accessible to JavaScript — this protects against XSS attacks"
- Show `POST /api/auth/logout` — clears the cookie server-side

**B. Fund Transfers with OTP**
- Show `POST /api/transactions/transfer` with amount ≤ $500 — proceeds directly
- Show the same with amount > $500 — gets rejected with `OTP_REQUIRED`
- Show `POST /api/auth/otp/send` — sends OTP (logged to console in dev)
- Re-submit transfer with the OTP code — succeeds
- **Highlight:** "The backend enforces this regardless of what the frontend does. A direct API call without a valid OTP is rejected — the frontend check is just UX."

### Shyna Bi presents:

**C. Accounts**
- Show `GET /api/accounts` — lists the user's accounts
- Show `POST /api/accounts/create` — create a Savings account
- Show `GET /api/accounts/:id/balance`

**D. Bill Payments**
- Show `GET /api/billers/saved` — the user's saved billers
- Show `POST /api/transactions/bills/pay` — pay a bill
- Point out the backend rule: only Simple Access accounts can pay bills, savings accounts are rejected
- Show `POST /api/transactions/bills/schedule` — schedule a recurring payment

---

## Segment 4 — Backend Demo: Statements, Loans & Tax
**Speaker: Shyna Bi**

**E. Bank Statements**
- Show `GET /api/statements?from=2026-01-01&to=2026-03-31` — filtered transaction history
- Show `GET /api/statements/pdf` — triggers a PDF download
- "This uses PDFKit to generate a real formatted statement server-side"

**F. Loans**
- Show `GET /api/loans/products` — available loan types
- Show `POST /api/loans/apply` — submit a loan application
- Show `GET /api/loans/:id/status` — check status

**G. FRCS Tax Summary**
- Show `GET /api/tax/interest/:year` — interest earned for a given tax year
- Briefly explain: "Fiji residents must report bank interest to FRCS. This endpoint calculates and summarises it for the year-end."

---

## Segment 5 — Frontend Demo: Full User Journey
**Speaker: Sultan Daniyal**

Open the browser at `http://localhost:5173` and walk through the complete user flow.

**Step 1 — Registration & Login**
- Register a new user account
- Log in — point out the session is stored without exposing the JWT to JavaScript

**Step 2 — Dashboard**
- Show the account overview
- Highlight the balance display and account type labelling

**Step 3 — Transfer Money**
- Transfer an amount under $500 — completes immediately
- Transfer an amount over $500 — OTP input field appears
- Enter the OTP from the console (dev mode) — transfer completes
- "The UI enforces the same two-step flow the backend requires"

**Step 4 — Bill Payment**
- Select a saved biller from the dropdown
- Choose the Simple Access account
- Submit the payment and show the success state

**Step 5 — Bank Statement**
- Navigate to the Statements page
- Apply date filters
- Download the PDF statement

**Step 6 — Scheduled Payments**
- Show the scheduled payment setup screen
- Explain the frequency options (weekly, fortnightly, monthly)

**Key talking point for Sultan:**
> "The frontend uses React 19 with TypeScript and Tailwind CSS. All API calls go through a single `services/api.ts` file — the UI never constructs raw fetch calls. Session state is managed in sessionStorage without ever touching the JWT itself."

---

## Segment 6 — Agile Process & Testing
**Speaker: Sanjeet Chand**

**Agile / Scrum**
- Three sprints across the semester
- GitHub Projects board used for task tracking with story points
- Show the GitHub Projects board briefly if time allows
- Branch strategy: `dev` has branch protection — all features merged via pull request with code review
- "Definition of Done: feature branch → pull request → code review → merge to dev"

**Testing (TDD)**
- TDD was applied to the four core financial services where correctness is non-negotiable
- Show `backend/src/tests/services/AuthService.test.ts` briefly
- Tests written before implementation — red → green → refactor cycle
- Coverage targets: AuthService ≥ 85%, TransferService ≥ 90%
- "We chose TDD for financial services because a bug in money transfer logic is a data integrity issue, not just a UI glitch"

---

## Segment 7 — Q&A
**All members**

Anticipated questions and who should answer:

| Question | Answer by |
|---|---|
| Why did you choose Express over other frameworks? | Sanjeet |
| How does the OTP flow work end to end? | Nishal |
| How are atomic transactions implemented? | Nishal |
| Why HttpOnly cookies instead of localStorage? | Sultan / Sanjeet |
| How does the scheduled payment cron work? | Shyna |
| What was the hardest feature to implement? | Whoever feels confident |
| How would you scale this in production? | Sanjeet |

---

## Each Member's Contribution Summary (for reference during Q&A)

| Member | Key Contributions |
|---|---|
| **Sanjeet Chand** | Project management, repo setup, GitHub Wiki, architecture decisions, CLAUDE.md, sprint coordination |
| **Shyna Bi** | DB schema, registration API, accounts API, OTP/SMS service, bill payment backend, PDF statements, loans, FRCS tax |
| **Nishal Prasad** | Login/logout, JWT middleware, fund transfer (atomic + OTP), transaction history, bank statements, scheduled payments |
| **Sultan Daniyal** | All frontend pages — login, dashboard, transfers, bill payments, statements, loans, scheduled payments |

---

## Pre-Demo Checklist (complete before presenting)

- [ ] PostgreSQL running locally
- [ ] Backend running: `cd backend && npm run dev` (port 3002)
- [ ] Frontend running: `cd frontend && npm run dev` (port 5173)
- [ ] Swagger UI accessible at `http://localhost:3002/api-docs`
- [ ] At least one test user account ready in the database (or register live during the demo)
- [ ] At least one saved biller in the database for the bill payment demo
- [ ] Console visible to show OTP codes during the transfer demo
- [ ] PDF viewer installed to open the downloaded statement

---

## Tips for the Presentation

- **Speak to the design, not just the feature.** When showing a transfer, don't just say "it transfers money" — say "the service layer performs an atomic database transaction so partial failure is impossible."
- **Reference MVC explicitly** when switching between Swagger (backend) and the browser (frontend).
- **Mention SOLID by name** when explaining the notification strategy or service separation — the lecturer is specifically looking for these.
- **If something breaks live** — stay calm, explain what the endpoint does and why it's designed that way. The design discussion carries more marks than a flawless demo.
- **Keep it moving** — don't dwell on any single screen. The goal is breadth + depth on the design, not an exhaustive feature walkthrough.

---

*CS415 Group 3 — Bank of Fiji | University of the South Pacific | Semester 1, 2026*
