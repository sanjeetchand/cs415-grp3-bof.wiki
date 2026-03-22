# Bank of Fiji — System Design Presentation
### CS415 Advanced Software Engineering | Group 3 | Semester 1, 2026

---

## Slide 1 — Project Overview

**Bank of Fiji (BoF)** is a full-stack online banking system built as part of CS415.

| | |
|---|---|
| **Frontend** | React 19 + TypeScript + Tailwind CSS |
| **Backend** | Node.js + Express + TypeScript |
| **Database** | PostgreSQL via Sequelize ORM |
| **Auth** | JWT in HttpOnly cookie |
| **Testing** | Jest + ts-jest + Supertest |

**Core features delivered:**
- User registration & login with JWT sessions
- Account management (Simple Access & Savings)
- Fund transfers with OTP verification (>$500)
- Bill payments & scheduled payments
- Bank statements (JSON + PDF download)
- FRCS year-end tax summary generation

---

## Slide 2 — System Architecture

The system follows a strict **client-server separation** across five layers.

```
Browser (React SPA)
        |
        |  HTTPS · JSON · HttpOnly Cookie
        v
Middleware Layer  →  Logger · Rate Limiter · JWT Auth
        |
        v
Controller Layer  →  Parse HTTP, call service, return JSON
        |
        v
Service Layer     →  ALL business logic lives here
        |
        v
Data Layer        →  Sequelize ORM → PostgreSQL
```

**Key constraint:** The frontend has zero direct database access.
Every interaction goes through the REST API — the frontend can be replaced by a mobile app without touching any backend code.

---

## Slide 3 — Layered Architecture (MVC)

The most important structural decision. Every request flows through exactly three backend layers:

| Layer | Responsibility | Rule |
|---|---|---|
| **Controller** | Parse HTTP request, return JSON response | No business logic |
| **Service** | All business rules and decisions | No HTTP knowledge |
| **Model** | Database schema and queries | No business logic |

**Example — Fund Transfer:**

```
POST /api/transactions/transfer
  → TransactionController  (validates input shape, calls service)
  → TransferService        (checks balance, OTP, executes atomic debit+credit)
  → Account model          (Sequelize query to update balance)
  → Response               (JSON success/failure)
```

Each layer can be tested and changed independently.
Changing the database engine requires zero changes to service code.

---

## Slide 4 — SOLID Principles

### S — Single Responsibility
Each service has exactly one job:
- `AuthService` → authentication only
- `TransferService` → money transfers only
- `NotificationService` → SMS/notifications only
- `StatementService` → statement generation only

Controllers are thin: parse request → call service → return JSON. Nothing else.

---

### O — Open / Closed
`NotificationService` is open for extension, closed for modification.

```typescript
// Dev strategy: log to console
// Prod strategy: call Twilio API
// Adding a future email strategy requires zero changes to existing code
const notify = process.env.NODE_ENV === 'production'
  ? new TwilioNotifier()
  : new ConsoleNotifier();
```

New notification channels (email, push) can be added without modifying existing code.

---

### L — Liskov Substitution
The service layer depends on Sequelize model abstractions.
Swapping PostgreSQL for MySQL or SQLite requires no changes to any service — the ORM interface remains identical.

---

### I — Interface Segregation
Domain services are kept separate rather than one monolithic service class.
Controllers only depend on the specific service they need — `BillPaymentService` has no knowledge of `AuthService`.

---

### D — Dependency Inversion
Services depend on abstractions (Sequelize model interfaces), not concrete database implementations.
`TransferService` calls `Account.decrement(...)` — it does not write raw SQL or know which DB engine is running.

---

## Slide 5 — GoF Design Patterns

### Repository Pattern
The ORM (Sequelize) acts as a repository — a clean interface between the service layer and the database.
Services ask *what* they need without knowing *how* it is stored.

---

### Singleton Pattern
The database connection is created once at startup and shared across the entire application.

```typescript
// config/db.ts — one instance, imported everywhere
const sequelize = new Sequelize(process.env.DATABASE_URL);
export default sequelize;
```

Prevents resource waste and ensures consistent state across requests.

---

### Strategy Pattern
`NotificationService` swaps its SMS strategy based on environment:
- **Development** → log OTP to console (no real SMS)
- **Production** → dispatch via Twilio API

Same interface, different strategy. Testable and environment-safe.

---

### Observer Pattern
When a transfer completes, `TransferService` emits a `transaction.completed` event.
`NotificationService` and the audit logger observe and react independently.
The transfer service does not call them directly — concerns stay separated.

---

### Factory Pattern
`AccountService` uses a factory to create accounts:
- `simple_access` → applies $2.50/month maintenance fee, no interest
- `savings` → applies 2% annual interest, no maintenance fee

Account-type-specific rules are isolated in the factory, not scattered in conditionals.

---

### Chain of Responsibility (Middleware Chain)
Every request passes through a chain before reaching any controller:

```
Request → Logger → Rate Limiter → JWT Auth → Controller → Error Handler
```

Each middleware either forwards the request or short-circuits it with an error response.
This is Express's built-in pattern and maps directly to Chain of Responsibility.

---

## Slide 6 — Security Design

### JWT in HttpOnly Cookie
The JWT is never stored in `localStorage`. On login, the server sets:

```typescript
res.cookie('token', jwt, {
  httpOnly: true,   // JavaScript cannot read this — XSS-safe
  secure: true,     // HTTPS only in production
  sameSite: 'strict' // CSRF protection
});
```

`localStorage` is readable by any JavaScript on the page. A single XSS vulnerability lets an attacker steal the token. An `HttpOnly` cookie cannot be read by JavaScript at all.

---

### OTP for High-Value Transfers
Transfers above $500 require a one-time password sent via SMS.

```
Amount ≤ $500  →  transfer proceeds directly
Amount > $500  →  OTP sent to registered phone
                  User enters code
                  Backend verifies before opening DB transaction
```

OTP rules: 5-minute expiry · max 3 attempts · single-use · invalidated on re-issue.

Backend enforcement is independent of the frontend — a direct API call without a valid OTP is rejected regardless.

---

### Atomic Money Transfers
Money operations use database transactions to guarantee atomicity.

```typescript
const t = await sequelize.transaction();
try {
  await Account.decrement('balance', { by: amount, where: { id: from }, transaction: t });
  await Account.increment('balance', { by: amount, where: { id: to },   transaction: t });
  await Transaction.create({ ... }, { transaction: t });
  await t.commit();
} catch {
  await t.rollback(); // both operations reversed — no partial state
}
```

If the debit succeeds but the credit fails, both are rolled back. Money cannot be lost or duplicated.

---

### UUID Primary Keys
All public-facing tables use UUID v4 primary keys instead of auto-incrementing integers.

Sequential integers expose enumeration attacks — an attacker can probe `/api/accounts/1`, `/api/accounts/2`.
UUIDs are non-guessable, eliminating this attack surface with no added middleware complexity.

---

## Slide 7 — Error Handling Strategy

**Golden rule:** every error has two audiences — the user (friendly message) and the developer (full detail). Stack traces are never sent to the client.

### AppError — Custom Error Class
```typescript
throw new AppError('Insufficient funds.', 400, 'INSUFFICIENT_FUNDS');
//                  userMessage           statusCode  machineCode
```

One consistent error shape across the entire system.

### Global Error Handler
Registered as the last middleware in `app.ts`. Catches all errors — intentional and unexpected.
Logs full detail server-side. Returns only the safe `userMessage` to the client.

### Consistent API Response Shape
```json
{ "success": true,  "data": { ... }, "message": "Transfer completed." }
{ "success": false, "message": "Insufficient funds.", "code": "INSUFFICIENT_FUNDS" }
```

The frontend always knows what to expect — no brittle response parsing.

---

## Slide 8 — Test-Driven Development (TDD)

TDD was applied to the core financial services where correctness is non-negotiable.

| Service | Coverage Target | Approach |
|---|---|---|
| `AuthService` | ≥ 85% | Tests written before implementation |
| `TransferService` | ≥ 90% | Tests written before implementation |
| `AccountService` | ≥ 80% | Tests written before implementation |
| `TaxService` | ≥ 70% | Tests written before implementation |

**TDD cycle applied:**
1. Write a failing test that describes expected behaviour
2. Write the minimum code to make it pass
3. Refactor — clean up without breaking tests

Tests cover: happy paths · edge cases · error conditions (OTP_EXPIRED, INSUFFICIENT_FUNDS, AUTH_FAILED, TIN_EXISTS).

Controllers, routes, and frontend are tested after implementation (integration/UAT).

---

## Slide 9 — Agile Process

The project was managed using **Scrum** across three sprints.

| Sprint | Focus | Key Deliverables |
|---|---|---|
| Sprint 1 | Foundation | Login/logout, DB schema, project structure, GitHub setup |
| Sprint 2 | Core Banking | Transfers, bill payments, OTP, statements, scheduled payments |
| Sprint 3 | Advanced Features | Loans, FRCS tax summaries, UAT, PDF statements |

**GitHub Projects** was used to track tasks with story points, sprint boards, and pull request reviews.

**Branch strategy:**
- `main` — submission-ready only
- `dev` — active development, branch protection enforced
- Feature branches: `<id>-<short-desc>` merged via pull request

**Definition of Done:** feature branch → pull request → code review → merge to `dev`.

---

## Slide 10 — Key Design Decisions Summary

| Decision | Rationale |
|---|---|
| Client-server separation | Frontend replaceable by mobile app without touching backend |
| Services own all business logic | Controllers stay thin; logic is testable in isolation |
| HttpOnly cookie for JWT | XSS-safe — JavaScript cannot read the token |
| Atomic DB transactions for money | Prevents partial transfer state (money lost/duplicated) |
| UUID primary keys | Prevents account enumeration attacks |
| OTP for transfers >$500 | Two-factor authorisation for high-value operations |
| Strategy pattern for notifications | Dev environment never sends real SMS |
| Global error handler | Consistent error format; stack traces never reach client |
| Sequelize ORM | DB engine swappable without rewriting service code |
| TDD on financial services | Correctness guaranteed before features shipped |

---

*CS415 Group 3 — Bank of Fiji | University of the South Pacific | Semester 1, 2026*
