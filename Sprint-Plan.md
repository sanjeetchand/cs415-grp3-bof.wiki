<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🏃 Sprint Plan</h1>
<blockquote>
<p>3-week Agile sprint plan for the Bank of Fiji Online Banking System.
Each sprint maps directly to the client's weekly milestone.</p>
</blockquote>
<hr>
<h2>Sprint Overview</h2>

Sprint | Week | Client Milestone | Total Points
-- | -- | -- | --
Sprint 1 | Week 1 | Login/logout + project structure working | 20 pts
Sprint 2 | Week 2 | 30% of features functional | 37 pts
Sprint 3 | Week 3 | All remaining features + demo ready | 46 pts


<blockquote>
<p>Update this table at the end of each sprint retrospective.</p>
</blockquote>
<hr>
<p><em>Last updated: March 2026</em></p></body></html><!--EndFragment-->
</body>
</html># 🏃 Sprint Plan

> 3-week Agile sprint plan for the Bank of Fiji Online Banking System.
> Each sprint maps directly to the client's weekly milestone.

---

## Sprint Overview

| Sprint | Week | Client Milestone | Total Points |
|--------|------|-----------------|-------------|
| [[Sprint 1](https://claude.ai/chat/c66783cd-e57c-403f-91df-e7c17cd2c827#sprint-1)](#sprint-1) | Week 1 | Login/logout + project structure working | 20 pts |
| [[Sprint 2](https://claude.ai/chat/c66783cd-e57c-403f-91df-e7c17cd2c827#sprint-2)](#sprint-2) | Week 2 | 30% of features functional | 37 pts |
| [[Sprint 3](https://claude.ai/chat/c66783cd-e57c-403f-91df-e7c17cd2c827#sprint-3)](#sprint-3) | Week 3 | All remaining features + demo ready | 46 pts |

---

## Team Capacity (4 Members)

| Member | Role | Available Sprints |
|--------|------|------------------|
| Member A | Project Manager | All sprints (coordination + Wiki) |
| Member B | Backend Dev 1 | All sprints |
| Member C | Backend Dev 2 | All sprints |
| Member D | Frontend Dev | All sprints |

> If a 5th member joins: redistribute Sprint 2 backend tasks (T-12 to T-16)

---

<a name="sprint-1"></a>
## Sprint 1 — Foundation & Authentication
**Week 1 | Goal: Login/logout working, project structure deployed**

> Client expects: A working login page as the baseline deliverable.

| Task ID | Story | Task | Assignee | Priority | Points |
|---------|-------|------|----------|----------|--------|
| T-01 | — | Set up GitHub repo, project structure, README, GitHub Projects board | Member A | 🔴 Must Have | 2 |
| T-02 | US-01 | Design DB schema (users, accounts, transactions, otp_tokens tables) | Member B | 🔴 Must Have | 3 |
| T-03 | US-01 | Backend: `POST /api/auth/register` endpoint | Member B | 🔴 Must Have | 3 |
| T-04 | US-02 | Backend: `POST /api/auth/login` endpoint (JWT token issued) | Member C | 🔴 Must Have | 3 |
| T-05 | US-04 | Backend: `POST /api/auth/logout` endpoint | Member C | 🔴 Must Have | 1 |
| T-06 | US-01 | Frontend: Registration page (form + API call) | Member D | 🔴 Must Have | 3 |
| T-07 | US-02/04 | Frontend: Login page + Logout button + JWT session handling | Member D | 🔴 Must Have | 3 |
| T-08 | — | Create GitHub Wiki: Home, User Stories, initial backlog pages | Member A | 🔴 Must Have | 2 |

**Sprint 1 Total: 20 points**

### Sprint 1 Definition of Done
- [ ] User can register a new account
- [ ] User can log in and receive a JWT token
- [ ] User can log out and session is invalidated
- [ ] Project repo structure is clean and documented
- [ ] GitHub Projects board is live with all issues added
- [ ] GitHub Wiki Home and User Stories pages published

---

<a name="sprint-2"></a>
## Sprint 2 — Core Banking Features (30% of Features)
**Week 2 | Goal: Accounts, balance, transfers, transaction history, bill payment, SMS**

> Client expects: At least 30% of the total system features working.

| Task ID | Story | Task | Assignee | Priority | Points |
|---------|-------|------|----------|----------|--------|
| T-09 | US-05/06 | Backend: Account creation API + account type selection (Simple/Savings) | Member B | 🔴 Must Have | 3 |
| T-10 | US-05 | Frontend: Dashboard showing balance, account type, account number | Member D | 🔴 Must Have | 3 |
| T-11 | US-09 | Backend: Money transfer API with balance validation + atomic DB transaction | Member C | 🔴 Must Have | 5 |
| T-12 | US-03 | Backend: OTP generation + SMS notification service (Twilio or mock) | Member B | 🔴 Must Have | 5 |
| T-13 | US-10 | Backend: Transaction history API `GET /api/transactions` with filters | Member C | 🔴 Must Have | 3 |
| T-14 | US-10 | Frontend: Transaction history page with date filter | Member D | 🔴 Must Have | 3 |
| T-15 | US-09 | Frontend: Money transfer form + OTP verification screen | Member D | 🔴 Must Have | 5 |
| T-16 | US-12 | Backend: Manual bill payment API `POST /api/transactions/bills/pay` | Member B | 🔴 Must Have | 3 |
| T-17 | US-12 | Frontend: Bill payment form | Member D | 🔴 Must Have | 3 |
| T-18 | — | Update Wiki: Sprint 2 backlog, standup notes, UAT test cases draft | Member A | 🔴 Must Have | 2 |

**Sprint 2 Total: 35 points**

### Sprint 2 Definition of Done
- [ ] Customers can view their account balance and details
- [ ] Customers can open a Simple Access or Savings account
- [ ] Money transfers work with OTP above $500 threshold
- [ ] Transaction history visible with date filter
- [ ] Manual bill payment processes correctly
- [ ] SMS notification fires on money received
- [ ] All Sprint 2 standup notes recorded in Wiki

---

<a name="sprint-3"></a>
## Sprint 3 — Remaining Features & Polish
**Week 3 | Goal: All features complete, demo ready, submission packaged**

> Client expects: Full system working and demonstrable.

| Task ID | Story | Task | Assignee | Priority | Points |
|---------|-------|------|----------|----------|--------|
| T-19 | US-14/15 | Backend: Statement generation API + PDF export (PDFKit/jsPDF) | Member C | 🔴 Must Have | 5 |
| T-20 | US-14/15 | Frontend: Statement viewer page + Download PDF button | Member D | 🔴 Must Have | 3 |
| T-21 | US-13 | Backend: Scheduled bill payment cron job | Member B | 🟠 Should Have | 8 |
| T-22 | US-13 | Frontend: Schedule payment form + manage scheduled payments | Member D | 🟠 Should Have | 3 |
| T-23 | US-07/08 | Backend: Monthly fee deduction + interest rate application jobs | Member C | 🟠 Should Have | 5 |
| T-24 | US-16 | Frontend: Loan application form + Backend: save application API | Member D | 🟠 Should Have | 5 |
| T-25 | US-18 | Backend: Year-end interest summary + FRCS reporting module | Member B | 🟠 Should Have | 8 |
| T-26 | US-17/19 | Frontend: Loan products page + TIN update in profile | Member D | 🟢 Could Have | 3 |
| T-27 | — | Integration testing, bug fixes, UAT run-through | All | 🔴 Must Have | 5 |
| T-28 | — | Final Wiki update + submission packaging (`assign1_Grp3.zip`) | Member A | 🔴 Must Have | 2 |

**Sprint 3 Total: 47 points**

### Sprint 3 Definition of Done
- [ ] Bank statements viewable and downloadable as PDF
- [ ] Scheduled bill payments configured and executing
- [ ] Monthly fee and interest jobs running
- [ ] Loan application form working end-to-end
- [ ] FRCS year-end summary generated (mocked)
- [ ] All UAT test cases executed and passed
- [ ] Final Wiki fully updated
- [ ] Submission zipped as `assign1_Grp3.zip` and submitted via group leader's Moodle

---

## Backlog (Not Planned for Assignment 1)

These items are deferred to future assignments:

| Item | Reason |
|------|--------|
| Mobile App frontend | Explicitly a future assignment deliverable |
| Real FRCS API integration | FRCS mocked in Assign 1 |
| Admin dashboard UI | Backend admin endpoints sufficient for Assign 1 |
| Loan approval workflow | Out of scope — BoF processes internally |

---

## Velocity Tracking

| Sprint | Planned Points | Completed Points | Velocity |
|--------|---------------|-----------------|---------|
| Sprint 1 | 20 | — | — |
| Sprint 2 | 35 | — | — |
| Sprint 3 | 47 | — | — |

> Update this table at the end of each sprint retrospective.

---

*Last updated: March 2026*