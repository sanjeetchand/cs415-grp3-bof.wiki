# Account Rules & Calculations

> This page documents the business rules, opening assumptions, and calculation methods
> for Bank of Fiji account types. Updated for Assignment 3 — fee structures revised and
> Business account type added.

---

## Account Types at a Glance

| | Simple Access | Savings | Business |
|---|---|---|---|
| **Opening Balance** | $500.00 | $100.00 | $500.00 |
| **Monthly Fee** | $0.90 flat | $5.00 per withdrawal after 1 free/month | $20.00 if net input < $2,000/month |
| **Interest** | None | Variable rate (set by Reserve Bank of Fiji) | None |
| **Interest Rate Source** | — | `interest_rate_history` table | — |
| **Fee Configurable?** | Yes — admin via `PUT /api/fees/configure` | Yes | Yes |

> **A3 change:** Simple Access fee was revised from $2.50 to $0.90/month. Business account type added. Fee amounts are no longer hard-coded — they are stored in the `fee_configurations` table and can be updated by an admin.

---

## Opening Balance Assumptions

These are Bank of Fiji's assumed opening balances applied automatically when an account is created:

- **Simple Access** — $500.00 deposited on account open.
- **Savings** — $100.00 deposited on account open.
- **Business** — $500.00 deposited on account open.

The opening balance is recorded directly on the `accounts.balance` column at creation time.

---

## Key Date Fields on the Account Model

Two nullable date fields track when fees and interest were last applied. Both are `NULL` when an account is first opened.

| Field | Type | Default | Purpose |
|---|---|---|---|
| `last_fee_deducted_at` | DATEONLY, nullable | `NULL` | Tracks the last fee deduction. `NULL` → account has never been charged. The fee cron compares this field's `YYYY-MM` against today's `YYYY-MM` to determine eligibility — one charge per calendar month. |
| `last_interest_credited_at` | DATEONLY, nullable | `NULL` | Tracks when interest was last credited. `NULL` → account has not yet earned interest; falls back to `created_at` for the first savings interest accrual period. |

---

## Fee Configuration (`fee_configurations` Table)

Fee amounts and thresholds are stored in the database, not hard-coded. This allows an admin to update fees without a code deployment.

| Column | Type | Description |
|---|---|---|
| `account_type` | ENUM | `simple_access`, `savings`, or `business` |
| `fee_amount` | DECIMAL(10,2) | The dollar amount charged (flat, per-withdrawal, or monthly) |
| `threshold` | DECIMAL(12,2) | Business only — net input threshold below which the fee applies ($2,000) |
| `free_allowance_count` | INTEGER | Savings only — free withdrawals per month before fee kicks in (1) |
| `effective_from` | DATEONLY | Must be the 1st of a month |
| `effective_to` | DATEONLY, nullable | `NULL` = currently active; set to the `effective_from` of the superseding config |
| `set_by` | STRING | Admin user UUID or `'SYSTEM'` (seeder) |

**Admin endpoint:** `PUT /api/fees/configure` (admin only) — creates a new config row and closes the previous one by setting `effective_to`.

**Constraint:** `effective_from` must be the 1st of a **future** month. Fee changes cannot be backdated.

---

## Simple Access — Monthly Maintenance Fee

### Charge Schedule
A flat fee of **$0.90** (current default) is deducted from the account balance on the **1st of every calendar month** via a scheduled cron job (`0 0 1 * *`). The opening month is free — the first charge occurs on the 1st of the month following account opening.

### Strategy: `SimpleAccessFeeStrategy`
Returns `config.fee_amount` unconditionally — no activity check required.

```typescript
calculateFee(account, lastMonthTxns, config): number {
    return Number(config.fee_amount);   // e.g. 0.90
}
```

### Low Balance Handling
- Accounts with a balance below the fee amount at the time of deduction are **skipped**, not overdrawn.
- `last_fee_deducted_at` is still updated so the account is not retried this month.
- An SMS notification is sent advising the customer to deposit funds.

### Determining Whether to Charge
```
if last_fee_deducted_at is NULL                        → charge (account has never been charged)
if last_fee_deducted_at.YYYY-MM ≠ today.YYYY-MM       → charge
otherwise                                              → skip (already charged this month)
```

---

## Savings — Withdrawal Fee + Interest Accrual

### Withdrawal Fee
The first withdrawal per calendar month is **free**. Each subsequent withdrawal in the same month incurs a **$5.00** fee (current default, stored in `fee_configurations`).

Withdrawals are counted from the **previous calendar month's** transactions for the fee-run cron. "Withdrawal" means a `transfer` or `bill_payment` transaction where `from_account_id` matches the savings account.

### Strategy: `SavingsFeeStrategy`

```typescript
calculateFee(account, lastMonthTxns, config): number {
    const freeAllowance     = config.free_allowance_count ?? 1;  // default: 1 free
    const feePerWithdrawal  = Number(config.fee_amount);          // default: $5.00

    const withdrawals = lastMonthTxns.filter(
        (t) => t.from_account_id === account.id &&
               (t.type === 'transfer' || t.type === 'bill_payment')
    ).length;

    const chargeableWithdrawals = Math.max(0, withdrawals - freeAllowance);
    return chargeableWithdrawals * feePerWithdrawal;
}
```

**Example:** 3 withdrawals in March → 1 free, 2 chargeable → fee = $10.00

### Interest Rate Source
The applicable rate for any given date is looked up from the `interest_rate_history` table using the most recent row where `effective_from <= date`.

### Accrual Method
Interest accrues **daily** on the account balance and is **credited monthly** by the cron job.

> **Formula:**
>
> `interest = balance × (annual_rate / 365) × days_in_period`
>
> If the interest rate changed during the period, the period is split at each `effective_from` date and each sub-period is calculated separately before summing.

### Pro-Rated First Period
When an account is opened part-way through a month, interest accrues only from the open date.

**Example:** Account opened 15 June, rate = 2% p.a., balance = $100.
- Days remaining in June (15 Jun → 30 Jun) = 16
- Interest = $100 × (0.02 / 365) × 16 = **$0.088** (≈ $0.09)

### Determining the Interest Period
```
period_start = last_interest_credited_at ?? created_at
period_end   = today (cron run date)
```

---

## Business — Monthly Activity Fee

A **$20.00** fee (current default) is charged if the account's **net incoming transfers** for the previous calendar month fall below **$2,000**.

If the account received $2,000 or more in transfers that month, no fee is charged.

### Strategy: `BusinessFeeStrategy`

```typescript
calculateFee(account, lastMonthTxns, config): number {
    const threshold  = Number(config.threshold ?? 2000);    // default: $2,000
    const monthlyFee = Number(config.fee_amount);            // default: $20.00

    const netInput = lastMonthTxns
        .filter((t) => t.to_account_id === account.id && t.type === 'transfer')
        .reduce((sum, t) => sum + Number(t.amount), 0);

    return netInput < threshold ? monthlyFee : 0;
}
```

**Example:** Business account received $1,500 in transfers last month → below $2,000 threshold → fee = $20.00

**Example:** Business account received $3,000 in transfers last month → above threshold → fee = $0

---

## Fee Run Idempotency

The fee cron (`chargeMonthlyFees`) is safe to run multiple times in the same month — it will only charge an account once. Before charging, it checks:

```
account.last_fee_deducted_at.substring(0, 7) === currentYearMonth
```

If the account was already charged this calendar month, it is skipped.

---

## Assumptions Log

| # | Assumption | Rationale |
|---|---|---|
| A-01 | Simple Access opening balance is $500.00 | Bank of Fiji internal policy |
| A-02 | Savings opening balance is $100.00 | Bank of Fiji internal policy |
| A-03 | Business opening balance is $500.00 | Consistent with Simple Access; not specified in spec |
| A-04 | Simple Access fee default is $0.90/month | A3 spec revised from previous $2.50 |
| A-05 | Savings fee default is $5.00 per withdrawal after 1 free/month | A3 spec |
| A-06 | Business fee default is $20.00/month if net input < $2,000 | A3 spec |
| A-07 | Fee amounts are admin-configurable, not hard-coded | Stored in `fee_configurations` table; `effective_from` must be 1st of a future month |
| A-08 | Interest rate is global across all Savings accounts | Spec says rate is set by Reserve Bank of Fiji |
| A-09 | Daily accrual basis (actual/365) | Standard banking practice for simple interest |
| A-10 | Opening month is free; first fee charge on 1st of the following month | Industry standard — flat fee on fixed billing date |
| A-11 | Interest rate changes apply forward only | Spec requirement |
| A-12 | Accounts with insufficient balance for the fee are skipped, not overdrawn | Spec requirement — bank does not permit negative balances from fees |
| A-13 | "Withdrawal" for Savings fee = transfer or bill_payment where account is the sender | Internal definition — covers all customer-initiated outflows |
| A-14 | "Net input" for Business fee = sum of incoming `transfer` credits only | Bill payment refunds and interest credits excluded — only direct transfers count |

---

*Last updated: 25 April 2026 — Assignment 3: fee structure revised (Simple Access $0.90, Savings $5/withdrawal, Business $20/month), Business account type added, FeeConfiguration table documented*
