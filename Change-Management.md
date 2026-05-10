# Change Management

This page documents the change management process for the Bank of Fiji platform and links to all change request artefacts.

---

## Process Overview

All changes to the Bank of Fiji platform follow a formal change management lifecycle modelled on real-world ITIL practice. The Business Analyst initiates every change after consultation with the client. The client (Dr. Anurag Sharma) is kept in the loop at every external-facing milestone via email.

```
Client consults with Business Analyst
        ↓
EMAIL-01: BA sends consultation summary to client for confirmation
        ↓
BA drafts CR — physical form (CR-XXX-PHYSICAL-FORM.md) + digital (CR-XXX.md)
        ↓
EMAIL-02: BA notifies client that CR has been formally submitted
        ↓
EMAIL-03 [INTERNAL]: Change Manager requests technical review from dev team
        ↓
EMAIL-04 [INTERNAL]: Developers reply with ✅ approvals
        ↓
EMAIL-05: Change Manager requests Senior Authority sign-off from client
        ↓
EMAIL-06: Client provides formal sign-off
        ↓
DEV deployment → smoke test
        ↓
UAT deployment → full test suite executed by internal team
        ↓
EMAIL-07: BA requests UAT sign-off from client
        ↓
EMAIL-08: Client signs off UAT — PROD deployment now authorised
        ↓
EMAIL-09: Outage notice issued to client (48h before window)
        ↓
PROD deployment during implementation window
        ↓
EMAIL-10: Change Manager notifies client — deployment successful, CR closed
        ↓
GitHub Release created (vX.X.X) linked to CR number
        ↓
Change Log updated — CR status set to Closed
```

---

## Roles

| Role | Person | Responsibility |
|---|---|---|
| Client / Senior Authority | Dr. Anurag Sharma | Initiates requirements; approves CR; signs off UAT; receives outage notice |
| Business Analyst | Sanjeet Chand | Consults with client; drafts CR; manages communication |
| Technical Reviewer | Shyna Bi, Nishal Prasad, Sultan Daniyal | Internal review of scope, rollback plan, migrations |
| Change Manager (CAB) | Sanjeet Chand | Internal CAB approval; coordinates deployment |

---

## Communication Protocol

| Email | Direction | Audience | Trigger |
|---|---|---|---|
| EMAIL-01 | BA → Client | External | After initial consultation — confirm requirements |
| EMAIL-02 | BA → Client | External | CR formally submitted — give client the CR number |
| EMAIL-03 | CM → Dev Team | **Internal only** | Request technical review from developers |
| EMAIL-04 | Dev Team → CM | **Internal only** | Developer approval responses |
| EMAIL-05 | CM → Client | External | Request Senior Authority sign-off on CR |
| EMAIL-06 | Client → CM | External | Client provides CR approval |
| EMAIL-07 | BA → Client | External | UAT complete — request client UAT sign-off |
| EMAIL-08 | Client → BA | External | Client signs off UAT — PROD authorised |
| EMAIL-09 | CM → Client | External | 48h outage notice before deployment |
| EMAIL-10 | CM → Client | External | Post-deployment confirmation — CR closed |

---

## UAT Gate

Production deployment is **blocked** until:
1. All 12 UAT test cases in Section G1 of the CR form are marked **Pass**
2. All five signatures in Section G2 are obtained (Nishal Prasad, Shyna Bi, Sultan Daniyal, Sanjeet Chand, Dr. Anurag Sharma)
3. EMAIL-08 (client UAT sign-off) is on file

---

## Change Log

| CR # | Title | Status | Release |
|---|---|---|---|
| [CR-001](../docs/change-management/CR-001.md) | A3 Feature Increment — Fee Management, AOP, Notifications, Net Income Report | Under Review | v3.0.0 |

---

## Artefacts for CR-001

| Artefact | Link |
|---|---|
| Physical CR Form (printable) | [CR-001-PHYSICAL-FORM.md](../docs/change-management/CR-001-PHYSICAL-FORM.md) |
| Digital CR (full technical detail) | [CR-001.md](../docs/change-management/CR-001.md) |
| Outage Notice | [OUTAGE-NOTICE-CR001.md](../docs/change-management/OUTAGE-NOTICE-CR001.md) |
| Change Log | [CHANGE-LOG.md](../docs/change-management/CHANGE-LOG.md) |
| Email — Consultation Summary | [EMAIL-01](../docs/change-management/emails/EMAIL-01-consultation-summary.md) |
| Email — CR Submitted Notice | [EMAIL-02](../docs/change-management/emails/EMAIL-02-cr-submitted-notice.md) |
| Email — Internal Technical Review | [EMAIL-03](../docs/change-management/emails/EMAIL-03-internal-technical-review.md) |
| Email — Technical Review Responses | [EMAIL-04](../docs/change-management/emails/EMAIL-04-internal-technical-review-responses.md) |
| Email — Senior Authority Approval Request | [EMAIL-05](../docs/change-management/emails/EMAIL-05-senior-authority-approval-request.md) |
| Email — Senior Authority Approval Received | [EMAIL-06](../docs/change-management/emails/EMAIL-06-senior-authority-approval-received.md) |
| Email — UAT Sign-Off Request | [EMAIL-07](../docs/change-management/emails/EMAIL-07-uat-signoff-request.md) |
| Email — UAT Sign-Off Received | [EMAIL-08](../docs/change-management/emails/EMAIL-08-uat-signoff-received.md) |
| Email — Outage Notice | [EMAIL-09](../docs/change-management/emails/EMAIL-09-outage-notice.md) |
| Email — Deployment Confirmation | [EMAIL-10](../docs/change-management/emails/EMAIL-10-deployment-confirmation.md) |
| GitHub Issue | #CR-001 (link once created) |
| GitHub Release | v3.0.0 (link once published) |

---

## Evolution from Assignment 2 — What Changed and Why

This section documents the key differences between the Assignment 2 baseline and the Assignment 3 increment, explaining the business and technical rationale for each change.

| Area | A2 Baseline | A3 Change | Why |
|------|------------|-----------|-----|
| **Account fee rules** | No fees charged on any account | Simple Access: $0.90/month; Savings: $5/withdrawal after first free; Business: $20/month if net input < $2,000 | Regulatory requirement — the bank must cover operational costs. Three distinct fee structures required separate logic → Strategy pattern applied |
| **Account types** | `simple_access`, `savings` only | Added `business` account type | Business clients require different fee treatment and cannot be forced into the simple access model |
| **Transaction recording** | Single row per transfer | Two rows per transfer (debit + credit, `direction` column) | Double-entry bookkeeping standard for financial systems; provides correct ledger view from either account's perspective |
| **Fee configuration** | Hard-coded if any (legacy) | `fee_configurations` DB table — admin-configurable via API, scheduled from 1st of month | Fees must be changeable by bank admin without a code deployment |
| **Net income reporting** | No admin reporting | `GET /api/reports/net-income` + PDF report | Management has no visibility into net income after fees and interest; required for business decision-making |
| **Notification control** | All notifications always on (dev: console log) | Admin GUI to enable/disable per-event (loan due, bill payment, money sent/received) | AOP demonstration (3% of A3 mark); enables bank to control notification noise |
| **Admin identity** | Environment variable (`ADMIN_EMAIL`) | `is_admin` boolean on `users` table | Env vars appear in CI logs and deployment configs — credential leak risk; DB flag supports multiple admins and is revocable |
| **Cross-platform** | Mobile app separate from fee/report features | Business account + net income report accessible on mobile | Assignment 3 requires both web and mobile implement the new increment |

### Rollback Plan

If the A3 increment causes production issues, the rollback strategy is:

1. Revert to the last stable A2 tag (`v2.0.0`) via Git
2. Drop the `fee_configurations` table (migration has a corresponding `down()`)
3. Drop the `notification_configs` table (standalone config table — no FK dependencies, safe to drop without cascading)
4. Remove the `direction` column from `transactions` (data is safe — existing rows can remain, column is nullable or can be backfilled)
5. Restore `account_type` enum to exclude `business` (only possible if no business accounts exist in production; otherwise keep the enum and hide the option from UI)

Full rollback steps are documented in [CR-001](../docs/change-management/CR-001.md) Section 8.

---

## Document Templates

- **Change Request:** `.github/ISSUE_TEMPLATE/change-request.md` — use for all future changes
- **Outage Notice:** Copy `OUTAGE-NOTICE-CR001.md`, update CR number, dates, and affected services
