# Account Rules & Calculations

> This page documents the business rules, opening assumptions, and calculation methods
> for Bank of Fiji account types. Update this page as formulas are finalised during Sprint 3.

---

## Account Types at a Glance

| | Simple Access | Savings |
|---|---|---|
| **Opening Balance** | $500.00 | $100.00 |
| **Monthly Fee** | $2.50 | None |
| **Interest** | None | Variable rate (set by Reserve Bank of Fiji) |
| **Interest Rate Source** | — | `interest_rate_history` table |

---

## Opening Balance Assumptions

These are Bank of Fiji's assumed opening balances applied automatically when an account is created:

- **Simple Access** — $500.00 deposited on account open.
- **Savings** — $100.00 deposited on account open.

The opening balance is recorded directly on the `accounts.balance` column at creation time.

---

## Key Date Fields on the Account Model

Two nullable date fields track when fees and interest were last applied. Both are `NULL` when an account is first opened. The cron jobs (Sprint 3) will use these to determine the correct calculation period and to prevent double-charging or double-crediting.

| Field | Type | Default | Purpose |
|---|---|---|---|
| `last_fee_deducted_at` | DATEONLY, nullable | `NULL` | Tracks when the $2.50 fee was last taken. `NULL` → account has not yet been charged; fall back to `created_at` for the first pro-rata period. |
| `last_interest_credited_at` | DATEONLY, nullable | `NULL` | Tracks when interest was last credited. `NULL` → account has not yet earned interest; fall back to `created_at` for the first accrual period. |

The account `created_at` timestamp (managed automatically by Sequelize) serves as the account open date for all first-period calculations.

---

## Simple Access — Monthly Maintenance Fee

### Full Month
Every complete calendar month, a flat fee of **$2.50** is deducted from the account balance.

### Pro-Rated First Month (account opened mid-month)
When an account is opened part-way through a calendar month, only the remaining days of that month are charged in the first period.

> **Formula (to be implemented in Sprint 3):**
>
> `first_fee = $2.50 × (days_remaining_in_opening_month / days_in_opening_month)`
>
> Where `days_remaining_in_opening_month` = calendar days from (and including) the open date to the end of that month.

**Example:** Account opened on 20 March (31-day month).
- Days remaining (20 Mar → 31 Mar, inclusive) = 12
- Pro-rated fee = $2.50 × (12 / 31) = **$0.97**
- From April onwards: full $2.50/month

### Low Balance Handling
- Accounts with a balance below $2.50 at the time of deduction are **flagged**, not overdrawn.
- The fee deduction is skipped and an SMS notification is sent to the customer.

### Determining the Fee Period
```
period_start = last_fee_deducted_at ?? created_at
period_end   = today (cron run date)
```
If `last_fee_deducted_at` is `NULL` (first ever deduction), use `created_at` and apply the pro-rata formula above. After each deduction, update `last_fee_deducted_at` to today.

---

## Savings — Interest Accrual

### Interest Rate Source
The applicable rate for any given date is looked up from the `interest_rate_history` table using the most recent row where `effective_from <= date`. This means:
- Rate changes only apply **forward** from their `effective_from` date.
- Historical calculations always use the rate that was in effect at that time.
- See `AccountService.getCurrentSavingsRate(asOf?: Date)` for the implementation.

### Accrual Method
Interest accrues **daily** on the account balance and is **credited monthly** by the cron job.

> **Formula (to be implemented in Sprint 3):**
>
> `interest = balance × (annual_rate / 365) × days_in_period`
>
> If the interest rate changed during the period, the period is **split at each `effective_from` date** and each sub-period is calculated separately before summing.

### Pro-Rated First Period (account opened mid-month or mid-year)
When an account is opened part-way through a month, interest accrues only from the open date.

**Example:** Account opened 15 June, rate = 2% p.a., balance = $100.
- Days remaining in June (15 Jun → 30 Jun, inclusive) = 16
- Interest = $100 × (0.02 / 365) × 16 = **$0.088** (≈ $0.09)
- From July onwards: full monthly accrual on whatever balance is held

### Rate Change Mid-Period Example
Account with $1,000 balance. Rate changed from 2% to 2.5% on 1 July. Monthly credit on 31 July.
- 1 Jun – 30 Jun (30 days) @ 2%:   $1,000 × (0.02 / 365) × 30 = $1.64
- 1 Jul – 31 Jul (31 days) @ 2.5%: $1,000 × (0.025 / 365) × 31 = $2.12
- **Total credited: $3.76**

### Determining the Interest Period
```
period_start = last_interest_credited_at ?? created_at
period_end   = today (cron run date)
```
After each credit, update `last_interest_credited_at` to today.

---

## Assumptions Log

| # | Assumption | Rationale |
|---|---|---|
| A-01 | Simple Access opening balance is $500.00 | Bank of Fiji internal policy — not specified in the spec |
| A-02 | Savings opening balance is $100.00 | Bank of Fiji internal policy — not specified in the spec |
| A-03 | Monthly fee is a fixed $2.50 — not configurable | Spec states a fixed value; no mention of it being variable (unlike the interest rate) |
| A-04 | Interest rate is global across all Savings accounts | Spec says rate is set by Reserve Bank of Fiji — implies one rate applies to all |
| A-05 | Daily accrual basis (actual/365) | Standard banking practice for simple interest |
| A-06 | First-month fee is pro-rated from open date | Standard banking practice; prevents overcharging new customers |
| A-07 | Interest rate changes apply forward only | Spec states "New rate applies forward only (not retroactively)" |
| A-08 | Accounts below $2.50 are flagged, not overdrawn | Spec requirement — bank does not permit negative balances from fees |

---

*Last updated: 10 March 2026 — formulas documented, Sprint 3 implementation pending*
