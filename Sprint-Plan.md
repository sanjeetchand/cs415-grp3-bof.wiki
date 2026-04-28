# 🏃 Sprint Plan

> 3-week Agile sprint plan for the Bank of Fiji Online Banking System.
> Each sprint maps directly to the client's weekly milestone.

---

## Sprint Overview

### Assignment 3 — Evolution & New Increment (🔴 IN PROGRESS)
| Sprint | Week | Client Milestone |
|--------|------|-----------------|
| [A3 Sprint 1](#a3-sprint-1) | Week 1 | Fee strategies coded + tested; business account DB; notification config shell |
| [A3 Sprint 2](#a3-sprint-2) | Week 2 | apply-fees endpoint; Net Income PDF; full test suite; notification config wired |
| [A3 Sprint 3](#a3-sprint-3) | Week 3 | Mobile parity; UAT; wiki updated; final merge + submission |

### Assignment 1 — Web Application (✅ COMPLETED)
| Sprint | Week | Client Milestone |
|--------|------|-----------------|
| [Sprint 1](#sprint-1) | Week 1 | Login/logout + project structure working |
| [Sprint 2](#sprint-2) | Week 2 | 30% of features functional |
| [Sprint 3](#sprint-3) | Week 3 | All remaining features + demo ready |

### Assignment 2 — Mobile App (🔴 IN PROGRESS)
| Sprint | Week | Client Milestone |
|--------|------|-----------------|
| [Mobile Sprint 1](#mobile-sprint-1) | Week 1 | Scaffold + Auth (Register/Login/Logout) |
| [Mobile Sprint 2](#mobile-sprint-2) | Week 2 | Core features (Transfer, Bills, Dashboard, History) |
| [Mobile Sprint 3](#mobile-sprint-3) | Week 3+ | Polish + Statements + PDF + TIN + Password Change |

---

## Team Capacity (4 Members)

| Member | Role | Available Sprints |
|--------|------|------------------|
| Sanjeet | Project Manager | All sprints (coordination + Wiki + lead dev) |
| Shyna | Backend Dev 1 | All sprints |
| Nishal | Backend Dev 2 | All sprints |
| Sultan | Frontend Dev | All sprints |

---

<a name="sprint-1"></a>
## Sprint 1 — Foundation & Authentication
**Week 1 | Goal: Login/logout working, project structure deployed**

> Client expects: A working login page as the baseline deliverable.

| Task ID | Story | Task | Assignee | Priority |
|---------|-------|------|----------|----------|
| T-01 | — | Set up GitHub repo, project structure, README, GitHub Projects board | Sanjeet | 🔴 Must Have | ✅ Done |
| T-02 | US-01 | Design DB schema (users, accounts, transactions, otp_tokens tables) | Shyna & Sanjeet | 🔴 Must Have | ✅ Done |
| T-03 | US-01 | Backend: `POST /api/auth/register` endpoint | Shyna | 🔴 Must Have | ✅ Done |
| T-04 | US-02 | Backend: `POST /api/auth/login` endpoint (JWT token issued) | Nishal & Sanjeet| 🔴 Must Have | ✅ Done |
| T-05 | US-04 | Backend: `POST /api/auth/logout` endpoint | Nishal | 🔴 Must Have | ✅ Done |
| T-06 | US-01 | Frontend: Registration page (form + API call) | Sultan & Sanjeet | 🔴 Must Have | ✅ Done |
| T-07 | US-02/04 | Frontend: Login page + Logout button + JWT session handling | Sultan | 🔴 Must Have | ✅ Done |
| T-08 | — | Create GitHub Wiki: Home, User Stories, initial backlog pages | Sanjeet | 🔴 Must Have | ✅ Done |


### Sprint 1 Definition of Done
- [x] User can register a new account
- [x] User can log in and receive a JWT token
- [x] User can log out and session is invalidated
- [x] Project repo structure is clean and documented
- [x] GitHub Projects board is live with all issues added
- [x] GitHub Wiki Home and User Stories pages published

**Sprint 1 Status: ✅ COMPLETED — Week 1**

---

<a name="sprint-2"></a>
## Sprint 2 — Core Banking Features (30% of Features)
**Week 2 | Goal: Account opening, money transfers, bill payment, transaction history**

> Client expects: At least 30% of the total system features working.
> Sprint 2 is focused on the four core banking conveniences: opening accounts, transferring money, paying bills, and viewing transaction history. Loans are deferred to Phase 2.

| Task ID | Story | Task | Assignee | Priority | Status |
|---------|-------|------|----------|----------|--------|
| T-09 | US-05/06 | Backend: Account creation API + account type selection (Simple/Savings) — AccountService + AccountController + routes | Shyna | 🔴 Must Have | ✅ Done |
| T-10 | US-05 | Frontend: Dashboard showing balance, account type, account number + account creation dialog | Sultan | 🔴 Must Have | ✅ Done |
| T-11 | US-09 | Backend: Money transfer API with balance validation + atomic DB transaction + OTP gate > $500 — TransferService | Nishal | 🔴 Must Have | 🔄 In Progress |
| T-12 | US-03 | Backend: OTP endpoints `POST /api/auth/otp/send` + `POST /api/auth/otp/verify` + SMS notification | Shyna | 🔴 Must Have | 🔄 In Progress |
| T-13 | US-10 | Backend: Transaction history API `GET /api/transactions` with filters | Nishal | 🔴 Must Have | 🔄 In Progress |
| T-14 | US-10 | Frontend: Transaction history page with date filter | Sultan | 🔴 Must Have | 🔄 In Progress |
| T-15 | US-09 | Frontend: Money transfer form + OTP verification dialog | Sultan | 🔴 Must Have | 🔄 In Progress |
| T-16 | US-12 | Backend: Saved billers management — BillerService + BillerController + `/api/billers` routes + `user_billers` table | Sanjeet | 🔴 Must Have | ✅ Done |
| T-17 | US-12 | Frontend: Bills page — view/add/remove saved billers with confirmation dialog | Sanjeet | 🔴 Must Have | ✅ Done |
| T-18 | US-12 | Backend: Bill payment API `POST /api/transactions/bills/pay` + ScheduledPayment model | Shyna | 🔴 Must Have | 🔄 In Progress |
| T-19 | US-12 | Frontend: Bill payment form (pay from saved billers) | Sultan | 🔴 Must Have | 🔄 In Progress |
| T-20 | — | Update Wiki: Sprint 2 standup notes, UAT test cases draft, Sprint-Plan status | Sanjeet | 🔴 Must Have | 🔄 In Progress |

### Sprint 2 Definition of Done
- [ ] Customers can open a Simple Access or Savings account
- [ ] Customers can view their account balance and details on the dashboard
- [ ] Money transfers work end-to-end, with OTP required above $500
- [ ] Transaction history visible and filterable by date
- [ ] Manual bill payment processes correctly with a receipt
- [x] SMS notification fires on money received
- [ ] All Sprint 2 standup notes recorded in Wiki

**Sprint 2 Status: 🔄 IN PROGRESS — Week 2**

> **Key dependency:** Shyna's OTP endpoints (T-12) must merge before Nishal can wire the $500 OTP gate and Sultan can build the OTP dialog.
> Shyna's Accounts API (T-09) must merge before Sultan can populate the transfer form dropdowns.

---

<a name="sprint-3"></a>
## Sprint 3 — Remaining Features & Polish
**Week 3 | Goal: All features complete, demo ready, submission packaged**

> Client expects: Full system working and demonstrable.

| Task ID | Story | Task | Assignee | Priority | Status |
|---------|-------|------|----------|----------|--------|
| T-21 | US-14/15 | Backend: Statement generation API + PDF export (PDFKit) | Nishal | 🔴 Must Have | ⬜ Not Started |
| T-22 | US-14/15 | Frontend: Statement viewer page + Download PDF button | Sultan | 🔴 Must Have | ⬜ Not Started |
| T-23 | US-13 | Backend: Scheduled bill payment cron job (node-cron) | Shyna | 🟠 Should Have | ⬜ Not Started |
| T-24 | US-13 | Frontend: Schedule payment form + manage scheduled payments | Sultan | 🟠 Should Have | ⬜ Not Started |
| T-25 | US-07/08 | Backend: Monthly fee deduction + interest rate application scheduled jobs | Nishal | 🟠 Should Have | ⬜ Not Started |
| T-26 | US-18 | Backend: Year-end interest summary + FRCS reporting module | Shyna | 🟠 Should Have | ⬜ Not Started |
| T-27 | US-17/19 | Frontend: TIN update in profile settings | Sultan | 🟢 Could Have | ⬜ Not Started |
| T-28 | — | Integration testing, bug fixes, UAT run-through | All | 🔴 Must Have | ⬜ Not Started |
| T-29 | — | Final Wiki update + submission packaging (`assign1_Grp3.zip`) | Sanjeet | 🔴 Must Have | ⬜ Not Started |

### Sprint 3 Definition of Done
- [ ] Bank statements viewable and downloadable as PDF
- [ ] Scheduled bill payments configured and executing
- [ ] Monthly fee and interest jobs running
- [ ] FRCS year-end summary generated (mocked)
- [ ] All UAT test cases executed and passed
- [ ] Final Wiki fully updated
- [ ] Submission zipped as `assign1_Grp3.zip` and submitted via group leader's Moodle

---

---

<a name="mobile-sprint-1"></a>
## Mobile Sprint 1 — Scaffold & Authentication
**Week 1 | Goal: Native app structure + Login/Register/Logout**

| Feature | Assignee | Priority | Status |
|---------|----------|----------|--------|
| Project scaffold (Gradle, Android Studio setup) | Sanjeet | 🔴 Must | ✅ Done |
| Retrofit 2 API client + Bearer token interceptor | Sanjeet | 🔴 Must | ✅ Done |
| EncryptedSharedPreferences token storage | Sanjeet | 🔴 Must | ✅ Done |
| Registration screen (Jetpack Compose) | Sanjeet | 🔴 Must | ✅ Done |
| Login screen + session persistence | Sanjeet | 🔴 Must | ✅ Done |
| Logout + session clearing | Sanjeet | 🔴 Must | ✅ Done |

**Status: ✅ COMPLETED**

---

<a name="mobile-sprint-2"></a>
## Mobile Sprint 2 — Core Banking Features
**Week 2 | Goal: Dashboard, Transfers, Bills, Transaction History**

| Feature | Assignee | Priority | Status |
|---------|----------|----------|--------|
| Dashboard screen (account balance, accounts) | Sultan | 🔴 Must | ✅ Done |
| Money transfer screen + OTP flow | Sultan/Nishal | 🔴 Must | ✅ Done |
| Transaction history per account | Sultan | 🔴 Must | ✅ Done |
| Bill payment screen (saved billers) | Nishal | 🔴 Must | ✅ Done |
| Scheduled bill payment screen | Nishal | 🟠 Should | ✅ Done |

**Status: ✅ COMPLETED**

---

<a name="mobile-sprint-3"></a>
## Mobile Sprint 3 — Statements, Profile & Polish
**Week 3+ | Goal: Statements, PDFs, TIN, Password Change, UI Polish**

| Feature | Assignee | Priority | Status |
|---------|----------|----------|--------|
| Bank statement screen (date filter) | Sultan | 🔴 Must | ✅ Done |
| PDF download + branding | Sultan | 🔴 Must | ✅ Done |
| Profile screen (view/edit user info) | Shyna | 🟢 Could | ✅ Done |
| TIN update endpoint integration | Shyna | 🟢 Could | ✅ Done |
| Change password screen | Shyna | 🟢 Could | ✅ Done |
| UI theme + Jetpack Compose polish | All | 🟠 Should | ✅ Done |

**Status: ✅ COMPLETED — 90%+ of Assignment 2 features implemented**

---

## Backlog (Deferred — Not in Assignment 1)

These items are out of scope for this assignment and deferred to Phase 2:

| Item | Reason |
|------|--------|
| Loan application form (US-16) | Deferred to Phase 2 — core banking flows (accounts, transfers, bills) take priority |
| Loan products page (US-17) | Deferred to Phase 2 along with full loan workflow |
| Loan approval workflow (internal) | Out of scope — BoF processes internally |
| Real FRCS API integration | FRCS mocked in Assign 1 |
| Admin dashboard UI | Backend admin endpoints sufficient for Assign 1 |

---

<a name="a3-sprint-1"></a>
## A3 Sprint 1 — Fee Strategy + Business Account
**Week 1 | Goal: Strategy pattern coded and tested; business account in DB; notification config shell**

| Task ID | Feature | Task | Assignee | Priority | Status |
|---------|---------|------|----------|----------|--------|
| A3-T-01 | Fee Management | `IAccountFeeStrategy` interface + `SimpleAccessFeeStrategy` | Shyna | 🔴 Must | ✅ Done |
| A3-T-02 | Fee Management | `SavingsFeeStrategy` (1 free withdrawal/month) | Shyna | 🔴 Must | ✅ Done |
| A3-T-03 | Fee Management | `BusinessFeeStrategy` ($20 if net input < $2000) | Shyna | 🔴 Must | ✅ Done |
| A3-T-04 | Fee Management | `FeeConfiguration` DB model + migration | Shyna | 🔴 Must | ✅ Done |
| A3-T-05 | Fee Management | `FeeService.chargeMonthlyFees()` — atomic, idempotent | Shyna | 🔴 Must | ✅ Done |
| A3-T-06 | Fee Management | `POST /api/fees/apply`, `GET /api/fees`, `PUT /api/fees/configure` routes | Sanjeet | 🔴 Must | ✅ Done |
| A3-T-07 | Transactions | Double-entry direction column (`debit`/`credit`) on transactions | Sanjeet | 🔴 Must | ✅ Done |
| A3-T-08 | Fee Management | Unit tests — all three fee strategies | Nishal | 🔴 Must | ⬜ Not Started |
| A3-T-09 | Notification Config | Admin notification config page shell (web) | Sultan | 🔴 Must | ⬜ Not Started |

**Sprint 1 Status: 🔄 IN PROGRESS**

---

<a name="a3-sprint-2"></a>
## A3 Sprint 2 — Net Income Report + Notification Config
**Week 2 | Goal: PDF report end-to-end; notification config connected; full test suite**

| Task ID | Feature | Task | Assignee | Priority | Status |
|---------|---------|------|----------|----------|--------|
| A3-T-10 | Net Income Report | `GET /api/reports/net-income?from=&to=` — aggregates fees + interest | Nishal | 🔴 Must | ⬜ Not Started |
| A3-T-11 | Net Income Report | `GET /api/reports/net-income/pdf` — PDFKit report with BoF branding | Nishal | 🔴 Must | ⬜ Not Started |
| A3-T-12 | Net Income Report | Web UI: date range picker + PDF download button | Sultan | 🔴 Must | ⬜ Not Started |
| A3-T-13 | Notification Config | Backend: `PUT /api/admin/notifications/config` + config model | Shyna | 🔴 Must | ⬜ Not Started |
| A3-T-14 | Notification Config | Web UI: event toggles (loan due, bill pay, money sent/received) | Sultan | 🔴 Must | ⬜ Not Started |
| A3-T-15 | Testing | `FeeService` integration tests | Nishal | 🔴 Must | ⬜ Not Started |
| A3-T-16 | Testing | `TransferService` coverage to ≥ 90% | Nishal | 🔴 Must | ⬜ Not Started |
| A3-T-17 | Business Account | Business account type visible in open-account flow (web) | Sultan | 🟠 Should | ⬜ Not Started |

**Sprint 2 Status: ⬜ NOT STARTED**

---

<a name="a3-sprint-3"></a>
## A3 Sprint 3 — Mobile Parity, UAT & Submission
**Week 3 | Goal: Mobile shows new features; UAT complete; wiki finalised; submission packaged**

| Task ID | Feature | Task | Assignee | Priority | Status |
|---------|---------|------|----------|----------|--------|
| A3-T-18 | Cross-platform | Mobile: business account visible on dashboard | Sultan | 🔴 Must | ⬜ Not Started |
| A3-T-19 | Cross-platform | Mobile: net income report PDF download | Sultan | 🟠 Should | ⬜ Not Started |
| A3-T-20 | Cross-platform | Mobile: notification preferences screen | Sultan | 🟠 Should | ⬜ Not Started |
| A3-T-21 | UAT | UAT doc: fees, report, notification config — precondition/steps/expected/actual/pass | Sanjeet | 🔴 Must | ⬜ Not Started |
| A3-T-22 | Wiki | Update Architecture, Design Patterns, TDD, Standups pages | Sanjeet | 🔴 Must | 🔄 In Progress |
| A3-T-23 | Submission | Final zip `assign3_Grp3.zip` + mark allocation sheet + Moodle submit | Sanjeet | 🔴 Must | ⬜ Not Started |

**Sprint 3 Status: ⬜ NOT STARTED**

### A3 Definition of Done
- [ ] All three fee strategies execute correctly (UAT verified)
- [ ] Fee amounts are admin-configurable via `PUT /api/fees/configure`
- [ ] Net income PDF report generated for any admin-supplied date range
- [ ] Admin notification config toggles save and persist
- [ ] All services hit coverage thresholds (FeeService, TransferService ≥ 90%)
- [ ] Business account type visible on web and mobile
- [ ] 6+ stand-up entries logged in wiki
- [ ] UML class diagram for Strategy pattern on wiki
- [ ] File named `assign3_Grp3.zip`, mark allocation sheet signed by all members

---

*Last updated: 25 April 2026 — Added Assignment 3 sprint plan; A3 Sprint 1 partially complete (fee management + transaction direction done)*
