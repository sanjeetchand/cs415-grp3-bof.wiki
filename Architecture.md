# 🏗️ System Architecture

> Bank of Fiji Online Banking System — REST API + Client-Server Architecture

---

## Architecture Overview

The system follows a strict **client-server separation**. The frontend is a completely independent client that communicates with the backend exclusively through REST API calls. This means the web frontend can be replaced by a mobile app in a future assignment without changing a single line of backend code.

```
┌─────────────────────────────────────────────────────┐
│                  CLIENT LAYER                        │
│    Web Browser (React Vite Web App / Mobile)      │
│  Login | Dashboard | Bills | Transfers | Statements | Loans  │
└──────────────────────┬──────────────────────────────┘
                       │ HTTPS · JSON · JWT Bearer Token
┌──────────────────────▼──────────────────────────────┐
│              API GATEWAY / MIDDLEWARE                │
│   Request Router | JWT Auth | Rate Limiter | Logger  │
└──────────────────────┬──────────────────────────────┘
                       │ Validated Request
┌──────────────────────▼──────────────────────────────┐
│            REST API CONTROLLERS LAYER                │
│  AuthController | AccountController | BillerController │
│  TxController | StatementController | LoanController  │
│  TaxController                                        │
└──────────────────────┬──────────────────────────────┘
                       │ Business Logic Call
┌──────────────────────▼──────────────────────────────┐
│           BUSINESS LOGIC / SERVICE LAYER             │
│  AuthService | AccountService | BillerService        │
│  TransferService | NotificationService | PDFService  │
│  TaxService                                          │
└──────────────────────┬──────────────────────────────┘
                       │ SQL / ORM Queries
┌──────────────────────▼──────────────────────────────┐
│                   DATA LAYER                         │
│  users | accounts | transactions | scheduled_payments │
│  loans | otp_tokens | user_billers                   │
└──────────────────────┬──────────────────────────────┘
                       │ External API Calls
┌──────────────────────▼──────────────────────────────┐
│              EXTERNAL SERVICES                       │
│  SMS Gateway (Twilio) | FRCS API | RBF Rate Feed     │
└─────────────────────────────────────────────────────┘
```

---

## Layer Descriptions

### 1. Client Layer (Frontend)
- Runs entirely in the browser — separate from the backend
- Communicates with backend via `axios` HTTP calls
- JWT is stored in an `HttpOnly` cookie (set by the server on login) — never in `localStorage`
- Web clients rely on the cookie; mobile clients may use `Authorization: Bearer <token>` header (middleware accepts both)
- **Key constraint:** No direct database access — everything goes through the API

### 2. API Gateway / Middleware Layer
| Component | Purpose |
|-----------|---------|
| Request Router | Routes `/api/*` paths to the correct controller |
| JWT Middleware | Validates token on every protected route; rejects with 401 if invalid/expired |
| Rate Limiter | Prevents brute-force attacks on login and OTP endpoints |
| Error Handler | Returns consistent JSON error format: `{ success: false, message, code }` |
| Request Logger | Logs method, path, status, response time for audit trail |

### 3. REST API Controllers Layer (Backend)
Each controller handles one domain. Controllers receive validated requests, call the service layer, and return JSON responses.

| Controller | Base Route | Responsibilities |
|-----------|-----------|-----------------|
| AuthController | `/api/auth` | Register, login, logout, OTP send/verify |
| AccountController | `/api/accounts` | List accounts, create account, view balance, update interest rate |
| BillerController | `/api/billers` | List supported providers, manage user's saved billers |
| TransactionController | `/api/transactions` | Transfer money, transaction history, bill pay, scheduled payments |
| StatementController | `/api/statements` | JSON statement, PDF statement |
| LoanController | `/api/loans` | Loan products, apply for loan, check status |
| TaxController | `/api/tax` | Interest summary, FRCS report, TIN update |

### 4. Business Logic / Service Layer
Business rules live here — never in controllers.

| Service | Key Responsibilities |
|---------|---------------------|
| AuthService | bcrypt password hashing, JWT generation/validation, OTP generation |
| AccountService | Account creation rules, interest calculation, $2.50 fee deduction |
| BillerService | Return static biller list; manage user's saved billers (add/remove with ownership check) |
| BillPaymentService | Validate saved biller ownership, enforce Simple Access account restriction, atomic debit + transaction record, optional user description |
| TransferService | Atomic debit/credit, OTP threshold check, scheduler management |
| NotificationService | SMS dispatch via Twilio or mock; async queue |
| PDFService | Bank statement PDF generation using PDFKit |
| TaxService | Annual interest calculation, withholding tax, FRCS summary |

### 5. Data Layer (Database)
Recommended: **PostgreSQL** or **MySQL** with an ORM (Sequelize / Prisma / Hibernate).

| Table | Key Columns |
|-------|------------|
| `users` | id, full_name, email *(unique)*, password_hash, phone, tin *(unique — residents only)*, is_resident, **is_admin**, created_at |
| `accounts` | id, user_id (FK), account_type *(simple_access \| savings \| **business**)*, balance, account_number, interest_rate, last_fee_deducted_at, last_interest_credited_at |
| `transactions` | id, txn_number *(unique numeric receipt ID)*, from_account_id, to_account_id, amount, type, **direction** *(debit \| credit)*, status, description, created_at |
| `scheduled_payments` | id, account_id, biller_code, amount, frequency, next_run_date, status |
| `loans` | id, user_id, loan_type, amount_requested, duration_months, status, applied_at |
| `otp_tokens` | id, user_id, otp_code, expires_at, is_used |
| `user_billers` | id, user_id (FK), biller_code (WAF/EFL), account_reference, nickname; unique on (user_id, biller_code, account_reference) |
| **`fee_configurations`** *(A3)* | id, account_type, fee_amount, threshold, free_allowance_count, effective_from, effective_to, set_by, notes |

### 6. External Services
| Service | Purpose | Dev Approach |
|---------|---------|--------------|
| SMS Gateway (Twilio) | OTP delivery and transaction notifications | Mock: log to console |
| FRCS API | Receives year-end interest summaries | Mock: return 200 OK |
| RBF Rate Feed | Provides variable interest rate for Savings accounts | Admin manually configures |

---

## Entity-Relationship Diagram (ERD)

The diagram below shows all database tables, their columns, and how they relate to each other.

```mermaid
erDiagram
    users {
        UUID id PK
        VARCHAR full_name
        VARCHAR email UK
        VARCHAR password_hash
        VARCHAR phone
        VARCHAR tin UK
        BOOLEAN is_resident
        BOOLEAN is_admin
        TIMESTAMP created_at
        TIMESTAMP updated_at
    }

    accounts {
        UUID id PK
        UUID user_id FK
        VARCHAR account_number UK
        ENUM account_type
        DECIMAL balance
        DECIMAL interest_rate
        DATE last_fee_deducted_at
        DATE last_interest_credited_at
    }

    transactions {
        UUID id PK
        BIGINT txn_number UK
        UUID from_account_id FK
        UUID to_account_id FK
        UUID saved_biller_id FK
        DECIMAL amount
        ENUM type
        ENUM direction
        ENUM status
        VARCHAR description
        TIMESTAMP created_at
        TIMESTAMP updated_at
    }

    otp_tokens {
        INTEGER id PK
        UUID user_id FK
        VARCHAR otp_code
        VARCHAR purpose
        TIMESTAMP expires_at
        BOOLEAN is_used
        INTEGER attempt_count
    }

    user_billers {
        UUID id PK
        UUID user_id FK
        ENUM biller_code
        VARCHAR account_reference
        VARCHAR nickname
    }

    scheduled_payments {
        UUID id PK
        UUID user_id FK
        UUID account_id FK
        UUID saved_biller_id FK
        ENUM biller_code
        DECIMAL amount
        ENUM frequency
        DATE next_run_date
        ENUM status
        VARCHAR description
        TIMESTAMP last_failed_at
        TIMESTAMP created_at
        TIMESTAMP updated_at
    }

    interest_rate_history {
        INTEGER id PK
        DECIMAL rate
        DATE effective_from
        VARCHAR set_by
        VARCHAR notes
    }

    fee_configurations {
        UUID id PK
        ENUM account_type
        DECIMAL fee_amount
        DECIMAL threshold
        INTEGER free_allowance_count
        DATE effective_from
        DATE effective_to
        VARCHAR set_by
        VARCHAR notes
    }

    users ||--o{ accounts : "has"
    users ||--o{ otp_tokens : "has"
    users ||--o{ user_billers : "saves"
    users ||--o{ scheduled_payments : "owns"
    accounts ||--o{ transactions : "sends (from)"
    accounts ||--o{ transactions : "receives (to)"
    accounts ||--o{ scheduled_payments : "funds"
    user_billers ||--o{ transactions : "billed in"
    user_billers ||--o{ scheduled_payments : "scheduled for"
    fee_configurations ||--o{ accounts : "applies fee rules to (by account_type)"
```

> **A3 ERD changes:**
> - `users.is_admin` — boolean flag; admin identity stored in DB (not env var)
> - `transactions.direction` — `debit | credit`; double-entry recording writes two rows per transfer (one debit, one credit) for accurate ledger tracking
> - `fee_configurations` — new table (A3); stores admin-configurable fee rules per account type; `effective_from`/`effective_to` support future fee schedule changes without code changes
> - `accounts.account_type` — now includes `business` (added A3) in addition to `simple_access` and `savings`

---

## REST API Endpoint Reference

### Authentication — `/api/auth`
| Method | Endpoint | Description | Auth Required |
|--------|---------|-------------|--------------|
| POST | `/api/auth/register` | Register new customer | No |
| POST | `/api/auth/login` | Login and receive JWT | No |
| POST | `/api/auth/logout` | Invalidate session | Yes |
| POST | `/api/auth/otp/send` | Send OTP via SMS | Yes |
| POST | `/api/auth/otp/verify` | Verify OTP code | Yes |

### Accounts — `/api/accounts`
| Method | Endpoint | Description | Auth Required |
|--------|---------|-------------|--------------|
| GET | `/api/accounts` | Get all accounts for logged-in user | Yes |
| POST | `/api/accounts/create` | Open a new account | Yes |
| GET | `/api/accounts/:id/balance` | Get account balance | Yes |
| PUT | `/api/accounts/interest-rate` | Update savings interest rate | Admin only |

### Billers — `/api/billers`
| Method | Endpoint | Description | Auth Required |
|--------|---------|-------------|--------------|
| GET | `/api/billers` | Get list of all supported bill providers (WAF, EFL) | No |
| GET | `/api/billers/saved` | Get the authenticated user's saved billers | Yes |
| POST | `/api/billers/saved` | Save a biller to the user's portal | Yes |
| DELETE | `/api/billers/saved/:id` | Remove a saved biller from the user's portal | Yes |

### Transactions — `/api/transactions`
| Method | Endpoint | Description | Auth Required |
|--------|---------|-------------|--------------|
| GET | `/api/transactions` | Get transaction history. Accepts optional query params: `accountId`, `type`, `dateFrom`, `dateTo`, `page`, `limit`, `sortBy`, `sortOrder` | Yes |
| POST | `/api/transactions/transfer` | Transfer money to another account | Yes |
| POST | `/api/transactions/bills/pay` | Manual bill payment (requires saved biller + Simple Access account) | Yes |
| POST | `/api/transactions/bills/schedule` | Create scheduled auto-payment | Yes |
| DELETE | `/api/transactions/bills/schedule/:id` | Cancel scheduled payment | Yes |

### Statements — `/api/statements`
| Method | Endpoint | Description | Auth Required |
|--------|---------|-------------|--------------|
| GET | `/api/statements?from=&to=` | Get statement as JSON | Yes |
| GET | `/api/statements/pdf?from=&to=` | Download statement as PDF | Yes |

### Loans — `/api/loans`
| Method | Endpoint | Description | Auth Required |
|--------|---------|-------------|--------------|
| GET | `/api/loans/products` | Get available loan products | No |
| POST | `/api/loans/apply` | Submit loan application | Yes |
| GET | `/api/loans/:id/status` | Check loan application status | Yes |

### Tax — `/api/tax`
| Method | Endpoint | Description | Auth Required |
|--------|---------|-------------|--------------|
| GET | `/api/tax/interest/:year` | Get interest earned in a year | Yes |
| POST | `/api/tax/generate-summary` | Generate FRCS year-end report | Admin only |
| PUT | `/api/tax/profile/tin` | Update customer TIN | Yes |

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| **Web Frontend** | React 19 + TypeScript (Vite), React Router, Axios, Tailwind CSS |
| **UI Components** | shadcn/ui (new-york style) — Button, Card, Input, Label, Select, Table, Tabs, Badge, Dialog, Sonner toasts |
| **Theme** | next-themes — light / dark / system toggle; `.dark` CSS class strategy |
| **Mobile Frontend** | Android (Kotlin), Navigation Component, Retrofit + OkHttp, EncryptedSharedPreferences |
| **Backend** | Node.js + Express + TypeScript |
| **Authentication** | JWT (jsonwebtoken) + bcrypt; HttpOnly cookie for web, Bearer header for mobile |
| **Database** | PostgreSQL |
| **ORM** | Sequelize with TypeScript interfaces |
| **PDF Generation** | PDFKit |
| **SMS** | Twilio SDK / Mock (console log in dev) |
| **Scheduler** | node-cron |
| **Dev Tools** | GitHub Projects, Postman, dotenv, ts-node, nodemon, ESLint |

---

## Key Design Decisions

### Why Client-Server Separation?
The web frontend has been **replaced by a native Android app** in Assignment 2. Because the frontend was always kept completely separate and the backend exposes only REST APIs, the mobile client reuses the entire backend unchanged — only the View layer changed.

### Why JWT and Sessions?
JWT (JSON Web Tokens) are stateless — will be used by the mobile app in future, sessions with http cookie are more secure to store in the browser instead of JWT.

### Why ORM over Raw SQL?
Using an ORM (Sequelize, Prisma, etc.) means the database engine can be swapped (SQLite for dev → PostgreSQL for production) without rewriting business logic.

### Why Atomic Transfers?
Money transfers must debit one account AND credit another in a single database transaction. If either operation fails, both are rolled back. This prevents money being lost or duplicated.

---

## Architecture Decision Records (ADRs)

> ADRs document significant technical decisions made during development,
> the reasoning behind them, and any trade-offs accepted.

---

### ADR-001 — UUID Primary Keys for Public-Facing Tables

| | |
|-|-|
| **Date** | March 2026 |
| **Status** | Accepted |
| **Decided by** | Group 3 |

**Context**
The system needs to identify users, accounts, and transactions via API
URLs and JSON responses. The default choice would be auto-incrementing
integers.

**Decision**
Use `UUID v4` (`DataTypes.UUID` with `defaultValue: DataTypes.UUIDV4`)
as the primary key on the `users`, `accounts`, and `transactions` tables.
Internal-only tables (`otp_tokens`) retain integer PKs.

**Rationale**
- Sequential integers expose enumeration attacks — an attacker can probe
  `/api/accounts/1`, `/api/accounts/2` etc.
- UUIDs are non-guessable, eliminating this attack surface without
  adding middleware complexity
- Industry standard in fintech (Stripe, PayPal use UUIDs in all
  public-facing identifiers)
- PostgreSQL generates UUIDs natively — no application-layer dependency

**Trade-offs accepted**
- Marginally larger storage (16 bytes vs 4 bytes) — negligible at this scale
- Slightly less readable in development logs
- All `user_id` foreign keys must also be `DataTypes.UUID` to match

**Alternatives considered**
- Auto-increment integer — rejected due to enumeration risk
- Node-generated UUID (`uuid` npm package) — rejected in favour of
  letting PostgreSQL own ID generation

---

### ADR-002 — Native Android App for Assignment 2 Mobile Client

| | |
|-|-|
| **Date** | March 2026 |
| **Status** | Accepted |
| **Decided by** | Group 3 |

**Context**
Assignment 2 requires replacing the web frontend with a mobile client. Several options were considered: React Native, Flutter, and native Android (Kotlin).

**Decision**
Build a **native Android app using Kotlin** with the Android Jetpack stack (Navigation Component, Retrofit, EncryptedSharedPreferences, ViewModel/LiveData, Coroutines).

**Rationale**
- The assignment specification explicitly states "native Mobile App" — React Native is JavaScript/cross-platform and does not strictly satisfy this requirement
- Flutter compiles to native ARM but is still a cross-platform framework and carries the same academic risk
- Android/Kotlin is unambiguously native — no examiner can dispute it
- Android Studio and the Android emulator run on all platforms (Windows/Mac/Linux) used by team members
- All team members are likely on Android devices — physical device testing is accessible to everyone
- Kotlin is modern, concise, and well-supported with extensive learning resources

**Alternatives considered**
- React Native — rejected: cross-platform JavaScript, does not satisfy "native" requirement
- Flutter (Dart) — rejected: cross-platform framework, same academic risk as React Native
- iOS (Swift/Xcode) — rejected: requires macOS for development, limits team to one OS

**Trade-offs accepted**
- Android-only (no iOS support) — acceptable for assignment purposes
- Separate language (Kotlin) from the backend (TypeScript) — team splits naturally along mobile/backend lines
- Bearer token auth requires a small backend change: login must return JWT in response body in addition to HttpOnly cookie

**Mobile Auth Strategy**
The existing `authMiddleware.ts` already accepts both cookie AND `Authorization: Bearer <token>` header. The only required backend change is for `POST /api/auth/login` to also return the token in the response body so the Android app can store it securely in `EncryptedSharedPreferences`.

---

### ADR-003 — Single-Activity Navigation Architecture for Android

| | |
|-|-|
| **Date** | March 2026 |
| **Status** | Accepted |
| **Decided by** | Group 3 |

**Context**
Android apps can be structured as multiple Activities (one per screen) or as a single Activity hosting multiple Fragments managed by the Navigation Component.

**Decision**
Use **single-Activity architecture** with Android Navigation Component. One `MainActivity` hosts a `NavHostFragment`, and all screens are `Fragment` classes defined in `nav_graph.xml`.

**Rationale**
- Google's current recommended architecture for Android apps
- Navigation Component handles back stack, transitions, and deep links automatically
- Safe Args plugin provides type-safe navigation between fragments
- Shared ViewModel across fragments (e.g. account list available to both Transfer and Bills screens)
- Single place to enforce auth state — can redirect to Login from any screen via NavController

**Trade-offs accepted**
- Slightly steeper initial setup vs. simple multi-Activity approach
- Fragment lifecycle is more complex than Activity lifecycle for new Android developers

---

## 📐 Mobile App — Wiring Guide

How Fragments, ViewModels, and the API layer connect in the Android app.

### Request Flow

```
Fragment  (UI only — observes LiveData, handles clicks)
    │
    ▼
ViewModel  (calls API, holds UiState LiveData)
    │
    ▼
ApiService  (Retrofit interface — suspend functions)
    │
    ▼
RetrofitClient  (OkHttp + Bearer interceptor)
    │
    ▼
Backend  http://10.0.2.2:3002/api/
```

### Layer Responsibilities

| Layer | Responsibility |
|-------|---------------|
| **Fragment** | Inflates layout via ViewBinding, instantiates ViewModel with `by viewModels()`, calls ViewModel on interaction, observes `uiState` LiveData. Never calls Retrofit directly. |
| **ViewModel** | Extends `AndroidViewModel`. Holds `MutableLiveData<UiState>` (sealed class: `Idle`, `Loading`, `Success`, `Error`). Calls API inside `viewModelScope.launch`. Saves token on login success. Parses error bodies. |
| **ApiService** | Retrofit interface — one `suspend fun` per endpoint, all returning `Response<ApiResponse<T>>`. |
| **RetrofitClient** | Singleton `object`. Builds OkHttpClient with (1) Bearer interceptor — reads token from `TokenManager` and attaches `Authorization: Bearer <token>` to every request; (2) `HttpLoggingInterceptor` at BODY level. Base URL: `http://10.0.2.2:3002/api/`. |
| **TokenManager** | Wraps `EncryptedSharedPreferences` (AES256-GCM). `saveToken()` after login, `getToken()` used by interceptor on every request, `clearToken()` on logout. |

### API Response Envelope

All backend responses follow:

```kotlin
data class ApiResponse<T>(
    val success: Boolean,
    val data: T? = null,
    val message: String? = null,
    val code: String? = null
)
```

Error messages are in `response.errorBody()` — parsed from JSON `message` field. Falls back to a hardcoded string if parsing fails.

### Implemented Screens

#### Login (US-02)

| File | Role |
|------|------|
| `fragment_login.xml` | `etEmail`, `etPassword`, `tilEmail`, `tilPassword`, `btnSignIn`, `btnCreateAccount` |
| `LoginFragment.kt` | Validates fields, calls `viewModel.login()`, observes `uiState` |
| `LoginViewModel.kt` | POST `auth/login` → saves token → emits `Success` |

Flow: validate → `Loading` (button disabled, "Signing in…") → on 200 save token + navigate to Dashboard (Login popped off back stack) → on error re-enable button + Snackbar.

#### Register (US-01)

| File | Role |
|------|------|
| `fragment_register.xml` | Full name, email, phone, password + strength meter, confirm, resident checkbox, TIN |
| `RegisterFragment.kt` | Full validation, password strength UI, calls `viewModel.register()` |
| `RegisterViewModel.kt` | POST `auth/register` → emits `Success` → navigate to Login |

### Navigation Map

```
loginFragment ──(action_login_to_register)──► registerFragment
     │                                              │
     │◄────────(action_register_to_login)───────────┘
     │
     └──(action_login_to_dashboard, popUpToInclusive)──► dashboardFragment
                                                               │
               ┌───────────────────────────────────────────────┤
               ▼            ▼              ▼                    ▼
        transferFragment  billsFragment  statementFragment  profileFragment
                              │
                              └──► scheduleBillFragment
```

`popUpToInclusive="true"` on login→dashboard and register→login removes auth screens from the back stack so the user cannot navigate back to them after signing in.

### Adding a New Wired Screen

1. **Layout XML** (`fragment_xxx.xml`) — add views with IDs
2. **ViewModel** (`XxxViewModel.kt`) — extend `AndroidViewModel`, define `UiState`, call API in `viewModelScope.launch`
3. **Fragment** (`XxxFragment.kt`) — `by viewModels()`, observe `uiState`, call ViewModel on interaction
4. **nav_graph.xml** — add `<fragment>` entry and `<action>` elements
5. **ApiService.kt** — add `suspend fun` if a new endpoint is needed (no other files need changing)

---
## 🔗 Related Wiki Pages

- [Design Patterns and Error Handling](Design-Patterns-and-Error-Handling) — Design Patterns, Project Structure & Error Handling
- [Test Driven Design (TDD) Approach](Test-Driven-Design-(TDD)-Approach) — TDD Approach & Testing Strategy

---

## API Documentation (Swagger)

Interactive API docs are available at `http://localhost:3002/api-docs` when the backend is running.

The Swagger server base URL is `http://localhost:3002/api`. All JSDoc path strings in route files are written without the `/api` prefix (e.g. `/accounts`, `/transactions/transfer`) — the base URL supplies it. Authentication uses `cookieAuth` (HttpOnly cookie named `token`).

---

*Last updated: 25 March 2026 — Added Mobile App Wiring Guide section (Fragment → ViewModel → ApiService → RetrofitClient flow, layer responsibilities, implemented screens, navigation map, new screen checklist)*
