# 📋 User Stories

> All user stories for the Bank of Fiji Online Banking System, organised by Epic.

---

## Priority Legend (MoSCoW)

| Priority | Meaning |
|----------|---------|
| 🔴 Must Have | Critical — system cannot function without this |
| 🟠 Should Have | Important — include if time permits in Sprint 2/3 |
| 🟢 Could Have | Nice to have — only if Sprint 3 has remaining capacity |

---

## Epic 1 — Authentication & Security

> Covers user registration, login, logout, and OTP verification for high-value transactions.

| ID | User Story | Priority | Sprint | Status | Mobile |
|----|-----------|----------|--------|--------|--------|
| US-01 | As a customer, I want to register an account with my personal details so that I can access online banking services. | 🔴 Must Have | Sprint 1 | ✅ Done | ✅ Done |
| US-02 | As a customer, I want to log in with my credentials so that I can securely access my account. | 🔴 Must Have | Sprint 1 | ✅ Done | ✅ Done |
| US-03 | As a customer, I want to receive an OTP via SMS before high-value transactions so that my account is protected from unauthorized transfers. | 🔴 Must Have | Sprint 2 | ✅ Done | ✅ Done |
| US-04 | As a customer, I want to log out of my session so that my account is secure when I am done. | 🔴 Must Have | Sprint 1 | ✅ Done | ✅ Done |

### Acceptance Criteria — Epic 1

**US-01 Register**
- [ ] Registration form validates all required fields (name, email, phone, password)
- [ ] Password hashed with bcrypt before storing
- [ ] Account created in DB on submission
- [ ] Success confirmation message displayed

**US-02 Login**
- [ ] Valid credentials grant access and return JWT token
- [ ] Invalid credentials return clear error message
- [ ] JWT token stored in session/memory (not localStorage)
- [ ] Redirect to dashboard on successful login

**US-03 OTP**
- [ ] OTP sent to registered mobile number via SMS
- [ ] OTP expires after 5 minutes
- [ ] 3 consecutive failed OTP attempts locks the transaction
- [ ] OTP required only for transactions above $500 threshold

**US-04 Logout**
- [ ] Session/token invalidated on logout
- [ ] User redirected to login page
- [ ] Protected pages inaccessible after logout

---

## Epic 2 — Account Management

> Covers opening accounts, viewing balances, applying monthly fees, and calculating interest.

| ID | User Story | Priority | Sprint | Status | Mobile |
|----|-----------|----------|--------|--------|--------|
| US-05 | As a customer, I want to view my account balance and account details so that I can track my finances. | 🔴 Must Have | Sprint 2 | ✅ Done | ✅ Done |
| US-06 | As a customer, I want to open a Simple Access or Savings account so that I can choose the account type that suits my needs. | 🔴 Must Have | Sprint 2 | ✅ Done | 🔄 In Progress |
| US-07 | As a bank admin, I want the system to automatically charge $2.50/month to Simple Access accounts so that maintenance fees are collected without manual intervention. | 🟠 Should Have | Sprint 3 | ✅ Done | N/A |
| US-08 | As a bank admin, I want the system to apply the Reserve Bank of Fiji variable interest rate to Savings accounts so that interest is accurately calculated. | 🟠 Should Have | Sprint 3 | ✅ Done | N/A |

### Acceptance Criteria — Epic 2

**US-05 View Balance**
- [ ] Dashboard shows account type, balance, and masked account number
- [ ] Balance refreshes on page load
- [ ] Fetched from `GET /api/accounts`

**US-06 Open Account**
- [ ] Both account types available with clear descriptions
- [ ] Simple Access shows $2.50/month fee notice and $500.00 opening balance
- [ ] Savings shows current variable interest rate and $100.00 opening balance
- [ ] Maximum one account per type per customer enforced
- [ ] Account created via `POST /api/accounts/create`
- [ ] Opening balances applied automatically on creation (Simple Access: $500.00, Savings: $100.00)
- [ ] See [Account Rules](Account-Rules) for full opening balance assumptions

**US-07 Monthly Fee**
- [ ] Cron job runs on the 1st of each month (`0 0 1 * *`) and deducts $2.50 from all eligible Simple Access accounts
- [ ] Opening month is free — first charge on the 1st of the following month
- [ ] Accounts already charged this calendar month are skipped (idempotent)
- [ ] `last_fee_deducted_at` updated to today on each successful deduction
- [ ] Transaction record (`type: fee`) created per deduction
- [ ] SMS sent to customer on successful deduction
- [ ] Accounts with balance below $2.50 are skipped (not overdrawn) and customer is notified by SMS
- [ ] See [Account Rules](Account-Rules) for full fee rules

**US-08 Interest Rate**
- [ ] Admin updates rate via `PUT /api/accounts/interest-rate`
- [ ] Each rate change stored as a new row in `interest_rate_history` — history never overwritten
- [ ] New rate applies forward only from its `effective_from` date (not retroactively)
- [ ] Interest accrues daily: `balance × (annual_rate / 365) × days_in_period`
- [ ] First accrual period is pro-rated from account open date (`created_at`)
- [ ] If rate changes mid-period, period is split at each `effective_from` and sub-periods summed
- [ ] `last_interest_credited_at` updated on each credit; `NULL` on open → falls back to `created_at`
- [ ] See [Account Rules](Account-Rules) for full accrual calculation details and examples

---

## Epic 3 — Payments & Transaction History

> Covers money transfers, bill payments (manual and scheduled), transaction history, and SMS notifications.

| ID | User Story | Priority | Sprint | Status | Mobile |
|----|-----------|----------|--------|--------|--------|
| US-09 | As a customer, I want to transfer money to another account so that I can send funds easily. | 🔴 Must Have | Sprint 2 | ✅ Done | ✅ Done |
| US-10 | As a customer, I want to view my transaction history so that I can track all past transactions. | 🔴 Must Have | Sprint 2 | ✅ Done | ✅ Done |
| US-11 | As a customer, I want to receive an SMS notification when money is received so that I am aware of incoming funds. | 🔴 Must Have | Sprint 2 | ✅ Done | N/A |
| US-12 | As a customer, I want to pay bills manually so that I can settle utility and service payments. | 🔴 Must Have | Sprint 2 | ✅ Done | ✅ Done |
| US-13 | As a customer, I want to schedule automatic bill payments so that recurring bills are paid on time without manual effort. | 🟠 Should Have | Sprint 3 | ✅ Done | ✅ Done |

### Acceptance Criteria — Epic 3

**US-09 Transfer**
- [x] Form accepts destination account number, amount, description (optional)
- [x] Balance validated before processing
- [x] OTP required for transfers above $500 — two-step flow:
  - First submit calls `POST /api/auth/otp/send { purpose: "TRANSFER" }` and reveals OTP input field
  - Second submit includes `otpCode` in the transfer payload
  - If amount is changed after OTP is sent, the OTP step resets
- [x] Backend enforces OTP independently — rejects >$500 transfers without a valid `otpCode` regardless of frontend state
- [x] Atomic DB transaction (debit + credit together, rolled back if either fails)
- [x] Confirmation toast shown on success; `txn_number` (numeric receipt ID) returned in API response
- [ ] Confirmation screen displaying `txn_number` for customer record

**US-10 Transaction History**
- [x] Listed in reverse chronological order (newest first — backend returns DESC by default)
- [x] Separate statement per account — one tab per account (e.g. Simple Access | Savings), no aggregated view
- [x] Bank statement table layout: Date, Description, Debit, Credit, Balance columns
- [x] Debit amounts shown in red, credit amounts in green (separate columns, not a single signed amount)
- [x] Running balance shown on every row
- [x] Opening balance calculated from the oldest transaction in the returned set (displayed in statement footer as `Opening: FJD x,xxx.xx`)
- [x] Closing balance shown in statement footer (sourced from newest transaction's running balance)
- [x] Current balance shown in statement card header (sourced from `GET /api/accounts`)
- [x] Transaction type, reference number (`#txnNumber`), and account numbers shown as sub-text under description
- [x] Status badge shown for `pending` and `failed` transactions — completed transactions show no badge
- [x] Fetched via `GET /api/transactions?accountId=<id>` — one request per account tab
- [ ] Filterable by date range and type
- [ ] Paginated for large histories

**US-11 SMS Notification**
- [x] SMS sent within 30 seconds of credit — fired immediately after `dbTx.commit()` in `TransferService`
- [x] Includes amount, sender reference (sender account number), and new balance
- [x] Async — fire-and-forget (`void` IIFE after commit) — does not block API response

**US-12 Manual Bill Payment**
- [x] Payment requires a saved biller — user selects from their saved biller list (`/api/billers/saved`)
- [x] Payment can only be made from a Simple Access account — savings accounts are rejected
- [x] Accepts `account_id`, `saved_biller_id`, `amount`, and optional `description`
- [x] Balance validated before processing
- [x] Receipt with numeric `txn_number` returned in API response (e.g. `1741947823411`) — replaces the previous `BIL-YYYYMMDD-XXXXX` string format
- [x] Recorded as `bill_payment` type in transaction history with `from_account_id` captured
- [x] Optional description stored on the transaction (e.g. "July Electricity Bill") — falls back to auto-generated if omitted
- [x] SMS notification sent to customer after successful payment (non-blocking)

**US-13 Scheduled Payments**
- [ ] Accepts biller code, amount, start date, frequency
- [ ] Cron executes on due date
- [ ] SMS confirmation sent
- [ ] Customer can view, pause, cancel
- [ ] Failed payments flagged and customer notified

---

## Epic 4 — Bank Statements

> Customers can view and download their bank statement for any date range.

| ID | User Story | Priority | Sprint | Status | Mobile |
|----|-----------|----------|--------|--------|--------|
| US-14 | As a customer, I want to view my bank statement online so that I can see a summary of my account activity. | 🔴 Must Have | Sprint 3 | ✅ Done | ✅ Done |
| US-15 | As a customer, I want to download my bank statement as a PDF so that I have a copy for personal records. | 🔴 Must Have | Sprint 3 | ✅ Done | ✅ Done |

### Acceptance Criteria — Epic 4

**US-14 View Statement**
- [ ] Date range selector (from / to)
- [ ] Shows opening balance, all transactions, closing balance
- [ ] Totals row (total debits, total credits)
- [ ] Responsive table on all screen sizes

**US-15 Download PDF**
- [ ] Bank of Fiji branding in header
- [ ] Includes customer name, account number, date range
- [ ] All transactions with running balance
- [ ] Generated server-side, downloads automatically

---

## Epic 5 — Loan Applications

> Customers can browse loan products and submit applications online.
> **⚠️ Deferred to Phase 2 — not in scope for Assignment 1.** Core banking features (accounts, transfers, bills, transaction history) take priority.

| ID | User Story | Priority | Sprint | Status |
|----|-----------|----------|--------|--------|
| US-16 | As a customer, I want to apply for a bank loan online through an interactive form so that I can access credit without visiting a branch. | 🟠 Should Have | Phase 2 | 🚫 Deferred |
| US-17 | As a customer, I want to view available loan products and interest rates so that I can compare options before applying. | 🟢 Could Have | Phase 2 | 🚫 Deferred |

### Acceptance Criteria — Epic 5

**US-16 Loan Application**
- [ ] Form collects loan type, amount, duration, employment status, income
- [ ] Client-side validation on all fields
- [ ] Application saved with status "pending"
- [ ] Reference number shown on confirmation

**US-17 Loan Products**
- [ ] Publicly accessible (no login required)
- [ ] Shows name, rate, min/max amount, max duration
- [ ] Apply Now button links to application form

---

## Epic 6 — Tax Reporting (FRCS)

> Year-end tax reporting to Fiji Revenue & Customs Service, including TIN management and withholding tax.

| ID | User Story | Priority | Sprint | Status | Mobile |
|----|-----------|----------|--------|--------|--------|
| US-18 | As a bank admin, I want the system to generate year-end interest summaries and send them to FRCS so that tax reporting obligations are met. | 🟠 Should Have | Sprint 3 | ✅ Done | N/A |
| US-19 | As a customer, I want to provide or update my TIN so that the correct tax rate is applied to my interest earnings. | 🟢 Could Have | Sprint 3 | ✅ Done | ✅ Done |

### Acceptance Criteria — Epic 6

**US-18 FRCS Reporting**
- [ ] Calculates total interest per account per year
- [ ] Applies non-resident withholding tax where `is_resident = false` or `tin IS NULL`
- [ ] Generates FRCS-compatible report (JSON/CSV)
- [ ] Admin-only endpoint
- [ ] Mocked FRCS API in development

**US-19 TIN Update**
- [x] TIN field in customer profile settings
- [x] Updates `users.tin` and sets `is_resident = true` (non-residents who have been granted residency pass `is_resident: true` alongside their TIN — both fields updated atomically in a single `PUT /api/tax/profile/tin` call)
- [x] Future interest uses resident rate after update
- [x] Confirmation message on success

---

*Last updated: 22 March 2026 — US-19 marked Done; non-resident residency upgrade implemented via `PUT /api/tax/profile/tin` with optional `is_resident: true` field*
