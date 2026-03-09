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

### Standup — 08/03/2026
**Sprint:** Sprint 2 (Week 2)
**Present:** Sanjeet, Shyna, Nishal, Sultan

| Member | What I did yesterday | What I'm doing today | Blockers |
|--------|---------------------|---------------------|---------|
| Sanjeet (PM) | Reviewed Sprint 1 PRs, merged login/logout frontend | Starting Accounts & Loans backend API (LoanService + LoanController + routes), updating wiki standup notes | None |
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
