# ⚖️ Conflicting Requirements & Trade-offs

> This page records all conflicts found in the Bank of Fiji system and the trade-off decisions made.

---

## What is a Conflicting Requirement?

A conflicting requirement occurs when two or more requirements cannot both be fully satisfied at the same time. In software engineering, these conflicts must be:
1. **Identified** early in the requirements phase
2. **Documented** with a clear description of each side
3. **Resolved** by making a prioritised trade-off decision
4. **Communicated** to the client/stakeholders

---

## Conflict 1 — OTP Security vs. Usability for Small Transactions

| | Details |
|-|---------|
| **Requirement A** | [US-03](../issues/3): OTP verification required before high-value transactions for security |
| **Requirement B** | [US-09](../issues/10)/[12](../issues/13): Customers want fast, frictionless transfers and bill payments |
| **Conflict** | Requiring OTP on every single transaction adds friction and slows down small everyday payments (e.g., paying a $5 bill). However, skipping OTP entirely exposes customers to fraud. |
| **Priority** | Security (Requirement A) takes precedence |
| **Resolution** | OTP is only required for transactions **above $500**. Transactions at or below $500 proceed without OTP. The threshold is configurable by admin via system settings. |
| **Trade-off** | Slightly reduced security for small transactions in exchange for significantly better usability for everyday payments. |
| **Impact on** | [US-03](../issues/3), [US-09](../issues/10), [US-12](../issues/13) |

---

## Conflict 2 — Variable Interest Rate vs. Historical Accuracy

| | Details |
|-|---------|
| **Requirement A** | [US-08](../issues/9): Savings accounts must earn the current RBF variable interest rate |
| **Requirement B** | System must maintain accurate financial records and audit trails |
| **Conflict** | When the RBF rate changes, should the system recalculate interest already credited in past months? Retroactive recalculation is financially accurate but computationally complex and could confuse customers who have already seen their balance. |
| **Priority** | Simplicity and customer transparency (Requirement B) takes precedence |
| **Resolution** | The new rate applies **from the date of the change only** — not retroactively. Interest already credited remains unchanged. All rate changes are logged in an audit trail with timestamp and admin ID. |
| **Trade-off** | Minor loss of strict financial precision in exchange for system simplicity, predictability, and customer trust. |
| **Impact on** | [US-08](../issues/9) |

---

## Conflict 3 — Agile Lightweight Documentation vs. Assignment Documentation Requirements

| | Details |
|-|---------|
| **Requirement A** | Agile Manifesto: Working software over comprehensive documentation |
| **Requirement B** | CS415 Assignment: Documentation is required (user stories, architecture, backlog, standups) |
| **Conflict** | Pure Agile discourages treating documentation as a separate phase. The assignment, however, explicitly requires written documentation as a deliverable. |
| **Priority** | Both satisfied through a hybrid approach |
| **Resolution** | Documentation is treated as **living documents** embedded in the development process, not a separate activity. GitHub Wiki is updated continuously as the project evolves (not written at the end). Inline code comments serve as technical documentation. Postman collections document the API. |
| **Trade-off** | Slightly more effort maintaining the Wiki during development, but avoids a large documentation sprint at the end and keeps it genuinely useful. |
| **Impact on** | All epics — affects how the team operates throughout all 3 sprints |

---

## Conflict 4 — Non-Resident Withholding Tax vs. TIN Adjustment

| | Details |
|-|---------|
| **Requirement A** | [US-18](../issues/19): Bank must apply non-resident withholding tax on interest for customers without a TIN or with non-resident status |
| **Requirement B** | [US-19](../issues/20): Customer may later provide a TIN, at which point the correct (lower) rate should apply |
| **Conflict** | If the system withholds tax upfront and a customer later provides a TIN, the already-withheld amounts create a reconciliation problem. Should the system reverse past withholding? Auto-adjust? This interacts with FRCS reporting requirements. |
| **Priority** | FRCS compliance and system simplicity take precedence |
| **Resolution** | The system applies the non-resident withholding rate by default. Once a customer provides a valid TIN, the **resident rate applies going forward only** — past withholding is not reversed automatically. The customer may claim a tax adjustment directly with FRCS using their statement. A note is recorded in the system flagging the rate change date. |
| **Trade-off** | The customer bears the minor inconvenience of a manual FRCS adjustment for the period before TIN was provided. This is standard tax return practice in Fiji. |
| **Impact on** | [US-18](../issues/19), [US-19](../issues/20) |

---

## Conflict 5 — Simple Access Monthly Fee vs. Zero Balance Edge Case

| | Details |
|-|---------|
| **Requirement A** | [US-07](../issues/8): System must automatically charge $2.50/month to Simple Access accounts |
| **Requirement B** | System must not create negative account balances (overdraft) |
| **Conflict** | If a Simple Access account has a balance below $2.50 when the monthly fee runs, charging the full fee would overdraw the account. |
| **Priority** | No overdraft (Requirement B) takes precedence |
| **Resolution** | The fee runs on the 1st of each month (opening month is free — industry standard). If the balance is below $2.50 at charge time, the fee is **skipped** for that month and the customer is notified by SMS to deposit funds. The bank absorbs the missed fee rather than permit a negative balance. |
| **Trade-off** | The bank may miss collecting the fee if the customer maintains a low balance. However, creating negative balances introduces greater financial and legal complexity. |
| **Impact on** | [US-07](../issues/8) |

---

## Conflict 6 — FRCS Report Format: JSON vs. CSV

| | Details |
|-|---------|
| **Requirement A** | [US-18](../issues/19): System must generate FRCS-compatible interest summary reports |
| **Requirement B** | Assignment specification does not define a specific output format |
| **Conflict** | Two reasonable formats exist: JSON (consistent with the API's existing response format) and CSV (traditional government/tax reporting standard). Implementing both adds complexity for no current requirement. |
| **Priority** | Portability and FRCS compatibility take precedence |
| **Resolution** | **CSV** was chosen as the output format for the FRCS year-end summary (`POST /api/tax/generate-summary`). CSV is directly importable into the FRCS system, Microsoft Excel, and any government reporting tool without additional processing. JSON is retained for the customer-facing interest summary endpoint (`GET /api/tax/interest/:year`). |
| **Trade-off** | The admin receives a `.csv` download rather than a JSON response, which is slightly less convenient for programmatic consumption but far more useful for direct submission to FRCS or import into a spreadsheet. |
| **Impact on** | [US-18](../issues/19) |

---

## Summary Table

| # | Conflict | Resolution | Stories Affected |
|---|---------|-----------|-----------------|
| 1 | OTP security vs. usability | OTP only above $500 threshold | [US-03](../issues/3), [US-09](../issues/10), [US-12](../issues/13) |
| 2 | Variable interest rate vs. historical accuracy | New rate applies forward only | [US-08](../issues/9) |
| 3 | Agile docs vs. assignment docs requirement | Living documentation in GitHub Wiki | All |
| 4 | Non-resident tax vs. TIN adjustment | Forward-only rate change, manual FRCS adjustment | [US-18](../issues/19), [US-19](../issues/20) |
| 5 | Monthly fee vs. zero balance | Flag account, do not overdraw | [US-07](../issues/8) |
| 6 | FRCS report format: JSON vs. CSV | CSV chosen — portable, government-standard, FRCS-importable | [US-18](../issues/19) |

---

*Last updated: March 2026*
