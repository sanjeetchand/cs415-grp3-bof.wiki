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

## Story Point Scale

| Points | Complexity |
|--------|-----------|
| 1–2 | Trivial — simple CRUD, minor UI |
| 3 | Small — straightforward feature with basic logic |
| 5 | Medium — multiple components, some business logic |
| 8 | Large — complex logic, multiple integrations |

---

## Epic 1 — Authentication & Security

> Covers user registration, login, logout, and OTP verification for high-value transactions.

| ID | User Story | Priority | Points | Sprint |
|----|-----------|----------|--------|--------|
| US-01 | As a customer, I want to register an account with my personal details so that I can access online banking services. | 🔴 Must Have | 3 | Sprint 1 |
| US-02 | As a customer, I want to log in with my credentials so that I can securely access my account. | 🔴 Must Have | 3 | Sprint 1 |
| US-03 | As a customer, I want to receive an OTP via SMS before high-value transactions so that my account is protected from unauthorized transfers. | 🔴 Must Have | 5 | Sprint 2 |
| US-04 | As a customer, I want to log out of my session so that my account is secure when I am done. | 🔴 Must Have | 2 | Sprint 1 |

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

| ID | User Story | Priority | Points | Sprint |
|----|-----------|----------|--------|--------|
| US-05 | As a customer, I want to view my account balance and account details so that I can track my finances. | 🔴 Must Have | 3 | Sprint 2 |
| US-06 | As a customer, I want to open a Simple Access or Savings account so that I can choose the account type that suits my needs. | 🔴 Must Have | 3 | Sprint 2 |
| US-07 | As a bank admin, I want the system to automatically charge $2.50/month to Simple Access accounts so that maintenance fees are collected without manual intervention. | 🟠 Should Have | 3 | Sprint 3 |
| US-08 | As a bank admin, I want the system to apply the Reserve Bank of Fiji variable interest rate to Savings accounts so that interest is accurately calculated. | 🟠 Should Have | 5 | Sprint 3 |

### Acceptance Criteria — Epic 2

**US-05 View Balance**
- [ ] Dashboard shows account type, balance, and masked account number
- [ ] Balance refreshes on page load
- [ ] Fetched from `GET /api/accounts`

**US-06 Open Account**
- [ ] Both account types available with clear descriptions
- [ ] Simple Access shows $2.50/month fee notice
- [ ] Savings shows current variable interest rate
- [ ] Account created via `POST /api/accounts/create`

**US-07 Monthly Fee**
- [ ] Cron job deducts $2.50 monthly from all Simple Access accounts
- [ ] Transaction record created per deduction
- [ ] SMS sent to customer on deduction
- [ ] Accounts below $2.50 are flagged, not overdrawn

**US-08 Interest Rate**
- [ ] Admin updates rate via `PUT /api/accounts/interest-rate`
- [ ] New rate applies forward only (not retroactively)
- [ ] Interest credited monthly: `balance × (annual_rate / 12)`
- [ ] Audit trail of all rate changes maintained

---

## Epic 3 — Transactions & Transfers

> Covers money transfers, bill payments (manual and scheduled), transaction history, and SMS notifications.

| ID | User Story | Priority | Points | Sprint |
|----|-----------|----------|--------|--------|
| US-09 | As a customer, I want to transfer money to another account so that I can send funds easily. | 🔴 Must Have | 5 | Sprint 2 |
| US-10 | As a customer, I want to view my transaction history so that I can track all past transactions. | 🔴 Must Have | 3 | Sprint 2 |
| US-11 | As a customer, I want to receive an SMS notification when money is received so that I am aware of incoming funds. | 🔴 Must Have | 3 | Sprint 2 |
| US-12 | As a customer, I want to pay bills manually so that I can settle utility and service payments. | 🔴 Must Have | 3 | Sprint 2 |
| US-13 | As a customer, I want to schedule automatic bill payments so that recurring bills are paid on time without manual effort. | 🟠 Should Have | 8 | Sprint 3 |

### Acceptance Criteria — Epic 3

**US-09 Transfer**
- [ ] Form accepts destination account number, amount, description
- [ ] Balance validated before processing
- [ ] OTP required above $500
- [ ] Atomic DB transaction (debit + credit together)
- [ ] Confirmation screen with reference number

**US-10 Transaction History**
- [ ] Listed in reverse chronological order
- [ ] Shows date, description, debit/credit, running balance
- [ ] Filterable by date range and type
- [ ] Paginated for large histories

**US-11 SMS Notification**
- [ ] SMS sent within 30 seconds of credit
- [ ] Includes amount, sender reference, new balance
- [ ] Async — does not block API response

**US-12 Manual Bill Payment**
- [ ] Accepts biller code, account reference, amount
- [ ] Balance validated before processing
- [ ] Receipt with reference number generated
- [ ] Recorded as "Bill Payment" in history

**US-13 Scheduled Payments**
- [ ] Accepts biller code, amount, start date, frequency
- [ ] Cron executes on due date
- [ ] SMS confirmation sent
- [ ] Customer can view, pause, cancel
- [ ] Failed payments flagged and customer notified

---

## Epic 4 — Bank Statements

> Customers can view and download their bank statement for any date range.

| ID | User Story | Priority | Points | Sprint |
|----|-----------|----------|--------|--------|
| US-14 | As a customer, I want to view my bank statement online so that I can see a summary of my account activity. | 🔴 Must Have | 5 | Sprint 3 |
| US-15 | As a customer, I want to download my bank statement as a PDF so that I have a copy for personal records. | 🔴 Must Have | 5 | Sprint 3 |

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

| ID | User Story | Priority | Points | Sprint |
|----|-----------|----------|--------|--------|
| US-16 | As a customer, I want to apply for a bank loan online through an interactive form so that I can access credit without visiting a branch. | 🟠 Should Have | 5 | Sprint 3 |
| US-17 | As a customer, I want to view available loan products and interest rates so that I can compare options before applying. | 🟢 Could Have | 3 | Sprint 3 |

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

| ID | User Story | Priority | Points | Sprint |
|----|-----------|----------|--------|--------|
| US-18 | As a bank admin, I want the system to generate year-end interest summaries and send them to FRCS so that tax reporting obligations are met. | 🟠 Should Have | 8 | Sprint 3 |
| US-19 | As a customer, I want to provide or update my TIN so that the correct tax rate is applied to my interest earnings. | 🟢 Could Have | 3 | Sprint 3 |

### Acceptance Criteria — Epic 6

**US-18 FRCS Reporting**
- [ ] Calculates total interest per account per year
- [ ] Applies non-resident withholding tax where `is_resident = false` or `tin IS NULL`
- [ ] Generates FRCS-compatible report (JSON/CSV)
- [ ] Admin-only endpoint
- [ ] Mocked FRCS API in development

**US-19 TIN Update**
- [ ] TIN field in customer profile settings
- [ ] Updates `users.tin` and sets `is_resident = true`
- [ ] Future interest uses resident rate after update
- [ ] Confirmation message on success

---

## Story Points Summary

| Epic | Total Points | Must Have | Should Have | Could Have |
|------|-------------|-----------|-------------|------------|
| E1 — Auth & Security | 13 | 13 | 0 | 0 |
| E2 — Account Management | 14 | 6 | 8 | 0 |
| E3 — Transactions | 22 | 14 | 8 | 0 |
| E4 — Statements | 10 | 10 | 0 | 0 |
| E5 — Loans | 8 | 0 | 5 | 3 |
| E6 — Tax / FRCS | 11 | 0 | 8 | 3 |
| **Total** | **78** | **43** | **29** | **6** |

---

*Last updated: March 2026*
