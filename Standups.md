# Standup Meeting Notes

> Daily standup records for the Bank of Fiji project.
> **Required by assignment:** Record what each member did, plans to do, and any blockers.
> Add a new entry for every meeting session. Target: at least 2 standups per sprint = minimum 6 total.

---

## Standup Template (Copy This)

```
---

### Standup — DD/MM/2026
**Sprint:** Sprint X (Week X)
**Present:** Sanjeet, Shyna, Nishal, Sultan

| Member | What I did yesterday | What I'm doing today | Blockers |
|--------|---------------------|---------------------|---------|
| Sanjeet (PM) | | | |
| Shyna (Backend 1) | | | |
| Nishal (Backend 2) | | | |
| Sultan (Frontend) | | | |

**Notes / Decisions:**
>
```

---

## Standup Entries

*(Newest first — add new entries above this line)*

---

### Standup — 28/04/2026
**Sprint:** A3 Sprint 1 (Week 1)
**Present:** Sanjeet, Shyna, Nishal, Sultan

| Member | What I did yesterday | What I'm doing today | Blockers |
|--------|---------------------|---------------------|---------|
| Sanjeet (PM) | Updated GitHub Projects board with all A3 tasks and assignees; added A3 standup entries to wiki | Adding UML class diagram for Strategy pattern to wiki; updating ERD on Architecture page | None |
| Shyna (Backend 1) | Completed all three fee strategy classes (SimpleAccessFeeStrategy, SavingsFeeStrategy, BusinessFeeStrategy) and committed to branch | Writing unit tests for fee strategies; starting NotificationConfig DB model | None |
| Nishal (Backend 2) | Improved TransferService test coverage; reviewed fee strategy implementations | Scaffolding ReportService for `GET /api/reports/net-income` endpoint | None |
| Sultan (Frontend) | Added business account option to open-account web form dropdown | Reviewing frontend for A3 UI tasks; preparing net income report page shell | None |

**Notes / Decisions:**
> - AI usage policy confirmed cleared by Dr. Anurag Sharma — AI is permitted for all A3 features including core business logic
> - Fee strategies committed and reviewed; unit tests to be written by Shyna today
> - All A3-Sprint-1 tasks now unblocked; no dependencies outstanding

---

### Standup — 25/04/2026
**Sprint:** A3 Sprint 1 (Week 1)
**Present:** Sanjeet, Shyna, Nishal, Sultan

| Member | What I did yesterday | What I'm doing today | Blockers |
|--------|---------------------|---------------------|---------|
| Sanjeet (PM) | Drafted Change Request CR-001 (physical form + digital); created all CR email artefacts (EMAIL-01 through EMAIL-10); updated Change Management wiki page | Reviewing CR-001 with team; updating GitHub Projects board | None |
| Shyna (Backend 1) | Implemented SavingsFeeStrategy — withdrawal counting with free allowance logic | Implementing BusinessFeeStrategy — net input aggregation below threshold; starting FeeConfiguration model | None |
| Nishal (Backend 2) | Added `direction: debit | credit` column to transactions table; updated TransferService to write two rows per transfer (double-entry) | Reviewing and testing double-entry transaction recording end-to-end | None |
| Sultan (Frontend) | Reviewed A3 feature requirements; confirmed business account type dropdown is the first frontend task | Starting business account type option in open-account web flow | None |

**Notes / Decisions:**
> - CR-001 submitted — covers Fee Management, AOP, Notification Config, Net Income Report, and cross-platform parity
> - Double-entry transaction recording (debit + credit rows) merged — examiner previously penalised for missing this
> - Shyna completing all three fee strategy implementations this sprint

---

### Standup — 23/04/2026
**Sprint:** A3 Sprint 1 (Week 1)
**Present:** Sanjeet, Shyna, Nishal, Sultan

| Member | What I did yesterday | What I'm doing today | Blockers |
|--------|---------------------|---------------------|---------|
| Sanjeet (PM) | Set up A3 feature branches in GitHub; designed Strategy pattern UML (IAccountFeeStrategy interface + 3 concrete classes); shared design with team | Confirming AI usage policy with Dr. Sharma; setting up GitHub ISSUE_TEMPLATE for change requests | Waiting for AI policy clarification from Dr. Sharma |
| Shyna (Backend 1) | Reviewed Strategy pattern UML with Sanjeet | Starting IAccountFeeStrategy interface + SimpleAccessFeeStrategy implementation | None |
| Nishal (Backend 2) | Reviewed A3 spec for TransferService coverage requirements | Reviewing existing TransferService tests; planning additional test cases for ≥90% coverage | None |
| Sultan (Frontend) | Attended A3 planning session | Documenting frontend tasks for A3 sprint | None |

**Notes / Decisions:**
> - Strategy pattern locked in: IAccountFeeStrategy interface, three concrete strategy classes, FeeService holds Map<AccountType, IAccountFeeStrategy>
> - Fee amounts are NOT hard-coded in strategy classes — they come from fee_configurations DB table (admin-configurable)
> - AI policy to be confirmed before implementing core business logic

---

### Standup — 22/04/2026
**Sprint:** A3 Sprint 1 (Week 1)
**Present:** Sanjeet, Shyna, Nishal, Sultan

| Member | What I did yesterday | What I'm doing today | Blockers |
|--------|---------------------|---------------------|---------|
| Sanjeet (PM) | Reviewed Assignment 3 spec in detail; created A3 task breakdown with priority order | Setting up A3 branches; assigning tasks to team members in GitHub Projects | None |
| Shyna (Backend 1) | Reviewed A3 spec (fee management section) | Planning FeeConfiguration DB model fields; reviewing existing Account model for business type support | None |
| Nishal (Backend 2) | Reviewed A3 spec (testing and reporting sections) | Planning net income report endpoint structure | None |
| Sultan (Frontend) | Reviewed A3 spec (notification config and cross-platform sections) | Planning frontend deliverables for A3 | None |

**Notes / Decisions:**
> - Confirmed mandatory features: Account Fee Management (7%), Admin Notification Config GUI (3%), Net Income Report (3%), Comprehensive Testing (3%), Cross-Platform (2%)
> - Credit card and chatbot features deferred — not enough sprint capacity
> - Task allocation confirmed: Shyna → fee strategies + notification config backend; Nishal → reports + testing; Sultan → all frontend + mobile parity

---

### Standup — 21/04/2026
**Sprint:** A3 Sprint 1 Kickoff (Week 1)
**Present:** Sanjeet, Shyna, Nishal, Sultan

| Member | What I did yesterday | What I'm doing today | Blockers |
|--------|---------------------|---------------------|---------|
| Sanjeet (PM) | Completed Assignment 2 mobile submission preparation | Starting Assignment 3 planning — reading spec, reviewing feature weights | None |
| Shyna (Backend 1) | Finalised mobile bill payment integration testing | Reviewing A3 fee management requirements | None |
| Nishal (Backend 2) | Completed final mobile transfer OTP testing | Reviewing A3 testing requirements and coverage thresholds | None |
| Sultan (Frontend) | Completed mobile UI polish and password change feature | Reviewing A3 frontend requirements — notification config GUI and net income report | None |

**Notes / Decisions:**
> - Assignment 2 mobile app confirmed complete and submitted
> - A3 Sprint 1 officially starts today — first focus is planning, UML diagrams, and branch setup
> - Agreed: implement Strategy pattern for fee management; no if/else fee logic in FeeService

---

### Standup — 18/04/2026
**Sprint:** A2 → A3 Transition
**Present:** Sanjeet, Shyna, Nishal, Sultan

| Member | What I did yesterday | What I'm doing today | Blockers |
|--------|---------------------|---------------------|---------|
| Sanjeet (PM) | Merged final mobile PRs (password change, UI enhancements) | Preparing Assignment 2 submission; reading Assignment 3 spec | None |
| Shyna (Backend 1) | Code review on mobile profile and TIN update | Reviewing Assignment 3 backend requirements | None |
| Nishal (Backend 2) | Reviewed mobile transaction history and statement features | Supporting mobile testing; beginning A3 research | None |
| Sultan (Frontend) | Completed mobile password change UI | Final mobile UI testing and bug fixes | None |

**Notes / Decisions:**
> - Mobile app is feature-complete — all A2 user stories implemented and tested
> - Team transitioning to Assignment 3 starting week of 21/04/2026
> - A3 focus: fee management strategy pattern, net income report, admin notification config

---

### Standup — 16/04/2026
**Sprint:** Assignment 2 Mobile App (Mobile Sprint 3)
**Present:** Sanjeet, Shyna, Nishal, Sultan

| Member | What I did yesterday | What I'm doing today | Blockers |
|--------|---------------------|---------------------|---------|
| Sanjeet (PM) | Coordinated mobile feature merges and wiki updates | Preparing Assignment 2 submission package | None |
| Shyna (Backend) | Reviewed and tested mobile integration with payment endpoints | Final integration testing for mobile payment flows | None |
| Nishal (Backend) | Verified OTP flow works on mobile (Bearer token auth) | Supporting final testing of high-value transfers | None |
| Sultan (Frontend - Mobile) | Completed PDF download feature and UI polish | Final UI testing and bug fixes | None |

**Notes / Decisions:**
> - Mobile app 90%+ complete with all core features implemented
> - PDF statement download verified working on mobile
> - Password change feature merged and tested
> - Ready for final submission preparation

---

### Standup — 13/04/2026
**Sprint:** Assignment 2 Mobile App (Mobile Sprint 3)
**Present:** Sanjeet, Shyna, Nishal, Sultan

| Member | What I did yesterday | What I'm doing today | Blockers |
|--------|---------------------|---------------------|---------|
| Sanjeet (PM) | Reviewed TIN profile update on mobile | Coordinating final UI polish and testing | None |
| Shyna (Backend) | Tested password change endpoint with mobile app | Code review for remaining mobile features | None |
| Nishal (Backend) | Verified transfer OTP flow on mobile with emulator | Testing transaction history filtering | None |
| Sultan (Frontend - Mobile) | Completed bank statement screen with date filtering | Working on PDF download button and final UI touches | None |

**Notes / Decisions:**
> - Bank statement screen feature complete and integrated
> - Date range filtering working correctly
> - Mobile app approaching final submission status

---

### Standup — 10/04/2026
**Sprint:** Assignment 2 Mobile App (Mobile Sprint 2-3)
**Present:** Sanjeet, Shyna, Nishal, Sultan

| Member | What I did yesterday | What I'm doing today | Blockers |
|--------|---------------------|---------------------|---------|
| Sanjeet (PM) | Reviewed mobile scheduled payment integration | Coordinating shift from core features to polish | None |
| Shyna (Backend) | Tested scheduled bill payment API with mobile app | Supporting profile and TIN update features | None |
| Nishal (Backend) | Verified money transfer atomic transactions on mobile | Testing OTP verification flow with Bearer token | None |
| Sultan (Frontend - Mobile) | Completed scheduled bill payment screen | Starting bank statement screen implementation | None |

**Notes / Decisions:**
> - Scheduled bill payment feature fully integrated
> - Transaction history showing correctly with per-account tabs
> - Now focusing on statement and PDF features

---

### Standup — 22/03/2026
**Sprint:** Sprint 3 (Week 3)
**Present:** Sanjeet, Shyna, Nishal, Sultan

| Member | What I did yesterday | What I'm doing today | Blockers |
|--------|---------------------|---------------------|---------|
| Sanjeet (PM) | Completed TIN update API (`PUT /api/tax/profile/tin`) and TIN update frontend | Continuing FRCS tax reporting summary (`POST /api/tax/generate-summary`, `GET /api/tax/interest/:year`) | None |
| Shyna (Backend 1) | Reviewed and tested bill scheduling and transaction history work | Supporting Sanjeet with tax API integration testing | None |
| Nishal (Backend 2) | Reviewed sultan's completed bill scheduling UI | Code review and documentation | None |
| Sultan (Frontend) | Completed bill scheduling UI | Code review, supporting integration testing | None |

**Notes / Decisions:**
> - TIN update fully done (API + frontend) — Sanjeet continuing on FRCS tax summary
> - FRCS tax summary is the last outstanding Sprint 3 backend task

---

### Standup — 21/03/2026
**Sprint:** Sprint 3 (Week 3)
**Present:** Sanjeet, Shyna, Nishal, Sultan

| Member | What I did yesterday | What I'm doing today | Blockers |
|--------|---------------------|---------------------|---------|
| Sanjeet (PM) | Continued TIN update API and FRCS tax reporting backend | Continuing TIN update and FRCS tax summary implementation | None |
| Shyna (Backend 1) | Reviewed Sultan's bill scheduling UI in progress | Testing bill scheduling and transaction history end-to-end | None |
| Nishal (Backend 2) | Reviewed Sultan's UI work, wrote additional interest rate test cases | Continued testing and code review | None |
| Sultan (Frontend) | Continued bill scheduling UI development | Completing and submitting bill scheduling UI — on track for today | None |

**Notes / Decisions:**
> - Sultan completed bill scheduling UI today — frontend for Sprint 3 features on track
> - Sanjeet making progress on TIN update and FRCS tax — targeting completion by end of week

---

### Standup — 18/03/2026
**Sprint:** Sprint 3 (Week 3)
**Present:** Sanjeet, Shyna, Nishal, Sultan

| Member | What I did yesterday | What I'm doing today | Blockers |
|--------|---------------------|---------------------|---------|
| Sanjeet (PM) | Coordinated sprint 3 task handoff, reviewed merged PRs | Starting TIN update API (`PUT /api/tax/profile/tin`) and FRCS tax reporting summary | None |
| Shyna (Backend 1) | Completed bill payment scheduling service and `GET /api/transactions` transaction history API | Code review, supporting Nishal and Sultan with integration | None |
| Nishal (Backend 2) | Completed automatic interest rate application and bank fee deduction backend | Code review and integration testing | None |
| Sultan (Frontend) | Bill scheduling UI task allocated | Starting bill scheduling UI — Shyna's scheduling API is now available | None |

**Notes / Decisions:**
> - Nishal's interest rate + bank fees backend complete and merged
> - Shyna's bill scheduling + transaction history API complete and merged — Sultan now unblocked
> - Sanjeet starting on tax-related APIs (TIN update, FRCS tax summary)

---

### Standup — 16/03/2026
**Sprint:** Sprint 3 (Week 3)
**Present:** Sanjeet, Shyna, Nishal, Sultan

| Member | What I did yesterday | What I'm doing today | Blockers |
|--------|---------------------|---------------------|---------|
| Sanjeet (PM) | Sprint 2 wrap-up, Sprint 3 task allocation and planning | Coordinating Sprint 3 kickoff, updating GitHub Projects board and wiki | None |
| Shyna (Backend 1) | Completed bill payment and OTP work in Sprint 2 | Starting bill payment scheduling service and transaction history API (`GET /api/transactions`) | None |
| Nishal (Backend 2) | Reviewed Sultan's Sprint 2 frontend PRs | Starting automatic interest rate application and bank fee deduction backend | None |
| Sultan (Frontend) | Completed transfer and bill payment frontend pages | Next task allocated — preparing to build bill scheduling UI once Shyna's scheduling API is ready | Waiting on Shyna's scheduling API |

**Notes / Decisions:**
> - Sprint 2 officially closed — transfer, bill payment, OTP and related frontend all done
> - Sprint 3 focus: interest rates, scheduling, transaction history, statements, tax/FRCS, loans
> - Sultan on standby for bill scheduling UI until Shyna's backend API is available

---

### Standup — 13/03/2026
**Sprint:** Sprint 2 (Week 2)
**Present:** Sanjeet, Shyna, Nishal, Sultan

| Member | What I did yesterday | What I'm doing today | Blockers |
|--------|---------------------|---------------------|---------|
| Sanjeet (PM) | Reviewed sprint progress, updated GitHub Projects board | Monitoring PRs, updating wiki standup notes | None |
| Shyna (Backend 1) | Completed OTP endpoints and US-12 (bill payment API) | Code review and supporting Sultan with frontend integration | None |
| Nishal (Backend 2) | Supported Shyna with integration testing on transfer and OTP flow | Reviewing Sultan's frontend PRs, writing additional test cases | None |
| Sultan (Frontend) | — | Building frontend pages for transfer and bill payment (both backend APIs now available) | None |

**Notes / Decisions:**
> - Sultan unblocked — both Nishal's transfer API and Shyna's bill payment + OTP APIs are now available
> - Sultan building transfer and bill payment frontend pages in a single session

---

### Standup — 12/03/2026
**Sprint:** Sprint 2 (Week 2)
**Present:** Sanjeet, Shyna, Nishal, Sultan

| Member | What I did yesterday | What I'm doing today | Blockers |
|--------|---------------------|---------------------|---------|
| Sanjeet (PM) | Reviewed US-09 completion, updated sprint board | Coordinating integration between Shyna's and Nishal's work, wiki updates | None |
| Shyna (Backend 1) | Continued OTP endpoint implementation | Completing OTP (`/api/auth/otp/send`, `/api/auth/otp/verify`) and US-12 bill payment API — Sultan is waiting | None |
| Nishal (Backend 2) | Completed US-09 (transfer API with atomic DB transaction) | Integration testing transfer flow, supporting Shyna with OTP gate wiring | None |
| Sultan (Frontend) | Continued building shell UI for transfer and bill payment pages | Waiting for Shyna's OTP and bill payment API — will begin wiring once merged | Blocked on OTP endpoints and bill payment API |

**Notes / Decisions:**
> - Nishal's US-09 transfer API is complete and merged — Sultan can begin wiring transfer frontend once OTP gate is ready
> - Shyna to prioritise completing OTP + bill payment API today to unblock Sultan

---

### Standup — 11/03/2026
**Sprint:** Sprint 2 (Week 2)
**Present:** Sanjeet, Shyna, Nishal, Sultan

| Member | What I did yesterday | What I'm doing today | Blockers |
|--------|---------------------|---------------------|---------|
| Sanjeet (PM) | Sprint 2 mid-week check-in, reviewed open PRs | Tracking progress, updating sprint board and wiki | None |
| Shyna (Backend 1) | Working on OTP endpoints and bill payment service | Continuing OTP implementation and bill payment API | None |
| Nishal (Backend 2) | Completed US-09 (transfer API — `TransferService`, atomic transaction, route wiring) | Code review, writing TransferService test cases | None |
| Sultan (Frontend) | Building shell UI for transfer and bill payment pages | Continuing shell UI — waiting on OTP and bill payment API to wire up dropdowns and submit | Blocked on Shyna's OTP endpoints and bill payment API |

**Notes / Decisions:**
> - Nishal's US-09 transfer API is done — outstanding blocker is Shyna's OTP work before the >$500 gate can be tested end-to-end
> - Sultan building shell UI in the meantime to stay unblocked as much as possible

---

### Standup — 08/03/2026
**Sprint:** Sprint 2 (Week 2)
**Present:** Sanjeet, Shyna, Nishal, Sultan

| Member | What I did yesterday | What I'm doing today | Blockers |
|--------|---------------------|---------------------|---------|
| Sanjeet (PM) | Reviewed Sprint 1 PRs, merged login/logout frontend | Starting Accounts backend API (LoanService + LoanController + routes), updating wiki standup notes | None |
| Shyna (Backend 1) | Completed Sprint 1 tasks (register API, DB schema) | Starting OTP endpoints (`/api/auth/otp/send` and `/api/auth/otp/verify`) — top priority as others are blocked on it | None |
| Nishal (Backend 2) | Completed login/logout backend in Sprint 1 | Starting Transfer API (TransferService with atomic DB transaction, no OTP gate yet until T-12 is merged) | Blocked on OTP endpoints for the >$500 gate — building base transfer flow first |
| Sultan (Frontend) | Completed login, logout and registration pages in Sprint 1 | Starting dashboard account view and account creation dialog | Blocked on Accounts API (T-09) for balance/account data — building shell UI first |

**Notes / Decisions:**
> - Sprint 1 officially closed — all 8 tasks completed
> - Sprint 2 kickoff: Shyna to prioritise OTP endpoints first so Nishal and Sultan are unblocked
> - Shyna's `GET /api/accounts` needed before Sultan can wire transfer form dropdowns
> - Agreed: branch naming convention `feature/T-XX-short-desc`, PRs required into `dev`

---

### Standup — 06/03/2026
**Sprint:** Sprint 1 (Week 1)
**Present:** Sanjeet, Shyna, Nishal, Sultan

| Member | What I did yesterday | What I'm doing today | Blockers |
|--------|---------------------|---------------------|---------|
| Sanjeet (PM) | Reviewed frontend login/logout PR, coordinated merge into dev | Final Sprint 1 review, preparing Sprint 2 task breakdown | None |
| Shyna (Backend 1) | Completed `POST /api/auth/register` with TIN uniqueness validation | Code review, supporting Sultan with frontend API integration | None |
| Nishal (Backend 2) | Completed `POST /api/auth/login` (JWT) and `POST /api/auth/logout` | Testing auth flow end-to-end, writing AuthService test cases | None |
| Sultan (Frontend) | Completed login page and logout button with session handling | Finalising registration page, connecting to register API | Register API needed — Shyna's endpoint is now available |

**Notes / Decisions:**
> - Auth enhancements merged: TIN uniqueness enforced, rate limiter skipped in dev/test
> - All Sprint 1 tasks on track for completion by end of Week 1
> - Sprint 2 planning to begin immediately after Sprint 1 wrap

---

### Standup — 04/03/2026
**Sprint:** Sprint 1 (Week 1)
**Present:** Sanjeet, Shyna, Nishal, Sultan

| Member | What I did yesterday | What I'm doing today | Blockers |
|--------|---------------------|---------------------|---------|
| Sanjeet (PM) | Set up GitHub repo, created Projects board, added all issues | Setting up Wiki pages, linking issues to epics | None |
| Shyna (Backend 1) | Initialised backend project structure, designed DB schema | Implementing `POST /api/auth/register` endpoint | Need to confirm DB choice (PostgreSQL vs MySQL) |
| Nishal (Backend 2) | Reviewed assignment spec and architecture diagram | Implementing `POST /api/auth/login` with JWT | None |
| Sultan (Frontend) | Set up frontend project (React + Vite + Tailwind) | Building registration page and connecting to register API | Waiting for Shyna to finish register endpoint |

**Notes / Decisions:**
> - Agreed to use PostgreSQL for database
> - OTP threshold set at $500 for transfers
> - Mock SMS (console log) for Sprint 1 and 2, real Twilio if time permits in Sprint 3

---

*Add more standup entries above this line as the project progresses.*
*Target: at least 2 standups per sprint = minimum 6 total entries.*
