# 🧱 Design Patterns, Project Structure & Error Handling

> Bank of Fiji Online Banking System — CS415 Advanced Software Engineering
> Group 3 | Semester 1, 2026 | University of the South Pacific

---

## Overview

This page documents the **design decisions, folder structure, design patterns, and error handling strategy** used in the BoF system. It serves as a reference for the whole team during development and can be updated as the project evolves.

---

## 📁 Project Folder Structure

The project has **two completely separate codebases** — backend and frontend — inside a single repository. This reflects the client-server architecture required by the assignment.

```
cs415-grp3-bof/
├── backend/
│   ├── controllers/        ← Route handlers (thin layer, no business logic)
│   ├── services/           ← All business logic lives here
│   ├── models/             ← Database tables / ORM model definitions
│   ├── middleware/         ← Auth, error handler, rate limiter, logger
│   ├── routes/             ← URL routing definitions
│   ├── utils/              ← Helpers: token gen, OTP, PDF, AppError class
│   ├── config/             ← DB config, environment variables
│   ├── app.ts              ← Express app setup + middleware registration
│   └── server.ts           ← Entry point, process error handlers
│
├── frontend/
│   ├── pages/              ← Login, Dashboard, Transfer, Statements, Loans
│   ├── components/         ← Reusable UI elements (navbar, modals, cards)
│   ├── services/           ← API call functions (axios wrappers)
│   ├── utils/              ← Token storage, date/currency formatters
│   └── index.html / main.ts
│
├── .env                    ← Environment variables (NEVER commit to GitHub)
├── .env.example            ← Template showing required variables
├── .gitignore
└── README.md               ← Setup + run instructions for demo
```

> **Key constraint:** The frontend has zero direct database access. Every interaction goes through the REST API. This ensures the frontend can be swapped out (e.g., replaced by a mobile app in Assignment 2) without touching any backend code.

---

## 🎨 Design Patterns in Use

The following patterns are applied across the BoF system. These are standard GoF (Gang of Four) and architectural patterns.

### 1. Layered Architecture (MVC variant)

The most important structural pattern. Every HTTP request flows through exactly three layers:

```
Request → Controller → Service → Model (DB) → Response
```

- **Controllers** handle HTTP — they parse the request and return JSON. Nothing else.
- **Services** contain business rules — they don't know about HTTP or JSON.
- **Models** represent database tables — they don't contain business logic.

This separation means each layer can be tested and changed independently.

---

### 2. Repository Pattern

The ORM (Sequelize / Prisma / SQLAlchemy) acts as a repository — a clean interface to the database. The service layer asks *what* it needs ("give me the user with this email") without knowing *how* it's stored. This means swapping from SQLite (dev) to PostgreSQL (production) requires zero changes to service code.

---

### 3. Singleton Pattern

The database connection and the application logger are singletons — one instance is created once at startup and shared across the entire application. Creating multiple DB connections would waste resources and cause inconsistent state.

```javascript
// config/db.js — created once, imported everywhere
const sequelize = new Sequelize(process.env.DB_URL);
module.exports = sequelize;
```

> Key advantage: controlled access to a shared resource. Key disadvantage: harder to test in isolation.

---

### 4. Strategy Pattern

Applied in two distinct areas of the system.

#### 4a. Account Fee Strategy (Assignment 3 — primary use)

Each account type has a different fee rule. Rather than embedding `if/else` logic inside `FeeService`, each rule is encapsulated in its own class that implements a shared interface. Adding a new account type in the future requires only a new strategy class — `FeeService` does not change.

```
interface IAccountFeeStrategy {
    calculateFee(account, lastMonthTxns[], config): number
}
```

| Account Type | Concrete Strategy | Rule |
|---|---|---|
| `simple_access` | `SimpleAccessFeeStrategy` | Returns `config.fee_amount` flat ($0.90/month) |
| `savings` | `SavingsFeeStrategy` | Returns `(withdrawals - freeAllowance) × fee_amount`; first withdrawal is free |
| `business` | `BusinessFeeStrategy` | Returns `fee_amount` ($20) if net incoming transfers < `threshold` ($2000), else $0 |

`FeeService` holds a `Map<AccountType, IAccountFeeStrategy>` and dispatches to the correct strategy per account at fee-run time. All three strategies receive the active `FeeConfiguration` record — fee amounts and thresholds are **not hard-coded** in the strategy classes; they are stored in the `fee_configurations` database table and configurable by an admin.

```typescript
// FeeService — strategy dispatch
const strategies: Map<AccountType, IAccountFeeStrategy> = new Map([
    ['simple_access', new SimpleAccessFeeStrategy()],
    ['savings',       new SavingsFeeStrategy()],
    ['business',      new BusinessFeeStrategy()],
]);

const strategy = strategies.get(account.account_type);
const config   = await getActiveFeeConfig(account.account_type);
const fee      = strategy.calculateFee(account, lastMonthTxns, config);
```

**Separation of concerns:** The strategy classes contain the fee calculation logic only. Atomic balance deduction, SMS notification, and idempotency checks all live in `FeeService` — the strategies know nothing about the database or HTTP.

#### Strategy Pattern UML — Account Fee Management

```mermaid
classDiagram
    class IAccountFeeStrategy {
        <<interface>>
        +calculateFee(account Account, lastMonthTxns Transaction[], config FeeConfiguration) number
    }

    class SimpleAccessFeeStrategy {
        +calculateFee(account Account, lastMonthTxns Transaction[], config FeeConfiguration) number
        note: Returns config.fee_amount flat ($0.90/month)
    }

    class SavingsFeeStrategy {
        +calculateFee(account Account, lastMonthTxns Transaction[], config FeeConfiguration) number
        note: (withdrawals − freeAllowance) × fee_amount; first withdrawal free
    }

    class BusinessFeeStrategy {
        +calculateFee(account Account, lastMonthTxns Transaction[], config FeeConfiguration) number
        note: fee_amount if netInput < threshold ($2000), else $0
    }

    class FeeService {
        -strategies Map~AccountType, IAccountFeeStrategy~
        +applyMonthlyFees() Promise~void~
        -getActiveFeeConfig(accountType AccountType) Promise~FeeConfiguration~
        -deductFeeAtomic(account Account, fee number) Promise~void~
    }

    class FeeConfiguration {
        +id string
        +account_type AccountType
        +fee_amount number
        +threshold number
        +free_allowance_count number
        +effective_from string
        +effective_to string
        +set_by string
    }

    IAccountFeeStrategy <|.. SimpleAccessFeeStrategy : implements
    IAccountFeeStrategy <|.. SavingsFeeStrategy : implements
    IAccountFeeStrategy <|.. BusinessFeeStrategy : implements
    FeeService --> IAccountFeeStrategy : dispatches via Map
    FeeService ..> FeeConfiguration : reads active config
    SimpleAccessFeeStrategy ..> FeeConfiguration : reads fee_amount
    SavingsFeeStrategy ..> FeeConfiguration : reads fee_amount, free_allowance_count
    BusinessFeeStrategy ..> FeeConfiguration : reads fee_amount, threshold
```

> **Design note:** `FeeService` never switches on account type directly. It holds a `Map<AccountType, IAccountFeeStrategy>` and looks up the correct strategy at runtime — adding a new account type in the future requires only a new strategy class and one map entry, with no changes to `FeeService`.

#### 4b. NotificationConfigService — Separation of Concerns (Assignment 3)

The Admin Notification Config GUI demonstrates explicit **separation of concerns** — a key examiner checkpoint for the AOP mark.

| Layer | Class | Responsibility |
|-------|-------|---------------|
| Business logic | `TransferService`, `BillPaymentService` | Execute transfers and payments |
| Dispatch | `NotificationService` | Send SMS/email for a given event |
| Config | `NotificationConfigService` | Store and retrieve on/off state per event |
| UI | `AdminNotificationConfigPage` | Toggle switches — calls config endpoint only |

`TransferService` never touches `NotificationConfigService`. `NotificationConfigService` never touches `TransferService`. The only link is that `NotificationService` checks `NotificationConfigService.isEnabled(event)` before dispatching — and even that dependency is one-directional and injected at dispatch time.

```mermaid
classDiagram
    class NotificationConfigService {
        +getConfig(userId) Promise~NotificationConfig[]~
        +setEventEnabled(userId, event, enabled) Promise~NotificationConfig~
        +bulkUpdate(userId, updates) Promise~NotificationConfig[]~
        +isEnabled(userId, event) Promise~boolean~
    }

    class NotificationConfig {
        +id string
        +user_id string
        +event_name NotificationEvent
        +enabled boolean
    }

    class NotificationService {
        +sendSms(phone, message) Promise~void~
        +notifyIfEnabled(event, phone, message) Promise~void~
    }

    class TransferService {
        +transfer(payload) Promise~TransactionResult~
    }

    class BillPaymentService {
        +payBill(payload) Promise~TransactionResult~
    }

    NotificationConfigService --> NotificationConfig : reads and writes
    NotificationService ..> NotificationConfigService : checks isEnabled()
    TransferService ..> NotificationService : dispatches money_sent / money_received
    BillPaymentService ..> NotificationService : dispatches bill_payment
```

> **Separation of concerns:** `TransferService` and `BillPaymentService` know nothing about notification config. `NotificationConfigService` knows nothing about transfers. Toggling a notification off in the admin UI never touches business logic code.

#### 4c. Notification Environment Strategy

Used in `NotificationService`. The *strategy* for sending notifications changes depending on the environment:

- **Development strategy:** Log the OTP/SMS message to the console (no real SMS sent)
- **Production strategy:** Call the Twilio API to send a real SMS

The service doesn't change — only the strategy swapped in via configuration. This is clean, testable, and avoids polluting dev environments with real messages.

---

### 5. Observer Pattern

When a transaction completes successfully, it triggers side effects — an SMS notification to the customer, an audit log entry, and a scheduled payment update (if applicable). The `TransferService` doesn't directly call all of these. Instead, it emits a `transaction.completed` event, and the `NotificationService` and `AuditService` observe and react independently. This keeps concerns separated.

---

### 6. Factory Pattern

Used when creating bank accounts. The type of account requested (Simple Access vs. Savings) determines which account object is built — each with different rules (maintenance fee vs. interest rate). An `AccountFactory` decides which to create based on the `account_type` field, rather than scattering `if/else` logic throughout the codebase.

---

### 7. Middleware Chain (Chain of Responsibility)

Every incoming API request passes through a chain of middleware before reaching the controller:

```
Request → Logger → Rate Limiter → JWT Auth → Controller → Error Handler
```

Each middleware either passes the request forward or short-circuits it with an error response. This is Express's built-in pattern and maps directly to the Chain of Responsibility pattern.

---

## 🛡️ Error Handling Strategy

### The Golden Rule

> **Never let raw errors reach the user. Every error has two audiences — the user (friendly message) and the developer (full detail).**

---

### AppError — Custom Error Class

All intentional errors in the system are thrown as `AppError` instances. This gives every error a user-facing message, an HTTP status code, and a machine-readable code.

```javascript
// utils/AppError.ts
class AppError extends Error {
  constructor(userMessage, statusCode, code) {
    super(userMessage);
    this.userMessage = userMessage;   // shown to the user
    this.statusCode = statusCode;     // HTTP response code
    this.code = code;                 // machine-readable identifier
  }
}

module.exports = AppError;

// Usage examples in services:
throw new AppError("Invalid email or password.", 401, "AUTH_FAILED");
throw new AppError("Insufficient funds.", 400, "INSUFFICIENT_FUNDS");
throw new AppError("Account not found.", 404, "ACCOUNT_NOT_FOUND");
throw new AppError("OTP has expired. Please request a new one.", 400, "OTP_EXPIRED");
```

---

### Global Error Handler Middleware

One central error handler is registered in `app.ts`. All errors — whether thrown intentionally with `AppError` or unexpected crashes — bubble up here.

```javascript
// middleware/errorHandler.ts
const errorHandler = (err, req, res, next) => {

  // 1. Full detail logged server-side for developers
  console.error({
    timestamp: new Date().toISOString(),
    method: req.method,
    path: req.path,
    userId: req.user?.id || 'unauthenticated',
    error: err.message,
    stack: err.stack         // NEVER sent to client
  });

  // 2. Friendly, safe response sent to user
  const statusCode = err.statusCode || 500;
  res.status(statusCode).json({
    success: false,
    message: err.userMessage || "Something went wrong. Please try again.",
    code: err.code || "INTERNAL_ERROR"
    // stack trace is deliberately excluded from response
  });
};

module.exports = errorHandler;
```

Registration in `app.ts` — must be the **last** middleware:

```javascript
// app.ts
const errorHandler = require('./middleware/errorHandler');
// ... all routes registered above ...
app.use(errorHandler);
```

---

### Unhandled Exceptions & Promise Rejections

Added to `server.ts` — catches anything that slips through:

```javascript
// server.ts
process.on('uncaughtException', (err) => {
  console.error('UNCAUGHT EXCEPTION — shutting down:', err);
  process.exit(1);  // crash loudly so the team notices immediately
});

process.on('unhandledRejection', (reason) => {
  console.error('UNHANDLED PROMISE REJECTION:', reason);
  process.exit(1);
});
```

---

### Atomic Database Transactions (Resilience for Money)

Money transfers must **never partially complete**. If the debit succeeds but the credit fails, both operations must be rolled back. This is handled with database transactions:

```javascript
// services/TransferService.ts
const transfer = async (fromId, toId, amount) => {
  const t = await sequelize.transaction();
  try {
    await Account.decrement('balance', { by: amount, where: { id: fromId }, transaction: t });
    await Account.increment('balance', { by: amount, where: { id: toId }, transaction: t });
    await Transaction.create({ fromId, toId, amount, type: 'TRANSFER' }, { transaction: t });
    await t.commit();
  } catch (err) {
    await t.rollback();
    throw new AppError("Transfer failed. No funds have been moved.", 500, "TRANSFER_FAILED");
  }
};
```

---

### Sequelize DECIMAL Type — Always Coerce to Number

PostgreSQL `DECIMAL`/`NUMERIC` columns are returned by Sequelize as **strings** (e.g. `"1000.50"`), not JavaScript numbers. Comparing a string against a number using `<` or `>` can silently produce wrong results due to JavaScript's type coercion rules, bypassing balance checks and causing 500 errors from the database layer.

**Rule:** Always convert a Sequelize balance field to a `Number` before any comparison or arithmetic. Use a single named variable and reuse it:

```typescript
// services/BillPaymentService.ts — CORRECT pattern
const currentBalance = Number(account.balance);

if (currentBalance < input.amount) {
  throw new AppError(
    `Insufficient balance. Required: $${input.amount.toFixed(2)}, Available: $${currentBalance.toFixed(2)}`,
    422,
    'INSUFFICIENT_BALANCE'
  );
}

const newBalance = currentBalance - input.amount;
```

**Why this matters:** `"50.00" < 150` in JavaScript performs a numeric coercion and evaluates to `true` — which looks correct. But `"50.00" < "150"` (string vs string) evaluates to `false` because `"5"` > `"1"` lexicographically. If both values end up as strings (e.g. from two Sequelize fields), the check silently passes and the database receives a negative balance — causing either a constraint violation (500) or corrupt data.

---

### Consistent API Response Format

Every single API response — success or failure — follows the same JSON shape. The frontend always knows what to expect:

```json
// Success response
{
  "success": true,
  "data": { "transactionId": "txn_abc123", "newBalance": 1250.00 },
  "message": "Transfer of $250.00 completed successfully."
}

// Failure response
{
  "success": false,
  "message": "Insufficient funds.",
  "code": "INSUFFICIENT_FUNDS"
}
```

---

### Frontend Error Handling

The frontend catches all API errors and shows friendly UI messages — never raw console errors or blank screens:

```javascript
// frontend/services/api.ts
try {
  const res = await axios.post('/api/transfer', payload);
  showToast("Transfer successful! ✅", "success");
} catch (err) {
  const msg = err.response?.data?.message || "Connection error. Please try again.";
  showToast(msg, "error");   // user-facing toast notification
  console.error(err);        // still logged for developer debugging
}
```

---

### Password Policy — Dual Enforcement

Password strength is enforced at **both layers** — frontend for UX, backend as the security gate.

**Backend (`AuthService.register`)** validates before hashing:

```typescript
const PASSWORD_POLICY = /^(?=.*[A-Z])(?=.*[a-z])(?=.*[0-9]).{8,}$/;

if (!PASSWORD_POLICY.test(password)) {
  throw new AppError(
    'Password must be at least 8 characters and include an uppercase letter, a lowercase letter, and a number.',
    400,
    'WEAK_PASSWORD'
  );
}
```

The backend check is non-negotiable — the frontend can be bypassed via direct API calls (curl, Postman), so the policy must live in the service layer.

**Frontend (`RegisterPage`)** shows live feedback as the user types:
- A 4-segment strength bar (Weak → Fair → Good → Strong) with colour coding
- Per-rule checklist showing which requirements are met/unmet
- Form submission is blocked until all rules pass

The rules on both sides are identical — a user who satisfies the frontend checklist will never hit a backend `WEAK_PASSWORD` rejection.

---

### Admin Role — Database Flag, Not Environment Variable

**Decision (Assignment 3):** Admin identity is stored as an `is_admin BOOLEAN` column on the `users` table, not as an `ADMIN_EMAIL` environment variable.

**Why we changed it:**

| Approach | Problem |
|----------|---------|
| `ADMIN_EMAIL` in `.env` | Env vars appear in CI logs, deployment configs, and `.env` backups — a credential leak vector. Also limits the system to exactly one admin forever. |
| Separate admin table | Overkill — only justified when admins have completely different attributes or auth methods (e.g. SAML, MFA). Adds another login page, another endpoint, more complexity. |
| **`is_admin` on `users` table** ✅ | Role lives in the DB where it belongs. Multiple admins possible. Seeder creates the initial admin on a clean DB. JWT carries the flag — no env comparison needed at runtime. |

**How it works:**

1. `seeders/adminUser.ts` runs on every server start — creates the admin account if it doesn't exist, uses `ADMIN_EMAIL` + `ADMIN_PASSWORD` from `.env` only at seed time
2. `is_admin: true` is stored in the `users` table
3. On login, `is_admin` is included in the JWT payload and the login response body
4. `adminOnly` middleware checks `req.user.is_admin` — one line, no env dependency
5. Frontend stores `is_admin` in `sessionStorage` (via `setUser`) — `isAdmin()` reads it directly, no `VITE_ADMIN_EMAIL` needed

**`ADMIN_PASSWORD` stays in `.env`** — that is appropriate because it is a secret credential (like `JWT_SECRET`), not an identity check. The admin's *identity* (`is_admin = true`) is what lives in the DB.

**Security boundary:** The `adminOnly` middleware on the backend is the real gate. The frontend `isAdmin()` check is UI-only — it hides admin menu items from customers but does not replace server-side enforcement.

---

### Session Security — HttpOnly Cookie for JWT

The JWT is **never stored in `localStorage` or `sessionStorage`**. Instead, on successful login the server sets an `HttpOnly` cookie:

```typescript
// authController.ts — login
res.cookie('token', result.token, {
    httpOnly: true,                        // JavaScript cannot read this cookie
    secure: process.env.NODE_ENV === 'production', // HTTPS only in production
    sameSite: 'strict',                    // Blocks cross-site request forgery
    maxAge: 7 * 24 * 60 * 60 * 1000,      // 7-day expiry
});
```

On logout the cookie is explicitly cleared:

```typescript
// authController.ts — logout
res.clearCookie('token', { httpOnly: true, sameSite: 'strict' });
```

The auth middleware reads from `req.cookies.token` (via `cookie-parser`) instead of the `Authorization` header:

```typescript
// middleware/auth.ts
const token = req.cookies?.token;
```

**Why this matters for a banking app:**
`localStorage` is readable by any JavaScript on the page. A single XSS vulnerability (malicious script, injected ad, compromised dependency) lets an attacker call `localStorage.getItem('token')` and steal the session. An `HttpOnly` cookie cannot be read by JavaScript at all — XSS cannot exfiltrate it.

**Trade-off acknowledged:**
The frontend cannot read the cookie to check "is the user logged in?". A lightweight non-sensitive flag (`bof_session`) is stored in `sessionStorage` purely for client-side route guarding. This flag carries no credentials — if it's spoofed, the next protected API call returns a `401` and the user is redirected to login. `sessionStorage` is also automatically cleared when the browser tab closes, giving natural session timeout.

---

### Mobile Client Compatibility — Dual Auth Strategy

Mobile HTTP clients (React Native, Flutter, etc.) cannot use `HttpOnly` cookies — they have no browser cookie jar and `Set-Cookie` headers are ignored. To support a future mobile app without any breaking changes, the auth layer handles **both strategies simultaneously**:

**1. Login response — token returned in body and cookie**

```typescript
// authController.ts — login
res.cookie('token', result.token, { httpOnly: true, secure: isProduction, sameSite: 'strict', maxAge: ... });
sendSuccess(res, { user: result.user, token: result.token }, 'Login successful.');
// Web clients use the cookie and ignore the body token.
// Mobile clients read the body token and store it in device secure storage (iOS Keychain / Android Keystore).
```

**2. Auth middleware — cookie first, Bearer header fallback**

```typescript
// middleware/auth.ts
const cookieToken = req.cookies?.token;
const headerToken = req.headers.authorization?.startsWith('Bearer ')
    ? req.headers.authorization.split(' ')[1]
    : null;

const token = cookieToken ?? headerToken;
```

| Client | Token source | How it authenticates |
|--------|-------------|----------------------|
| Web (React) | HttpOnly cookie (automatic) | Cookie sent by browser on every request |
| Mobile (future) | Device secure storage | `Authorization: Bearer <token>` header |

This means the mobile app requires **zero backend changes** when it is built — it reads the token from the login response body, stores it securely, and attaches it as a Bearer header. The backend already handles both.

---

### OTP Security — Invalidate Before Issue

Before creating a new OTP, any existing unused tokens for that user are
marked `is_used = true`. This prevents OTP flooding (multiple valid codes
existing simultaneously) and replay attacks. The check also validates the
`userId` exists first — issuing an OTP for a non-existent user would create
orphaned DB rows.

---

### OTP Transfer Verification — Two-Step Flow

Transfers above **$500** require OTP verification. This is a deliberate two-step process enforced on both the frontend and backend independently — the backend will reject any >$500 transfer without a valid OTP regardless of what the frontend does.

#### Backend enforcement (`TransferService`)

```
1. Receive transfer request
2. If amount > $500 AND no otpCode provided → throw OTP_REQUIRED (403)
3. If amount > $500 AND otpCode provided → call verifyOtpForPurpose(userId, 'TRANSFER', otpCode)
     OTP not found or already used → OTP_NOT_FOUND (400)
     OTP expired              → OTP_EXPIRED (400)
     Wrong code               → OTP_INVALID (400), attempt count incremented
     Too many wrong attempts  → OTP_MAX_ATTEMPTS (429)
4. OTP verified → open DB transaction and execute debit + credit atomically
```

OTP verification happens **before** the DB transaction opens. This prevents any DB state from being partially changed before authentication is confirmed.

#### Frontend flow (`TransferPage`)

```
User fills in: From Account, To Account Number, Amount, Description

First submit click:
  if amount ≤ $500  → POST /api/transactions/transfer immediately
  if amount > $500  → POST /api/auth/otp/send { purpose: 'TRANSFER' }
                       → OTP input field appears with explanation
                       → Button label changes to "Transfer Money"

User receives SMS, enters 6-digit code

Second submit click:
  → POST /api/transactions/transfer { fromAccountId, toAccountNumber, amount, description, otpCode }
  → On success: toast + navigate to /dashboard
  → On error: server error message shown (OTP_INVALID, OTP_EXPIRED, etc.)
```

**Edge case handled:** If the user changes the amount after the OTP was sent, the OTP step resets automatically. This prevents a user from obtaining an OTP for a $600 transfer and then submitting it for a $5,000 transfer.

#### OTP validity rules

| Rule | Value |
|------|-------|
| Expiry | 5 minutes from issue |
| Max wrong attempts | 3 (then locked with `OTP_MAX_ATTEMPTS`) |
| Reuse | Single-use — marked `is_used = true` after verification |
| Previous OTPs | Invalidated when a new one is issued for the same user |

#### API calls involved

| Step | Method | Endpoint | Payload |
|------|--------|----------|---------|
| Request OTP | POST | `/api/auth/otp/send` | `{ purpose: "TRANSFER" }` |
| Submit transfer (≤$500) | POST | `/api/transactions/transfer` | `{ fromAccountId, toAccountNumber, amount, description }` |
| Submit transfer (>$500) | POST | `/api/transactions/transfer` | `{ fromAccountId, toAccountNumber, amount, description, otpCode }` |

#### Transaction number (`txn_number`)

Every completed transfer and bill payment is assigned a unique numeric `txn_number` generated at the application layer using `Date.now()`. This gives the customer a short, purely numeric receipt ID (e.g. `1741947823411`) that is:

- Human-readable and easy to quote in a support call
- Numeric-only (no alphanumeric codes to misread)
- Globally unique at normal transaction volumes
- Stored on the `transactions` record and returned in the API response

The machine ID (`id`, a UUID) remains on every record for internal system use. The `txn_number` is the customer-facing reference.

---

## 📋 Error Handling Summary

| Concern | Solution |
|---|---|
| Unhandled exceptions | `process.on('uncaughtException')` in `server.ts` |
| Unhandled promise rejections | `process.on('unhandledRejection')` in `server.ts` |
| Business logic errors | `throw new AppError(userMessage, statusCode, code)` |
| Central catch-all | Global `errorHandler` middleware in `app.ts` |
| Stack traces | Logged server-side only — never sent to client |
| Money operations | Database transactions with automatic rollback |
| Sequelize DECIMAL fields | Always coerce with `Number()` before comparison or arithmetic — raw string comparison silently bypasses balance checks |
| Auth failures | Always `401` with `"Invalid credentials."` — never reveal which field |
| JWT storage | HttpOnly cookie — never `localStorage`, immune to XSS token theft |
| Validation errors | `400` with specific field guidance (`"Amount must be > 0"`) |
| Frontend crashes | `try/catch` on every API call, fallback UI toast message |
| Developer logs | Timestamp, method, path, userId, error message, stack |

---

## 🔗 Related Wiki Pages

- [Architecture](Architecture) — System layers, REST endpoints, tech stack
- [Test Driven Design (TDD) Approach](Test-Driven-Design-(TDD)-Approach) — TDD Approach & Testing Strategy

---

*Last updated: 28 April 2026 — Added NotificationConfigService separation-of-concerns diagram (A3); updated pattern numbering to 4a/4b/4c*
