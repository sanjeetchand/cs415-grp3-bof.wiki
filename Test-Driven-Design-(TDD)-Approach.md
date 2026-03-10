# 🧪 TDD Approach & Testing Strategy

> Bank of Fiji Online Banking System — CS415 Advanced Software Engineering
> Group 3 | Semester 1, 2026 | University of the South Pacific

---

## Overview

This page documents our approach to Test-Driven Development (TDD) for the BoF system — including our rationale, constraints, tools, and what we have chosen to test and why.

TDD is a core Agile/XP practice covered in the CS415 Lecture 2 materials. Rather than applying it rigidly across the entire codebase, we adopt a **pragmatic TDD strategy** that targets the highest-risk areas of the system: business logic involving money, security, and financial calculations.

---

## Our TDD Position

> **Full strict TDD on a 3-week project with 4 members is not practical. We write tests after implementing service methods to keep development moving, while still ensuring critical business logic is covered.**

This is not cutting corners — it reflects how professional development teams apply testing in constrained environments. The Agile Manifesto values **working software** and **responding to change**.

### Where We Write Unit Tests (After implementation)

These areas involve money, security, or irreversible actions. Tests are written immediately after the service method is implemented.

| Area | Why Test |
|------|---------|
| `TransferService` — balance checks, debit/credit logic | Money must never be lost or duplicated |
| `AuthService` — password hashing, JWT generation, OTP expiry | Security failures are critical |
| `AccountService` — $2.50 fee deduction, interest calculation | Financial rules must be exact |
| `BillerService` — saved biller validation, ownership checks, duplicate prevention | Data integrity and user data isolation |
| `TaxService` — resident vs non-resident withholding rate | Regulatory compliance |

### Where We Test Manually or Skip Unit Tests

These areas carry lower risk or are impractical to unit test in this project scope.

| Area | Reason |
|------|--------|
| Controllers / route handlers | Depend on HTTP wiring — verified via Postman |
| Frontend UI | Visual/interactive — manual testing is sufficient |
| PDF generation, SMS mock | Output-based, verified by inspection |
| Scheduled jobs | Tested by triggering manually and verifying DB state |

---

## Our Testing Cycle — Implement, Test, Refactor

Every piece of critical service logic follows this loop:

```
🟢 IMPLEMENT → Write the service method
🔴 TEST      → Write tests that verify all key paths (success + error cases)
🔵 REFACTOR  → Clean up the code without breaking the tests
               then repeat
```

**Example — TransferService insufficient funds check:**

```
IMPLEMENT: add balance check to transfer()
TEST:      test("should throw INSUFFICIENT_FUNDS if balance < amount") → PASSES
REFACTOR:  extract check into validateSufficientBalance() helper
```

This ensures all critical paths are covered by tests before the feature is merged.

---

## Testing Tools

### Node.js + Express Stack

| Purpose | Tool | Command |
|---------|------|---------|
| Unit + Integration tests | **Jest** | `npm install --save-dev jest` |
| HTTP endpoint testing | **Supertest** | `npm install --save-dev supertest` |
| Mocking dependencies | **jest.mock()** | Built into Jest |
| Run all tests | — | `npm test` |

Add to `package.json`:
```json
{
  "scripts": {
    "test": "jest",
    "test:watch": "jest --watch"
  }
}
```

---

## Test Folder Structure

Tests mirror the structure of the services they cover:

```
backend/
├── services/
│   ├── AuthService.ts
│   ├── AccountService.ts
│   ├── BillerService.ts
│   └── TransferService.ts
├── tests/
│   ├── services/
│   │   ├── AuthService.test.ts        ← unit tests (written after implementation)
│   │   ├── AccountService.test.ts     ← unit tests (written after implementation)
│   │   ├── BillerService.test.ts      ← unit tests ✅ complete (15 test cases)
│   │   └── TransferService.test.ts    ← unit tests (written after implementation)
│   └── routes/
│       ├── auth.routes.test.ts        ← integration tests (verified via Postman)
│       └── transfer.routes.test.ts    ← integration tests (verified via Postman)
```

---

## Testing Pyramid

```
           /\
          /  \
         / E2E \         ← Few: Postman collection (manual demo run)
        /--------\
       / Integration\    ← Some: Supertest / MockMvc hitting real endpoints
      /--------------\
     /   Unit Tests   \  ← Most: Jest  on service layer
    /__________________\
```

Most of our automated tests live at the **unit level** — fast, isolated, no database or HTTP required. Integration tests verify the layers connect correctly. E2E is handled by the Postman collection used during the demo.

---

## Test Cases by Service

The following are the minimum required test cases for each critical service.

---

### TransferService

| # | Test Description | Expected Result |
|---|-----------------|----------------|
| T1 | Transfer with sufficient funds | Debit sender, credit receiver, return success |
| T2 | Transfer with insufficient funds | Throw `INSUFFICIENT_FUNDS` error |
| T3 | Transfer amount ≤ 0 | Throw `INVALID_AMOUNT` error |
| T4 | Transfer to non-existent account | Throw `ACCOUNT_NOT_FOUND` error |
| T5 | Transfer > $500 without OTP | Throw `OTP_REQUIRED` error |
| T6 | Transfer > $500 with valid OTP | Complete successfully |
| T7 | DB failure mid-transfer | Both accounts rolled back, no money lost |

---

### AuthService

| # | Test Description | Expected Result |
|---|-----------------|----------------|
| A1 | Register with valid data | User created, password hashed (not plain text) |
| A2 | Register with duplicate email | Throw `EMAIL_ALREADY_EXISTS` error |
| A3 | Login with correct credentials | Return valid JWT token |
| A4 | Login with wrong password | Throw `AUTH_FAILED` error (no hint which field) |
| A5 | Access protected route with valid JWT | Request proceeds |
| A6 | Access protected route with expired JWT | Return `401 Unauthorized` |
| A7 | OTP used within expiry window | Validated successfully |
| A8 | OTP used after expiry (5 min) | Throw `OTP_EXPIRED` error |
| A9 | sendOtp with valid userId | OTP created and sent |
| A10 | sendOtp with non-existent userId | Throw `USER_NOT_FOUND` (404) |
| A11 | sendOtp when existing unused OTP exists | Old OTP invalidated, new one issued |
| A12 | Register with weak password (no uppercase / too short / no number) | Throw `WEAK_PASSWORD` error (400) |
---

### AccountService

| # | Test Description | Expected Result |
|---|-----------------|----------------|
| AC1 | Simple Access account monthly fee | Balance reduced by $2.50 |
| AC2 | Savings account monthly fee | No fee deducted |
| AC3 | Savings interest calculation | Correct amount based on current RBF rate |
| AC4 | Interest rate update (forward only) | New rate applies from change date, not retroactively |
| AC5 | Account balance retrieval | Returns correct current balance |

---

### BillerService

| # | Test Description | Expected Result |
|---|-----------------|----------------|
| B1 | `getBillers()` returns the static list | Returns array containing WAF and EFL |
| B2 | `getSavedBillers()` for user with no saved billers | Returns empty array |
| B3 | `getSavedBillers()` enriches rows with biller name and category | Returns rows with `biller_name` and `biller_category` fields |
| B4 | `getSavedBillers()` queries by user_id | `findAll` called with correct `where: { user_id }` |
| B5 | `addSavedBiller()` with unknown biller code | Throw `INVALID_BILLER` (400) |
| B6 | `addSavedBiller()` with empty account reference | Throw `MISSING_ACCOUNT_REFERENCE` (400) |
| B7 | `addSavedBiller()` with whitespace-only reference | Throw `MISSING_ACCOUNT_REFERENCE` (400) |
| B8 | `addSavedBiller()` with valid data | Returns enriched saved biller object |
| B9 | `addSavedBiller()` trims whitespace from reference and nickname | `create` called with trimmed values |
| B10 | `addSavedBiller()` with no nickname | `create` called with `nickname: null` |
| B11 | `addSavedBiller()` when biller+reference already saved | Throw `BILLER_ALREADY_SAVED` (409) |
| B12 | `addSavedBiller()` on unexpected DB error | Error re-thrown as-is |
| B13 | `removeSavedBiller()` for own biller | Calls `destroy()` on the record |
| B14 | `removeSavedBiller()` for non-existent id | Throw `SAVED_BILLER_NOT_FOUND` (404) |
| B15 | `removeSavedBiller()` for another user's biller | Throw `SAVED_BILLER_NOT_FOUND` (404) — ownership enforced |

---

### TaxService

| # | Test Description | Expected Result |
|---|-----------------|----------------|
| TX1 | Resident customer — interest summary | No withholding tax applied |
| TX2 | Non-resident customer (no TIN) | Withholding tax applied at non-resident rate |
| TX3 | Customer provides TIN after withholding | Future interest uses resident rate; past unchanged |
| TX4 | Year-end FRCS summary generation | Correct totals for all accounts |

---

## Code Examples

### Node.js — TransferService Unit Tests (Jest)

```javascript
// tests/services/TransferService.test.js
const { transfer } = require('../../services/TransferService');
const AppError = require('../../utils/AppError');

// Mock the database models so tests run without a real DB
jest.mock('../../models/Account');
jest.mock('../../models/Transaction');

describe('TransferService', () => {

  describe('Input validation', () => {
    test('T2: should throw INSUFFICIENT_FUNDS when balance is too low', async () => {
      await expect(transfer({ balance: 50.00 }, 2, 200.00))
        .rejects.toMatchObject({ code: 'INSUFFICIENT_FUNDS' });
    });

    test('T3: should throw INVALID_AMOUNT for zero or negative amounts', async () => {
      await expect(transfer({ balance: 500.00 }, 2, 0))
        .rejects.toMatchObject({ code: 'INVALID_AMOUNT' });
    });

    test('T5: should require OTP for transfers above $500', async () => {
      await expect(transfer({ balance: 1000.00 }, 2, 600.00, { otpVerified: false }))
        .rejects.toMatchObject({ code: 'OTP_REQUIRED' });
    });
  });

  describe('Successful transfer', () => {
    test('T1: should return success with updated balances', async () => {
      const result = await transfer({ id: 1, balance: 500.00 }, 2, 100.00, { otpVerified: false });
      expect(result.success).toBe(true);
      expect(result.newBalance).toBe(400.00);
    });
  });

});
```

---

### Node.js — AuthService Unit Tests (Jest)

```javascript
// tests/services/AuthService.test.js
const { login, register } = require('../../services/AuthService');

describe('AuthService', () => {

  test('A4: should throw AUTH_FAILED for wrong password', async () => {
    await expect(login('user@bof.com', 'wrongpassword'))
      .rejects.toMatchObject({ code: 'AUTH_FAILED' });
  });

  test('A3: should return JWT token on successful login', async () => {
    const result = await login('user@bof.com', 'correctpassword');
    expect(result).toHaveProperty('token');
    expect(typeof result.token).toBe('string');
  });

  test('A1: should hash password before storing on register', async () => {
    const user = await register({ email: 'new@bof.com', password: 'plaintext123' });
    expect(user.password_hash).not.toBe('plaintext123');
    expect(user.password_hash).toMatch(/^\$2[aby]\$.{56}$/); // bcrypt pattern
  });

});
```

---

## Running Tests

### Before pushing any code to GitHub, run:

```bash
# Node.js
npm test
```

All tests must be **green** before a pull request is merged. If a test breaks, the code does not merge — this is the team agreement.

---

## What Counts as "Done"

A service is considered tested when all key paths are covered by passing tests — success cases, error cases, and edge cases as listed in the test case tables above. Tests must pass before the feature branch is merged into `dev`.

---

## Alignment with CS415 Assessment Criteria

Implementing TDD directly supports the following marking rubric areas:

| Rubric Criterion | How TDD Helps |
|-----------------|---------------|
| **System quality** — all required features work correctly | Tests catch regressions before demo |
| **Professional expectations** — up-to-date development process management | Tests are living proof of Agile practice |
| **Human Factors** — prototype caters for users' satisfiability | Acceptance criteria from user stories become test assertions |
| **Teamwork** — completion of tasks on time | Failing tests surface integration issues early, not at demo time |

---

## Related Wiki Pages

- [Architecture](Architecture) — System layers and REST endpoint reference
- [Design Patterns & Error Handling](Design-Patterns-and-Error-Handling) — AppError class, global error handler

---

*Last updated: 11 March 2026 — Added BillerService test cases (B1–B15)*
