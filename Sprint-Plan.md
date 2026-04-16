# 🏃 Sprint Plan

> 3-week Agile sprint plan for the Bank of Fiji Online Banking System.
> Each sprint maps directly to the client's weekly milestone.

---

## Sprint Overview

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

*Last updated: 16 April 2026 — Assignment 2 mobile app 90%+ complete; all core features implemented in Kotlin/Jetpack Compose*
